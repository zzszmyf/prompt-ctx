# R&D: Provider budget accounting — dynamic context competes for the token budget

> 路线图第 5 项（独立可做；当前行为是"providers 无限膨胀"）

## 背景 / Problem

`src/prompt_ctx/core/assembler.py:135-137`：providers 注入的动态上下文**永远全量保留**、不参与预算裁剪（`AssemblyReport` 里甚至有提示行 "dynamic context is kept in full"）。一个 `FileContextProvider` 挂上 50 KB 文件，预算 2000 token 也照样全注入——预算机制在动态上下文面前失效。ACON（[arXiv:2510.00615](https://arxiv.org/abs/2510.00615)）正是针对长程 Agent 的上下文压缩框架（峰值 token 降 26–54%，任务成功率不降）。

## 目标

1. 动态上下文**纳入预算记账**：providers 合计超过其配额时按策略截断/压缩，而不是无限保留。
2. `ContextProvider.get_context()` 协议升级为 `get_context(budget: int | None = None)`（带默认值，向后兼容）。
3. `FileContextProvider` 增加**相关性筛选/摘要**钩子：文件太多时按相关性排序截断，并注入来源说明（保留 provenance，符合 RECOMP 的抽取式路线）。

## 方案草图

- `Assembler` 增加 `provider_budget`（默认 None = 现状全保留；设为数字后启用记账）。
- 截断策略分两级：M1 机械截断（超配额按顺序丢文件，附 `<truncated>` 说明）；M2 相关性排序（按查询词/调用方传入的 relevance 信号）；M3（研究向）ACON 式迭代压缩准则。
- `AssemblyReport` 增加 `provider_truncated: bool` 与明细。

## 里程碑

- [ ] M1 协议升级 + 机械截断 + 报告明细（约 1 周）
- [ ] M2 `FileContextProvider` 相关性排序截断（约 1 周）
- [ ] M3 （研究向，依赖第 1 项评测装置）压缩准则的实证调优

## 验收标准

- 不设置 `provider_budget` 时，所有现有测试与行为不变（向后兼容）。
- 设置后：50 KB 附件 + 2000 token 预算的场景能装配出 ≤ 预算的 prompt，且报告明确说明截断了什么。
- 截断永远带 provenance 说明，不允许"静默丢文件"。

## 相关论文

- **ACON** — Optimizing Context Compression for Long-horizon LLM Agents, [arXiv:2510.00615](https://arxiv.org/abs/2510.00615)
- **RECOMP** — [arXiv:2310.04408](https://arxiv.org/abs/2310.04408)
- **A Survey of Context Engineering for LLMs** — [arXiv:2507.13334](https://arxiv.org/abs/2507.13334)（providers 体系路线图）
