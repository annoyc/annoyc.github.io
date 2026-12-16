---
title: RAG 加了问题改写，为什么精确题反倒被挤下去了：等权 RRF 稀释、术语漂移与置信度门控
slug: query-rewrite-rrf-dilution-and-gated-rewriting
date: 2026-12-16 16:00:00
tags: [Agent, RAG, Query Rewriting, 数问工作台]
excerpt: 给数问工作台的知识库检索加上 LLM 问题改写与 RRF 多路融合后，口语化提问的 Hit@1 从 22.2% 涨到了 72.2%，但逐题翻评测日志却发现三个反噬：原本排第一的精确条款被等权投票挤下去了，库外问题被扩词捅穿了门槛，一半本来 1 毫秒就能命中的题也白白多花 700 多毫秒。结合 89 题评测与两篇 2026 年论文，拆解加权 RRF 与置信度门控。
---

上个月给数问工作台的 BM25 检索加上联合相关性门槛（`coverage >= 0.2 || matchedIdf >= 6`）后，整体看还算体面：89 道评测题里，纯关键词基线的库内 Hit@5 到了 89.9%，库外空检索率保住了 90.0%。

可一旦把成绩按题型拆开，两块短板立刻露出来了。在 [`baseline-rewrite.md`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-rewrite.md#L8-L18) 里，18 道口语化转述题（`paraphrase`）的 Hit@1 只有 22.2%，MRR 只有 0.403；像“辅助服务的钱最后由谁来出？”“电表不准，校验的费用谁来出？”这种大白话，本地 BM25 直接返回 0 条，因为原文写的是“费用分摊”和“电能计量装置”。5 道多轮追问（`followup`）更干脆：上一轮刚问完“什么是爬坡服务？”，下一轮追问“它的费用怎么算？”，分词器盯着“它”字，Recall@10 只有 60.0%。

顺着 Rewrite-Retrieve-Read（`arXiv:2305.14283`）和 RAG-Fusion（`arXiv:2402.03367`）的常见做法，我在数问工作台里加了问题改写和多路 RRF 融合。跑完 89 题，大盘涨得很漂亮：整体 Hit@1 从 73.4% 提到 84.8%，Recall@10 从 89.2% 拉到 98.1%，库内空检索直接从 6.3% 压到 0.0%；`paraphrase` 的 Hit@1 从 22.2% 飙到 72.2%，`followup` 的 Recall@10 冲到 100.0%。

本以为这次升级稳了，结果我把 `baseline-rewrite.json` 和端到端回答日志逐题扒开对照，发现总分掩盖了三个挺扎眼的反噬：精确查找题（`lookup`）的 Hit@1 从 100.0% 掉到了 96.3%，术语定义题（`definition`）的 Hit@1 从 78.6% 掉到了 71.4%，库外空检索防线从 90.0% 退回 80.0%，检索阶段的中位耗时还从不到 1 ms 跳到了 718 ms。

## 数问工作台是怎么改写的，以及为什么还会退化

先看当前仓库里的真实实现。我在 [`src/server/knowledge/query-analysis.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/query-analysis.ts#L12-L66) 里让模型用 JSON mode 加 Zod 校验，一次吐出三个字段：`standalone` 结合最近 6 轮对话补全指代（先用 `stripCitationMarkers` 剥掉旧回答里的 `[1]` 角标防止干扰），`subQuestions` 最多拆 3 个子问题，`keywords` 最多扩展 8 个规则术语。

写 `retrievalQueries` 时，我其实留了个心眼，把用户的原问题死死钉在数组第一位，去重后最多保留 6 条查询，甚至在代码里写了一句注释：`The original question always stays first so a poor rewrite can only add recall`。到了 [`src/server/knowledge/retriever.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/retriever.ts#L39-L107)，每条查询各自跑一遍带门槛的 BM25（各取前 30 条候选），再用 Cormack 等人在 SIGIR 2009 提出的经典 Reciprocal Rank Fusion 公式 `1 / (60 + rank)` 合并排名；[`src/server/knowledge/pipeline.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/pipeline.ts#L111-L129) 则做了基础兜底：`concise` 模式首轮不改写，超时或报错静默退回原问题。

看上去已经把原问题留在队列里了，为什么精确题还是会掉名次？2026 年的两篇实证论文刚好把背后的机理说透了。

第一篇是 3 月的 `arXiv:2603.13301`（*Not All Queries Need Rewriting*）。作者在三个 BEIR 基准上测了无检索反馈的单步 Prompt 改写，发现效果高度依赖领域：在术语杂乱的 TREC-COVID 上，nDCG@10 涨了 5.1%；但在本身就偏专业精准的金融问答 FiQA 上，nDCG@10 反倒掉了 9.0%（`p < 0.001`，换 Ministral 8B 降 10.3%，GPT-4o-mini 降 7.7%）。原因在于 95% 的改写都会发生词汇替换，原问题已经对准文档术语时，扩写反倒会稀释词面和语义对齐。论文 Table 7 还对照了提示词松紧：保守要求保留原术语的 Minimal 提示词伤害率是 23.6%，放开鼓励补充展开的 Aggressive 提示词伤害率直接翻到 42.4%。

第二篇是 ServiceNow 团队 9 月发的 `arXiv:2609.05637`（*Better Together*）。他们在 HotpotQA、AmbigNQ 和 512K 文档的 EnterpriseRAG-Bench 上测了多路改写融合：在长尾企业库上，四路联合把 HIT@10 从 39.22 拉到了 51.70（+12.5）；可同一套融合放到 AmbigNQ 上，效果比最强单路低了 2.4 分（`p < 0.001`）。作者在第六节拆出了原因：当多条改写跑出来的候选列表高度重叠时，那些在各路里都排前排、但其实并非核心答案的周边文档会被叠加顶上去，把少数真正相关的文档挤出窗口。RAG-Fusion 原论文（`arXiv:2402.03367`）也在摘要里提醒过，一旦派生查询和原问题相关性不够，结果就会跑偏。

`arXiv:2609.05637` 给出的工程解法很朴素：置信度门控路由（confidence-gated router）。先拿基线检索跑一遍，只在基线自己的 top-1 得分低于阈值时才触发改写和融合。在他们的模拟实验里（Table 6），企业库只对 39.0% 的查询付了改写成本（少调约 2.6 倍模型），就拿回了一半融合增益（HIT@10 +4.33，下游回答 F1 提高 1.92）；在 AmbigNQ 上只触发了 7.2%，直接绕过了盲目合并的负优化。

## 最小可运行示例：置信度门控与带预算的加权 RRF

前端同学对“先查本地缓存，命中且可信就不发远端请求”这套短路逻辑非常熟。把同样思路落到 RAG 检索层，再给 RRF 加上原问题权重和派生查询总权重预算（防止 5 条同质改写形成“五打一”），核心代码其实不到 150 行。下面这段零依赖 TypeScript 在 Node v22.19.0（`node --experimental-strip-types`）上可以直接跑通四组断言：

```typescript
import assert from 'node:assert/strict';

export interface SearchHit {
  docId: string;
  coverage: number;
  matchedIdf: number;
}

export interface WeightedRanking {
  source: 'original' | 'standalone' | 'subquery' | 'keywords';
  docIds: string[];
}

export interface GatedOptions {
  topK: number;
  k?: number;
  originalWeight?: number;
  derivedBudget?: number; // 所有改写派生查询共享的总权重上限，防止多条同质改写靠票数碾压原问题
  skipMinCoverage?: number;
  skipMinMatchedIdf?: number;
}

export interface RetrievalOutcome {
  rewritten: boolean;
  queriesUsed: string[];
  results: Array<{ docId: string; score: number }>;
}

const MULTI_PART_RE = /[，,、；;].*(怎么|如何|哪些|什么|是否|吗)/;

export function fuseWeightedRrf(
  rankings: WeightedRanking[],
  opts: { k?: number; originalWeight?: number; derivedBudget?: number; topK: number },
): Array<{ docId: string; score: number }> {
  const k = opts.k ?? 60;
  const originalWeight = opts.originalWeight ?? 1.5;
  const derivedCount = rankings.filter((r) => r.source !== 'original').length;
  // 派生列表超过预算条数时按总量平摊权重，避免多条同质查询形成“五打一”
  const derivedWeight =
    derivedCount === 0
      ? 0
      : opts.derivedBudget !== undefined
        ? Math.min(1, opts.derivedBudget / derivedCount)
        : 1;

  const scores = new Map<string, number>();
  for (const ranking of rankings) {
    const weight = ranking.source === 'original' ? originalWeight : derivedWeight;
    ranking.docIds.forEach((docId, rank) => {
      scores.set(docId, (scores.get(docId) ?? 0) + weight / (k + rank + 1));
    });
  }

  return [...scores.entries()]
    .map(([docId, score]) => ({ docId, score }))
    .sort((a, b) => b.score - a.score || a.docId.localeCompare(b.docId))
    .slice(0, opts.topK);
}

export async function gatedRewriteRetrieve(
  question: string,
  history: string[],
  search: (query: string) => SearchHit[],
  rewrite: (question: string, history: string[]) => Promise<{
    standalone?: string;
    subQuestions: string[];
    keywords: string[];
    outOfDomain?: boolean;
  }>,
  opts: GatedOptions,
): Promise<RetrievalOutcome> {
  const baseHits = search(question);
  const top1 = baseHits[0];

  const hasHistory = history.length > 0;
  const looksMultiPart = MULTI_PART_RE.test(question);
  const highConfidence =
    !hasHistory &&
    !looksMultiPart &&
    top1 !== undefined &&
    top1.coverage >= (opts.skipMinCoverage ?? 0.45) &&
    top1.matchedIdf >= (opts.skipMinMatchedIdf ?? 10);

  // 1. 首轮高置信直接短路：省掉一次 LLM 改写，也不给扩词稀释排名的机会
  if (highConfidence) {
    return {
      rewritten: false,
      queriesUsed: [question],
      results: fuseWeightedRrf(
        [{ source: 'original', docIds: baseHits.map((h) => h.docId) }],
        { k: opts.k, originalWeight: opts.originalWeight, topK: opts.topK },
      ),
    };
  }

  // 2. 低置信、多轮追问或复合多问句才触发改写
  const analysis = await rewrite(question, history);
  if (analysis.outOfDomain && baseHits.length === 0) {
    return { rewritten: true, queriesUsed: [question], results: [] };
  }

  const seen = new Set<string>([question.trim()]);
  const rankings: WeightedRanking[] = [
    { source: 'original', docIds: baseHits.map((h) => h.docId) },
  ];
  const queriesUsed = [question];

  const pushDerived = (source: WeightedRanking['source'], q?: string) => {
    const cleaned = q?.trim();
    if (!cleaned || seen.has(cleaned)) return;
    seen.add(cleaned);
    queriesUsed.push(cleaned);
    const hits = search(cleaned);
    if (hits.length > 0) rankings.push({ source, docIds: hits.map((h) => h.docId) });
  };

  pushDerived('standalone', analysis.standalone);
  for (const sub of analysis.subQuestions.slice(0, 3)) pushDerived('subquery', sub);
  if (analysis.keywords.length > 0) pushDerived('keywords', analysis.keywords.join(' '));

  return {
    rewritten: true,
    queriesUsed,
    results: fuseWeightedRrf(rankings, {
      k: opts.k,
      originalWeight: opts.originalWeight,
      derivedBudget: opts.derivedBudget,
      topK: opts.topK,
    }),
  };
}

// --- 本地自测：覆盖高置信跳过、多路等权稀释对比、指代补全与库外短路 ---
async function main() {
  let llmRewriteCalls = 0;

  // 场景 1：精确定义题，本地 BM25 已高置信命中第 1 名 -> 跳过 LLM 改写
  const exactRes = await gatedRewriteRetrieve(
    '什么是挂牌交易？',
    [],
    () => [
      { docId: 'def-listing', coverage: 1.0, matchedIdf: 10.2 },
      { docId: 'rule-methods', coverage: 1.0, matchedIdf: 10.2 },
    ],
    async () => {
      llmRewriteCalls += 1;
      return { subQuestions: [], keywords: ['挂牌交易', '交易方式', '电力市场'] };
    },
    { topK: 6 },
  );
  assert.equal(exactRes.rewritten, false);
  assert.equal(llmRewriteCalls, 0);
  assert.equal(exactRes.results[0].docId, 'def-listing');

  // 场景 2：复现“绿电的钱是怎么算的？”——5 条同质改写把周边条款全推上第 1
  const greenRankings: WeightedRanking[] = [
    { source: 'original', docIds: ['c39', 'c23', 'c41', 'gold-33', 'gold-77', 'c40'] },
    { source: 'standalone', docIds: ['c22', 'c77', 'c23', 'c50', 'c41', 'c39', 'c40', 'gold-33'] },
    { source: 'subquery', docIds: ['c22', 'c77', 'c23', 'c50', 'c41', 'c39', 'c40', 'gold-33'] },
    { source: 'subquery', docIds: ['c22', 'c41', 'c50', 'c23', 'c39', 'c40', 'gold-33'] },
    { source: 'subquery', docIds: ['c22', 'c77', 'c23', 'c50', 'c41', 'c39', 'c40'] },
    { source: 'keywords', docIds: ['c22', 'c50', 'gold-33', 'c23', 'c41', 'c39', 'c40'] },
  ];
  const equalTop6 = fuseWeightedRrf(greenRankings, { originalWeight: 1, topK: 6 }).map((r) => r.docId);
  assert.equal(equalTop6.includes('gold-33'), false);

  const guardedTop6 = fuseWeightedRrf(greenRankings, {
    originalWeight: 1.5,
    derivedBudget: 2.0,
    topK: 6,
  }).map((r) => r.docId);
  assert.equal(guardedTop6.includes('gold-33'), true);

  // 场景 3：多轮指代追问（原问题 0 命中）-> 放行改写，把目标条款救回第 1
  const followupRes = await gatedRewriteRetrieve(
    '它的费用怎么算？',
    ['什么是爬坡服务？'],
    (q) =>
      q.includes('爬坡服务')
        ? [{ docId: 'gold-ramping-fee', coverage: 0.65, matchedIdf: 14.2 }]
        : [],
    async () => {
      llmRewriteCalls += 1;
      return {
        standalone: '爬坡服务的费用怎么计算？',
        subQuestions: [],
        keywords: ['爬坡服务', '费用计算'],
      };
    },
    { topK: 6, derivedBudget: 2.0 },
  );
  assert.equal(followupRes.rewritten, true);
  assert.equal(llmRewriteCalls, 1);
  assert.equal(followupRes.results[0].docId, 'gold-ramping-fee');

  // 场景 4：库外问题原问 0 命中且改写判定域外 -> 直接返回空数组
  const oosRes = await gatedRewriteRetrieve(
    '电动汽车充电桩的电价一度多少钱？',
    [],
    (q) => (q.includes('峰谷分时电价') ? [{ docId: 'unrelated-33', coverage: 0.24, matchedIdf: 19.1 }] : []),
    async () => {
      llmRewriteCalls += 1;
      return { subQuestions: [], keywords: [], outOfDomain: true };
    },
    { topK: 6 },
  );
  assert.equal(oosRes.rewritten, true);
  assert.deepEqual(oosRes.results, []);
}

main();
```

## 数问工作台里真实踩过的三个坑

回到数问工作台的 89 题评测日志，下面这三类反噬在代码里都能找到对应现场。

### 坑一：以为把原问题钉在第一位就安全，结果等权 RRF 靠票数把正确答案挤出 `TOP_K`

我写 `retrievalQueries` 时觉得只要保留 `queries[0]`，改写最多算是补充召回。把 `paraphrase-06`（“绿电的钱是怎么算的？”）的每条查询单独跑一遍 BM25，当场打脸：原问题已经把标准条款《电力中长期市场基本规则》第三十三条排在第 4 名、第七十七条排在第 5 名。

可改写模型一口气吐出 5 条派生查询——1 条 `standalone`、3 条 `subQuestions`、再加 1 串 `keywords`，五条里反复都在提“绿色电力交易”。结果总则性质的第二十六条（讲绿电定义而非计价结算）在这 5 条派生查询里全部排第 1，周边几条泛条款也靠五路同时露脸攒够了票数，等权 RRF 一加权，硬把第三十三条从第 4 名挤到了第 8 名。更糟的是，检索评测看的是 Top 10，但线上标准模式在 [`pipeline.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/pipeline.ts#L45) 里 `TOP_K.standard` 设的是 6。于是到了端到端回答评测（[`baseline-answer-deepseek-flash.md`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-answer-deepseek-flash.md#L32)），排第 8 的标准答案直接被裁在门外，要点覆盖变成了 0/1。

精确题上也能看到同款稀释。`definition-07`（“什么是挂牌交易？”）和 `definition-10`（“爬坡服务是什么？”）用原问题跑 BM25 时覆盖率都是 1.00，定义条款稳坐第 1；改写顺手在 `keywords` 里塞了“交易方式”“电力市场”“辅助服务”，把总纲条款顶成了第 1，等权融合后两条名词解释双双掉到第 2。`lookup-19`（“现货市场中发电侧价格由什么构成？”）原问题以 `matchedIdf = 24.8` 排第 1，被 `keywords` 里新增的“节点电价”“发电报价”拖到第 10，融合后掉到第 3。

我拿这 89 题已保存的改写结果做了组离线对照：单把原问题 RRF 权重从 1 提到 1.5、给派生查询加上总预算上限 3.0，Hit@1 就从 84.8% 升到 88.6%，MRR 从 0.897 升到 0.918，`definition-07` 和 `definition-10` 全部回到第 1，同时 Recall@10 仍稳在 98.1%。不过原问题权重也不是越大越好，拉到 2.5 时 Hit@1 反倒跌回 83.5%——对那些原问题撞上错词的口语题，原问权太重会把改写救回来的真答案又压下去。

### 坑二：改写器给库外问题硬补领域大词，把相关性门槛捅穿了

看库外题 `out_of_scope-04`：“电动汽车充电桩的电价一度多少钱？”

在纯 BM25 基线下，这个问题在五份全国性电力市场基本规则里返回 0 条，进到 [`pipeline.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/pipeline.ts#L189-L193) 直接代码短路拒答，一次模型都不调。打开改写后，模型严格按提示词把口语往电力市场术语翻译，在 `keywords` 里补了个“峰谷分时电价”。碰巧《电力中长期市场基本规则》第三十三条里有一句“绿电环境价值不纳入峰谷分时电价机制”，这一个宽泛上位词瞬间捞回来 18 条切块（截断取 10 条），把库外空检索率从 90.0% 扯到了 80.0%。`out_of_scope-03`（“怎么申请家用光伏发电补贴？”）原本只误撞 2 条，补完“分布式光伏”“并网申请”后也膨胀到了 8 条。

端到端评测里，靠严格模式的生成提示词兜底，这两道题最后还是拒答了（库外拒答率保住 100.0%）。但代价很实在：`out_of_scope-04` 白烧了 2 次模型调用和 3868 ms 延迟，而且回答里已经顺嘴开始扯“充电桩用电属于电力用户用电”，离硬编只差一步。给改写提示词补上域外退出出口——明确允许库外问题返回空 `keywords`、禁止用泛化上位词替换原问题里的核心实体——比事后让生成模型对着一堆噪音克制自己稳妥得多。

### 坑三：不管三七二十一全量改写，把一半 1 毫秒就能命中的题拖慢了 700 多毫秒

把 `baseline-rewrite.json` 的耗时拉出来对比：本地 BM25 基线的中位耗时不到 1 ms（P90 为 1 ms）；开启改写后，检索阶段中位耗时飙到 718 ms、P90 到了 1099 ms（平均 773.8 ms），直接吃掉了端到端回答 P50（2866 ms）的四分之一。

再对照基线分类成绩：`lookup`（27 题）和 `validity`（5 题）不改写就已经是 Hit@1 100.0%、Recall@10 100.0%，`definition`（14 题）不改写也是 Hit@5 100.0%。整套题库一半以上的问题，本地 1 ms 就已经打得很准，全量改写属于既花钱、又加延迟、还顺带制造了前面说的排名稀释。

按 `arXiv:2609.05637` 的置信度门控思路，我在 89 题上试了条简单规则：无多轮历史、不是逗号拼接的复合多问句、且本地首轮 BM25 首条同时满足 `coverage >= 0.45` 和 `matchedIdf >= 10` 时直接跳过改写，其余才放行改写并用原问题权重 1.5 做融合。结果改写触发率降到了 62.9%（56/89；阈值放宽到 `0.4 / 8` 时只触发 55.1%），Hit@1 反而从 84.8% 提到 88.6%，MRR 升到 0.918，Hit@5 94.9% 和 Recall@10 98.1% 一点没掉。跟上个月调 BM25 门槛一样，这组数字是在同一份 89 题上跑出来的离线反事实测算，肯定带乐观偏差，真要上线落代码，还得留一批没参与调参的新题复验门控阈值。

## 小结

给 RAG 接上 LLM 问题改写和多路融合时，别把它当成“开了只有好处、保留原问就兜底”的免费增益：

- 保留原问题挡不住等权 RRF 的票数稀释，原问题需要适度提权，派生子查询要限条数或共享权重预算，并尽量保持检索评测与线上回答的 `TOP_K` 口径一致。
- 改写器必须有域外收敛边界，禁止往库外问题里硬塞高频上位术语，防止把好不容易建好的检索相关性门槛重新捅穿。
- 优先先跑 1 毫秒的本地基线检索，把改写做成置信度门控的按需补救——多轮追问、复合多问句和首轮弱命中才触发，精确首轮直接短路，既省延迟也少掉精度。

参考：

- [Not All Queries Need Rewriting: When Prompt-Only LLM Refinement Helps and Hurts Dense Retrieval（arXiv:2603.13301, 2026-03）](https://arxiv.org/abs/2603.13301)
- [Better Together: Complementary Query Rewriting Under a Strong RAG Baseline（arXiv:2609.05637, 2026-09）](https://arxiv.org/abs/2609.05637)
- [RAG-Fusion: a New Take on Retrieval-Augmented Generation（arXiv:2402.03367, 2024）](https://arxiv.org/abs/2402.03367)
- [Query Rewriting for Retrieval-Augmented Large Language Models（arXiv:2305.14283, EMNLP 2023）](https://arxiv.org/abs/2305.14283)
- [Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods（Cormack, Clarke, Büttcher, SIGIR 2009）](https://research.google/pubs/reciprocal-rank-fusion-outperforms-condorcet-and-individual-rank-learning-methods/)
- [数问工作台 deepseek-db-chat](https://github.com/annoyc/deepseek-db-chat)
- [src/server/knowledge/query-analysis.ts（问题改写、指代补全、术语扩展与原问题置顶）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/query-analysis.ts#L12-L66)
- [src/server/knowledge/retriever.ts（RRF k=60 融合与多路检索）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/retriever.ts#L39-L107)
- [src/server/knowledge/pipeline.ts（TOP_K 分档、改写超时降级与无证据短路拒答）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/pipeline.ts#L45-L193)
- [evals/knowledge/results/baseline-rewrite.md（89 题 baseline 与 rewrite 分类别检索对比）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-rewrite.md#L1-L43)
- [evals/knowledge/results/baseline-answer-deepseek-flash.md（89 题端到端回答与异常样例）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-answer-deepseek-flash.md#L1-L39)
