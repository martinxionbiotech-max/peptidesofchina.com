---
title: "CJC-1295 With DAC vs Without DAC: Sourcing Guide"
slug: "dac-vs-no-dac"
description: "How the DAC modification changes CJC-1295 identity, half-life, certificate checks, and batch documentation for research procurement."
author: "POC Tech Team"
updated: "2026-12-02"
---
**CJC-1295 with DAC and CJC-1295 without DAC are not interchangeable catalog variants.** The DAC form carries a maleimidopropionyl linker that binds serum albumin and extends circulating exposure to days; the no-DAC form is the same 29-residue GHRH analog without that linker and is designed for short, pulsatile exposure. The practical sourcing difference is analytical: a DAC batch has to prove both the peptide sequence and the conjugate, while a no-DAC batch has to prove the unconjugated sequence and the absence of linker-related impurities.

That distinction drives everything a buyer should ask for: the mass spectrum, the HPLC method, the counterion data, the batch record, and the storage instructions. This guide works through those documents for research procurement. It does not describe human use or clinical outcomes.

## The Short Answer

Choose the DAC variant when the research question requires sustained exposure over days and the study can tolerate a conjugated molecule with a larger analytical package. Choose the no-DAC variant when the question depends on a short exposure window and a simpler, unconjugated peptide is preferable.

Neither choice is "better" in the abstract. The DAC form is harder to manufacture consistently because conjugation adds a step, a linker, and a second purification; the no-DAC form is easier to make but is often sold under an ambiguous label. The [DAC catalog entry](/catalog/cjc-1295-with-dac/) and the [no-DAC catalog entry](/catalog/cjc-1295-without-dac/) should be read alongside the certificate, because the product name alone does not tell a buyer which structure is in the vial.

## What the DAC Linker Changes

CJC-1295 is a synthetic analog of growth hormone-releasing hormone (GHRH) truncated to the first 29 residues, with substitutions that slow enzymatic breakdown. The "with DAC" version adds a maleimidopropionyl group that reacts with the free cysteine at position 34 of human serum albumin. The resulting conjugate is what circulates for days.

The chemical identity is checkable. PubChem lists CJC-1295 as CID 91971820, molecular formula C165H269N47O46, molecular weight 3,647.2 Da. That mass is the maleimide-functionalized peptide before albumin conjugation; the albumin adduct itself is much larger and is not what a lyophilized vial contains. A certificate that reports only "CJC-1295" and a purity percentage, without stating whether the maleimide is present, leaves the buyer unable to distinguish the two products.

The no-DAC form is the 29-residue backbone without the linker. It is commonly called Mod GRF 1-29 or modified GRF(1-29). The four substitutions in the backbone are intended to reduce cleavage by dipeptidyl peptidase IV and other peptidases, but without albumin binding the peptide clears quickly. Researchers who need a defined pulse rather than a multi-day plateau choose this form for that reason.

## Two Clearance Profiles, Two Research Uses

The pharmacokinetic difference is large and well documented for the DAC form. In a randomized, placebo-controlled study in healthy adults, Teichman and colleagues reported an estimated terminal half-life of 5.8 to 8.1 days for CJC-1295. After a single administration, mean plasma GH rose 2- to 10-fold for six days or more, and mean IGF-I rose 1.5- to 3-fold for 9 to 11 days. After multiple administrations, mean IGF-I stayed above baseline for up to 28 days.

Those numbers are the reason the DAC variant is selected for studies that need a long exposure window. They are also the reason the batch documentation has to be stronger: a molecule that persists for a week gives any impurity or misidentified conjugate a longer window in which to affect a study.

The no-DAC variant has the opposite profile. Its exposure is short, so the research design usually depends on timing rather than on a sustained level. That makes batch-to-batch consistency of the unmodified sequence the central quality question. A small amount of residual linker chemistry in a no-DAC batch is a red flag, because the product should not contain the linker at all.

| Attribute | CJC-1295 with DAC | CJC-1295 without DAC (Mod GRF 1-29) |
|---|---|---|
| Linker | Maleimidopropionyl group | None |
| Reported terminal half-life | 5.8–8.1 days | Short; measured in minutes in published descriptions |
| Exposure pattern | Sustained over days | Pulsatile, timing-dependent |
| Molecular weight | 3,647.2 Da (maleimide-functionalized peptide) | Lower than the DAC form; confirm against the certificate |
| Main identity risk | Missing or hydrolyzed linker; incomplete conjugation | Sequence substitutions; linker contamination |
| Documentation focus | Conjugate identity, free peptide, linker-related impurities | Backbone identity, purity, counterion |

## Identity Testing: Mass Is the First Gate

For either variant, intact mass is the first identity check. Reversed-phase HPLC can show a single clean peak for a peptide that has the wrong sequence, the wrong C-terminal modification, or a missing linker. Mass spectrometry answers a different question: does the measured mass match the theoretical mass of the intended structure?

For a DAC batch, the expected mass is the maleimide-functionalized peptide, not the albumin adduct. A laboratory should deconvolute the spectrum and compare the result with the theoretical mass calculated from the sequence and linker. A common research-grade criterion is a measured mass within 10 ppm of theory for high-resolution data, or within about 1 Da for lower-resolution instruments. The certificate should state the method and the observed value, not just "mass confirmed."

For a no-DAC batch, the same logic applies with a different theoretical mass. The certificate should identify the sequence, the C-terminal amide, and any substitutions. If the supplier cannot state the theoretical mass, the buyer cannot evaluate the measurement.

The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) walks through the calculation, and the [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains why the two methods answer different questions. Neither method alone proves identity; the pair does.

## Purity and Counterion Checks

Purity by RP-HPLC is reported as percent area at a stated wavelength, usually 214 nm for the peptide bond. A research-grade release specification often sets a minimum of 95% area, with 98% available at a higher price. The number is meaningless without the method: column chemistry, gradient, flow rate, wavelength, sample load, and integration threshold all change the result.

Two additional numbers matter for a lyophilized peptide. Water content by Karl Fischer is typically specified at 5% or below for a stable cake; higher moisture shortens shelf life and can promote aggregation. Net peptide content, calculated from the counterion and water data, is often in the 70–90% range for an acetate salt. A 10 mg vial labeled "10 mg peptide" may contain less than 10 mg of peptide if the balance is water and acetate. Buyers who calculate concentrations from the label without correcting for net peptide content introduce a systematic error into every experiment.

Counterion identity is part of the specification. Acetate and trifluoroacetate salts behave differently in solubility, pH, and assay interference. The certificate should state which counterion is present and, where relevant, the residual trifluoroacetic acid level. A batch that switches counterion without notice is a change that requires re-qualification.

| Test | Method | Typical research-grade criterion | What it catches |
|---|---|---|---|
| Identity | LC-MS, deconvoluted mass | Within 10 ppm of theoretical mass | Wrong sequence, missing linker, wrong terminal group |
| Purity | RP-HPLC, 214 nm | ≥95% area; method stated | Deletion sequences, truncated peptides, linker by-products |
| Water | Karl Fischer | ≤5% | Incomplete drying, unstable cake |
| Counterion | Ion chromatography or NMR | Stated identity and amount | Acetate/TFA mismatch, inconsistent salt form |
| Net peptide | Calculation from assay, water, counterion | Reported, not assumed | Overstated vial content |
| Endotoxin | LAL or rFC | ≤1 EU/mg, method stated | Gram-negative contamination |

## What a Batch Record Should Show

A certificate is a summary; a batch record is the evidence behind it. For a DAC peptide, the record should identify the conjugation step, the molar ratio of linker to peptide, the reaction time and temperature, the purification method, and the pool cut criteria. Those fields explain why one batch has more free peptide than another.

For a no-DAC peptide, the record should identify the synthesis scale, the resin, the coupling strategy, the cleavage cocktail, and the purification gradient. The buyer does not need the supplier's trade secrets, but the record should be specific enough that a second batch can be compared with the first.

The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) covers the fields in detail. The minimum set for either variant is: lot number, sequence, theoretical and observed mass, HPLC method and purity, water content, counterion, net peptide content, endotoxin result, release date, retest date, and storage condition.

## Shipping, Storage, and Receipt

Lyophilized peptide is not indestructible. Heat, moisture, and repeated temperature cycling degrade it. A supplier that ships without a temperature logger, desiccant, or a stated excursion policy is asking the buyer to absorb a risk that cannot be seen from the outside of the vial.

On receipt, record the condition of the package before opening it: ambient temperature, ice pack condition, vial appearance, and any signs of breakage. Then store the vial at the label condition, usually -20°C for long-term storage, and let it equilibrate to room temperature before opening to avoid condensation on the peptide. Reconstituted material is a separate stability problem and should be handled under a written laboratory procedure, not a supplier's generic instruction.

The [sourcing guide for CJC-1295](/blog/sourcing-cjc-1295-from-china-2026-lab-procurement-guide/) covers import documents and supplier qualification in more detail. The point here is narrower: the DAC and no-DAC forms have different impurity profiles, so the receipt test should match the variant.

## A Sourcing Decision Framework

The decision is not a matter of preference. It follows from the research question, the analytical capacity of the lab, and the documentation the supplier can provide.

| Research requirement | Recommended variant | Documentation to request |
|---|---|---|
| Sustained exposure over days | CJC-1295 with DAC | Conjugation record, free peptide result, intact mass, linker identity |
| Short, timing-dependent exposure | CJC-1295 without DAC | Sequence confirmation, mass, purity method, linker absence |
| Limited LC-MS access | Either, with a qualified external lab | Full certificate plus raw chromatograms and spectra |
| Custom batch for a long study | Either | Batch reservation, change-control notice, retest data |

A lab that cannot verify the linker should not buy the DAC form on price alone. A lab that needs a well-defined pulse should not accept a DAC batch as a substitute. The [CJC-1295 versus ipamorelin comparison](/blog/cjc-1295-vs-ipamorelin-a-technical-comparison-for-strategic-peptide-sourcing/) is useful if the broader question is which GHRH-pathway tool fits the study, rather than which variant of the same peptide fits.

## The Author's Take

**Position.** I would not buy a DAC peptide from a supplier that cannot show the conjugation step in the batch record and the intact mass of the linker-bearing molecule. The premium for the DAC form is justified only when the supplier can prove that the linker is present, intact, and attached where it should be. Otherwise the buyer is paying for a longer half-life that may not exist in the vial.

**Reasoning.** The DAC modification is the product. A peptide sequence can be correct and still fail as a DAC product if the maleimide has hydrolyzed, if the conjugation was incomplete, or if the purification removed the conjugate and left the free peptide. Those failures are invisible on a standard HPLC purity trace. They show up in the mass spectrum and in the batch record. Suppliers that understand this welcome the questions; suppliers that treat mass confirmation as a formality usually cannot answer them. The same logic applies in reverse to the no-DAC form: the absence of the linker is a specification, and it should be demonstrated, not assumed.

**Disclosure.** Peptides of China sells research peptides, including both CJC-1295 variants. This article is a procurement and analytical guide, not a claim about results, safety, or human use. Materials are supplied for laboratory research only. Buyers should verify every batch against their own specifications and applicable regulations. The [FAQ](/faq/) covers common documentation questions.

## Sources

- Teichman SL, Neale A, Lawrence B, Gagnon C, Castaigne JP, Frohman LA. Prolonged stimulation of growth hormone (GH) and insulin-like growth factor I secretion by CJC-1295, a long-acting analog of GH-releasing hormone, in healthy adults. *J Clin Endocrinol Metab.* 2006;91(3):799–805. [pubmed.ncbi.nlm.nih.gov/16352683](https://pubmed.ncbi.nlm.nih.gov/16352683/)
- National Center for Biotechnology Information. *PubChem Compound CID 91971820: CJC-1295.* [pubchem.ncbi.nlm.nih.gov](https://pubchem.ncbi.nlm.nih.gov/compound/91971820)
- International Council for Harmonisation. *Q6B: Specifications: Test Procedures and Acceptance Criteria for Biotechnological/Biological Products.* [database.ich.org](https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf)
- International Council for Harmonisation. *Q2(R2): Validation of Analytical Procedures.* [database.ich.org](https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf)
- United States Pharmacopeia. *USP General Chapter &lt;621&gt; Chromatography.* [usp.org](https://www.usp.org/usp-nf)
- United States Pharmacopeia. *USP General Chapter &lt;921&gt; Water Determination.* [usp.org](https://www.usp.org/usp-nf)
- U.S. Code of Federal Regulations. *21 CFR 211.194: Laboratory Records.* [ecfr.gov](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J/section-211.194)
- U.S. International Trade Commission. *Harmonized Tariff Schedule of the United States.* [hts.usitc.gov](https://hts.usitc.gov/)
