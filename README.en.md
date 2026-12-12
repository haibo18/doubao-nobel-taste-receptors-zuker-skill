# Mammalian Taste Receptors and Five-Basic-Taste Coding: The Zuker–Ryba T1R/T2R System

> **Date:** 2026-12-12 20:15 (Asia/Shanghai)
> **Field:** Physiology or Medicine (Sensory Neuroscience / Chemoreception)
> **Status:** Open — formal statement, NOT proved (open conjecture, formal placeholder only, proof not completed)
> **Repo:** `haibo18/doubao-nobel-taste-receptors-zuker-skill`

## 1. Background

Taste was among the last basic senses of mammals to be elucidated. For a long time it was unclear how taste-receptor cells on the tongue encode the five basic qualities — sweet, salty, sour, bitter, umami — into neural signals. From the late 1990s, the Chilean-born molecular geneticist and neuroscientist **Charles S. Zuker** and the NIDCR/NIH geneticist **Nicholas J. P. Ryba** worked together over many years. Through differential screening of taste-bud cDNA libraries and data mining of the draft human genome, they identified and characterized the G-protein-coupled receptors (GPCRs) and dedicated taste-receptor cells that mediate the five basic tastes, establishing the coding paradigm that one cell encodes one quality and is hardwired to innate attraction or aversion.

Milestone papers:

- **Hoon, Adler, Lindemeier, Battey, Ryba, Zuker**, “Putative mammalian taste receptors: a class of taste-specific GPCRs with distinct topographic selectivity,” *Cell* 96: 541–551 (1999): differential screening of cDNA libraries from taste cells versus non-taste lingual tissue identified two taste-specific class-C GPCRs, initially TR1/TR2 (later named T1R1/T1R2).
- **Adler, Hoon, Mueller, Chandrashekar, Ryba, Zuker**, “A Novel Family of Mammalian Taste Receptors,” *Cell* 100: 693–702 (2000): using the 5p15 locus linked to PROP (6-n-propyl-2-thiouracil) tasting, mined from the draft human genome the first bitter receptor T2R-1 and expanded the whole **T2R (Tas2R) bitter-receptor family** (about 36 functional genes in mouse, about 25 in human), all selectively expressed in taste-receptor cells and co-expressed with gustducin.
- **Nelson, Hoon, Chandrashekar, Zhang, Ryba, Zuker**, “Mammalian sweet taste receptors,” *Cell* 106: 381–390 (2001): established the **T1R2+T1R3 heterodimer as the sweet receptor** (responsive to natural sugars and artificial sweeteners) and the **T1R1+T1R3 heterodimer as the umami (glutamate) receptor**; T1R3 corresponds to the mouse sac (saccharin-preference) locus.
- **Tan, Sisti, Jin, …, Ryba, Zuker**, “High salt recruits aversive taste pathways,” *Nature* 494: 472–475 (2013): extreme saltiness is not encoded by a dedicated salty channel but recruits the aversive sour/bitter pathways.
- In 2003 the Zuker–Ryba group used a RASSL (designed receptor) expressed in sweet/bitter cells of behaving mice to rewrite attraction/aversion to an otherwise tasteless ligand, demonstrating the hardwiring between receptor cell and innate behavior; in 2025 the Zuker group solved the structure of the human sweet receptor (TAS1R2/TAS1R3), providing a structural basis for rational sweet-modulator design and sugar/calorie reduction.

**People and institutions:**
- Charles S. Zuker, born 1957 in Arica, Chile; B.Sc. biology, Universidad Católica de Valparaíso (1973–1977), Ph.D. MIT (1977–1983, adviser Harvey Lodish), postdoc UC Berkeley (1983–1986, with Gerald Rubin); faculty at UC San Diego (1987–2009, HHMI Investigator from 1989, Kinsella Chair in Neurobiology), and since 2009 Professor of Biochemistry and Molecular Biophysics and of Neuroscience at Columbia University, Principal Investigator at the Zuckerman Institute; HHMI Investigator since 1989; Janelia Senior Fellow 2009–2017. Honors (non-Nobel): **2026 Wolf Prize in Medicine** (citation: “For revolutionizing our understanding of taste, the last of our senses to be elucidated”); elected NAS (2004), NAM (2006), American Academy of Arts and Sciences (2001), AAAS Fellow (2014), ARVO Cogan Award (1999).
- Nicholas J. P. Ryba, NIDCR/NIH geneticist, long-time collaborator with Zuker on receptor identification and the coding paradigm.

**Prior theory and boundary:** Distinguish from the **2004 Nobel Prize in Physiology or Medicine for olfactory receptors** (Richard Axel, Linda Buck; olfactory GPCRs and glomerular map): this topic concerns the lingual T1R/T2R system. Matsunami–Montmayeur–Buck (2000, *Nature*) independently reported the T2R family in parallel; it is a same-generation competing discovery, and core attribution rests on the Zuker–Ryba *Cell* series. Distinguish from the **2021 temperature and touch receptors** (Julius TRPV1, Patapoutian PIEZO channels): those are cutaneous thermal/mechanical senses, not taste. The sour receptor Otop1 and the low-salt salty sense mediated by the epithelial sodium channel ENaC were led by other labs and are not merged here. The taste-receptor direction has not yet received the Nobel Prize in Physiology or Medicine.

## 2. Open Problem

- A quantitative model of one-cell-one-quality coding: how to formalize the cell–neural correspondence in which each taste-receptor cell expresses and transmits exactly one quality and its output is hardwired to an attraction or aversion circuit?
- Receptor combinatorial tuning and ligand recognition: how to predict quantitatively the receptor–ligand binding profile and thresholds for the broad sweet/umami tuning of T1R heterodimers and the multi-ligand cross-recognition of the T2R family?
- Hardwiring from receptor cell to innate behavior: how to model rigorously the causal mapping among receptor type, central projection and innate approach/avoidance?
- How do later findings — high salt recruiting aversive pathways, and the gut–brain axis separating sugar/fat “wanting” from lingual “liking” — fit into a unified coding framework?

> Note: the `Topic.lean` in this repository provides only a placeholder stub (`def candidateStatement : Prop := True`; `theorem candidate : candidateStatement := by sorry`); it does not fully formalize the above problems into provable theorems.

## 3. Expected Contribution

- Provide a traceable factual skeleton for the taste-receptor literature: Hoon–Adler–Ryba–Zuker 1999 *Cell* 96:541-551, Adler–Hoon–Mueller–Chandrashekar–Ryba–Zuker 2000 *Cell* 100:693-702, Nelson–Hoon–Chandrashekar–Ryba–Zuker 2001 *Cell* 106:381-390, Tan 2013 *Nature* 494:472-475, together with biography and non-Nobel recognition (2026 Wolf Prize, NAS/NAM/AAAS).
- Draw the boundary from the already-covered olfactory receptors (awarded 2004), the 2021 temperature/touch PIEZO/TRPV work, and the sour Otop1 / salty ENaC systems, focusing on T1R/T2R sweet–umami–bitter coding and the single-cell hardwiring paradigm.
- Leave a placeholder for later formalization of taste-receptor expression, single-cell tuning and behavioral hardwiring as Lean 4 propositions.

## 4. Limitations and Risks

- “Candidate” is a public-heat/influence topic judgment and **is not a prize prediction**, nor original research; the taste-receptor direction has not yet received the Nobel Prize in Physiology or Medicine.
- Of the five qualities, sour (Otop1) and low-salt salty (ENaC) were led by other teams; this topic centers on Zuker–Ryba T1R/T2R sweet–umami–bitter and single-cell coding and does not replace the full biology of taste.
- The T2R family has parallel discoveries across labs (including the Buck group 2000 *Nature*); attribution and weight of contribution carry historical narrative variation, and the full mechanisms of high salt, sour and salty remain debated.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` is not a completed proof.

## 5. References

1. Hoon, M. A., Adler, E., Lindemeier, J., Battey, J. F., Ryba, N. J. P., Zuker, C. S., “Putative mammalian taste receptors: a class of taste-specific GPCRs with distinct topographic selectivity,” *Cell* 96: 541–551, 1999 (T1R1/T1R2 identification).
2. Adler, E., Hoon, M. A., Mueller, K. L., Chandrashekar, J., Ryba, N. J. P., Zuker, C. S., “A Novel Family of Mammalian Taste Receptors,” *Cell* 100: 693–702, 2000 (T2R bitter-receptor family).
3. Nelson, G., Hoon, M. A., Chandrashekar, J., Zhang, Y., Ryba, N. J. P., Zuker, C. S., “Mammalian sweet taste receptors,” *Cell* 106: 381–390, 2001 (T1R2+T1R3 sweet, T1R1+T1R3 umami).
4. Columbia Zuckerman Institute, Charles S. Zuker faculty page (biography, honors, research overview, incl. the 2026 Wolf Prize entry): https://zuckermaninstitute.columbia.edu/charles-s-zuker-phd
5. Columbia Zuckerman Institute, “Wolf Prize in Medicine Goes to Neuroscientist Charles Zuker” (2026-10-01; citation, five basic tastes, gut–brain overview): https://zuckermaninstitute.columbia.edu/wolf-prize-medicine-goes-neuroscientist-charles-zuker
6. Columbia Zuckerman Institute, “From The Tongue To The Brain” (1999 T1R1/T1R2, 2000 T2R, 2001 T1R3 history and single-cell coding): https://zuckermaninstitute.columbia.edu/tongue-brain
7. Charles S. Zuker official CV (publications and appointments, incl. the *Cell* page ranges above): https://zukerlab.squarespace.com/s/Charles-Zuker-CV-a8dc.pdf
8. HHMI News, “Scientists Unveil the Structure of the Receptor Responsible for How We Taste Sweetness” (2025-05-07; human sweet receptor TAS1R2/TAS1R3 structure and sugar-reduction application): https://www.hhmi.org/news/scientists-unveil-structure-receptor-responsible-how-we-taste-sweetness

## 6. Repository Structure

```
doubao-nobel-taste-receptors-zuker-skill/
├── README.md          # Chinese abstract (this file’s Chinese counterpart)
├── README.en.md      # Section-aligned English abstract (this file)
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry placeholder)
├── lakefile.toml     # Lake config, lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # Ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

This repository is released under the **Apache-2.0** license; `sorry` in `Topic.lean` is an open-goal placeholder and does not represent a completed proof or original research.
