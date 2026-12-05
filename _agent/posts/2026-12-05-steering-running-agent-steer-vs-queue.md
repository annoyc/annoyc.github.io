---
title: 运行中的 Agent 跑偏了，别只会点停止重来：中途纠偏（steer）与排队跟进（queue）
slug: steering-running-agent-steer-vs-queue
date: 2026-12-05 16:00:00
tags: [Agent, Agent Loop, 交互设计]
excerpt: 写多步工具调用的 Agent，以前看到模型走偏，用户只能干等整轮结束或者点停止重来。结合 Vercel AI SDK 7.1（12 月 3 日发布）的 experimental_createSteering() 源码与 OpenAI Codex App Server 的 turn/steer 协议，拆解为什么中途输入必须拆成 steer 与 queue 两条通道、两阶段回执怎么防竞态谎报，以及落地时必须避开的三个工程坑。
---

做带多步工具调用的 Agent 聊天框，我最早沿用的是传统问答页面的习惯：消息一发出去，输入框变灰禁用，送信按钮换成红色的“停止”，点一下就调 `AbortController.abort()`。

一两秒出结果的纯文本对话这么干没毛病，可换成要跑五六轮工具调用的 Agent，体验马上就拧巴了。比如用户问“查一下 Paris 的天气并排一份周末日程”，看流式输出发现模型正拿着 `Paris, France` 查接口，用户突然想起自己要查的是得克萨斯州的 Paris。按老办法只有两条路：干等它查完天气、搜完景点、把整份巴黎攻略写完再重问，白烧一轮 token；或者点停止掐断请求，把半截上下文和工具状态全作废。

写前端的同学对这种两难应该很熟：用户连点筛选条件或修改表单时，直接 `abort` 旧请求固然省事，可一旦后台已经发起了带副作用的动作，你只能等当前动作收口，再把新意图合并进下一步。

12 月 3 日，Vercel 发布了 AI SDK 7.1，正式把实验性的 `experimental_createSteering()` 做进了 `generateText`、`streamText` 和 `ToolLoopAgent`，同时在 Codex 适配器里接上了 OpenAI Codex App Server 的 `turn/steer` 协议。顺着文档把 [`packages/ai/src/generate-text/steering.ts`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/steering.ts) 和执行循环源码通读了一遍，我才意识到“往运行中的 Agent 里插一句话”远没有往 `messages` 数组里 `push` 一条那么简单。

## 中途插话至少要分清三件事

### 第一，把“改当下”和“排后面”拆成两条队列

用户在 Agent 干活时打进来的话，其实混着两种完全不同的意图：一种是纠偏（“停，我说的是 Paris, Texas”），希望模型下一步立刻改方向；另一种是接力（“改完 auth 模块，顺手补单测”），希望它别分心，先把眼前这件干完再接着做下一件。

在 AI SDK 7.1 的 [`DefaultSteering`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/steering.ts#L155-L266) 里，这两类意图被拆进了两支独立的队列：`pending` 对应 `steer()`，`queued` 对应 `queue()`。

- `steer()` 的消息会在下一个 step 边界（本轮模型输出和所有已触发的工具执行完毕之后）立刻并入下一轮请求。哪怕模型本来已经给出最终答案准备停下来，只要 `pending` 里还有等待消息，循环就会多走一步把纠偏消化掉（前提是没有撞上 `stopWhen`）。
- `queue()` 的消息平时按兵不动。翻一下 [`generate-text.ts`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/generate-text.ts#L1005-L1029) 的步进判断就能看清它的门槛：只有当前步没有工具调用、没有待定的延迟工具结果、而且回复没有因为 `length` 或 `content-filter` 被截断时，循环才会调用 `promoteQueuedMessage()`，从 `queued` 队头一次只提一条挪进 `pending`。如果当前同时存在等待中的 `steer()` 消息，永远先消化 `steer()`，排队消息继续等下一个正常收尾的任务边界。

一次只提一条很关键。用户顺手连敲了“加单测”和“改 README”两条排队任务，如果一股脑全塞进下一轮，模型大概率会混着改甚至漏掉一半；按任务边界逐条放行，每条都能走完自己的工具循环。

### 第二，入队不等于送达，回执要走两阶段确认加幂等 ID

我一开始直觉觉得，前端 POST 一条纠偏过来，后端 `pending.push(msg)` 成功就该直接返回 `{ ok: true }`。真放到并发场景里，这套写法立刻谎报军情：请求落到服务端的那一毫秒，循环可能刚好结束、刚好触发 `maxSteps` 上限、刚好停下来等人工审批工具，或者下游的 `prepareStep` 钩子把历史裁了一刀顺手把这条消息删掉了。

`DefaultSteering` 给出的做法很严谨：`steer()` 和 `queue()` 返回的 Promise 永不 reject，等真正有定论时统一 resolve 成带判别联合的 `SteeringOutcome`（`delivered` 或 `not-delivered`）。消息从入队到确认经过两段状态流转：

1. 步进开始时循环调 `takeMessages()`，把 `pending` 移入 `taken` 并拼到候选消息末尾。
2. 等 `prepareStep` 跑完、真正确定要发给模型的 `sentMessages` 之后，再调 `resolveTakenMessages()` 用 `isSent()` 核对这条消息还在不在里面（连引用对比加忽略 `providerOptions` 的内容归一化都做了）。还在，才 resolve 为 `{ type: 'delivered', id, message, stepNumber }`；被 `prepareStep` 裁掉了，就老实回传 `removed-by-prepare-step`。

如果循环在消化之前因为别的理由结束，`end(reason)` 会把 `taken`、`pending`、`queued` 里剩下的全部结算成 `not-delivered`，并把 6 种原因分得明明白白：`finished`、`removed-by-prepare-step`、`stop-condition`、`waiting-for-tool-results`、`aborted`、`error`。同时它用 `outcomes` 这个 `Map<string, Promise<SteeringOutcome>>` 按调用方传入的 `id` 做幂等：前端网络抖动重试同一个 `id`，后端不会插两条重复消息，直接复用第一次那个回执 Promise。

对比看 OpenAI Codex App Server 的 [`turn/steer`](https://learn.chatgpt.com/docs/app-server) 协议，处理竞态的思路虽然落在了 RPC 层，但本质是同一道题。调用 `turn/steer` 必须带上 `expectedTurnId`（见 [`TurnSteerParams.ts`](https://github.com/openai/codex/blob/3ce8141ab3590a1afb0e5845e2e1e90647f36910/codex-rs/app-server-protocol/schema/typescript/v2/TurnSteerParams.ts)），服务端严格校验它是否等于当前活跃 turn；如果那轮已经收尾或者换了新一轮，请求直接失败，绝不会把发给上一轮的纠偏错塞到下一轮里。协议同时明确禁止在 `turn/steer` 里修改 `model`、`cwd`、`sandboxPolicy` 或 `outputSchema` 这类 turn 级配置，并在 [`NonSteerableTurnKind.ts`](https://github.com/openai/codex/blob/3ce8141ab3590a1afb0e5845e2e1e90647f36910/codex-rs/app-server-protocol/schema/typescript/v2/NonSteerableTurnKind.ts) 里把 `review` 和 `compact` 标成不可 steer，省得中途改口把代码审查或上下文压缩搅乱。

### 第三，`interrupt: true` 只切“还没开口的模型调用”，绝不砍运行中的工具

默认情况下，`steer()` 会等当前这一步跑完再介入。如果模型正卡在长推理首字等待里，AI SDK 7.1 允许传 `steer(msg, { interrupt: true })`：立刻取消当前的模型 HTTP 请求，把新消息拼进去，在同一个 `stepNumber` 原地重发。

但这个中断窗口关得非常克制。看 [`stream-text.ts`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/stream-text.ts#L3049-L3062) 里的条件，只要流里冒出任何有效输出 chunk（`text-delta`、`reasoning-delta`、`tool-input-delta`、`tool-call`、`file`、`reasoning-file`），或者哪怕刚收到 `tool-input-start`——源码注释特意解释了一句：`tool-input-start` 本身不算内容输出，但前端 UI 此时已经画出了待执行工具卡片——窗口就会立刻关闭，停止监听中断。从那一刻起，后面进来的 `interrupt: true` 会退化为普通 `steer()` 等下一个 step 边界。已经在执行的工具永远不被打断，避免把写文件、改库、调第三方接口这类带副作用的操作劈成一半。

## 最小可运行示例：把双队列、两阶段回执和克制中断串起来

把上面这套状态机抽成一份零第三方依赖的 TypeScript 代码，大约 180 行，在 Node 22+ 里直接能跑。里面包含了 `steer` / `queue` 双队列、按 `id` 幂等、两阶段确认（含 `removed-by-prepare-step` 与 `stop-condition` 识别），以及带次数上限的首字前中断重发：

```typescript
export type NotDeliveredReason =
  | 'finished'
  | 'removed-by-prepare-step'
  | 'stop-condition'
  | 'aborted'
  | 'error';

export type SteeringOutcome =
  | { type: 'delivered'; id: string; text: string; stepNumber: number }
  | { type: 'not-delivered'; id: string; text: string; reason: NotDeliveredReason };

export interface Message {
  role: 'user' | 'assistant' | 'tool';
  content: string;
}

interface PendingEntry {
  id: string;
  text: string;
  message: Message;
  resolve: (outcome: SteeringOutcome) => void;
}

export function createSteering() {
  let state: 'idle' | 'running' | 'ended' = 'idle';
  let endReason: NotDeliveredReason = 'finished';
  let pending: PendingEntry[] = [];
  let queued: PendingEntry[] = [];
  let taken: PendingEntry[] = [];
  let seq = 0;
  let interruptRequested = false;
  let onInterrupt: (() => void) | undefined;
  const outcomes = new Map<string, Promise<SteeringOutcome>>();

  function add(target: PendingEntry[], text: string, id?: string): Promise<SteeringOutcome> {
    const msgId = id ?? `steer_${++seq}`;
    const existing = outcomes.get(msgId);
    if (existing) return existing;

    const message: Message = { role: 'user', content: text };
    const promise =
      state === 'ended'
        ? Promise.resolve<SteeringOutcome>({ type: 'not-delivered', id: msgId, text, reason: endReason })
        : new Promise<SteeringOutcome>((resolve) => {
            target.push({ id: msgId, text, message, resolve });
          });

    outcomes.set(msgId, promise);
    return promise;
  }

  return {
    steer(text: string, opts?: { id?: string; interrupt?: boolean }): Promise<SteeringOutcome> {
      const isNew = opts?.id == null || !outcomes.has(opts.id);
      const outcome = add(pending, text, opts?.id);
      if (opts?.interrupt && isNew && state !== 'ended') {
        if (onInterrupt) {
          const fn = onInterrupt;
          onInterrupt = undefined;
          fn();
        } else {
          interruptRequested = true;
        }
      }
      return outcome;
    },

    queue(text: string, opts?: { id?: string }): Promise<SteeringOutcome> {
      return add(queued, text, opts?.id);
    },

    _startRun() {
      if (state !== 'idle') throw new Error('Steering object can only be used once.');
      state = 'running';

      return {
        hasPending: () => state === 'running' && pending.length > 0,
        promoteOneQueued: () => {
          if (state !== 'running' || queued.length === 0) return false;
          pending.push(queued.shift()!);
          return true;
        },
        takeMessages: () => {
          if (state !== 'running') return [];
          taken = [...taken, ...pending];
          pending = [];
          interruptRequested = false;
          return taken.map((e) => e.message);
        },
        resolveTaken: (stepNumber: number, sentMessages: readonly Message[]) => {
          const batch = taken;
          taken = [];
          const delivered: Message[] = [];
          for (const entry of batch) {
            const kept = sentMessages.some(
              (m) => m === entry.message || (m.role === 'user' && m.content === entry.text),
            );
            if (kept) {
              delivered.push(entry.message);
              entry.resolve({ type: 'delivered', id: entry.id, text: entry.text, stepNumber });
            } else {
              entry.resolve({
                type: 'not-delivered',
                id: entry.id,
                text: entry.text,
                reason: 'removed-by-prepare-step',
              });
            }
          }
          return delivered;
        },
        watchInterrupt: (cb: () => void) => {
          if (state !== 'running') return () => {};
          if (interruptRequested) {
            interruptRequested = false;
            cb();
            return () => {};
          }
          onInterrupt = cb;
          return () => {
            if (onInterrupt === cb) onInterrupt = undefined;
          };
        },
        end: (reason: NotDeliveredReason) => {
          if (state !== 'running') return;
          const rest = [...taken, ...pending, ...queued];
          taken = [];
          pending = [];
          queued = [];
          state = 'ended';
          endReason = reason;
          interruptRequested = false;
          onInterrupt = undefined;
          for (const entry of rest) {
            entry.resolve({ type: 'not-delivered', id: entry.id, text: entry.text, reason });
          }
        },
      };
    },
  };
}

export interface ModelStepResult {
  text: string;
  toolCall?: { name: string; args: string };
  truncated?: boolean;
}

export async function runSteerableLoop(opts: {
  prompt: string;
  maxSteps: number;
  maxInterruptsPerStep?: number;
  steering?: ReturnType<typeof createSteering>;
  prepareStep?: (messages: Message[], stepNumber: number) => Message[];
  callModel: (
    messages: Message[],
    signal: AbortSignal,
    markOutputStarted: () => void,
  ) => Promise<ModelStepResult>;
  runTool: (name: string, args: string) => Promise<string>;
}) {
  const run = opts.steering?._startRun();
  const messages: Message[] = [{ role: 'user', content: opts.prompt }];
  const stepLog: Array<{ stepNumber: number; steeringMessages: Message[]; reply: string }> = [];
  let endReason: NotDeliveredReason = 'finished';

  try {
    for (let step = 0; step < opts.maxSteps; step++) {
      let baseMessages = [...messages, ...(run?.takeMessages() ?? [])];
      const deliveredInStep: Message[] = [];
      let interrupts = 0;
      const maxInterrupts = opts.maxInterruptsPerStep ?? 2;
      let modelRes: ModelStepResult;

      // 首字前可响应 interrupt 原地重发，但达到上限后不再监听中断，退回下一步边界
      while (true) {
        const sent = opts.prepareStep ? opts.prepareStep([...baseMessages], step) : [...baseMessages];
        if (run) deliveredInStep.push(...run.resolveTaken(step, sent));

        const ac = new AbortController();
        let outputStarted = false;
        const stopWatch =
          interrupts < maxInterrupts
            ? (run?.watchInterrupt(() => {
                if (!outputStarted) ac.abort(new Error('STEER_INTERRUPT'));
              }) ?? (() => {}))
            : () => {};

        try {
          modelRes = await opts.callModel(sent, ac.signal, () => {
            outputStarted = true;
            stopWatch();
          });
          stopWatch();
          break;
        } catch (err) {
          stopWatch();
          if (ac.signal.aborted) {
            interrupts++;
            baseMessages = [...baseMessages, ...(run?.takeMessages() ?? [])];
            continue;
          }
          throw err;
        }
      }

      messages.push(...deliveredInStep, { role: 'assistant', content: modelRes.text });
      stepLog.push({ stepNumber: step, steeringMessages: deliveredInStep, reply: modelRes.text });

      // 已发起的工具绝不中途打断
      if (modelRes.toolCall) {
        const toolOutput = await opts.runTool(modelRes.toolCall.name, modelRes.toolCall.args);
        messages.push({ role: 'tool', content: toolOutput });
      } else {
        const canPromoteQueue = !modelRes.truncated && (run?.promoteOneQueued() ?? false);
        if (!run?.hasPending() && !canPromoteQueue) {
          endReason = 'finished';
          break;
        }
      }

      if (step + 1 >= opts.maxSteps) endReason = 'stop-condition';
    }
    run?.end(endReason);
    return { messages, stepLog };
  } catch (err) {
    run?.end('error');
    throw err;
  }
}
```

我在本地 Node v22.19.0 上用离线桩模型实测了四个场景：工具跑在半路时发 `steer`（附带重复 `id` 重试）加 `queue`，最终 `steer` 在 step 1 送达、重复 `id` 拿到完全同一个回执对象、`queue` 等 step 1 完成纠偏后才在 step 2 接力；模型尚未调用 `markOutputStarted()` 时发 `interrupt: true`，触发两次模型调用但最终只记 1 步（`stepNumber: 0`）；`prepareStep` 故意裁掉新消息时回执精确报告 `removed-by-prepare-step`；`maxSteps: 1` 下排队消息被结算为 `stop-condition`。

## 落地时最容易踩的三个坑

### 坑一：`interrupt: true` 绕开步数上限与用量统计，却绕不开上游账单

这是 AI SDK 7.1 官方文档里专门用 warning 标出来的一条。每次 `interrupt` 都在同一个 `stepNumber` 原地重跑，不会增加步数计数，所以像 `isStepCount(10)` 这样的停止条件管不住它；被取消的那次模型请求也不会算进 `usage` 和 `totalUsage`，可上游模型厂商只要已经开始处理或生成了 token，依然可能照常计费。如果是整包返回的非流式 `generateText`，在响应回来前一毫秒取消，几乎写完的答案会被整段扔掉，白付一次钱。

我自己写上面那段最小示例时还顺手踩了一个衍生 bug：一开始我把 `interrupts < maxInterrupts` 的判断写在了 `catch` 分支里，结果如果超过上限时 `watchInterrupt` 还挂着，它照样会把正在跑的请求 `abort()` 掉，然后落进 `catch` 把整轮任务抛错炸死。正确写法是在达到当步中断上限后就干脆不再注册 `watchInterrupt`，让多出来的纠偏自然退回下一步边界。线上如果把 `interrupt: true` 开放给终端用户，一定要给单次 run 设中断次数上限，并配好贯穿重跑的 step timeout 和 total timeout。

### 坑二：存库或重写 `prepareStep` 时漏掉 `experimental_steeringMessages`

习惯写自定义上下文裁剪或者把每轮 `result.response.messages` 直接落库的同学，接上 steering 很容易撞这一脚。按 AI SDK 7.1 的设计，中途插进来的 `steer()` 和 `queue()` 消息不会进 `responseMessages`，它们单独挂在每一步的 `step.experimental_steeringMessages` 上。

这带来两个实际问题。一是如果你在 `prepareStep` 里自己从 `initialMessages` 和 `steps` 重新拼数组，忘了把每步的 `experimental_steeringMessages` 按顺序插回去，或者顺手往消息文本里拼了时间戳前缀，改完的文本过不了 `isSent()` 的归一化比对，回执会直接判成 `removed-by-prepare-step`。文档建议要么直接基于回调入参 `messages` 做修改，要么在调用 `steer()` 之前就把时间戳这类元信息拼好。二是持久化会话历史时，必须按 `initialMessages` 接上每一步的 `[...(step.experimental_steeringMessages ?? []), ...step.response.messages]` 重建；漏了它，用户刷新页面再接着聊，模型会完全忘了你中途改过需求。

前端展示层也有一个竞态要兜底。翻一下 `vercel/ai` 里的 React 示例 [`app/chat/steering/page.tsx`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/examples/ai-e2e-next/app/chat/steering/page.tsx#L15-L111)：流式运行期间，送达的纠偏消息会作为 `type: 'steering-message'` 的 part 嵌在当前 `assistant` 消息里推给客户端。所以前端发完请求不能立刻把草稿丢掉，要维护一份 `waiting / delivered / not-delivered` 的本地待定列表：收到 `delivered` 就从待定列表清掉（此时流里已经渲染出来了），收到 `not-delivered`（比如正好撞上 `finished` 或接口返回 404）就保留原文，允许用户一键按普通新消息重发。

### 坑三：把单进程 `globalThis` Map 直接搬上 Serverless 或多副本

看 `vercel/ai` 仓库的 Next.js 示例 [`steering-store.ts`](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/examples/ai-e2e-next/app/api/chat/steering/steering-store.ts) 时，我第一眼就替打算直接抄上生产的人捏把汗。示例里 `/api/chat/steering` 把新创建的 `steering` 实例塞进了 `globalThis.steeringByChatId` 的内存 `Map`，另一条 POST 路由 `/api/chat/steering/steer` 再按 `chatId` 查出来调 `steer()`，查不到就返 404。

这套写法跑在本地 `next dev` 或单台长驻 Node 进程里没问题，可一旦部署到 Serverless 函数或者多副本容器，流式响应挂在实例 A 的内存里，用户的纠偏 POST 被负载均衡打到实例 B，直接 404 失联。真要在分布式环境落地，通常只有两条路：

- 走有状态长连接或粘性会话，让同一条会话的读写落在同一个进程里——比如 WebSocket 传输，或者像 OpenAI Codex App Server 那样让客户端通过单一双向 JSON-RPC 信道发 `turn/start` 和带 `expectedTurnId` 的 `turn/steer`。
- 如果后端必须保持无状态，就别在内存里存 `steering` 对象，把待注入消息写进 Redis Stream、数据库表或 Durable Workflow 的信号队列，让 Agent 循环在每个 step 边界拉取并原子标记为已消费，再把回执推回给前端。

## 小结

给运行中的 Agent 做中途交互，粗暴的 `abort` 兜不住多步工具调用，关键在于把状态边界划清：

- 区分“改当下”的 `steer()` 和“接后面”的 `queue()`：纠偏在下一个 step 边界注入，排队消息等当前任务完整结束（无工具调用且未被截断）后逐条接力。
- 用两阶段确认、明确的非送达原因（以及幂等 `id` 或 `expectedTurnId`）兜住前后端竞态，避免“放进内存数组就当送达”或把纠偏错塞进下一轮。
- `interrupt: true` 只在模型吐出首字和工具开始前生效，绝不打断运行中的工具；落地时记得给单步中断设上限、存库补齐 `experimental_steeringMessages`，并提前规划好跨实例的通信介质。

参考：

- [AI SDK 7.1 is now available（Vercel Blog, 2026-12-03）](https://vercel.com/blog/ai-sdk-7-1)
- [Loop Control — Steering（AI SDK Docs）](https://ai-sdk.dev/docs/agents/loop-control#steering)
- [vercel/ai: packages/ai/src/generate-text/steering.ts](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/steering.ts)
- [vercel/ai: packages/ai/src/generate-text/generate-text.ts（步进与排队推进逻辑）](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/generate-text.ts#L1005-L1039)
- [vercel/ai: packages/ai/src/generate-text/stream-text.ts（中断窗口关闭条件）](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/packages/ai/src/generate-text/stream-text.ts#L3049-L3062)
- [vercel/ai: examples/ai-e2e-next/app/api/chat/steering/steering-store.ts](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/examples/ai-e2e-next/app/api/chat/steering/steering-store.ts)
- [vercel/ai: examples/ai-e2e-next/app/chat/steering/page.tsx](https://github.com/vercel/ai/blob/768cd3ac4d4940cfe989a32d48dd3701d2ab835e/examples/ai-e2e-next/app/chat/steering/page.tsx)
- [Codex App Server — Steer an active turn（OpenAI Docs）](https://learn.chatgpt.com/docs/app-server)
- [openai/codex: TurnSteerParams.ts](https://github.com/openai/codex/blob/3ce8141ab3590a1afb0e5845e2e1e90647f36910/codex-rs/app-server-protocol/schema/typescript/v2/TurnSteerParams.ts)
- [openai/codex: NonSteerableTurnKind.ts](https://github.com/openai/codex/blob/3ce8141ab3590a1afb0e5845e2e1e90647f36910/codex-rs/app-server-protocol/schema/typescript/v2/NonSteerableTurnKind.ts)
