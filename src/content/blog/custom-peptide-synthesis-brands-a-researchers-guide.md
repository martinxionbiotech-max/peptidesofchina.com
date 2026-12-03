---
title: "Custom Peptide Synthesis Brands: A Qualification Guide"
slug: "custom-peptide-synthesis-brands-a-researchers-guide"
description: "How to qualify custom peptide synthesis providers: specification fields, SPPS controls, analytical release data, documentation, and GMP transition."
author: "POC Tech Team"
updated: "2026-12-03"
---
A custom peptide synthesis brand is only as good as the specification it agrees to and the batch record it can produce afterward. The brand name, the website, and the list of published sequences tell you what a provider claims to make. The quotation, the analytical package, and the deviation history tell you what you will actually receive.

This guide is written for research groups and product teams that need a peptide built to order, not another catalog vial. It covers the fields that belong in a specification, the solid-phase synthesis variables that generate batch-to-batch differences, the analytical data that should accompany a release, and a qualification sequence that keeps the first order small.

## What Custom Peptide Synthesis Providers Actually Sell

A contract peptide manufacturer sells three things at once: a chemical synthesis service, an analytical release package, and a documentation trail. Providers differ most in the third item, because the first two are visible in a quotation and the third is only tested when a batch is disputed.

The market splits into research-grade service providers and GMP manufacturers. Research-grade suppliers typically run Fmoc solid-phase synthesis at milligram to gram scale and release against an in-house specification, often 95% or 98% area purity by reversed-phase HPLC. GMP manufacturers operate under pharmaceutical quality systems and release against validated methods, with batch records, deviation reports, and change controls that can be inspected.

Some companies do both. That matters for a program that intends to move from discovery into preclinical work, because a supplier that cannot bridge the two stages forces a technology transfer later. The transfer is not a paperwork exercise. It usually requires a new synthesis campaign, a new analytical method validation, and a new stability package.

The practical question is not "who is the biggest brand?" It is "which provider has the process controls and documentation depth that match the stage of this program?" The [custom peptide sourcing guide](/blog/custom-peptide-sourcing-for-product-development-in-2026/) applies the same logic to product-development programs. A 20-mer research peptide and a GMP batch of the same sequence are different products with different release criteria, even when the molecular formula is identical.

## The Specification Sheet Is the Contract

Most custom synthesis disputes start with an incomplete specification. The sequence is correct, the price is agreed, and the batch arrives as a salt form or purity basis that the buyer did not intend. A specification should be specific enough that two laboratories could independently order the same material.

| Specification field | What to state | Why it changes the product |
|---|---|---|
| Sequence and termini | Full sequence, N- and C-terminal modifications, amidation | A missing amide changes mass by 1 Da and can change stability |
| Salt form | Acetate, trifluoroacetate, or another counterion | Counterion mass affects net peptide content and assay concentration |
| Purity basis | HPLC area percent, wavelength, column, gradient | Area percent at 214 nm is not comparable to area percent at 280 nm |
| Moisture limit | Karl Fischer method and limit, usually ≤5.0% w/w | Water dilutes the peptide mass without appearing in the chromatogram |
| Counterion limit | Identity and acceptance range | Acetate content can reach 5–15% by mass depending on basic residues |
| Fill | Nominal mass, fill tolerance, vial format | A 5 mg fill at ±10% changes the amount available for assay |
| Appearance | White to off-white lyophilized powder | Color or melt-back can indicate process problems |
| Documentation | COA, chromatogram, mass spectrum, batch record summary | Determines whether the batch can be audited later |

Two fields deserve particular attention. The first is the purity method. "95% HPLC" without a wavelength, column, gradient, and integration threshold is not a specification; it is a marketing phrase. The second is the salt form. A peptide supplied as the acetate salt and one supplied as the trifluoroacetate salt can differ by several percent in peptide mass at the same nominal fill. If an assay calls for a mass concentration, the salt form belongs in the calculation, not in a footnote.

A useful specification also states what is excluded. Residual solvents, elemental impurities, and endotoxin may be irrelevant for an in-vitro screen and essential for a preclinical study. Writing "not tested" is clearer than leaving the row absent, because it tells the buyer which risks remain unmeasured.

## SPPS Process Controls That Determine What You Receive

Nearly all custom research peptides are made by Fmoc solid-phase peptide synthesis. The chemistry is well established: an amino acid is anchored to a resin, the Fmoc protecting group is removed, the next activated amino acid is coupled, and the cycle repeats. The differences between providers sit in the control of that cycle.

A typical Fmoc cycle uses 20% piperidine in dimethylformamide for deprotection, often in two treatments of 5 to 10 minutes. Coupling uses 2 to 4 equivalents of an activated amino acid, with DIC/HOBt or a uronium reagent such as HBTU and diisopropylethylamine. Resin loading commonly falls between 0.3 and 0.8 mmol/g. Cleavage from the resin usually uses a trifluoroacetic acid mixture with scavengers, such as TFA/triisopropylsilane/water at 95:2.5:2.5, for 2 to 3 hours.

Those numbers are starting points, not guarantees. The harder question is whether the provider monitors coupling efficiency and intervenes when a cycle underperforms. A long sequence with a difficult stretch, such as consecutive prolines or a sterically hindered residue, can accumulate deletion sequences that are invisible in a single purity number. A 2022 study of tirzepatide synthesis traced diketopiperazine formation and double-amino-acid deletion impurities to specific Fmoc-deprotection and post-coupling steps involving proline-rich intermediates. The lesson is not that one sequence is uniquely fragile. It is that the synthesis route and the monitoring points determine the impurity profile.

Impurity classes in peptide medicines are well documented: deletion sequences, truncated sequences, racemized residues, oxidized methionine, deamidated asparagine, and residual protecting groups. A review of related impurities in peptide medicines describes how these species arise across both the drug substance and the finished product. A certificate that reports only the main peak cannot distinguish a clean batch from one that contains several percent of a co-eluting deletion sequence.

## Purity Tiers and the Numbers Behind Them

Purity tiers are useful shorthand, but they are not interchangeable across laboratories. A 98% area purity from a shallow gradient on a short column is not the same measurement as 98% from a 30-minute gradient on a 250 mm column.

| Tier | Common specification | What it usually means in practice |
|---|---|---|
| Research grade | ≥95% area by RP-HPLC | Screening, epitope mapping, non-quantitative work |
| High purity | ≥98% area by RP-HPLC | Cell assays, receptor work, reference preparation |
| Ultra-high purity | ≥99% area by RP-HPLC | Structural studies, quantitation, internal standards |
| GMP grade | Validated release specification | Preclinical and clinical supply under a quality system |

The number is only comparable when the method is comparable. A typical analytical method for a synthetic peptide uses a C18 column, 4.6 × 250 mm, 5 µm particles, a water/acetonitrile gradient with 0.1% trifluoroacetic acid, a flow rate of 1.0 mL/min, and detection at 214 or 220 nm. Change the column length, gradient slope, or wavelength and the same batch can move by a percentage point or more.

Buyers should also ask what the reporting threshold is. A method that ignores peaks below 0.5% area can report 99.0% purity while hiding several small impurities. A method that reports every peak above 0.05% gives a more complete picture, even if the headline number looks lower. The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) walks through the fields that make this comparison possible.

## The Analytical Package: Identity, Purity, and Content

A release package for a custom peptide should answer four questions: is this the right molecule, how much of the sample is the target peptide, what else is present, and how much material is in the vial.

Identity is usually established by mass spectrometry. Electrospray ionization produces a charge envelope; the deconvoluted mass is compared with the theoretical mass. Unit-resolution instruments are commonly specified at ±0.5 Da, while high-resolution instruments can hold ±5 ppm. A mass match confirms composition, not sequence order. For sequence confirmation, MS/MS fragmentation and b/y ion assignment are needed, or an orthogonal method such as amino acid analysis.

Purity is usually established by reversed-phase HPLC with UV detection. The result is an area percentage, which is relative to the integrated peaks. It says nothing about water, counterions, or material that does not elute. [HPLC and LC-MS answer different questions](/blog/hplc-vs-lc-ms-peptides/), and a batch release that reports only one of them is incomplete.

Content is the bridge between analytical purity and the mass in the vial. Net peptide content accounts for water, counterion, and residual solvents. A sample that is 98% pure by HPLC may be 70–85% peptide by mass once acetate and moisture are counted. That difference matters whenever a study requires an accurate mass concentration. Karl Fischer titration for water, ion chromatography for counterions, and amino acid analysis for peptide content are the usual methods.

The fourth question, identity of the actual container, is answered by batch linkage. The lot number on the vial, the certificate, and the packing list should match. A certificate with a different lot code is not evidence for the vial in hand.

## Documentation and Batch Traceability

Documentation depth is the clearest operational difference between a manufacturer and a reseller. A manufacturer can produce a batch record that traces the resin lot, reagent lots, coupling cycles, cleavage, purification fractions, and lyophilization cycle. A reseller can usually produce only a certificate and an invoice.

For a research-grade order, a reasonable documentation set includes the certificate of analysis, the full chromatogram, the mass spectrum, the sequence and molecular formula, the salt form, the water content, and the fill weight. For a GMP order, the set expands to batch records, deviation reports, change controls, method validation summaries, stability data, and a quality agreement.

Traceability has a practical use beyond audits. If a lab observes an unexpected result six months after receipt, the batch record can show whether the lot was re-purified, whether a reagent lot changed, or whether the fill weight was at the low end of the tolerance. Without that record, the only available explanation is speculation.

The [manufacturer verification protocol](/blog/china-peptide-manufacturer-verification-a-2026-b2b-sourcing-protocol/) covers the site-level questions: who owns the facility, which buildings are used for peptide synthesis, what inspection history exists, and how deviations are handled. Those questions are separate from the batch-level certificate, and both are needed before a supplier is placed on an approved list.

## From Research Grade to GMP: What Changes

The transition from research-grade to GMP supply changes the quality system around the same chemistry. ICH Q7 defines GMP expectations for active pharmaceutical ingredients, including batch records, deviation management, change control, and raw material qualification. ICH Q6A defines the universal tests and acceptance criteria for new drug substances and products: description, identification, assay, and impurities, with additional tests where relevant.

Analytical method validation also changes. ICH Q2(R2) describes the validation characteristics for analytical procedures, including specificity, accuracy, precision, linearity, range, detection limit, and quantitation limit. A research-grade certificate may report a single chromatographic run from a method that was never formally validated. A GMP release cannot.

The practical consequence is that a supplier's research-grade quality and its GMP quality are not the same claim. A company can run a competent research-grade service and still lack the documentation infrastructure for a clinical program. Buyers should ask for the specific site, the specific quality system, and the specific inspection history that will apply to the intended stage. A brand that markets both tiers should be able to show where the boundary sits.

## A Three-Stage Qualification Order

The cheapest way to evaluate a custom synthesis provider is to buy a small, difficult representative before committing to a scale-up.

**Stage 1: a small test batch.** Order 5–20 mg of a sequence that contains at least one difficult feature, such as a hydrophobic stretch, a disulfide, or a proline-rich region. Require the full analytical package, not just the certificate. Check the mass, the chromatogram shape, the impurity profile, and the fill weight.

**Stage 2: a reproducibility batch.** Order the same sequence again, ideally several weeks later, and compare the two batches. Look for shifts in retention time, impurity profile, water content, and peptide content. A provider with controlled processes will show small, explainable variation. A provider without them will show a new impurity pattern or a different salt form.

**Stage 3: a scale-up batch.** Increase to the quantity the study actually needs and confirm that the process transfers. Purity at 10 mg does not always predict purity at 1 g, because purification and lyophilization behave differently at scale. Ask for the in-process data from the scale-up, not just the final release.

A qualification sequence of this kind costs more than a single order, but it produces something a quotation cannot: a measured comparison between two batches from the same supplier. That comparison is the basis for a supplier approval decision.

### How Providers Fail, and How to Detect It Early

Custom synthesis failures are rarely dramatic. They usually appear as a slow drift in purity, a change in counterion, or a certificate that no longer matches the vial.

The first warning sign is a specification that cannot be pinned down. If a provider will not state the column, gradient, wavelength, and integration threshold behind a purity number, the number cannot be compared with any other provider's number. The second is a certificate that reports identity and purity but not water content or counterion. Those two fields explain most of the gap between area purity and peptide content.

The third is a batch record that cannot be produced. A provider that manufactures the peptide should be able to trace the batch to its raw materials and process steps. A provider that cannot is either a reseller or a manufacturer with a documentation gap. Neither is automatically disqualifying for a screening order, but both limit what the batch can support later.

The fourth is a scale-up that changes the product. A new impurity peak, a different salt form, or a fill weight outside the stated tolerance is a process control problem, not a shipping problem. It should be treated as a technical finding and resolved before the next order.

## The Author's Take

**Position.** The most reliable predictor of a custom peptide batch is not the brand's published catalog or its ISO certificate; it is whether the provider can show you the method behind the purity number and the batch record behind the vial. A supplier that can produce both is usually operating a controlled process. One that cannot is asking you to trust a summary.

**Reasoning.** Custom synthesis is a service business built on specifications. The chemistry is mature, the equipment is widely available, and the difference between a good batch and a marginal one is usually process discipline: coupling monitoring, purification cut points, lyophilization control, and honest release testing. Those controls are visible in documents. A buyer who asks for the chromatogram, the mass spectrum, the water result, and the batch record summary learns more in one order than from any number of facility brochures. The cost of that diligence is small compared with repeating a study because the peptide was not what the certificate implied.

**Disclosure.** Peptides of China sells research peptides. This article is a procurement judgment about supplier qualification, not an effects claim, an administration guide, or medical advice. Products referenced on this site are supplied for laboratory research use only. Analytical documentation varies by product and batch, and buyers who need independent verification should arrange third-party testing after receipt.

## Sources

- ICH Q6A, Specifications: Test Procedures and Acceptance Criteria for New Drug Substances and New Drug Products: Chemical Substances. https://database.ich.org/sites/default/files/Q6A%20Guideline.pdf
- ICH Q7, Good Manufacturing Practice Guide for Active Pharmaceutical Ingredients. https://database.ich.org/sites/default/files/Q7%20Guideline.pdf
- ICH Q2(R2), Validation of Analytical Procedures (2023). https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf
- D'Hondt M, Bracke N, Taevernier L, et al. Related impurities in peptide medicines. *Journal of Pharmaceutical and Biomedical Analysis*. 2014;101:2–30. https://pubmed.ncbi.nlm.nih.gov/25044089/
- Wang J, Berglund MR, Braden T, et al. Mechanistic study of diketopiperazine formation during solid-phase peptide synthesis of tirzepatide. *ACS Omega*. 2022;7(50):46809–46824. https://pubmed.ncbi.nlm.nih.gov/36570276/
- Laude V, Nuño M, Moses RC, et al. Evaluation of unexpected protecting group removal in solid-phase peptide synthesis. *Journal of Peptide Science*. 2022;28(12):e3441. https://pubmed.ncbi.nlm.nih.gov/35785412/
- FDA, Analytical Procedures and Methods Validation for Drugs and Biologics: Guidance for Industry. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/analytical-procedures-and-methods-validation-drugs-and-biologics

### Related Products

- [BPC-157](/catalog/bpc-157/)
- [Semaglutide](/catalog/semaglutide/)
- [Tirzepatide](/catalog/tirzepatide/)
- [TB-500](/catalog/tb-500/)
