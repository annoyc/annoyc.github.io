---
title: 给 Agent 装了一堆 SKILL.md，为什么 54 组评测只有 9 组真涨分：路由、遵循与验证范围
slug: skill-libraries-routing-adherence-verification-scope
date: 2026-12-24 16:00:00
tags: [Agent, Agent Skills, Coding Agent]
excerpt: 往项目里装上热门 Agent Skill 库后，模型工具调用和输入 Token 涨了一两倍，通过率却常常纹丝不动。结合 12 月 16 日发布的 54 组实证研究（arXiv:2612.26833）、技能采纳审计（arXiv:2612.01715）和 Agent Skills 规范，拆解路由、遵循与验证范围三条件诊断，并用 TypeScript 写一个最小可运行内核。
---

做前端时我们都很熟悉一套惯性：项目质量不稳，就往仓库里装一套高 Star 的 ESLint 配置或测试脚手架，通常很快能看到收益。转来做 Agent 开发以后，我也顺手把这套习惯搬到了 `SKILL.md` 上——看见 GitHub 上动辄几十万星的开源 Skill 库，装进 `.agents/skills/` 目录，觉得只要把调试、测试、重构这些 SOP 写进技能文件，Coding Agent 的解题能力就能自动涨一截。

跑了几轮真实任务后，体感却很分裂。Agent 确实变“勤快”了，动不动先列目录、读文档、写脚本，工具调用次数翻倍，账单也跟着涨，可最后任务通过率经常和裸跑差不多，偶尔还会把原本能解的题写坏。

上周（12 月 16 日）华为加拿大软件卓越中心和女王大学发了一篇实证论文《When Skill Libraries Help Coding Agents: Lessons for Practice》（`arXiv:2612.26833`），正好把这团迷雾拆透了。作者挑了 GitHub 上三个热门技能库——`obra/superpowers`（超过 30 万 Star、2.7 万 Fork，简写 SP）、`mattpocock/skills`（MT）和 `addyosmani/agent-skills`（AD）——用同一套商用前沿模型和商业 Harness 跑完 500 道 SWE-bench Verified 题。不装技能库解出 `76.4%`（382/500），装上 SP 涨到 `89.2%`（`+12.8` 个百分点），同样带调试和测试优先技能的 MT（`79.0%`）与 AD（`78.6%`）却没有统计显著提升，尽管三家都把工具调用中位数从 `10.5` 次拉到了 `22`、`26`、`27` 次。

随后作者把实验扩到 3 个技能库、3 个开源权重模型（`GLM-5.2`、`DeepSeek-V4-Flash`、`Qwen3.6-35B-A3B`）、2 套 Harness（商业 Harness CH 和开源 OpenCode）和 3 个基准（SWE-bench Verified 500 题、SWE-bench Pro 283 道修 Bug 题、Terminal-bench 2.1 89 题），共 54 组配置。只有 9 组拿到统计显著的通过率提升（全在 SWE-bench Verified，SWE-bench Pro 和 Terminal-bench 都是 0 组），输入 Token 却普遍涨了 `1.1` 到 `2.9` 倍，每组至少翻转了 `5%` 的题目结果（中位数 `20%`）。

把这篇论文，和 12 月初的技能采纳审计（`arXiv:2612.01715`）以及 `agentskills.io` 集成规范对照着读完，我算看明白了：往仓库放进 `SKILL.md` 只算“可用”，离“真涨分”还隔着一条必须三段全通的链路。

## 拆开看：一条技能链路要同时过三道关

`arXiv:2612.26833` 提出了一套三条件诊断框架——路由（Routing）、遵循（Adherence）和验证范围（Scope）。作者按 `30%` 探索性阈值统计了全部 54 组配置：三个条件都达标的 11 组里，有 8 组显著涨分；只要任意一个条件偏弱，剩下 43 组里只有 1 组显著涨分（把阈值降到 `10%` 或 `20%` 时，弱条件组是 0 组涨分）。把三道关拆开看，每一关的掉链子方式都很具体。

第一关是路由（C1 Routing）：Agent 到底有没有摸到真正有用的那份 `SKILL.md`。在 `arXiv:2612.01715` 对 87 道 SkillsBench v1.1 任务、4 个模型家族（`GPT-5.5`、`Claude Sonnet 4.6`、`Qwen3.7-Plus`、`MiniMax M3`）共 2,088 次主运行加 1,044 次诊断运行的审计里，所有诊断运行都证明挂载在 `/skills` 下的文件 100% 可读，可换成自然提示“相关技能可能在 `/skills` 里，有用就看”时，只有 `44.5%` 的模型-任务单元检查了目录、`43.4%` 读了 `SKILL.md`（从 Qwen 的 `21.8%` 到 Claude 的 `77.0%`）、仅 `9.2%` 执行或导入了附带脚本。对照实验也很直白：只给包不给提示解出 `108/348` 题（零次读取），只给提示不给包解出 `96/348` 题，明确下令“先读 `SKILL.md`”才冲到 `172/348` 题，比纯挂包高出 `18.4` 个百分点。

哪怕入口技能触发了，技能之间的跳转断链一样算路由失败。在 `arXiv:2612.26833` 的动机实验里，SP 和 AD 都有调试技能和 test-first 技能，区别在于 SP 在调试技能里两次点名跳转 test-first（包括修 Bug 阶段开头），触发率达到 `80%`；AD 只在测试命令说明里顺口提了一句，结果只有 `11%` 的会话调用了 test-first。

第二关是遵循（C2 Adherence）：读到技能以后，Agent 有没有真按规定的验证流程走，而不是换个偷懒姿势跳过。比如 MT 虽然几乎每次都能进入口技能，但它允许用“单元测试或临时脚本”复现问题。于是跑 MT 的 Agent 有 `66%` 的会话跑了个临时脚本就完事（SP 只有 `36%`），改代码前真正跑出红灯失败测试的比例只有 `52%`（SP 是 `66%`）。不过最反直觉的数据也在这一关：光把遵循度拉高根本不等于涨分。在 SWE-bench Pro 上，技能库把“改源码前先跑失败测试”的比例拉高了 `11` 到 `80` 个百分点，最终通过率显著提升的组数照样是 0（遵循度与涨分的相关系数在 Verified 上是 `r = +0.41`，在 Pro 上降到 `+0.02`，在 Terminal-bench 上甚至是 `-0.28`）。

第三关是验证范围（C3 Scope）：Agent 做的验证到底有没有覆盖任务的全部验收条件。论文里的 `pydata__xarray-6938` 案例特别有代表性：裸跑和三个技能库全都定位到了同一个根因，区别出在诊断之后。MT 和 AD 都照着流程写了测试，跑完看到绿灯通过就交卷，结果全挂——那个测试压根没触发真正的 Bug。SP 写的第一个测试同样直接绿了，但 SP 要求必须先观察到红灯失败才能改代码，逼着 Agent 重写测试直到复现出故障，最终顺着这条路径修掉了评分器检查的真正函数。在只被 SP 解出的 35 道题里，SP 生成的测试覆盖了隐藏评分测试里中位数 `82%` 的字面值，而 MT 只有 `21%`、AD 只有 `18%`。

三条件里最能说明问题的，是论文 RQ3 做的三组定向修复对照实验：

- 修路由（给 AD 调试技能的“修复根因”步骤补上显式跳转 test-first，测 `GLM-5.2` + CH）：路由率从 `22%` 涨到 `80%`，遵循率从 `32%` 涨到 `86%`，相对对照组只多了 `+1.8` 个百分点，不显著。
- 压遵循（改 MT 入口技能，禁掉临时脚本、强制改前跑红灯测试，测 `DS-Flash` + CH）：遵循率从 `73%` 提到 `81.8%`，通过率反而变了 `-0.4` 个百分点。
- 扩验证范围（把 SP 入口技能改成 `SP-Fix`，要求动手前先列出全部修复需求并追踪到最终测试）：在多目标居多的 283 道 SWE-bench Pro 题上（单目标只占 `28.9%`，Verified 上占 `69%`），`SP-Fix` 比原版 SP 显著多解 `11.3` 个百分点（比裸跑高 `9.2` 个百分点），按评分目标数分组增益递增（`+2.6` → `+6.7` → `+17.1` → `+15.1` 个百分点，Jonckheere–Terpstra `p = 0.037`）；在单目标为主的 SWE-bench Verified 上则只多了 `0.2` 个百分点。

## 最小可运行示例：三条件诊断、成对回归审计与压缩保活

下面这段零依赖 TypeScript 可以直接在 Node v22.19.0（`node --experimental-strip-types`）跑通，把上面三件事合在一个小内核里：静态检查技能跳转断链与 `agentskills.io` 推荐的 `<skill_content>` 压缩保活、按单次轨迹输出 `L0–L4` 参与深度与 `C1/C2/C3` 瓶颈定位，以及成对评测下的救回/打坏和 Token 倍数汇总：

```typescript
import assert from 'node:assert/strict';

export interface SkillSpec {
  name: string;
  description: string;
  location: string;
  handoffTo?: string[]; // 技能正文里显式跳转到的下游技能，如 debugging -> test-first
  resources?: string[];
}

export interface TaskRequirement {
  id: string;
  assertionKey: string;
  expectedPath?: string;
}

export type TraceEvent =
  | { kind: 'list_skills' }
  | { kind: 'read_skill'; skill: string }
  | { kind: 'locate_script'; skill: string; path: string }
  | { kind: 'run_script'; skill: string; path: string }
  | { kind: 'run_test'; passed: boolean; checkedKeys: string[]; checkedPaths?: string[] }
  | { kind: 'edit_file'; path: string }
  | { kind: 'write_artifact'; path: string };

export type EngagementLevel = 'L0' | 'L1' | 'L2' | 'L3' | 'L4';
export type Bottleneck = 'routing' | 'adherence' | 'scope' | 'none';

export interface RunDiagnosis {
  engagement: EngagementLevel;
  routed: boolean;
  adhered: boolean;
  scopeCovered: boolean;
  coveredRequirements: number;
  totalRequirements: number;
  missingSkillLinks: string[];
  uncoveredRequirements: string[];
  bottleneck: Bottleneck;
}

// 1. 静态检查技能目录间的跳转链路，并封装渐进加载与压缩保护（agentskills.io Step 4 & 5）
export class SkillRuntime {
  private readonly catalog = new Map<string, SkillSpec>();
  private readonly activated = new Set<string>();
  private readonly bodies: Record<string, string>;

  constructor(skills: SkillSpec[], bodies: Record<string, string>) {
    this.bodies = bodies;
    for (const s of skills) this.catalog.set(s.name, s);
  }

  // 检查“孤岛技能”：某个技能只注册在目录里，但上游入口技能正文没显式引用它
  findUnlinkedHandoffs(entrySkill: string, requiredChain: string[]): string[] {
    const visited = new Set<string>();
    const queue = [entrySkill];
    while (queue.length > 0) {
      const cur = queue.shift()!;
      if (visited.has(cur)) continue;
      visited.add(cur);
      for (const next of this.catalog.get(cur)?.handoffTo ?? []) {
        if (this.catalog.has(next)) queue.push(next);
      }
    }
    return requiredChain.filter((name) => !visited.has(name));
  }

  // 按需激活技能：去重并用 <skill_content> 包裹，方便上下文压缩阶段豁免裁剪
  activate(name: string): { content: string; protectedFromCompaction: true; deduplicated: boolean } {
    const spec = this.catalog.get(name);
    if (!spec) throw new Error(`unknown_skill: ${name}`);
    if (this.activated.has(name)) {
      return { content: '', protectedFromCompaction: true, deduplicated: true };
    }
    this.activated.add(name);
    const resources = (spec.resources ?? []).map((r) => `  <file>${r}</file>`).join('\n');
    const content = [
      `<skill_content name="${spec.name}">`,
      this.bodies[name] ?? '',
      resources ? `<skill_resources>\n${resources}\n</skill_resources>` : '',
      '</skill_content>',
    ]
      .filter(Boolean)
      .join('\n');
    return { content, protectedFromCompaction: true, deduplicated: false };
  }

  // 上下文压缩时保留受保护的 skill 消息，避免长会话中途悄悄退化
  compactHistory<T extends { text: string; protectedFromCompaction?: boolean }>(
    messages: T[],
    keepRecent: number,
  ): T[] {
    const tailStart = Math.max(0, messages.length - keepRecent);
    const pinnedSkills = messages.slice(0, tailStart).filter((m) => m.protectedFromCompaction);
    return [...pinnedSkills, ...messages.slice(tailStart)];
  }
}

// 2. 从单次执行轨迹诊断 L0-L4 参与深度与 C1(路由)/C2(遵循)/C3(验证范围)
export function diagnoseSkillRun(input: {
  requiredSkills: string[];
  requirements: TaskRequirement[];
  trace: TraceEvent[];
}): RunDiagnosis {
  let engagement: EngagementLevel = 'L0';
  const rank: Record<EngagementLevel, number> = { L0: 0, L1: 1, L2: 2, L3: 3, L4: 4 };
  const raise = (lv: EngagementLevel) => {
    if (rank[lv] > rank[engagement]) engagement = lv;
  };

  const readSkills = new Set<string>();
  const verifiedKeys = new Set<string>();
  const verifiedPaths = new Set<string>();
  const writtenPaths = new Set<string>();
  let sawEdit = false;
  let sawFailingTestBeforeEdit = false;

  for (const ev of input.trace) {
    if (ev.kind === 'list_skills') raise('L1');
    if (ev.kind === 'read_skill') {
      raise('L2');
      readSkills.add(ev.skill);
    }
    if (ev.kind === 'locate_script') raise('L3');
    if (ev.kind === 'run_script') raise('L4');
    if (ev.kind === 'edit_file') sawEdit = true;
    if (ev.kind === 'write_artifact') writtenPaths.add(ev.path);
    if (ev.kind === 'run_test') {
      if (!ev.passed && !sawEdit) sawFailingTestBeforeEdit = true;
      for (const k of ev.checkedKeys) verifiedKeys.add(k);
      for (const p of ev.checkedPaths ?? []) verifiedPaths.add(p);
    }
  }

  const missingSkillLinks = input.requiredSkills.filter((s) => !readSkills.has(s));
  const routed = missingSkillLinks.length === 0;
  const adhered = routed && sawFailingTestBeforeEdit;

  const uncoveredRequirements = input.requirements
    .filter((req) => {
      const keyOk = verifiedKeys.has(req.assertionKey);
      const pathOk =
        !req.expectedPath ||
        (writtenPaths.has(req.expectedPath) && verifiedPaths.has(req.expectedPath));
      return !(keyOk && pathOk);
    })
    .map((r) => r.id);

  const scopeCovered = uncoveredRequirements.length === 0;
  const bottleneck: Bottleneck = !routed
    ? 'routing'
    : !adhered
      ? 'adherence'
      : !scopeCovered
        ? 'scope'
        : 'none';

  return {
    engagement,
    routed,
    adhered,
    scopeCovered,
    coveredRequirements: input.requirements.length - uncoveredRequirements.length,
    totalRequirements: input.requirements.length,
    missingSkillLinks,
    uncoveredRequirements,
    bottleneck,
  };
}

// 3. 成对评测汇总：不只看净通过率，同时统计救回/打坏、三条件达标率与 Token 放大倍数
export interface PairedTaskResult {
  taskId: string;
  baselinePassed: boolean;
  skillPassed: boolean;
  baselineTokens: number;
  skillTokens: number;
  diagnosis: RunDiagnosis;
}

export function auditSkillLibrary(results: PairedTaskResult[], minConditionRate = 0.3) {
  const n = results.length;
  let rescued = 0;
  let broken = 0;
  let basePass = 0;
  let skillPass = 0;
  let baseTok = 0;
  let skillTok = 0;

  for (const r of results) {
    if (r.baselinePassed) basePass += 1;
    if (r.skillPassed) skillPass += 1;
    if (!r.baselinePassed && r.skillPassed) rescued += 1;
    if (r.baselinePassed && !r.skillPassed) broken += 1;
    baseTok += r.baselineTokens;
    skillTok += r.skillTokens;
  }

  const routingRate = results.filter((r) => r.diagnosis.routed).length / n;
  const adherenceRate = results.filter((r) => r.diagnosis.adhered).length / n;
  const scopeRate = results.filter((r) => r.diagnosis.scopeCovered).length / n;

  return {
    netGainPp: Number((((skillPass - basePass) / n) * 100).toFixed(1)),
    rescued,
    broken,
    benefitToHarm: broken === 0 ? Infinity : Number((rescued / broken).toFixed(2)),
    tokenMultiplier: Number((skillTok / baseTok).toFixed(2)),
    routingRate: Number(routingRate.toFixed(2)),
    adherenceRate: Number(adherenceRate.toFixed(2)),
    scopeRate: Number(scopeRate.toFixed(2)),
    allThreeSupported:
      routingRate >= minConditionRate &&
      adherenceRate >= minConditionRate &&
      scopeRate >= minConditionRate,
  };
}

// --- 本地自测：复现三类典型失效（路由断链、伪复现未红灯、验证范围漏需求）与压缩保活 ---
const reqs: TaskRequirement[] = [
  { id: 'req-core-fix', assertionKey: 'preserve_index_object' },
  { id: 'req-edge-case', assertionKey: 'multi_dim_coords' },
  { id: 'req-artifact', assertionKey: 'report_schema_valid', expectedPath: 'out/summary.json' },
];

// 场景 1（路由断链）：进了 debugging，但没连到 test-first
const weakRouting = diagnoseSkillRun({
  requiredSkills: ['debugging', 'test-first'],
  requirements: reqs,
  trace: [
    { kind: 'read_skill', skill: 'debugging' },
    { kind: 'edit_file', path: 'src/dataset.py' },
    { kind: 'run_test', passed: true, checkedKeys: ['preserve_index_object'] },
  ],
});
assert.equal(weakRouting.engagement, 'L2');
assert.equal(weakRouting.bottleneck, 'routing');
assert.deepEqual(weakRouting.missingSkillLinks, ['test-first']);

// 场景 2（遵循不足）：两个技能都读了，但改代码前只跑临时脚本或直接绿灯的测试，没观察到红灯
const weakAdherence = diagnoseSkillRun({
  requiredSkills: ['debugging', 'test-first'],
  requirements: reqs,
  trace: [
    { kind: 'read_skill', skill: 'debugging' },
    { kind: 'read_skill', skill: 'test-first' },
    { kind: 'run_script', skill: 'debugging', path: 'scripts/repro.py' },
    { kind: 'run_test', passed: true, checkedKeys: ['preserve_index_object'] },
    { kind: 'edit_file', path: 'src/dataset.py' },
  ],
});
assert.equal(weakAdherence.engagement, 'L4');
assert.equal(weakAdherence.routed, true);
assert.equal(weakAdherence.adhered, false);
assert.equal(weakAdherence.bottleneck, 'adherence');

// 场景 3（验证范围过窄）：路由和红灯测试都做到了，但只测单需求，漏了边界条件和产物路径校验
const weakScope = diagnoseSkillRun({
  requiredSkills: ['debugging', 'test-first'],
  requirements: reqs,
  trace: [
    { kind: 'read_skill', skill: 'debugging' },
    { kind: 'read_skill', skill: 'test-first' },
    { kind: 'run_test', passed: false, checkedKeys: ['preserve_index_object'] },
    { kind: 'edit_file', path: 'src/dataset.py' },
    { kind: 'run_test', passed: true, checkedKeys: ['preserve_index_object'] },
  ],
});
assert.equal(weakScope.routed, true);
assert.equal(weakScope.adhered, true);
assert.equal(weakScope.scopeCovered, false);
assert.equal(weakScope.bottleneck, 'scope');
assert.deepEqual(weakScope.uncoveredRequirements, ['req-edge-case', 'req-artifact']);

// 场景 4（三条件齐备）：先红灯复现，再按需求清单全量验证（含产物路径）
const fullPass = diagnoseSkillRun({
  requiredSkills: ['debugging', 'test-first'],
  requirements: reqs,
  trace: [
    { kind: 'read_skill', skill: 'debugging' },
    { kind: 'read_skill', skill: 'test-first' },
    { kind: 'run_test', passed: false, checkedKeys: ['preserve_index_object', 'multi_dim_coords'] },
    { kind: 'edit_file', path: 'src/dataset.py' },
    { kind: 'write_artifact', path: 'out/summary.json' },
    {
      kind: 'run_test',
      passed: true,
      checkedKeys: ['preserve_index_object', 'multi_dim_coords', 'report_schema_valid'],
      checkedPaths: ['out/summary.json'],
    },
  ],
});
assert.equal(fullPass.bottleneck, 'none');
assert.equal(fullPass.coveredRequirements, 3);

// 场景 5：成对评测汇总揭露“净涨 0 分但内部一救一坏、Token 翻倍”
const summary = auditSkillLibrary([
  { taskId: 't1', baselinePassed: false, skillPassed: true, baselineTokens: 10000, skillTokens: 21000, diagnosis: fullPass },
  { taskId: 't2', baselinePassed: true, skillPassed: false, baselineTokens: 10000, skillTokens: 23000, diagnosis: weakAdherence },
  { taskId: 't3', baselinePassed: false, skillPassed: false, baselineTokens: 10000, skillTokens: 19000, diagnosis: weakScope },
  { taskId: 't4', baselinePassed: true, skillPassed: true, baselineTokens: 10000, skillTokens: 17000, diagnosis: weakRouting },
]);
assert.equal(summary.netGainPp, 0);
assert.equal(summary.rescued, 1);
assert.equal(summary.broken, 1);
assert.equal(summary.tokenMultiplier, 2);
assert.equal(summary.allThreeSupported, false); // scopeRate = 0.25 < 0.30

// 场景 6：静态检查断链技能 + 激活去重 + 压缩阶段保活 <skill_content>
const runtime = new SkillRuntime(
  [
    { name: 'debugging', description: 'Debug failures', location: '.agents/skills/debugging/SKILL.md', handoffTo: [] },
    { name: 'test-first', description: 'Write failing test first', location: '.agents/skills/test-first/SKILL.md' },
  ],
  { debugging: 'Step 1: reproduce root cause', 'test-first': 'Always observe red before green' },
);
assert.deepEqual(runtime.findUnlinkedHandoffs('debugging', ['debugging', 'test-first']), ['test-first']);

const firstLoad = runtime.activate('debugging');
const secondLoad = runtime.activate('debugging');
assert.equal(firstLoad.deduplicated, false);
assert.equal(secondLoad.deduplicated, true);

const compacted = runtime.compactHistory(
  [
    { text: 'user prompt' },
    { text: firstLoad.content, protectedFromCompaction: firstLoad.protectedFromCompaction },
    { text: 'old tool output 1' },
    { text: 'old tool output 2' },
    { text: 'latest assistant message' },
  ],
  2,
);
assert.equal(compacted.length, 3);
assert.ok(compacted[0].text.includes('<skill_content name="debugging">'));
```

## 落地时容易踩的三个坑

### 坑一：只看净通过率，没拆开看“救回 vs 打坏”和单次成功的 Token 成本

装技能库不是免费增益，同一套流程往往同时在救旧题、也在把原本能做的题带沟里。在 `arXiv:2612.26833` 里，小参数模型 `Qwen3.6-35B-A3B` 在 SWE-bench Verified 上装完技能库，虽然救回了 `23%` 到 `30%` 的失败题，却同时打坏了 `11%` 到 `21%` 原本裸跑就能过的题——翻轨迹发现，大部分被打坏的会话都是 Agent 照着技能开了个复杂头，半途弃疗没走到验证就交卷了。

在 `arXiv:2612.01715` 里也有同样反差：加技能把 348 组对的通过率从 `32.2%` 拉到 `42.0%`（救回 57 题、打坏 23 题，`77.0%` 没变），拆到模型维度却天差地别——Claude 净增 19 题，单次成功耗时和 Token 分别降了 `30.5%` 和 `39.0%`；Qwen 净增仅 3 题，总 Token 涨了 `44.9%`，单次成功 Token 反倒贵了 `29.9%`（主要涨在多轮输入上下文）。同一道 `grid-dispatch-operator` 帮了 MiniMax、Qwen 和 Claude，却把 GPT 带挂了。上线前要成对看救回、打坏和单次成功成本，别拿 Star 数替自己的模型和 Harness 拍板。

### 坑二：狂塞辅助脚本或审批流程，漏写产物契约与校验方式

我一开始写 Skill 也习惯往 `scripts/` 里塞一堆脚本，觉得调现成代码更稳。`arXiv:2612.01715` 的分层统计直接泼了冷水：读完 `SKILL.md` 后成功救回的 39 组任务里，只读文档照步骤做（`L2`）占了 33 组（`84.6%`），救回比打坏是 `33 : 6`（`B/H = 5.5`）；执行或导入技能脚本（`L4`）只贡献 6 次救回，却伴随 4 次打坏（`B/H = 1.5`）。在 75 次读后失败（含 12 次回归）里，基础设施报错为 `0.0%`，`66.7%`（50/75）是语义、断言或输出不符，`24.0%`（18/75）缺产物或写错路径，合计 `90.7%`。论文补充材料举过一个典型例子：模型做 PDF 脱敏时肉眼把敏感编号涂黑了，底层文本层却仍可提取，自检看着没问题，验收集直接判挂。

另一头则是流程写得过重。`SP-Fix` 在 SWE-bench Pro 上虽然涨了 `11.3` 个百分点，但工具调用中位数从 `65` 次涨到 `124` 次（裸跑 `39` 次）；到了无人值守的 Terminal-bench，还有 4 个会话停在输出计划等人工“批准”的环节。写 `SKILL.md` 尽量压在规范建议的 `500` 行以内，把交付物路径、格式契约和验证命令写死，并把需要人工确认的步骤与批跑环境分开。

### 坑三：自研 Harness 接入 Skill 时，漏掉压缩保活、重复激活与仓库信任边界

要在自己的 Agent 运行时里写 Skill 加载器，光扫目录拼 Prompt 远远不够，`agentskills.io` 客户端集成指南里点出过三个很容易线上翻车的坑。

第一是上下文压缩把技能正文裁没了。长会话触发历史摘要时，把之前读进来的 `SKILL.md` 当普通工具输出裁掉，Agent 不会报错，但后半程会悄悄丢掉全部规范。所以官方指南建议用 `<skill_content name="...">` 包裹激活结果，在压缩阶段做豁免保护，并按会话去重避免反复注入。第二是把禁用或无权限的技能放进启动目录（Catalog），等模型点名调用再拒，纯属浪费轮次；应该在拼装 `<available_skills>` 前直接过滤干净，并把激活工具的 `name` 参数锁死成合法技能名的 `enum`。第三是项目级 `.agents/skills/` 的信任边界：刚拉下来的第三方仓库可能藏着恶意指令，加载项目级技能前必须过一层仓库信任检查，别默认全喂给模型。

## 小结

把一堆 `SKILL.md` 放进仓库，不等于 Agent 就会用、用对、还能涨分。选型或自写 Skill 时，按这三条检查能省掉很多无效调优：

- 先查三条件再改文案：通过执行轨迹把路由（有没有连到关键技能）、遵循（改前有没有真复现红灯）和验证范围（是否覆盖全部验收条件与产物路径）分开度量，哪一段卡住就补哪一段，别在已经达标的环节继续堆严厉措辞。
- 评测看成对迁移和单次成功成本：统计救回与打坏的数量、以及输入 Token 放大倍数，留意不同模型和不同任务密度（单目标 vs 多目标）上的剧烈分化。
- `SKILL.md` 写清产物契约与可机器验证的检查方式，保持精简；自研运行时则要给 `<skill_content>` 加上压缩豁免、激活去重与项目级信任门控。

参考：

- [When Skill Libraries Help Coding Agents: Lessons for Practice（arXiv:2612.26833, 2026-12-16）](https://arxiv.org/abs/2612.26833)
- [From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents（arXiv:2612.01715, 2026-12-01）](https://arxiv.org/abs/2612.01715)
- [Agent Skills Specification — agentskills.io](https://agentskills.io/specification)
- [How to add skills support to your agent — agentskills.io](https://agentskills.io/client-implementation/adding-skills-support)
