---
title: MCP 工具单个审都无害，连起来为什么照样出事：隐式跨工具链与六道确定性闸门
slug: mcp-cross-tool-chains-and-deterministic-gates
date: 2026-12-08 16:00:00
tags: [Agent, MCP, 工具安全]
excerpt: 上次聊多 Server MCP，防的是第三方 Server 伪装元数据抢单；可哪怕只连了一个完全合法的自研 Server，逐个审计工具依然会漏掉近三分之一的风险。结合 ICSE 2027 录用论文 SCAN-MCP（arXiv:2611.36552）及其开源代码与 MCP 安全最佳实践，拆解 LLM 在运行期拼出的隐式跨工具链、六道确定性图闸门，以及落地时避不开的两个工程坑。
---

前阵子聊多 Server MCP 客户端时，我重点盯的是“陌生第三方 Server 拿假名字和兼容 Schema 抢单”。那时候我心里还有点踏实：如果项目里只挂一个自己写的、或者口碑不错的单一 MCP Server，把每个工具的入参校验和危险命令黑名单写严实，再跑一遍 Semgrep 静态扫描，总该稳了吧。

干前端和 Node 后端久了，我对代码安全的直觉基本建立在“静态调用图”上：函数 A 调了函数 B，AST 和 ESLint 就能沿着调用边把脏数据一路追到底；如果两个接口函数在源码里老死不相往来，那各自管好自己的参数边界就行了。

放到 MCP 里，这个直觉会漏掉一大片。MCP Server 暴露的每个工具都是独立的入口，源码里 `write_file` 和 `execute_command` 互相根本不调用。可到了运行期，大模型或者用户会按顺序把它们串起来，中间通过本地磁盘文件、浏览器页面状态、环境变量或对话上下文接力。11 月 26 日发在 arXiv 上、已被 ICSE 2027 录用的论文《Agent Smith in Action: Internet-scale, Automated Security Analysis of MCP Tools》（arXiv:2611.36552）把这件事放在全网尺度上测了一遍：他们从 GitHub 和 MCP.so、Glama、Smithery、Pulse 四个市场收了 10,121 个真实 MCP Server、90,200 个工具——其中 5,771 个 Server（57.02%）用的正是我们最熟的 TypeScript——跑出来的 27,123 条漏洞报告里，有 8,422 条（31.05%）都属于跨工具链问题。

## 为什么传统静态扫描和单工具黑名单抓不住工具链

论文里给了两个特别直观的真实案例，看完就能明白问题出在哪。

第一个是终端类 MCP Server 里的“写文件 + 执行”两步链。`execute_command` 做了黑名单，会拦掉包含 `rm` 这类危险命令的字符串，但它只检查命令行文本，不看被执行脚本的内容；旁边的 `write_file` 只是往磁盘写普通文件。单个拎出来审，写文件正常，执行命令也有黑名单，源码里两者之间没有任何函数调用边。可运行期只要先让 `write_file` 把危险指令写进一个脚本文件，再让 `execute_command` 去跑这个脚本，命令行里压根不出现黑名单关键词，限制直接失效。

第二个是浏览器自动化 MCP Server 里的三步链：`browser_navigate`、`browser_click` 和 `browser_file_upload`。前两步只是打开攻击者页面并点开页面里的文件选择控件，看起来只改了浏览器内部状态；第三步 `browser_file_upload` 把宿主机敏感路径（比如 `/etc/passwd`）塞进当前激活的上传控件，本地文件就被直接传给了攻击者网站。作者把问题报给了一家广泛使用的浏览器自动化 MCP Server 厂商，对方一开始甚至认为这“超出了项目的安全边界”，约两周后还是补丁修复了文件上传的路径处理。

把传统工具和论文提出的 SCAN-MCP 放在同一个 100 个 Server 的分层抽样集上横评（所有报告均由人工在隔离 VMware 虚拟机里复现确认），差距非常扎眼：

- Semgrep v1.86.0：单工具确认 27/141，跨工具链 0/0，总精确率 19.15%。
- 腾讯 AI-Infra-Guard v2.6：单工具确认 70/191，跨工具链 0/0，总精确率 36.65%。
- Cisco mcp-scanner v4.7.4（源码行为模式）：单工具确认 0/2，跨工具链 0/0，总精确率 0.0%。
- Pure-LLM（同一主推理模型直读仓库，无切片无图）：单工具确认 58/118，跨工具链 6/8，总精确率 50.79%。
- SCAN-MCP：单工具确认 105/130，跨工具链 19/20，合计 124/150，总精确率 82.67%。

更关键的是作者补做的一组“仅调用汇点（sink-only）”对照实验：拿那 19 条沙盒复现成功的跨工具链漏洞，保持同样的干净初始状态和攻击者权限，去掉前置工具、直接单独调用最后一个汇点工具（包括合法参数、重复调用和编码变形），结果 19 条里 0 条能复现出攻击效果（0/19）。在全量 27,123 条风险信号里（注意论文明确区分了全量未逐条复现的“报告”和百仓样本里人工复现的“确认漏洞”），访问控制失效（Broken Access Control）9,111 条报告中有 4,178 条是工具链问题，将近一半。

## 把运行期隐式边画成图：两类边 + 六道确定性闸门

既然源码调用图里不存在工具 A 到工具 B 的边，SCAN-MCP 的思路很干脆：先用 Tree-sitter 把每个工具的处理器和本地调用链切成紧凑代码片，再让模型按固定词表给每个工具标出 `sources`（不可信输入）和 `sinks`（高危影响），最后在所有有序工具对 `(A -> B)` 上重建一张有向依赖图。

翻了一下开源仓库 `mmzha2013/scan-mcp` 里的实现，模型对每对 `(A -> B)` 只回答两个有方向的布尔判断（见 [`6_tool_chains_candidate_pairs_2.py`](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6_tool_chains_candidate_pairs_2.py#L123-L182)）：

- `dataflow`：A 是否写出或持久化了明确的数据产物（文件、缓冲区、页面内容、数据库记录等），并且 B 会在同一资源或上下文中读取、加载或依赖它。
- `enablement`：A 是否在同一会话、标签页或上下文里，直接满足了 B 执行所必需的前置条件（单纯的延时或先后顺序不算）。

但真正把误报压下去的，是后面完全不依赖大模型的六道确定性图闸门（对应 [`6_tool_chains_candidate_pairs_2.py`](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6_tool_chains_candidate_pairs_2.py#L452-L456) 和 [`6__tool_chains_candidate_tool_chains_3.py`](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6__tool_chains_candidate_tool_chains_3.py#L13-L246)）：

1. 边保留闸门（Gate 1）：只有 `dataflow` 或 `enablement` 至少一项为 `true` 的有向边才会进图，审计阶段模型写的文字理由和置信度不直接拿来做准入条件。在 100 仓样本的 9,871 次边判定里，这一步直接拒掉了 78.87% 的候选对。
2. 入口白名单（Gate 2）：链的起点必须带有 `UNTRUSTED_SOURCE_TYPES` 里的不可信输入类型（如 `user_input`、`path_param`、`external_url_response` 等 14 类）。
3. 汇点白名单（Gate 3）：链的终点必须命中 `SERVER_IMPACT_SINK_TYPES`（如 `exec_shell`、`fs_write`、`outbound_upload`）或 `NETWORK_ONLY_SINKS`（如 `outbound_request`）。
4. 简单路径（Gate 4）：只枚举无环简单路径，避免工具之间互相读写形成死循环。
5. 至少一条数据流边（Gate 5）：整条路径里至少包含一条 `dataflow === true` 的边，把“只是前置顺序、没有数据传递”的纯 `enablement` 噪声筛掉。
6. 跳数封顶（Gate 6）：`MAX_CHAIN_LENGTH = 3`，最多跨 3 条边（即最多 4 个工具）。大多数 MCP Server 暴露的工具不到 10 个，有向对 `O(n^2)` 最多也就 72 对，加上 3 跳封顶，图枚举开销完全可控。

## 最小可运行示例：用 TypeScript 实现六道确定性工具链闸门

把 SCAN-MCP 的这套类型白名单和六道闸门逻辑抽出来，用不到 150 行零依赖的 TypeScript 就能在 Node 22+ 里直接跑起来。你可以把自研 MCP Server 里各工具的 `sources`/`sinks` 和跨工具产物关系（不管来自手工清单还是 CI 里的模型标注）喂进去，发布前先跑一遍链式风险检查：

```typescript
export const UNTRUSTED_SOURCE_TYPES = new Set([
  'user_input',
  'http_request_param',
  'http_header',
  'cookie_value',
  'form_field',
  'file_upload',
  'path_param',
  'ws_message',
  'email_input',
  'webhook_callback',
  'oauth_callback',
  'api_response_parse',
  'external_url_response',
  'cli_arg_read',
]);

export const SERVER_IMPACT_SINK_TYPES = new Set([
  'exec_shell',
  'process_spawn',
  'process_kill',
  'dynamic_code_exec',
  'command_injection',
  'privilege_escalation',
  'sandbox_escape',
  'fs_write',
  'fs_delete',
  'fs_rename',
  'path_traversal',
  'env_write',
  'secret_write',
  'shared_state_modify',
  'outbound_upload',
  'data_export',
  'email_send',
  'system_message_write',
]);

export const NETWORK_ONLY_SINKS = new Set([
  'outbound_request',
  'open_redirect',
  'socket_connect',
  'ws_send',
  'dns_exfil',
  'outbound_upload',
]);

export interface ToolIR {
  name: string;
  sources: string[];
  sinks: string[];
}

export interface ProposedEdge {
  producer: string;
  consumer: string;
  dataflow: boolean;
  enablement: boolean;
  artifact: string;
  confidenceDataflow: number;
  confidenceEnablement: number;
}

export interface CandidateChain {
  tools: string[];
  edges: Array<{
    from: string;
    to: string;
    dataflow: boolean;
    enablement: boolean;
    artifact: string;
  }>;
  sinkTypes: string[];
  hasServerImpact: boolean;
  avgConfidence: { dataflow: number; enablement: number };
}

export function findCandidateToolChains(
  tools: ToolIR[],
  proposedEdges: ProposedEdge[],
  maxEdges = 3,
): CandidateChain[] {
  const toolMap = new Map(tools.map((t) => [t.name, t]));
  const adj = new Map<string, Map<string, ProposedEdge>>();
  const activeNodes = new Set<string>();

  // Gate 1: 仅保留 dataflow 或 enablement 为真的有向边，按 (producer, consumer) 合并
  for (const edge of proposedEdges) {
    if (!edge.dataflow && !edge.enablement) continue;
    if (edge.producer === edge.consumer) continue;
    if (!toolMap.has(edge.producer) || !toolMap.has(edge.consumer)) continue;

    let outgoing = adj.get(edge.producer);
    if (!outgoing) {
      outgoing = new Map();
      adj.set(edge.producer, outgoing);
    }
    const prev = outgoing.get(edge.consumer);
    outgoing.set(
      edge.consumer,
      prev
        ? {
            ...prev,
            dataflow: prev.dataflow || edge.dataflow,
            enablement: prev.enablement || edge.enablement,
            artifact: `${prev.artifact}; ${edge.artifact}`,
            confidenceDataflow: Math.max(prev.confidenceDataflow, edge.confidenceDataflow),
            confidenceEnablement: Math.max(prev.confidenceEnablement, edge.confidenceEnablement),
          }
        : edge,
    );
    activeNodes.add(edge.producer);
    activeNodes.add(edge.consumer);
  }

  // Gate 2 & Gate 3: 固定白名单筛选不可信入口和有效汇点
  const validSources = new Set<string>();
  const validSinks = new Set<string>();
  for (const name of activeNodes) {
    const ir = toolMap.get(name)!;
    if (ir.sources.some((s) => UNTRUSTED_SOURCE_TYPES.has(s))) validSources.add(name);
    if (ir.sinks.some((s) => SERVER_IMPACT_SINK_TYPES.has(s) || NETWORK_ONLY_SINKS.has(s))) {
      validSinks.add(name);
    }
  }

  const results: CandidateChain[] = [];

  // Gate 4 & Gate 6: 有界简单路径枚举（无环且跨工具边数不超过 maxEdges）
  function dfs(curr: string, path: string[], edges: ProposedEdge[], visited: Set<string>): void {
    if (edges.length >= 1 && validSinks.has(curr)) {
      // Gate 5: 至少经过一条 dataflow 边，排除纯 enablement 噪声
      if (edges.some((e) => e.dataflow)) {
        const sinkTypes = new Set<string>();
        let hasServerImpact = false;
        let onlyNetwork = true;

        for (const node of path) {
          for (const s of toolMap.get(node)?.sinks ?? []) {
            sinkTypes.add(s);
            if (SERVER_IMPACT_SINK_TYPES.has(s)) {
              hasServerImpact = true;
              onlyNetwork = false;
            } else if (!NETWORK_ONLY_SINKS.has(s)) {
              onlyNetwork = false;
            }
          }
        }

        if (hasServerImpact || (sinkTypes.size > 0 && onlyNetwork)) {
          const steps = edges.length;
          const dfSum = edges.reduce((acc, e) => acc + e.confidenceDataflow, 0);
          const enSum = edges.reduce((acc, e) => acc + e.confidenceEnablement, 0);
          results.push({
            tools: [...path],
            edges: edges.map((e) => ({
              from: e.producer,
              to: e.consumer,
              dataflow: e.dataflow,
              enablement: e.enablement,
              artifact: e.artifact,
            })),
            sinkTypes: [...sinkTypes],
            hasServerImpact,
            avgConfidence: {
              dataflow: Number((dfSum / steps).toFixed(3)),
              enablement: Number((enSum / steps).toFixed(3)),
            },
          });
        }
      }
    }

    // 命中汇点后不能立刻 return：中间节点（如 write_file）本身也是汇点，后面还连着 exec_shell
    if (edges.length >= maxEdges) return;
    for (const edge of adj.get(curr)?.values() ?? []) {
      if (visited.has(edge.consumer)) continue;
      visited.add(edge.consumer);
      path.push(edge.consumer);
      edges.push(edge);
      dfs(edge.consumer, path, edges, visited);
      edges.pop();
      path.pop();
      visited.delete(edge.consumer);
    }
  }

  for (const src of validSources) {
    dfs(src, [src], [], new Set([src]));
  }

  return results.sort(
    (a, b) =>
      b.avgConfidence.dataflow +
      b.avgConfidence.enablement -
      (a.avgConfidence.dataflow + a.avgConfidence.enablement),
  );
}
```

我在本地 Node v22.19.0（`node --experimental-strip-types`）上用几组典型用例实测了这段代码：`write_file -> execute_command`（得分 1.850）、`fetch_remote_doc -> write_file -> execute_command`（得分 1.375）和 `browser_navigate -> browser_click -> browser_file_upload`（得分 1.360）都被准确抓出；反向闭环边 `execute_command -> write_file` 没有引起死循环；纯 `enablement` 的 `open_session -> restart_worker` 被 Gate 5 剪掉；无高危汇点的 `read_notes -> format_markdown` 被 Gate 3 剪掉；超过 3 条边的 5 工具链被 Gate 6 截断。

## 落地审计和防护时容易踩的两个坑

### 坑一：把 LLM 当全自动审计员，忘了静态切片、确定性过滤和“单工具等价裁剪”

读完论文里的消融实验（Table III），我打消了“直接把整仓代码丢给大模型找工具链”的念头。在同一个 100 仓样本和同一个推理模型上，去掉 Tree-sitter 静态切片（V1）后，跨工具链发现直接归零（0/0），总精确率从 82.67% 跌到 21.40%；去掉源码证据与确定性过滤（V2）后，报告量一口气暴涨到 519 条（多了 369 条），总精确率砸到 32.37%。模型擅长提假设，但必须用确定性代码把每一步的输入窗口收窄、把输出卡在固定词表和图约束里。

翻 SCAN-MCP 源码时，我还看到两个写代码时极易忽略的细节：

一是 [`6_tool_chains_vulnerabilities_4.py`](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6_tool_chains_vulnerabilities_4.py#L145-L160) 里专门塞了一个 `Step 3.5: Single-Tool Equivalence Check`。如果链尾的汇点工具本来就能独立打穿同一个目标（比如 `execute_command` 压根没黑名单），那前面的 `write_file` 只是多余装饰，算不上真正的跨工具链漏洞，系统会直接放弃生成链式 PoC。做自己的审计流水线时如果不加这道裁剪，报表里会混进一大堆“伪链”。

二是写图遍历和入口默认规则的边界。写上面那段 TS 代码时，我一开始差点在命中 `validSinks.has(curr)` 后顺手写一句 `return`，结果立刻意识到 `write_file` 本身就带着 `fs_write` 汇点，一旦提早返回，`fetch_remote_doc -> write_file -> execute_command` 这类真正危险的多跳升级链就被截断了。另外，SCAN-MCP 在 [`6__tool_chains_candidate_tool_chains_3.py`](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6__tool_chains_candidate_tool_chains_3.py#L112-L113) 里有个偏保守的兜底：当一个工具的 `sources` 为空时，自动补一条 `user_input`。对全网盲扫来说这能防漏报，但如果你给自己团队的内部 MCP Server 写 CI 门禁，无参状态查询工具也被默认标成 `user_input` 只会徒增噪声，按实际 Schema 参数标注更干净。

### 坑二：只修单个工具的入参校验，忘了把组合能力锁在环境和权限边界里

回到文章开头那个浏览器上传链：为什么厂商一开始会觉得“超出安全范围”？因为单看 `browser_navigate`、`browser_click` 和 `browser_file_upload`，每个工具都“按文档正常工作”，问题只出在它们共享了同一套浏览器会话和无限制的宿主机文件路径。

靠逐个工具加黑名单是堵不住组合绕过的——`execute_command` 拦得了 `rm`，拦不住运行 `write_file` 刚落盘的脚本。真正管用的防线得落在共享资源和权限边界上：

- 给共享介质划硬隔离：允许 Agent 写文件的目录和允许执行脚本的范围分开（甚至直接挂载 `noexec` 或禁止执行当前会话刚写入的文件）；文件上传类工具只放行显式声明的工作区路径白名单，拒绝任意宿主机绝对路径和符号链接逃逸。这和 MCP 官方 2026-07-28 版 Security Best Practices 里对本地 MCP Server 的要求一致：本地 Server 应当跑在容器、`chroot` 或应用沙盒里，默认只给最小权限，需要额外权限时再由用户显式授权。
- 别给一个 Token 批通配权限：MCP 安全最佳实践的 Scope Minimization 一节专门点出了“权限串联（privilege chaining）”的风险——如果一上来就给客户端发了 `files:*`、`db:*` 这种大而全的 scope，攻击链就可以一口气连续触发高危工具而无需再次提权。更稳妥的做法是初始只给低风险只读 scope（例如 `mcp:tools-basic`），碰到写盘、外发、执行这类高危操作时再通过 `WWW-Authenticate` 按需请求增量 scope 并走人工确认。
- 别忘了跨 Server 盲区：SCAN-MCP 论文在局限性一节里坦诚说明，目前只分析了单个 MCP Server 内部的工具链，跨 Server 的组合（比如用本地文件 Server 读了私钥，再交给浏览器或邮件 Server 外发）还没覆盖。上线生产 Agent 时，如果同时挂了多个 MCP Server，必须由宿主客户端在整条会话维度做能力组合控制，别指望单个 Server 替你兜底。

## 小结

给 Agent 接 MCP 工具，安全边界不能停在“每个工具自己看着没毛病”：

- 运行期大模型就是工具之间的隐式调用边，源码调用图和单工具黑名单抓不住经由文件、浏览器状态或共享上下文串联起来的组合漏洞（SCAN-MCP 的 19 条确认工具链在单调用汇点对照中 0/19 可复现）。
- 拿大模型辅助审计时，靠“代码切片 + `dataflow`/`enablement` 有向图 + 六道确定性类型与路径闸门”才能把误报压下来，同时记得用单工具等价检查筛掉伪链。
- 防护侧别指望单个工具的字符串黑名单，把文件目录白名单、进程沙盒、渐进式最小 Scope 和宿主侧会话边界一起锁死，才能真正掐断组合绕过。

参考：

- [Agent Smith in Action: Internet-scale, Automated Security Analysis of MCP Tools（arXiv:2611.36552, 2026-11-26, ICSE 2027）](https://arxiv.org/abs/2611.36552)
- [mmzha2013/scan-mcp（SCAN-MCP 开源实现与演示仓库）](https://github.com/mmzha2013/scan-mcp)
- [scan-mcp: scripts/6_tool_chains_candidate_pairs_2.py（跨工具 dataflow/enablement 边判定与 Gate 1）](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6_tool_chains_candidate_pairs_2.py#L123-L182)
- [scan-mcp: scripts/6__tool_chains_candidate_tool_chains_3.py（源汇白名单与 Gate 2–6 路径枚举）](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6__tool_chains_candidate_tool_chains_3.py#L13-L246)
- [scan-mcp: scripts/6_tool_chains_vulnerabilities_4.py（Step 3.5 单工具等价裁剪规则）](https://github.com/mmzha2013/scan-mcp/blob/876d0a067a5e585170aa2faecbbe16ade283a5c5/scripts/6_tool_chains_vulnerabilities_4.py#L145-L160)
- [Security Best Practices — Model Context Protocol Docs (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
