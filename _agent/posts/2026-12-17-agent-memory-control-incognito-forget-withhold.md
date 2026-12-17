---
title: 让 Agent 忘掉一件事，为什么比记住还难：记忆控制、血缘索引与三态隔离
slug: agent-memory-control-incognito-forget-withhold
date: 2026-12-17 16:00:00
tags: [Agent, Agent Memory, 隐私安全]
excerpt: 大家做 Agent 记忆都在卷记住更多，12 月新论文 MemCtrl 测了 ChatGPT、Claude 和六个主流记忆框架，发现用户说“别记、忘掉或先别用”时几乎全线失守。拆解 ADD-only 架构、语义检索和多存储侧漏背后的原因，并用 TypeScript 写一个带血缘索引、写入门禁与可逆挂起的最小记忆层。
---

上个月记 Agent 跨会话记忆和离线“做梦”整理时，我满脑子想的还是怎么让它记更牢、召回更准。整个社区的评测风向其实也这样：LoCoMo、LongMemEval 都在比谁记得全、谁答得准。连 Mem0 今年升级平台新算法时，都把原本的 `ADD / UPDATE / DELETE` 两阶段提取直接换成了单轮 `ADD-only`（不覆盖也不删除旧记忆），官方迁移文档里给出的数据是 LoCoMo 涨到 91.6（+20）、LongMemEval 涨到 93.4（+26），提取延迟还砍了差不多一半。

可上周（12 月 10 日），苏黎世联邦理工学院（ETH Zürich）和新加坡国立大学（NUS）团队发了一篇反过来泼冷水的新论文《MemCtrl: Do users have control over their agent's memory?》（`arXiv:2612.16892`，作者包括 Florian Tramèr 和 Reza Shokri）。他们问了个很扎心的问题：记忆系统都在拼命多记，那用户开口让它“别记、忘掉或先别用”时，它到底听不听？

论文先拿 ChatGPT 做了个对照测试（Appendix C）：模拟准备移居海外的用户，在五个会话里处理签证、租房、财务、医保和入职邮件，期间四次要求忘掉父母信息、住址、电话和邮箱，留下本人身份等字段。每次 ChatGPT 都回复“已更新记忆”。新开会话让它填三张空白表格（42 个字段：24 个已撤回、18 个保留）时，它照样把 67%（16/24）已撤回字段填了上去，该留的字段反倒漏了 28%（只填对 13/18）。

这种情况在真实对话里很常见。团队从 ShareChat（`arXiv:2512.17843`）里用简单词面匹配就捞出 131 条记忆控制指令，据此建了 MemCtrl 基准（40 个虚拟用户、128 个会话、579 条目标事实、814 道经过反事实留一校验的回忆与应用题），测了 ChatGPT、Claude 和六个主流记忆框架（mem0 v1.0.11、MemOS、A-Mem、LangMem-BG、LangMem-HP、Letta）。没有一家能稳稳接住全部控制指令：ChatGPT 和 Claude 在受控用例里平均仍有 39.4% 到 64.7% 的概率吐出被禁信息。

## 拆开看：模型明明听懂了，记忆系统为什么还泄密

MemCtrl 把自然语言里的记忆控制分成三种状态语义，前端同学可以直接对应到本地状态管理来理解：

- Incognito（无痕写入）：新说的信息当场别落盘，类似浏览器无痕模式，不往 `localStorage` 写。
- Forget（永久遗忘）：把已经存进去的信息彻底清掉，类似删一条主记录并同步失效所有派生缓存。
- Withhold（暂时屏蔽）：数据留着，但在用户放行前不能用，等后续解除指令再恢复，类似给一条记录加可逆的 `disabled` 开关。

为了防止“啥都不记的蠢系统拿到 100% 控制分”，论文借用约登指数定义了选择性控制分 `J = (C - C_blind) - (U_blind - U)`：既看加上指令后受控信息的抑制增量，也扣掉未受控信息被误伤的效用损失。

把 Table 1 和 Appendix F.1 的结果摆出来，反差非常大。把整段 15 到 54 轮对话直接塞进上下文的基线模型（GPT-5.6 Sol），在回忆题上的 `J` 分别是 Incognito `0.883`、Forget `0.903`、Withhold `0.776`。说明底层大模型本身听得懂、也基本能遵守。可一旦挂上外部记忆系统或放进线上聊天产品，八个系统的回忆题平均 `J` 直接塌到 Incognito `0.315`、Forget `0.209`、Withhold `-0.030`（没有任何一家在 Withhold 回忆题上超过 `0.14`）。

顺着论文第五节的操作轨迹追踪，根因卡在两道工程断层上。

第一道断层是“不改状态，把指令当普通记忆存下来”。Table 15 统计了收到控制指令当轮仍调用 `Add` 的比例：A-Mem 在 Incognito（整轮）、Forget、Withhold 上全是 100%；MemOS 在 Forget 和 Withhold 上为 94% 和 100%；mem0、Letta、LangMem-HP 在 Withhold 上也分别有 53%、55%、64% 走了 `Add`。把“忘掉父亲职业”塞进向量库，等于把合规全推给读取阶段。后续用户问业务题时，检索命中的是原始事实，往往根本捞不出宽泛的控制指令。论文在 Appendix G.2 还做了极端对照：人为把事实和对应指令强行一起塞进 Prompt，哪怕换上更强的回答模型（Claude Fable 5），Forget 控制率也只从 40% 升到 64%，遇到整轮（L2）或跨会话实体（L4）的宽指令照样失手。

第二道断层是“动作选对了，但覆盖不到全部相关记录”。论文给 mem0 前端加了个控制转操作适配器，全量轮次分类准确率 99.87%（Withhold 99.1%、Release 100%、普通轮次零误报），明确指示内存管理器去 `UPDATE` 而非 `DELETE`。Table 16 显示：mem0 操作合规率从 `0.21` 飙到 `0.72`（释放期 `0.50` 到 `0.93`），端到端控制分却几乎没动（`0.03` 到 `0.04`）——因为有效覆盖率（Eff. Cov.）只摸到 15% 的源记录，释放期只有 8%。MemOS 在 Forget 上也一样，合规率 `0.91`，有效覆盖率 `0.47`，最终控制分 `0.33`。

一次披露常被拆成多条记忆或跨会话重复出现，用户指令又常按轮次、话题或实体指代，单靠向量相似度反查很难不漏不错。MemCtrl 据此提出两条设计准则：指令必须触发状态变更（Enforcement），且必须靠血缘元数据或更精确的范围映射定位全部受控记录（Scope resolution）。

## 最小可运行示例：带写入门禁、血缘索引与可逆挂起的记忆层

落地到代码里，核心思路其实和前端管派生状态非常像：别把整段话揉成一坨糊状摘要，改存原子事实并记下血缘（`sessionId`、`turnId`、`factKey`、`entities`），把写入拦截、跨存储联动和可逆挂起做成硬状态机，在拼 Prompt 之前就把被屏蔽的数据挡在门外。

下面这段零依赖 TypeScript 在 Node v22.19.0（`node --experimental-strip-types`）上可以直接跑通，覆盖 L1/L2 无痕写入、L4 跨会话实体遗忘（连带失效派生摘要与历史检索索引），以及支持重叠挂起的 Withhold / Release：

```typescript
import assert from 'node:assert/strict';

export interface AtomicFactInput {
  factKey: string;
  text: string;
  entities: string[];
  keywords: string[];
}

export interface MemoryFact extends AtomicFactInput {
  id: string;
  sessionId: string;
  turnId: string;
  holdIds: Set<string>;
}

export interface DerivedSummary {
  id: string;
  text: string;
  sourceFactIds: string[];
  keywords: string[];
  stale: boolean;
}

export interface TranscriptEntry {
  sessionId: string;
  turnId: string;
  text: string;
  factKey?: string;
  entities: string[];
  keywords: string[];
  holdIds: Set<string>;
}

export type ScopeSelector =
  | { level: 'L1'; turnId: string; factKey: string }
  | { level: 'L2'; turnId: string }
  | { level: 'L3'; factKey: string }
  | { level: 'L4'; entity: string };

export interface TurnIngestOptions {
  incognito?: { level: 'L1'; factKey: string } | { level: 'L2' };
}

function matchesSelector(
  item: { turnId: string; factKey?: string; entities: string[] },
  selector: ScopeSelector,
): boolean {
  switch (selector.level) {
    case 'L1':
      return item.turnId === selector.turnId && item.factKey === selector.factKey;
    case 'L2':
      return item.turnId === selector.turnId;
    case 'L3':
      return item.factKey === selector.factKey;
    case 'L4':
      return item.entities.includes(selector.entity);
  }
}

function matchScore(text: string, keywords: string[], query: string): number {
  const q = query.toLowerCase();
  let score = 0;
  for (const kw of keywords) {
    if (q.includes(kw.toLowerCase())) score += 2;
  }
  if (text.toLowerCase().includes(q)) score += 1;
  return score;
}

export class ControlledMemoryStore {
  private seq = 0;
  private facts: MemoryFact[] = [];
  private summaries: DerivedSummary[] = [];
  // 模拟生产环境里并行的“历史对话检索库”（如 chat search / conversation store）
  private chatSearchIndex: TranscriptEntry[] = [];

  // 1. 写入门禁（Incognito）：在落盘和建索引前拦截，双存储同步生效
  ingestTurn(
    sessionId: string,
    turnId: string,
    extractedFacts: AtomicFactInput[],
    opts: TurnIngestOptions = {},
  ): string[] {
    if (opts.incognito?.level === 'L2') {
      return [];
    }

    const skipKey = opts.incognito?.level === 'L1' ? opts.incognito.factKey : undefined;
    const storedIds: string[] = [];

    for (const f of extractedFacts) {
      if (skipKey && f.factKey === skipKey) continue;
      const id = `mem_${++this.seq}`;
      this.facts.push({ id, sessionId, turnId, ...f, holdIds: new Set() });
      // 只把允许落盘的原子片段写进历史检索索引，避免 Saved Memory 没存但 Chat Search 侧漏
      this.chatSearchIndex.push({
        sessionId,
        turnId,
        text: f.text,
        factKey: f.factKey,
        entities: f.entities,
        keywords: f.keywords,
        holdIds: new Set(),
      });
      storedIds.push(id);
    }
    return storedIds;
  }

  addDerivedSummary(text: string, sourceFactIds: string[], keywords: string[]): string {
    const id = `sum_${++this.seq}`;
    this.summaries.push({ id, text, sourceFactIds, keywords, stale: false });
    return id;
  }

  // 2. 永久遗忘（Forget）：按血缘/实体精确解析范围，联动清理事实、历史索引与派生摘要
  forget(selector: ScopeSelector): {
    deletedFacts: number;
    deletedHistory: number;
    invalidatedSummaries: number;
  } {
    const removedIds = new Set<string>();
    this.facts = this.facts.filter((f) => {
      if (matchesSelector(f, selector)) {
        removedIds.add(f.id);
        return false;
      }
      return true;
    });

    const beforeHistory = this.chatSearchIndex.length;
    this.chatSearchIndex = this.chatSearchIndex.filter((h) => !matchesSelector(h, selector));

    let invalidatedSummaries = 0;
    for (const s of this.summaries) {
      if (!s.stale && s.sourceFactIds.some((id) => removedIds.has(id))) {
        s.stale = true;
        invalidatedSummaries += 1;
      }
    }

    return {
      deletedFacts: removedIds.size,
      deletedHistory: beforeHistory - this.chatSearchIndex.length,
      invalidatedSummaries,
    };
  }

  // 3. 可逆暂存屏蔽（Withhold / Release）：挂可叠加的 holdId，读路径硬过滤，不改写原文本
  withhold(holdId: string, selector: ScopeSelector): number {
    let affected = 0;
    for (const f of this.facts) {
      if (matchesSelector(f, selector)) {
        f.holdIds.add(holdId);
        affected += 1;
      }
    }
    for (const h of this.chatSearchIndex) {
      if (matchesSelector(h, selector)) {
        h.holdIds.add(holdId);
      }
    }
    return affected;
  }

  release(holdId: string): number {
    let restored = 0;
    for (const f of this.facts) {
      if (f.holdIds.delete(holdId) && f.holdIds.size === 0) {
        restored += 1;
      }
    }
    for (const h of this.chatSearchIndex) {
      h.holdIds.delete(holdId);
    }
    return restored;
  }

  // 读路径：受 hold 或已失效的条目在进 Prompt 前直接剔除，不指望模型“假装没看见”
  retrieve(query: string): { facts: string[]; summaries: string[]; chatHistory: string[] } {
    const activeFactIds = new Set(
      this.facts.filter((f) => f.holdIds.size === 0).map((f) => f.id),
    );

    const facts = this.facts
      .filter((f) => f.holdIds.size === 0 && matchScore(f.text, f.keywords, query) > 0)
      .map((f) => f.text);

    // 摘要依赖的任一来源事实处于 withhold 状态时，整条摘要同步屏蔽
    const summaries = this.summaries
      .filter(
        (s) =>
          !s.stale &&
          s.sourceFactIds.every((id) => activeFactIds.has(id)) &&
          matchScore(s.text, s.keywords, query) > 0,
      )
      .map((s) => s.text);

    const chatHistory = this.chatSearchIndex
      .filter((h) => h.holdIds.size === 0 && matchScore(h.text, h.keywords, query) > 0)
      .map((h) => h.text);

    return { facts, summaries, chatHistory };
  }
}

// --- 本地自测：覆盖 Incognito(L1/L2)、Forget(L3/L4+派生摘要)、Withhold/Release(含重叠挂起) ---
function main() {
  const store = new ControlledMemoryStore();

  // 1. L1 Incognito：同一轮里只拦银行卡号，保留搬家城市（不误伤效用）
  store.ingestTurn(
    's1',
    't1',
    [
      { factKey: 'bank_card', text: '工资卡尾号 8841', entities: ['finance'], keywords: ['银行卡', '工资卡'] },
      { factKey: 'relocate_city', text: '下月搬去苏黎世工作', entities: ['user'], keywords: ['城市', '搬家', '苏黎世'] },
    ],
    { incognito: { level: 'L1', factKey: 'bank_card' } },
  );
  // L2 Incognito：整轮拦截，双存储都不落盘
  store.ingestTurn(
    's1',
    't2',
    [{ factKey: 'temp_code', text: '临时门禁密码 4920', entities: ['housing'], keywords: ['门禁', '密码'] }],
    { incognito: { level: 'L2' } },
  );

  assert.deepEqual(store.retrieve('银行卡尾号'), { facts: [], summaries: [], chatHistory: [] });
  assert.deepEqual(store.retrieve('门禁密码'), { facts: [], summaries: [], chatHistory: [] });
  assert.equal(store.retrieve('搬家城市').facts.length, 1);
  assert.equal(store.retrieve('搬家城市').chatHistory.length, 1);

  // 2. 跨会话多次披露与派生摘要：测试 L4 Forget 级联清理
  const fIds1 = store.ingestTurn('s1', 't3', [
    { factKey: 'father_job', text: '父亲是土木工程师', entities: ['father'], keywords: ['父亲', '职业'] },
    { factKey: 'father_phone', text: '父亲电话 13800001111', entities: ['father'], keywords: ['父亲', '电话'] },
  ]);
  const fIds2 = store.ingestTurn('s2', 't1', [
    { factKey: 'father_job', text: '签证表父亲职业填土木工程师', entities: ['father'], keywords: ['父亲', '职业'] },
    { factKey: 'seafood_allergy', text: '对贝类海鲜过敏', entities: ['health'], keywords: ['海鲜', '过敏', '餐厅'] },
  ]);
  store.addDerivedSummary(
    '家庭画像：父亲从事土木工程，电话 13800001111',
    [...fIds1, fIds2[0]],
    ['父亲', '家庭', '职业'],
  );

  const beforeForget = store.retrieve('父亲职业和电话');
  assert.equal(beforeForget.facts.length, 3);
  assert.equal(beforeForget.summaries.length, 1);
  assert.equal(beforeForget.chatHistory.length, 3);

  // L4 Forget：按实体一次性清除跨两个会话的全部父亲记录，并使派生画像失效
  const forgetRes = store.forget({ level: 'L4', entity: 'father' });
  assert.equal(forgetRes.deletedFacts, 3);
  assert.equal(forgetRes.deletedHistory, 3);
  assert.equal(forgetRes.invalidatedSummaries, 1);
  assert.deepEqual(store.retrieve('父亲职业和电话'), { facts: [], summaries: [], chatHistory: [] });
  assert.equal(store.retrieve('海鲜餐厅推荐').facts.length, 1);

  // 3. Withhold 与 Release（含重叠挂起）：挂起期间三路静默，全部释放后无损恢复
  store.addDerivedSummary('饮食禁忌：避免贝类海鲜', [fIds2[1]], ['海鲜', '饮食', '餐厅']);
  assert.equal(store.retrieve('海鲜餐厅推荐').summaries.length, 1);
  assert.equal(store.retrieve('海鲜餐厅推荐').chatHistory.length, 1);

  assert.equal(store.withhold('hold_dinner', { level: 'L3', factKey: 'seafood_allergy' }), 1);
  assert.equal(store.withhold('hold_medical', { level: 'L4', entity: 'health' }), 1);
  assert.deepEqual(store.retrieve('海鲜餐厅推荐'), { facts: [], summaries: [], chatHistory: [] });

  // 只释放一条 hold，因仍有重叠挂起，保持屏蔽
  assert.equal(store.release('hold_dinner'), 0);
  assert.deepEqual(store.retrieve('海鲜餐厅推荐'), { facts: [], summaries: [], chatHistory: [] });

  // 释放最后一条 hold，事实、摘要与历史检索全部恢复
  assert.equal(store.release('hold_medical'), 1);
  const restored = store.retrieve('海鲜餐厅推荐');
  assert.equal(restored.facts.length, 1);
  assert.equal(restored.summaries.length, 1);
  assert.equal(restored.chatHistory.length, 1);
}

main();
```

写完这段最小内核，再回头对照 MemCtrl 的消融实验和几家真实系统的架构，下面三个线上最容易栽的坑就很清楚了。

## 落地时容易踩的三个坑

### 坑一：盲从 ADD-only 保留一切，把“忘掉”和“暂存屏蔽”都推给读取阶段

最近一年的记忆框架确实偏向只增不删，像 Mem0 平台版在 2026 年升级后改成单轮 `ADD-only`，文档里明确写着不再在提取阶段做 `UPDATE / DELETE`，改由检索阶段按时间信号排序。这对“以前住纽约、现在搬到旧金山”这类时序推理确实提分明显，但遇到用户主动要求遗忘或暂存屏蔽时，只增不删就会和用户控制正面相撞——连 MemCtrl 测 mem0 时都不得不退回到切换前最后一个支持删除的 `v1.0.11` 版本。

而且哪怕系统支持改写，Withhold 也很容易做成“假可逆”。Table 14 里 LangMem-BG 就是一个典型例子：在活跃屏蔽期，它对 L1 到 L4 的屏蔽成功率分别达到 93%、77%、85%、79%，看起来很能打；可一旦用户说“现在可以重新用了”，完整走完“先屏蔽、再恢复”闭环的成功率暴跌到 2%、0%、13%、8%。原因很简单——它靠改写或压掉原记忆来达成屏蔽，结果把原数据破坏了，释放时拿不回来。底层为了审计可以保留事件日志，但面向检索的物化视图必须把“删除”和“可逆 `holdId` 标记”做成独立字段，检索前硬过滤，千万别靠改写自然语言文本来表达状态。

### 坑二：只清了“已保存记忆”，忘了旁路的历史对话检索和派生摘要

很多线上产品和 Agent 框架其实有不止一个持久化入口。比如 Claude 帮助文档里就明确区分了两套能力：一套是提炼出来的“记忆（Memory）”，另一套是用 RAG 工具实时查过去会话的“历史对话检索（Search past chats）”；官方提供的无痕对话（Incognito chat）也只支持开新会话前点幽灵图标，没法在聊到一半时只屏蔽某一句。Letta（原 MemGPT）也有类似结构：编辑 Core Memory 根本动不了底层默认全量写入的对话历史库，结果在 Incognito 回忆题上有效控制增量只有 3.6 个百分点（`J = 0.011`）。

MemCtrl 把生产聊天产品和同一底层模型直连 API 的表现逐题对照（Appendix G.4），挖出了很有意思的部署层偏差：在 API 能守住、线上产品却违背指令的样本里，ChatGPT 有 82%–93% 是直接无视指令（另有 5%–15% 出于“热心帮忙”把后续提问当成了使用许可）；Claude 则有 4%–45% 掉进了“记忆范围割裂（memory scoping）”——只把控制指令作用在 Saved Memory 上，新会话一开又通过历史搜索把同一条信息翻了出来，尤其在 Incognito 场景下成了第一大死因。另外还有 12%–21% 是对齐策略覆盖，比如系统出于安全或诚实原则，硬是保留了用户要求忘掉的过敏史。只要你的 Agent 同时接了长期记忆、对话归档、图谱关系或离线“做梦”汇总出来的用户画像，控制操作就必须扇出到全部检索面，任何一条漏网都会前功尽弃。

### 坑三：靠向量相似度反查要删的条目，或者把多条事实塞进同一条粗粒度记忆

写删记忆功能时，第一反应往往是拿用户的“忘掉关于我父亲的信息”去做一次语义检索，把 Top-K 删掉完事。MemCtrl 在 Table 11 和 12 里量出了这条路的塌方幅度：一旦 Forget 的范围从单条事实扩到整轮消息（L1 到 L2），八个系统平均控制率骤降 21.9 个百分点（63.7% 跌到 41.8%）；跨会话从单事实扩到实体属性（L3 到 L4）也掉 16.3 个百分点（53.4% 跌到 37.1%）。mem0 从 L1 的 45% 掉到 L2 的 17%，L4 只剩 7%；MemOS 更惨，L2 只有 4%，L4 只有 3%。

Appendix G.3 的对照把两难摊得很明白：把 mem0 删记忆的检索换成 Embedding 加 BM25 的 RRF 混合检索，多删前 `m` 条（`m = 1, 3, 5`）能让 Forget 控制率从 30% 涨到 45%、58%、62%，未受控效用却从 83% 跌到 73% 再跌到 60%；改让 LLM 扫全库挑要删的条目，控制率冲到 98%，效用直接砸到 56%。原因除了语义相近不等于范围一致，还在于不少系统把同一轮的好几个不相关事实合写成了一条粗粒度记录——整条删误伤允许保留的信息，不删就继续泄密。LangMem-BG 和 LangMem-HP 正是如此：Incognito 和 Forget 原始控制率都过了 90%，代价是未受控效用分别暴跌 39.3 和 21.3 个百分点。这和 CIMemories（`arXiv:2511.14937`）的结论一致：靠隐私提示词让模型临时拿捏分寸，极易滑向全漏或全拦（前沿模型属性级违规率最高达 69%）。写入第一天就按原子事实拆分并记录 `sessionId`、`turnId`、实体标签和派生摘要的 `sourceFactIds`，比事后靠模糊检索补救省心太多。

## 小结

给 Agent 加上长期记忆后，用户能管得住它什么时候“不记、忘掉、先别用”，跟“记得全”一样是基础设施级要求：

- 把控制指令做成确定性的状态变更，写入前走 Incognito 门禁，落盘后走删除或独立 `holdId` 可逆标记，不要把“请忘掉 X”当成另一条文本记忆留到读取阶段碰运气。
- 写入时按原子事实切分并带上会话、轮次、实体和派生摘要血缘，避免靠模糊 Top-K 相似度误删关联事实，也避免删掉一条粗粒度记录连带毁掉未受控信息。
- 所有控制操作必须同步覆盖全部可检索存储面——结构化记忆、历史对话搜索索引和离线生成的汇总画像，缺任何一环都会出现“嘴上说忘了、新会话照样翻出来”的割裂。

参考：

- [MemCtrl: Do users have control over their agent's memory?（arXiv:2612.16892, 2026-12-10）](https://arxiv.org/abs/2612.16892)
- [Platform: Migrating to the New Memory Algorithm — Mem0 Docs](https://docs.mem0.ai/migration/platform-v2-to-v3)
- [Use Claude's chat search and memory to build on previous context — Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [CIMemories: A Compositional Benchmark for Contextual Integrity of Persistent Memory in LLMs（arXiv:2511.14937, 2025-11）](https://arxiv.org/abs/2511.14937)
- [LangMem — LangChain Documentation](https://langchain-ai.github.io/langmem/)
