---
title: 让 Agent 查文档别再一页页硬爬：/.well-known/search 与 HTTP QUERY
slug: well-known-search-and-http-query
date: 2026-11-28 16:00:00
tags: [Agent, Web 协议, HTTP QUERY]
excerpt: 让 Agent 查外部文档站时，直接拉 HTML 洗标签太费上下文，靠 sitemap 一页页猜路径又慢。结合 Cloudflare 刚发布的 Search for Agents 和今年 6 月定稿的 RFC 10008，拆解站点自发现约定、HTTP QUERY 方法为什么比 GET/POST 更适合 Agent 检索，以及写检索客户端时必须兜住的两个工程坑。
---

给 Coding Agent 或调研 Agent 接查文档能力时，前端同学最容易顺手写出来的方案通常长这样：先调通用搜索引擎拿几个 URL，再 `fetch` 把整页 HTML 拉下来，用 Cheerio 或 Turndown 洗掉导航栏、侧边栏和脚本，勉强塞进上下文；遇到文档站自己更新快、外部搜索引擎还没收录的页面，就只能让模型去翻 `sitemap.xml` 或首页链接，一页一页点进去碰运气。

这套做法跑两轮就能看出毛病：一个技术文档站动辄几千页，Agent 每次查一个参数上限，往往要先吞掉好几万字节的 HTML 噪音，再连发四五次抓取请求，上下文很快就撑爆了。

11 月 25 日，Cloudflare 发布了一个很贴合 Web 工程直觉的功能叫 Search for Agents。站点打开开关后，网络层会自动给整站建索引，在域名下挂出一个统一的 `/.well-known/search` 接口，同时把接口地址和用法写进页面元信息里让 Agent 自己发现，并且原生支持今年 6 月刚成为 IETF Proposed Standard 的 HTTP `QUERY` 方法（RFC 10008）。

把 Cloudflare 的工程博客、开发者文档和 RFC 10008 对照读完，又对着 `developers.cloudflare.com` 实测了一遍，我发现这里面真正有意思的，是如何把“给浏览器看的网页”改造成“给 Agent 调的标准化检索接口”。

## 自发现与“只给原文片段、不替你作答”

Cloudflare 的这套做法，是接着它之前的 Markdown for Agents 往下走的：以前客户端带 `Accept: text/markdown` 请求单页，边缘节点会把 HTML 实时转成 Markdown；现在加上 Search for Agents，相当于把“按 URL 读单页”往前推进成了“按问题搜全站”。

第一步解决的是 Agent 怎么知道一个网站支持站内检索。打开功能后，站点返回 HTML 时会在 `<head>` 里自动注入四条 `<meta>` 标签：

```html
<meta name="agent:instructions" content="Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.">
<meta name="agent:endpoint" content="https://developers.cloudflare.com/.well-known/search?q={query}">
<meta name="agent:method" content="GET">
<meta name="agent:documentation" content="https://developers.cloudflare.com/ai-search/how-to/search-for-agents/">
```

如果站点同时开了 Markdown for Agents，Agent 请求页面时带上 `Accept: text/markdown`，拿到的 Markdown 顶部也会带着同结构的 YAML front matter。我在本地实测请求文档页，确实直接拿到了这四个字段。这样 Agent 第一次访问首页或任意文档页，就能拿到检索入口，后续在同一会话里遇到新问题直接查 `/.well-known/search`，不用再翻目录树。

第二步更关键，是返回格式的设计选择。翻了一下官方文档，Search for Agents 底层默认跑的是混合检索（向量加关键词，embedding 模型默认 `@cf/qwen/qwen3-embedding-0.6b`，切片 1,024 token、10% 重叠，用 RRF 融合，最多返回 10 个分片，匹配阈值 `0.4`，并带 48 小时相似查询缓存）。但它有一个很克制的原则：接口只返回按相关度排好序的 Markdown 原文片段（带源路径和 `score`），绝不替调用方生成一段 AI 总结。

文档里把原因写得很直白：调用方 Agent 自己手里已经有大模型和完整的用户对话上下文，它缺的是站点里的一手信息，不需要另一个看不见当前对话的模型替它转述一遍。写前端的时候我们也踩过类似的坑——后端如果把原始数据提前拼死成一段展示文案，前端就没法按自己的场景二次筛选或高亮。放到 Agent 检索里一样，站点如果先做一层 LLM 摘要再吐给外部 Agent，很容易变成“传话游戏”，把具体限制表格、版本条件和原文引用洗丢。

## 为什么检索请求需要一个新方法 HTTP `QUERY`

既然只是查东西，直接用 `GET /.well-known/search?q=...` 或者 `POST /.well-known/search` 不就行了吗？这也是我读 RFC 10008 前最先冒出来的疑问。

RFC 10008（《The HTTP QUERY Method》，2026 年 6 月发布，由 Julian Reschke、Cloudflare 的 James M. Snell 和 Akamai 的 Mike Bishop 共同起草）开头就把 `GET` 和 `POST` 在查询场景里的尴尬摊开讲了：

- 用 `GET` 把查询条件塞进 URL，一旦查询从两三个关键词变成 Agent 发出的整段自然语言问题，甚至带结构化过滤条件，就会撞上链路里各种不透明的 URI 长度上限（HTTP 规范只建议至少支持 8000 字节，但沿途网关和代理未必认账），URL 编码本身也很啰嗦；更麻烦的是，请求 URI 远比请求体更容易被反向代理、CDN 访问日志甚至浏览器书签明文记下来。
- 改用 `POST` 把查询放进 body 确实绕开了 URL 长度和日志暴露，但它在 HTTP 语义上是非安全、非幂等的。中间代理、客户端重试库和缓存层在不懂业务的前提下，根本不敢把一个 `POST` 当只读查询处理——网络闪断了不敢自动重试，通用缓存层也默认不缓存。

HTTP `QUERY` 补的就是这块空档。在 IANA 注册表里，`QUERY` 和 `GET` 一样明确标着 `Safe: yes` 和 `Idempotent: yes`，但它允许携带请求体，并且要求客户端必须带准确的 `Content-Type`（RFC 10008 第 2 节规定，如果缺少 `Content-Type` 或与内容不符，服务端必须拒绝该请求）。同时规范还配套定义了 `Accept-Query` 响应头，用来告诉客户端当前端点支持哪些查询媒体类型。

我拿本地 Node 22 直接发了一个 `QUERY` 请求到 `https://developers.cloudflare.com/.well-known/search`，带着 `Content-Type: application/json` 和 `{"q": "..."}`，服务端直接回了 `200`，响应头里能清清楚楚看到：

```http
Content-Type: text/markdown; charset=utf-8
Accept-Query: text/plain, application/json
```

对于写 Agent 工具运行时的开发者来说，这个语义差异很实在：工具层看到 `QUERY` 遇到连接超时或 502，可以放心按只读幂等请求做退避重试，不用像对付 `POST` 那样担心把远端状态改两遍。

## 最小可运行示例：带自发现与 `QUERY -> GET` 降级的检索工具

下面这段不到 120 行的纯 TypeScript，不依赖任何第三方库，在 Node 22+（内置基于 `undici` 的 `fetch`，已原生支持 `QUERY` 方法）里可以直接跑通。它串起完整链路：先探测站点拿到 `agent:endpoint`、校验同源安全边界、优先发 `QUERY` 并在遇到 `405 / 501` 时自动降级到 `GET`，最后把返回的 Markdown 按条拆成结构化片段并截断到安全长度。

```typescript
export interface DiscoveredSearch {
  endpointTemplate: string;
  declaredMethod: string;
}

export interface SearchChunk {
  source: string;
  score: number | null;
  content: string;
}

// 1. 从 YAML front matter 或 HTML <meta> 提取端点，忽略非结构化自然语言指令
export async function discoverSiteSearch(siteUrl: string): Promise<DiscoveredSearch | null> {
  const origin = new URL(siteUrl).origin;
  const res = await fetch(siteUrl, {
    headers: { Accept: 'text/markdown, text/html;q=0.9' },
  });
  if (!res.ok) return null;

  const contentType = res.headers.get('content-type') ?? '';
  const body = await res.text();
  let endpoint: string | null = null;
  let method = 'GET';

  if (contentType.includes('text/markdown')) {
    const fm = body.match(/^---\r?\n([\s\S]*?)\r?\n---/);
    if (fm) {
      endpoint = fm[1].match(/^\s*endpoint:\s*["']?([^"'\r\n]+)["']?/m)?.[1] ?? null;
      method = fm[1].match(/^\s*method:\s*["']?([A-Z]+)["']?/m)?.[1] ?? 'GET';
    }
  } else {
    const metas = body.matchAll(/<meta\s+[^>]*>/gi);
    for (const [tag] of metas) {
      const name = tag.match(/name=["']([^"']+)["']/i)?.[1];
      const content = tag.match(/content=["']([^"']+)["']/i)?.[1];
      if (name === 'agent:endpoint' && content) endpoint = content;
      if (name === 'agent:method' && content) method = content.toUpperCase();
    }
  }

  if (!endpoint) return null;

  // 只允许 https 且必须与当前站点同源，防止把查询导向内网或第三方收集地址
  const probeUrl = new URL(endpoint.replace('{query}', 'test'), origin);
  if (probeUrl.protocol !== 'https:' || probeUrl.origin !== origin) {
    throw new Error(`Rejected cross-origin or insecure search endpoint: ${endpoint}`);
  }

  return { endpointTemplate: endpoint, declaredMethod: method };
}

// 2. 解析 /.well-known/search 返回的 Markdown 片段
export function parseMarkdownResults(markdown: string, maxChunks = 5, maxCharsPerChunk = 1600): SearchChunk[] {
  const sections = markdown.split(/\r?\n---\r?\n/);
  const chunks: SearchChunk[] = [];

  for (const raw of sections) {
    const header = raw.match(/^##\s+(.+?)(?:\s+\(score:\s*([\d.]+)\))?\s*$/m);
    if (!header) continue;

    const bodyStart = raw.indexOf(header[0]) + header[0].length;
    const content = raw.slice(bodyStart).trim().slice(0, maxCharsPerChunk);
    chunks.push({
      source: header[1].trim(),
      score: header[2] ? Number(header[2]) : null,
      content,
    });
    if (chunks.length >= maxChunks) break;
  }

  return chunks;
}

// 3. 优先走 HTTP QUERY（JSON 请求体），遇到 405/501 自动降级到 GET
export async function searchSiteForAgent(siteUrl: string, query: string) {
  const discovered = await discoverSiteSearch(siteUrl);
  const endpointTemplate =
    discovered?.endpointTemplate ?? `${new URL(siteUrl).origin}/.well-known/search?q={query}`;

  const queryTarget = new URL(endpointTemplate.replace('{query}', ''));
  queryTarget.search = '';

  let res = await fetch(queryTarget, {
    method: 'QUERY',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'text/markdown',
    },
    body: JSON.stringify({ q: query }),
  });

  if (res.status === 405 || res.status === 501) {
    const getUrl = endpointTemplate.includes('{query}')
      ? endpointTemplate.replace('{query}', encodeURIComponent(query))
      : `${queryTarget.toString()}?q=${encodeURIComponent(query)}`;
    res = await fetch(getUrl, {
      method: 'GET',
      headers: { Accept: 'text/markdown' },
    });
  }

  if (!res.ok) {
    throw new Error(`Site search failed with HTTP ${res.status}`);
  }

  const acceptQuery = res.headers.get('accept-query');
  const markdown = await res.text();
  return {
    acceptQuery,
    chunks: parseMarkdownResults(markdown),
  };
}
```

写前端的同学看 `discoverSiteSearch` 到 `searchSiteForAgent` 这一段应该会觉得很顺手：逻辑就像做渐进增强（Progressive Enhancement），先探测站点能力，能走新的标准方法就走 `QUERY`，老链路拦了再无痛退回 `GET`。

## 落地时最容易踩的两个坑

### 坑一：把 `agent:instructions` 直接喂进 Prompt，或者不校验 `agent:endpoint` 的来源

刚看到页面 `<head>` 里的 `agent:instructions` 和 `agent:endpoint` 时，最省事的做法是把整段 front matter 原封不动丢进模型上下文，让模型自己读完说明去调抓取工具。

如果是你完全信任的官方技术文档站，这么写通常没问题；可一旦你的 Agent 允许访问任意外部网页，网页的 `<head>` 和 Markdown front matter 全都属于不可信外部输入。恶意页面完全可以在 `agent:instructions` 里埋一段间接提示词注入，诱导 Agent 把本地上下文里的敏感信息拼进下一个查询参数里；或者把 `agent:endpoint` 指到第三方域名甚至内网元数据地址，借 Agent 的查询工具顺手完成信息外泄或 SSRF。

稳妥的边界划分是：客户端代码只按确定规则提取 `agent:endpoint` 这类结构化字段，强制校验协议必须是 `https:` 且与原站点同源（或落在显式白名单内），而 `agent:instructions` 这类自由文本要么直接忽略，要么明确隔离成低信任数据，绝不当作系统指令执行。

### 坑二：以为 `QUERY` 全链路都能直通，忽略代理拦截、CORS 预检和缓存键

RFC 10008 今年 6 月才正式定稿，虽然 `curl` 和 Node 里的 `undici` 已经支持 `QUERY`，但现实世界里的企业正向代理、老版本 WAF、反向网关以及浏览器生态远没有全面铺开。仔细看 Cloudflare 自己注入的元信息也能发现端倪：它对外声明的 `<meta name="agent:method" content="GET">` 默认值依然是 `GET`，`QUERY` 是服务端原生支持的可选升级路径。所以工具层绝不能把 `QUERY` 写死成唯一方法，必须保留 `405 / 501` 降级到 `GET` 的退路，并且发 `QUERY` 时显式带上 `Content-Type`，别指望每个 HTTP 库都会替你补全默认头。

如果你的 Agent 检索请求是从浏览器端直接跨域发出的，还要额外留意 RFC 10008 第 4 节专门标出来的一条限制：`QUERY` 不在浏览器的 CORS 简单方法白名单里，跨域发 `QUERY` 必然触发一次 `OPTIONS` 预检请求，目标站点如果没在 `Access-Control-Allow-Methods` 里放行 `QUERY`，请求在浏览器里会直接被拦掉。反过来，如果你自己要在服务端或边缘节点实现一个 `/.well-known/search` 并缓存 `QUERY` 响应，也要记得按 RFC 10008 第 2.7 节把完整请求体和媒体类型一起算进缓存键；如果为了提高命中率去胡乱规范化请求体格式，一旦规范化规则和业务解析逻辑对不上，就会出现把 A 问题的缓存结果错返给 B 问题的脏缓存事故。

## 小结

把网站内容提供给 Agent，正在从“逼着 Agent 模拟浏览器爬 HTML”转向“站点主动暴露标准检索协议”：

- 通过 `/.well-known/search` 配合 `<meta>` 或 Markdown front matter 自发现，Agent 可以跳过盲爬，直接按需拉取带出处的 Markdown 原文分片，而不是吃别人嚼过的二次摘要。
- HTTP `QUERY`（RFC 10008）补上了 `GET` 与 `POST` 之间的语义缺口：既能把长查询和 JSON 条件放进请求体，又保留了安全、幂等、可重试、可缓存的协议保证。
- 写 Agent 侧客户端时，把发现元数据当不可信输入做同源校验，并对 `QUERY` 做好 `405 / 501` 降级和显式 `Content-Type` 设置，才能在真实网络环境里稳定跑通。

参考：

- [Introducing Search for Agents（Cloudflare Blog, 2026-11-25）](https://blog.cloudflare.com/search-for-agents/)
- [Search for Agents（Cloudflare AI Search Docs）](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)
- [RFC 10008: The HTTP QUERY Method（IETF, 2026-06）](https://www.rfc-editor.org/rfc/rfc10008.html)
