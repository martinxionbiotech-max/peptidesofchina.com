---
title: "5-Amino-1MQ: Identity, Assay, and Purity for a Small Molecule"
slug: "5-amino-1mq-dosage"
description: "Why 5-Amino-1MQ needs small-molecule QC: NMR identity, HPLC assay at the quinolinium chromophore, counterion content, and solvent limits."
author: "POC Tech Team"
updated: "2026-11-30"
---
**5-Amino-1MQ is a small-molecule nicotinamide N-methyltransferase inhibitor, not a peptide, and that changes what a batch certificate should contain.** Amino acid analysis, peptide sequencing, and disulfide mapping do not apply. Identity rests on nuclear magnetic resonance and mass spectrometry, purity rests on an HPLC assay against a reference standard, and the mass balance rests on counterion, water, and residual solvent data. A certificate copied from a peptide template will usually miss all three.

The compound is sold alongside research peptides, often in the same catalog and the same vial format, which is why buyers apply peptide expectations to it. This guide sets out the analytical sequence that actually fits a quaternary quinolinium salt, the fields that decide whether two batches are comparable, and the reasons a milligram figure without a salt definition is not a quantity of anything in particular. The [5-Amino-1MQ catalog listing](/catalog/5-amino-1mq/) states the vial format sold here.

## What 5-Amino-1MQ Is

5-Amino-1MQ is 5-amino-1-methylquinolinium, a quaternary cation built on a quinoline ring with a methyl group on the ring nitrogen and an amino group at the 5-position. The permanent positive charge makes it a salt: it is supplied with an anion, commonly iodide, sometimes chloride or another counterion. The cation is the pharmacologically studied species; the anion is part of the delivered mass.

That distinction matters more here than for a peptide. A peptide batch is mostly peptide plus water and a small counterion fraction. A small-molecule salt can be a third counterion by mass, so two vials labeled 10 mg can contain materially different amounts of the cation. A certificate that names the salt but not its content leaves the buyer unable to convert vial mass into molar quantity.

The compound is described in the medicinal chemistry literature as an NNMT inhibitor. Neelakantan and colleagues reported a structure–activity series for small-molecule NNMT inhibitors in the *Journal of Medicinal Chemistry* in 2017, and later work used the compound as a tool inhibitor in rodent studies. That literature is the right context for judging a batch: it defines what the material is supposed to be, not what a vendor says it does.

## Why the Dosage Frame Fails for a Research Chemical

There is no approved product, no prescribing information, and no regulatory acceptance of a human amount. Preclinical studies report exposure in milligrams per kilogram in mice, with vehicle, route, and frequency chosen for the experiment. Those parameters are not portable to other species, and they are not a schedule.

There is a second, more practical reason the dosage frame fails. A milligram figure is meaningless without the salt and purity basis. If a batch is 85% cation by mass and another is 65%, the same weighed quantity delivers different molar amounts. A buyer comparing price per milligram is comparing packaging, not material. The useful comparison is price per millimole of the declared cation, calculated from the assay and counterion data.

This page therefore does not convert animal figures into human amounts. It treats the compound as a characterized reagent and asks what the certificate can prove.

## The NNMT Target and the Assay That Defines Activity

NNMT transfers a methyl group from S-adenosylmethionine to nicotinamide, producing S-adenosylhomocysteine and 1-methylnicotinamide. The enzyme sits in one-carbon metabolism and affects the SAM/SAH ratio, which in turn influences methylation reactions. That biochemistry is why NNMT has been studied in liver, adipose tissue, and tumor stroma.

For batch characterization, the relevant assay is biochemical, not cellular. A recombinant NNMT preparation is incubated with SAM and nicotinamide, and the product is quantified by LC-MS/MS or by absorbance after separation. Inhibitor potency is reported as an IC50 under stated substrate concentrations, because NNMT kinetics are ordered and the apparent potency depends on whether SAM or nicotinamide is near its Km.

A certificate does not need to report an IC50. What it should report is the identity and purity of the compound used in such an assay. A batch that is 90% area pure by HPLC but contains 8% of a des-methyl or ring-substituted analog may still inhibit NNMT, but the measured potency will not belong to the labeled compound. That is the analytical reason identity testing comes before activity testing.

## Identity by NMR: The Method Peptide Templates Leave Out

Proton NMR is the most direct identity test for this molecule because the aromatic ring and the N-methyl group produce recognizable signals. The [characterization reporting checklist](/blog/peptide-characterization-reporting-checklist/) describes how the spectrum fits into a batch record. A typical spectrum in D2O or DMSO-d6 shows aromatic protons in the 7.5–9.0 ppm region, with the exact pattern depending on substitution, and an N-methyl singlet near 4.3–4.5 ppm. Integration ratios confirm the substitution pattern.

Three practical details decide whether the spectrum is useful. First, the solvent must be stated; chemical shifts move with solvent and pH. Second, the integral values should be reported, not just a peak list, because a wrong isomer can produce a similar set of peaks with different integrations. Third, residual solvent peaks should be assigned, since a spectrum that ignores them can hide a solvate.

Mass spectrometry complements NMR. Electrospray ionization in positive mode shows the cation at its m/z, and the counterion may appear as a separate adduct or not at all. A mass match confirms the cation's composition; it does not confirm the position of the amino group. That is why NMR and MS are paired rather than substituted for each other. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) covers the mass calculation and the adduct corrections that apply to small molecules as well as peptides.

## Purity by HPLC: Area Percent Versus Assay

Reversed-phase HPLC on a C18 column with UV detection is the routine purity method. The [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains why area percent and mass confirmation answer different questions, and the [purity versus concentration guide](/blog/why-purity-and-concentration-tests-are-not-enough/) explains the gap between the two numbers. The quinolinium ring absorbs strongly in the ultraviolet, so detection at 254 or 260 nm gives a usable signal without derivatization. A water/acetonitrile gradient with 0.1% formic acid is common; trifluoroacetic acid is also used but can suppress the signal in a subsequent mass spectrometry run.

Two numbers come out of the same run and they are not interchangeable. Area percent is the target peak divided by all integrated peaks. Assay is the target amount measured against a reference standard of known purity, usually by comparing peak areas at a fixed concentration. Area percent tells you how clean the peak is; assay tells you how much of the declared substance the sample contains. A certificate that reports only area percent has not measured quantity.

| Parameter | Typical setting for 5-Amino-1MQ | What it controls |
|---|---|---|
| Column | C18, 4.6 × 250 mm, 5 µm, 300 Å | Retention and peak shape for a cationic analyte |
| Detection | 254 nm or 260 nm | Quinolinium chromophore absorbance |
| Mobile phase | Water / acetonitrile with 0.1% formic acid | Ion pairing and MS compatibility |
| Gradient | 5–60% acetonitrile over 25 min | Separation of des-methyl and ring-substituted analogs |
| Flow and temperature | 1.0 mL/min at 30–35 °C | Retention reproducibility |
| Sample load | 10 µL of a 0.5 mg/mL solution | Signal within the linear range |
| System suitability | Resolution ≥ 2.0; tailing ≤ 2.0; RSD ≤ 2.0% | Evidence the run was controlled |
| Reporting threshold | Peaks above 0.05% integrated | Keeps small impurities visible |

A purity specification of 98.0% area at 254 nm is a reasonable internal criterion for a research reagent. It is not a statement about counterion content or water, and it should not be read as one.

## Counterion, Water, and Residual Solvents

The counterion is the largest source of mass-balance error. Iodide is a common counterion for quaternary ammonium salts because it crystallizes well. Iodide has a mass of 126.90 per mole, which is substantial relative to the cation. Chloride is lighter. If the certificate does not identify the anion, the molecular weight used to calculate molarity is unknown.

Ion chromatography quantifies the anion after dissolution. A reported iodide content that matches the expected stoichiometry supports the salt assignment; a value well below expectation suggests residual chloride or incomplete exchange. Either way, the buyer learns something the label did not say.

Water content by Karl Fischer titration is the second component. The compound is hygroscopic, and a lyophilized or spray-dried powder can pick up several percent moisture during handling. For a 10 mg vial, 5% water is 0.5 mg of the stated mass.

Residual solvents fall under ICH Q3C. Acetonitrile, methanol, and dimethylformamide are the solvents most likely to appear from synthesis and purification. Q3C assigns them Class 2 status with permitted daily exposures of 4.1 mg for acetonitrile, 30 mg for methanol, and 8.8 mg for dimethylformamide. A headspace gas chromatography result should report each solvent by name and concentration, not a single "pass" line.

## Reading a 5-Amino-1MQ Certificate

The table below is the minimum field set for a batch that a laboratory intends to use quantitatively. It is deliberately short; each row corresponds to a decision the buyer has to make. The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) expands each row into the underlying report.

| Field | What good looks like | Why it matters |
|---|---|---|
| Lot number | Matches vial, certificate, and invoice | Traceability |
| Chemical name | 5-amino-1-methylquinolinium, with salt named | Distinguishes cation from salt |
| Molecular formula and mass | Cation and salt masses stated separately | Molarity calculation |
| NMR | Solvent, peak list, integrals | Identity and substitution pattern |
| MS | Ion mode, m/z, proposed assignment | Confirms cation composition |
| HPLC assay | Reference standard, wavelength, purity of standard | Quantity, not just area |
| HPLC purity | Area% with reporting threshold | Impurity profile |
| Counterion | Identity and content by ion chromatography | Mass balance |
| Water | Karl Fischer result | Mass balance and stability |
| Residual solvents | Named solvents with concentrations | ICH Q3C compliance |
| Appearance | Color and form | Gross handling problems |
| Storage | Temperature, light, desiccation | Stability |

A certificate that supplies only the first, second, and seventh rows is a label, not a batch record. The buyer can still purchase, but the material should be treated as uncharacterized until independent testing is done. The [supplier authentication checklist](/blog/coa-verified-peptides-supplier-how-to-authenticate-research-purity-in-2026/) covers the questions to ask before that point.

## Batch Risk and Supplier Questions

The testing plan should follow the same logic as for a peptide: more evidence on the first lot, less on a reorder once the method and the supplier have a history.

| Scenario | Minimum panel | Add | Reason |
|---|---|---|---|
| First order | NMR, MS, HPLC assay, counterion, water | Residual solvents | No history with the supplier |
| Reorder, same lot | HPLC assay, water | NMR if appearance changed | Confirms nothing drifted |
| New lot, established supplier | HPLC assay, counterion, water | NMR | Salt exchange is a common change |
| Quantitative study | Full panel plus retention sample | Independent assay | Molarity depends on all fields |
| Disputed identity | Full panel | Elemental analysis | Orthogonal confirmation |

Three questions are worth asking before an order. Which salt is supplied, and what is its content? Is the assay against a reference standard, and what is that standard's purity? Can the supplier provide the NMR solvent and integrals rather than a photograph of a spectrum? A supplier who answers all three is operating a documentation system; one who answers none is repackaging.

## The Author's Take

**Position.** A 5-Amino-1MQ certificate without a named counterion and a quantitative assay should be treated as a qualitative label. The buyer cannot calculate how much cation is in the vial, which makes every downstream comparison — price, potency, dosing in a model system — unreliable.

**Reasoning.** Quaternary ammonium salts are defined by both ions. The cation carries the activity, the anion carries mass, and the ratio between them varies with the salt form and the exchange step. HPLC area percent does not see the anion and Karl Fischer does not see the cation. Only a mass-balance panel does. The cost of adding ion chromatography and a reference-standard assay is small compared with repeating a study because the molarity was wrong by a third.

**Disclosure.** Peptides of China sells research chemicals and peptides. This article describes analytical characterization and sourcing judgment; it is not an effects claim, a dosing guide, or medical advice. 5-Amino-1MQ is supplied for laboratory research use only.

## Sources

- Neelakantan, H., Wang, H.-Y., Vance, V., Hommel, J. D., McHardy, S. F., & Watowich, S. J. (2017). Structure–activity relationship for small molecule inhibitors of nicotinamide N-methyltransferase. *Journal of Medicinal Chemistry*, 60(12), 5015–5028. [doi:10.1021/acs.jmedchem.7b00389](https://doi.org/10.1021/acs.jmedchem.7b00389)
- Dimet-Wiley, A., Wu, Q., Wiley, J. T., Eswar, A., Neelakantan, H., Savidge, T., & Watowich, S. J. (2022). Reduced calorie diet combined with NNMT inhibition establishes a distinct microbiome in DIO mice. *Scientific Reports*, 12, 484. [doi:10.1038/s41598-021-03670-5](https://doi.org/10.1038/s41598-021-03670-5)
- ICH. Q2(R2) Validation of Analytical Procedures (2023). [database.ich.org](https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf)
- ICH. Q3C(R8) Impurities: Guideline for Residual Solvents. [ich.org/quality-guidelines](https://www.ich.org/page/quality-guidelines)
- United States Pharmacopeia. General Chapter &lt;761&gt; Nuclear Magnetic Resonance Spectroscopy. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;621&gt; Chromatography. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;921&gt; Water Determination. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;85&gt; Bacterial Endotoxins Test. [usp.org/usp-nf](https://www.usp.org/usp-nf)
