# Polymeric Micelle Nanomedicine and PEG-Block-Copolymer Active Targeting: Kataoka's Drug-Delivery Chemistry

> **Date:** 2026-12-14 11:08 (Asia/Shanghai)
> **Field:** Chemistry
> **Status:** Open — formal statement, NOT proved
> **Repository:** haibo18/doubao-nobel-polymeric-micelle-nanomedicine-skill

This repository is a **Nobel-track survey archive** for a candidate topic described as 'likely to be considered for a future Nobel Prize.' It records public literature and the development of the field; it reports no original research and makes no prize prediction.

---

## 1. Background

Small-molecule chemotherapeutics (e.g. doxorubicin, DOX; paclitaxel) distribute rapidly in blood, are toxic, and lack selectivity for solid tumors, long limited by a narrow therapeutic window and systemic side effects. The core idea of nanomedicine chemistry is to carry the drug inside a colloidal carrier of about 10–100 nm, using size and surface chemistry to prolong blood circulation, reduce reticuloendothelial (liver/spleen) clearance, and achieve passive accumulation through the leaky tumor vasculature.

The **polymeric micelle** route was systematically developed by Japanese polymer/biomaterials scientist Kazunori Kataoka (born 1950-11-27 in Tokyo; Ph.D. in engineering from the University of Tokyo in 1979 under polymer chemist Teiji Tsuruta; professor at the University of Tokyo from 1998, now Professor Emeritus, and Center Director of the Innovation Center of NanoMedicine, iCONM, Kawasaki). The carrier is an amphiphilic **poly(ethylene glycol) (PEG)–poly(amino acid) (poly(aspartate), PAsp) diblock copolymer**: the hydrophilic PEG block faces outward as an antifouling shell, while the hydrophobic poly(amino acid) block forms the core, self-assembling in water into a core–shell micelle. The hydrophobic core physically loads the hydrophobic drug by hydrophobic/pi–pi interactions, and some drug molecules are covalently conjugated to side chains to stabilize the micelle.

The physical basis of passive targeting is the **EPR effect (enhanced permeability and retention)**, proposed by Yasuhiro Matsumura and Hiroshi Maeda in Cancer Research 46:6387–6392 (1986): solid-tumor vessel walls are defective, so macromolecules and nanoparticles selectively extravasate and remain in the tumor (EPR was discovered by the Maeda group, not by Kataoka; see the boundary note). Kataoka's contribution was to engineer this physical effect into a designable, reproducible PEG-block-copolymer micelle system and advance it toward the clinic.

In 2023, Kataoka shared the Clarivate Citation Laureate in Chemistry with Vladimir P. Torchilin (Northeastern University; long-circulating/PEGylated liposomes and antibody immunoliposome active targeting) and Karen L. Wooley (Texas A&M University; crosslinked-shell polymeric nanoparticles for drug and gene delivery), 'for the development of innovative drug and gene targeting and delivery methods.'

## 2. Open Question

The open question recorded here is:

> Can block-copolymer composition, PEG-shell length, core chemistry, loading fraction and release trigger be mapped quantitatively to blood-circulation half-life, tumor accumulation (EPR), intracellular release and systemic tolerance, so that a PEG-poly(amino acid) micelle delivers a hydrophobic payload selectively and reproducibly to solid tumors and retains stable efficacy in clinically heterogeneous human tumors?

In `Topic.lean`, `candidateStatement` is only a placeholder `True`, and `sorry` marks an open goal; **the proof is not completed**.

## 3. Expected Contribution

- Organize the polymeric-micelle foundation timeline: Kataoka–Inoue 1990 Cancer Research 50:1693–1700 (characterization and anticancer activity of DOX-conjugated PEG-PAsp micelles); Kataoka, Kwon, Yokoyama, Okano, Sakurai 1993 Journal of Controlled Release 24:119–132 ('Block copolymer micelles as vehicles for drug delivery'); the early Yokoyama et al. 1987/1989/1990 series.
- Record clinical translation: the DOX micelle NK911 and paclitaxel micelle NK105 entered Phase II clinical trials in Japan; long-circulation evidence shows about a quarter of the dose still in blood at 24 h (free DOX clears within minutes), and 24 h tumor accumulation in murine colon adenocarcinoma C-26 was 7.4-fold that of free DOX (Yokoyama 1991, EPR-driven).
- Present the co-laureate lines: Torchilin's PEGylated long-circulating liposomes and ligand (antibody) immunoliposome active targeting, and Wooley's crosslinked-shell polymeric nanoparticles for drug/gene delivery; honestly note that the EPR effect was introduced by Matsumura–Maeda 1986.
- Provide traceable background for the nanomedicine-chemistry track, and distinguish this topic from the already-covered LNP ionizable-lipid nucleic-acid delivery, dendrimer branched macromolecules, and SNA DNA colloidal crystals.

## 4. Limitations and Risks

- **'Nobel-worthy' here is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research.** The polymeric-micelle nanomedicine direction has never received the Nobel Prize in Chemistry; nomination is confidential with no public list, and this repository claims no verifiable formal nomination.
- The EPR effect is highly heterogeneous in human clinical tumors (necrosis, vascular abnormality, limited extrapolation from animal models); over recent decades most conventional cytotoxic nanomedicines have not improved overall survival over free drug, and clinical translation remains debated.
- Micelles are relatively unstable in blood, with dissociation and burst-release risk; optimal composition, loading and release are largely empirical, lacking a unified quantitative structure–property prediction framework.
- The three researchers (Kataoka/Torchilin/Wooley) share one group; committee attribution and possible splitting are uncertain, and liposome/nanosphere/micelle routes run in parallel.
- **The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed; `sorry` does not mean a proof has been completed.**

## 5. References

- Clarivate official 'Citation Laureates 2023' announcement (Chemistry group: Kataoka, Torchilin, Wooley; 'innovative drug and gene targeting and delivery methods'): https://ir.clarivate.com/news-events/press-releases/news-details/2023/Clarivate-Unveils-Citation-Laureates-2023---Annual-List-of-Researchers-of-Nobel-Class/default.aspx
- Kataoka group review, 'Polymeric micelles from PEG–poly(amino acid) block copolymer for drug and gene delivery,' J. R. Soc. Interface (2009, rsif.2008.0547.focus; Yokoyama 1991 C-26 sevenfold accumulation, quarter dose in blood at 24 h, NK911 Phase II): https://royalsocietypublishing.org/doi/10.1098/rsif.2008.0547.focus
- Science Translational Medicine 2011 (Nishiyama–Kataoka subcellular targeting; cites Kataoka–Inoue 1990 Cancer Res. 50:1693 and Kataoka–Kwon–Yokoyama–Okano–Sakurai 1993 JCR 24:119): https://www.science.org/doi/10.1126/scitranslmed.3001385
- Kataoka biography and awards (Elsevier conference page; 2004 Clemson, 2006 CRS Founder's Award, 2009 NIMS, 2012 Humboldt/Leo Esaki, 2023 Clarivate, NAE foreign member): https://www.elsevier.cn/events/conferences/people/kazunori/
- NTU profile page (600+ papers, 600+ issued patents, five start-ups, award list): https://www.ntu.edu.sg/mse/news-events/events/detail/2025/09/22/default-calendar/mse-seminar-prof-kazunori-kataoka-22Sep2025
- Original EPR citation (Matsumura–Maeda 1986 Cancer Res. 46:6387–6392, Matsumura profile page): https://www.ncc.go.jp/jp/ri/department/immune_medicine/member/20201001181756.html
- EPR 35th-anniversary review (PubMed 33810037; EPR heterogeneity in human tumors and animal-model extrapolation limits): https://pubmed.ncbi.nlm.nih.gov/33810037/
- Nobel Foundation Chemistry Prize directory (to check awarded prizes and avoid duplication): https://www.nobelprize.org/prizes/chemistry/

## 6. Repository Structure

```
doubao-nobel-polymeric-micelle-nanomedicine-skill/
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, aligned section by section with Chinese
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml     # Lean project config (lean_lib NobelDaily)
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignore /.lake, *.olean, *.ilean, lake-manifest.json, /.lakebuild
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

The content of this repository is provided under the **Apache-2.0** License, for public-information organization and Nobel-track research records only.

---

### Honesty Note

'Nobel-worthy' is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` does not mean a proof has been completed.
