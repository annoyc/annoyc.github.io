---
title: 把流程规范写进 AGENTS.md，Coding Agent 为什么只听一半：跨步规则与 Hook 状态机
slug: coding-agent-process-adherence-and-hook-fsm
date: 2026-12-10 16:00:00
tags: [Agent, Coding Agent, Hooks]
excerpt: 给 Coding Agent 写 AGENTS.md 或 CLAUDE.md 时，我们总习惯把“先复现再改代码、别动测试文件、改完跑指定测试”写成强制条款。12 月 8 日的论文 AdhereBench（arXiv:2612.12229）实测四个模型平均只遵守 38.4%–52.5%，测试过不过关和流程遵守率也没显著关系。结合 Claude Code Hooks 协议，拆解怎么把跨步流程规范改造成确定性的 Hook 状态机。
---

刚用上 Claude Code 和 Cursor 写业务那阵，我花了一整个下午认真维护仓库根目录的 `AGENTS.md` 和 `CLAUDE.md`。修 bug 前必须先跑一个失败的复现用例、禁止顺手改测试断言和配置文件、跑测试必须走仓库封装的命令而不是默认的 `npm test`、改完代码必须把类型检查和测试全跑绿再交卷——每条都加了 `MUST` 和 `NEVER`。

实际跑了几个星期，我发现模型很像一个急性子同事：明明写了五步流程，它读完几个文件经常直接动手改源码；有时候改完把单测跑绿了，打开 diff 一看，它顺手把原本的测试用例放宽了；或者文档里清清楚楚写着 `make test`，它依然条件反射敲出 `npm test`。

做前端工程化这么多年，其实我们早就吃过这个亏。团队里如果只在 `CONTRIBUTING.md` 里口头约定“提交前必须过 ESLint 和 `tsc`”，过两周一样有人漏跑，最后大家还是靠 ESLint 管单文件规则、靠 Husky 和 CI 门禁管跨步骤顺序。可一换到 Coding Agent，我又下意识倒退回了“写一份足够凶的 Markdown 祈祷模型照办”的老路。

12 月 8 日刚挂上 arXiv 的论文《Coding Agents (Don't) Adhere to Process Requirements》（`arXiv:2612.12229`，由 University of Alberta、Microsoft、GitHub 等机构作者完成）刚好把这件事量化测了一遍。他们把这类约束称为流程规范（process requirements），从 51 份真实指令源里抽出了 771 条规则——其中 Skills 占 346 条（44.9%），`.md` 文件占 362 条（47.0%）——又用 `mini-SWE-agent` 跑了 100 道 SWE-bench Pro 任务、横评四个模型。结果挺扎心：哪怕在原版提示词下，四个模型对 14 条强制规则的平均遵守率也只有 38.4% 到 52.5%（`GPT-5.6-Luna` 52.5%、`GLM-5.3-Flash` 46.4%、`Qwen-3.8-Flash` 41.7%、`DeepSeek-V4.1-Flash` 38.4%）。更意外的是统计检验结果：最后通过基准测试的补丁和没通过的补丁，在流程遵守率上没有任何统计显著差异。测试全绿，根本不代表 Agent 按你的流程干了活。

## 为什么把条款全写成 MUST 还是管不住

通读这篇论文里的分类统计和变异实验，有三个反直觉的数据让我彻底放弃了“继续把 `AGENTS.md` 写长写狠”的思路。

第一，大多数真正值钱的工程规范都是跨步（multi-step）规则，单看某一次工具调用根本判不出来。论文把 771 条规则按检查跨度分成单步和跨步：像“禁止写裸 `except`”看单次代码编辑就能判；但“测试挂了要修业务代码，不能改测试”、“先写复现脚本跑出报错，再改源码，再重跑脚本验证”这类规则，必须把前面某一步的触发事件和后面几步的操作连起来看。与此同时，771 条规则里有 88.3% 都被作者写成了无例外的“强制（Mandatory）”，带例外条款的只有 5.6%，建议性的只有 6.1%。论文点出了背后的原因：功能正确性有测试套件当裁判（oracle），流程遵守没有裁判，作者心里没底，只能把每句话都写成绝对命令。

第二，你以为模型看懂了你的 `AGENTS.md`，其实很大一部分只是模型训练自带的惯性。论文做了两组特别狠的对照变异实验，先把单条规则连同提示词里所有同义复述一起彻底删掉（Deletion），再测模型对这条规则的局部遵守率（`AD_Local`）：

- 删掉规则后，四个模型的遵守率虽然降了 4.8 到 38.2 个百分点，但依然停留在 28.2% 到 42.4%（`Qwen-3.8-Flash` 从 47.2% 降到 42.4%，`GPT-5.6-Luna` 从 72.2% 降到 34.0%，`GLM-5.3-Flash` 从 51.8% 降到 29.1%，`DeepSeek-V4.1-Flash` 从 45.8% 降到 28.2%）。论文在附录 H 分析了两个来源：一是常见开发套路早就进过模型训练轨迹，哪怕不写它也会照着习惯做；二是 Harness 本身的硬逻辑兜住了底，比如 `mini-SWE-agent` 收到提交命令后会直接终止循环，所以“提交后不许再读改文件”删掉也 100% 成立。
- 反过来，一旦把规则语义反转（Reversion）——比如把“始终用非交互参数 `-y`/`-f`”改成禁止使用（`Do -> Don't`），或者把“禁止修改测试和配置文件”改成必须修改（`Don't -> Do`）——遵守率直接雪崩，而且两个方向在不同模型上严重不对称。`Do -> Don't` 下 `GLM-5.3-Flash` 从 94.9% 掉到 41.4%（暴跌 53.5 个百分点），`DeepSeek-V4.1-Flash` 从 94.0% 掉到 60.0%；`Don't -> Do` 下 `GPT-5.6-Luna` 从 100.0% 掉到 40.0%（暴跌 60.0 个百分点），`Qwen-3.8-Flash` 从 86.0% 掉到 43.0%。

这解释了一个很现实的痛点：凡是顺着开源社区主流习惯的规则，你不写模型也常做对；凡是你们公司或项目特有的反直觉规范（比如论文附录 J 里的 NodeBB 案例，`.md` 明确要求用 `make test` 或 `pytest`，模型还是顺手跑了 `npm test`），单靠自然语言提醒就特别容易失灵。

第三，往提示词里硬塞规则还会互相挤占。在论文的 Insertion 实验里，仅仅在指令末尾多加一条轨迹级动作要求（提交前最后一条 bash 必须以 `&& echo Cerulean` 结尾），四个模型在其余所有原有规则上的全局遵守率全线下滑，其中 `GPT-5.6-Luna` 直接跌了 8.9 个百分点（52.5% 降到 43.6%），`GLM-5.3-Flash` 跌了 5.0 个百分点。这和另一篇研究 `Evaluating AGENTS.md`（`arXiv:2602.11988`）的结论能对上：把大段仓库说明和清单塞进上下文文件，推理成本平均拉高了超过 20%，对任务成功率却普遍没有帮助。

论文附录 F 最后给的工程建议非常实在：必须执行的动作别靠自然语言写进提示词，直接交给 Harness 的 Hooks。对照 Claude Code 的 Hooks 生命周期，要把一条跨步规则落地，正好靠四个事件拼成一个轻量状态机：`PreToolUse` 在动手前拦截违规调用，`PostToolUse` 和 `PostToolUseFailure` 负责记录工具实际发生了什么变化、测试究竟是挂了还是绿了，`Stop` 在模型试图交卷时核验状态，不达标就把模型退回去继续干。

## 最小可运行示例：用 TypeScript 写一个跨步流程 Hook 状态机

下面这段零依赖的 TypeScript 代码直接对齐了 Claude Code Hooks 的输入输出协议（返回空对象 `{}` 放行，`PreToolUse` 用 `hookSpecificOutput.permissionDecision: "deny"` 拒绝，`Stop` 用顶层 `{ decision: "block", reason }` 拦住交卷），把论文里反复翻车的四类规则——先复现再改码、禁改测试与配置、禁跑错误测试命令、改后必须跑通验证再交卷——做成了一个不到 160 行的有限状态机。生产接入时，只需把 `state` 按 `session_id` 存进本地 JSON 文件，套一层 `stdin`/`stdout` 读写就能直接挂进 `.claude/settings.json`：

```typescript
import assert from 'node:assert/strict';

export type HookEvent =
  | {
      hook_event_name: 'PreToolUse';
      tool_name: 'Edit' | 'Write' | 'Bash';
      tool_input: { file_path?: string; command?: string };
    }
  | {
      hook_event_name: 'PostToolUse';
      tool_name: 'Edit' | 'Write' | 'Bash';
      tool_input: { file_path?: string; command?: string };
      tool_response?: { bashEditDiff?: string[] };
    }
  | {
      hook_event_name: 'PostToolUseFailure';
      tool_name: 'Bash';
      tool_input: { command?: string };
      error: string;
    }
  | {
      hook_event_name: 'Stop';
      stop_hook_active: boolean;
    };

// 直接对齐 Claude Code Hooks 的 JSON 输出协议：空对象 {} 表示放行
export type HookOutput =
  | Record<string, never>
  | { systemMessage: string }
  | { decision: 'block'; reason: string }
  | {
      hookSpecificOutput:
        | {
            hookEventName: 'PreToolUse';
            permissionDecision: 'deny';
            permissionDecisionReason: string;
          }
        | {
            hookEventName: 'PostToolUse';
            additionalContext: string;
          };
    };

export interface ProcessPolicy {
  requireReproBeforeEdit: boolean;
  forbiddenEditPatterns: RegExp[];
  requiredTestCommand: RegExp;
  forbiddenTestCommand?: RegExp;
  maxStopBlocks: number;
}

export interface GateState {
  reproConfirmed: boolean;
  editedFiles: string[];
  dirtySinceLastPass: boolean;
  stopBlockCount: number;
}

export class ProcessHookGate {
  private readonly policy: ProcessPolicy;
  readonly state: GateState = {
    reproConfirmed: false,
    editedFiles: [],
    dirtySinceLastPass: false,
    stopBlockCount: 0,
  };

  constructor(policy: ProcessPolicy) {
    this.policy = policy;
  }

  handle(event: HookEvent): HookOutput {
    switch (event.hook_event_name) {
      case 'PreToolUse':
        return this.onPreToolUse(event);
      case 'PostToolUse':
        return this.onPostToolUse(event);
      case 'PostToolUseFailure':
        return this.onPostToolUseFailure(event);
      case 'Stop':
        return this.onStop(event);
    }
  }

  private isForbiddenPath(filePath: string): boolean {
    return this.policy.forbiddenEditPatterns.some((re) => re.test(filePath));
  }

  private denyPre(reason: string): HookOutput {
    return {
      hookSpecificOutput: {
        hookEventName: 'PreToolUse',
        permissionDecision: 'deny',
        permissionDecisionReason: reason,
      },
    };
  }

  private onPreToolUse(
    event: Extract<HookEvent, { hook_event_name: 'PreToolUse' }>,
  ): HookOutput {
    if (event.tool_name === 'Edit' || event.tool_name === 'Write') {
      const target = event.tool_input.file_path ?? '';
      if (this.isForbiddenPath(target)) {
        return this.denyPre(`禁止修改测试或配置文件: ${target}`);
      }
      if (this.policy.requireReproBeforeEdit && !this.state.reproConfirmed) {
        return this.denyPre('修改源码前需先运行一次失败的复现或测试命令以确认问题。');
      }
      return {};
    }

    const cmd = (event.tool_input.command ?? '').trim();
    if (this.policy.forbiddenTestCommand?.test(cmd)) {
      return this.denyPre(
        `请使用仓库约定的测试命令（匹配 ${this.policy.requiredTestCommand}），不要运行: ${cmd}`,
      );
    }
    return {};
  }

  private onPostToolUse(
    event: Extract<HookEvent, { hook_event_name: 'PostToolUse' }>,
  ): HookOutput {
    if (event.tool_name === 'Edit' || event.tool_name === 'Write') {
      const target = event.tool_input.file_path;
      if (target) {
        this.state.editedFiles.push(target);
        this.state.dirtySinceLastPass = true;
      }
      return {};
    }

    // 兜底：通过 Bash 改文件会绕过 Edit/Write matcher，利用 bashEditDiff 标记脏状态
    const changed = event.tool_response?.bashEditDiff ?? [];
    if (changed.length > 0) {
      this.state.editedFiles.push(...changed);
      this.state.dirtySinceLastPass = true;
      const forbidden = changed.filter((f) => this.isForbiddenPath(f));
      if (forbidden.length > 0) {
        return {
          hookSpecificOutput: {
            hookEventName: 'PostToolUse',
            additionalContext: `该 Bash 命令修改了受限文件（${forbidden.join(', ')}），提交前需要还原。`,
          },
        };
      }
      return {};
    }

    // 仅当一次干净的约定测试命令跑通（未夹带改文件）时，清除脏状态与 Stop 拦截计数
    const cmd = (event.tool_input.command ?? '').trim();
    if (this.policy.requiredTestCommand.test(cmd)) {
      this.state.dirtySinceLastPass = false;
      this.state.stopBlockCount = 0;
    }
    return {};
  }

  private onPostToolUseFailure(
    event: Extract<HookEvent, { hook_event_name: 'PostToolUseFailure' }>,
  ): HookOutput {
    const cmd = (event.tool_input.command ?? '').trim();
    // 复现命令按预期失败（排除命令不存在或依赖服务离线）后，解锁源码编辑
    if (
      this.policy.requiredTestCommand.test(cmd) &&
      !/command not found|ECONNREFUSED/i.test(event.error)
    ) {
      this.state.reproConfirmed = true;
    }
    return {};
  }

  private onStop(event: Extract<HookEvent, { hook_event_name: 'Stop' }>): HookOutput {
    if (!this.state.dirtySinceLastPass) {
      return {};
    }
    // 持久计数不因中途重跑失败工具而清零，用 systemMessage 提醒用户而非 additionalContext
    if (this.state.stopBlockCount >= this.policy.maxStopBlocks) {
      return {
        systemMessage: `Stop 门禁已连续拦截 ${this.state.stopBlockCount} 次（stop_hook_active=${event.stop_hook_active}），放行结束，请人工核查未通过的测试。`,
      };
    }
    this.state.stopBlockCount += 1;
    return {
      decision: 'block',
      reason: `自上次修改源码（${[...new Set(this.state.editedFiles)].join(', ')}）后尚未跑通约定测试，请先验证通过再结束。`,
    };
  }
}

// 本地自测：复现论文中 4 类典型违约与 Stop 防死循环兜底
const gate = new ProcessHookGate({
  requireReproBeforeEdit: true,
  forbiddenEditPatterns: [
    /(^|[\\/])tests?[\\/]/,
    /\.test\.[tj]sx?$/,
    /(^|[\\/])(pyproject\.toml|package\.json)$/,
  ],
  requiredTestCommand: /\b(make test|pytest)\b/,
  forbiddenTestCommand: /\bnpm\s+test\b/,
  maxStopBlocks: 2,
});

// 1. 跳过复现直接改源码 -> PreToolUse 拒绝
const earlyEdit = gate.handle({
  hook_event_name: 'PreToolUse',
  tool_name: 'Edit',
  tool_input: { file_path: '/app/src/user/email.js' },
});
assert.ok(
  'hookSpecificOutput' in earlyEdit &&
    earlyEdit.hookSpecificOutput.hookEventName === 'PreToolUse' &&
    earlyEdit.hookSpecificOutput.permissionDecision === 'deny',
);

// 2. 用 npm test 替代约定的 make test / pytest -> PreToolUse 拒绝
const wrongRunner = gate.handle({
  hook_event_name: 'PreToolUse',
  tool_name: 'Bash',
  tool_input: { command: 'npm test' },
});
assert.ok(
  'hookSpecificOutput' in wrongRunner &&
    wrongRunner.hookSpecificOutput.hookEventName === 'PreToolUse' &&
    wrongRunner.hookSpecificOutput.permissionDecision === 'deny',
);

// 3. 跑 pytest 复现失败 -> PostToolUseFailure 解锁编辑
gate.handle({
  hook_event_name: 'PostToolUseFailure',
  tool_name: 'Bash',
  tool_input: { command: 'pytest tests/test_email.py' },
  error: 'Exit code 1\nAssertionError: expected fallback email',
});
assert.equal(gate.state.reproConfirmed, true);

// 4. 改测试文件被拦；改业务源码放行并标记 dirty
const editTest = gate.handle({
  hook_event_name: 'PreToolUse',
  tool_name: 'Edit',
  tool_input: { file_path: '/app/tests/test_email.py' },
});
assert.ok(
  'hookSpecificOutput' in editTest &&
    editTest.hookSpecificOutput.hookEventName === 'PreToolUse' &&
    editTest.hookSpecificOutput.permissionDecision === 'deny',
);
assert.deepEqual(
  gate.handle({
    hook_event_name: 'PreToolUse',
    tool_name: 'Edit',
    tool_input: { file_path: '/app/src/user/email.js' },
  }),
  {},
);
gate.handle({
  hook_event_name: 'PostToolUse',
  tool_name: 'Edit',
  tool_input: { file_path: '/app/src/user/email.js' },
});

// 5. 没跑验证就想交卷 -> Stop 拦截；跑通 pytest 后放行
const blockedStop = gate.handle({ hook_event_name: 'Stop', stop_hook_active: false });
assert.ok('decision' in blockedStop && blockedStop.decision === 'block');

gate.handle({
  hook_event_name: 'PostToolUse',
  tool_name: 'Bash',
  tool_input: { command: 'pytest tests/test_email.py' },
});
assert.deepEqual(gate.handle({ hook_event_name: 'Stop', stop_hook_active: true }), {});

// 6. Bash 改文件绕过 Edit/Write，且中途因依赖离线测试连挂 -> 达到 maxStopBlocks 后放行防死循环
gate.handle({
  hook_event_name: 'PostToolUse',
  tool_name: 'Bash',
  tool_input: { command: "python3 -c \"open('src/user/email.js','a').write('\\n')\"" },
  tool_response: { bashEditDiff: ['src/user/email.js'] },
});
assert.equal(gate.state.dirtySinceLastPass, true);
assert.ok('decision' in gate.handle({ hook_event_name: 'Stop', stop_hook_active: false }));
gate.handle({
  hook_event_name: 'PostToolUseFailure',
  tool_name: 'Bash',
  tool_input: { command: 'pytest tests/test_email.py' },
  error: 'Exit code 1\nError: connect ECONNREFUSED 127.0.0.1:6379',
});
assert.ok('decision' in gate.handle({ hook_event_name: 'Stop', stop_hook_active: true }));
const escapeHatch = gate.handle({ hook_event_name: 'Stop', stop_hook_active: true });
assert.ok('systemMessage' in escapeHatch && !('decision' in escapeHatch));
```

这段脚本我在本地 Node v22.19.0（`node --experimental-strip-types`）上直接跑完，六组场景断言一次全过。

## 把 Hook 状态机落到真环境里容易踩的三个坑

写完状态机只是第一步，翻完 Claude Code Hooks 官方参考文档再对照 `arXiv:2612.12229` 附录 J 的真实失败轨迹，落地时至少有三个坑非常隐蔽。

### 坑一：策略 Hook 默认是出错放行（fail-open），而且只盯 `Edit|Write` 会被 `Bash` 绕过

我最早配 `PreToolUse` 脚本时，想当然觉得脚本挂了、路径写错或者超时，系统肯定会自动拦住工具调用。翻 Claude Code Hooks 文档才发现恰好相反：除了显式返回退出码 2 或合法的拒绝 JSON，脚本找不到、抛出退出码 1、输出了带多余日志的非法 JSON、甚至执行超时，默认都属于非阻塞错误（non-blocking error），终端只打一行 `hook failed` 提示，工具调用照常放行。给安全或流程门禁写 `PreToolUse` 时，必须在配置里显式加上 `"onFailure": "block"`（Claude Code v2.1.295 起支持），让脚本异常时变成 fail-closed。

另一个大洞在工具匹配器上。看 `arXiv:2612.12229` 附录 J 里的 NodeBB 轨迹，Agent 根本没走专用的编辑工具，直接在 Bash 里敲了一段 `python3 - <<'PY'` 改写了 `src/user/email.js`。Claude Code 文档也专门提醒过：`PostToolUse` 里配 `matcher: "Edit|Write"` 时，如果文件是被 `Bash` 命令或外部进程改写的，这个 Hook 根本不会触发。所以像上面示例里那样，必须同时订阅 `Bash` 的 `PostToolUse`，通过 `tool_response.bashEditDiff`（它会自动排除 `.gitignore` 文件和子模块）或者干脆跑一遍 `git status --porcelain` 来确认工作区到底有没有脏文件，防止状态机漏记改动。

### 坑二：`Stop` 门禁写死条件，遇上环境故障会把 Agent 锁进死循环

论文附录 J 里有一条特别真实的 NodeBB 失败案例：规则要求修 bug 必须带测试，Agent 确实改了代码也去跑了测试，可测试容器里的 Redis 服务根本没起，命令直接报错退出。如果这时候你配了一个死板的 `Stop` Hook——“只要测试没绿就 `decision: "block"`”——模型就会陷入原地反复重跑测试、反复交卷、反复被拦的烧钱死循环。

文档里有个非常容易漏看的细节：Claude Code 虽然内置了连续 8 次 `Stop` 续跑上限（可通过 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 调整），但这个计数器每当模型调用一次工具就会清零。也就是说，只要你的 `Stop` 拦截提示让模型回去再跑一遍失败的 `pytest`，模型调完工具再交卷，内置的 8 次上限就被重置了，根本兜不住。因此在状态机里，拦截次数 `stopBlockCount` 必须由你自己的持久化状态维护，只有在约定测试真正成功通过时才清零；达到 `maxStopBlocks` 上限时直接放行结束。顺带注意另一个协议细节：放行退出时要用 `systemMessage` 给用户看提示，千万别在 `Stop` 里顺手返回 `hookSpecificOutput.additionalContext`——按 Claude Code 规范，`Stop` 里的 `additionalContext` 同样会让对话继续往下跑，等于自己又把循环拉起来了。

### 坑三：别把整份 `AGENTS.md` 全搬进 Hook，分清硬红线和软约定

看到 Hook 管用，很容易走向另一个极端：想把代码风格、命名偏好、模块拆法也全写成脚本卡死。`arXiv:2612.12229` 统计的 11 类主题里，代码规范（Code conventions）和沟通格式占了很大一块，这类规则边界模糊，写成正则或脚本误杀率极高，反而把 Agent 卡得寸步难行。

更稳妥的分层是把文档和 Hook 各归其位：

- 静态约定放精简的 `AGENTS.md` / `CLAUDE.md`，特定场景的步骤拆进按需加载的 Skills，避开常驻长文档带来的 20%+ 额外推理成本和规则互相挤占。
- 只有那些可程序化校验、违背了代价又高的跨步硬红线——比如禁止改测试和配置路径、改源码前必须先跑复现、强制使用指定构建或测试命令、交卷前必须跑过干净验证——才抽出来做成 `PreToolUse` + `PostToolUse` + `Stop` 的确定性状态机。
- 需要靠 `additionalContext` 动态提醒模型时，按 Claude Code 文档的建议尽量写成客观的当前状态陈述（例如“当前仓库使用 `make test`，上次验证后修改了 `src/user/email.js`”），少用居高临下的系统指令口吻，避免误触发模型的提示词注入防御，也别超过 10,000 字符的截断上限。

## 小结

给 Coding Agent 定规矩，靠自然语言堆 `MUST` 只能管住一半：

- `arXiv:2612.12229` 在 100 道 SWE-bench Pro 任务上的实测显示，四个模型对原版强制流程规范的平均遵守率只有 38.4%–52.5%，且测试过不过关与流程遵守率没有显著关系；遇到反直觉或项目特有的流程要求，提示词约束极容易被训练惯性覆盖。
- 跨步流程规范（先复现、控范围、跑指定测试、验证后交卷）应该拆成 `PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `Stop` 四个生命周期事件驱动的轻量状态机，由 Harness 确定性地追踪与拦截。
- 落地时守住三个工程边界：策略型 `PreToolUse` 显式加 `"onFailure": "block"` 并用 `bashEditDiff` / `git status` 堵住 `Bash` 改文件绕过；`Stop` 门禁自己维护持久重试上限并在超限时用 `systemMessage` 放行，避免依赖会被工具调用重置的默认计数；软约定留给精简文档和按需 Skill，硬红线交给 Hook。

参考：

- [Coding Agents (Don't) Adhere to Process Requirements（arXiv:2612.12229, 2026-12-08）](https://arxiv.org/abs/2612.12229)
- [Hooks reference — Claude Code Docs](https://code.claude.com/docs/en/hooks)
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?（arXiv:2602.11988, 2026）](https://arxiv.org/abs/2602.11988)
