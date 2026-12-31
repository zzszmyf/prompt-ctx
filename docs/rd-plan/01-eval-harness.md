# R&D: Evaluation harness (`prompt-ctx eval`) — ablation-based per-section utility scores

> 路线图第 1 项（地基项，其他 4 项都依赖或受益于它）

## 背景 / Problem

`Section.priority` 目前完全靠手工填写（`src/prompt_ctx/core/section.py:46`，默认值 100）。要把 priority 变成可学习的量（ProCut, [arXiv:2508.02053](https://arxiv.org/abs/2508.02053) 的核心思想：用归因分析量化每个语义单元对任务性能的影响），前提是有一个能回答"去掉这个分节，任务表现掉多少"的评测装置。当前仓库没有任何任务级评测能力。

## 目标

1. 定义**任务套件格式**：YAML 描述若干测试用例（输入 + 断言，或 LLM-judge 评分 prompt）。
2. 实现**消融（ablation）运行器**：逐个禁用分节，跑完整套件，记录 pass-rate 变化。
3. 输出 **per-section utility score** 与报告（复用 `AssemblyReport` / `format_assembly_report` 的表格风格）。

## 方案草图

- 新增 `src/prompt_ctx/eval/suite.py`（用例加载与校验）、`src/prompt_ctx/eval/ablation.py`（消融运行与打分）。
- CLI：`prompt-ctx eval --suite cases.yaml --report`。
- 复用 `adapters/` 调用真实模型；另做一个离线 `MockAdapter` 供 CI 使用（不花钱、结果稳定）。
- utility score 定义：`utility(section) = pass_rate(full) − pass_rate(without section)`。

## 里程碑

- [ ] M1 套件 YAML 格式 + `MockAdapter`（约 1–2 周）
- [ ] M2 消融运行器 + utility 报告（约 1–2 周）
- [ ] M3 在 `examples/claude-code-style` 上跑通端到端 demo 并写进 README

## 验收标准

- `pytest tests/test_eval.py` 全绿（使用 `MockAdapter`，无网络依赖）。
- 示例套件能对 5+ 个分节输出**稳定且可复现**的 utility 排序（mock 下确定性）。

## 相关论文

- **ProCut** — LLM Prompt Compression via Attribution Estimation, [arXiv:2508.02053](https://arxiv.org/abs/2508.02053)
- **Automatic Prompt Optimization with Gradient Descent & Beam Search** — [arXiv:2305.03495](https://arxiv.org/abs/2305.03495)
