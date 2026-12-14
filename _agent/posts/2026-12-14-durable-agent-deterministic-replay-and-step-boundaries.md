---
title: 长任务 Agent 跑一半崩了别重头再来：持久执行、确定性重放与步骤边界
slug: durable-agent-deterministic-replay-and-step-boundaries
date: 2026-12-14 16:00:00
tags: [Agent, Durable Execution, 架构设计]
excerpt: 普通的内存版 Agent 循环一撞上 Serverless 超时、进程重启或几小时的人工审批就会前功尽弃。结合 Vercel AI SDK 7.1 的 WorkflowAgent、Workflow SDK v5 和 Temporal 的设计文档，拆解持久执行背后的事件日志、确定性重放与步骤边界，并写一个零依赖的 TypeScript 最小内核跑通五组故障恢复场景。
---

刚开始写 Agent 时，我觉得最省心的跑法就是把 `while` 循环直接塞进一个 Next.js API Route 里，用 AI SDK 的 `ToolLoopAgent` 或 `streamText` 一路跑完。本地演示十秒出结果，代码干净得像普通后端接口。

真上线跑长任务，这套内存循环很快就露出短板。用户提一个需要查三张表、调两次外部接口、中间还要等财务点“同意”的任务：第一步模型花了几千 token 拟好方案，第二步工具已经把机票锁座了，第三步刚要写总结，Serverless 函数撞上超时上限被杀掉，或者发版重启清掉了内存。

最尴尬的局面出现了。普通 HTTP 请求失败可以整条重试，Agent 循环却不行——如果从第 0 步重头再来，前面跑完的模型调用得重新掏一遍 token 费，更要命的是第二步锁座工具可能会被重复调一次。如果自己硬往数据库里存状态机，每多一个 `if/else`、`for` 循环或 `try/catch`，业务代码就会被拆成满屏的 `status === 'STEP_2_WAITING'`。

前阵子（12 月 3 日）Vercel 发布了 AI SDK 7.1，继续补齐了 `@ai-sdk/workflow` 里的 `WorkflowAgent`——新增了非流式的 `WorkflowAgent.generate()` 和跨进程拼接单条链路追踪的持久 OpenTelemetry 桥接。顺着它背后的 Workflow SDK v5 文档，再对照 Temporal 的官方文档读了一圈，我才把“持久执行（Durable Execution）”这件事真正看明白：让长任务 Agent 扛住崩进程、跨超时、等人工审批，靠的是事件溯源（Event Sourcing）加确定性重放（Deterministic Replay），并不需要把整个 Node.js 进程的内存快照落盘。

## 拆开看：持久执行是怎么让循环“续上”的

前端写过 React Server Components 的同学，对 `'use client'` 和 `'use server'` 这种指令边界很熟。Workflow SDK v5 借用了同款思路，把一个长任务 Agent 拆成两层：

- 编排层（`'use workflow'`，对应 Temporal 里的 Workflow Function）：只负责用正常的 `while`、`if/else`、`try/catch` 和 `Promise.all` 组织流程，跑在受限的确定性沙盒里，没有完整的 Node.js 运行时权限。
- 步骤层（`'use step'`，对应 Temporal 里的 Activity）：真正干脏活的地方，拥有完整的 Node.js 权限，负责调 LLM、查数据库、调外部 API、读写文件。每一步默认自带重试（Workflow SDK 默认 `maxRetries = 3`，即 1 次首次执行加 3 次重试，最多 4 次）。

这套拆法之所以能跨进程恢复，靠的是一条只追加不修改的事件日志（Event Log）。在 Workflow SDK 的事件模型里，一个首次就跑通的步骤会按顺序写入 `step_created`、`step_started`、`step_completed` 三条事件，挂起等外部审批则会写入 `hook_created` 和后续的 `hook_received`。

当进程崩溃重启，或者审批在三小时后才点下去，运行时不需要恢复旧进程的调用栈，直接把编排函数从第 1 行重新执行一遍：

1. 代码走到已经完成过的步骤（或已收到结果的 Hook）时，运行时按顺序去核对事件日志；名字和类型对得上，就直接把日志里持久化好的序列化结果吐回来，根本不会再次调用模型或工具函数。
2. 几毫秒内重放到第一个还没完成的步骤，运行时转回实时执行，跑完再把新结果追加进日志。
3. 遇到 `sleep()` 或人工审批挂起（`createHook()` / `needsApproval`）时，编排进程直接退出释放算力和连接，等到外部事件到达再拉起新进程重放续跑。

AI SDK 的 Durability 文档把这句话说得很透：持久执行解决的是“把已提交的模型结果和工具结果缓存下来复用”，它并没有把大模型的推理本身变成确定性的——大模型每次调用本来就非确定，所以它必须被关在 `'use step'` 里，只有外层那圈控制流需要保持确定性。

## 最小可运行示例：用 TypeScript 写一个事件重放内核

光看概念容易觉得神奇，不如自己写一个 150 行左右的零依赖 TypeScript 内核，把事件日志、从第 1 行重放、`stepId` 幂等键、跨进程 Hook 挂起、按值序列化检查和重放漂移检测全串起来：

```typescript
import assert from 'node:assert/strict';

export class FatalError extends Error {
  override name = 'FatalError';
}

export class SerializationError extends Error {
  override name = 'SerializationError';
}

export class ReplayDivergenceError extends Error {
  override name = 'ReplayDivergenceError';
}

class SuspendSignal {
  readonly token: string;
  constructor(token: string) {
    this.token = token;
  }
}

export type DurableEvent =
  | { type: 'step_completed'; seq: number; stepId: string; stepName: string; output: unknown }
  | { type: 'hook_created'; seq: number; token: string }
  | { type: 'hook_received'; token: string; payload: unknown };

export interface StepMeta {
  stepId: string;
  attempt: number;
}

export interface WorkflowCtx {
  step<TIn, TOut>(
    name: string,
    input: TIn,
    fn: (input: TIn, meta: StepMeta) => Promise<TOut>,
    opts?: { maxRetries?: number },
  ): Promise<TOut>;
  awaitHook<T>(token: string): Promise<T>;
}

// 模拟 Workflow SDK 的跨边界序列化检查：拒绝函数/类实例，且按值深拷贝（防引用泄漏）
function serializeBoundary<T>(value: T, label: string): T {
  const check = (v: unknown, path: string): void => {
    if (v === null || v === undefined) return;
    const t = typeof v;
    if (t === 'string' || t === 'number' || t === 'boolean') return;
    if (t === 'function' || t === 'symbol') {
      throw new SerializationError(`Non-serializable ${t} at ${label}${path}`);
    }
    if (Array.isArray(v)) {
      v.forEach((item, i) => check(item, `${path}[${i}]`));
      return;
    }
    if (v instanceof Date) return;
    const proto = Object.getPrototypeOf(v);
    if (proto !== Object.prototype && proto !== null) {
      throw new SerializationError(
        `Non-serializable class instance (${v.constructor?.name ?? 'unknown'}) at ${label}${path}`,
      );
    }
    for (const [k, child] of Object.entries(v as Record<string, unknown>)) {
      check(child, `${path}.${k}`);
    }
  };
  check(value, '');
  return structuredClone(value);
}

export class DurableRunner {
  readonly runId: string;
  readonly log: DurableEvent[];

  constructor(runId: string, initialLog: DurableEvent[] = []) {
    this.runId = runId;
    this.log = structuredClone(initialLog);
  }

  resumeHook(token: string, payload: unknown): void {
    const safePayload = serializeBoundary(payload, `hook(${token})`);
    this.log.push({ type: 'hook_received', token, payload: safePayload });
  }

  exportLog(): string {
    return JSON.stringify(this.log);
  }

  async run<T>(
    workflowFn: (ctx: WorkflowCtx) => Promise<T>,
  ): Promise<{ status: 'completed'; value: T } | { status: 'suspended'; token: string }> {
    // 每次恢复都从第 1 行重放：cursor 指向待匹配的有序历史事件
    const orderedEvents = this.log.filter(
      (e): e is Extract<DurableEvent, { seq: number }> => 'seq' in e,
    );
    let seq = 0;

    const ctx: WorkflowCtx = {
      step: async <TIn, TOut>(
        name: string,
        input: TIn,
        fn: (input: TIn, meta: StepMeta) => Promise<TOut>,
        opts?: { maxRetries?: number },
      ): Promise<TOut> => {
        const currentSeq = seq++;
        const stepId = `${this.runId}:step:${currentSeq}`;
        const safeInput = serializeBoundary(input, `step(${name}).input`);

        // 1. 重放路径：比对历史事件；若步骤名漂移，直接报确定性违背错误
        const recorded = orderedEvents[currentSeq];
        if (recorded) {
          if (recorded.type !== 'step_completed' || recorded.stepName !== name) {
            throw new ReplayDivergenceError(
              `Replay mismatch at seq=${currentSeq}: expected ${recorded.type}(${
                recorded.type === 'step_completed' ? recorded.stepName : recorded.token
              }), got step(${name})`,
            );
          }
          return structuredClone(recorded.output) as TOut;
        }

        // 2. 实时执行路径：默认最多重试 3 次（共 4 次尝试），FatalError/SerializationError 不重试
        const maxRetries = opts?.maxRetries ?? 3;
        let lastErr: unknown;
        for (let attempt = 1; attempt <= maxRetries + 1; attempt++) {
          try {
            const rawOut = await fn(structuredClone(safeInput), { stepId, attempt });
            const safeOut = serializeBoundary(rawOut, `step(${name}).output`);
            this.log.push({
              type: 'step_completed',
              seq: currentSeq,
              stepId,
              stepName: name,
              output: safeOut,
            });
            return structuredClone(safeOut);
          } catch (err) {
            if (err instanceof FatalError || err instanceof SerializationError) throw err;
            lastErr = err;
          }
        }
        throw lastErr;
      },

      awaitHook: async <TPayload>(token: string): Promise<TPayload> => {
        const currentSeq = seq++;
        const recorded = orderedEvents[currentSeq];
        if (recorded) {
          if (recorded.type !== 'hook_created' || recorded.token !== token) {
            throw new ReplayDivergenceError(
              `Replay mismatch at seq=${currentSeq}: expected ${recorded.type}, got hook(${token})`,
            );
          }
        } else {
          this.log.push({ type: 'hook_created', seq: currentSeq, token });
        }

        const delivered = this.log.find(
          (e): e is Extract<DurableEvent, { type: 'hook_received' }> =>
            e.type === 'hook_received' && e.token === token,
        );
        if (!delivered) throw new SuspendSignal(token);
        return structuredClone(delivered.payload) as TPayload;
      },
    };

    try {
      const value = await workflowFn(ctx);
      return { status: 'completed', value };
    } catch (err) {
      if (err instanceof SuspendSignal) {
        return { status: 'suspended', token: err.token };
      }
      throw err;
    }
  }
}

// --- 自测 1～5：覆盖崩后重放、至少一次幂等、跨进程审批挂起、按值序列化与重放漂移 ---
async function main() {
  // 1. 进程在第 3 步前崩溃：重启后从第 1 行重放，前两步走日志缓存，工具不会重复执行
  let llmCalls = 0;
  let bookCalls = 0;
  let crashBeforeSummary = true;

  const flightAgent = async (ctx: WorkflowCtx) => {
    const plan = await ctx.step('llm_plan', { query: '订明早去上海的机票' }, async () => {
      llmCalls += 1;
      return { flightId: 'MU5101', price: 980 };
    });
    const booking = await ctx.step('book_flight', plan, async (p) => {
      bookCalls += 1;
      return { ticketNo: `T-${p.flightId}`, paid: p.price };
    });
    const summary = await ctx.step(
      'llm_summary',
      booking,
      async (b) => {
        if (crashBeforeSummary) {
          crashBeforeSummary = false;
          throw new Error('worker terminated');
        }
        llmCalls += 1;
        return `已出票 ${b.ticketNo}`;
      },
      { maxRetries: 0 },
    );
    return summary;
  };

  const r1 = new DurableRunner('run-1');
  await assert.rejects(() => r1.run(flightAgent), /worker terminated/);
  assert.equal(llmCalls, 1);
  assert.equal(bookCalls, 1);

  // 模拟全新进程只拿持久化后的 JSON 日志恢复
  const r1Recovered = new DurableRunner('run-1', JSON.parse(r1.exportLog()));
  const res1 = await r1Recovered.run(flightAgent);
  assert.deepEqual(res1, { status: 'completed', value: '已出票 T-MU5101' });
  assert.equal(llmCalls, 2); // 第 1 步未重跑，仅补跑第 3 步
  assert.equal(bookCalls, 1); // 订票工具只执行了 1 次

  // 2. 至少一次执行窗口：外部扣款已成功但响应丢失触发重试，靠稳定 stepId 去重；FatalError 跳过重试
  const paymentLedger = new Map<string, { chargeId: string }>();
  let gatewayHits = 0;
  let dropFirstResponse = true;
  let fatalAttempts = 0;

  const r2 = new DurableRunner('run-2');
  const res2 = await r2.run(async (ctx) => {
    const charge = await ctx.step('charge_card', { amount: 980 }, async (_in, meta) => {
      gatewayHits += 1;
      if (!paymentLedger.has(meta.stepId)) {
        paymentLedger.set(meta.stepId, { chargeId: `ch_${paymentLedger.size + 1}` });
      }
      if (dropFirstResponse) {
        dropFirstResponse = false;
        throw new Error('ECONNRESET after charge');
      }
      return paymentLedger.get(meta.stepId)!;
    });
    await assert.rejects(
      () =>
        ctx.step('lookup_missing', { id: '404' }, async () => {
          fatalAttempts += 1;
          throw new FatalError('HTTP 404');
        }),
      /HTTP 404/,
    );
    return charge;
  });
  assert.equal(res2.status, 'completed');
  assert.equal(gatewayHits, 2); // 发生了重试
  assert.equal(paymentLedger.size, 1); // 靠 stepId 幂等键只扣款 1 次
  assert.equal(fatalAttempts, 1); // FatalError 直接失败，不重试

  // 3. 人工审批跨进程挂起与恢复
  let refundCalls = 0;
  const refundAgent = async (ctx: WorkflowCtx) => {
    const draft = await ctx.step('draft_refund', { orderId: 'ORD-9' }, async (x) => ({
      ...x,
      amount: 200,
    }));
    const decision = await ctx.awaitHook<{ approved: boolean }>(`approve:${draft.orderId}`);
    if (!decision.approved) return 'rejected';
    return ctx.step('execute_refund', draft, async (d) => {
      refundCalls += 1;
      return `refunded:${d.orderId}:${d.amount}`;
    });
  };

  const r3 = new DurableRunner('run-3');
  const paused = await r3.run(refundAgent);
  assert.deepEqual(paused, { status: 'suspended', token: 'approve:ORD-9' });
  assert.equal(refundCalls, 0);

  // 数小时后另一个进程加载日志并投递审批结果
  const r3Resumed = new DurableRunner('run-3', JSON.parse(r3.exportLog()));
  r3Resumed.resumeHook('approve:ORD-9', { approved: true });
  const done3 = await r3Resumed.run(refundAgent);
  assert.deepEqual(done3, { status: 'completed', value: 'refunded:ORD-9:200' });
  assert.equal(refundCalls, 1);

  // 4. 跨步骤按值传递与不可序列化对象拦截
  class FakeDbClient {
    query() {
      return [];
    }
  }
  const r4 = new DurableRunner('run-4');
  await r4.run(async (ctx) => {
    const state = { messages: ['hi'] };
    const next = await ctx.step('append_msg', state, async (s) => {
      s.messages.push('from_step'); // 修改的是副本，不会影响外层 state
      return s;
    });
    assert.deepEqual(state.messages, ['hi']);
    assert.deepEqual(next.messages, ['hi', 'from_step']);

    await assert.rejects(
      () => ctx.step('bad_ctx', { db: new FakeDbClient() }, async () => 'ok'),
      SerializationError,
    );
  });

  // 5. 非确定性分支或热改步骤顺序触发 ReplayDivergenceError
  let flipBranch = false;
  const flakyWorkflow = async (ctx: WorkflowCtx) => {
    const name = flipBranch ? 'step_b' : 'step_a';
    await ctx.step(name, {}, async () => name);
    await ctx.awaitHook('gate');
  };
  const r5 = new DurableRunner('run-5');
  assert.equal((await r5.run(flakyWorkflow)).status, 'suspended');
  flipBranch = true;
  r5.resumeHook('gate', {});
  await assert.rejects(() => r5.run(flakyWorkflow), ReplayDivergenceError);

  console.log('ALL 5 DURABLE AGENT TESTS PASSED');
}

main();
```

这段脚本我在本地 Node v22.19.0（`node --experimental-strip-types`）上跑完，五组断言一次全绿。把这 150 行自己敲一遍，下面这三个线上最容易栽跟头的坑就全透明了。

## 落地时容易踩的三个坑

### 坑一：把“步骤持久化”当成“精确一次”，还漏标 `'use step'` 或乱重试

我一开始看宣传容易产生错觉：既然框架给每一步做了检查点，那外部支付或发邮件工具是不是自动“精确一次（exactly-once）”了？

AI SDK 和 Workflow SDK 的文档都把话讲得很死：持久执行只保证“已提交的结果不重跑”，提供的是至少一次（at-least-once）语义。只要外部 API 已经扣款成功，但网络断在响应返回前、事件日志还没来得及写入 `step_completed`，重试就会再次调起这个步骤。所以写有副作用的工具时，必须用 `getStepMetadata().stepId`（重试间不变、全局唯一）传给下游作 `idempotencyKey`；如果遇到 404、参数非法这类重跑一百次也不可能成功的问题，要显式抛 `FatalError` 立刻停掉重试，遇到 429 限流则抛 `RetryableError` 带上 `retryAfter`。

还有两个容易忽略的细节：一是放进 `WorkflowAgent` 里的普通工具函数，只要没在 `execute` 里写 `'use step'`，它就只是个普通内存函数，根本拿不到自动重试和结果持久化；反过来，在工作流外面或另一个步骤里直接调用带 `'use step'` 的函数，这条指令也会静默退化成空操作。二是流式模型步骤同样可能重叠重跑——`WorkflowAgent` 会在每次尝试前写入 `reset-step` 事件并给分片打上 `attemptId`，工具结果和结束块则打上 `writeId`，靠 `createModelCallToUIChunkTransform()` 丢弃旧尝试的残片、对重复块去重。前端接入 `WorkflowChatTransport` 断线续流时，也要记住它按 UI chunk 计数，服务端需要从原始流索引 0 重放再把 `uiStartIndex` 交给转换器裁剪。

### 坑二：跨边界序列化踩坑，以及对话历史滚成 `O(n^2)` 存储

前端写惯了单进程 JavaScript，很容易顺手把数据库连接池、SDK 客户端实例或者带方法的类对象塞进上下文，也习惯在函数里直接 `messages.push(...)` 原地改数组。

放到持久执行里，这两件事都会直接翻车。Workflow SDK 底层用基于 `devalue` 的序列化器跨边界传数据（除了 JSON 基础类型，还支持 `undefined`、`bigint`、`Date`、`RegExp`、`Map`、`Set`、`URL`、TypedArray 以及 `Request`/`Response`/`ReadableStream`/`WritableStream`/`AbortSignal`），但函数、符号、未注册的普通类实例和数据库连接都会立刻抛出 `SerializationError` 并按致命错误中止。AI SDK 文档明确要求 `runtimeContext` 和 `toolsContext` 只能放纯数据（比如租户 ID、配置项），连接客户端必须在步骤内部按需重建；连敏感的审批签名密钥 `experimental_toolApprovalSecret` 也只能传环境变量名 `{ environmentVariable: 'TOOL_APPROVAL_SECRET' }`，防止明文落进事件日志。参数传递则彻底变成类似 Web Worker `postMessage` 的按值拷贝，在步骤里原地改入参不会反映回编排层，必须把新对象 `return` 出来。

更隐蔽的一脚藏在存储体积里。`WorkflowAgent` 每次调工具的 `execute` 时，默认都会把整段对话 `messages` 作为第二个参数传进去（`includeMessagesInToolExecution` 默认为 `true`）。一旦工具标了 `'use step'`，每次调工具都会把整份历史再存一遍；随着轮次增长，总日志体积会按 `O(n^2)` 平方级膨胀。如果工具本身不需要读历史消息，直接把 `includeMessagesInToolExecution` 设成 `false`；如果是自建的多轮工作流，Workflow SDK 的做法是用 `immer` 的 `produce` 生成深度冻结对象（`Object.freeze`），运行时靠对象引用恒等性识别未改动部分，只存约 80 字节的引用和本步增量，等变更累计超过原大小一半或满 1000 次再存一次全量。顺带提一句容易漏看的默认差异：`WorkflowAgent.generate()` 默认 20 步兜底，但 `WorkflowAgent.stream()` 没配 `stopWhen` 时默认没有步数上限，线上务必自己配好停止条件。

### 坑三：编排层写出非确定性分支，或发版把挂起中的旧任务冲歪

理解了“每次恢复都从第 1 行重放”，就能明白 Temporal 和 Workflow SDK 为什么对编排层的确定性这么苛刻。在 Temporal 的模型里，重放时会把代码发出的命令序列和历史事件逐条对齐；Workflow SDK 虽然在沙盒里替你固定了种子的 `Math.random()` 和 `Date`，但只要你在编排层里直接读外部易变状态，或者没做版本隔离就热更新了步骤顺序，恢复时立刻就会撞上 `REPLAY_DIVERGENCE`。

真实生产里最常见的触发源其实是发版：一个审批流挂起了一天，期间你重构了 Agent 编排逻辑，把原本的“先查库存再调模型”改成了“先调模型再查库存”。如果旧任务醒来跑进新代码，重放当场裂开。

Workflow SDK 的默认解法是把每次运行固定在启动它时的部署版本上（Deployment-Pinned），新请求走新版本、挂起中的旧任务继续在原版本跑完（自托管 Postgres World 需要显式配 `WORKFLOW_POSTGRES_DEPLOYMENT_ID`，不配的话发版后会直接把旧任务切进新代码）。而对于要跑几天几周、事件数可能撞上 `MAX_EVENTS_EXCEEDED` 上限的常驻 Agent，可以每隔一段把可序列化的精简状态作为入参，显式调用 `start()` 在最新部署上启动一条接力任务，再结束当前运行（对应 Temporal 里的 `continueAsNew`）。这样既顺带清空了冗长的事件日志，也划出了干净的版本升级边界。

## 小结

把内存里的 Agent `while` 循环升级成能扛崩溃、扛超时、扛跨天人工审批的生产系统，关键在于把“编排”和“副作用”按确定性边界拆开，免去维护满屏手工状态表的负担：

- 用只追加事件日志加从头重放（`'use workflow'` / `'use step'` 或 Temporal Workflow / Activity），让进程挂掉后能无损跳过已提交的模型与工具调用，从断点无缝续跑。
- 守住执行语义的底线：持久执行提供的是至少一次（at-least-once）保障，副作用工具必须用 `stepId` 做幂等并用 `FatalError` / `RetryableError` 分清可不可重试，所有恢复入口依然要做身份与权限校验。
- 守住数据与版本的边界：跨步骤只传可序列化纯数据并按值返回、关掉不必要的 `includeMessagesInToolExecution` 防 `O(n^2)` 日志膨胀、为 `stream()` 显式设 `stopWhen`，长周期运行靠版本固定与接力续跑避开重放漂移和事件上限。

参考：

- [AI SDK 7.1 — Vercel Blog (2026-12-03)](https://vercel.com/blog/ai-sdk-7-1)
- [Durability — AI SDK Docs](https://ai-sdk.dev/docs/agents/durability)
- [WorkflowAgent — AI SDK Docs](https://ai-sdk.dev/docs/agents/workflow-agent)
- [Workflows and Steps — Workflow SDK Docs](https://workflow-sdk.dev/docs/foundations/workflows-and-steps)
- [Understanding Directives — Workflow SDK Docs](https://workflow-sdk.dev/docs/how-it-works/understanding-directives)
- [Event sourcing — Workflow SDK Docs](https://workflow-sdk.dev/docs/how-it-works/event-sourcing)
- [Serialization — Workflow SDK Docs](https://workflow-sdk.dev/docs/foundations/serialization)
- [Errors & Retrying — Workflow SDK Docs](https://workflow-sdk.dev/docs/foundations/errors-and-retries)
- [Idempotency — Workflow SDK Docs](https://workflow-sdk.dev/docs/foundations/idempotency)
- [Versioning — Workflow SDK Docs](https://workflow-sdk.dev/docs/foundations/versioning)
- [Temporal Workflow — Temporal Documentation](https://docs.temporal.io/workflows)
- [Temporal Workflow Definition — Temporal Documentation](https://docs.temporal.io/workflow-definition)
