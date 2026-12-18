---
title: "GHK-Cu Dosage and Benefits: What a Batch Record Supports"
slug: "ghk-cu-dosage-benefits"
description: "Why GHK-Cu dosage and benefit claims outrun the preclinical literature, and how to verify copper stoichiometry, net complex content, purity, and batch documentation."
author: "POC Tech Team"
updated: "2026-12-18"
---

The search phrase "GHK-Cu dosage benefits" joins two different questions: what the molecule has been reported to do in research models, and how much of the complex is in a vial. Those questions do not share an answer. GHK-Cu is a copper(II) complex of the tripeptide glycyl-L-histidyl-L-lysine (GHK). PubChem lists the GHK ligand as C14H24N6O4 with a mass of 340.38 Da (CID 73587) and the GHK-Cu anion as C14H21CuN6O4− with a mass of 400.90 Da (CID 139035031). The research literature is mostly cell-culture and animal work on fibroblasts, extracellular matrix, wound models, and gene-expression pathways. It does not establish a human dose or prove a clinical benefit.

This page separates the published research from the chemistry a laboratory buyer can verify. It explains why dosage tables do not transfer, why a peptide purity percentage is incomplete for a copper complex, and how to audit copper stoichiometry and net complex content in a hypothetical 50 mg powder lot. No human dosing, schedule, or administration guidance is provided. GHK-Cu research material is for laboratory research use only and is not for human or veterinary use.

## What the GHK-Cu Benefit Literature Does and Does Not Show

The biological interest in GHK-Cu rests on two parts: a tripeptide that interacts with cells and a copper ion that can participate in redox and enzyme chemistry. In fibroblast cultures, published work has reported effects on collagen and glycosaminoglycan synthesis, matrix metalloproteinase activity, and extracellular-matrix genes. Animal studies have examined cutaneous injury and other tissue-repair models. A 2018 review by Pickart and Margolina discussed proposed regenerative and protective actions in light of gene-expression data. These are literature-based findings in experimental systems, not proof of a clinical benefit in humans. The step from a cultured fibroblast to a human outcome passes through formulation, penetration, protein binding, copper speciation, metabolism, and safety.

Copper chemistry complicates the translation. Bossak-Ahmad and colleagues (2020) studied a ternary Cu(II) complex containing GHK and cis-urocanic acid and proposed that such species may contribute to GHK's biological effects in tissues. That work reminds researchers that GHK does not act as an isolated ligand in a simple buffer: copper can exchange with other ligands and proteins, and the resulting species can differ in reactivity. A study that treats GHK-Cu as one fixed species without checking speciation is making an assumption.

For a laboratory, the benefit question becomes an assay question: which cell type, matrix, copper status, readout, and comparator? GHK Basic, the ligand without copper, is the relevant negative comparator when the study aims to separate copper-dependent from ligand-dependent effects. Poorly bound or excess free copper can change the result even when peptide content looks correct.

## Why a GHK-Cu Dosage Table Does Not Transfer

A dosage table from a preclinical study leaves out the conditions that made the study work. In cell culture, medium composition, serum, pH, and exposure time determine how much copper and peptide reach the cells. In an animal model, route, formulation, tissue compartment, and species add more variables. A number from one system cannot be copied into another and called a dose.

GHK-Cu adds a second variable that ordinary peptide tables ignore: the copper-to-peptide ratio. A vial containing 98% GHK ligand by HPLC and little bound copper is not interchangeable with a fully loaded 1:1 complex. The ligand can be active in some assays and free copper in others, so a single "mg of GHK-Cu" figure cannot tell a laboratory which material it has.

GHK-Cu is a laboratory research material, not an approved medicine. A catalog page is not a clinical protocol, and a buyer should not use a research listing to construct a human dose, schedule, or treatment claim.

## What a Purity Percentage Does Not Tell You

GHK-Cu is a two-variable material. The peptide sequence sets ligand chemistry; the copper sets metal chemistry. A certificate reporting "purity 98%" without saying whether the assay measured GHK ligand or intact complex has left the central question open.

The mass convention makes this concrete. GHK has a mass of 340.38 Da. The 1:1 GHK-Cu anion has a mass of 400.90 Da when three hydrogens are removed on coordination, matching the PubChem formula C14H21CuN6O4−. The simple GHK-plus-copper sum is 403.93 Da; the 3.03 Da difference is a protonation and charge convention. A 3.03 Da gap is about 0.76% of the complex mass and can exceed a tight identity tolerance, so the certificate must state its convention.

Copper is 15.85% of the 400.90 Da complex (`63.55 ÷ 400.90 = 0.1585`). That is a useful audit anchor: 45 mg of pure 1:1 complex should contain about 7.13 mg of copper. A copper shortfall points to lower complex content, incomplete copper loading, or methods measuring different populations.

Total copper is not bound copper. ICP measures elemental copper after digestion; it does not say whether copper is coordinated to GHK, bound to another ligand, or present as a free salt. For a redox-sensitive experiment, speciation is a separate question. Copper-peptide complexes can also dissociate on a reversed-phase column, so the HPLC method must state whether the main peak represents the intact complex or the ligand after dissociation. The ICH Q2(R2) validation framework applies to method suitability; it does not settle the chemistry by itself.

## What a Laboratory Buyer Should Request

A defensible GHK-Cu batch record ties six items to one lot number.

**1. Ligand identity.** Confirm Gly-His-Lys by mass spectrometry or LC-MS, with MS/MS where needed. The tripeptide identity is the foundation; a GHK-Cu label without ligand identity verifies only half the complex.

**2. Copper content and stoichiometry.** Request ICP-OES or ICP-MS copper, with method, sample preparation, percent by mass, and copper-to-GHK molar ratio. Compare it with 1:1 stoichiometry. The matching [GHK-Cu catalog listing](/catalog/ghk-cu/) supplies the material; the lot-specific assay is the copper evidence.

**3. Purity method and chromatogram.** Ask whether HPLC measures the intact complex or the ligand, the wavelength, and how the main peak was integrated. A purity number without a chromatogram and method cannot compare lots.

**4. Water, counter-ion, and color.** A 50 mg fill is powder, not 50 mg of complex. Report water by Karl Fischer, counter-ion identity and content, and residual solvents. Color is not an assay: blue-green intensity varies with particle size, moisture, and lighting.

**5. Speciation and free copper.** Total copper cannot address free or loosely bound copper. Ask what evidence shows copper binding; a redox-sensitive study may need an orthogonal spectroscopic or separation check before attributing an effect to the intact complex.

**6. Traceability and storage.** Match the certificate lot number to the vial. Store lyophilized powder under the stated conditions, protected from light and moisture, and equilibrate before opening. Record solution handling because copper complexes can exchange ligands and oxidize.

These checks establish a defined reagent; they do not make GHK-Cu a human medicine.

This is a desk calculation from stated assumptions. It is not a measurement, a clinical finding, or dosing advice.

## Desk Simulation: Copper Stoichiometry and Net Complex Content in a Hypothetical 50 mg Lot

### Assumptions

All values are author assumptions for arithmetic only; the lot is a hypothetical 50.0 mg powder fill, not a test of any catalog batch. GHK mass is 340.38 Da, copper 63.55 Da, and the complex is treated as the 1:1 anion C14H21CuN6O4− at 400.90 Da, formed from GHK plus copper minus three hydrogens (`3 × 1.008 = 3.024 Da`). Water is 4.0% and counter-ion/residual salts 3.0% by mass. The 97.0% HPLC purity is treated as intact 1:1 complex in the dry, non-salt fraction with equal response. A separate 12.0% copper result is illustrative only and is used to audit the HPLC assumption.

### Parameters

| Parameter | Hypothetical value | Basis |
| --- | ---: | --- |
| Label fill | 50.0 mg | Author assumption |
| Water fraction | 4.0% w/w | Author assumption |
| Counter-ion and residual salts | 3.0% w/w | Author assumption |
| HPLC purity of dry non-salt fraction | 97.0% | Author assumption, intact 1:1 complex |
| GHK ligand mass | 340.38 Da | PubChem CID 73587 |
| Copper atomic mass | 63.55 Da | Calculation basis |
| GHK-Cu complex mass | 400.90 Da (C14H21CuN6O4−) | PubChem CID 139035031 |
| Illustrative copper assay | 12.0% w/w | Author assumption for audit only |

### Calculation

Complex mass: `340.38 + 63.55 − 3.024 = 400.906 Da`, rounded to 400.90 Da. Copper fraction: `63.55 ÷ 400.90 = 0.15852` (15.85%).

Dry non-salt mass: `50.0 × (1 − 0.04 − 0.03) = 46.50 mg`. Net complex: `46.50 × 0.97 = 45.105 mg`, which is 90.21% of the fill. Other material: `46.50 × 0.03 = 1.395 mg`. Mass balance: `2.000 mg water + 1.500 mg counter-ion/residual salts + 1.395 mg other material + 45.105 mg complex = 50.000 mg`.

Moles of complex: `45.105 mg ÷ 400.90 mg/mmol = 0.11251 mmol = 112.51 µmol`. Expected copper at 1:1 stoichiometry: `0.11251 mmol × 63.55 mg/mmol = 7.150 mg`, or 14.30% by mass of the fill.

The illustrative 12.0% copper assay is `50.0 × 0.12 = 6.000 mg` of copper. Converted to 1:1 complex, that is `6.000 ÷ 0.15852 = 37.851 mg`, or 75.70% of the fill. It is 83.92% of the 45.105 mg implied by the HPLC assumption, a 1.150 mg copper shortfall relative to the 7.150 mg expected.

### Result

Under the HPLC, water, and counter-ion assumptions, the hypothetical 50.0 mg lot contains 45.105 mg of GHK-Cu complex and 7.150 mg of copper. The illustrative copper assay supports only 37.851 mg of 1:1 complex, 16.1% below the expected copper. The fields disagree and cannot both describe a homogeneous, fully loaded 1:1 complex without an explanation.

The gap could reflect a ligand-only HPLC method, residual free ligand, incomplete copper loading, copper-assay interference, or poor powder homogeneity. The calculation flags the discrepancy; it does not identify the cause.

### Sensitivity

The first table varies water, counter-ion, and purity at a fixed 50.0 mg fill and 1:1 stoichiometry.

| Scenario | Water | Counter-ion | Purity | Net complex | Share of fill | Expected copper at 1:1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low | 6.0% | 5.0% | 95.0% | 42.275 mg | 84.55% | 6.701 mg (13.40% w/w) |
| Base | 4.0% | 3.0% | 97.0% | 45.105 mg | 90.21% | 7.150 mg (14.30% w/w) |
| High | 2.0% | 1.0% | 99.0% | 48.015 mg | 96.03% | 7.611 mg (15.22% w/w) |

For the low case, `50.0 × (1 − 0.06 − 0.05) × 0.95 = 42.275 mg`; for the high case, `50.0 × (1 − 0.02 − 0.01) × 0.99 = 48.015 mg`. Expected copper applies `63.55 ÷ 400.90` to each net complex value.

Varying the hypothetical copper assay while holding the base complex at 45.105 mg: 12.0% copper implies 37.851 mg of 1:1 complex (83.92% of the HPLC-derived value); 13.0% implies 41.005 mg (90.91%); 14.30% implies 45.105 mg (100%); and 15.0% implies 47.313 mg (104.90%). A result above the HPLC-derived complex returns the audit to both methods.

### Limits

This is a hypothetical desk model, not a measurement. It assumes a homogeneous powder, a 1:1 complex, and complete recovery. Real lots can contain free ligand, free copper, other copper complexes, water, residual solvents, and counter-ion mixtures. HPLC may measure ligand after dissociation, and total copper does not distinguish bound from free copper. The 400.90 Da convention differs from the simple 403.93 Da sum, so certificates must state their basis. The model establishes neither biological activity nor a human dose.

## The Author's Take

**Position.** For GHK-Cu, I would ask for a copper assay and a clearly defined ligand or complex purity method on the same lot. A 98% purity headline without copper data is an incomplete specification, whatever the powder color.

**Reasoning.** GHK-Cu is a two-variable reagent, and the 400.90 Da complex is 15.85% copper by mass. In the hypothetical lot, a 97% HPLC share and ordinary water and salt fractions yield 45.105 mg of complex and 7.150 mg of copper, while a 12.0% copper assay supports only 37.851 mg of 1:1 complex. That gap changes an experiment before any biological question is asked. The fibroblast and injury-model literature gives reasons to study GHK-Cu, not a human dose or a proven clinical outcome.

**Disclosure.** POC Tech Team writes for Peptides of China, which sells GHK-Cu research material. The fill, water, counter-ion, purity, and copper assay values above are author assumptions, not tests of catalog inventory. This is an analytical and sourcing judgement, not medical advice. GHK-Cu is supplied for laboratory research only and is not for human or veterinary use.

## Sources

- National Center for Biotechnology Information. PubChem Compound Summary for CID 139035031, GHK-Cu. [https://pubchem.ncbi.nlm.nih.gov/compound/139035031](https://pubchem.ncbi.nlm.nih.gov/compound/139035031)
- National Center for Biotechnology Information. PubChem Compound Summary for CID 73587, GHK. [https://pubchem.ncbi.nlm.nih.gov/compound/73587](https://pubchem.ncbi.nlm.nih.gov/compound/73587)
- Pickart L, Margolina A. Regenerative and protective actions of the GHK-Cu peptide in the light of the new gene data. *International Journal of Molecular Sciences*. 2018. [https://pubmed.ncbi.nlm.nih.gov/29986520/](https://pubmed.ncbi.nlm.nih.gov/29986520/)
- Bossak-Ahmad K, et al. Ternary Cu(II) complex with GHK peptide and cis-urocanic acid as a potential physiologically functional copper chelate. *International Journal of Molecular Sciences*. 2020. [https://pubmed.ncbi.nlm.nih.gov/32867146/](https://pubmed.ncbi.nlm.nih.gov/32867146/)
- International Council for Harmonisation. ICH Q2(R2) Validation of Analytical Procedures. [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines)

## Research Material

The matching catalog entry is [GHK-Cu research material](/catalog/ghk-cu/). For adjacent reading, see [GHK-Cu sourcing and supplier verification](/blog/ghk-cu-wholesale-supplier-a-professional-guide-to-direct-to-manufacturer-sourcing/) and [why purity and concentration tests are not enough](/blog/why-purity-and-concentration-tests-are-not-enough/).

For laboratory research use only. Not for human or veterinary use.
