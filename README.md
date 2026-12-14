# 聚合物胶束纳米药物与 PEG-嵌段共聚物主动靶向：Kataoka 的药物递送化学

> **日期 / Date:** 2026-12-14 11:08（Asia/Shanghai）
> **学科 / Field:** 化学（Chemistry）
> **状态 / Status:** Open — formal statement, NOT proved（开放命题，未完成证明）
> **仓库 / Repository:** haibo18/doubao-nobel-polymeric-micelle-nanomedicine-skill

本仓库是「本年度有望获得诺贝尔奖」候选课题的**诺奖轨道调研档案**，记录公开文献与技术发展脉络，不代表原创科研成果，亦不构成获奖预测。

---

## 一、研究背景 / Background

小分子化疗药（如阿霉素 doxorubicin, DOX、紫杉醇 paclitaxel）在血液中分布快、毒性大、缺乏对实体瘤的选择性，长期受限于治疗窗窄、全身不良反应。纳米药物化学的核心思路是把药物包载进一个尺度约 10–100 nm 的胶体载体，借尺寸与表面化学延长血液循环、减少网状内皮系统（肝脾）清除，并经肿瘤血管的高通透性实现被动富集。

**聚合物胶束（polymeric micelle）** 路线由日本高分子/生物材料学家片冈一則（Kazunori Kataoka，1950-11-27 生于东京；1979 年东京大学工学博士，导师为高分子化学家鹤田贞二 Teiji Tsuruta；1998 年起任东京大学教授，现名誉教授，兼任川崎纳米医学创新中心 iCONM 主任）系统发展。其载体为两亲性 **聚乙二醇（PEG）-聚氨基酸（聚天冬氨酸 PAsp 等）二嵌段共聚物**：亲水 PEG 段朝外形成抗污外壳，疏水聚氨基酸段朝内形成核，在水相中自发组装为核-壳胶束，疏水内核经疏水作用/π–π 相互物理包载疏水药物，部分药物分子共价缀合于侧链以稳定胶束。

被动靶向的物理基础是 **EPR 效应（enhanced permeability and retention，高通透滞留）**：由松村保広（Yasuhiro Matsumura）与前田浩（Hiroshi Maeda）1986 年在《癌症研究》（Cancer Res. 46:6387–6392）提出，实体瘤血管壁有缺陷、大分子与纳米颗粒选择性渗出并滞留于瘤内（EPR 由 Maeda 团队发现，非 Kataoka，见诚实划界）。Kataoka 的贡献在于把这一物理效应工程化为可设计、可重复的 PEG-嵌段共聚物胶束体系，并推进到临床。

2023 年，Kataoka 与东北大学（Northeastern）的 Vladimir P. Torchilin（长循环/PEG 化脂质体、抗体免疫脂质体主动靶向）、得克萨斯农工大学的 Karen L. Wooley（交联壳聚合物纳米颗粒）共同获科睿唯安引文桂冠奖（Clarivate Citation Laureate 2023, Chemistry），授奖理由为「开发创新的药物与基因靶向及输送方法（For the development of innovative drug and gene targeting and delivery methods）」。

## 二、待解命题 / Open Question

本仓库记录的开放问题为：

> 能否把嵌段共聚物组成、PEG 壳长、内核化学、载药量与释放触发条件，定量映射到血液循环半衰期、肿瘤富集（EPR）、胞内释放与全身耐受性，使 PEG-聚氨基酸胶束以可重复、可预测的方式把疏水载荷选择性递送至实体瘤，并在异质性 EPR 的人类临床肿瘤中保持稳定疗效？

`Topic.lean` 中的 `candidateStatement` 仅为占位 `True`，`sorry` 标记开放目标，**未完成证明**。

## 三、预期贡献 / Expected Contribution

- 系统整理聚合物胶束奠基时间线：Kataoka–Inoue 1990《癌症研究》50:1693–1700（阿霉素缀合 PEG-PAsp 胶束表征与抗癌活性）；Kataoka, Kwon, Yokoyama, Okano, Sakurai 1993《Journal of Controlled Release》24:119–132（「Block copolymer micelles as vehicles for drug delivery」）；Yokoyama 等 1987/1989/1990 早期系列。
- 记录临床转化：DOX 胶束 NK911、紫杉醇胶束 NK105 在日本进入 II 期临床；长循环证据为 24 小时仍约四分之一剂量滞留血中（游离 DOX 数分钟即清除），24 小时对小鼠结肠腺癌 C-26 的肿瘤富集为游离 DOX 的 7.4 倍（Yokoyama 1991，EPR 驱动）。
- 并列同奖脉络：Torchilin 的 PEG 化长循环脂质体与配体（抗体）免疫脂质体主动靶向、Wooley 的交联壳聚合物纳米颗粒药物/基因递送；并诚实标注 EPR 效应由 Matsumura–Maeda 1986 提出。
- 为纳米药物化学轨道提供可追溯背景资料，并与已覆盖的 LNP 可电离脂质核酸递送、dendrimer 支化大分子、SNA DNA 胶体晶体相区分。

## 四、局限与风险 / Limitations and Risks

- **「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。** 聚合物胶束纳米药物方向迄今未获诺贝尔化学奖；挪威/瑞典评审保密、无公开提名名单，本仓不声称存在可核实的正式提名。
- EPR 效应在人临床肿瘤中高度异质（坏死灶、血管异常、动物模型外推有限），纳米药物在近二十年多数传统细胞毒纳米产品未在总体生存上显著优于游离药，临床转化争议持续。
- 胶束在血液中相对不稳定，存在解离与突释风险；最优组成、载药与释放多依赖经验筛选，缺统一定量结构—性质预测框架。
- 三人（Kataoka/Torchilin/Wooley）为共享同组，诺奖归属与是否拆分存在不确定性；脂质体/纳米球/胶束多条技术路线并行。
- **云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。**

## 五、关键资料 / References

- Clarivate 官方《Citation Laureates 2023》公告（化学组 Kataoka、Torchilin、Wooley，「innovative drug and gene targeting and delivery methods」）：https://ir.clarivate.com/news-events/press-releases/news-details/2023/Clarivate-Unveils-Citation-Laureates-2023---Annual-List-of-Researchers-of-Nobel-Class/default.aspx
- Kataoka 团队综述《Polymeric micelles from PEG–poly(amino acid) block copolymer for drug and gene delivery》，J. R. Soc. Interface（2009，rsif.2008.0547.focus；Yokoyama 1991 C-26 七倍富集、24h 血药四分之一、NK911 II 期）：https://royalsocietypublishing.org/doi/10.1098/rsif.2008.0547.focus
- Science Translational Medicine 2011（Nishiyama–Kataoka 亚细胞靶向；文内著录 Kataoka–Inoue 1990 Cancer Res. 50:1693、Kataoka–Kwon–Yokoyama–Okano–Sakurai 1993 JCR 24:119）：https://www.science.org/doi/10.1126/scitranslmed.3001385
- Kataoka 人物履历与奖项（Elsevier 会议页；2004 Clemson、2006 CRS Founder's Award、2009 NIMS、2012 Humboldt/Leo Esaki、2023 Clarivate、NAE 外籍院士）：https://www.elsevier.cn/events/conferences/people/kazunori/
- NTU 人物页（600+ 论文、600+ 授权专利、五项初创、奖项清单）：https://www.ntu.edu.sg/mse/news-events/events/detail/2025/09/22/default-calendar/mse-seminar-prof-kazunori-kataoka-22Sep2025
- EPR 效应原始著录（松村保広页，Matsumura & Maeda 1986 Cancer Res. 46:6387–6392）：https://www.ncc.go.jp/jp/ri/department/immune_medicine/member/20201001181756.html
- EPR 发现 35 周年综述（PubMed 33810037，人肿瘤 EPR 异质性与动物模型外推局限）：https://pubmed.ncbi.nlm.nih.gov/33810037/
- 诺贝尔基金会化学奖名录（核对已获奖、避免重复）：https://www.nobelprize.org/prizes/chemistry/

## 六、仓库结构 / Repository Structure

```
doubao-nobel-polymeric-micelle-nanomedicine-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 与中文章节逐条对齐的英文摘要
├── Topic.lean        # Lean 4 开放命题占位 stub（namespace NobelDaily，sorry 未证）
├── lakefile.toml     # Lean 项目配置（lean_lib NobelDaily）
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json、/.lakebuild
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 七、许可 / License

本仓库内容以 **Apache-2.0** 许可提供，仅作公开信息整理与诺奖轨道研究记录使用。

---

### 诚实边界 / Honesty Note

「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
