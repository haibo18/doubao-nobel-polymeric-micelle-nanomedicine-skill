# Changelog / 更新日志

All notable changes to this project are documented here.
本项目的所有重要变更均记录于此。

The format is based on Keep a Changelog, and this project adheres to
Semantic Versioning. 格式基于 Keep a Changelog，项目遵循语义化版本。

## [0.1.0] - 2026-12-14

### Added / 新增

- Initial public repository for the Chemistry Nobel-track topic
  "Polymeric micelle nanomedicine and PEG-block-copolymer active targeting
  (Kataoka; 2023 Clarivate Citation Laureate in Chemistry, shared with
  Torchilin and Wooley). Kataoka-Inoue 1990 Cancer Res. 50:1693-1700 and
  Kataoka-Kwon-Yokoyama-Okano-Sakurai 1993 J. Control. Release 24:119-132;
  PEG-PAsp diblock copolymer core-shell micelles; NK911 (DOX) and NK105
  (paclitaxel) Phase II in Japan; EPR effect (Matsumura-Maeda 1986,
  Cancer Res. 46:6387-6392); long Chemistry Prize track, never awarded."
  化学诺奖轨道课题「聚合物胶束纳米药物与 PEG-嵌段共聚物主动靶向（片冈一則
  Kataoka；2023 科睿唯安引文桂冠化学，与 Torchilin、Wooley 共享）。
  Kataoka-Inoue 1990 Cancer Res. 50:1693-1700、Kataoka-Kwon-Yokoyama-
  Okano-Sakurai 1993 J. Control. Release 24:119-132；PEG-PAsp 二嵌段
  共聚物核-壳胶束；NK911（阿霉素）与 NK105（紫杉醇）日本 II 期临床；
  EPR 效应（Matsumura-Maeda 1986, Cancer Res. 46:6387-6392）；长期
  化学奖轨道、迄今未获奖」初始公开仓库。
- Chinese README.md and aligned English README.en.md.
  中文 README.md 与逐条对齐的英文版 README.en.md。
- Lean 4 open-problem stub Topic.lean (namespace NobelDaily; candidateStatement
  placeholder; `sorry` open goal, NOT proved).
  Lean 4 开放命题存根 Topic.lean（namespace NobelDaily；candidateStatement 占位；
  `sorry` 为开放目标，未完成证明）。
- lakefile.toml (lean_lib NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore, this CHANGELOG.md.
  lakefile.toml（lean_lib NobelDaily）、lean-toolchain
  （leanprover/lean4:v4.37.0-rc1）、.gitignore 与本 CHANGELOG.md。

### Honesty note / 诚实边界

"有望获奖" 是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；
云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
"Nobel-worthy" here is a topic-selection judgment based on public visibility and
influence; it is not a prize prediction and reports no original research. The
cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not
guaranteed, and `sorry` does not mean a proof has been completed.
