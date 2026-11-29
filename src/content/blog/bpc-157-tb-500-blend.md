---
title: "BPC-157 and TB-500 Blend: How to Verify a Two-Component Vial"
slug: "bpc-157-tb-500-blend"
description: "Two peptides in one lyophilized cake create specific analytical problems. Here is what a blend certificate must report, and which tests catch a mislabelled or uneven vial."
author: "POC Tech Team"
updated: "2026-11-29"
---
**A BPC-157 and TB-500 blend is two separate peptides filled into one vial, not a new molecule, and it has to be released as two products.** That single fact drives every analytical decision that follows. The certificate needs an identity confirmation and a purity figure for each component, an assay for each component against its own reference standard, and a fill check that proves both are present at the labelled amount in the same cake. A certificate that reports one "purity: 99.1%" for a two-component vial has measured the wrong thing, or measured only the larger peak.

Blends are popular because they simplify handling: one vial, one reconstitution, one lot number to track. That convenience moves risk from the bench to the release testing. Two peptides with different hydrophobicity, different masses, and different stability profiles share a single lyophilization cycle, a single moisture specification, and a single container. Each of those shared parameters is a place where one component can fail while the other passes.

## What the Label Is Actually Claiming

A 10 mg / 10 mg blend label makes four separate claims: 10 mg of BPC-157, 10 mg of TB-500, both in the same vial, both at the stated purity. The peptide content claim is usually expressed as the mass of the peptide free base or the acetate salt, and those are not the same number. A vial labelled 10 mg as acetate can contain roughly 9 mg of peptide plus counterion and water. The certificate should state which convention it uses, because a buyer comparing two suppliers' 10 mg vials may be comparing two different quantities.

BPC-157 is a synthetic pentadecapeptide, 15 residues, with an average mass near 1419.5 Da and a monoisotopic mass near 1418.7 Da. TB-500 is the N-acetylated fragment corresponding to thymosin β4 residues 17–23, seven residues, with an average mass near 889 Da; the free acid and the C-terminal amide differ by about 1 Da, and that difference is not cosmetic. A certificate that lists "TB-500" without naming the terminal form has left the identity ambiguous at the level mass spectrometry resolves.

## Why a Blend Is Harder to Release Than a Single Peptide

Four problems appear in blend testing that do not appear in single-peptide testing.

**Co-elution.** The two components may have similar retention on a C18 column. If they elute within a fraction of a minute of each other, an integrator will either merge the peaks or split them arbitrarily, and the purity number becomes an artefact of the integration parameters. The method has to demonstrate resolution, not assume it.

**Reference standards.** Each component needs its own qualified standard for assay. Using BPC-157 as the standard for both, or quantifying TB-500 against a BPC-157 curve, produces a number with no traceable basis. The certificate should name the standard lot and its assigned purity for each component.

**Mass balance.** A 20 mg vial that assays 10.2 mg of BPC-157 and 7.4 mg of TB-500 is 17.6 mg of peptide, not 20 mg. The difference is water, counterion, and possibly a filling error. Karl Fischer moisture and counterion content explain part of the gap; the rest has to be accounted for or the fill is out of specification.

**Sampling.** Blend uniformity is a property of the powder, not of the vial. If the two lyophilized cakes were filled from a single bulk solution, uniformity is set at filling. If they were filled as separate powders or blended dry, uniformity depends on mixing and can vary vial to vial. The certificate's sampling plan tells you which process was used.

## Identity: Two Masses in One Spectrum

Mass spectrometry handles a blend well when the mass difference is large enough and the charge envelopes do not overlap. BPC-157 at 1419.5 Da and TB-500 at 889 Da are far enough apart that a single infusion experiment resolves both.

| Component | Residues | Average mass | Monoisotopic mass | Ions to expect (m/z) |
|---|---|---|---|---|
| BPC-157 | 15 | 1419.5 Da | 1418.7 Da | 710.8 [M+2H]²⁺; 474.2 [M+3H]³⁺; 355.9 [M+4H]⁴⁺ |
| TB-500 (free acid) | 7 | 889.0 Da | 888.5 Da | 890.0 [M+H]⁺; 445.5 [M+2H]²⁺ |
| TB-500 (C-terminal amide) | 7 | 888.0 Da | 887.5 Da | 889.0 [M+H]⁺; 445.0 [M+2H]²⁺ |

The practical tolerance depends on the instrument. A single quadrupole run at unit resolution confirms that a peak exists near the expected mass, which is weak evidence. A time-of-flight or Orbitrap instrument at 5 ppm resolves 0.007 Da at 1419 Da and can distinguish the amide from the free acid at 889 Da. Buyers who receive only a low-resolution mass confirmation should treat the terminal-form question as open.

Deconvolution matters for the larger component. BPC-157 sprayed from an acidic mobile phase typically appears as a charge envelope from 2+ to 4+, and the reported mass is the deconvoluted value. A certificate that reports a single m/z without stating the charge state has reported a number that cannot be checked without re-running the sample.

## Separation: Gradient Design When Peaks Sit Close

Reversed-phase HPLC at 214 nm is the workhorse for both components, but a gradient that suits BPC-157 alone may not resolve TB-500 from it. The method below is a reasonable starting point for a blend, and the parameters that matter are stated explicitly because a certificate without them is not comparable to any other laboratory's result.

| Parameter | Setting | Why it matters for a blend |
|---|---|---|
| Column | C18, 4.6 × 250 mm, 5 µm, 300 Å | Pore size gives the 15-mer access; 250 mm gives resolution |
| Mobile phase A | 0.1% TFA in water | Ion pairing sharpens basic residues |
| Mobile phase B | 0.1% TFA in acetonitrile | Hydrophobic elution strength |
| Gradient | 5–65% B over 30 min | Shallow enough to separate closely eluting components |
| Flow / temperature | 1.0 mL/min / 35 °C | Retention reproducibility |
| Detection | 214 nm, 4 nm bandwidth | Backbone amide absorbance; both peptides respond |
| Injection | 20 µL of a 1 mg/mL solution | Keeps the target peak within the linear range |

Resolution between the two target peaks should be reported as a number, not described as "good". A criterion of at least 1.5 between adjacent peaks is the conventional floor for baseline separation; for a release method, 2.0 is a more defensible target. If the two components co-elute under every practical gradient, the method needs a different stationary phase, a different ion-pairing agent, or a mass-directed approach rather than a longer run on the same column.

## Blend Uniformity and Fill

Uniformity is the check most likely to be skipped and most likely to fail silently. Ten vials sampled across the fill sequence, each reconstituted to the same volume and assayed for both components, gives a mean and a relative standard deviation. The criteria below are in-house release limits of the kind a contract laboratory will set with you; they are not compendial limits, and they should be written into the specification before the batch is made.

| Check | Method | Suggested criterion | Failure it catches |
|---|---|---|---|
| Fill weight | Gravimetric, 10 vials | Within ±5% of target | Pump drift during filling |
| Content uniformity, BPC-157 | RP-HPLC, 10 vials | 90.0–110.0% of label; RSD ≤5.0% | Uneven blending or stratification |
| Content uniformity, TB-500 | RP-HPLC, 10 vials | 90.0–110.0% of label; RSD ≤5.0% | Same, plus adsorption losses specific to the smaller peptide |
| Assay, each component | RP-HPLC against its own standard | 95.0–105.0% of label | Bulk weighing or compounding error |
| Water content | Karl Fischer coulometric | ≤5.0% w/w | Incomplete primary drying |
| Related substances | RP-HPLC, area percent | ≤2.0% each, no single unspecified impurity above 0.5% | Deletion sequences, oxidation, deamidation |
| Endotoxin | LAL, USP &lt;85&gt; method | Reported in EU/mg against the product limit | Contaminated bulk or water |

The moisture specification deserves a note. Lyophilized peptides are hygroscopic, and a cake at 6% water degrades faster than the same cake at 2%. A blend with two components may need the tighter end of the range because the less stable component sets the shelf life. ICH Q1A(R2) long-term conditions of 25 °C/60% RH and accelerated conditions of 40 °C/75% RH for six months are the reference framework; a research-grade supplier that has never run either condition is selling an uncharacterised shelf life.

## What the Blend Certificate Should Report

A usable certificate for a two-component vial carries, at minimum, these fields:

- Lot number, fill date, and expiry, tied to the batch record
- Identity of each component by mass, with the observed and theoretical values and the instrument type
- Purity of each component by RP-HPLC, with wavelength, column, gradient, and integration threshold
- Assay of each component against a named standard lot
- Related substances for each component, with the reporting threshold
- Water content by Karl Fischer
- Counterion content, or a statement of the salt form and its measured proportion
- Endotoxin result in EU/mg
- Sterility result, or a statement that the product is not sterile and is not intended for parenteral use
- Fill weight and uniformity data

The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) walks through the fields line by line, and the [BPC-157 certificate guide](/blog/bpc-157-certificate-of-analysis-explained-a-researchers-guide-to-verification-2026/) applies them to a single-component vial. The difference for a blend is that every identity and assay field appears twice.

## Moisture, Counterions, and the Mass You Actually Have

Two vials can both be labelled 10 mg and differ by 15% in peptide content. The gap comes from water and counterion, and both are measurable.

Trifluoroacetate is the common counterion left by reversed-phase purification. It is UV-transparent at 214 nm, so it does not appear in the purity chromatogram, and it adds mass to the vial. Acetate exchange reduces the counterion load and is one reason some suppliers quote a higher "peptide content" for the same nominal fill. Neither form is wrong; the certificate has to state which one it is, and the assay has to be calibrated against a standard of the same form.

Karl Fischer titration gives water directly. A result of 4% water on a 20 mg fill means 0.8 mg of the labelled mass is water before any counterion is counted. For a blend, the moisture result applies to the cake as a whole, so the per-component peptide content has to be calculated from the assay, not assumed from the fill weight.

## Sourcing Questions That Expose Process Control

Five questions separate a supplier who fills blends deliberately from one who combines two single-peptide lots.

**"Was the blend filled from one bulk solution or dry-mixed?"** A single bulk solution gives homogeneous vials by construction. Dry mixing of two lyophilized powders is harder to control and needs a validated mixing step and a uniformity study.

**"What is the concentration of each component in the bulk before lyophilization?"** A supplier who knows the compounding record can answer in mg/mL. A supplier who cannot answer is reselling.

**"Which standard lot was used for each assay, and what is its assigned purity?"** Reference standards are the anchor for every quantitative claim on the certificate.

**"What is the moisture specification, and what was the result for this lot?"** Anything above 5% water deserves a stability justification.

**"Does the certificate report resolution between the two peaks?"** If the method cannot separate them, the purity figures are not component-specific.

For background on the compounds themselves, the [BPC-157 vs TB-500 comparison](/blog/bpc-157-vs-tb-500/) covers mechanism and research framing, and the [TB-500 identity note](/blog/tb-500-vs-thymosin-beta-4-what-you-re-actually-getting/) explains why the fragment and the parent protein are not interchangeable. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) covers the mass calculation in more detail, and the [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains which question each method answers. Vial formats for this blend are listed in the [catalog](/catalog/bpc-157-10mg-tb-500-fragment-10mg/), with the single-component [BPC-157 page](/catalog/bpc-157/) alongside for comparison.

## The Author's Take

**Position.** A blend certificate that reports one purity number for two peptides should be rejected, and the rejection should be stated in writing before the batch ships. The analytical cost of a second assay is small; the cost of discovering at week six that one component was under-filled is a lost study.

**Reasoning.** Blends concentrate risk in the release step. The two components share a lyophilization cycle, a moisture specification, and a container, so a single process deviation can affect one while leaving the other within specification. Only per-component identity, per-component assay, and a uniformity study across vials can detect that. Suppliers who skip those steps are not necessarily fraudulent; they are often filling a blend from two single-peptide lots and relying on the input certificates. That is a legitimate process only if the blend itself is tested and the fill is verified.

**Disclosure.** Peptides of China sells research peptides, including blend formats. This article describes analytical methods and sourcing judgment. It is not an effects claim, a dosing guide, or medical advice, and the compounds discussed are supplied for laboratory research only. Batch documentation varies by product and lot; buyers who need independent confirmation should arrange third-party testing after receipt.

## Sources

- USP &lt;621&gt; Chromatography. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- USP &lt;905&gt; Uniformity of Dosage Units. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- USP &lt;85&gt; Bacterial Endotoxins Test. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- ICH Q6B Specifications: Test Procedures and Acceptance Criteria for Biotechnological/Biological Products. [database.ich.org](https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf)
- ICH Q1A(R2) Stability Testing of New Drug Substances and Products. [database.ich.org](https://database.ich.org/sites/default/files/Q1A%28R2%29%20Guideline.pdf)
- ICH Q2(R2) Validation of Analytical Procedures (2023). [database.ich.org](https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf)
- FDA Guidance for Industry: Bioanalytical Method Validation (2018). [fda.gov](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/bioanalytical-method-validation-guidance-industry)
- Thymosin β4 and actin: binding modes, biological functions and clinical applications. *Current Protein and Peptide Science* (2023). [pubmed.ncbi.nlm.nih.gov/36464872](https://pubmed.ncbi.nlm.nih.gov/36464872/)
- Possibilities for cytoprotective liver therapy, stable gastric pentadecapeptide BPC 157, and standard agents — a narrative review. *Pharmaceuticals* (2026). [pubmed.ncbi.nlm.nih.gov/42943255](https://pubmed.ncbi.nlm.nih.gov/42943255/)
