# Archify 图表中的长编号

两笔订单的编号只差最后一位，柱状图却给它们标了同一个号。原因是 JavaScript 读取 JSON 时，把 `9007199254740993` 舍入成了 `9007199254740992`。本版在 `showcase` 模式下直接用 JSON 原文显示超出安全整数范围的分类编号。

## 复现和核对

在仓库根目录运行 `node`（18 或更高版本），把下面几行粘贴到交互窗口。示例保留了原始 JSON 文本，避免构造测试数据时就丢掉最后一位。

```js
const { chartFromData } = await import('./archify/explainer/charts.mjs')
const rows = Buffer.from('[{"id":9007199254740992,"count":2},{"id":9007199254740993,"count":3}]')
const chart = { kind: 'bar', x: 'id', y: ['count'] }
console.log(chartFromData(rows, 'orders.json', chart, { quality: 'showcase' }).text)
```

原版的两个标签都以 `992` 结尾。本版输出的横轴为 `x-axis ["9007199254740992", "9007199254740993"]`。折线图也能区分两笔订单，饼图会分别显示 40% 和 60%，不再误报分类重名。

## 适用范围

改动只涉及 JSON 的 `x` 分类标签。`standard` 模式、CSV、字符串标签和 `y` 列的数值校验保持原样。若导出前就已舍入，图表无法还原编号。需要保留前导零或跨模式使用时，建议把编号写成字符串。

本版基于 [tt-a1i/archify 的 `93151de`](https://github.com/tt-a1i/archify/tree/93151de4b91c4a46eb1f61d63f39b24f2df5b815)，修改了[标签处理](./archify/explainer/charts.mjs)并补充[回归测试](./test/explainer-chart-data.test.mjs)。原项目版权归 tt-a1i（Archify，2026）和 Cocoon AI（2025）所有。项目采用 [Apache-2.0](./LICENSE)，保留 [NOTICE](./NOTICE)、[历史 MIT 授权](./LICENSE-MIT)和[第三方声明](./THIRD_PARTY_NOTICES.md)。[原项目中文介绍](./README_ZH.md)
