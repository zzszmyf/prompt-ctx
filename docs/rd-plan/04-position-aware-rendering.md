# R&D: Position-aware rendering — head/tail anchoring + render-format stability tests

> 路线图第 4 项（独立可做，改动小）

## 背景 / Problem

1. 分节目前按 priority 升序渲染（`src/prompt_ctx/core/template.py:66`），最重要的在前——方向正确。但 **Lost in the Middle**（[arXiv:2307.03172](https://arxiv.org/abs/2307.03172)）表明长 prompt 的**中部**利用率最差、**尾部**与头部同样好：把"收尾指令/约束类"分节钉在尾部是免费的收益，当前架构做不到。
2. **Sclar et al.**（[arXiv:2310.11324](https://arxiv.org/abs/2310.11324)）表明 prompt 格式扰动（空格、分隔符变化）会带来显著性能方差——渲染格式应当被固定并被测试，目前没有任何 golden-file 渲染测试。

## 目标

1. 新增可选 `Section.placement: "auto" | "head" | "tail"`：`tail` 的分节渲染到 prompt 末尾（在动态上下文之前或之后，需讨论确定语义）。
2. 默认行为不变（`auto` = 现状按 priority 升序），CLI `--anchor-tail` 显式开启。
3. 建立 **golden-file 渲染测试**：对 `examples/` 里的模板，把渲染输出固化为快照并纳入 CI，任何格式变化必须显式更新快照。

## 方案草图

- `Section` 增加 `placement` 字段；`Assembler.render` 按 placement 分两组拼接。
- 快照测试用 pytest 的成熟方案或简单文本对比放 `tests/snapshots/`。
- 与第 3 项（压缩）有交互：被压缩分节的位置策略在实现时一并定义（建议：压缩不改变 placement）。

## 里程碑

- [ ] M1 `placement` 字段 + Assembler 分组渲染（约 2–3 天）
- [ ] M2 golden-file 渲染快照测试（约 2–3 天）
- [ ] M3 （可选，依赖第 1 项）实证：同一套件下 tail 锚定的 pass-rate 对比

## 验收标准

- 不传任何新参数时，所有现有测试不变（向后兼容）。
- 快照测试能捕获"无意改动渲染格式"的 PR 并在 CI 里红掉。
- `budget_demo.py` 展示 head/tail 锚定效果。

## 相关论文

- **Lost in the Middle** — [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- **Quantifying Sensitivity to Spurious Features in Prompt Design** — [arXiv:2310.11324](https://arxiv.org/abs/2310.11324)
