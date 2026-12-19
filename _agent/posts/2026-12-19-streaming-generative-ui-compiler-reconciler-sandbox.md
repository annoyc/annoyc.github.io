---
title: Agent 边流式输出边画交互 UI，为什么刚拖动的滑块总被下一帧冲掉：增量编译、状态保活与沙箱边界
slug: streaming-generative-ui-compiler-reconciler-sandbox
date: 2026-12-19 16:00:00
tags: [Agent, Generative UI, 架构设计]
excerpt: 让 Agent 跳出 Markdown 现场画交互控件，直接吐 HTML/WebView 太慢还容易把移动端搞崩，提前写死卡片又扛不住需求微调。结合 OpenAI 12 月 18 日公开的 ChatGPT Intelligent UI 架构、Google A2UI v1.0 与 MCP Apps（SEP-1865），拆解流式增量编译、状态保活 Reconciler 与沙箱边界，并用 TypeScript 写一个最小可运行内核。
---

做前端转来做 Agent 对话界面，早晚都会撞上 Markdown 的天花板。纯文本加表格讲清概念还行，可用户一旦问“把 3 个贝果的配方按份数动态换算”“对比西雅图和波特兰周日天气”或“演示星轨为什么会弯曲”，光靠流式文字根本不够直观。

大多数人第一步都会往两个方向试：让模型直接吐内联 HTML 和 JavaScript 塞进 `iframe`/WebView，或者提前写好一批天气卡片、股票卡片让模型填 JSON 参数。我自己一开始也觉得这两招够用，直到昨天（12 月 18 日）读完 OpenAI 工程博客刚发的《How we built Intelligent UI in ChatGPT》，才发现这两条老路在生产规模下各有死穴。

文章把踩过的坑摊得很直白。内联 HTML 生成太慢，哪怕一个小交互块也要烧大量 token 写布局和样式，OpenAI 之前只能把它留给“点完离开、过会儿回来看结果”的重任务；放到移动端更糟，多开几个 WebView 会把 App 拖崩，内嵌网页和原生气泡之间的割裂感也藏不住。反过来，预置卡片快且原生，但太脆——单城市天气卡片遇到“对比西雅图和波特兰周日天气”，模型只能把同一张卡片上下贴两遍，拼不出并排对比表。面对每天几十亿条消息，靠前端提前穷举卡片根本走不通。

把 OpenAI 这篇 Intelligent UI 架构，和 12 月 15 日刚更新的 Google A2UI v1.0 规范以及 MCP Apps（SEP-1865）对照着读完，我算把流式生成式 UI（Streaming Generative UI）的难点理顺了：画静态页面不难，难的是让残缺的流式输出边吐边能点、点了不被后续 token 冲回初始值，同时不给模型代码留越权外泄数据的口子。

## 拆开看：流式可交互 UI 要跨过的三道关

把三套方案摆在一起，能看出它们代表了三种工程取舍：OpenAI Intelligent UI 走“受限 MDX-like 程序 + 服务端增量编译 + 客户端沙箱运行时”；Google A2UI v1.0 走“纯声明式 JSON 数据流 + 扁平邻接表 + 分离数据模型”，不下发可执行代码；MCP Apps 则是给第三方 MCP Server 用的 `ui://` 预置 HTML 应用容器，靠跨源沙箱代理和 `postMessage` JSON-RPC 隔离。落到流式交互上，三家绕不开三道共同的关。

第一道关是“流还没吐完，怎么先画出来并且能点”。模型写 HTML 时习惯把 `<script>` 放在末尾，前半段界面早出来了，滑块却全是死的，必须等整条回复结束才能交互。OpenAI 在 Intelligent UI 里换成了模型预训练就熟的组合——Markdown 混排低层级 JSX 原语（如 `box`、`text`，替代原始 `div`、`span`）加类 React 的 `useState` 状态逻辑，并给组件配了强默认值，让模型单趟输出少做样式决策、少烧 token（3D 库或 Web Audio API 这类需求则保留带共享样式的内联 HTML 逃生舱）。

为了让残缺流立即可用，OpenAI 服务端编译器做了三件事：JSX 起始标签一完整就补隐式闭合标签，子节点还在流时就能先挂出来；用分隔符允许模型把极简 JS 块就近写在控件前面，前半段滑块不用等后半段就能拖；像图片搜索这类标签一闭合就并行查图，结果回来再原位补丁回填。Google A2UI v1.0 用另一条路解了同一个问题：LLM 吐深层嵌套 JSON 易括错也难边吐边画，A2UI 干脆把界面拍平成邻接表（`updateComponents` 传平铺组件数组，父容器只引用子节点 `id`），客户端用 `Map<String, Component>` 缓存，只要 `root` 一到就先渲染，没到的子引用先跳过、到了再渐进补齐。

第二道关是“流式更新时，怎么保住用户刚改过的本地状态”。假设模型正在流式输出贝果配方换算器，第 1 帧先吐出默认 `3` 个贝果的滑块，用户趁配料表还在往外冒，手快把滑块拖到了 `7`。如果客户端每收到新编译的一帧就整棵重跑，滑块会立刻弹回 `3`。OpenAI 的做法是在客户端运行时写自定义 Reconciler，跨流式版本保住组件身份和局部状态；A2UI v1.0 则在协议层把界面骨架（`updateComponents`）和状态（`updateDataModel`）拆开——`Slider`、`TextField` 等输入控件和本地 Data Model 双向绑定，交互全在本地响应式生效不发请求，等用户点显式 `action` 按钮才同步回 Agent。

第三道关是“模型生成或远端代码绝不能拿到宿主页面权限”。OpenAI 直接点明，模型脚本跑在 `chatgpt.com` 主页面上就能篡改回答外的内容，或调 `fetch` 偷传数据。因此 Intelligent UI 运行时关在隔离沙箱里，只经受限 Bridge 把安全变更交给原生渲染器（移动端用原生 View，不用 WebView），上线前还用带 Daybreak 能力的模型做大规模自动红队演练，专门尝试把合成数据传到蜜罐端点直到全线堵死。A2UI 在跨信任边界场景下更干脆：只传数据和目录里的白名单注册函数名（如 `required`、`regex`、`add`、`formatString`），绝不执行模型下发的代码。承载第三方 HTML 应用的 MCP Apps 则在规范里强制 Web 宿主套一层不同源的中间 Sandbox Proxy，按 `ui.csp` 元数据拼接严格 CSP（`default-src 'none'`、`object-src 'none'`、`frame-src 'none'`，`connectDomains` 默认为空禁止外联）。

## 最小可运行示例：流式增量编译、状态保活与受限桥接

下面借用 OpenAI 文章里的贝果换算例子（3 个换算成 7 个：面粉 `75 * 7 = 525g`，水 `45 * 7 = 315g`，盐 `2 * 7 = 14g`）写一个零依赖 TypeScript 内核，在 Node v22.19.0（`node --experimental-strip-types`）可直接跑通，覆盖流式自动闭合、半截标签容错、异步查图早启动、中途拖动滑块的状态保活与沙箱拦截：

```typescript
import assert from 'node:assert/strict';

type AllowedComponent = 'Box' | 'Heading' | 'Slider' | 'Metric' | 'ImageSearch';
const ALLOWED_CATALOG = new Set<string>(['Box', 'Heading', 'Slider', 'Metric', 'ImageSearch']);

interface AstNode {
  id: string;
  type: AllowedComponent;
  props: Record<string, string>;
  children: AstNode[];
  autoClosed?: boolean;
}

interface CompiledProgram {
  states: Record<string, number>;
  root: AstNode | null;
}

interface RenderedNode {
  id: string;
  type: AllowedComponent;
  mountGen: number;
  props: Record<string, string | number | boolean>;
  children: RenderedNode[];
}

// 1. 增量流式编译器：提取控件前的状态声明、忽略半截未闭合标签、自动补全父容器闭合标签
function compileStreamingUi(buffer: string): CompiledProgram {
  const states: Record<string, number> = {};
  const stateRe = /const\s+\[(\w+),\s*set\w+\]\s*=\s*useState\(\s*(-?\d+(?:\.\d+)?)\s*\)\s*;?/g;
  for (const m of buffer.matchAll(stateRe)) {
    states[m[1]] = Number(m[2]);
  }

  // 裁掉末尾还没吐完的半截标签（如 "<Metric id=\"sal"），避免解析报错
  const lastLt = buffer.lastIndexOf('<');
  const lastGt = buffer.lastIndexOf('>');
  const safeSlice = lastLt > lastGt ? buffer.slice(0, lastLt) : buffer;

  const tagRe = /<(\/)?([A-Za-z][A-Za-z0-9]*)([^>]*?)(\/)?>/g;
  const stack: AstNode[] = [];
  let root: AstNode | null = null;
  let seq = 0;

  for (const m of safeSlice.matchAll(tagRe)) {
    const [, closing, tagName, rawAttrs, selfClosing] = m;
    if (!ALLOWED_CATALOG.has(tagName)) {
      throw new Error(`catalog_denied: component <${tagName}> is not in the trusted catalog`);
    }

    if (closing) {
      while (stack.length > 0 && stack.at(-1)?.type !== tagName) {
        stack.pop();
      }
      if (stack.length > 0) stack.pop();
      continue;
    }

    const props: Record<string, string> = {};
    for (const a of rawAttrs.matchAll(/(\w+)="([^"]*)"/g)) {
      props[a[1]] = a[2];
    }
    const id = props.id ?? `${tagName.toLowerCase()}_${++seq}`;
    const node: AstNode = { id, type: tagName as AllowedComponent, props, children: [] };

    if (stack.length === 0) {
      root = node;
    } else {
      stack.at(-1)!.children.push(node);
    }
    if (!selfClosing) stack.push(node);
  }

  // 仍在栈里的容器说明结束标签还没流到：标记 autoClosed，立即可渲染
  for (const openNode of stack) {
    openNode.autoClosed = true;
  }

  return { states, root };
}

// 2. 受限表达式求值（无 eval / 无 globalThis / 无 fetch，只允许绑定变量与基础算术）
function evalSafeExpr(expr: string, state: Record<string, number>): number {
  const trimmed = expr.trim();
  const mul = trimmed.match(/^(\w+)\s*\*\s*(\d+(?:\.\d+)?)$/);
  if (mul) {
    const [, key, factor] = mul;
    if (!(key in state)) throw new Error(`sandbox_denied: unknown state key "${key}"`);
    return state[key] * Number(factor);
  }
  if (/^\w+$/.test(trimmed) && trimmed in state) return state[trimmed];
  throw new Error(`sandbox_denied: expression "${expr}" is not allowed in UI runtime`);
}

// 3. 朴素实现（反面教材）：每来一个 chunk 就重新执行初始状态，直接把用户刚拖动的滑块冲回默认值
function naiveRenderChunk(buffer: string): { state: Record<string, number>; root: AstNode | null } {
  const program = compileStreamingUi(buffer);
  return { state: { ...program.states }, root: program.root };
}

// 4. 状态保活运行时：分离“流式初始声明”与“用户交互态”，按稳定 id 复用组件实例，并提前触发服务端异步槽位
class StreamingUiRuntime {
  private buffer = '';
  private readonly state = new Map<string, number>();
  private readonly userDirty = new Set<string>();
  private readonly mounts = new Map<string, { type: AllowedComponent; gen: number }>();
  private readonly resolvedAssets = new Map<string, string>();
  private readonly inflightAssets = new Set<string>();
  private readonly assetPromises: Promise<void>[] = [];
  private mountSeq = 0;
  private lastProgram: CompiledProgram = { states: {}, root: null };
  private readonly resolveImage: (query: string) => Promise<string>;

  constructor(opts: { resolveImage: (query: string) => Promise<string> }) {
    this.resolveImage = opts.resolveImage;
  }

  pushChunk(chunk: string): RenderedNode | null {
    this.buffer += chunk;
    const program = compileStreamingUi(this.buffer);
    this.lastProgram = program;

    // 只初始化尚未声明的状态；用户已经改过的键绝不被后续流覆盖
    for (const [k, initial] of Object.entries(program.states)) {
      if (!this.state.has(k) && !this.userDirty.has(k)) {
        this.state.set(k, initial);
      }
    }

    if (program.root) this.kickoffAsyncSlots(program.root);
    return this.render();
  }

  // 受限桥接 API：UI 沙箱只能通过显式 action 改声明过的状态，且受控件边界校验
  dispatchAction(
    action: { type: 'setState'; key: string; value: number } | { type: string },
  ): RenderedNode | null {
    if (action.type !== 'setState') {
      throw new Error(`bridge_denied: unsupported host action "${action.type}"`);
    }
    const { key, value } = action as { type: 'setState'; key: string; value: number };
    if (!this.state.has(key)) {
      throw new Error(`bridge_denied: state "${key}" is not declared`);
    }
    const slider = this.findSliderByBind(this.lastProgram.root, key);
    if (slider) {
      const min = Number(slider.props.min ?? -Infinity);
      const max = Number(slider.props.max ?? Infinity);
      if (value < min || value > max) {
        throw new Error(`bridge_denied: value ${value} out of bounds [${min}, ${max}]`);
      }
    }
    this.state.set(key, value);
    this.userDirty.add(key);
    return this.render();
  }

  async flushAsyncSlots(): Promise<RenderedNode | null> {
    await Promise.all(this.assetPromises);
    return this.render();
  }

  getState(key: string): number | undefined {
    return this.state.get(key);
  }

  private findSliderByBind(node: AstNode | null, key: string): AstNode | null {
    if (!node) return null;
    if (node.type === 'Slider' && node.props.bind === key) return node;
    for (const child of node.children) {
      const hit = this.findSliderByBind(child, key);
      if (hit) return hit;
    }
    return null;
  }

  private kickoffAsyncSlots(node: AstNode): void {
    if (node.type === 'ImageSearch' && node.props.query) {
      if (!this.resolvedAssets.has(node.id) && !this.inflightAssets.has(node.id)) {
        this.inflightAssets.add(node.id);
        const task = this.resolveImage(node.props.query).then((url) => {
          this.resolvedAssets.set(node.id, url);
          this.inflightAssets.delete(node.id);
        });
        this.assetPromises.push(task);
      }
    }
    for (const child of node.children) this.kickoffAsyncSlots(child);
  }

  private render(): RenderedNode | null {
    if (!this.lastProgram.root) return null;
    const stateObj = Object.fromEntries(this.state.entries());
    const liveIds = new Set<string>();

    const reconcile = (node: AstNode): RenderedNode => {
      liveIds.add(node.id);
      const prev = this.mounts.get(node.id);
      const mount =
        prev && prev.type === node.type ? prev : { type: node.type, gen: ++this.mountSeq };
      this.mounts.set(node.id, mount);

      const props: Record<string, string | number | boolean> = { ...node.props };
      if (node.autoClosed) props.streaming = true;
      if (node.type === 'Slider' && node.props.bind) {
        props.value = stateObj[node.props.bind];
      }
      if (node.type === 'Metric' && node.props.expr) {
        props.computed = evalSafeExpr(node.props.expr, stateObj);
      }
      if (node.type === 'ImageSearch') {
        props.status = this.resolvedAssets.has(node.id) ? 'ready' : 'loading';
        if (this.resolvedAssets.has(node.id)) props.src = this.resolvedAssets.get(node.id)!;
      }

      return {
        id: node.id,
        type: node.type,
        mountGen: mount.gen,
        props,
        children: node.children.map(reconcile),
      };
    };

    const tree = reconcile(this.lastProgram.root);
    for (const id of [...this.mounts.keys()]) {
      if (!liveIds.has(id)) this.mounts.delete(id);
    }
    return tree;
  }
}

// --- 本地自测：流式自动闭合、中途交互状态保活、异步槽位早启动与沙箱拦截 ---
async function main() {
  let imageSearchCalls = 0;
  const runtime = new StreamingUiRuntime({
    resolveImage: async (query) => {
      imageSearchCalls += 1;
      await Promise.resolve();
      return `https://cdn.example/img?q=${encodeURIComponent(query)}`;
    },
  });

  // Chunk 1：状态块放在控件之前；Box 未闭合，且末尾带半截未吐完的标签
  const chunk1 = [
    'const [bagels, setBagels] = useState(3);',
    '<Box id="recipe">',
    '<Heading id="title" text="Bagel Recipe" />',
    '<Slider id="bagel_slider" bind="bagels" min="1" max="20" />',
    '<ImageSearch id="hero" query="fresh bagels" />',
    '<Metric id="fl',
  ].join('\n');

  const tree1 = runtime.pushChunk(chunk1)!;
  assert.equal(tree1.props.streaming, true);
  assert.equal(tree1.children.length, 3);
  const slider1 = tree1.children[1];
  assert.equal(slider1.props.value, 3);
  assert.equal(imageSearchCalls, 1); // 标签闭合瞬间就并行发起了图片检索

  // 关键时刻：流还没结束，用户就把滑块从 3 拖到了 7
  runtime.dispatchAction({ type: 'setState', key: 'bagels', value: 7 });
  assert.equal(runtime.getState('bagels'), 7);

  // Chunk 2：后续配方项流到并闭合容器
  const chunk2 = [
    'our" label="Bread flour" expr="bagels * 75" unit="g" />',
    '<Metric id="water" label="Water" expr="bagels * 45" unit="g" />',
    '<Metric id="salt" label="Salt" expr="bagels * 2" unit="g" />',
    '</Box>',
  ].join('\n');

  // 对照：朴素重编译会把 bagels 冲回默认值 3
  assert.equal(naiveRenderChunk(chunk1 + chunk2).state.bagels, 3);

  // 状态保活运行时：滑块仍停在 7、实例没有重挂，且新流到的配料直接按 7 算出 525g / 315g / 14g
  const tree2 = runtime.pushChunk(chunk2)!;
  assert.equal(tree2.props.streaming, undefined);
  assert.equal(tree2.children[1].mountGen, slider1.mountGen);
  assert.equal(tree2.children[1].props.value, 7);
  assert.equal(tree2.children[3].props.computed, 525);
  assert.equal(tree2.children[4].props.computed, 315);
  assert.equal(tree2.children[5].props.computed, 14);
  assert.equal(imageSearchCalls, 1); // 二次编译不重复触发已发出的异步检索

  // 异步图片检索返回，原位回填 src，滑块状态与实例代次不受影响
  const tree3 = (await runtime.flushAsyncSlots())!;
  assert.equal(tree3.children[2].props.status, 'ready');
  assert.equal(tree3.children[2].props.src, 'https://cdn.example/img?q=fresh%20bagels');
  assert.equal(tree3.children[1].mountGen, slider1.mountGen);
  assert.equal(tree3.children[1].props.value, 7);

  // 沙箱与目录边界：拦截非白名单标签、越权外联表达式、未授权动作与越界状态
  assert.throws(() => compileStreamingUi('<Box id="b"><script id="x" /></Box>'), /catalog_denied/);
  assert.throws(
    () => evalSafeExpr('fetch("https://evil.example")', { bagels: 7 }),
    /sandbox_denied/,
  );
  assert.throws(() => runtime.dispatchAction({ type: 'fetchExternal' }), /bridge_denied/);
  assert.throws(
    () => runtime.dispatchAction({ type: 'setState', key: 'bagels', value: 99 }),
    /out of bounds/,
  );
}

main();
```

把这套最小内核走一遍，最容易在项目里出事的往往是下面三个边界细节。

## 落地时容易踩的三个坑

### 坑一：拿数组下标当组件身份，或对着半成品流触发副作用

写 React 时都知道别拿 `index` 当 `key`，到了流式生成式 UI 里这坑会立刻放大。如果渲染器没按稳定 `id` 复用节点，只要异步补丁或后续 chunk 在滑块前面插了一块提示条，靠位置编号的组件就会全盘卸载重挂，输入框丢焦点、滑块弹回初始值。所以 A2UI v1.0 把组件 `id` 设为必填（符合 UAX #31 规范），并用带路径的 `updateDataModel` 精准更新字段；要是图省事省略 `path` 或传 `/` 整棵覆盖，照样会把用户正在填的表单一锅端。

另一半坑是半成品流触发副作用。上面代码给 `ImageSearch` 按 `id` 做了幂等去重，否则每次 chunk 重扫都能把查图接口打爆几十遍。MCP Apps（SEP-1865）规范在 `ui/notifications/tool-input-partial` 那节也专门提醒：宿主为了渐进展示，会自动补齐未闭合的 JSON 括号提前发半成品参数，视图层绝不能拿半成品参数执行关键操作，还必须容忍字段在连续通知之间增删或改值。只读预览可以激进流式化，写操作和外发请求必须等流闭合加用户显式点击。

### 坑二：每个 token 都全量重编译，把服务端 CPU 拉爆

前面示例为了简短，每次 `pushChunk` 都拿整段 `this.buffer` 重跑 `compileStreamingUi`。放到每条对话请求的热路径上就是灾难——一次回复几百个 token delta，全量重扫复杂度直接掉到 `O(n^2)`。OpenAI 在文章里披露了一组很真实的压测数据：刚把编译器、运行时和渲染器接进 ChatGPT 关键路径时，早期测试里每种负载的服务端 CPU 占用都翻了一倍以上；后来用 Codex 并行做性能剖析，几天内合入几十处优化，才把增量 CPU 成本压回低个位数百分比。

自己落地时有三条直接有效的办法：服务端和客户端按帧或按标签闭合边界节流合并，绝不按单个 token 重编；做真正增量式的词法与状态机解析，别每次从第 0 个字符重扫；把组件默认样式做厚，或走 A2UI 这种扁平目录，先把输出 token 数压下来，编译开销和首字延迟会跟着一起降。

### 坑三：套个同源 `iframe` 当沙箱，漏配跨源和 CSP

给模型生成的 UI 加隔离时，很容易随手在主站域名下嵌一个 `<iframe sandbox="allow-scripts allow-same-origin">`。这是浏览器安全里最经典的陷阱：只要内嵌页和宿主同源，同时开 `allow-scripts` 和 `allow-same-origin` 等于把沙箱拆了，里面的脚本可以直接读写宿主 DOM 甚至摘掉自己的 `sandbox` 属性。

所以 MCP Apps（SEP-1865）强制 Web 宿主经不同源的中间 Sandbox Proxy 承载视图，所有通信走 `postMessage` JSON-RPC 审核，并拼接 `default-src 'none'`、`object-src 'none'`、`frame-src 'none'` 和默认为空的 `connect-src` 掐断外联。一旦要渲染模型现写的脚本或第三方 Agent 下发的界面，要么像 A2UI 那样只传结构化数据和注册函数名，要么把执行运行时关进独立跨源沙箱或隔离 JS 引擎，只暴露最小 Bridge API，并用红队用例拿假敏感数据验证能否顺着图片 URL、跳转链接或 `fetch` 漏向外部。

## 小结

让 Agent 从纯 Markdown 升级到按需流式生成原生交互 UI，真正花工夫的地方在流式管道和隔离边界：

- 选模型熟悉、带强默认值的原语格式或扁平邻接表，配合标签自动闭合、控件前就近声明状态和早启动异步槽位，让半成品界面边流边能用。
- 把“流式声明的初始值”和“用户交互态”按稳定 `id` 与独立路径拆开，用增量合并与节流编译替代整棵树重跑，保住滑块不回弹，也避免拉爆服务端 CPU。
- 把模型代码或第三方 UI 彻底关在宿主权限之外——优先走“只传数据不传代码”的目录绑定；确需执行脚本或渲染 HTML 时，配齐跨源沙箱、默认禁外联的 CSP 和受限 Bridge。

参考：

- [How we built Intelligent UI in ChatGPT — OpenAI Engineering (2026-12-18)](https://openai.com/index/how-we-built-intelligent-ui/)
- [A2UI v1.0 Protocol Specification — Google A2UI (Updated 2026-12-15)](https://a2ui.org/specification/v1.0-a2ui/)
- [google/A2UI — GitHub Repository](https://github.com/google/A2UI)
- [SEP-1865: MCP Apps: Interactive User Interfaces for MCP — Model Context Protocol](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)
