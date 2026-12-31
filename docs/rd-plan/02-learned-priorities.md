# R&D: Learned priorities — priority becomes data, not hand-authored judgment

> 路线图第 2 项（依赖第 1 项的评测装置）

## 背景 / Problem

`Section.priority` 是人工拍脑袋的"规则重要性"（`src/prompt_ctx/core/section.py:46`）。预算裁剪完全按它执行（`src/prompt_ctx/core/assembler.py:149-151`：从 priority 最大的一路 pop 到装得下为止）。如果人工 priority 填错，预算一紧就会先裁掉真正重要的分节。ProCut 与 LLMLingua-2 都指出：**保留价值应该可以被测量/学习，而不是手工声明**。

## 目标

1. `Section.priority` 支持**从文件加载覆盖值**（学习的 priority 与代码里的默认 priority 解耦）。
2. 新增 CLI `prompt-ctx tune`：跑第 1 项的消融实验，把 utility score 换算成 priority 写入 `priorities.toml`。
3. `prompt-ctx assemble` 接受 `--priorities priorities.toml`，装配时生效。

## 方案草图

- 文件格式（TOML）：`[section.{name}] priority = 12`；未列出的分节沿用代码默认值。
- 换算规则：`priority = round(base − k × utility)`（utility 越高分节 priority 数值越小 → 越先保留、越靠前）。
- `PromptTemplate` 增加一个 `apply_priorities(mapping)` 方法；`assemble` 前应用。
- 报告里同时显示"手工 priority"与"学习 priority"，方便对比审视。

## 里程碑

- [ ] M1 priorities.toml 加载 + `apply_priorities` 合并逻辑（约 1 周）
- [ ] M2 `prompt-ctx tune` 命令（依赖第 1 项 M2）（约 1 周）
- [ ] M3 对比 demo：同一预算下，学习 priority 的任务通过率 ≥ 手工 priority（约 1 周）

## 验收标准

- 学习 priority 在示例任务套件上的预算裁剪通过率 **不低于** 手工 priority（M3 的量化结论写进 README）。
- priority 文件可版本化，多人协作时冲突可读。

## 相关论文

- **ProCut** — [arXiv:2508.02053](https://arxiv.org/abs/2508.02053)（分节效用归因）
- **LLMLingua-2** — [arXiv:2403.12968](https://arxiv.org/abs/2403.12968)（token/分节保留概率替代手工权重）
- **PromptAgent** — [arXiv:2310.16427](https://arxiv.org/abs/2310.16427)（MCTS 搜索，远期方向）
