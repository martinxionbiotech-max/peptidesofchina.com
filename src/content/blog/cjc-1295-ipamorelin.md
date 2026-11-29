---
title: "CJC-1295 and Ipamorelin Blend: DAC Chemistry, Mass, and Release Testing"
slug: "cjc-1295-ipamorelin"
description: "A 3.4 kDa GRF analog and a 0.7 kDa secretagogue in one vial. What the DAC maleimide does, which impurity to look for, and how to assay two peptides of very different size."
author: "POC Tech Team"
updated: "2026-11-29"
---
**CJC-1295 and ipamorelin are paired because they act on different parts of the same axis, but analytically they have almost nothing in common.** CJC-1295 is a 29-residue GRF analog of roughly 3.4 kDa, and the DAC version carries a maleimidopropionyl group that forms a covalent bond with serum albumin. Ipamorelin is a five-residue peptide of about 712 Da. One is large, hydrophilic, and prone to aggregation; the other is small, hydrophobic, and easy to lose to surfaces. A single HPLC gradient rarely serves both well, and a single mass confirmation never does.

The blend is also where a specific degradation product matters. The maleimide on CJC-1295 hydrolyses to a ring-opened species that is 18 Da heavier than the parent. It has no albumin-binding function, it co-elutes near the main peak on many methods, and it is invisible on a certificate that reports only "purity 98.5%". For a buyer comparing two lots, that single impurity is a better indicator of process control than the headline purity number.

## Two Molecules, One Vial, Two Sets of Problems

The pairing logic is pharmacological: a GRF analog supplies the releasing-hormone signal, and a ghrelin-receptor agonist supplies a secretagogue signal at a different receptor. That is the rationale for a blend product. The analytical consequence is that the two components differ in every parameter a method depends on: mass, hydrophobicity, charge, aggregation tendency, and stability pH.

CJC-1295 without DAC is the modified GRF(1-29) sequence, with four substitutions that reduce enzymatic cleavage: D-Ala at position 2, Gln at 8, Ala at 15, and Leu at 27. The DAC version adds a maleimidopropionyl linker through a lysine side chain. The linker is what binds albumin covalently after administration, and it is the reason the compound's residence time is measured in days rather than minutes. In vitro, the same linker is a reactive electrophile that hydrolyses in water.

Ipamorelin is Aib-His-D-2-Nal-D-Phe-Lys-NH2, a pentapeptide with a C-terminal amide and a non-natural naphthylalanine residue. Its selectivity for the ghrelin receptor over related secretagogue receptors is the property most discussed in the literature, and the 1998 characterization paper remains the standard reference for that claim.

## The DAC Maleimide: What It Does and How It Fails

A maleimide reacts with a thiol to form a thioether bond. In serum, the relevant thiol is the free cysteine-34 of albumin, and the resulting conjugate is what circulates for days. The reaction is fast at neutral pH, which is convenient in vivo and inconvenient in a vial: water is always present, and the same electrophile will react with hydroxide in a slow side reaction.

The hydrolysis product is the ring-opened maleamic acid, 18.0106 Da heavier than the closed maleimide. It retains the peptide backbone and the GRF sequence, so it is not a sequence variant; it is a linker variant. On a C18 column it often elutes just before or just after the parent, depending on the gradient, and it can be mistaken for a sequence impurity if the method does not resolve it.

Three consequences follow for release testing:

- A purity figure that does not specify resolution between the parent and the +18 Da species is not informative about DAC integrity.
- A stability protocol that holds the reconstituted solution at neutral pH for days will generate the hydrolysis product, and the loss is not recoverable.
- A mass confirmation that reports only the intact mass will miss the hydrolysed fraction unless the spectrum is examined for the +18 Da envelope.

For a formulation buffer, the practical answer is acidic: acetate at pH 4.5–5.5 slows maleimide hydrolysis and keeps the GRF sequence away from its aggregation-prone pH range. That is also the buffer most lyophilized CJC-1295 products are built around.

## Ipamorelin: Small, Hydrophobic, and Easy to Lose

A 712 Da peptide behaves differently from a 3.4 kDa one at every step. It diffuses faster, adsorbs more readily to plastic, and passes through some ultrafiltration membranes that retain larger peptides. Its hydrophobicity, driven by the naphthylalanine and phenylalanine residues, makes it stick to C18 and to container walls.

Three handling points follow:

**Adsorption.** At concentrations below 0.1 mg/mL, a meaningful fraction of ipamorelin can bind to polypropylene and to the vial wall. Low-binding tubes and a pre-rinse of filters with the same buffer reduce the loss. A recovery experiment, spiking a known amount and measuring what remains, is the only way to know the loss for a given container.

**Chromatographic retention.** The naphthyl side chain gives strong retention on C18, often requiring a higher organic fraction than the CJC-1295 peak. A gradient that starts at 5% B and runs to 65% will elute both, but the ipamorelin peak may sit close to the wash step, where baseline rises and integration becomes unreliable.

**Terminal amide.** The C-terminal amide is part of the identity. A free-acid variant is 1 Da lighter and can arise from incomplete amidation. At 712 Da, a unit-resolution mass check cannot distinguish the two; a high-resolution instrument can.

## Identity: Mass Ranges and Charge States

| Component | Residues | Approximate mass | Characteristic ions | Identity risk |
|---|---|---|---|---|
| CJC-1295 with DAC | 29 + linker | ~3.6 kDa | 900–1200 m/z envelope, 3+ to 4+ | Linker hydrolysis (+18 Da); albumin adduct if handled in serum-containing buffer |
| CJC-1295 without DAC | 29 | ~3.4 kDa | 850–1150 m/z envelope, 3+ to 4+ | Deamidation (+1 Da); N-terminal pyroglutamate (−17 Da) |
| Ipamorelin | 5 | ~712 Da | 713 [M+H]⁺; 357 [M+2H]²⁺ | Free acid vs amide (1 Da); Aib loss |

At 3.6 kDa, a 5 ppm mass accuracy is about 0.018 Da, which is enough to separate a deamidation from the parent. At 712 Da, the same relative accuracy is 0.0036 Da, and the amide-versus-acid question becomes trivial for a high-resolution instrument and impossible for a low-resolution one. The instrument class matters more than the reported number, which is why a certificate should name it.

Deconvolution of the large component needs care when the sample is a blend. The CJC-1295 charge envelope overlaps the low-mass region where ipamorelin appears as a singly charged ion. An infusion experiment can separate them by mass, but a chromatographic run is cleaner: the two components elute at different times, and each can be mass-confirmed in its own window.

## Assay Strategy: Two Methods Beat One Compromise

A single gradient can separate the two components for identity purposes, but a single assay method rarely quantifies both well. The reason is linear range and response factor. Ipamorelin at 712 Da has a different molar absorptivity per milligram than CJC-1295 at 3.6 kDa, and the two peaks may differ by an order of magnitude in area for a 1:1 mass blend.

A workable release design uses two methods:

| Method | Purpose | Key parameters | Acceptance criterion |
|---|---|---|---|
| RP-HPLC, method A | CJC-1295 assay and purity | C18, 4.6 × 250 mm, 5 µm, 300 Å; 0.1% TFA; 20–55% B over 30 min; 214 nm; 1.0 mL/min; 35 °C | 95.0–105.0% of label; resolution ≥1.5 from the +18 Da species |
| RP-HPLC, method B | Ipamorelin assay and purity | C18, 4.6 × 150 mm, 5 µm, 300 Å; 0.1% TFA; 15–45% B over 20 min; 214 nm; 1.0 mL/min; 35 °C | 95.0–105.0% of label; RSD ≤2.0% across six injections |
| LC-MS infusion | Identity of both components | ESI positive, 5 ppm accuracy, deconvolution | Observed mass within 0.1% of theoretical |
| Karl Fischer | Water content | Coulometric titration | ≤5.0% w/w |

The criteria in the table are in-house limits, not compendial ones. What matters is that each is written before the batch is released and that the certificate reports the measured value against it. ICH Q2(R2) is the reference framework for demonstrating that the method is fit for its purpose; a supplier who cannot describe accuracy, precision, and specificity for the assay has not validated it.

## Buffer, pH, and Cold Chain

CJC-1295 with DAC is most stable in the pH 4.5–5.5 range, where maleimide hydrolysis is slow and the GRF sequence is below its aggregation-prone window. Acetate is the usual buffer. Phosphate at neutral pH is a poor choice for a maleimide-containing peptide: it accelerates hydrolysis and offers no compensating benefit.

Ipamorelin is less pH-sensitive but more surface-sensitive. The same acetate buffer works for both, which is one argument for formulating the blend in acetate rather than trying to optimize each component separately.

Lyophilized cakes should be stored at 2–8 °C, protected from light, and equilibrated to room temperature before opening to prevent condensation on the cake. ICH Q1A(R2) long-term and accelerated conditions are the reference for any shelf-life claim; a supplier who quotes 24 months without stability data is quoting a convention, not a result.

Reconstituted solutions are a different product. The maleimide will hydrolyse over days at neutral pH even at 4 °C, and the rate increases with temperature. If a study requires a reconstituted stock, the buffer pH and the time between reconstitution and use belong in the method record, not in a note.

## Sourcing Checklist for a GHRH/GHRP Blend

Six questions separate a documented blend from a repackaged one.

1. **Which CJC-1295 form is in the vial, with DAC or without?** The masses differ by roughly 200 Da, and the handling requirements differ more than that.
2. **Does the certificate report resolution between the main peak and the +18 Da species?** If not, DAC integrity is unmeasured.
3. **What is the assay standard for each component, and what is its assigned purity?** One standard cannot quantify both peptides.
4. **Is the fill verified by content uniformity across ten vials, or only by total fill weight?** A 1:1 mass blend can be homogeneous by weight and uneven by component.
5. **What is the moisture result, and what is the specification?** Water above 5% shortens the shelf life of the maleimide.
6. **Was the blend compounded in one bulk solution or dry-mixed?** The answer determines whether uniformity is a filling property or a mixing property.

For the compound-level comparison, the [CJC-1295 versus ipamorelin technical comparison](/blog/cjc-1295-vs-ipamorelin-a-technical-comparison-for-strategic-peptide-sourcing/) covers receptor targets and research framing, and the [DAC versus no-DAC note](/blog/dac-vs-no-dac/) explains why the two CJC-1295 forms are not interchangeable. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) covers the mass calculation, the [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) covers method choice, and the [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) covers the document itself. Vial formats are listed in the [blend catalog entry](/catalog/cjc-1295-ipamorelin/), with the [DAC form](/catalog/cjc-1295-with-dac/) and [ipamorelin](/catalog/ipamorelin/) available separately.

## The Author's Take

**Position.** For a CJC-1295 blend, I would rather see a certificate with a stated +18 Da impurity result and a resolution figure than a certificate with a 99.5% purity claim and no method detail. The impurity tells you whether the maleimide survived manufacturing and storage; the purity number tells you how the integrator was configured.

**Reasoning.** The DAC linker is the functional part of the molecule and the most fragile part of the vial. It hydrolyses in water, and the product of that hydrolysis is analytically silent on many routine methods because it elutes close to the parent and carries the same UV chromophore. A supplier who measures it has built a method that resolves it, which implies method development rather than method inheritance. That is a stronger signal of process control than a tenth of a percent on a headline purity figure.

**Disclosure.** Peptides of China sells research peptides, including CJC-1295 and ipamorelin formats. This article describes analytical chemistry and sourcing judgment. It is not an effects claim, a dosing guide, or medical advice. The compounds discussed are supplied for laboratory research only, and buyers should confirm local regulatory requirements before ordering.

## Sources

- USP &lt;621&gt; Chromatography. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- USP &lt;85&gt; Bacterial Endotoxins Test. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- ICH Q6B Specifications: Test Procedures and Acceptance Criteria for Biotechnological/Biological Products. [database.ich.org](https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf)
- ICH Q1A(R2) Stability Testing of New Drug Substances and Products. [database.ich.org](https://database.ich.org/sites/default/files/Q1A%28R2%29%20Guideline.pdf)
- ICH Q2(R2) Validation of Analytical Procedures (2023). [database.ich.org](https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf)
- FDA Guidance for Industry: Bioanalytical Method Validation (2018). [fda.gov](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/bioanalytical-method-validation-guidance-industry)
- Raun, K. et al. Ipamorelin, the first selective growth hormone secretagogue. *European Journal of Endocrinology* 139(5):552–561 (1998). [pubmed.ncbi.nlm.nih.gov/9849822](https://pubmed.ncbi.nlm.nih.gov/9849822/)
- Systematic evaluation of maleimide spacer impact on drug-linker deconjugation in antibody-drug conjugates ex vivo and in vivo. *Bioconjugate Chemistry* (2026). [pubmed.ncbi.nlm.nih.gov/41914906](https://pubmed.ncbi.nlm.nih.gov/41914906/)
- 21 CFR Part 11 — Electronic Records; Electronic Signatures. [ecfr.gov](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)
