# R&D: Tiered degradation — compress low-priority sections before dropping them

> 路线图第 3 项（独立可做，性价比最高的一项）

## 背景 / Problem

当前预算裁剪是 0/1 决策：`src/prompt_ctx/core/assembler.py:149-151` 里 while 循环直接 `pop()` 掉 priority 最大的分节。一个 620 token 的低优先级分节要么全留、要么全丢。SCOPE（[arXiv:2508.15813](https://arxiv.org/abs/2508.15813)）证明：**先按语义块改写压缩、再考虑丢弃**，在高压缩率下优于选择性删除类方法。

## 目标

把裁剪从「keep → drop」变成三级降级：**keep → compress → drop**。

1. 预算超限时，先尝试压缩 priority 最大的分节；压完仍超限，再丢弃。
2. 压缩器可插拔：默认内置一个**确定性的抽取式压缩器**（不依赖 LLM、可测试）；LLM 改写压缩器作为可选进阶。
3. 报告里可见哪段被压缩、从多少 token 压到多少。

## 方案草图

- 新协议 `Compressor`：`compress(section: Section, target_tokens: int) -> str`。
- 内置 `ExtractiveCompressor`：去示例/代码块、保留小节标题与首 N 条要点（确定性，纯文本启发式）。
- `AssemblyReport` / `SectionDecision` 增加 `compressed: bool` 与 `original_tokens`；`format_assembly_report` 的 KEPT 表显示 `(compressed: 620 → 210)`。
- 进阶（可选）：`LLMCompressor` 走 SCOPE 式分块改写，复用 `adapters/`，默认关闭。

## 里程碑

- [ ] M1 `Compressor` 协议 + `ExtractiveCompressor` + 单测（约 1 周）
- [ ] M2 Assembler 三级降级集成 + 报告扩展（约 1 周）
- [ ] M3 `budget_demo.py` 更新：同一预算下展示「压缩保留」vs「整段丢弃」对比（约 2–3 天）

## 验收标准

- 超预算装配时，报告出现 `compressed` 行；总 token 压到预算内。
- 无压缩器可用时行为与现状完全一致（向后兼容，默认不启用压缩，需显式 `--compress`）。
- `ExtractiveCompressor` 纯函数、无网络，CI 可测。

## 相关论文

- **SCOPE** — Generative Approach for LLM Prompt Compression, [arXiv:2508.15813](https://arxiv.org/abs/2508.15813)
- **LLMLingua-2** — [arXiv:2403.12968](https://arxiv.org/abs/2403.12968)
- **LongLLMLingua** — [arXiv:2310.06839](https://arxiv.org/abs/2310.06839)
