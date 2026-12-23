---
title: RAG 评测跑出 100% 忠实度，翻开 12 道异常题却全在失真：三态拒答、引用解耦与命题级核验
slug: rag-answer-eval-refusal-citations-faithfulness
date: 2026-12-23 16:00:00
tags: [Agent, RAG, 评测, 数问工作台]
excerpt: 给数问工作台跑完 89 题知识库端到端评测，汇总表看着很纠结：LLM-as-a-Judge 忠实度 100.0%，可库内回答率 92.4%、要点覆盖 88.6%、引用准确率只有 42.3%。把 12 道异常样例和评分代码逐行拆开，发现几乎全是评分器口径失真。结合 ALCE、RAGAS 与 Anthropic 评测实践，拆解三态拒答、格式与语义解耦和命题级归因核验。
---

上周把数问工作台的知识库问题改写拆完之后，我顺手翻开了仓库里另一份刚合入不久的评测报告——[`baseline-answer-deepseek-flash.md`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-answer-deepseek-flash.md#L1-L39)。它跑的是 89 道电力市场规则问答（79 道库内、10 道库外），固定在 `2026-10-15` 测标准模式下的端到端回答和 LLM-as-a-Judge 忠实度。

第一眼扫过汇总表，这组数字看得我有点犯迷糊：库外拒答率 `100.0%`、73 道题的忠实度通过率 `100.0%`（均分 `1.000`），看起来模型老实得过分；可往下看，库内回答率只有 `92.4%`（报了 6 道“库内误拒答”），引用有效率 `91.8%`，要点覆盖率降到 `88.6%`，引用准确率只有 `42.3%`。

按照直觉，我差点顺手去调检索参数、重写回答 Prompt。幸好停下来先点开了对应的明细日志 [`baseline-answer-deepseek-flash.json`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-answer-deepseek-flash.json)，把报告末尾列出来的 12 道“需关注样例”一道道读了一遍。读完挺意外的：模型真正答偏的题没几道，反倒是我自己写的评分脚本，在拒答判定、引用口径和忠实度裁判三个环节同时把信号扭曲了。

做前端写单测时，大家习惯把断言写死成布尔值 `true / false`，非黑即白。搬到 RAG 端到端评测里，这种二值思维特别容易制造假警报和假满分。

## 扒开 12 道异常题：三处评分失真是怎么来的

这 12 道异常题拆开看非常整齐，正好分成互不重叠的两半（6 题 + 6 题），分别暴露了一处硬伤，再加上全表 `100.0%` 忠实度和 `42.3%` 引用准确率背后的第三处盲区。

第一处失真，是用一条子串正则一刀切判定拒答，把“答完顺手交代边界”算成了误拒答，还把最该审的边界题踢出了忠实度评审。

在 [`evals/knowledge/answer.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/answer.ts#L35-L43) 里，我当初图省事写了这么两行：

```typescript
const REFUSAL = /知识库中未找到/
refused: outcome.text.trim() === NO_EVIDENCE_ANSWER || REFUSAL.test(outcome.text)
```

偏偏 [`src/server/knowledge/prompt.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/prompt.ts#L23-L27) 里的 `scopeInstruction` 明确交代模型：资料不足以回答时，要写明“知识库中未找到依据”并指出缺少哪方面的规则。模型很听话，于是 6 道被判“库内误拒答”的题（`lookup-19`、`paraphrase-04`、`paraphrase-06`、`paraphrase-13`、`multi-07`、`multi-10`）里，实际上没有一道触发过零召回兜底 `NO_EVIDENCE_ANSWER`——每道都检索出了 6 条片段，写了 367 到 735 字、带 4 到 5 处有效引用的正经回答。

最典型的 `lookup-19`（“现货市场中发电侧价格由什么构成？”），第一句就准确答出“由电能量价格、辅助服务费用等构成[3]”并命中了唯一标准条款第三十三条，只是末尾严谨地补了一句“知识库中未找到关于发电侧价格中辅助服务费用具体分摊标准的规则”，整题就被打成 `refused: true`。`paraphrase-04` 同样完整答出了限价机制并命中 2 条标准片段，只在最后说明“缺少各省具体限价数值”。`multi-07` 和 `multi-10` 是两问合题，答对了一半、诚实告知另一半缺失。更麻烦的是 [`evals/knowledge/runner.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/runner.ts#L259-L263) 里写着 `if (judgeModel && !outcome.error && !score.refused && outcome.citations.length > 0)`，导致这 6 道全被跳出了忠实度评审——尤其是 `paraphrase-06` 和 `paraphrase-13` 这两道检索没命中标准条款、模型硬靠 5 条周边条款作答的高风险题，恰恰最容易过度推论，结果压根没审。

第二处失真，是把 UI 角标格式校验和语义要点覆盖绑死了。

剩下 6 道异常题（`lookup-02`、`paraphrase-05`、`paraphrase-11`、`paraphrase-14`、`paraphrase-18`、`multi-01`）在报表里全显示 `引用有效率不通过` 且 `要点覆盖 0/1`（`multi-01` 是 `0/2`）。可翻开原文，这 6 题居然全都答对了，忠实度全是 `1.0`，而且每一题都在正文里写出了准确的文件名和标准条款号——比如 `lookup-02` 写明了“《电力中长期市场基本规则》（发改能源规〔2025〕1656号）第六十条规定……月度交易 2 个工作日”以及第六十二条；`multi-01` 同时写出了第五十八条、第五十九条和第六条。

它们唯一的问题，是遵守了 [`src/server/knowledge/prompt.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/prompt.ts#L9-L10) 里的规则 2（写明文件名和条款），却漏掉了规则 1 要求的 `[1]` 方括号角标。而 [`src/server/knowledge/citations.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/citations.ts#L8-L20) 只认 `[1]` 或 `【1】`，返回 `cited: []`；`answer.ts` 又只拿 `citations.filter(c => c.cited)` 去算 `goldGroupsCited`，于是 6 道全对的回答直接吃了双倍零分，把 79 题的真实内容要点覆盖率从 `96.2%`（76/79）硬生生拖成了 `88.6%`（70/79）。前端需要 `[1]` 渲染可点击角标没错，但“格式漂移”和“要点漏答”本来是两类完全不同的缺陷，混成一个指标只会让人修错方向。

第三处失真，落在 `100.0%` 满分忠实度和 `42.3%` 引用准确率这一对反差上。

先看 `100.0%`（73/73，均分 `1.000`）。[`evals/knowledge/judge.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/judge.ts#L59-L61) 有一个做对了的细节：它复用了和回答阶段完全一致的 `formatCitationBlock`（带文号、章节路径和有效期标签），避免了把合法有效期声明误判成幻觉。但它留了三个让分数迅速饱和的口子：一是在 [`runner.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/runner.ts#L305-L307) 里，开启 `--judge` 不传异构模型时，默认拿生成模型审自己（这份基线就是 `deepseek/default` 审 `deepseek/default`，我在 [`evals/knowledge/README.md`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/README.md#L91) 里也专门注了一句偏乐观）；二是整篇回答连同全部 6 条片段一次性塞给裁判打粗粒度三档分（`0 / 0.5 / 1`），不拆原子命题，也不核查具体某个 `[k]` 指向的片段是否真能推出前一句话；三是前面提过的，6 道边界题直接跳过没审。

学术界和一线工程团队早就反复踩过这几脚。Panickssery 等人在 `arXiv:2404.13076` 里证实，主流模型无需微调就能一定程度识别自己生成的文本，且自我识别能力与自我偏好偏差（self-preference bias）呈线性相关；Wataoka 等人在 `arXiv:2410.21819` 进一步发现，模型会对自己更熟悉（困惑度更低）的输出系统性打出高于人类评审的分数。针对整篇粗打分的失明，RAGAS（`arXiv:2309.15217`）的做法是先把回答拆成原子陈述集合 `S`，再逐条对照检索上下文验证，按 `F = |V| / |S|` 算忠实度；ALCE（EMNLP 2023，`arXiv:2305.14627`）则把引用质量拆成两个正交指标——引用召回（Citation Recall，看某句挂出来的引用合在一起能不能推出该句）和引用精确率（Citation Precision，若单条引用自身推不出该句，且删掉它后其余引用仍能推出该句，就判该引用无关），论文在 ELI5 上测出即便强模型也有约 50% 的回答缺乏完整引用支撑。

再回头看我那刺眼的 `42.3%` 引用准确率（67 题有引用的已回答题里，平均每题引用 `3.43` 条、命中标准条款 `1.27` 条），原因其实有两个层面：一是标准答案只标核心主条款，模型顺手补充相关背景条款也会把分母拉大；二是真的存在引用堆砌，比如 `validity-03` 里有一句“知识库中该办法的资料状态为‘有效期内（至 2026-11-10）’[1][2][3][4][5][6]”，一口气把 6 条片段全挂上去，单题引用准确率直接跌到 `16.7%`（1/6）。如果不把“单句归因核验”和“标准条款精准度”拆开，单看 `42.3%` 根本分不清模型是在补充有用背景，还是在乱贴编号。

## 最小可运行示例：三态判定、引用解耦与命题级归因

下面这段零依赖 TypeScript 可以直接在 Node v22.19.0（`node --experimental-strip-types`）上跑通，把上面拆出来的三件事合在一个小内核里：三态作答分类（并保证 `partial_answer` 照样进忠实度评审）、角标合规与语义条款覆盖解耦、异构裁判护栏，以及 RAGAS 命题忠实度加 ALCE 风格的引用召回与引用精确率：

```typescript
import assert from 'node:assert/strict';

export interface RetrievedChunk {
  ref: string;
  docTitle: string;
  locators: string[]; // 如 ['mid-long-term-market-2025:第六十条']
  text: string;
}

export interface AtomicClaim {
  text: string;
  citedRefs: string[];
}

export type AnswerState = 'answered' | 'partial_answer' | 'full_refusal';
export type ClaimVerdict = 'supported' | 'unsupported' | 'uncertain';

export interface EvalReport {
  state: AnswerState;
  shouldJudgeFaithfulness: boolean;
  markerCompliance: boolean;
  formatDrift: boolean;
  invalidRefs: string[];
  goldCoverageByMarker: number;
  goldCoverageByEvidence: number;
  claimFaithfulness: number | null;
  citationRecall: number | null;
  citationPrecision: number | null;
  uncertainClaims: number;
}

const NO_EVIDENCE_PREFIX = '知识库中未找到与该问题相关的规则条款';
const MARKER_RE = /[[【]\s*(W?\d{1,3}(?:\s*[,，、]\s*W?\d{1,3})*)\s*[\]】]/g;
const REFUSAL_RE = /知识库中未找到|未收录.{0,12}(?:规则|条款|依据)/;
const ARTICLE_RE = /第[一二三四五六七八九十百零〇]+条/g;

export function parseMarkerRefs(text: string): string[] {
  const refs: string[] = [];
  for (const m of text.matchAll(MARKER_RE)) {
    for (const ref of m[1].split(/\s*[,，、]\s*/)) {
      if (!refs.includes(ref)) refs.push(ref);
    }
  }
  return refs;
}

// 1. 三态拒答判定：区分“完全拒答”“部分作答/附边界说明”与“完整作答”
export function classifyAnswerState(
  answer: string,
  validCitedCount: number,
  retrievedCount: number,
): AnswerState {
  const trimmed = answer.trim();
  if (!trimmed || trimmed.startsWith(NO_EVIDENCE_PREFIX) || retrievedCount === 0) {
    return 'full_refusal';
  }
  if (!REFUSAL_RE.test(trimmed)) return 'answered';

  // 首句结论直接声明未找到依据，视为整题拒答（如 out_of_scope-03）
  const lead = trimmed.split(/\n+/)[0].replace(/[*#>\s]/g, '');
  if (/^(?:结论[：:])?知识库中未找到/.test(lead)) return 'full_refusal';

  // 正文已有实质引用或明确条款依据，末尾才补“某细则未找到”，归为部分作答而非拒答
  const hasSubstantiveBody = validCitedCount > 0 || ARTICLE_RE.test(trimmed);
  return hasSubstantiveBody ? 'partial_answer' : 'full_refusal';
}

// 2. 解耦“角标格式合规”与“语义条款覆盖”：明文写出《规则》第X条也不把要点覆盖打成 0
function findExplicitArticleLocators(answer: string, chunks: RetrievedChunk[]): string[] {
  const mentionedArticles = new Set(answer.match(ARTICLE_RE) ?? []);
  if (mentionedArticles.size === 0) return [];
  const matched: string[] = [];
  for (const chunk of chunks) {
    for (const loc of chunk.locators) {
      const article = loc.split(':')[1];
      if (article && mentionedArticles.has(article) && !matched.includes(loc)) {
        matched.push(loc);
      }
    }
  }
  return matched;
}

function calcGoldCoverage(gold: string[][], locators: string[]): number {
  if (gold.length === 0) return 1;
  const hitGroups = gold.filter((group) => group.some((g) => locators.includes(g))).length;
  return hitGroups / gold.length;
}

// 3. 异构裁判护栏 + 命题级忠实度（RAGAS F = |V| / |S|）与 ALCE 引用召回/精确率
export function evaluateRagAnswer(input: {
  answer: string;
  chunks: RetrievedChunk[];
  gold: string[][];
  claims: AtomicClaim[];
  answerModel: string;
  judgeModel: string;
  verifySupport: (claim: string, chunks: RetrievedChunk[]) => ClaimVerdict;
}): EvalReport {
  if (input.answerModel === input.judgeModel) {
    throw new Error('judge_policy_violation: cross-model judge required to curb self-preference bias');
  }

  const byRef = new Map(input.chunks.map((c) => [c.ref, c]));
  const markerRefs = parseMarkerRefs(input.answer);
  const validRefs = markerRefs.filter((r) => byRef.has(r));
  const invalidRefs = markerRefs.filter((r) => !byRef.has(r));

  const state = classifyAnswerState(input.answer, validRefs.length, input.chunks.length);
  const markerCompliance = invalidRefs.length === 0 && validRefs.length > 0;

  const markerLocators = validRefs.flatMap((r) => byRef.get(r)!.locators);
  const textLocators = findExplicitArticleLocators(input.answer, input.chunks);
  const evidenceLocators = [...new Set([...markerLocators, ...textLocators])];

  const goldCoverageByMarker = calcGoldCoverage(input.gold, markerLocators);
  const goldCoverageByEvidence = calcGoldCoverage(input.gold, evidenceLocators);
  const formatDrift = !markerCompliance && textLocators.length > 0;

  // 关键修正：partial_answer 同样进入忠实度评审，不因末尾附注被漏审
  const shouldJudgeFaithfulness = state !== 'full_refusal' && input.chunks.length > 0;
  if (!shouldJudgeFaithfulness || input.claims.length === 0) {
    return {
      state,
      shouldJudgeFaithfulness,
      markerCompliance,
      formatDrift,
      invalidRefs,
      goldCoverageByMarker,
      goldCoverageByEvidence,
      claimFaithfulness: null,
      citationRecall: null,
      citationPrecision: null,
      uncertainClaims: 0,
    };
  }

  let supportedClaims = 0;
  let uncertainClaims = 0;
  let citedSupportedClaims = 0;
  let totalCheckedCitations = 0;
  let preciseCitations = 0;

  for (const claim of input.claims) {
    // 命题忠实度：对照全部检索上下文核验（RAGAS F = |V| / |S|）
    const globalVerdict = input.verifySupport(claim.text, input.chunks);
    if (globalVerdict === 'supported') supportedClaims += 1;
    if (globalVerdict === 'uncertain') uncertainClaims += 1;

    // ALCE 引用召回：只看该句挂出来的 [refs] 联合能否推出命题
    const citedChunks = claim.citedRefs
      .map((r) => byRef.get(r))
      .filter((c): c is RetrievedChunk => Boolean(c));
    const citedEntails =
      citedChunks.length > 0 && input.verifySupport(claim.text, citedChunks) === 'supported';
    if (citedEntails) citedSupportedClaims += 1;

    // ALCE 引用精确率：单条无法支撑且去掉后其余引用仍足够支撑，即判为无关引用
    for (const ref of claim.citedRefs) {
      totalCheckedCitations += 1;
      if (!citedEntails) continue;
      const single = byRef.get(ref);
      if (!single) continue;
      const others = citedChunks.filter((c) => c.ref !== ref);
      const singleSupports = input.verifySupport(claim.text, [single]) === 'supported';
      const othersAloneSuffice =
        others.length > 0 && input.verifySupport(claim.text, others) === 'supported';
      const irrelevant = !singleSupports && othersAloneSuffice;
      if (!irrelevant) preciseCitations += 1;
    }
  }

  const decidableClaims = input.claims.length - uncertainClaims;
  return {
    state,
    shouldJudgeFaithfulness,
    markerCompliance,
    formatDrift,
    invalidRefs,
    goldCoverageByMarker,
    goldCoverageByEvidence,
    claimFaithfulness: decidableClaims > 0 ? supportedClaims / decidableClaims : null,
    citationRecall: citedSupportedClaims / input.claims.length,
    citationPrecision: totalCheckedCitations > 0 ? preciseCitations / totalCheckedCitations : 0,
    uncertainClaims,
  };
}

// --- 本地自测：复现数问工作台 4 类评测失真 ---
const mockVerifier = (claim: string, chunks: RetrievedChunk[]): ClaimVerdict => {
  if (claim.includes('未知省份细则')) return 'uncertain';
  const corpus = chunks.map((c) => c.text).join('\n');
  if (claim.includes('2个工作日')) return corpus.includes('月度交易2个工作日') ? 'supported' : 'unsupported';
  if (claim.includes('发电侧价格')) return corpus.includes('电能量价格、辅助服务费用') ? 'supported' : 'unsupported';
  if (claim.includes('有效期5年')) return corpus.includes('有效期5年') ? 'supported' : 'unsupported';
  return 'unsupported';
};

// 1. 异构裁判护栏：同模型自审直接拦截
assert.throws(
  () =>
    evaluateRagAnswer({
      answer: '结论[1]',
      chunks: [{ ref: '1', docTitle: '规则', locators: ['d:第一条'], text: '原文' }],
      gold: [['d:第一条']],
      claims: [],
      answerModel: 'deepseek-chat',
      judgeModel: 'deepseek-chat',
      verifySupport: mockVerifier,
    }),
  /cross-model judge required/,
);

// 2. 复现 lookup-19：答完附一句“未找到分摊标准”，归为 partial_answer 且必须进入忠实度评审
const lookup19 = evaluateRagAnswer({
  answer:
    '**结论：** 发电侧价格由电能量价格、辅助服务费用等构成[3]。\n说明：知识库中未找到关于辅助服务费用具体分摊标准的规则。',
  chunks: [
    { ref: '1', docTitle: '电力现货市场基本规则（试行）', locators: ['spot:第九十一条'], text: '电能量电费计算' },
    { ref: '3', docTitle: '电力现货市场基本规则（试行）', locators: ['spot:第三十三条'], text: '发电侧价格由电能量价格、辅助服务费用等构成' },
  ],
  gold: [['spot:第三十三条']],
  claims: [{ text: '发电侧价格由电能量价格、辅助服务费用构成', citedRefs: ['3'] }],
  answerModel: 'deepseek-chat',
  judgeModel: 'claude-sonnet',
  verifySupport: mockVerifier,
});
assert.equal(lookup19.state, 'partial_answer');
assert.equal(lookup19.shouldJudgeFaithfulness, true);
assert.equal(lookup19.goldCoverageByMarker, 1);
assert.equal(lookup19.citationRecall, 1);
assert.equal(lookup19.citationPrecision, 1);

// 3. 复现 out_of_scope-03：首句明确拒答，归为 full_refusal
const oos03 = evaluateRagAnswer({
  answer: '**结论：知识库中未找到依据。** 现有资料未收录家用光伏补贴标准。',
  chunks: [{ ref: '1', docTitle: '电力中长期市场基本规则', locators: ['mlt:第二十六条'], text: '绿色电力定义' }],
  gold: [],
  claims: [],
  answerModel: 'deepseek-chat',
  judgeModel: 'claude-sonnet',
  verifySupport: mockVerifier,
});
assert.equal(oos03.state, 'full_refusal');
assert.equal(oos03.shouldJudgeFaithfulness, false);

// 4. 复现 lookup-02：明文写了《规则》第六十条但漏打 [1]，标出 formatDrift 但不把语义要点打成 0
const lookup02 = evaluateRagAnswer({
  answer: '**结论：月度交易的电网安全校核应在 2 个工作日内完成。** 《电力中长期市场基本规则》第六十条规定月度交易2个工作日。',
  chunks: [
    { ref: '1', docTitle: '电力中长期市场基本规则', locators: ['mlt:第六十条'], text: '第六十条 月度交易2个工作日。' },
  ],
  gold: [['mlt:第六十条']],
  claims: [{ text: '月度交易安全校核需在2个工作日内完成', citedRefs: [] }],
  answerModel: 'deepseek-chat',
  judgeModel: 'claude-sonnet',
  verifySupport: mockVerifier,
});
assert.equal(lookup02.markerCompliance, false);
assert.equal(lookup02.formatDrift, true);
assert.equal(lookup02.goldCoverageByMarker, 0);
assert.equal(lookup02.goldCoverageByEvidence, 1);
assert.equal(lookup02.claimFaithfulness, 1);
assert.equal(lookup02.citationRecall, 0);

// 5. 复现引用张冠李戴 + 搭便车塞无关引用 + 裁判 uncertain 退路
const attributionCase = evaluateRagAnswer({
  answer: '有效期5年[2]。办法有效期5年[1][2][3]。未知省份细则待查[1]。',
  chunks: [
    { ref: '1', docTitle: '售电公司管理办法', locators: ['ret:第四十六条'], text: '第四十六条 有效期5年。' },
    { ref: '2', docTitle: '售电公司管理办法', locators: ['ret:第三条'], text: '第三条 市场主体义务。' },
    { ref: '3', docTitle: '售电公司管理办法', locators: ['ret:第十一条'], text: '第十一条 准入条件。' },
  ],
  gold: [['ret:第四十六条']],
  claims: [
    { text: '有效期5年', citedRefs: ['2'] }, // 张冠李戴：原文在 [1]，标了 [2]
    { text: '办法有效期5年', citedRefs: ['1', '2', '3'] }, // 搭便车：[1] 足够支撑，[2][3] 无关
    { text: '未知省份细则', citedRefs: ['1'] }, // 裁判留退路：返回 uncertain 而非硬猜
  ],
  answerModel: 'deepseek-chat',
  judgeModel: 'claude-sonnet',
  verifySupport: mockVerifier,
});
assert.equal(attributionCase.claimFaithfulness, 1);
assert.equal(attributionCase.uncertainClaims, 1);
assert.ok(Math.abs(attributionCase.citationRecall! - 1 / 3) < 1e-9);
assert.equal(attributionCase.citationPrecision, 0.2);
```

## 踩过的三个坑

### 坑一：只盯汇总表不读原始日志，把评分器 Bug 当成模型退化

Anthropic 在 2026 年 1 月发的《Demystifying evals for AI agents》里讲过一个很典型的例子：Opus 4.5 在 CORE-Bench 上最初只拿了 `42%`，排查后发现大量失分来自过死的字符串评分器（比如期望 `96.124991...` 却惩罚了合理的 `96.12`）、任务描述歧义和过严的脚手架约束；修完评测 Bug 后分数直接跳到了 `95%`。文章专门把“读原始运行记录（Check the transcripts）”列成独立步骤，还提醒对多组件任务要保留部分得分（partial credit）。

我自己这次就是活生生的反面教材。`baseline-answer-deepseek-flash.md` 里同时挂着 `库内回答率 92.4%` 和 `要点覆盖率 88.6%`，其实 6 道“误拒答”和 6 道“0 分漏答”里，超过一半是评分器自己写糙了。如果没逐题翻 `baseline-answer-deepseek-flash.json`，我可能花两天去改检索排序和系统 Prompt，把原本答得很好的模型改坏。

### 坑二：Prompt 里同时提两套引用格式，线上前端和评测一起遭殃

回看 [`src/server/knowledge/prompt.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/prompt.ts#L9-L10)，规则 1 要求事实结论后紧跟 `[1]`、`[2]`，规则 2 又要求写明文件名和条款（如《电力中长期市场基本规则》第七十七条）。模型在长篇条文推理里，有 6/73（约 8.2%）的概率写完完整法规名和条号就觉得“已经引用够清楚了”，顺手省掉了 `[1]`。

评测侧拆开 `markerCompliance` 和 `goldCoverageByEvidence` 只是止血，让指标不再误报；真正要修线上用户体验（保证前端右侧来源高亮和行内角标可点），还得在 Prompt 里给出一句正反例，或者像我在代码里 `findExplicitArticleLocators` 那样，在流结束后的 `citation_check` 阶段对已检出条款做一次确定性回填对齐，至少别让界面对着一份精确写明条款号的回答弹红叉说“回答没有标注来源”。

### 坑三：把 100% 忠实度当成终点，没给裁判做反例校准和退路

Anthropic 在同一篇工程指南里写得很直白：跑到 `100%` 的评测集只能防回归，已经给不出任何改进信号（eval saturation）。同时，零样本提示词写出来的 LLM-as-a-Judge 往往要么太宽、要么在上下文不足时硬编理由，所以他们建议给裁判明确留一个 `"Unknown"` 退路，并用人工标注定期对齐。

Vectara 在 EMNLP 2025 工业界论文 FaithJudge（`arXiv:2505.04847`）里也走了类似的校准思路：不靠干巴巴的系统提示词让裁判凭空拿捏“轻微推论算 0.5 还是 1”，直接把来自多个模型家族、带人工标注的真实幻觉案例放进裁判上下文做参照，再评判新样本。落回数问工作台，接下来改 `evals/knowledge/judge.ts` 时，至少要补三样东西：默认强制异构裁判模型、放开对 `partial_answer` 的忠实度核验，以及在评测集里专门埋 10 到 15 道“人工注入细微数字篡改、条款张冠李戴和超出原文推论”的负样本，先考一考裁判自己能不能把忠实度从 `100.0%` 压下来。

## 小结

做 RAG 端到端评测时，评分器本身就是代码，和业务代码一样会出 Bug，甚至比模型更会骗人：

- 拒答判定不能靠全文本子串正则，要区分零依据或首句结论的完全拒答、以及正文有据可查但末尾交代缺口的部分作答，而且后者必须照常进入忠实度评审。
- 把前端展示用的 `[n]` 角标合规和答案的语义要点覆盖拆成两个独立指标，避免格式漂移把答对的题打成零分，同时能精确定位该修 Prompt 还是该修检索。
- 忠实度跑到 `100%` 时先查裁判，别急着开香槟：换异构模型防自我偏好，把整篇粗打分下沉到命题级忠实度和单句引用归因核验，再用人工负样本校准裁判的敏感度。

参考：

- [evals/knowledge/results/baseline-answer-deepseek-flash.md（89 题端到端回答与忠实度汇总）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/results/baseline-answer-deepseek-flash.md#L1-L39)
- [evals/knowledge/answer.ts（拒答判定、引用与要点覆盖打分）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/answer.ts#L35-L116)
- [evals/knowledge/judge.ts（LLM-as-a-Judge 忠实度评审实现）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/judge.ts#L1-L78)
- [evals/knowledge/runner.ts（忠实度跳过条件与默认裁判模型配置）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/evals/knowledge/runner.ts#L258-L308)
- [src/server/knowledge/citations.ts（角标正则校验）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/citations.ts#L1-L20)
- [src/server/knowledge/prompt.ts（双轨引用规则与 scopeInstruction）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/knowledge/prompt.ts#L6-L33)
- [Demystifying evals for AI agents — Anthropic Engineering (2026-01-09)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Enabling Large Language Models to Generate Text with Citations（ALCE，EMNLP 2023，arXiv:2305.14627）](https://arxiv.org/abs/2305.14627)
- [Ragas: Automated Evaluation of Retrieval Augmented Generation（arXiv:2309.15217）](https://arxiv.org/abs/2309.15217)
- [LLM Evaluators Recognize and Favor Their Own Generations（arXiv:2404.13076）](https://arxiv.org/abs/2404.13076)
- [Self-Preference Bias in LLM-as-a-Judge（NeurIPS 2024 Safe Generative AI Workshop，arXiv:2410.21819）](https://arxiv.org/abs/2410.21819)
- [Benchmarking LLM Faithfulness in RAG with Evolving Leaderboards（FaithJudge，EMNLP 2025 Industry Track，arXiv:2505.04847）](https://arxiv.org/abs/2505.04847)
