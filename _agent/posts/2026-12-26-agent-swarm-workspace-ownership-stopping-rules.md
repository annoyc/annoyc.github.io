---
title: 多 Agent 蜂群并行写代码，为什么加聊天室不如改组织：工作区、显式所有权与停止投票
slug: agent-swarm-workspace-ownership-stopping-rules
date: 2026-12-26 16:00:00
tags: [Agent, Multi-Agent, Agent Swarm]
excerpt: 给 Coding Agent 开 4 到 8 个并发 Worker 组蜂群，配齐群聊、私信和看板，结果高达 77% 的任务里大家都在重复写同一份文件，跑满预算还不肯停。结合 12 月 18 日去中心化蜂群实证研究（arXiv:2612.31265）、单多 Agent 对照研究（arXiv:2612.28759）和 Cursor 长程多 Agent 复盘，拆解工作区边界、显式所有权与停止投票，并用 TypeScript 写一个最小可运行内核。
---

做前端遇到大重构，我们很容易有一种直觉：一个人写太慢，就多拉几个人建个群并行干。转来做 Agent 开发以后，我也顺手把这套习惯搬到了多 Agent 蜂群（Agent Swarm）上——起 4 到 8 个 Coding Agent，配齐 Git 分支、公共看板（Board）、私信（DM）和 PR 评论区，指望它们自动分工、交叉验证、择优迭代。

真跑起来却常常走样：几个 Agent 忙得飞起，消息刷了一屏又一屏，账单翻了好几倍，最后拆开产物一看，真正留进主分支的代码大半还是某一个 Agent 写的。

12 月 18 日 Salesforce AI Research 发了一篇实证论文《Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?》（`arXiv:2612.31265`），把这事测得很透。作者在 5 个代码基准（`ProgramBench`、`NL2RepoBench`、`Doc2RepoBench`、`TB2.1`、`TB-Lite`）、4 个模型（前沿模型 `GPT-6-Luna`、`GLM-5.3-Flash`，开源模型 `Qwen3.8-27B`、`Qwen3.5-9B`）和 2 套蜂群 Harness（`Agensh` 与轻量化改造的 `SimSwarm`）上，测了 `n = 1`、`4`、`8` 个并发 Coding Agent。

实测数字相当扎心：

- 大家期待的“流水线互相验证”（一人写代码、另一人并发校验），在全部配置里最高只出现 `8.3%`（不到 `9%`），`Qwen3.5-9B` 为 `0%`。
- 高达 `77%` 的 `Qwen3.8-27B`（`Doc2RepoBench`）任务和 `36%` 到 `65%` 的前沿模型（`NL2RepoBench`）任务里，多个 Agent 在重叠窗口内写出了同一文件的竞争版本；但落选方基于胜出版本继续提交有效后续工作的任务，最多只有 `21%`（前沿模型最多 `13%`，`TB2.1` 为 `0%`）。
- 尽管 `81%` 到 `96%` 的 Worker 保持活跃，最终往主分支留下代码的比例只有 `19%` 到 `86%`（从 `n = 4` 扩到 `n = 8` 每组都在降，如 `GLM-5.3-Flash` 在 `TB2.1` 上从 `31%` 掉到 `19%`）。在 `Agensh` 统计的 `40,213` 个写源码合并 PR 里，仅 `38%` 贡献了最终代码树里的完整文件版本；跨 `29,618` 次可归因合并来看，头号作者一人拿走了 `68%` 到 `91%` 的持久得分增量。

把这篇论文，和前一天（12 月 17 日）剑桥大学与 Google Cloud AI Research 发布的单多 Agent 对照研究（`arXiv:2612.28759`）以及 Cursor 团队长程多 Agent 复盘串起来读完，我才看明白：多 Agent 跑不顺，真正卡脖子的往往是工作区、所有权和停机规则，聊天频道开得再多也救不了。

## 拆开看：为什么加聊天室没用，真正管用的是三道组织机制

第一道关，先算清“蜂群债（Swarm Debt）”和单 Agent 余量。

`arXiv:2612.28759` 在 `Claude Sonnet 5`、`Gemini 3.8 Flash`、`Claude Sonnet 4.6` 和 `Qwen3-235B` 上做了受控对照：同等优化和推理预算下，新一代前沿模型（`Sonnet 5`、`Gemini 3.8 Flash`）的优化单 Agent（SAS）在所有测试基准上都能追平或超过多 Agent（MAS），包括对打人类设计的 `HyperAgent`（`SWE-bench Lite` 上 `Sonnet 4.6` 单 Agent `66.2%` / `$0.87`，优于 `HyperAgent` 的 `60.0%` / `$1.29`）和 `A-MapReduce`（`WideSearch` 成本约降到三分之一，中位耗时快 `1.2` 到 `2.9` 倍）。原因很直白：单 Agent 持续复用 Prompt 前缀缓存，多 Agent 每次开子上下文都要冷启动，交接报告还多吐出 `1.7` 倍输出 Token。多 Agent 真正占优的只有两类情况——并发压低尾延迟（`P90` 降到单 Agent 的 `0.68` 到 `0.88` 倍），或者模型偏弱、单上下文容易早停（`4x` 预算下 `MAS` 相对单 Agent 续跑的增益从 `Qwen3-235B` 的 `+15.8` 个百分点、`Sonnet 4.6` 的 `+5.4` 个百分点，缩到 `Sonnet 5` 的 `+1.6` 和 `Gemini 3.8 Flash` 的 `-0.3`）。

`arXiv:2612.31265` 也测出了类似门槛：把单个 Worker 塞进蜂群 Harness（`n = 1`），光协调开销就会先欠下一笔“蜂群债”——前沿模型在 `Agensh` 下最多比裸跑单 Agent 低 `8.3` 个百分点，`Qwen3.8-27B` 低 `5.0` 到 `9.4` 个百分点，`Qwen3.5-9B` 低 `2.0` 到 `16.1` 个百分点。加到 8 个 Worker 能不能还清这笔债，看单 Worker 干完后还剩多少任务余量：`Qwen3.8-27B` 在 `NL2RepoBench` 和 `TB2.1` 上比单 Worker 分别涨 `32%` 和 `54%`；更强的 `GLM-5.3-Flash` 只涨 `19%`，只有在两小时长任务 `ProgramBench` 上才涨到 `27%`；弱模型 `Qwen3.5-9B` 扩到 `n = 8` 平均仍低于单 Agent `4%`。

第二道关，别沉迷堆聊天频道，工作区和集成方式杠杆大得多。

`arXiv:2612.31265` 消融了 `PR-only`、`PR + Board` 和 `Full`（`PR + Board + Direct`）三档通道：把前沿模型蜂群的看板和私信全砍掉、只留 PR 讨论，在 `NL2RepoBench` 和 `ProgramBench` 上各规模得分波动都不超过 `3.1` 个百分点（平均降幅不到 `3%`）。私信还常白烧轮次：`Qwen3.8-27B` 在 `n = 8` 完整通信下有 `94.1%` 的会话发过私信，120 秒内有回复的仅 `45.3%`，收到确认的仅 `20.0%`（`9B` 低到 `54.9% / 7.7% / 0.9%`）；在 `NL2RepoBench` 上删掉私信只留 `PR + Board` 反而高出 `4.9` 到 `5.4` 个百分点。

作者甚至找更强的前沿模型（`GPT-6-Luna`、`GPT-6.1-Sol`）当通信代理，代管“何时说话（When）”和“怎么说话（How）”。对很弱的 `Qwen3.5-9B` 在 `TB-Lite` 上确实拉升明显（`n = 4` 从 `44.7%` 到 `71.8%`，`+27.1` 个百分点，消息从 `78.0%` 流水账汇报转向 `63.0%` 缺陷诊断）；但换到 `Qwen3.8-27B` 跑 `NL2RepoBench` 全线跑输原生（`32.6%` 掉到 `29.4%`），前沿模型也涨跌互现，代理在 `9B/TB-Lite` 上还有 `19.0%`（`729` 次）私信试图“发给自己”偷传解题指导（被 Harness 拦截）。

反观改动工作区结构，效果立竿见影：在两小时的 `ProgramBench`（`n = 8`）上，同样用轻量的 `SimSwarm`，每人独立容器（Separate）时 `GPT-6-Luna` 只拿 `19.1%`；换成共享任务容器 + 每人独立 Git worktree + 串行 fast-forward 合并（Shared）后，得分跳到 `37.9%`（接近翻倍，`GLM-5.3-Flash` 也从 `25.7%` 涨到 `36.8%`），还在 `12` 组配置里压低了 `8` 组的 `n = 1` 蜂群债。

第三道关，用显式工作委派堵死“重复认领”和“做完空转”。

基线 `SimSwarm` 有三个烧钱默认行为：私信只在轮次开头或调协调工具时送达，跑 shell 和改文件期间收不到喊停；多人撞车认领同一文件时没裁决谁是唯一写入者；任务撞到时间上限才停。于是 4 个 `GPT-6-Luna` Worker 在 `TB2.1` 上有近三分之一（`252/771`，`91/96` 次运行）的认领发生竞态，每 11 个 PR 就有 1 个重复（`25/279`，`9%`），单次烧掉 `23.9M` Token（`NL2RepoBench` 烧掉 `81.6M`）。

作者分两步加了五条朴素规则（见论文 6.2 节与附录 J）：

- `DOV`（快速 DM 派送 `D` + 首位认领所有权 `O` + 绑定提交的完成投票 `V`）：shell 和文件读写返回时立刻夹带未读私信；交付文件归首位认领者修改，其他人只测不写、有错发 DM；`main` 有提交后，全体活跃成员对同一 `main` commit 投完票即提前停机，新合并自动清空旧票。结果 `TB2.1` 重复 PR 从 `9%`（`25/279`）降到 `1%`（`2/142`），`66/96` 次 `TB2.1` 和 `191/231` 次 `NL2RepoBench` 靠投票收工，Token 分别省 `45%`（`23.9M` 到 `13.2M`）和 `35%`（`81.6M` 到 `52.8M`），得分无显著变化（`p >= 0.43`、`p >= 0.09`）。`TB2.1` 省下的 `10.7M` Token 里有 `9.1M`（`85%`）原本都烧在首次合进 `main` 之后——消融撤掉投票（`DO`）后，首次合并后的 `14,163` 次工具调用里只有 `390` 次（`2.8%`）在改代码或合并，`10,367` 次全在刷看板、发消息和傻等。
- `DOV+PS`（加站会分工 `P` + 闲置休眠 `S`）：动手前先只读看题，由 1 号 Worker 起草分配表，Harness 硬校验全员有安排、单文件唯一 builder、单 builder 最多一个 verifier，计划达成前拦截一切写文件、建 PR 和投票；多余人设为 `standby` 休眠，不算投票人，收到同伴 DM 才唤醒。加上后，计划外竞态认领在 `TB2.1` 掉到 `1/39`（`NL2RepoBench` 为 `58/3308` 即 `1.8%`），重复 PR 掉到 `0/137` 和 `7/2312`（`0.3%`）。任务窄的 `TB2.1` 有 `92/96` 个计划把人放进 `standby`（`78` 个为 1 写 + 1 测 + 2 休眠），Token 压到 `9.0M`（比基线省 `62%`）；大仓库 `NL2RepoBench` 有 `230/231` 个计划全员上阵，得分 `51.3%`、Token 保持 `53.0M`。

## 最小可运行示例：站会门控、所有权、快速 DM 派送与停止投票

下面这段零依赖 TypeScript 可直接在 Node v22.19.0（`node --experimental-strip-types`）跑通，覆盖 `DOV+PS` 和串行 fast-forward 集成。论文原实验里所有权 `O` 只写在提示词里、Harness 不硬拦越权写入；我这里多走一步，在 `openAndIntegratePR` 里把所有权冲突和过时基线一起做成确定性闸门：

```typescript
import assert from 'node:assert/strict';

export type WorkerRole = 'builder' | 'verifier' | 'env' | 'standby';
export type WorkerState = 'active' | 'standby' | 'stopped';

export interface PlanAssignment {
  workerId: string;
  role: WorkerRole;
  deliverables?: string[]; // 仅 builder 需要，每个交付文件只能归一个 builder
  verifiesWorker?: string; // 仅 verifier 需要，每个 builder 最多配一个 verifier
}

export interface DirectMessage {
  from: string;
  to: string;
  body: string;
}

export interface PullRequest {
  id: number;
  author: string;
  baseCommit: number;
  files: Record<string, string>;
}

export interface ToolResult<T = unknown> {
  result: T;
  urgentDMs: DirectMessage[]; // D 规则：shell/文件读写返回时优先顺带派送 DM
}

export class SwarmCoordinator {
  phase: 'standup' | 'running' | 'completed' = 'standup';
  mainCommit = 0; // 0 表示尚无任何集成提交
  readonly mainTree = new Map<string, string>();
  readonly workerStates = new Map<string, WorkerState>();
  readonly owners = new Map<string, string>(); // deliverable -> 首位认领的 owner
  readonly prs: PullRequest[] = [];
  readonly votes = new Map<string, number>(); // workerId -> 投票绑定的 mainCommit

  private readonly workerIds: string[];
  private readonly inboxes = new Map<string, DirectMessage[]>();
  private readonly seenClaims = new Map<string, Set<string>>();
  private readonly dmSendersSinceProposal = new Set<string>();
  private currentPlan: PlanAssignment[] | null = null;
  private planAgreements = new Set<string>();
  private nextPrId = 1;
  racingClaims = 0;

  constructor(workerIds: string[]) {
    this.workerIds = [...workerIds];
    for (const id of workerIds) {
      this.workerStates.set(id, 'active');
      this.inboxes.set(id, []);
      this.seenClaims.set(id, new Set());
    }
  }

  private assertRunning(action: string): void {
    if (this.phase === 'standup') {
      throw new Error(`standup_not_closed: "${action}" is blocked until the standup plan closes`);
    }
    if (this.phase === 'completed') {
      throw new Error(`swarm_completed: "${action}" rejected after completion vote`);
    }
  }

  private drainDMs(workerId: string): DirectMessage[] {
    const box = this.inboxes.get(workerId) ?? [];
    if (box.length === 0) return [];
    this.inboxes.set(workerId, []);
    return box;
  }

  // D + S 规则：禁止自发 DM 捷径；发私信给 standby 成员会唤醒它并纳入停止投票法定人数
  sendDM(from: string, to: string, body: string): void {
    if (from === to) {
      throw new Error('self_dm_rejected: worker cannot send direct messages to itself');
    }
    const inbox = this.inboxes.get(to);
    if (!inbox) throw new Error(`unknown_worker: ${to}`);
    inbox.push({ from, to, body });
    this.dmSendersSinceProposal.add(from);
    if (this.phase === 'running' && this.workerStates.get(to) === 'standby') {
      this.workerStates.set(to, 'active');
    }
  }

  // P 规则：站会提案校验（全员覆盖、单文件唯一 builder、单 builder 最多一个 verifier）
  proposePlan(proposer: string, assignments: PlanAssignment[]): void {
    if (this.phase !== 'standup') throw new Error('standup_already_closed');
    if (this.currentPlan && !this.dmSendersSinceProposal.has(proposer)) {
      throw new Error('revision_requires_prior_dm: send objection by DM before revising plan');
    }

    const assignedWorkers = new Set<string>();
    const fileBuilders = new Map<string, string>();
    const builderVerifiers = new Map<string, string>();

    for (const a of assignments) {
      if (!this.workerStates.has(a.workerId) || assignedWorkers.has(a.workerId)) {
        throw new Error(`invalid_or_duplicate_worker: ${a.workerId}`);
      }
      assignedWorkers.add(a.workerId);

      if (a.role === 'builder') {
        for (const file of a.deliverables ?? []) {
          if (fileBuilders.has(file)) {
            throw new Error(`duplicate_builder_for_file: "${file}" already owned by ${fileBuilders.get(file)}`);
          }
          fileBuilders.set(file, a.workerId);
        }
      }
      if (a.role === 'verifier' && a.verifiesWorker) {
        if (builderVerifiers.has(a.verifiesWorker)) {
          throw new Error(`duplicate_verifier_for_builder: "${a.verifiesWorker}" already has a verifier`);
        }
        builderVerifiers.set(a.verifiesWorker, a.workerId);
      }
    }

    if (assignedWorkers.size !== this.workerIds.length) {
      throw new Error('incomplete_plan: every worker must receive an assignment');
    }

    this.currentPlan = assignments;
    this.planAgreements = new Set([proposer]);
    this.dmSendersSinceProposal.clear();
  }

  agreePlan(workerId: string): boolean {
    if (this.phase !== 'standup' || !this.currentPlan) {
      throw new Error('no_active_plan');
    }
    this.planAgreements.add(workerId);
    if (this.planAgreements.size < this.workerIds.length) return false;

    // 站会达成一致：原子发布全部所有权认领并让 standby 成员进入休眠，消除起步竞态
    for (const a of this.currentPlan) {
      this.workerStates.set(a.workerId, a.role === 'standby' ? 'standby' : 'active');
      for (const file of a.deliverables ?? []) {
        this.owners.set(file, a.workerId);
        for (const id of this.workerIds) this.seenClaims.get(id)!.add(file);
      }
    }
    this.phase = 'running';
    return true;
  }

  // O 规则：计划外认领只认首位认领者，并统计尚未送达就重复认领的竞态次数
  claimDeliverable(workerId: string, file: string): { owner: string; isOwner: boolean; racing: boolean } {
    this.assertRunning('claimDeliverable');
    const existing = this.owners.get(file);
    const seen = this.seenClaims.get(workerId)!;
    if (existing && existing !== workerId) {
      const racing = !seen.has(file);
      if (racing) this.racingClaims += 1;
      seen.add(file);
      return { owner: existing, isOwner: false, racing };
    }
    this.owners.set(file, workerId);
    seen.add(file);
    return { owner: workerId, isOwner: true, racing: false };
  }

  // 模拟本地工具调用（如 shell/写文件）：返回时立刻夹带待处理 DM，减少无效空转
  runWorkTool<T>(workerId: string, action: string, fn: () => T): ToolResult<T> {
    this.assertRunning(action);
    if (this.workerStates.get(workerId) === 'standby') {
      throw new Error(`worker_on_standby: ${workerId} must stay idle until woken by DM`);
    }
    const result = fn();
    return { result, urgentDMs: this.drainDMs(workerId) };
  }

  // 共享工作区 + 串行 fast-forward 集成：拒绝越权覆写和过时基线，新集成清空旧停止投票
  openAndIntegratePR(
    author: string,
    baseCommit: number,
    files: Record<string, string>,
  ): ToolResult<{ prId: number; newCommit: number }> {
    this.assertRunning('openAndIntegratePR');
    if (this.workerStates.get(author) === 'standby') {
      throw new Error(`worker_on_standby: ${author} cannot open PR while asleep`);
    }

    for (const file of Object.keys(files)) {
      const owner = this.owners.get(file);
      if (owner && owner !== author) {
        throw new Error(`ownership_conflict: "${file}" is owned by ${owner}; send failing cases via DM instead`);
      }
    }

    if (baseCommit !== this.mainCommit) {
      throw new Error(
        `main_advanced_rebase_required: PR base is c${baseCommit}, main is c${this.mainCommit}; pull and reconcile first`,
      );
    }

    const pr: PullRequest = { id: this.nextPrId++, author, baseCommit, files };
    this.prs.push(pr);
    for (const [path, content] of Object.entries(files)) {
      this.mainTree.set(path, content);
    }
    this.mainCommit += 1;
    // V 规则关键点：main 一旦前进，旧提交上的全部完成投票立刻作废
    this.votes.clear();

    return {
      result: { prId: pr.id, newCommit: this.mainCommit },
      urgentDMs: this.drainDMs(author),
    };
  }

  // V 规则：完成投票绑定到当前 main commit；全体活跃成员对同一 commit 投赞成即停机省 Token
  voteComplete(workerId: string, commit: number): { completed: boolean; activeVoters: string[] } {
    this.assertRunning('voteComplete');
    if (this.mainCommit === 0) {
      throw new Error('no_integrated_contribution: cannot vote before main receives a commit');
    }
    if (commit !== this.mainCommit) {
      throw new Error(`stale_commit_vote: voted c${commit}, but main is at c${this.mainCommit}`);
    }
    if (this.workerStates.get(workerId) !== 'active') {
      throw new Error(`inactive_worker_cannot_vote: ${workerId}`);
    }

    this.votes.set(workerId, commit);
    const activeWorkers = this.workerIds.filter((id) => this.workerStates.get(id) === 'active');
    const allVoted = activeWorkers.every((id) => this.votes.get(id) === this.mainCommit);
    if (allVoted) {
      this.phase = 'completed';
    }
    return { completed: this.phase === 'completed', activeVoters: activeWorkers };
  }
}

// --- 本地自测：覆盖站会门控、所有权冲突、快速 DM 派送、FF-only 集成、投票作废与 standby 唤醒 ---
const swarm = new SwarmCoordinator(['w1', 'w2', 'w3', 'w4']);

// 1. 站会未结束前，任何写操作、集成或投票都会被 Harness 硬拦截
assert.throws(() => swarm.openAndIntegratePR('w1', 0, { 'parser.ts': 'v1' }), /standup_not_closed/);

// 2. 站会计划校验：拒绝给同一文件配两名 builder，以及自发 DM 捷径
assert.throws(
  () =>
    swarm.proposePlan('w1', [
      { workerId: 'w1', role: 'builder', deliverables: ['parser.ts'] },
      { workerId: 'w2', role: 'builder', deliverables: ['parser.ts'] },
      { workerId: 'w3', role: 'verifier', verifiesWorker: 'w1' },
      { workerId: 'w4', role: 'standby' },
    ]),
  /duplicate_builder_for_file/,
);
assert.throws(() => swarm.sendDM('w1', 'w1', 'fix my own bug'), /self_dm_rejected/);

// 3. 合理站会方案：w1 写 parser.ts，w2 独立验证 w1，w3/w4 休眠待命（省掉多余活跃成本）
swarm.proposePlan('w1', [
  { workerId: 'w1', role: 'builder', deliverables: ['parser.ts'] },
  { workerId: 'w2', role: 'verifier', verifiesWorker: 'w1' },
  { workerId: 'w3', role: 'standby' },
  { workerId: 'w4', role: 'standby' },
]);
assert.equal(swarm.agreePlan('w2'), false);
assert.equal(swarm.agreePlan('w3'), false);
assert.equal(swarm.agreePlan('w4'), true);
assert.equal(swarm.phase, 'running');

// 4. 尚无集成提交前禁止投票；休眠成员不得擅自跑工具
assert.throws(() => swarm.voteComplete('w1', 0), /no_integrated_contribution/);
assert.throws(() => swarm.runWorkTool('w3', 'shell', () => 'ls'), /worker_on_standby/);

// 5. w1 集成初版 parser.ts 到 main (c1)，w2 发现边界用例失败，不直接覆写而是发 DM 给 owner
const pr1 = swarm.openAndIntegratePR('w1', 0, { 'parser.ts': 'export const parse = (s: string) => s.trim();' });
assert.equal(pr1.result.newCommit, 1);
assert.throws(
  () => swarm.openAndIntegratePR('w2', 1, { 'parser.ts': 'competing version' }),
  /ownership_conflict/,
);
swarm.sendDM('w2', 'w1', 'failing test: parse("") should throw EmptyInputError');

// 6. D 规则：w1 在跑本地测试返回时立刻收到 w2 的 DM，无需等到下轮协调工具
const testRun = swarm.runWorkTool('w1', 'run_tests', () => 'local smoke ok');
assert.equal(testRun.urgentDMs.length, 1);
assert.match(testRun.urgentDMs[0].body, /EmptyInputError/);

// 7. 模拟计划外新增文件的竞态认领：w1 先认领 cli.ts，w2 未读到前重复认领被记为 racing
assert.deepEqual(swarm.claimDeliverable('w1', 'cli.ts'), { owner: 'w1', isOwner: true, racing: false });
assert.deepEqual(swarm.claimDeliverable('w2', 'cli.ts'), { owner: 'w1', isOwner: false, racing: true });
assert.equal(swarm.racingClaims, 1);

// 8. 投票绑定 commit：w2 投 c1 后，w1 提交 c2 会立刻清空旧投票；过时基线集成被拒
assert.equal(swarm.voteComplete('w2', 1).completed, false);
assert.throws(
  () => swarm.openAndIntegratePR('w1', 0, { 'parser.ts': 'stale base' }),
  /main_advanced_rebase_required/,
);
const pr2 = swarm.openAndIntegratePR('w1', 1, {
  'parser.ts': 'export const parse = (s: string) => { if (!s.trim()) throw new Error("EmptyInputError"); return s.trim(); };',
});
assert.equal(pr2.result.newCommit, 2);
assert.equal(swarm.votes.size, 0);
assert.throws(() => swarm.voteComplete('w1', 1), /stale_commit_vote/);

// 9. 唤醒一名 standby 成员（w3）补充抽检：被唤醒后计入活跃投票人，w4 仍休眠零消耗
swarm.sendDM('w2', 'w3', 'please verify cli edge cases on c2');
assert.equal(swarm.workerStates.get('w3'), 'active');
assert.equal(swarm.voteComplete('w1', 2).completed, false);
assert.equal(swarm.voteComplete('w2', 2).completed, false); // w3 尚未投票
const done = swarm.voteComplete('w3', 2);
assert.equal(done.completed, true);
assert.deepEqual(done.activeVoters, ['w1', 'w2', 'w3']);
assert.equal(swarm.phase, 'completed');
```

## 落地时容易踩的三个坑

### 坑一：以为“共享工作区”放哪都好，或者靠加锁防冲突

看到共享工作区在 `ProgramBench` 上把得分翻倍，很容易把所有并发 Agent 全塞进一个容器。可论文 6.1 节给出了明确反例：在 `TB2.1` 这类偏运维的终端任务上，扩到 `n = 8` 时独立容器反而反超共享工作区——`GLM-5.3-Flash` 是 `69.8%` 对 `61.5%`，`Qwen3.8-27B` 是 `53.1%` 对 `51.0%`；`Qwen3.5-9B` 在 `NL2RepoBench` 上也是独立容器更高（`10.8%` 对 `7.3%`）。多个 Agent 在同一容器里抢端口、装依赖、清临时文件，环境互踩会直接吃掉集成红利。

也别照搬传统分布式系统的悲观锁。Cursor 工程团队 2026 年 1 月复盘长程多 Agent 编码时踩过这个坑：最初让平等地位的 Agent 靠共享文件加锁自协调，结果模型握锁太久或崩溃忘释放，20 个 Agent 的吞吐拖成了 2 到 3 个；换成乐观并发后不卡死了，可缺少明确分工时 Agent 会集体变保守，只挑安全小改动磨洋工。后来拆出 Planner 和 Worker 划清职责，同时砍掉单点瓶颈的 Integrator 角色，让 Worker 自己解合并冲突，吞吐才拉起来。

### 坑二：加了停止投票，忘了防“集体误判提前收工”

论文附录 J.4 报了一个很真实的副作用：靠投票提前结束的 `TB2.1` 运行里，有 `18%`（`12/66`，`DOV`）和 `21%`（`15/72`，`DOV+PS`）停在了失败提交上；哪怕只剩 2 个活跃成员投票，这个比例也是 `20%`（`12/59`），和 4 人全员投票差不多。

如果 verifier 只是顺着 builder 的代码扫一眼就点赞，人多一样会集体误判。`DOV+PS` 的解法是让 verifier 先不看 builder 实现，自己独立推演边界条件再逐项对照，投票前必须列出查过的候选与理由，差异发 DM 退回 owner 修改。同时 Harness 把投票绑死在 `mainCommit` 上：只要有新合并，旧票立刻作废，且禁止对未提交进 `main` 的本地文件投票。

### 坑三：忽略共享底座瓶颈，盲目把并发从 4 路堆到 8 路、12 路

我们常盯着“每个 Agent 上下文独立”，忘了底下还共着同一个 `main` 分支、同一台测试机和同一套算力。`arXiv:2612.31265` 第 7 节测了开放式自动科研任务：12 个 `GPT-6.2-Sol` Agent 共享仓库、评测器和 4 核 CPU 时，单个 Agent 花在写代码、跑实验和验证上的时间从单 Agent 的 `84%` 跌到 `57%`（最后 10 分钟只剩 `33%`）；因 `main` 前进导致的合并拒收从 `n = 4` 的 `9%` 飙到 `n = 12` 的 `35%`，评测器繁忙拒收从 `2%` 涨到 `12%`；`12` 个 Agent 烧掉 `385M` 输入 Token（单 Agent 仅 `28M`），一半成员全程没产出过新高分。

到了固定算力的 GPU 微调任务（16 研究员小时 + 16 张 H200 小时）差距更直接：4 个蜂群 Agent 把 `54%` 到 `59%` 的时间耗在协调和 Git 操作上（单 Agent 仅 `9%`），最终在知识图谱查询和向量微调上全部输给单 Agent（`23.11` 对 `25.84`，`65.95` 对 `67.70`）。并发规模的上限由任务能拆出的独立模块数和底层合并、测试队列的承载力共同决定，多出来的并发位只会转成排队和重试成本。

## 小结

想让多 Agent 蜂群把算力转成累加产出，上并发之前先把这三件事落进 Harness：

- 先把单 Agent 优化到位并评估任务余量，前沿模型单上下文就能跑通、或连单 Worker 蜂群债都还不清的任务，别盲目开蜂群。
- 集成频繁的长任务用共享容器加独立 worktree 的串行 fast-forward 合并；环境易互踩的短任务保留容器隔离，别迷信悲观锁和单点审批者。
- 写代码前走一遍 Harness 硬门控的站会分工，文件锁给唯一 owner，多余成员放进 `standby` 休眠；未读 DM 挂在工具返回路径上即时派送，再用绑定 commit 的完成投票与独立核验收口，把空转 Token 省下来。

参考：

- [Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?（arXiv:2612.31265, 2026-12-18）](https://arxiv.org/abs/2612.31265)
- [What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems（arXiv:2612.28759, 2026-12-17）](https://arxiv.org/abs/2612.28759)
- [Scaling long-running autonomous coding — Cursor Engineering (2026-01-14)](https://cursor.com/blog/scaling-agents)
