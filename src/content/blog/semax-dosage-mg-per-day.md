---
title: "Semax Dosage: Why mg-per-Day Tables Do Not Transfer"
slug: "semax-dosage-mg-per-day"
description: "Why Semax mg-per-day tables do not transfer to human use or laboratory experiments, and how to verify free-acid identity, methionine oxidation, purity, and net peptide content."
author: "POC Tech Team"
updated: "2026-12-18"
---

Semax mg-per-day searches usually lead to preclinical neuroscience papers or supplier pages that turn those papers into human-use tables. Neither source produces a transferable mg-per-day number for a laboratory reagent. Semax is a seven-residue synthetic analogue of the ACTH(4-7) core, Met-Glu-His-Phe-Pro-Gly-Pro, with a free-acid C-terminus in the catalog material and an average mass near 813.9 Da (PubChem CID 9811102). Its N-terminal methionine oxidizes readily, adding about 16 Da and creating a modified species that a simple purity area can miss.

This page explains why mg-per-day tables do not transfer from preclinical work to human use or to a laboratory experiment, what a buyer should verify instead, and how methionine oxidation changes the arithmetic behind a purity claim. No human dosing, schedule, cycle length, or administration instruction is provided. Semax research material is for laboratory research use only and is not for human or veterinary use.

## Why a mg-per-Day Number Cannot Answer the Research Question

A milligram-per-day figure is a scheduled exposure claim. It assumes a species, a route, a formulation, a frequency, and an endpoint. Take away those conditions and the number stops describing an experiment. A research vial does not carry those conditions. It carries a fill mass and, if the supplier documents it well, an identity and a net content.

The preclinical literature on Semax is useful, but it is structured around model systems. Shadrina and colleagues (2001) reported rapid induction of neurotrophin mRNAs in rat glial cell cultures. Dolotov and colleagues (2006) examined Semax and BDNF/TrkB expression in the rat hippocampus. Filippenkov and colleagues (2020) examined transcriptome changes after cerebral ischemia-reperfusion in rats. These are literature-based findings about neurotrophic signalling and ischemia models. They identify biological questions that a laboratory can test. They do not establish a human milligram amount, a human schedule, or an administration protocol for a research chemical.

No conversion factor fixes that gap. Animal models differ from humans in absorption, distribution, metabolism, clearance, blood-brain barrier transport, receptor context, and disease state. A supplier page that turns one paper into a human mg-per-day figure has removed the variables that made the paper interpretable.

For a laboratory experiment, the relevant quantity is not a daily amount. It is the concentration of Semax in the assay, the vehicle, the exposure time, the cell or tissue model, and the measured endpoint. Those variables belong in the methods section of the study. They are selected for the question being asked and validated with pilot work.

## What "mg per Day" Confuses: Fill Mass, Peptide Content, and Assay Concentration

Three quantities get collapsed into the word dosage.

Fill mass is the total powder in the container, including water, counter-ion, residual solvents, and peptide-related impurities.

Net peptide content is the mass of the intended sequence after water, counter-ion, and impurities are excluded; it depends on the analytical methods and purity definition. A certificate that reports 98% by HPLC area and omits water and counter-ion content does not tell a laboratory how many milligrams of peptide the vial contains. The ICH Q2(R2) framework gives a common structure for validating those methods; it does not convert a research reagent into a medicine.

Assay concentration is how much peptide is in the well, what vehicle carries it, and how long the cells are exposed. Micromolar or nanomolar assay concentrations are not human daily amounts.

Terminal chemistry adds another layer. Semax in the catalog is the free-acid form, ending in Pro-OH. The related N-acetyl Semax amidate has an acetyl group on the N-terminus and an amide at the C-terminus. Chemical calculation: replacing the C-terminal hydroxyl with an amide changes the mass by about −0.98 Da, and adding the N-terminal acetyl group adds about 42.04 Da, for a net difference of about 41.05 Da. The product page rounds that to about 41 Da. The two molecules should not be substituted without checking which form a study used and which form the certificate describes.

## What a Laboratory Buyer Should Verify

A buyer cannot verify a human mg-per-day amount from a research vial. A buyer can verify whether the vial contains the intended seven-residue peptide in a quantified amount. For Semax, five fields carry most of the weight.

**1. Sequence and terminal form.** Confirm Met-Glu-His-Phe-Pro-Gly-Pro and confirm that the C-terminus is the free acid, not an amide. Ask for an intact mass with an isotope envelope and, where sequence identity is in question, MS/MS coverage. A single rounded molecular weight copied onto a certificate does not prove the sequence or the terminal chemistry. The matching [Semax catalog listing](/catalog/semax/) describes the research material, but the lot-specific spectrum is the evidence.

**2. Methionine oxidation.** Semax has one methionine, at the N-terminus. Oxidation to methionine sulfoxide adds one oxygen atom. The exact mass change is 15.9949 Da, commonly rounded to 16 Da; the average-mass change is about 15.999 Da. The batch record should report the oxidation result and show the deconvoluted mass spectrum or a chromatographic method that resolves the sulfoxide. A certificate that reports only a purity percentage does not answer this question.

**3. Purity with a method.** Ask for the column, mobile phase, gradient, wavelength, integration rules, and the impurity table. Reversed-phase HPLC at 214 nm is common for peptides because the peptide bond absorbs there, but the method must resolve the parent from deletion sequences, oxidised forms, and other related substances. A purity figure without a method and a chromatogram is a number without a basis.

**4. Water, counter-ion, and net content.** Reconcile the fill mass with water by Karl Fischer, counter-ion or residual salts, and a peptide content assay. For cell work, endotoxin and sterility data may also matter, depending on the assay. Those attributes answer separate questions from purity; a clean chromatogram does not establish that a preparation is sterile or free of endotoxin.

**5. Batch linkage and storage.** The lot number on the certificate must match the lot number on the vial. Store the lyophilized powder under the supplier's stated conditions, protected from light and moisture. Allow the vial to equilibrate before opening so condensation does not introduce water. Solution age and handling belong in the experimental record because oxidation can continue after reconstitution.

These checks cannot produce a human mg-per-day figure. They can prevent a laboratory from treating an oxidised, misidentified, or under-quantified lot as if it were the peptide named in the study.

This is a desk calculation from stated assumptions. It is not a measurement, a clinical finding, or dosing advice.

## Desk Simulation: Methionine Oxidation and the Limits of a Purity Area

### Assumptions

All values below are author assumptions for arithmetic only. The model describes a hypothetical Semax lot in the free-acid form. The average molecular mass is taken as 813.94 Da, rounded from the same formula for which PubChem lists 813.9. One methionine at the N-terminus is assumed, and its oxidation is treated as addition of one oxygen atom. The exact oxygen mass is 15.994915 Da; the average oxygen mass used for average molecular weight is 15.9994 Da.

The hypothetical HPLC report lists a 98.0% main peak and 2.0% other impurity area. The model assumes that oxidised Semax co-elutes with the main peak and makes up 4.0% of the combined main-peak area, with an equal response per mole at the detection wavelength. That co-elution share is an illustrative condition, not a prediction for every method. Water, counter-ion, and non-chromophoric material are outside the area calculation because they do not contribute to the peptide peak area.

### Parameters

| Parameter | Hypothetical value | Basis |
| --- | ---: | --- |
| Semax free-acid average mass | 813.94 Da | Technical average mass; PubChem lists 813.9 |
| Methionine residues | 1 | Sequence Met-Glu-His-Phe-Pro-Gly-Pro |
| Oxygen addition, exact mass | +15.994915 Da | Calculation |
| Oxygen addition, average mass | +15.9994 Da | Calculation |
| Reported HPLC main peak | 98.0% area | Author assumption |
| Oxidised share of main peak | 4.0% | Author assumption |
| Other impurity peaks | 2.0% area | Author assumption |

### Calculation

Average oxidised mass: `813.94 + 15.9994 = 829.9394 Da`, rounded to 829.94 Da. The relative mass increase is `15.9994 ÷ 813.94 = 0.01966`, or 1.97%.

On the singly protonated average-mass scale, the parent appears near m/z 814.95 and the oxidised form near m/z 830.95, a difference of about 16 Th. On an exact-mass instrument, the expected shift is 15.9949 Da for a single oxygen addition.

For the chromatographic area, the reported 98.0% main peak is decomposed as follows. If 4.0% of that peak is oxidised: oxidised fraction of total area = `98.0% × 0.040 = 3.92%`; unoxidised parent fraction = `98.0% × 0.960 = 94.08%`; other impurities = 2.00%. The sum is `94.08% + 3.92% + 2.00% = 100.00%`.

Within the combined main peak, the parent-to-oxidised ratio is `96:4 = 24:1`, or one oxidised molecule for every 24 parent molecules under equal response. If the 4.0% share is molar, the corresponding mass fraction of oxidised peptide within that peak is `(0.040 × 829.94) ÷ [(0.960 × 813.94) + (0.040 × 829.94)] = 4.08%`. The small difference between 4.0% molar and 4.08% mass comes from the added oxygen.

### Result

Under the stated assumptions, a certificate reporting "98.0% purity" can describe a lot in which 94.08% of the integrated area is unoxidised parent, 3.92% is oxidised Semax, and 2.00% is other impurity. The oxidised material is counted inside the main peak rather than reported as a separate impurity. The result is a 24:1 parent-to-oxidised ratio inside that peak, not a 98:1 ratio.

The mass shift explains why a spectrum can expose what the area table hides. Adding one oxygen moves the average mass from 813.94 to 829.94 Da and shifts the singly protonated average m/z from about 814.95 to 830.95. A certificate that reports only a rounded molecular weight and a single purity number leaves the reader unable to tell whether the 98.0% peak is one species or a co-eluting mixture.

### Sensitivity

The table holds the reported main peak at 98.0% and the other impurities at 2.0%, then varies the oxidised share inside the main peak.

| Oxidised share of main peak | Parent fraction | Oxidised fraction | Other impurities |
| ---: | ---: | ---: | ---: |
| 1.0% | 97.02% | 0.98% | 2.00% |
| 4.0% | 94.08% | 3.92% | 2.00% |
| 8.0% | 90.16% | 7.84% | 2.00% |
| 12.0% | 86.24% | 11.76% | 2.00% |

The reported peak value matters as well. At a fixed 4.0% oxidised share, a 96.0% main peak yields 92.16% parent, 3.84% oxidised, and 4.00% other impurities. A 99.0% main peak yields 95.04% parent, 3.96% oxidised, and 1.00% other impurities. A higher purity number does not by itself reduce the oxidised share; the oxidation result has to be reported.

### Limits

This is a hypothetical calculation, not a measurement of a real lot. Co-elution depends on the column, mobile phase, gradient, pH, temperature, and detector wavelength; some methods resolve methionine sulfoxide from the parent. If a method resolves the two forms and reports each peak separately, the 98.0% main peak is more informative, but the certificate still needs to show the chromatogram and the oxidation field. Area percentage is not automatically mass percentage or mole percentage, and UV response factors can differ. Water, counter-ion, and residual solvents are outside the area calculation. A +16 Da shift is consistent with oxidation of the single methionine, but definitive assignment requires the spectrum, the method, and ideally a reference standard. None of this establishes a human dose or a treatment schedule.

## The Author's Take

**Position.** For Semax, I would ask for the methionine oxidation result and the deconvoluted spectrum before treating a 98% area figure as a measure of the unoxidised heptapeptide. I would treat the free-acid versus amidated identity as a separate check.

**Reasoning.** The single N-terminal methionine is a defined chemical liability. A 16 Da mass shift is easy to see with mass spectrometry and easy to hide inside a chromatographic main peak if the method does not resolve the sulfoxide. The simulation shows how a 98.0% area can correspond to 94.08% unoxidised parent under one plausible co-elution assumption. The preclinical literature makes Semax worth studying; it does not create a human mg-per-day schedule.

**Disclosure.** POC Tech Team writes for Peptides of China, which sells Semax research material. The oxidation share, peak areas, and masses above are author assumptions and calculations, not tests of a catalog lot. This is an analytical and sourcing judgement, not medical advice. Semax is supplied for laboratory research only and is not for human or veterinary use.

## Sources

- National Center for Biotechnology Information. PubChem Compound Summary for CID 9811102, Semax. [https://pubchem.ncbi.nlm.nih.gov/compound/9811102](https://pubchem.ncbi.nlm.nih.gov/compound/9811102)
- Shadrina MI, et al. Rapid induction of neurotrophin mRNAs in rat glial cell cultures by Semax, an adrenocorticotropic hormone analog. *Neuroscience Letters*. 2001. [https://pubmed.ncbi.nlm.nih.gov/11457573/](https://pubmed.ncbi.nlm.nih.gov/11457573/)
- Dolotov OV, et al. Semax, an analog of ACTH(4-10) with cognitive effects, regulates BDNF and trkB expression in the rat hippocampus. *Brain Research*. 2006. [https://pubmed.ncbi.nlm.nih.gov/16996037/](https://pubmed.ncbi.nlm.nih.gov/16996037/)
- Filippenkov IB, et al. Novel insights into the protective properties of ACTH(4-7)PGP (Semax) peptide at the transcriptome level following cerebral ischaemia-reperfusion in rats. *Genes*. 2020. [https://pubmed.ncbi.nlm.nih.gov/32580520/](https://pubmed.ncbi.nlm.nih.gov/32580520/)
- International Council for Harmonisation. ICH Q2(R2) Validation of Analytical Procedures. [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines)

## Research Material

The matching catalog entry is [Semax research material](/catalog/semax/). For adjacent reading, see [Semax versus N-acetyl Semax amidate](/blog/semax-vs-n-acetyl-semax-amidate-what-the-evidence-shows/) and [HPLC versus LC-MS for peptides](/blog/hplc-vs-lc-ms-peptides/).

For laboratory research use only. Not for human or veterinary use.
