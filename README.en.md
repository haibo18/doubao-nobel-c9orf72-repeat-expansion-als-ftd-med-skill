# The C9orf72 GGGGCC Hexanucleotide Repeat Expansion: the Most Common Shared Genetic Cause of ALS and FTD

- Date / 日期: 2026-12-10 23:07 (Asia/Shanghai)
- Field / 学科: Physiology or Medicine (neurogenetics / neurodegeneration / ALS–FTD spectrum)
- Status / 状态: Open — Open neurogenetics topic with a formalizable open-problem stub / 神经遗传学开放议题，含可形式化的开放命题占位

## Background

Amyotrophic lateral sclerosis (ALS, "Lou Gehrig's disease") is a fatal disease of progressive motor-neuron degeneration; frontotemporal dementia (FTD) is the second leading cause of early-onset dementia, characterized by frontal/temporal atrophy and deficits in executive function, personality and language. Long treated as two largely separate disorders, they are increasingly recognized as one neurodegenerative spectrum: many patients show a combined ALS–FTD phenotype, and both carry TDP-43-positive inclusions in the central nervous system.

**Linkage and interval narrowing.** A shared risk locus was first mapped to chromosome arm 9p21 in 2006 through linkage analysis of large families in which ALS and FTD appeared together. Bryan Traynor (National Institute on Aging, NIA/NIH) and colleagues then published a Finnish ALS genome-wide association study (GWAS) in 2010, narrowing the candidate region from about 7.7 Mb to only about 232 kb; Traynor had previously identified a 9p21-linked ALS–FTD phenotype in a UK and a Dutch kindred.

**Milestone: two concurrent Neuron papers in 2011.** On 20 October 2011 two independent groups published in the same issue of *Neuron*, each pinpointing the same causal mutation:
- Renton et al. (corresponding Bryan Traynor, NIA) flow-sorted chromosome-9 DNA and performed next-generation deep sequencing, discovering a large GGGGCC hexanucleotide repeat expansion in the noncoding first intron of C9orf72; in the Finnish population it segregates perfectly with disease, underlying 46.0% of familial ALS and 21.1% of sporadic ALS, and together with the D90A SOD1 mutation explaining 87% of Finnish familial ALS; it is also present in about one-third of outbred European familial ALS, making it the most common genetic cause identified to date for these fatal neurodegenerative diseases.
- DeJesus-Hernandez et al. (corresponding Rosa Rademakers, Mayo Clinic Florida) sequenced the large autosomal-dominant VSM-20 ALS–FTD kindred and independently found the same repeat; in their series it accounted for 11.7% of familial FTD and 23.5% of familial ALS, and RNA fluorescence in situ hybridization (FISH) showed nuclear RNA foci in the frontal cortex and spinal cord of carriers.

**Mutation features and molecular mechanisms.** Unaffected individuals carry few repeats (fewer than about 20–23), whereas carriers expand to hundreds to thousands of copies, located in C9orf72 intron 1 about 63 bp centromeric to the long-transcript first exon. Proposed mechanisms include: (1) haploinsufficiency — the expansion loses an alternatively spliced transcript and lowers C9orf72 protein; (2) toxic RNA foci — the repeat transcripts aggregate in the nucleus and sequester RNA-binding proteins; (3) RAN translation (repeat-associated non-ATG translation) producing GA, GP, GR, PA and PR dipeptide repeats (DPRs) that form inclusions; and (4) synergy with TDP-43 pathology. The discovery placed ALS and FTD firmly on a shared molecular disease spectrum.

**Applications and translation.**
- **Genetic testing and counselling:** the mutation provides a testable genetic marker for affected families and a standard item in ALS/FTD clinical genetic counselling and family screening.
- **Therapeutic targets:** antisense oligonucleotides (ASOs), small interfering RNA and gene-silencing approaches that lower the repeat RNA or toxic products have reached at least two clinical trials.
- **Research paradigm:** the "noncoding repeat — RNA foci — RAN translation" framework informs other repeat-expansion diseases (Huntington disease, myotonic dystrophy, spinocerebellar ataxias).

**Honors and Nobel status.** Rosa Rademakers (VIB / University of Antwerp, formerly Mayo Clinic Jacksonville) and Bryan Traynor (NIA/NIH) shared the **2026 Breakthrough Prize in Life Sciences (announced 18 April 2026)** "for the discovery of the most common genetic cause of ALS and frontotemporal dementia." The ALS/FTD neurogenetics field itself has not yet received a Nobel Prize in Physiology or Medicine; this repository is a selection snapshot based on public visibility and influence, not a prize prediction.

## Open Question

Open question (placeholder, not proved): does the noncoding GGGGCC hexanucleotide repeat expansion in C9orf72 intron 1, on the shared 9p21 founder haplotype, segregate with ALS and FTD as the single most common monogenic cause identified to date; and how do reduced C9orf72 dosage, nuclear RNA foci, RAN-translated dipeptide-repeat proteins and TDP-43 aggregation jointly produce this shared ALS–FTD spectrum.

Note: the `Topic.lean` in this repository is a placeholder stub kept only to align with the series layout; `candidateStatement` is `True`, and `sorry` marks "no proof attempted", not a completed or forthcoming genetic/mathematical proof. The neurogenetic proposition above is not formally developed here and is not compiled or verified in the cloud.

## Expected Contribution

- Document the history from the 2006 9p21 linkage and the 2010 Finnish GWAS interval narrowing to the two concurrent 2011 Neuron papers (Renton/Traynor and DeJesus-Hernandez/Rademakers) independently identifying the C9orf72 repeat expansion, providing a traceable fact base for candidate assessment.
- Record the mutation location (intron-1 noncoding GGGGCC), repeat-length threshold, the Finnish/European familial and sporadic percentages, and the four mechanisms (haploinsufficiency, RNA foci, RAN DPRs, TDP-43) as a structured reference for comparing neurodegenerative genetics.
- Present the translation chain from genetic counselling to ASO/RNAi clinical trials and the role of the discovery in establishing the ALS–FTD spectrum concept.

## Limitations and Risks

- The Nobel Prize in Physiology or Medicine favors reproducible foundational mechanistic breakthroughs; C9orf72 is an important genetic-cause finding whose "laureate narrative" may be grouped with other ALS/FTD genes (e.g., SOD1 discovered in 1993) or neurodegeneration models. This repository does not predict attribution and does not equate clinical prominence with a prize expectation.
- This topic is a fact survey and selection snapshot; it does not provide genetic-test interpretation criteria, ASO sequences or dosing regimens. Accurate repeat-length measurement (long-read sequencing / repeat-primed PCR) and clinical-variant interpretation remain developing.
- Exact years, volumes and cohort percentages are taken from the primary literature and official award pages; ratios differ strongly between the Finnish founder haplotype and outbred European cohorts and must not be extrapolated to a single global figure.
- Honesty boundary: "potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.

## References

1. Breakthrough Prize 2026 official laureate page (Rosa Rademakers & Bryan Traynor, "For the discovery of the most common genetic cause of ALS and frontotemporal dementia"): https://breakthroughprize.org/laureates-2026/4
2. Breakthrough Prize Announces 2026 Laureates (News/98, Rademakers/Traynor section): https://breakthroughprize.org/News/98
3. The Twelfth Breakthrough Prize Ceremony (News/99, Rademakers/Traynor and the Soto Albrecht address): https://breakthroughprize.org/News/99
4. NIH Intramural Research Program — Bryan J. Traynor, M.D., Ph.D. profile (2026 Breakthrough Prize, 2013 Sheila Essey Award, 2016 Potamkin Prize; VCP/MATR3/CHCHD10/KIF5A genes): https://irp.nih.gov/pi/bryan-traynor
5. Nature Reviews Neurology 2011;7(11) (nrneurol.2011.162): report on the two concurrent Neuron papers linking ALS and FTD through the C9ORF72 GGGGCC repeat expansion: https://www.nature.com/articles/nrneurol.2011.162
6. Renton A.E. et al. 2011, Neuron 70(2):257–268, "A Hexanucleotide Repeat Expansion in C9ORF72 Is the Cause of Chromosome 9p21-Linked ALS-FTD" (NIA/Traynor; Finnish 46.0% familial, 21.1% sporadic ALS): https://eichlerlab.gs.washington.edu/eichler/pdfs/Renton_Cell_2011.pdf
7. DeJesus-Hernandez M. et al. 2011, Neuron 70(2):249–256, "Expanded GGGGCC Hexanucleotide Repeat in Noncoding Region of C9ORF72 Causes Chromosome 9p-Linked FTD and ALS" (Mayo/Rademakers; 11.7% familial FTD, 23.5% familial ALS, RNA foci).
8. The Scientist 2026-04-19, "2026 Breakthrough Prize Recognizes the Shared Genetic Cause of ALS and FTD": https://www.the-scientist.com/2026-breakthrough-prize-recognizes-the-shared-genetic-cause-of-als-and-ftd-74375
9. University College Dublin 2026-04-23 alumni announcement (Bryan Traynor biography and award): http://www.ucd.ie/medicine/news/2026/drbryantraynor2026breakthroughprizeinlifesciences/
10. NobelPrize.org full Physiology-or-Medicine prize list (avoidance check: 2016 autophagy, 2018 immune checkpoint, 2023 mRNA, 2020 gene editing, etc.): https://www.nobelprize.org/prizes/lists/all-prizes-in-physiology-or-medicine/

## Repository Structure

```
doubao-nobel-c9orf72-repeat-expansion-als-ftd-med-skill/
├── README.md        # Chinese summary (this file's counterpart)
├── README.en.md     # English summary, aligned section by section
├── Topic.lean      # Lean 4 open-problem placeholder stub (namespace NobelDaily, sorry, unproved)
├── lakefile.toml   # Lake build config; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain  # leanprover/lean4:v4.37.0-rc1
├── .gitignore      # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md    # 0.1.0 initial entry (bilingual)
```

## License

This repository is licensed under Apache-2.0. The factual survey in the README serves selection and popular-science reference; when citing, defer to the official journal and award pages.
