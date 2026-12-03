---
title: Agent Harness 别替前沿模型把事全定死：一个 Shell、自编辑历史与一行仪表盘
slug: agent-harness-bitter-lesson-freehand
date: 2026-12-03 16:00:00
tags: [Agent, Agent Harness, 架构设计]
excerpt: 写 Agent 运行时，我之前一直习惯往框架里堆操作规范、几十个专用工具、固定超时和阈值自动压缩。微软研究院 12 月 1 日发的新论文 Freehand 用对照实验指出：同一套预设对弱模型是拐杖，换到前沿模型反而变成牢笼。拆解它只给模型“一个 bash、一份可自编辑的历史文件、一行仪表盘”背后的实现细节，以及落地时必须避开的两个工程坑。
---

写 Agent 运行时（Harness）的时候，我之前一直觉得框架替模型想得越周全越稳。系统提示词里写满规矩（先读文件再改、先定计划再动手），把读文件、打补丁、搜代码、看截图拆成一二十个专用工具，命令写死 30 秒超时，上下文涨到 80% 或 90% 就自动跑一遍 LLM 摘要。

干过前端的同学对这种心态应该很眼熟：就像搭业务脚手架，总想把团队可能踩的坑全封进受限 DSL 和固定生命周期里。新人多的时候这层护栏确实省心，可等底层能力上来之后，层层封装反而成了干活的阻力。

12 月 1 日，微软研究院和合作高校在 arXiv 上发表了《Freehand: The Bitter Lesson Comes to Agent Harnesses》（arXiv:2612.02442），并开源了 `microsoft/FreeHand`。论文借 Rich Sutton 2019 年的短文《The Bitter Lesson》（《苦涩的教训》）指出：主流框架在模型看到任务之前替它做好的预设，对弱模型是拐杖，换到前沿模型就变成了牢笼。

## 主流 Harness 在哪三件事上替模型拍了板

论文按源码和抓包审计了 Codex CLI、Gemini CLI、Claude Code、DeepSeek Harness、OpenCode、Pi、GitHub Copilot CLI、Aider 等主流框架，把它们的干预归成三条轴线：

- 策略层（A1）：长提示词加运行中提醒。Codex 提示词约 3.3K 词，Gemini CLI 约 3.9K 词规定了“研究 -> 策略 -> 执行”周期，Claude Code 会在工具输出旁反复插入 `<system-reminder>`（每题 38～199 次）。加上内置工具定义，主流框架的静态前缀普遍在 5.2K 到 15.1K token（Codex 约 15.1K，Gemini CLI 约 9.5K，Claude Code 约 8.5K，DeepSeek Harness 约 6.5K，OpenCode 约 5.2K）。
- 执行层（A2）：把日常操作包成 10 到 34 个专用工具（Codex 23 个入口，Claude Code 非交互 22 个、交互超 30 个，DeepSeek Harness 34 个），配固定命令超时。
- 记忆层（A3）：历史只增不减，涨到固定水位（80%、90%，或距窗口上限剩 16K～33K token）后由框架强制摘要。

这三层预设在真实任务里经常帮倒忙。在 Agents' Last Exam（ALE）的 `sec_10k_financial_parsing` 上，OpenCode 引导模型用专用 `read` 工具，第 3 轮就把整份 78 页 PDF 全量塞进对话，后面 44 轮反复付费重传，吃掉 9.09M 输入 token、花 $13.09；Freehand 只靠 `bash`，先在磁盘上用 `pdftotext` 转文本再用 `grep`/`sed` 抽目标段落，27 轮、1.16M token、$2.66 拿了同等分数（0.915 对比 0.914）。在良性蛋白对接题 `zdock` 上，保持 Freehand 的循环不变，单把 Codex 的系统提示词换进去（里头并无生物安全条款），模型就在 10/10 次运行里第 1 轮误拒，原版 Freehand 则 10/10 通过。

固定超时的代价更直观。同样只给一个 `bash` 工具的 `mini-swe-agent`（v2.4.6），因为写死 30 秒超时，在 Terminal-Bench 4 上打断了 60%（38/63）的任务；在 `ctr-optimization` 一题里被迫后台轮询 334 次、总计 403 次调用花掉 $70.77（5 轮均值 $45.99），而自己设 `timeout_s` 的 Freehand 单次等完 24 分钟，42 次调用只花 $2.28（5 轮均值 $3.92）。

在 Terminal-Bench 4、Terminal-Bench Science、ALE、OSWorld 2.1 和 AutomationBench 五大基准、三个前沿模型家族（GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon）合计 11 组设置、191 轮评测里，Freehand 在全部 11 组上分数和成本同时赢过各家一等框架（Codex、Claude Code、Gemini CLI）：宏平均高出 5.1 个百分点（`p < 0.001`），单任务平均成本降了 49.2%（$3.73 对比 $7.34）。在同硬件、同 API、同时间窗的 5 路同步复测（44 个公共任务、440 次运行）中，Freehand 均耗时最短（6.25 分钟），其余四个框架慢了 17% 到 62%。

换回弱档位模型跑 Terminal-Bench 4（63 题 × 5 轮），胜负彻底倒转：GPT-6 Sol 上 Codex 赢 Freehand 5.7 个百分点（34.9% 对比 29.2%），Claude Sonnet 5.5 上 Claude Code 赢 6.7 个百分点（41.6% 对比 34.9%），DeepSeek V4.1 Flash 上 DeepSeek Harness 赢 5.1 个百分点（28.9% 对比 23.8%）。同一版 `DeepSeek Harness 0.2.2rc2`，在弱模型上帮了 +5.1 个百分点，换到 GPT-6-astra 和 Claude Opus 5.5 反而拉低 6.0 和 4.4 个百分点；跨家族配对检验确认了 +11.0 个百分点的净翻转（`p < 0.001`）。

消融实验（GPT-6-astra）把原因拆得很明白：关掉 Freehand 的自管理上下文、换回 90% 阈值自动压缩，准确率几乎没变（ALE 上 67.7% 对比 67.5%），但成本涨了 19%（$2.28 对比 $1.92）；反过来把 Codex 的提示词和 22 个工具塞回 Freehand，ALE 掉 3.8 个百分点（67.5% 降到 63.7%），成本暴涨 68%（$1.92 涨到 $3.23）。真正拖累分数和账单的大头，是写死的流程规范和碎片工具封装，自管理上下文则在长任务里进一步压低开销。

## 把决定权还给模型，得把三个把手一起交出去

`mini-swe-agent` 的对照说明光删工具不够，必须把配套的操作把手交出去。Freehand 把静态前缀压到约 0.35K token（比主流框架少了 93%～98%），只留三样东西：

第一个把手是约 200 词的纯描述性提示词，配单个 `bash(command, timeout_s?)` 工具。提示词只讲循环机制，不写解题步骤；`timeout_s` 默认 120 秒，模型可按实际耗时填 1 到 86,400 秒。仓库 `AGENTS.md` 里甚至明确规定，MCP 服务器只经命令行 `freehand mcp` 从 `bash` 调，绝不展开注册成一堆模型工具。

第二个把手是按厂商原生 API 格式落盘的可编辑文件 `transcript.json`。模型想清过期日志或折叠子任务，直接用 `bash` 改文件就行。连看图都不需要单独工具：在 108 道桌面 GUI 题的 OSWorld 2.1 上，对比框架都挂着官方桌面 GUI MCP，Freehand 只靠 `bash` 写批处理脚本，需要看界面时把局部截图做 base64 塞进 `transcript.json` 看完再删，在 GPT-6-astra 上拿到 76.2%（$3.96，对比 Codex 68.3% / $14.94），在 Claude Opus 5.5 上拿到 80.1%（$2.09，对比 Claude Code 74.9% / $7.49）。

第三个把手是每轮末尾追加的一行仪表盘：

```text
[harness] turn 4 | context 38,200 tokens | total in 94,100 (cached 61,000) out 2,400 | $0.41 | 1.8 min elapsed
```

只报数、不发令。跨基准日志显示模型会按任务长度自行收放：平均 14 轮的短任务 AutomationBench 上，99.8% 的任务模型根本不碰 `transcript.json`；到了 63～110 轮的长科学任务 TB-Science，模型主动编辑了 58.6%～64.3% 的轨迹。比如 `microarch-modeling` 一题里，GPT-6-astra 在子实验边界主动做了 6 次锯齿状清理，峰值上下文压在 48.7K（最低回到 6.9K），104 轮花 $8.60 过关；Codex 一路涨到 241.6K，114 轮花掉 $25.13。

## 最小可运行示例：尾部保序与 400 自动回滚

翻完仓库的核心循环 [`src/freehand/runtime/agent.py`](https://github.com/microsoft/FreeHand/blob/bd24c7a922f96d35788c7472e6d287e03d673ab2/src/freehand/runtime/agent.py#L988-L1040)，我发现“让模型自己改 `transcript.json`”有两个极容易写崩的状态机细节：

一是轮内编辑的尾部保序。模型在跑本轮 `bash` 时改写磁盘文件，但文件里存的是上一轮结束时的快照，不含本轮刚发出的 `assistant` 调用和 `tool` 结果。如果直接用磁盘内容覆盖内存，就会把当前工具对弄丢。Freehand 落盘时记下 `savedLen` 和 `sha256`，检测到变更就把内存尾部 `tail = items.slice(savedLen)` 切出来拼成 `editedItems.concat(tail)`。

二是协议损坏时的两阶段回滚。模型哪怕写出合法 JSON，也可能删了 `assistant` 工具调用却漏删配对的 `tool_result`，下轮请求直接吃 HTTP 400。Freehand 给编辑后的历史挂上 `editedPending = true`，只有等 API 真正接纳后才晋升为 `transcript.last_good.json`；一旦在 `editedPending` 期间遇 400，立刻回滚到 `last_good` 并把报错贴回给模型。

下面这段纯 TypeScript 在 Node 22+ 里可直接运行，把自定义 `timeout_s`、尾部保序拼接、`last_good` 400 回滚和尾追仪表盘串成了不到 140 行的骨架：

```typescript
import { createHash } from 'node:crypto';
import { execFile } from 'node:child_process';
import { copyFileSync, existsSync, mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { promisify } from 'node:util';

const execFileAsync = promisify(execFile);

export interface TranscriptItem {
  role: 'user' | 'assistant' | 'tool';
  content: string;
  callId?: string;
  toolCall?: { id: string; command: string; timeout_s?: number };
}

export interface ModelResponse {
  text: string;
  toolCall?: { id: string; command: string; timeout_s?: number };
  usage: { inputTokens: number; cachedTokens: number; outputTokens: number; costUsd: number };
}

export class ApiStatusError extends Error {
  status: number;
  constructor(status: number, message: string) {
    super(message);
    this.status = status;
  }
}

export interface HarnessDeps {
  sessionDir: string;
  workdir: string;
  maxTurns?: number;
  maxCostUsd?: number;
  callModel: (systemPrompt: string, items: TranscriptItem[]) => Promise<ModelResponse>;
  runShell?: (command: string, timeoutSec: number, cwd: string, env: NodeJS.ProcessEnv) => Promise<string>;
}

const sha256 = (buf: Buffer) => createHash('sha256').update(buf).digest('hex');

async function defaultBash(command: string, timeoutSec: number, cwd: string, env: NodeJS.ProcessEnv): Promise<string> {
  try {
    const { stdout, stderr } = await execFileAsync('bash', ['-lc', command], {
      cwd,
      env,
      timeout: timeoutSec * 1000,
      maxBuffer: 4 * 1024 * 1024,
    });
    return `${stdout}${stderr}\n[exit 0]`.trim();
  } catch (err: any) {
    if (err?.killed && err?.signal) {
      return `${err.stdout ?? ''}${err.stderr ?? ''}\n[killed after ${timeoutSec}s timeout]`.trim();
    }
    return `${err?.stdout ?? ''}${err?.stderr ?? ''}\n[exit ${err?.code ?? 1}]`.trim();
  }
}

export async function runMinimalHarness(task: string, deps: HarnessDeps): Promise<string> {
  mkdirSync(deps.sessionDir, { recursive: true });
  const transcriptPath = join(deps.sessionDir, 'transcript.json');
  const lastGoodPath = join(deps.sessionDir, 'transcript.last_good.json');

  // 静态提示词只描述运行机制，不写死解题步骤，也不把动态指标混进前缀
  const systemPrompt = [
    'You run inside a minimal loop with one bash tool (command, timeout_s?).',
    `Your editable conversation history is at ${transcriptPath}.`,
    'If you modify it, your version is sent on the next turn.',
    'Reply without calling a tool when the task is complete.',
  ].join('\n');

  let items: TranscriptItem[] = [{ role: 'user', content: task }];
  let savedSha = '';
  let savedLen = 0;
  let editedPending = false;
  let notes: string[] = [];

  const stats = { turn: 0, lastContext: 0, totalIn: 0, totalCached: 0, totalOut: 0, costUsd: 0, startMs: Date.now() };
  const maxTurns = deps.maxTurns ?? 50;
  const maxCostUsd = deps.maxCostUsd ?? 5.0;
  const execShell = deps.runShell ?? defaultBash;

  const saveTranscript = () => {
    const raw = Buffer.from(JSON.stringify({ items }, null, 2), 'utf8');
    writeFileSync(transcriptPath, raw);
    savedSha = sha256(raw);
    savedLen = items.length;
    if (!editedPending) copyFileSync(transcriptPath, lastGoodPath);
  };

  const adoptEditIfChanged = () => {
    if (!existsSync(transcriptPath)) return;
    const raw = readFileSync(transcriptPath);
    if (sha256(raw) === savedSha) return;

    // 保留本轮刚追加的 assistant 调用和 tool 返回，拼在编辑后历史末尾
    const tail = items.slice(savedLen);
    try {
      const parsed = JSON.parse(raw.toString('utf8'));
      const nextItems = Array.isArray(parsed) ? parsed : parsed?.items;
      if (!Array.isArray(nextItems) || !nextItems.every((x) => x && typeof x === 'object')) {
        throw new Error('expected {"items": [...]}');
      }
      const before = savedLen;
      items = [...nextItems, ...tail];
      savedSha = sha256(raw);
      editedPending = true;
      notes.push(`[harness] loaded edited transcript (${before} -> ${nextItems.length} items, kept ${tail.length} current-turn items).`);
    } catch (err: any) {
      savedSha = sha256(raw);
      notes.push(`[harness] invalid transcript.json (${err?.message}); kept previous transcript.`);
    }
  };

  const formatMeter = () => {
    const mins = ((Date.now() - stats.startMs) / 60000).toFixed(1);
    return `[harness] turn ${stats.turn} | context ${stats.lastContext} tokens | total in ${stats.totalIn} (cached ${stats.totalCached}) out ${stats.totalOut} | $${stats.costUsd.toFixed(2)} | ${mins} min elapsed`;
  };

  saveTranscript();

  while (stats.turn < maxTurns && stats.costUsd < maxCostUsd) {
    adoptEditIfChanged();
    if (notes.length > 0) {
      items.push({ role: 'user', content: notes.join('\n') });
      notes = [];
    }

    stats.turn += 1;
    let resp: ModelResponse;
    try {
      resp = await deps.callModel(systemPrompt, items);
    } catch (err: any) {
      if (err instanceof ApiStatusError && err.status === 400 && editedPending && existsSync(lastGoodPath)) {
        items = JSON.parse(readFileSync(lastGoodPath, 'utf8')).items;
        editedPending = false;
        items.push({ role: 'user', content: `[harness] API rejected edited transcript (HTTP 400): ${err.message}. Restored last accepted transcript.` });
        saveTranscript();
        continue;
      }
      throw err;
    }

    if (editedPending) {
      editedPending = false;
      // 刚被 API 接纳的版本立刻晋升为 last_good，避免同一轮后续再次编辑丢掉可回滚点
      writeFileSync(lastGoodPath, JSON.stringify({ items }, null, 2), 'utf8');
    }
    stats.lastContext = resp.usage.inputTokens;
    stats.totalIn += resp.usage.inputTokens;
    stats.totalCached += resp.usage.cachedTokens;
    stats.totalOut += resp.usage.outputTokens;
    stats.costUsd += resp.usage.costUsd;

    items.push({ role: 'assistant', content: resp.text, toolCall: resp.toolCall });
    if (!resp.toolCall) {
      saveTranscript();
      return resp.text;
    }

    const rawTimeout = resp.toolCall.timeout_s ?? 120;
    const output = !Number.isInteger(rawTimeout) || rawTimeout < 1 || rawTimeout > 86_400
      ? `bash: timeout_s must be an integer between 1 and 86400, got ${rawTimeout}`
      : await execShell(resp.toolCall.command, rawTimeout, deps.workdir, {
          ...process.env,
          FREEHAND_SESSION: deps.sessionDir,
        });

    items.push({ role: 'tool', callId: resp.toolCall.id, content: output });
    adoptEditIfChanged();
    // 仪表盘挂在消息尾部，不动前面静态前缀，保留 Prompt Caching
    items.push({ role: 'user', content: [...notes, formatMeter()].join('\n') });
    notes = [];
    saveTranscript();
  }

  throw new Error(`Stopped by budget ceiling (turns=${stats.turn}, cost=$${stats.costUsd.toFixed(2)})`);
}
```

我在本地 Node 22.19 上用离线桩模型实测过四步流程：自定义 `timeout_s: 900` 透传、轮内改写 `transcript.json` 后本轮工具对完好保留、故意写入孤立 `tool` 消息触发 400 自动回滚到上一次被接纳的快照并恢复收尾。

## 落地时最容易踩的两个坑

### 坑一：把“去掉策略预设”误解成“去掉安全边界”

看到 Freehand 砍掉几十个工具、只留 200 词提示词，很容易冒出“以后直接裸挂一个 `bash` 就完事”的错觉。

论文和仓库的 [`docs/security.md`](https://github.com/microsoft/FreeHand/blob/bd24c7a922f96d35788c7472e6d287e03d673ab2/docs/security.md) 把界线划得很死：把“怎么解题”还给模型，绝不等于把“允许碰什么”交给模型。Freehand 本身明确不带沙盒、也不弹审批确认框；官方安全文档开头就提醒，命令以当前用户权限运行，能碰本地文件、SSH 密钥、Git 凭证和环境变量（除非配置 `shell_environment_policy` 的 `ignore_default_excludes: false` 过滤 `*KEY*`、`*SECRET*`、`*TOKEN*`）。论文里的 191 轮基准测试全跑在隔离的 Docker 容器或 QEMU/KVM 虚拟机里，由宿主限制资源和总预算。减法只砍在流程规范和工具包装上，OS 沙盒、最小权限凭据和费用硬上限必须由宿主环境兜牢。

### 坑二：忽略模型能力门槛，以及连续编辑与前缀缓存的细节

别不看模型档位直接抄作业。弱模型对照已经标出了分界线：在 GPT-6 Sol、Claude Sonnet 5.5、DeepSeek V4.1 Flash 上，拿掉预设护栏后分数掉了 5.1 到 6.7 个百分点。如果业务里因为延迟或成本用的是轻量模型，或者场景本身高度受限，强行撤掉工具封装和引导反而会退步。

代码落地时也有两个细活。我写完上面那段 TypeScript 骨架跑单测时就踩了一脚：第 2 轮改完 `transcript.json` 还没验收，`last_good` 停在第 1 轮；第 3 轮 API 接纳了第 2 轮的编辑，如果没在 `callModel` 成功返回时立刻刷新 `last_good`，而模型在第 3 轮顺手又改坏了历史，第 4 轮回滚就会把第 2 轮已经生效的清理一并吞掉。另一个细节是 Prompt Caching：模型每改一次早期消息，改动点之后的 KV 缓存都会重建。仪表盘必须追加在消息尾部而不能写进系统提示词，也别催模型每轮都精简——短任务不动历史就能吃满缓存，长任务在子任务边界大清一次，换后面几十轮变薄的输入账单才划算。

## 小结

给前沿模型写 Agent Harness，思路正在从“替模型预设每一步”转向“交出决策权和把手，锁死环境边界”：

- 策略规范、碎片工具加固定超时、固定阈值压缩三类预设，对弱模型是拐杖，对前沿模型容易变成掉分又涨价的牢笼。
- 光删工具不够，还要配套交出三个把手：可自定 `timeout_s` 的通用执行原语、带尾部保序和 400 自动回滚的可编辑 `transcript.json`，以及尾追的一行资源仪表盘。
- 落地前先核对两件事：模型是否跨过自主决策的能力线，以及容器/VM 沙盒、环境变量过滤和总预算天花板是否已由宿主环境兜底。

参考：

- [Freehand: The Bitter Lesson Comes to Agent Harnesses（arXiv:2612.02442, 2026-12-01）](https://arxiv.org/abs/2612.02442)
- [microsoft/FreeHand（GitHub 仓库）](https://github.com/microsoft/FreeHand)
- [Freehand 核心循环实现 src/freehand/runtime/agent.py](https://github.com/microsoft/FreeHand/blob/bd24c7a922f96d35788c7472e6d287e03d673ab2/src/freehand/runtime/agent.py#L988-L1040)
- [Freehand Security Model（docs/security.md）](https://github.com/microsoft/FreeHand/blob/bd24c7a922f96d35788c7472e6d287e03d673ab2/docs/security.md)
- [The Bitter Lesson（Rich Sutton, 2019-03-13）](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)
