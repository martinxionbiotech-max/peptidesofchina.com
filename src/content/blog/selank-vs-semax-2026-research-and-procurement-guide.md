---
title: "Selank vs Semax: A Research Procurement Comparison"
slug: "selank-vs-semax-2026-research-and-procurement-guide"
description: "Selank and Semax compared for laboratory sourcing: sequences, molecular mass, analytical methods, COA fields, impurity risks, and lot verification."
author: "POC Tech Team"
updated: "2026-12-09"
---
**Selank and Semax are both synthetic heptapeptides, but they are not interchangeable reagents.** Selank is a Tuftsin-derived sequence with the formula C33H57N11O9 and a molecular weight of 751.9 Da. Semax is an ACTH(4–10) analogue with the formula C37H51N9O10S and a molecular weight of 813.9 Da. The mass difference alone rules out a certificate copied from one product to the other.

The useful comparison for a laboratory buyer is not which peptide is "better." It is which sequence, purity profile, counterion, and documentation package matches the study. This guide covers those differences, the analytical checks that separate the two, and a sample-first sourcing sequence. It does not describe human use, dosing, or therapeutic effects.

## What the comparison covers

The search phrase "Selank vs Semax" usually mixes three questions: how the sequences differ, what the published research has measured, and which supplier can document a lot. The first two are scientific questions with bounded answers. The third is a procurement question that decides whether the material in the vial matches the sequence on the label.

Both compounds are short enough to be made by solid-phase peptide synthesis and purified by reverse-phase HPLC. Both are sold as lyophilized powders for laboratory research. Both are frequently relabeled by resellers, which is why the lot file matters more than the product name. A supplier that cannot state the sequence, the counterion, and the lot number has not given a buyer enough information to compare either compound.

The comparison below keeps the analytical and sourcing dimensions separate. It does not rank the compounds by subjective effects, and it does not repeat marketing claims that cannot be traced to a method.

## Sequence and molecular differences

The two peptides share a heptapeptide length but differ in composition and terminal chemistry. Selank is Thr-Lys-Pro-Arg-Pro-Gly-Pro. Semax is Met-Glu-His-Phe-Pro-Gly-Pro. The sequences produce different hydrophobicities, different charge distributions, and different impurity risks.

| Property | Selank | Semax |
| --- | --- | --- |
| Sequence | Thr-Lys-Pro-Arg-Pro-Gly-Pro | Met-Glu-His-Phe-Pro-Gly-Pro |
| Molecular formula | C33H57N11O9 | C37H51N9O10S |
| Molecular weight | 751.9 Da | 813.9 Da |
| Parent structure | Tuftsin-derived | ACTH(4–10) analogue |
| Residues with special handling | Arg, Pro | Met (oxidation), His (metal binding) |
| Typical HPLC detection | 214 or 220 nm | 214 or 220 nm |

The methionine in Semax is the main chemical liability. Oxidation adds 15.995 Da and can produce a peak that elutes near the parent. A Semax certificate that does not resolve the oxidized form is under-reporting an impurity that can grow during storage. Selank lacks methionine, but its arginine and proline content changes the gradient behavior and the counterion load. The two peptides need separate methods, not a single generic "peptide HPLC" run.

The molecular weights also set the mass accuracy requirement. A ±5 ppm window is ±0.004 Da at 814 Da and ±0.004 Da at 752 Da. The absolute window is similar, but the charge state distribution differs because the sequences have different numbers of basic residues. A mass spectrum that reports only a nominal mass cannot distinguish the target from a closely related deletion sequence.

## What the research literature actually compares

Published comparisons of Selank and Semax are mostly animal or small-scale human studies, and they use different endpoints. A functional connectomic study in *Doklady Biological Sciences* examined both compounds in the same experimental frame, but the outcome measures were imaging and behavioral indices, not a head-to-head clinical trial. That distinction matters when a supplier or a blog presents one compound as "more effective" than the other.

The literature is more useful for formulation and handling questions than for ranking. Semax has been studied in models of ischemia and cognition; Selank has been studied in models of stress and immune signaling. The protocols differ in species, dose, route, and endpoint, and those differences cannot be collapsed into a single comparison table. A laboratory that needs a specific model should read the primary papers for that model, not a supplier's comparison page.

For procurement, the practical conclusion is narrow: the two compounds have different sequences and different analytical risks, so the certificate must be product-specific. A supplier that offers one generic COA for a "neuro-peptide" category has not documented either compound.

## Purity and impurity profiles are not equivalent

Purity by RP-HPLC is an area percentage. It says how much of the UV-absorbing signal is the main peak, not how much peptide mass is in the vial. The number is useful for comparing lots run on the same method, and unreliable for comparing different products or different gradients.

Selank and Semax have different impurity risks. For Semax, the oxidized methionine and the free-acid form are the main concerns. For Selank, the arginine-containing sequence can carry different counterion loads, and the proline-rich region can produce closely eluting deletion sequences. A method that resolves one peptide may not resolve the other. The certificate should state the column, gradient, wavelength, and integration threshold for the specific product.

The content assay is separate. A lyophilized peptide can be 98% pure by area and 80% peptide by mass once water and trifluoroacetate are counted. The certificate should report net peptide content in % w/w and state the method. If the supplier repeats the HPLC purity figure as content, the buyer cannot calculate the amount of peptide in the vial.

Endotoxin is a third attribute. It is not a purity measure, and a low endotoxin result does not compensate for a purity failure. For cell-based work, the certificate should state the LAL or rFC method, the limit, and the numeric result in EU/mg. The [endotoxin testing guide](/blog/endotoxin-testing-peptide-manufacturing/) explains the dilution and inhibition controls behind the number.

| Certificate field | Selank-specific check | Semax-specific check |
| --- | --- | --- |
| Identity | Mass near 751.9 Da; Arg/Pro-rich sequence | Mass near 813.9 Da; Met-containing sequence |
| Purity | Main peak and deletion sequences resolved | Main peak, oxidized form, and free acid resolved |
| Content | % w/w by AAA or nitrogen determination | % w/w by AAA or nitrogen determination |
| Water | Karl Fischer result | Karl Fischer result |
| Counterion | TFA or acetate load | TFA or acetate load |
| Endotoxin | Method, limit, EU/mg | Method, limit, EU/mg |
| Appearance | Cake intact, no shrinkage | Cake intact, no discoloration |

## COA fields for each peptide

A certificate is readable in four passes. First, the lot linkage: the lot string on the certificate must match the vial label and the packing list. Second, the identity: theoretical mass, observed mass, charge states, and ppm error. Third, the purity: method header, main peak percentage, and impurity table. Fourth, the mass balance: water, counterion, and content.

The method header is the most frequently missing element. It should state the column dimensions and particle size, the mobile phase, the gradient, the flow rate, the injection volume, the detection wavelength, and the integration threshold. Without those fields, a purity number cannot be reproduced or compared. The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) shows how to read the header against the chromatogram.

The identity panel should include a deconvoluted mass spectrum, not just a table row. For Selank, the expected mass is 751.9 Da; for Semax, 813.9 Da. A report that lists a nominal molecular weight without charge states has not shown how the mass was derived. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) explains the calculation and the common adducts.

The content panel should state the method and the result. Amino acid analysis and nitrogen determination are both acceptable, but they do not produce identical numbers. The buyer should compare results from the same method across lots, not mix methods in a trend chart.

## Sourcing and lot verification

Sourcing either peptide begins with a specification, not a price. The specification should name the sequence, the salt form, the fill mass, the purity method, the content method, the endotoxin limit where applicable, and the storage condition. The supplier's quotation should reference that specification, and the purchase order should carry it as an acceptance criterion.

The next step is lot allocation. Ask which lot will ship, how many vials are available from that lot, and whether the certificate covers the same lot. A supplier that pools multiple lots under one certificate removes the ability to compare batch-to-batch results. For a study that needs a homogeneous material, a single-lot allocation is worth paying for.

The third step is a sample order. Three vials from one lot is a workable default: one for the analytical laboratory, one for retention, and one for a working aliquot. Test identity, purity, water, content, and endotoxin where the study requires it. Compare the retest result with the supplier certificate. A difference that the supplier can explain with raw data is a normal analytical variance; a difference that the supplier dismisses is a reason to stop.

The fourth step is the import file. Keep the commercial invoice, packing list, air waybill, and any permit separate from the analytical file but cross-referenced. The product description on the invoice should match the specification sheet, not the marketing page. The [customs clearance guide](/blog/research-peptide-customs-clearance-a-professional-b2b-sourcing-guide-2026/) covers the document set and the limits of a seller's shipping promise.

| Stage | Action | Evidence to keep |
| --- | --- | --- |
| Specification | Write sequence, salt, fill, methods, limits | Signed specification version |
| Quote | Compare cost per mg of peptide, not per vial | Quotation with pack configuration |
| Allocation | Confirm lot, quantity, certificate revision | Written allocation notice |
| Sample | Order three vials and test one | Receiving photos and lab report |
| Acceptance | Compare retest with supplier COA | Signed acceptance decision |
| Retention | Store two vials at the labeled condition | Retention log with location and date |

## A sample-first evaluation

A sample-first evaluation is cheaper than a failed study and more informative than a supplier questionnaire. The evaluation should answer three questions: does the lot match the certificate, does the certificate match the specification, and does the material behave as the method expects?

The first question is a document check. Photograph the vial label, the cake, and the packing list at receipt. Compare the lot string across the three. A punctuation difference is a warning, not a typo. The second question is an analytical check. Send one vial to a contract laboratory and ask for identity, purity, water, content, and endotoxin. The third question is a handling check. Reconstitute a small aliquot in the buffer the assay will use and observe whether it dissolves completely. An insoluble or hazy solution is a formulation problem that a purity certificate will not reveal.

Record the results in a lot file that can be retrieved by lot number. The file should include the specification, quotation, proforma, invoice, packing list, certificate, raw data, receiving inspection, laboratory report, and retention log. The [documentation package guide](/blog/peptide-documentation-package/) lists the records in the order a reviewer will ask for them.

## Choosing by research question, not by ranking

The choice between Selank and Semax should follow the research question, not a supplier's ranking. A study that needs a Tuftsin-derived sequence with an arginine-rich profile has a different analytical method and impurity profile from a study that needs an ACTH(4–10) analogue with a methionine residue. The certificate, the stability data, and the handling instructions should match the compound, not a generic peptide category.

A laboratory that uses both compounds should keep separate specifications, separate methods, and separate retention samples. A shared "neuro-peptide" folder invites the kind of cross-product certificate reuse that is difficult to detect after the fact. The [quality testing page](/peptide-quality-testing/) describes the analytical scope used for research peptides, and the [catalog](/catalog/) lists the current presentations.

For a first order, the safest sequence is a small lot-specific purchase followed by independent testing. For a repeat order, the safest sequence is a trend review followed by a comparability check if the supplier changes the route, the purification method, or the lyophilization cycle. The compound name is the same in both cases; the material may not be.

## The Author's Take

**Position.** For Selank versus Semax, I would choose the supplier that can explain the difference between the two certificates, not the one that offers the lower price for a combined "neuro-peptide" listing. The sequences are different, the masses are different, and the impurity risks are different. A supplier that treats them as one category has not done the analytical work.

**Reasoning.** The two compounds differ by about 62 Da and by the presence of methionine, arginine, and histidine. Those differences change the HPLC method, the oxidation risk, and the counterion load. A buyer who accepts a generic certificate is not comparing Selank and Semax; they are comparing two labels. The cost of a lot-specific certificate and a three-vial sample is small compared with the cost of repeating a study with the wrong sequence.

**Disclosure.** Peptides of China sells research-use peptides. This article is a sourcing and quality judgment, not an effects claim, a dosing guide, or medical advice. Both compounds are for laboratory research only and are not for human or veterinary use. No statement here should be read as a promise of purity, import clearance, or regulatory status.

## Sources

1. National Center for Biotechnology Information. PubChem Compound Summary: Selank. https://pubchem.ncbi.nlm.nih.gov/compound/Selank
2. National Center for Biotechnology Information. PubChem Compound Summary: Semax. https://pubchem.ncbi.nlm.nih.gov/compound/Semax
3. Functional Connectomic Approach to Studying Selank and Semax Effects. *Doklady Biological Sciences* (2020). https://pubmed.ncbi.nlm.nih.gov/32342318/
4. ICH Q2(R2), Validation of Analytical Procedures (2023). https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf
5. United States Pharmacopeia, USP–NF General Chapter <621> Chromatography. https://www.usp.org/usp-nf
6. U.S. Food and Drug Administration. Bioanalytical Method Validation: Guidance for Industry (2018). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/bioanalytical-method-validation-guidance-industry
7. National Center for Biotechnology Information. PubMed record 41479572, Semax peptide research. https://pubmed.ncbi.nlm.nih.gov/41479572/
8. National Center for Biotechnology Information. PubMed record 41171324, Semax and intracellular calcium dynamics. https://pubmed.ncbi.nlm.nih.gov/41171324/
9. National Institute of Standards and Technology. Survey of peptide quantification methods and their reproducibility. https://www.nist.gov/publications/survey-peptide-quantification-methods-and-their-reproducibility-comparison-case-study
