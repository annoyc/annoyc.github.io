---
title: Agent 弹出筛选控件，别让模型直接编选项：数据锚定、值与标签分离与半开区间回填
slug: smart-filter-grounding-bounds-enums-half-open
date: 2026-12-09 16:00:00
tags: [Agent, Generative UI, 交互设计, 数问工作台]
excerpt: 之前写意图路由时，我把模糊查询交给了前端的筛选确认卡片（smart_filter）。真接上带历史数据和数字状态码的 MySQL 库跑了几天，才发现控件里的日期边界、下拉选项和默认值绝不能让模型直接拍脑袋填，连回填给 Agent 的筛选条件里都藏着几个容易把结果查空或漏掉最后一天的坑。
---

上个月写意图路由时，我聊过一个做法：遇到“看看最近的订单趋势”这种缺参数的模糊问题，别让大模型用自然语言反复追问，直接调 `smart_filter` 工具挂起循环，在前端弹出一张带日期选择器和下拉框的交互卡片，让用户点选确认后再接着生成 SQL。

刚把这套交互式控件（也就是现在常说的 Generative UI）跑通时，我以为最难的部分已经过去了。干前端这么多年，画个日期区间选择器加可搜索的 Combobox 简直是手到擒来，只要让大模型按 Zod Schema 吐出筛选维度、默认值和选项，前端照着渲染不就行了吗？

接上真实的业务测试库和历史演示库跑了几天，这套省事的做法很快连环翻车：

第一脚踩在历史库上。演示库里的订单数据最新停在 2024 年 6 月底，用户问“看看最近订单趋势”，模型在工具参数里顺手给了一个 `defaultRange: '7d'`，前端按 `new Date()` 往回推 7 天，默认圈出了 2026 年 12 月的日期。用户没细看直接点确认，SQL 跑完返回 0 行。

第二脚踩在状态码上。业务表里的 `status` 是 `tinyint`（`0=待支付、1=已支付、2=已取消`），下拉框里死活找不到 `0` 这一项；更离谱的是，模型自己还在 `defaultValue` 里填了中文“已支付”，传回 SQL 后变成了 `status = '已支付'`。

第三脚踩在时间区间上。用户明明在日历里选了 `2025-01-31` 到 `2025-02-28`，旧版前端拼回给 Agent 的条件是 `BETWEEN '2025-01-31' AND '2025-02-28'`。放到 `DATETIME` 列上，2 月 28 日零点之后的整天订单全被漏掉了。

把这几个问题一并修完（对应数问工作台最近一次提交里的 `smart-filter` 改造），我才把 Generative UI 参数表单的边界想清楚：模型只该负责决定“需要用户确认哪几个维度”，控件里的真实数据边界、候选列表和存储值必须由工具在服务端查库锚定，前端负责把值与标签拆开并清洗模型默认值，最后再按列类型把用户选择转成精确条件喂回 Agent。

## 为什么表单选项必须由工具在服务端锚定

翻 Vercel AI SDK 的 Generative User Interfaces 文档，它对这类交互的定义其实挺克制：把工具调用的执行结果接到 React 组件上，由模型决定何时调工具，而组件真正渲染的数据来自工具的 `execute`。

换成表单收集的场景，模型手里只有表结构和几条采样数据，它既不知道这张表最早和最晚的一条记录落在哪一天，也不知道高频业务值排名前 100 是哪些，更记不住每张字典表里的中文映射。如果把这些全丢给模型填，前端渲染出来的其实是一张“靠猜拼出来的表单”。

在数问工作台里，我把 [`smart_filter`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/tools.ts#L367-L418) 的职责拆成了四段：

1. 模型只选维度。`smart_filter` 的入参只让模型声明 `type`（`date_range`、`enum_select`、`option_select`、`aggregation`）、`table`、`column`、中文显示名 `label`，以及可选的推荐值 `defaultRange` / `defaultValue`。
2. 工具服务端查真值。`execute` 收到后，对 `date_range` 和 `enum_select` 调用 [`getColumnFilterData`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/database.ts#L1157-L1280)：先校验表和列真实存在防注入，再从 `INFORMATION_SCHEMA.COLUMNS` 拿真实的 `DATA_TYPE`、`COLUMN_TYPE`、`COLUMN_COMMENT`。日期列查 `MIN/MAX` 拿到 `dateMin` 和 `dateMax`；枚举列按出现频次降序查库，结合 MySQL `ENUM`/`SET` 定义、连接级字典表缓存（`dictCaches`）和列注释里的 `0=待支付` 映射，交给 [`buildColumnEnumOptions`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L230-L297) 组装出结构化的 `enumOptions: Array<{ value, label? }>` 和截断标记 `enumTruncated`，最后挂起（`suspend`）推给前端。
3. 前端把存储值和展示标签拆开，并清洗模型默认值。这和 MCP 2026-07-28 规范里 Client Elicitation 的表单思路一致——MCP 的带标题枚举专门用 `oneOf: [{ const: "#FF0000", title: "Red" }]` 把机器值 `const` 和给人看的 `title` 分成两个字段。在 [`SmartFilterConfirmBlock.tsx`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/components/chat/SmartFilterConfirmBlock.tsx#L502-L626) 里，下拉框搜索同时匹配 `label` 和 `value`，选项行左侧显示可读标签、右侧用等宽字灰标出原始 `value`，写进表单状态的永远是权威存储值 `value`。对于模型顺手传来的 `defaultValue`，必须过一遍 [`resolveInitialEnumValue`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L192-L211)：先精确匹配 `value`，再忽略大小写匹配 `value`，最后按 `label` 反查对应的 `value`（比如模型填“已支付”，自动还原成 `'1'`）；如果库里压根没有，直接回退成空串（“全部”），绝不把幻觉值填进下拉框。
4. 用户点确认后，由确定性代码按列类型把表单状态序列化成精确筛选条件（[`buildSmartFilterPrompt`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L308-L380)），再交回 Agent 循环生成 SQL。

日期锚定的规则也类似：[`resolveDateRangeBounds`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L65-L86) 会对比表里的 `dateMax` 和当前日期 `today`。只要历史库的 `dateMax` 早于今天，所有快捷按钮（近 7 天、近 30 天）和默认区间就以 `dateMax` 为终点往前推，同时把起点钳位在 `dateMin` 之后，防止选出超出表数据跨度的空区间。

## 最小可运行示例：日期锚定、默认值清洗与类型感知回填

我把数问工作台 [`src/lib/smart-filter.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L1-L380) 里最核心的纯逻辑抽成了一段 100 行出头的零依赖 TypeScript，在 Node 22+（`node --experimental-strip-types`）里可以直接跑：

```typescript
import assert from 'node:assert/strict';

export interface EnumOption {
  value: string;
  label?: string;
}

export interface GroundedFilter {
  type: 'date_range' | 'enum_select';
  table: string;
  column: string;
  dataType: string;
  dateMin?: string;
  dateMax?: string;
  defaultRange?: '7d' | '30d' | '90d' | '1y' | 'all';
  enumOptions?: EnumOption[];
  defaultValue?: string;
}

export interface FilterSubmission {
  dateRange?: { start: string; end: string };
  enumValue?: string;
}

const RANGE_DAYS: Record<string, number> = { '7d': 7, '30d': 30, '90d': 90, '1y': 365 };
const NUMERIC_TYPES = new Set([
  'tinyint', 'smallint', 'mediumint', 'int', 'integer', 'bigint', 'decimal', 'numeric', 'float', 'double',
]);
const YMD_RE = /^(\d{4})-(\d{1,2})-(\d{1,2})(?:$|[\sT])/;
const PLAIN_NUM_RE = /^-?\d+(?:\.\d+)?$/;

export function parseLocalDate(raw?: string | null): Date | null {
  if (!raw) return null;
  const m = YMD_RE.exec(raw.trim());
  if (!m) return null;
  const [y, mo, d] = [Number(m[1]), Number(m[2]), Number(m[3])];
  const date = new Date(y, mo - 1, d);
  return date.getFullYear() === y && date.getMonth() === mo - 1 && date.getDate() === d ? date : null;
}

export function formatLocalDate(date: Date): string {
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, '0');
  const d = String(date.getDate()).padStart(2, '0');
  return `${y}-${m}-${d}`;
}

export function addLocalDays(date: Date, days: number): Date {
  const next = new Date(date.getFullYear(), date.getMonth(), date.getDate());
  next.setDate(next.getDate() + days);
  return next;
}

// 1. 日期锚定：历史库以 dateMax 为终点，起点钳位到 dateMin
export function resolveInitialDateRange(
  filter: Pick<GroundedFilter, 'dateMin' | 'dateMax' | 'defaultRange'>,
  now: Date = new Date(),
): { start: string; end: string } {
  const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
  const minDate = parseLocalDate(filter.dateMin);
  const maxDate = parseLocalDate(filter.dateMax);

  let anchorEnd = today;
  if (maxDate && maxDate < today) anchorEnd = maxDate;
  else if (minDate && minDate > today) anchorEnd = maxDate ?? minDate;

  if (filter.defaultRange === 'all' && minDate && maxDate) {
    return { start: formatLocalDate(minDate), end: formatLocalDate(maxDate) };
  }
  const days = RANGE_DAYS[filter.defaultRange ?? '7d'] ?? 7;
  let start = addLocalDays(anchorEnd, -days);
  if (minDate && start < minDate) start = minDate;
  if (start > anchorEnd) start = anchorEnd;
  return { start: formatLocalDate(start), end: formatLocalDate(anchorEnd) };
}

// 2. 枚举默认值清洗：标签反查回存储值，库里不存在的值回退为“全部”
export function resolveInitialEnumValue(defaultValue: string | undefined, options: EnumOption[]): string {
  const raw = defaultValue?.trim();
  if (!raw || options.length === 0) return '';
  const exact = options.find((o) => o.value === raw);
  if (exact) return exact.value;
  const lower = raw.toLowerCase();
  const ci = options.find((o) => o.value.toLowerCase() === lower);
  if (ci) return ci.value;
  const byLabel = options.find((o) => o.label?.trim().toLowerCase() === lower);
  return byLabel ? byLabel.value : '';
}

// 3. 回填给 Agent：日期改左闭右开包全天，枚举按列类型决定 FIND_IN_SET / 无引号数字 / 转义字符串
export function buildGroundedFilterPrompt(
  originalQuery: string,
  filters: GroundedFilter[],
  values: Record<number, FilterSubmission>,
): string {
  const lines: string[] = [];

  for (const [idx, f] of filters.entries()) {
    const v = values[idx];
    if (!v) continue;

    if (f.type === 'date_range' && v.dateRange) {
      const endDate = parseLocalDate(v.dateRange.end);
      if (endDate) {
        const nextDay = formatLocalDate(addLocalDays(endDate, 1));
        lines.push(
          `- 时间范围: ${f.table}.${f.column} >= '${v.dateRange.start}' AND ${f.table}.${f.column} < '${nextDay}'（包含 ${v.dateRange.start} 至 ${v.dateRange.end} 全天）`,
        );
      }
    } else if (f.type === 'enum_select' && v.enumValue !== undefined && v.enumValue !== '') {
      const matched = f.enumOptions?.find((o) => o.value === v.enumValue);
      const note = matched?.label && matched.label !== matched.value ? `（${matched.label}）` : '';
      const dt = f.dataType.toLowerCase();
      const escaped = v.enumValue.replace(/'/g, "''");

      if (dt === 'set') {
        lines.push(`- 筛选条件: FIND_IN_SET('${escaped}', ${f.table}.${f.column}) > 0${note}`);
      } else if (NUMERIC_TYPES.has(dt) && PLAIN_NUM_RE.test(v.enumValue)) {
        lines.push(`- 筛选条件: ${f.table}.${f.column} = ${v.enumValue}${note}`);
      } else {
        lines.push(`- 筛选条件: ${f.table}.${f.column} = '${escaped}'${note}`);
      }
    }
  }

  return lines.length === 0
    ? '请继续帮我查询。'
    : `原始查询: ${originalQuery}\n\n[已确认筛选参数]\n${lines.join('\n')}`;
}

// 本地自测
const range = resolveInitialDateRange(
  { dateMin: '2024-06-20 00:00:00', dateMax: '2024-06-30 23:12:00', defaultRange: '30d' },
  new Date(2026, 11, 9),
);
assert.deepEqual(range, { start: '2024-06-20', end: '2024-06-30' });

const statusOptions: EnumOption[] = [
  { value: '0', label: '待支付' },
  { value: '1', label: '已支付' },
];
assert.equal(resolveInitialEnumValue('已支付', statusOptions), '1');
assert.equal(resolveInitialEnumValue('0', statusOptions), '0');
assert.equal(resolveInitialEnumValue('已退款', statusOptions), '');

const prompt = buildGroundedFilterPrompt(
  '查看订单趋势',
  [
    { type: 'date_range', table: 'orders', column: 'created_at', dataType: 'datetime' },
    { type: 'enum_select', table: 'orders', column: 'status', dataType: 'tinyint', enumOptions: statusOptions },
    { type: 'enum_select', table: 'users', column: 'tags', dataType: 'set', enumOptions: [{ value: 'vip' }] },
    { type: 'enum_select', table: 'orders', column: 'channel', dataType: 'varchar' },
  ],
  {
    0: { dateRange: { start: '2025-01-31', end: '2025-02-28' } },
    1: { enumValue: '0' },
    2: { enumValue: 'vip' },
    3: { enumValue: "O'Connor" },
  },
);
assert.ok(prompt.includes("orders.created_at >= '2025-01-31' AND orders.created_at < '2025-03-01'"));
assert.ok(prompt.includes('orders.status = 0（待支付）'));
assert.ok(prompt.includes("FIND_IN_SET('vip', users.tags) > 0"));
assert.ok(prompt.includes("orders.channel = 'O''Connor'"));
```

这段脚本我在本地 Node v22.19.0 上直接跑过断言，四组场景一次全过。

## 真实踩过的三个坑

### 坑一：MySQL 查去重时随手写 `col != ''`，把状态码 `0` 整组吃掉了

刚开始查枚举候选值时，为了过滤表里的空字符串，我在 [`getColumnFilterData`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/database.ts#L1229-L1238) 里一视同仁地写了 `WHERE col IS NOT NULL AND col != ''`。

结果一碰到 `tinyint` / `int` 类型的 `status` 列，状态 `0`（待支付、正常、草稿这些最常见的值）全从下拉框里蒸发了。原因其实很基础，但写前端久了极容易漏看：按 MariaDB / MySQL 的 Type Conversion 规则，整数与字符串做比较时两边会按数值（decimal）比较，不含数字前缀的字符串（包括空串 `''`）转成数值就是 `0`。`status != ''` 在数据库里实际上跑成了 `status != 0`，把所有 `0` 干干净净地滤掉了。文档里顺带也提醒了，拿字符串列跟数字混比还会让索引直接失效退化成全表扫描（`type: ALL`），所以回填条件时同样要区分 `tinyint` 不加引号、`varchar` 加引号。

现在的修法是先拿 `DATA_TYPE` 过一遍 `isMysqlStringDataType(dataType)`，只对真正的字符串列追加 `AND col != ''`，数字列只保留 `IS NOT NULL`。顺手还修了另外两个枚举取数细节：

- 以前写的是 `SELECT DISTINCT ... ORDER BY 1 LIMIT 100`，遇到城市、门店这种几百上千个取值的列，按字母序截断会把高频项挤出列表，用户也看不出列表被截断了。现在改成 `GROUP BY col ORDER BY cnt DESC, col ASC LIMIT 101`，按频次留最常见的 100 项，多查的那 1 行当哨兵位：只要返回长度超过 100 就置 `enumTruncated = true`，前端下拉框底部提示“仅展示最常见的 100 项，可直接输入其他值”，留出自定义输入逃生口。
- MySQL 的 `SET` 列（最多 64 个成员，内部按位图存成整数，查出来是 `'a,b'` 这种逗号拼接串）不能直接拿去重结果当下拉项。现在用 [`parseMysqlEnumOrSet`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L140-L153) 从 `COLUMN_TYPE` 里按单引号转义规则拆出单个成员展示（连带解决了以前 `split(',')` 被值内逗号和 `''` 转义单引号拆坏的毛病），同时对当前表里 0 行的 `ENUM` 成员和列注释状态码也自动补进候选，防止用户查不到还没产生数据的合法状态。

### 坑二：前端 `new Date('YYYY-MM-DD')` 的 UTC 漂移，和回填 `BETWEEN` 漏掉最后一天

前端处理日期字符串有个经典陷阱。MDN 的 `Date.parse()` 文档专门标过：像 `"2019-01-01"` 这种只带日期的 ISO 字符串（date-only）会被隐式按 UTC 零点解析，而带时间的 `"2019-01-01T00:00:00"` 才按本地时区解析。如果用户在西半球负时区打开页面，`new Date('2025-02-28')` 一转本地日历就会往回退成 2 月 27 日；用时间戳减 `86400000` 毫秒算天数在夏令时切换日也会偏 1 小时。

所以我在 [`parseLocalDate`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L16-L37) 里直接用正则取出年月日，走 `new Date(year, month - 1, day)` 构造本地零点日期，日期加减走 `setDate()`，避开这两类漂移。

更隐蔽的一脚在回填 SQL 条件时。旧版 `buildEnhancedPrompt` 直接拼 `created_at BETWEEN '2025-01-31' AND '2025-02-28'`。MariaDB `BETWEEN AND` 文档里的例子写得很直白：对 `DATETIME` 或 `TIMESTAMP` 列，省略时间部分会按 `00:00` 比较，同一天更晚的记录全查不到（比如 `2018-11-12 05:15:00` 会直接落到 `'2018-11-12'` 之外）。

要包住 2 月 28 日全天，很多人第一反应是写 `DATE(created_at) BETWEEN ...`，但这会对索引列套函数导致走不了范围索引。更好的写法是把结束日加 1 天，改成左闭右开区间：

```sql
orders.created_at >= '2025-01-31' AND orders.created_at < '2025-03-01'
```

无论列类型是 `DATE`、`DATETIME` 还是带微秒的 `TIMESTAMP`，这个区间都能完整覆盖结束日全天，还保持索引友好。类似地，`SET` 列在回填时必须输出 `FIND_IN_SET('vip', users.tags) > 0`——MariaDB 文档里提到，当第二个参数是 `SET` 列时引擎会自动优化成位运算，而模型如果只拿到 `tags = 'vip'`，所有同时挂了 `'vip,beta'` 的用户全会漏查。

### 坑三：交互卡片提交后的状态回放——别让历史卡片重跑默认值

最后这个坑很偏前端状态管理，但线上极影响观感。

在卡片还是 `pending` 状态时，组件 `useEffect` 会根据 `dateMin`/`dateMax` 和 `defaultValue` 算一套初始值。可当用户手动改成了“近 90 天 + 状态 0”并点确认后，旧代码有两处漏接：一是没有把用户提交的 `filterValues` 持久化在消息对象上，切一下会话或者刷新回来，历史消息里的禁用卡片又空着或者回到了默认值；二是在 [`confirmSmartFilter`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/hooks/useChat.tsx#L1116-L1154) 里，刚把状态设成 `confirmed` 就立刻又改成了 `done`，根本没等后面的 `runContinuation` 跑完，加载态一闪即逝。

改完之后，用户点确认时把 `filterValues` 存进 `message.smartFilterValues`，把状态切到 `done` 放进 `try ... finally` 等续跑结束再更新；卡片组件 [`SmartFilterConfirmBlock.tsx`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/components/chat/SmartFilterConfirmBlock.tsx#L52-L86) 只在 `isPending` 时跑初始化锚定，非 `pending` 卡片直接回放 `savedValues`，顺手用 `actionSubmittedRef` 拦掉连点导致的重复提交。为了防止以后改动把这些边界再改坏，我把日期锚定、半开区间、`ENUM`/`SET` 解析、状态码 `0` 保留、截断哨兵和默认值反查全写进了 [`tests/genui.test.ts`](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/tests/genui.test.ts#L137-L271) 的 6 条单测里。

## 小结

给 Agent 加交互式筛选控件，别只把它当成“模型出 JSON、前端画组件”：

- 把职责拆清：模型只决定需要用户确认哪些维度，日期边界、高频去重值、字典/注释标签和列数据类型必须由工具在服务端查库锚定。
- 前端把机器存储值 `value` 和可读标签 `label` 分开处理，对模型填的 `defaultValue` 做白名单校验与标签反查，高基数列按频次截断并提示可自定义输入，已完成卡片回放持久化的 `savedValues`。
- 避开几处容易静默出错的类型与边界细节：MySQL 查去重只在字符串列加 `!= ''` 防止吃掉数字 `0`，前端用本地日历解析避免 `YYYY-MM-DD` 的 UTC 偏移，回填给 Agent 的日期改用左闭右开 `< nextDay` 并按 `SET` / 数值 / 字符串分流。

参考：

- [Generative User Interfaces — AI SDK Docs](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)
- [Elicitation — Model Context Protocol Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- [Date.parse() — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)
- [BETWEEN AND — MariaDB Documentation](https://mariadb.com/docs/server/reference/sql-structure/operators/comparison-operators/between-and)
- [Type Conversion — MariaDB Documentation](https://mariadb.com/docs/server/reference/sql-functions/string-functions/type-conversion)
- [FIND_IN_SET — MariaDB Documentation](https://mariadb.com/docs/server/reference/sql-functions/string-functions/find_in_set)
- [SET Data Type — MariaDB Documentation](https://mariadb.com/docs/server/reference/data-types/string-data-types/set-data-type)
- [数问工作台 deepseek-db-chat](https://github.com/annoyc/deepseek-db-chat)
- [src/lib/smart-filter.ts（日期锚定、ENUM/SET 与注释解析、默认值校验与半开区间回填）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/lib/smart-filter.ts#L1-L380)
- [src/server/database.ts（getColumnFilterData 频次去重、数字 0 保护与字典表合并）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/database.ts#L1155-L1280)
- [src/server/tools.ts（smart_filter 工具定义与服务端数据补充）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/server/tools.ts#L367-L418)
- [src/components/chat/SmartFilterConfirmBlock.tsx（历史值回放与值签分离下拉框）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/components/chat/SmartFilterConfirmBlock.tsx#L52-L86)
- [src/hooks/useChat.tsx（confirmSmartFilter 持久化与 finally 状态流转）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/src/hooks/useChat.tsx#L1116-L1154)
- [tests/genui.test.ts（smart-filter 6 条回归单测）](https://github.com/annoyc/deepseek-db-chat/blob/ce2d55eecbd4397e09b5504b768d75a82c2d1796/tests/genui.test.ts#L137-L271)
