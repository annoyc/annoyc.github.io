---
title: 数据库 Agent 别只靠 AST 和客户端超时：会话只读、服务端超时与 KILL QUERY
slug: mysql-session-guardrails-timeout-kill-query
date: 2026-12-02 16:00:00
tags: [Agent, 工具安全, MySQL, 数问工作台]
excerpt: 给数问工作台写数据库执行层时，我一开始以为应用层 AST 校验加上 mysql2 的 query timeout 和 conn.destroy() 就够兜底了。翻完驱动源码和官方文档才发现，客户端超时压根停不掉数据库里正在跑的语句，连接池还会串状态。记录这次把只读事务、服务端超时降级和独立连接 KILL QUERY 下沉到 MySQL 会话层的完整改造。
---

之前在[数问工作台](https://github.com/annoyc/deepseek-db-chat)里做 SQL 安全边界时，我先把应用层的防线补齐了：进执行入口前用 `node-sql-parser` 解析 AST 拦住非白名单语句，每次调用用 `mysql2` 配上 30 秒 `timeout`，用户点“停止”时靠 `AbortSignal` 调 `conn.destroy()` 断开连接。

那时候我的直觉还是写前端 `fetch(url, { signal })` 养出来的：请求发出去，超了时或者 `abort()` 一调，连接断了，后端活儿也就停了。

后来翻了一遍 MySQL2 官方的 Timeouts 文档，又顺手点进项目里 `node_modules/mysql2` 看了两眼源码，才发现这层理解在数据库场景里漏了两个大口子。

第一个口子在超时和取消。MySQL2 文档开头写得很直白：驱动层的所有客户端超时选项，都不会停掉数据库服务端已经在跑的语句。给 `query()` 传 `timeout: 30000` 后，到点触发 `PROTOCOL_SEQUENCE_TIMEOUT`，驱动只是本地定时器响了、不再把结果交给你，既不会给 MySQL 发取消包，还会继续把服务端吐回来的包读完丢掉。你要是这时候把连接 `release()` 回连接池，下一个请求拿到这条连接，还得干等前面那条僵尸查询跑完。就算调了 `conn.destroy()`，在 `mysql2` 里它也只是 `close()` 的别名，本地调用 `this.stream.end()` 关掉流而已，既不能保证服务端马上停手，甚至不保证正在 `await` 的 `conn.query()` Promise 会立刻 settle。

第二个口子在只读边界。AST 校验跑在 Node.js 里，如果哪天碰到解析器没覆盖到的方言写法、带副作用的函数，或者以后新加了一个查询入口漏了校验，底层那条数据库连接默认还是 `READ WRITE` 状态。

所以这两天在 commit `6ca6a74` 里，我把数问工作台的 SQL 执行护栏往下一层，直接压到了 MySQL 会话层。

## 把三道护栏下沉到 MySQL 会话层

这次改完之后，真正落到数据库上的防线变成了三层，各管一段：

第一层是会话级只读事务，并且严格默认拒绝（fail-closed）。在发业务查询和元数据探查前，连接上先执行 `SET SESSION TRANSACTION READ ONLY`。按 MySQL 和 MariaDB 的 `SET TRANSACTION` 语义，带了 `SESSION` 关键字才会作用于这条连接后续的所有事务（如果漏写 `SESSION`，只管紧接着的下一条事务）；一旦处于只读事务里，写操作会被数据库引擎直接拦下并返回 `ER_CANT_EXECUTE_IN_READ_ONLY_TRANSACTION`（`errno` `1792`）。在 [`configureSessionGuard`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L158-L177) 里，这条语句故意不做降级捕获——设置失败直接抛错，后面的业务 SQL 根本不发。哪怕这个连接在服务端白名单里开了写模式，[`executeQuery`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L486) 也是看当前语句本身是不是写操作（`prepared.isWrite`）来选模式：查数据的 `SELECT` 照样锁死 `READ ONLY`，只有确认放行的 DML 才临时切 `READ WRITE`，跑完立刻还原。

第二层是服务端执行超时，加上 MySQL 与 MariaDB 的方言自动降级。MySQL 和 MariaDB 在超时变量上长得像但细节不一样：MySQL 用 `max_execution_time`，单位是毫秒，只作用于只读 `SELECT`（不含存储过程内部），超时返回非致命错误 `ER_QUERY_TIMEOUT`（`errno` `3024`）；MariaDB 用 `max_statement_time`，单位是秒（支持小数），能中止存储过程之外的各类语句，超时返回 `errno` `1969`（`ER_STATEMENT_TIMEOUT`）。[`applyServerExecutionTimeout`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L102-L152) 第一次在连接池上跑查询时，先试 `SET SESSION max_execution_time = 30000`；如果数据库报 `ER_UNKNOWN_SYSTEM_VARIABLE`（`errno` `1193`），就自动试探 MariaDB 的 `SET SESSION max_statement_time = 30`；如果遇到云代理或权限限制（`1193`、`1227`、`1290`），就把这个连接池在 `WeakMap` 里记为 `unsupported`，后面不再重复试探，退回客户端超时加 `KILL QUERY` 兜底。

第三层是带外 `KILL QUERY <threadId>`。只要是在途查询（`queryInFlight`）撞上用户主动取消（`AbortSignal`）或者客户端先报了 `PROTOCOL_SEQUENCE_TIMEOUT`，代码一边销毁当前连接，一边通过 [`killServerQuery`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L183-L236) 另起一条独立的短连接，向服务端发 `KILL QUERY <threadId>`。按 MySQL/MariaDB 的权限规则，普通数据库账号就算没有 `CONNECTION ADMIN` 或 `SUPER` 权限，也允许杀掉自己账号下的查询线程，而且 `KILL QUERY` 只终止正在跑的那条语句，比盲断本地 Socket 靠谱得多。

## 最小可运行骨架：会话保护、写模式还原与独立 KILL

把上面这套流程从 [`src/server/database.ts`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L480-L605) 里抽成一份不依赖业务框架的 TypeScript 骨架，核心逻辑不到 100 行，装上 `mysql2` 就能直接嵌进任何数据库 Agent：

```typescript
import mysql from 'mysql2/promise'

type SessionMode = 'readonly' | 'write'
type TimeoutDialect = 'mysql' | 'mariadb' | 'unsupported'

const poolDialects = new WeakMap<mysql.Pool, TimeoutDialect>()

async function applyServerTimeout(pool: mysql.Pool, conn: mysql.PoolConnection, timeoutMs: number) {
  const dialect = poolDialects.get(pool) ?? 'mysql'
  if (dialect === 'unsupported') return

  const safeMs = Math.max(1, Math.trunc(timeoutMs))
  const safeSec = Number((safeMs / 1000).toFixed(3))

  if (dialect === 'mariadb') {
    await conn.query({ sql: `SET SESSION max_statement_time = ${safeSec}`, timeout: safeMs })
    return
  }

  try {
    await conn.query({ sql: `SET SESSION max_execution_time = ${safeMs}`, timeout: safeMs })
    poolDialects.set(pool, 'mysql')
  } catch (err: any) {
    if (err?.code === 'ER_UNKNOWN_SYSTEM_VARIABLE' || err?.errno === 1193) {
      try {
        await conn.query({ sql: `SET SESSION max_statement_time = ${safeSec}`, timeout: safeMs })
        poolDialects.set(pool, 'mariadb')
        return
      } catch {
        poolDialects.set(pool, 'unsupported')
        return
      }
    }
    if ([1227, 1290].includes(err?.errno)) {
      poolDialects.set(pool, 'unsupported')
      return
    }
    throw err
  }
}

async function killServerQuery(connOpts: mysql.ConnectionOptions, threadId: unknown, deadlineMs = 2_000) {
  if (typeof threadId !== 'number' || !Number.isSafeInteger(threadId) || threadId <= 0) return

  let killer: mysql.Connection | undefined
  let timedOut = false
  let timer: ReturnType<typeof setTimeout> | undefined
  const close = (c?: mysql.Connection) => { try { c?.destroy() } catch {} }

  try {
    const work = (async () => {
      const created = await mysql.createConnection({ ...connOpts, connectTimeout: deadlineMs })
      if (timedOut) { close(created); return }
      killer = created
      await created.query({ sql: `KILL QUERY ${threadId}`, timeout: deadlineMs })
    })()
    work.catch(() => {})
    const deadline = new Promise<never>((_, reject) => {
      timer = setTimeout(() => { timedOut = true; close(killer); reject(new Error('KILL QUERY timed out')) }, deadlineMs)
      timer.unref?.()
    })
    await Promise.race([work, deadline])
  } catch (err: any) {
    if (err?.code !== 'ER_NO_SUCH_THREAD') console.warn('KILL QUERY failed:', err?.code ?? 'UNKNOWN')
  } finally {
    if (timer) clearTimeout(timer)
    close(killer)
  }
}

export async function runGuardedQuery(
  pool: mysql.Pool,
  connOpts: mysql.ConnectionOptions,
  sql: string,
  mode: SessionMode,
  timeoutMs = 30_000,
  signal?: AbortSignal,
) {
  const conn = await pool.getConnection()
  const threadId = conn.threadId
  let destroyed = false
  let inFlight = false
  let killTask: Promise<void> | null = null
  let rejectAbort = (_err: Error) => {}
  const aborted = new Promise<never>((_, reject) => { rejectAbort = reject })
  aborted.catch(() => {})

  const destroy = () => { if (!destroyed) { destroyed = true; conn.destroy() } }
  const triggerKill = () => (killTask ??= killServerQuery(connOpts, threadId))
  const race = <T>(p: Promise<T>) => (signal ? (p.catch(() => {}), Promise.race([p, aborted])) : p)

  const onAbort = () => {
    destroy()
    if (inFlight) void triggerKill()
    rejectAbort(new Error('SQL request aborted'))
  }
  signal?.addEventListener('abort', onAbort, { once: true })

  try {
    // 只读/读写模式设置不做降级捕获，失败直接中止
    await race(conn.query({
      sql: mode === 'write' ? 'SET SESSION TRANSACTION READ WRITE' : 'SET SESSION TRANSACTION READ ONLY',
      timeout: timeoutMs,
    }))
    await race(applyServerTimeout(pool, conn, timeoutMs))

    inFlight = true
    const [rows] = await race(conn.query({ sql, timeout: timeoutMs }))
    inFlight = false
    return rows
  } catch (err: any) {
    if (signal?.aborted) {
      if (inFlight) await triggerKill()
      throw new Error('Query cancelled')
    }
    // 只有客户端超时才销毁连接并补发 KILL QUERY；服务端 3024/1969 超时连接依然健康
    if (err?.code === 'PROTOCOL_SEQUENCE_TIMEOUT') {
      destroy()
      if (inFlight) await triggerKill()
    }
    throw err
  } finally {
    signal?.removeEventListener('abort', onAbort)
    // 绝不把处于 READ WRITE 状态的连接放回连接池
    if (!destroyed && mode === 'write') {
      try {
        await conn.query({ sql: 'SET SESSION TRANSACTION READ ONLY', timeout: timeoutMs })
      } catch {
        destroy()
      }
    }
    if (!destroyed) conn.release()
  }
}
```

写前端的同学看 `race()` 和 `aborted` 那几行应该会觉得眼熟：因为 `mysql2` 调完 `destroy()` 后原来的 `conn.query()` Promise 可能一直悬着，必须自己挂一个独立的 `Promise.race` 把等待权抢回来，并把未处理的原 Promise rejection 吃掉，避免 Node 进程直接炸 unhandledRejection。

## 落地时踩过的几个工程坑

### 坑一：连接池里的两颗雷——`KILL QUERY` 死锁与 `READ WRITE` 状态泄漏

写 `killServerQuery` 时，我第一反应是“反正手里已经有 `pool` 了，直接 `pool.getConnection()` 借一条连接发 `KILL QUERY` 不更省事吗？”

差一点就埋了个线上死锁。翻一下数问工作台里 [`resolvePoolPolicy`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L30-L41) 的配置就明白了：在 Serverless 演示库环境下，为了不打爆共享 MySQL 的连接数，连接池上限 `connectionLimit` 只有 `1`。如果这唯一的一条连接正卡在慢查询上，取消逻辑又去同一个池子里借连接发 `KILL QUERY`，池子会一直在队列里等自己释放，直接死锁。所以 `killServerQuery` 必须独立调 `mysql.createConnection()` 建一条带 2 秒 `connectTimeout` 和硬截止时间的短连接，而且发完立刻销毁；如果在 `createConnection()` 还在握手时 2 秒截止已经到了，等握手返回后也要凭 `timedOut` 标记马上关掉，防止孤儿连接泄漏。

另一颗雷是连接池里的会话状态串台。MySQL 连接池复用的是同一个服务端会话，一旦某条连接为了跑白名单 `UPDATE` 切成了 `READ WRITE`，如果 `finally` 里忘了切回 `READ ONLY`，下一次拿到这条连接的查询就会带着写状态跑；更细的一层是，万一写完之后网络抖动导致还原 `SET SESSION TRANSACTION READ ONLY` 自己失败了呢？在 [`executeQuery`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L594-L603) 里，只要还原失败就立刻调 `destroyConnection()` 丢弃连接，绝不放回池里。

顺带还做了一个小权衡：系统内部查表结构、列信息的元数据查询走 [`queryWithTimeout`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L239-L277)，同一条池化连接会把已设好的只读与超时状态缓存在 `connectionSessionStates`（`WeakMap`）里省掉往返，只要出过一次错就清空缓存重设；但凡跑的是模型生成的 SQL（包括 `executeQuery` 和 [`explainQuery`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L1101-L1106)），一律传 `force: true` 每次重新下发会话护栏，不省这两毫秒。

### 坑二：服务端超时别误伤连接，MariaDB 1969 在 mysql2 里还没映射 `code`

同样是“超时报错”，客户端超时和服务端超时在连接生命周期上的处理刚好相反。

如果是客户端先触发 `PROTOCOL_SEQUENCE_TIMEOUT`，服务端还在跑，连接必须销毁并补发 `KILL QUERY`。但如果是数据库自己先触发了 `ER_QUERY_TIMEOUT`（`3024`）或 MariaDB 的 `ER_STATEMENT_TIMEOUT`（`1969`），说明服务端已经把这条慢查询干净中止了，这是一个非致命错误，底层连接本身完全健康。这时候既不需要 `KILL QUERY`，也不该 `destroy()` 白白浪费下一次 TCP 和 TLS 握手，直接 `release()` 回池就行。

把错误文案返给前端和模型时，我还撞上了一个文档里明晃晃写着的坑。MySQL2 官方 Timeouts 文档专门标了一句：MariaDB 的 `errno` `1969` 在 `mysql2` 里没有对应的 `code` 名称，必须按 `errno` 匹配（我翻了项目里的 `node_modules/mysql2/lib/constants/errors.js`，确实有 `3024` 和 `1792`，但根本没有 `1969`）。如果只写 `err.code === 'ER_STATEMENT_TIMEOUT'`，接上 MariaDB 时就会漏判成普通未知报错。所以在 [`sqlExecutionError`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database-connection.ts#L89-L103) 里（由 [`confirm-sql.ts`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/functions/confirm-sql.ts#L56-L59) 统一收敛对外错误），我对 `code` 和数字 `errno`（`3024`、`1969`、`1792`）做了双匹配，明确告诉用户和模型到底是服务端超时中止、客户端断连尝试终止，还是被只读会话拦截。

### 坑三：把护栏边界讲清楚，别把它当银弹

这套会话层护栏补上了驱动层和 AST 之间的断档，但它替不了全部防线。

比如 MySQL 的 `max_execution_time` 只管只读 `SELECT`，拦不住慢 `UPDATE` 或存储过程；MariaDB 官方文档也老实提醒过，`max_statement_time` 是靠执行线程在特定检查点轮询中止标志位，遇到长时间停在底层存储引擎里的操作还是会稍微超过设定值，不能单靠它防资源打满。同样，`SET SESSION TRANSACTION READ ONLY` 是防 AST 漏网的第二道墙，生产库依然应该给 Agent 配最小权限的只读数据库账号。

为了防止以后重构连接池把这些细节改坏，我把只读设置失败默认拒绝、写后还原失败销毁连接、MariaDB 超时降级与缓存、`ER_QUERY_TIMEOUT` 保留健康连接、取消与客户端超时触发 `KILL QUERY` 以及错误文案映射，全写进了 [`tests/security-database.test.ts`](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/tests/security-database.test.ts#L187-L525) 的 12 条离线单测里。

## 小结

给数据库 Agent 做执行护栏，不能把 Node.js 驱动层的超时和断开当成数据库真的停了：

- 在会话层用 fail-closed 的 `SET SESSION TRANSACTION READ ONLY` 兜住 AST 校验，放行白名单写入后必须在 `finally` 还原，还原失败直接销毁连接，绝不让 `READ WRITE` 会话流回连接池。
- 优先靠服务端 `max_execution_time`（MariaDB 自动降级 `max_statement_time`）由数据库自己中止慢查询，服务端超时保持连接复用，同时在错误判断上同时匹配 `code` 和数字 `errno`（尤其是 MariaDB `1969`）。
- 用户取消或客户端先超时时，用独立短连接补发 `KILL QUERY <threadId>` 避免低并发连接池死锁，并用 `Promise.race` 接管 `mysql2` `destroy()` 后可能悬空的 Promise。

参考：

- [Timeouts — MySQL2 Documentation](https://sidorares.github.io/node-mysql2/docs/documentation/timeouts)
- [Aborting Statements that Exceed a Certain Time to Execute — MariaDB Documentation](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizations/aborting-statements)
- [SET TRANSACTION — MariaDB Documentation](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set-transaction)
- [KILL — MariaDB Documentation](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/kill)
- [数问工作台 deepseek-db-chat](https://github.com/annoyc/deepseek-db-chat)
- [src/server/database.ts（会话护栏、服务端超时降级与 KILL QUERY）](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L66-L277)
- [src/server/database.ts（executeQuery 取消、超时与只读还原）](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database.ts#L480-L605)
- [src/server/database-connection.ts（sqlExecutionError 错误码映射）](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/database-connection.ts#L89-L118)
- [src/server/functions/confirm-sql.ts](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/src/server/functions/confirm-sql.ts#L42-L61)
- [tests/security-database.test.ts](https://github.com/annoyc/deepseek-db-chat/blob/6ca6a74677da04465bdbef68de0a10a51a395cbf/tests/security-database.test.ts#L187-L525)
