---
title: "How to Read a Peptide COA: HPLC and MS Reports"
slug: "how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports"
description: "Read a peptide certificate of analysis in a fixed order: batch linkage, identity by mass, purity by HPLC, content basis, then sterility or endotoxin claims."
author: "POC Tech Team"
updated: "2026-12-07"
---
**A peptide certificate of analysis is read in a fixed order: batch linkage first, then identity, then purity, then content, then any claim about sterility or endotoxin.** Every row should carry a method, a numeric result, units, and a specification. If one of those four is missing, the row is decorative. Most disputes about peptide quality are not disputes about chemistry; they are disputes about which number refers to which vial.

The document is usually one page. Reading it well takes about ten minutes and a calculator. This guide walks through the fields, the chromatogram, the mass spectrum, and the arithmetic that connects a purity percentage to the mass of peptide in the tube. It is written for research procurement and laboratory review, not for human use.

## The four questions a COA must answer

Before reading any result, establish what the document is claiming.

First, is it about the material you received? That requires a lot number on the vial that matches the lot number on the report, plus a product description specific enough to distinguish this peptide from a related one.

Second, what was measured? Purity and assay are different quantities. Purity describes the proportion of the target peak within the detected material. Assay describes how much of the labeled mass is the target substance. A certificate can report 99.0% purity and 78% assay without contradiction.

Third, how was it measured? The method determines the meaning of the number. An area percentage from a 280 nm run is not comparable to one from a 220 nm run. [HPLC and LC-MS answer different questions](/blog/hplc-vs-lc-ms-peptides/), and neither is a complete identity check on its own.

Fourth, what is the specification? A result without a limit cannot pass or fail. "Purity: 97.8%" is a measurement. "Purity: ≥95.0% by RP-HPLC at 220 nm" is a specification. The buyer needs both.

| Field | Question it answers | Acceptable evidence | Red flag |
| --- | --- | --- | --- |
| Lot number | Is this report about my vial? | Same lot on vial, COA, and invoice | Generic or missing lot |
| Product description | Is this the right molecule? | Sequence, salt form, and mass | "Peptide" with no sequence |
| Identity | Is the structure correct? | Mass result with method and tolerance | A theoretical mass only |
| Purity | How much of the detected material is target? | Chromatogram, method, area % | A percentage with no method |
| Assay or content | How much peptide is in the vial? | Basis, method, and result | Purity presented as content |
| Water | How much of the mass is water? | Karl Fischer result and limit | No water result |
| Counterion | Which salt form is present? | TFA or acetate, with a limit | Salt form omitted |
| Microbiology | Are sterility or endotoxin claimed? | Method, limit, numeric result | "Pass" with no method |

## Batch linkage before chemistry

A perfect chromatogram attached to the wrong lot is worse than a mediocre chromatogram attached to the right one, because it creates false confidence.

Start with the identifiers. The lot number on the vial label should match the lot number on the certificate and the lot number on the packing list. The product description should include the sequence or a catalog identifier that resolves to a sequence, the salt form, and the fill mass. If the certificate says "BPC-157 10 mg" and the vial says "BPC-157 acetate 10 mg," the report may still be for the same material, but the buyer should confirm that the tested lot is the shipped lot.

The date fields matter as well. A certificate with a manufacturing date but no release date, or a release date that precedes the manufacturing date, is a document-control problem. So is a certificate that reports results for a bulk lot while the vial carries a fill lot number with no cross-reference.

The batch record is the next layer. A certificate is a summary of tests; a batch record shows what was made, from which materials, by which process, and with which deviations. The [documentation package guide](/blog/peptide-documentation-package/) explains how the two documents fit together. For a first order, ask for a redacted batch record and check that the lot number in the record matches the certificate. A supplier that cannot produce one has not met the documentation standard, even if the certificate looks complete.

## Identity: mass, sequence, and what intact mass misses

Identity testing answers a narrower question than most buyers assume. An intact mass confirms that the molecule has the expected molecular weight. It does not confirm the amino acid sequence, because a scrambled sequence with the same composition has the same mass. It also does not confirm the position of a modification, the disulfide pairing, or the presence of a racemized residue.

For a short peptide, intact mass plus chromatographic retention is often enough for routine release. For a modified peptide, a fusion peptide, or a batch with an unexpected impurity, tandem mass spectrometry or peptide mapping is the stronger test. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) covers the arithmetic and the platform choice in detail.

A useful identity row on a COA states the method, the observed mass, the theoretical mass, the mass mode, and the tolerance. "MS: 1419.5" is not an identity result. "ESI-MS: observed 1419.48 Da, theoretical 1419.48 Da, monoisotopic, tolerance ±0.1%" is.

Mass accuracy expectations depend on the platform. A MALDI-TOF instrument is commonly specified at ±0.1% of the mass, which is about ±1.4 Da at 1,400 Da. An ESI-QTOF or Orbitrap is commonly specified at 5 ppm or better, which is about ±0.007 Da at the same mass. A certificate that applies a 5 ppm tolerance to a MALDI result, or a ±0.1% tolerance to an Orbitrap result, has mixed platforms or misunderstood the method.

## Purity: area percent and its limits

Purity by area percentage is the most reported and least understood number on a peptide COA. It answers one question: of the UV-absorbing material that eluted from the column and was integrated, what fraction had the retention time of the target? It does not answer whether the target is the right molecule, whether the vial contains water, or whether the peptide mass is correct.

The method details decide whether the number is comparable. A typical reverse-phase method uses a C18 column, 4.6 × 250 mm, 5 µm particles, a mobile phase of water and acetonitrile with 0.1% trifluoroacetic acid, a gradient of roughly 5–65% acetonitrile over 30 minutes, a flow rate of 1.0 mL/min, and detection at 214 or 220 nm. Change the column, the gradient, or the wavelength, and the area percentage can move by a percentage point or more without any change in the product.

System suitability is the check that the method worked before the sample was injected. Common acceptance criteria are a resolution of at least 2.0 between the target and the nearest impurity, a tailing factor of no more than 2.0, and a relative standard deviation of no more than 2.0% across five replicate injections. A chromatogram that fails system suitability is not a purity result; it is an instrument problem.

| Method | What it answers | What it misses | Typical specification |
| --- | --- | --- | --- |
| RP-HPLC, 214–220 nm | Purity by area, impurity profile | Identity, water, counterion | ≥95.0% or ≥98.0% area |
| LC-ESI-MS | Intact mass, some impurity mass | Sequence order, isoforms | Mass within 5–10 ppm |
| LC-MS/MS | Sequence and modification sites | Quantitation without standards | Sequence coverage ≥90% |
| Karl Fischer | Water content | Everything else | ≤5% or ≤8% |
| Ion chromatography | Counterion identity and amount | Purity, identity | TFA or acetate, stated limit |

A purity percentage can also be inflated by a narrow integration window. If the method integrates only the main peak and a small window around it, the impurities outside that window are not counted. The chromatogram should show the full run, including the baseline before and after the peak. A COA that shows only a cropped peak image has removed the evidence a reviewer needs.

## Content: water, counterion, and the mass balance

Purity is not content. A vial can contain 98% pure peptide and still deliver far less than the label mass once water and counterion are counted. This is the calculation most buyers skip.

The mass balance is:

**Peptide mass = fill mass × (1 − water fraction) × (1 − counterion fraction) × purity fraction**

Each term needs a method. Water is measured by Karl Fischer titration, which is specific for water, or by loss on drying, which measures all volatile material. Counterion is measured by ion chromatography, titration, or elemental analysis. Purity comes from the chromatogram.

A worked example makes the gap visible:

| Step | Calculation | Result |
| --- | --- | --- |
| Label fill | Given | 10.00 mg |
| Water at 6.0% | 10.00 × 0.94 | 9.40 mg dry solids |
| TFA at 15.0% of dry solids | 9.40 × 0.85 | 7.99 mg peptide plus impurities |
| Purity at 97.0% | 7.99 × 0.97 | 7.75 mg peptide |

If the label says "10 mg peptide," the vial is short by about 22.5%. If the label says "10 mg gross peptide salt," the same numbers are consistent. The difference is not a fraud finding; it is a labeling-convention problem, and it changes every concentration calculation in the study.

This is why the COA should state the basis for the assay: as-is, anhydrous, or peptide base. An assay of 97.0% on an anhydrous basis and an assay of 77.5% on an as-is basis can describe the same vial. Without the basis, the number is ambiguous.

## Microbiology: sterility and endotoxin are separate claims

A sterility result and an endotoxin result answer different questions. Sterility testing asks whether viable organisms are present. Endotoxin testing asks whether lipopolysaccharide is present, including from organisms that were killed. A batch can be sterile and still carry endotoxin.

If the COA claims sterility, the row should name the method, the sample size, the incubation conditions, and the result. If it claims endotoxin, the row should name the assay format, the limit, the numeric result, and the spike recovery at the reported dilution. "Sterile: yes" and "Endotoxin: pass" are conclusions, not data. The [endotoxin testing guide](/blog/endotoxin-testing-peptide-manufacturing/) explains the assay formats and the interference controls.

For a research peptide that is not labeled sterile, the absence of a sterility claim is not a failure. It is a scope statement. The buyer should not infer sterility from a 0.22 µm filtration step, and should not infer low endotoxin from a sterility test. Each claim needs its own evidence.

## Rejection rules and what to ask for next

A rejection decision should be written before the results arrive. The rule can be simple: any result outside the specification is a failure; a result inside the specification but within the method's uncertainty is a retest; a missing method or missing lot linkage is a documentation failure.

Three questions are worth asking before accepting a marginal result:

1. **What is the uncertainty of the method?** A purity result of 97.9% against a 98.0% limit may be inside the method's repeatability, but that does not make it a pass. The specification is the specification.
2. **Was the sample drawn from the shipped lot?** A bulk certificate and a fill-lot certificate are different documents. The vial in the buyer's hand needs the fill-lot result.
3. **What does the raw data show?** The chromatogram, the integration parameters, the mass spectrum, and the system suitability table are the evidence behind the summary. A supplier that will not share them is asking the buyer to trust a conclusion.

The [COA verification guide](/blog/coa-verified-peptides-supplier-how-to-authenticate-research-purity-in-2026/) covers the supplier-side document set, and the [quality testing framework](/peptide-quality-testing/) shows how identity, purity, content, and microbiology fit into a release decision.

## The Author's Take

**Position.** Read the batch linkage before the chemistry, and read the content calculation before the purity percentage. A perfect chromatogram attached to the wrong lot is worse than a mediocre chromatogram attached to the right one, because it creates false confidence.

**Reasoning.** The analytical methods used on peptide certificates are mature and well documented. What fails in practice is the chain between the instrument and the vial: relabeled lots, copied reports, missing method columns, and unit errors that survive because nobody multiplies the numbers out. A buyer who checks ten fields and does one calculation catches most of it in ten minutes. The remaining risk needs a laboratory, and that is a budget decision rather than a reading skill. The mass-balance calculation is the single highest-yield check, because it converts a document review into a statement about how much peptide is actually in the vial.

**Disclosure.** Peptides of China sells research peptides. This article is a sourcing and documentation judgment, not an effects claim, and every compound discussed is for research use only. Analytical results vary by product, method, and batch; buyers who need independent confirmation should arrange third-party testing after receipt.

## Sources

1. United States Pharmacopeia. General Chapter <621>: Chromatography. https://www.usp.org/usp-nf
2. United States Pharmacopeia. General Chapter <1058>: Analytical Instrument Qualification. https://www.usp.org/usp-nf
3. United States Pharmacopeia. General Chapter <731>: Loss on Drying. https://www.usp.org/usp-nf
4. United States Pharmacopeia. General Chapter <921>: Water Determination. https://www.usp.org/usp-nf
5. United States Pharmacopeia. General Chapter <1225>: Validation of Compendial Procedures. https://www.usp.org/usp-nf
6. International Council for Harmonisation. ICH Q2(R2): Validation of Analytical Procedures. https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf
7. International Council for Harmonisation. ICH Q6A: Specifications — Test Procedures and Acceptance Criteria for New Drug Substances and New Drug Products. https://database.ich.org/sites/default/files/Q6A%20Guideline.pdf
8. U.S. Food and Drug Administration. Analytical Procedures and Methods Validation for Drugs and Biologics: Guidance for Industry. 2015. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/analytical-procedures-and-methods-validation-drugs-and-biologics
9. U.S. Code of Federal Regulations. 21 CFR 211.194: Laboratory Records. https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J/section-211.194
10. International Council for Harmonisation. ICH Q3A(R2): Impurities in New Drug Substances. https://database.ich.org/sites/default/files/Q3A%28R2%29%20Guideline.pdf
