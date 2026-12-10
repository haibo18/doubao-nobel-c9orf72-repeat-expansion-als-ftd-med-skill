# Changelog / 变更记录

## 0.1.0 — 2026-12-10 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：C9orf72 基因第 1 内含子 GGGGCC 六核苷酸重复扩增——肌萎缩侧索硬化（ALS）与额颞叶痴呆（FTD）最常见的共同遗传病因（Rademakers / Traynor，2011 两篇同期 Neuron；2026 年生命科学突破奖）（Physiology or Medicine，生理学或医学，神经遗传学 / 神经退行性疾病 / ALS-FTD 连续谱）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 开放命题占位 stub，namespace NobelDaily；`candidateStatement := True`，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出可追溯来源：Breakthrough Prize 2026 官方获奖者页（Rademakers/Traynor）、NIH IRP Bryan J. Traynor 主页、Nature Reviews Neurology 2011.162 同期两篇报道、Renton et al. 2011 Neuron 原文 PDF、DeJesus-Hernandez et al. 2011 Neuron 摘要、The Scientist 2026-04-19 报道、UCD 2026-04-23 校友公告，以及 NobelPrize.org 生理学或医学奖全列表（避让核对）。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。

### Added (English)

- Initial topic repository: the C9orf72 intron-1 GGGGCC hexanucleotide repeat expansion — the most common shared genetic cause of amyotrophic lateral sclerosis (ALS) and frontotemporal dementia (FTD) (Rademakers / Traynor; two concurrent Neuron papers in 2011; 2026 Breakthrough Prize in Life Sciences) (Physiology or Medicine, neurogenetics / neurodegeneration / ALS-FTD spectrum).
- README.md (Chinese summary) and README.en.md (English summary, aligned section by section).
- Topic.lean: Lean 4 open-problem placeholder stub, namespace NobelDaily; `candidateStatement := True`, the proof target is marked with sorry and there is no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References list traceable sources: the Breakthrough Prize 2026 official laureate page (Rademakers/Traynor), the NIH IRP Bryan J. Traynor profile, the Nature Reviews Neurology 2011.162 report on the two concurrent Neuron papers, the Renton et al. 2011 Neuron PDF, the DeJesus-Hernandez et al. 2011 Neuron abstract, The Scientist 2026-04-19 coverage, the UCD 2026-04-23 alumni announcement, and the NobelPrize.org full Physiology-or-Medicine prize list (avoidance check).

### Notes (English)

- "Potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.
