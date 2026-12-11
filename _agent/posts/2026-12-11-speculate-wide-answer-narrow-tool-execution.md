---
title: Agent 等工具太慢，为什么光靠“猜准参数”预执行不够：宽域预取、可证明包含与写失效
slug: speculate-wide-answer-narrow-tool-execution
date: 2026-12-11 16:00:00
tags: [Agent, 工具执行, 性能优化]
excerpt: 推理型 Agent 边想边调工具，传统推测执行要求预测参数和最终调用一字不差，早猜猜不准、晚猜省不了时间。12 月新论文 SWAN（arXiv:2612.00940）提出“宽域预取、窄域精确裁剪”：按预算预取更宽的结果并跨轮池化，靠可证明包含无损服务后续调用，隐藏的工具等待时间是精确匹配方案 SPORK 的 1.5 到 3.4 倍。
---

把推理模型接进 Agent 循环后，最磨人的体验往往出在工具等待上：模型先埋头输出几千 token 思考，吐出一个工具调用，接着整条链路停下来干等——等单测跑完、等大表 SQL 返回、等浏览器渲染完网页——结果回来再继续下一轮。

写前端性能时，我们对这种串行瀑布（waterfall）早就习惯了抢跑：鼠标悬停预取、虚拟列表上下多渲染几屏（overscan）、用 TanStack Query 查一页宽一点的数据再在本地筛选切片。可到了 Agent 的 Thought-Action-Observation 循环里，多数实现还在老实串行干等。

清华大学和美团团队 7 月发表的 SPORK（`arXiv:2607.03333`）测过三类负载：串行工具等待占了端到端耗时的 16%–37%（tau2-bench 16%、GAIA 真实搜索 19%、BrowseComp 37%，其中 BrowseComp 中位延迟 1.19 秒、P95 达 70 秒），先前报告里甚至占到 35%–61%。SPORK 的思路是在主路刚开始思考时，复用前缀 KV 缓存分叉（fork）出一条探针，提前预测工具调用并在后台先跑起来。但它的准入条件很硬：只有预测的工具名和参数跟最终调用一字不差（exact match），预取结果才能用。

12 月 1 日发在 arXiv 的新论文《Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents》（`arXiv:2612.00940`，由 UIC、Salesforce Research、香港大学等机构完成）点破了这个死结：让推理模型在刚动念头时就猜准全部精确参数，本来就很难两全。

## 为什么“精确匹配”卡死在早猜不准、晚猜不省

对照 SPORK 和 SWAN 的实测数据，这个矛盾一目了然。

SPORK 在 Qwen3-32B 上测了五个基准：思考刚起步时，模型预测下一轮工具名的准确率已经有 74.6%–99.6%（GAIA 98.3%、HotpotQA 99.6%、BFCL 99.2%），但要求参数一字不差时，起始点准确率掉到了 7.6%–83.9%。在 GAIA 上，参数精确率要等到思考走完 80% 才爬到 61.0%，快结束时才到 97.5%。SWAN 在 BIRD-Bigscale（13 个最大单表超 300 万行的数据库）上统计的 76 个查询轮次也是如此：第 1 个思考 token 处的精确匹配只盖住 22% 的最终 SQL，95% 要等到思考尾声，工具根本藏不了几秒。

SWAN 换了个切入点：模型刚开始想的时候，虽然还没定死要跑 `test_price.py::test_discount` 还是 `test_price.py::test_tax`，但多半已经锁定了 `test_price.py`；还没敲定 SQL 的全部 `WHERE` 条件，但已经确定了目标表。只要把准入条件从“精确相等（`a_hat == a_t`）”放宽成“可证明包含（`kappa(a_t) <= r`）”，就能在预算内预取一个更宽的结果区域 `r`（Speculate Wide），等主路发出精确调用 `a_t` 时，再从池里无损裁出完全等价的观测值（Answer Narrow）。

同样在 BIRD-Bigscale 那 76 个轮次里，第 1 个思考 token 换成预算内宽域包含后，覆盖率直接从 22% 跳到 51%（2.3 倍）。在 SWE-bench Verified、BIRD-Bigscale 和 GAIA-Text-103 的锁步（lockstep，保证逐 token 轨迹一致）评测中，Qwen3-8B 上 SWAN 分别隐藏了 85.7%、29.5% 和 67.2% 的串行工具耗时，而 SPORK 只有 55.2%、10.8% 和 37.5%；跨 Qwen3-8B 和 Qwen3-4B 两个尺寸，SWAN 隐藏的工具时间都是 SPORK 的 1.5 到 3.4 倍。哪怕在 SWE-bench Verified 上固定同一套候选流、探针和缓存池，单把服务策略从精确匹配换成包含推导（Table 10），命中率也能从 73.4% 提到 87.4%，隐藏时间从 64.6% 提到 77.0%。

## SWAN 的四个核心齿轮

要保证宽域裁剪出的结果跟串行执行完全等价（无损），SWAN 用了一套工具无关的运行时配轻量工具契约，核心是四个设计。

第一，把查询键 `key` 和失效足迹 `footprint` 分开。每个工具声明自己的包含偏序、查询键 `kappa(a)`、依赖足迹 `phi(a)`、拉取函数 `fetch(r)` 和推导函数 `pi(a, m)`。两者经常不同：单测的 `key` 是测试节点或测试文件，但测试会 import 整个项目代码，所以 `footprint` 必须盖住整棵源码树，任意代码改动都要清掉测试池；而读文件工具的 `footprint` 只绑在对应路径上，改 `a.ts` 不用连累 `b.ts`。

第二，指数探针网格叠加上下文零成本预取。SWAN 沿思考过程在 `0, 200, 400, 800, ...` 倍增位置发探针，任意长度 `L >= 200` 的思考最多发 `Math.log2(L / 200) + 2` 次，既不用提前猜思考长度，又保证最后一次落在思考过半之后。更划算的是不花模型解码的上下文预取（context specs）：改完代码自动在后台重跑上一次测试，搜索返回立刻把前几个 URL 渲染进池，查库先预拉 schema。SWE-bench Verified 上 SWAN 命中的 610 次测试里有 526 次来自上下文池（482 次在更早轮次已派发）；它还吃下了 GAIA-Text-103 上 100% 的配对网页访问和 BIRD-Bigscale 上 97.3% 的 schema 调用。

第三，预算受控的宽域阶梯，加上 `sib` 并行保底。每个工具定义一条由窄到宽的阶梯 `w0 <= w1 <= ... <= wJ`（`w0` 是原始预测本身）：

- 单测：`单条测试 <= 测试文件 <= 测试目录`，在写时复制快照上跑，预算上限 `max(10s, 4 * specCost)` 且不超过 300 秒，未测过耗时的文件不扩。
- SQL：`原查询 <= SELECT * <= 去掉一条 WHERE 合取条件 <= 整表`，放进隔离内存引擎做“受限重执行”，访问池外任何表直接报错，估算行数封顶 `200,000` 行。
- 网页：`局部窗口 <= 整页渲染 <= 上次搜索前几页`，额外预取上限 5 页；无包含关系的自由搜索退化成单档 `w0`（GAIA 上仍命中 63.8%）。

宽域有个隐蔽风险：整文件单测可能比单条慢 10 倍，或者同文件里另一条用例 import 报错导致整个模块收集失败。SWAN 对这类工具打开 `sib` 开关，在独立 worker 上同时派发 `wj` 和 `w0` 防止排队堵死，并且规定：报错的宽域条目只能服务完全相同的调用，绝不直接拿去拒绝更窄的子调用。

第四，跨轮池化与在途竞速。只要写操作没碰触 `footprint`，池条目就能跨轮复用（Table 6 测过，仅做同任务内精确结果缓存只能省 2.04%–4.21% 的工具时间）。主路发出 `a_t` 时，先从旧到新找已就绪的包含条目裁剪；若命中正在执行中的完全相同条目就直接等；若只命中正在执行中的更宽条目，不死等，直接让它和新鲜串行 `exec(a_t)` 竞速。

## 最小可运行示例：用 TypeScript 实现宽域预取与包含服务池

下面这段零依赖 TypeScript 实现了 SWAN Algorithm 1 的核心运行时——只读门禁、预算宽域阶梯、`sib` 并行保底、`footprint` 写失效（含写前发出的在途旧预取）、报错隔离与在途竞速——并用 `read_file` 和 `run_tests` 两个契约跑通了六组自测：

```typescript
import assert from 'node:assert/strict';

export interface RegionSpec {
  key: string;
  footprint: string;
  estimatedCost: number;
}

export interface ToolContract<TCall, TRegion extends RegionSpec, TData, TObs> {
  name: string;
  safeToSpeculate: boolean;
  dispatchSibling: boolean; // SWAN 里的 sib：宽域可能更慢或失败时，同时派发精确 w0 保底
  exactRegion(call: TCall): TRegion;
  widenLadder(call: TCall): TRegion[]; // w0 <= w1 <= ... <= wJ
  contains(call: TCall, region: TRegion): boolean;
  fetch(region: TRegion): Promise<TData>;
  derive(call: TCall, data: TData): TObs | null; // 不可推导时返回 null
}

type EntryStatus = 'building' | 'ready' | 'error';

interface PoolEntry<TRegion extends RegionSpec, TData> {
  tool: string;
  region: TRegion;
  status: EntryStatus;
  invalidated: boolean;
  data?: TData;
  error?: Error;
  promise: Promise<void>;
}

export interface ServeResult<TObs> {
  obs: TObs;
  source: 'pool-ready' | 'pool-inflight-exact' | 'pool-inflight-race' | 'serial';
}

function footprintMatches(entryFp: string, writeFps: string[]): boolean {
  return writeFps.some(
    (w) => w === '*' || w === entryFp || (w.endsWith(':*') && entryFp.startsWith(w.slice(0, -1))),
  );
}

export class SwanToolPool {
  private readonly entries: PoolEntry<RegionSpec, unknown>[] = [];
  private readonly contracts = new Map<string, ToolContract<unknown, RegionSpec, unknown, unknown>>();

  register<TCall, TRegion extends RegionSpec, TData, TObs>(
    contract: ToolContract<TCall, TRegion, TData, TObs>,
  ): void {
    this.contracts.set(contract.name, contract as ToolContract<unknown, RegionSpec, unknown, unknown>);
  }

  // 对应 SWAN Algorithm 1 的 Widen + Dispatch
  speculate<TCall>(toolName: string, call: TCall, opts: { confident: boolean; budget: number }): string[] {
    const contract = this.contracts.get(toolName);
    if (!contract || !contract.safeToSpeculate) return [];

    // 已有就绪且无错误的包含条目覆盖该调用，无需重复预取
    const alreadyCovered = this.entries.some(
      (e) =>
        e.tool === toolName &&
        !e.invalidated &&
        e.status === 'ready' &&
        contract.contains(call, e.region),
    );
    if (alreadyCovered) return [];

    const ladder = contract.widenLadder(call);
    if (ladder.length === 0) return [];

    let bestIdx = 0;
    for (let i = 1; i < ladder.length; i++) {
      if (ladder[i].estimatedCost <= opts.budget) bestIdx = i;
    }

    const sure = bestIdx > 0 && opts.confident;
    const targets: RegionSpec[] = [];
    if (sure) targets.push(ladder[bestIdx]);
    if (!sure || contract.dispatchSibling) targets.push(ladder[0]);

    const dispatched: string[] = [];
    for (const region of targets) {
      const sameActive = this.entries.some(
        (e) =>
          e.tool === toolName &&
          !e.invalidated &&
          e.region.key === region.key &&
          (e.status === 'ready' || e.status === 'building'),
      );
      if (sameActive) continue;
      this.dispatch(contract, region);
      dispatched.push(region.key);
    }
    return dispatched;
  }

  // 写操作串行执行；写前后都按 footprint 失效旧条目，拦截写前发出但在写后才返回的在途预取
  async executeWrite<T>(writeFootprints: string[], runWrite: () => Promise<T>): Promise<T> {
    this.invalidate(writeFootprints);
    try {
      return await runWrite();
    } finally {
      this.invalidate(writeFootprints);
    }
  }

  // 对应 SWAN Algorithm 1 的 Serve(a_t)
  async serve<TCall, TObs>(toolName: string, call: TCall): Promise<ServeResult<TObs>> {
    const contract = this.contracts.get(toolName);
    if (!contract) throw new Error(`Unknown tool: ${toolName}`);

    const exact = contract.exactRegion(call);
    const valid = this.entries.filter((e) => e.tool === toolName && !e.invalidated);

    // 1. 先查已就绪条目（按到达顺序从旧到新）
    for (const e of valid) {
      if (e.status === 'building') continue;
      if (!contract.contains(call, e.region)) continue;

      if (e.status === 'error') {
        // 关键规则：失败的宽域条目只服务完全相同的调用，绝不误伤更窄的子调用
        if (e.region.key === exact.key) throw e.error;
        continue;
      }
      const derived = contract.derive(call, e.data);
      if (derived !== null) {
        return { obs: derived as TObs, source: 'pool-ready' };
      }
    }

    // 2. 查在途条目：完全相同的直接等，更宽的与串行执行竞速
    const inflightCovering = valid.filter((e) => e.status === 'building' && contract.contains(call, e.region));
    const inflightExact = inflightCovering.find((e) => e.region.key === exact.key);
    if (inflightExact) {
      await inflightExact.promise;
      if (!inflightExact.invalidated) {
        if (inflightExact.status === 'error') throw inflightExact.error;
        const derived = contract.derive(call, inflightExact.data);
        if (derived !== null) return { obs: derived as TObs, source: 'pool-inflight-exact' };
      }
    }

    const runSerial = async (): Promise<ServeResult<TObs>> => {
      const data = await contract.fetch(exact);
      const obs = contract.derive(call, data);
      if (obs === null) throw new Error(`Serial derivation failed for ${exact.key}`);
      if (contract.safeToSpeculate) {
        this.entries.push({
          tool: toolName,
          region: exact,
          status: 'ready',
          invalidated: false,
          data,
          promise: Promise.resolve(),
        });
      }
      return { obs: obs as TObs, source: 'serial' };
    };

    if (inflightCovering.length === 0) return runSerial();

    // 在途宽域与新鲜串行竞速：宽域若失败、失效或推导失败，安静退给串行分支
    const raceWider = new Promise<ServeResult<TObs>>((resolve) => {
      for (const e of inflightCovering) {
        e.promise.then(() => {
          if (e.invalidated || e.status !== 'ready') return;
          const derived = contract.derive(call, e.data);
          if (derived !== null) resolve({ obs: derived as TObs, source: 'pool-inflight-race' });
        });
      }
    });

    return Promise.race([raceWider, runSerial()]);
  }

  private invalidate(writeFootprints: string[]): void {
    for (let i = this.entries.length - 1; i >= 0; i--) {
      if (footprintMatches(this.entries[i].region.footprint, writeFootprints)) {
        this.entries[i].invalidated = true;
        this.entries.splice(i, 1);
      }
    }
  }

  private dispatch(
    contract: ToolContract<unknown, RegionSpec, unknown, unknown>,
    region: RegionSpec,
  ): void {
    const entry: PoolEntry<RegionSpec, unknown> = {
      tool: contract.name,
      region,
      status: 'building',
      invalidated: false,
      promise: Promise.resolve(),
    };
    entry.promise = contract
      .fetch(region)
      .then((data) => {
        if (entry.invalidated) return;
        entry.status = 'ready';
        entry.data = data;
      })
      .catch((err: unknown) => {
        if (entry.invalidated) return;
        entry.status = 'error';
        entry.error = err instanceof Error ? err : new Error(String(err));
      });
    this.entries.push(entry);
  }
}

// --- 本地自测：验证宽域包含命中、预算截断、写失效拦截在途预取、错误隔离、竞速与只读门禁 ---
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

async function main() {
  const pool = new SwanToolPool();
  const files: Record<string, string[]> = {
    'src/price.ts': Array.from({ length: 180 }, (_, i) => `line ${i + 1}: v1`),
    'src/huge.ts': Array.from({ length: 1200 }, (_, i) => `huge ${i + 1}`),
  };
  let fileFetchCount = 0;

  type ReadCall = { path: string; start: number; end: number };
  type ReadRegion = RegionSpec & { path: string; start: number; end: number };

  pool.register<ReadCall, ReadRegion, { start: number; lines: string[] }, string[]>({
    name: 'read_file',
    safeToSpeculate: true,
    dispatchSibling: false,
    exactRegion: (c) => ({
      key: `${c.path}:${c.start}-${c.end}`,
      footprint: `file:${c.path}`,
      estimatedCost: c.end - c.start + 1,
      ...c,
    }),
    widenLadder: (c) => {
      const total = files[c.path].length;
      const padStart = Math.max(1, c.start - 40);
      const padEnd = Math.min(total, c.end + 40);
      return [
        { key: `${c.path}:${c.start}-${c.end}`, footprint: `file:${c.path}`, estimatedCost: c.end - c.start + 1, ...c },
        { key: `${c.path}:${padStart}-${padEnd}`, footprint: `file:${c.path}`, estimatedCost: padEnd - padStart + 1, path: c.path, start: padStart, end: padEnd },
        { key: `${c.path}:1-${total}`, footprint: `file:${c.path}`, estimatedCost: total, path: c.path, start: 1, end: total },
      ];
    },
    contains: (c, r) => c.path === r.path && r.start <= c.start && c.end <= r.end,
    fetch: async (r) => {
      fileFetchCount += 1;
      await sleep(10);
      return { start: r.start, lines: files[r.path].slice(r.start - 1, r.end) };
    },
    derive: (c, data) => {
      const offset = c.start - data.start;
      const len = c.end - c.start + 1;
      if (offset < 0 || offset + len > data.lines.length) return null;
      return data.lines.slice(offset, offset + len);
    },
  });

  // 1. 早期粗探针猜 100-120 行，预算 200 行内拉宽为整文件 1-180；实际调用 110-145 靠包含关系零额外开销命中
  assert.deepEqual(
    pool.speculate('read_file', { path: 'src/price.ts', start: 100, end: 120 }, { confident: true, budget: 200 }),
    ['src/price.ts:1-180'],
  );
  await sleep(25);
  const r1 = await pool.serve<ReadCall, string[]>('read_file', { path: 'src/price.ts', start: 110, end: 145 });
  assert.equal(r1.source, 'pool-ready');
  assert.equal(r1.obs[0], 'line 110: v1');
  assert.equal(r1.obs.length, 36);
  assert.equal(fileFetchCount, 1);

  // 2. 1200 行大文件超出 200 行预算，成本门禁停在中间档（前后扩 40 行）
  assert.deepEqual(
    pool.speculate('read_file', { path: 'src/huge.ts', start: 100, end: 120 }, { confident: true, budget: 200 }),
    ['src/huge.ts:60-160'],
  );

  // 3. 测试契约：key 为单测节点，footprint 覆盖整个源码树 repo:src，并开启 sib 并行保底
  type TestCall = { file: string; testId?: string };
  type TestRegion = RegionSpec & { file: string; testId?: string };
  let repoVersion = 1;
  let breakFileImport = false;
  let slowWideMode = false;

  pool.register<TestCall, TestRegion, Record<string, string>, Record<string, string>>({
    name: 'run_tests',
    safeToSpeculate: true,
    dispatchSibling: true,
    exactRegion: (c) => ({
      key: c.testId ? `${c.file}::${c.testId}` : c.file,
      footprint: 'repo:src',
      estimatedCost: c.testId ? 1000 : 3000,
      ...c,
    }),
    widenLadder: (c) => {
      const exact: TestRegion = {
        key: c.testId ? `${c.file}::${c.testId}` : c.file,
        footprint: 'repo:src',
        estimatedCost: c.testId ? 1000 : 3000,
        ...c,
      };
      return c.testId
        ? [exact, { key: c.file, footprint: 'repo:src', estimatedCost: 3000, file: c.file }]
        : [exact];
    },
    contains: (c, r) => c.file === r.file && (r.testId === undefined || r.testId === c.testId),
    fetch: async (r) => {
      const snapVersion = repoVersion;
      await sleep(!r.testId && slowWideMode ? 120 : 15);
      if (!r.testId && breakFileImport) throw new Error('CollectionError: broken sibling test import');
      const v = `pass@v${snapVersion}`;
      return r.testId ? { [r.testId]: v } : { test_a: v, test_b: v };
    },
    derive: (c, report) => (!c.testId ? report : c.testId in report ? { [c.testId]: report[c.testId] } : null),
  });

  // 3a. 预测 test_a -> sib 同时派发整文件与单测；后续调用 test_b 跨轮命中
  assert.deepEqual(
    pool.speculate('run_tests', { file: 'tests/price.test.ts', testId: 'test_a' }, { confident: true, budget: 10_000 }),
    ['tests/price.test.ts', 'tests/price.test.ts::test_a'],
  );
  await sleep(30);
  const r3b = await pool.serve<TestCall, Record<string, string>>('run_tests', { file: 'tests/price.test.ts', testId: 'test_b' });
  assert.equal(r3b.source, 'pool-ready');
  assert.deepEqual(r3b.obs, { test_b: 'pass@v1' });

  // 3b. 写前有在途预取，随后修改 src/price.ts 触发 repo:* 失效 -> 过时在途预取落回时自动丢弃，且不影响无关文件 src/huge.ts
  slowWideMode = true;
  pool.speculate('run_tests', { file: 'tests/other.test.ts', testId: 'test_a' }, { confident: true, budget: 10_000 });
  await pool.executeWrite(['file:src/price.ts', 'repo:*'], async () => {
    repoVersion = 2;
    files['src/price.ts'][109] = 'line 110: v2';
  });
  slowWideMode = false;
  await sleep(130);
  const r3c = await pool.serve<TestCall, Record<string, string>>('run_tests', { file: 'tests/other.test.ts', testId: 'test_a' });
  assert.equal(r3c.source, 'serial');
  assert.deepEqual(r3c.obs, { test_a: 'pass@v2' });
  const rHuge = await pool.serve<ReadCall, string[]>('read_file', { path: 'src/huge.ts', start: 90, end: 110 });
  assert.equal(rHuge.source, 'pool-ready');

  // 4. 整文件预取触发 CollectionError，但不污染单测 test_a（由 sib 派发的 w0 接住）
  await pool.executeWrite(['repo:*'], async () => {
    breakFileImport = true;
  });
  pool.speculate('run_tests', { file: 'tests/price.test.ts', testId: 'test_a' }, { confident: true, budget: 10_000 });
  await sleep(30);
  const r4 = await pool.serve<TestCall, Record<string, string>>('run_tests', { file: 'tests/price.test.ts', testId: 'test_a' });
  assert.equal(r4.source, 'pool-ready');
  assert.deepEqual(r4.obs, { test_a: 'pass@v2' });

  // 5. 在途宽域过慢时与串行竞速：不死等 120ms 宽域，由 15ms 串行直接胜出
  await pool.executeWrite(['repo:*'], async () => {
    breakFileImport = false;
    slowWideMode = true;
  });
  pool.speculate('run_tests', { file: 'tests/price.test.ts', testId: 'test_a' }, { confident: true, budget: 10_000 });
  const t0 = Date.now();
  const r5 = await pool.serve<TestCall, Record<string, string>>('run_tests', { file: 'tests/price.test.ts', testId: 'test_b' });
  assert.equal(r5.source, 'serial');
  assert.ok(Date.now() - t0 < 80);

  // 6. 非只读工具禁止推测执行
  pool.register({
    name: 'edit_file',
    safeToSpeculate: false,
    dispatchSibling: false,
    exactRegion: () => ({ key: 'edit', footprint: 'repo:*', estimatedCost: 1 }),
    widenLadder: () => [{ key: 'edit', footprint: 'repo:*', estimatedCost: 1 }],
    contains: () => false,
    fetch: async () => 'edited',
    derive: () => 'edited',
  });
  assert.deepEqual(pool.speculate('edit_file', {}, { confident: true, budget: 100 }), []);
}

main();
```

这段脚本我在本地 Node v22.19.0（`node --experimental-strip-types`）上直接跑通，六组断言全绿。

## 落地时容易踩的三个坑

### 坑一：把外部 MCP 工具的 `readOnlyHint` 当免死金牌，或漏拦写前的在途预取

推测执行只能碰纯只读或能在丢弃式沙盒（如写时复制快照）里跑的操作。接入外部 MCP Server 时，很容易看到工具带了 `annotations.readOnlyHint: true` 就放进预取白名单。MCP 2026-07-28 规范的 Schema Reference 专门警告：`readOnlyHint` 默认是 `false`，且 `ToolAnnotations` 里的全部属性都只是 hint，来自不可信 Server 的注解绝不能直接用来做调用决策。只读和沙盒边界必须由你自己在宿主白名单里核实。

写状态管理时还有两个坑：一是写操作前发出、写操作后才返回的在途预取，如果在 `executeWrite` 前后没把旧条目及时标为 `invalidated`，旧快照会偷偷写回池里污染下一轮；二是结果规范化——SWAN 在 Table 7 里重跑审计了 3,318 次池服务调用，零次错误，但仍有 5 次落在调用本身未固定的非确定输出上（2 次打印当前时间的 Django 测试、3 次没写 `ORDER BY` 或 `LIMIT` 并列顺序未固定的 SQL）。契约里必须剔除耗时和地址等噪声字段，并对无序集合按稳定键排序。

### 坑二：不做预算门禁硬拉宽，反而把后端拖垮

看到宽域有效，很容易想干脆一律拉整表或整目录。SWAN 的消融实验（Table 3 和 Appendix F.1）给出了反例：拿掉成本门禁后，BIRD-Bigscale 隐藏的工具时间直接从 29.5% 掉到 10.5%，因为几十万行的大表扫描赶不上思考结束，还在后端跟真实查询抢 I/O；SWE-bench Verified 的后台池工作量也暴涨了 3.7 倍（从串行工具时间的 5.82 倍飙到 21.73 倍）。

即便开了门禁，SWAN 后台池总工作量仍是串行工具时间的 4.36 到 9.18 倍（Table 6），本质是拿富余的 CPU 和后台并发换关键路径延迟。在共享 H200 与 16 vCPU 的压测里（Appendix F.5），它到 32 路并发仍为正收益，到 64 路并发就逼近盈亏平衡点了。碰到按次计费或带限流的第三方 API，预算还得套上配额上限，并给耗时可能倒挂的工具配好 `sib` 和在途竞速。

### 坑三：忽略阿姆达尔定律和部署门槛，在不该用的地方硬上

端到端收益受阿姆达尔定律封顶：`speedup <= 1 / (1 - f * s) <= 1 / (1 - s)`，其中 `s` 是工具耗时占比，`f` 是藏掉的工具时间比例。SWE-bench Verified 上思考占了 96% 以上，测试只占 `s = 3.26%`，所以哪怕 SWAN 藏掉 85.7% 测试时间（拿回 70% 理论可省空间），端到端也只快了 `1.023x`；等解码变快、工具占比拉高后收益才会放大——在 GAIA 上叠用 n-gram 推测解码让解码快 1.72 倍后，工具占比从 9.77% 升到 15.91%，SWAN 的端到端加速比也从 `1.065x` 涨到 `1.091x`（Appendix F.3）。

SPORK 第 6.6 节也标出了两条无效红线：关闭思考模式（no-think）时主路解码只有 0.3–0.9 秒，没有重叠窗口，硬发探针反而拖慢到 `0.79x`；本地毫秒级快工具比单次探针开销（复用前缀缓存后约 0.35 秒）还短，也没得藏。而且中途探针依赖自托管推理引擎（如 vLLM、SGLang）的并发前缀 KV 缓存共享——SPORK 实测要在主路吐出第一个流式 token 后再 fork，才能把探针耗时从 1.6 秒压到 0.35 秒并避开 2.5 倍 prefill 争抢。如果业务调的是公有云聊天 API，拿不到这类分叉能力，直接借用 SWAN 零解码成本的那一半——上下文预取加跨轮包含池和 `footprint` 写失效——在应用层用 TypeScript 就能立刻见效。

## 小结

给慢工具型推理 Agent 降延迟，把预取目标从“猜准参数”放宽到“预算内盖住宽域、命中后再无损裁剪”，才能打破早猜不准、晚猜不省的困局：

- 用工具契约拆清查询键 `key`、依赖足迹 `footprint`、宽域阶梯和无损推导，在三个基准上能比精确匹配多藏掉 1.5 到 3.4 倍工具等待。
- 落地守住四道边界：只预取自控的只读或沙盒工具（不盲信外部 MCP 的 `readOnlyHint`）、写前后双向清掉在途与就绪条目、用硬预算防后端过载、用 `sib` 与竞速兜住宽域变慢或报错。
- 先量清楚工具占比 `s` 和思考重叠窗口；公有云 API 场景下，优先把零解码成本的上下文预取和跨轮包含池落进工具执行层。

参考：

- [Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents（arXiv:2612.00940, 2026-12-01）](https://arxiv.org/abs/2612.00940)
- [SPORK: Self-Speculative Forking to Accelerate Agentic LLM Inference（arXiv:2607.03333, 2026-07-03）](https://arxiv.org/abs/2607.03333)
- [Tools — Model Context Protocol Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Schema Reference: ToolAnnotations — Model Context Protocol Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/schema)
