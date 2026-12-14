# sylva-proven-corpus


> [!IMPORTANT]
> **🔒 本仓已归档（只读）** · `Lean` · 最后推送 2026-12-02 · 1 次提交 · **地基线 · TOE-SYLVA**
> 内容保留作历史追溯；最新有效版本见 [garden-registry](https://github.com/yimeng2026/garden-registry)。
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

TOE-SYLVA 拆分出的**批量生成定理语料**（单提交快照，无历史）。

- 抽取源：TOE-SYLVA @ `e643b86`（在线 main）
- 内容：119,864 个 `SYLVA_Proven*.lean` 文件（2232 MB 未压缩）
- 抽取方式：`git read-tree` + `rm --cached -- :(exclude,glob)**/SYLVA_Proven*` + orphan 单提交（未做历史重写）

## 诚实边界（不可跳过）
本语料绝大多数为**同义反复的平凡定理**（`a+0=a`、`True:=trivial` 一类）。
- 本仓库不声称 `0 sorry` = 证对了东西；批量件不计入任何理论规模。
- 用途：反向蒸馏基准 / 压力测试 / 让 TOE-SYLVA 主仓 lake build 摆脱 CI-OOM。
- 不承诺本语料具备科学增量；其价值是工程/审计，不是结论。

## 与 TOE-SYLVA 的关系
本仓是 TOE-SYLVA 主仓的**外置冷存**。主仓瘦身 PR 删除同名目录后，本仓即为该批文件的权威归档。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | TOE-SYLVA 拆分：28.8 万 SYLVA_Proven* 批量平凡定理语料 + 生成器源码，作反向蒸馏/压力测试基准。 |
| 所属体系 | 地基线 · TOE-SYLVA |
| 主语言 | Lean |
| 提交 / 最近推送 | 1 次提交 / 2026-12-02 |
| 当前状态 | 🔒 已归档（只读） |
| 根目录内容 | `MANIFEST/` `releases/` `sylva_formalization/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。
