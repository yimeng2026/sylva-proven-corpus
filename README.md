# sylva-proven-corpus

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
