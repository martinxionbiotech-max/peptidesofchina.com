---
title: "Semax Dosage in Research: Why mg Ranges Do Not Transfer"
slug: "semax-dosage-mg-per-day"
description: "Why a single daily milligram figure for Semax does not transfer across studies, and how labs calculate stock concentrations correctly."
author: "POC Tech Team"
updated: "2026-12-04"
---
There is no single "mg per day" figure for Semax that transfers from one study to another, and this page will not invent one. The published literature reports exposure in different units, on different species and models, with different endpoints and different analytical methods. A number copied from one paper into another setting is not a dose; it is an unverified assumption wearing the clothes of a protocol.

What a laboratory can do is calculate concentrations correctly, account for peptide content and salt form, and state the basis of every number. That is the useful version of the "Semax dosage" question. This page covers the unit conversions, the certificate fields, and the common arithmetic errors that make a nominal milligram figure misleading. It does not provide human dosing, administration, or clinical guidance.

## The short answer

Semax is a seven-residue peptide with the sequence Met-Glu-His-Phe-Pro-Gly-Pro. A milligram of lyophilized powder is not a milligram of peptide, because the powder contains water, counterions, and residual solvents. A milligram-per-kilogram figure from an animal study is not a human milligram figure. A milligram-per-milliliter stock is not a molar concentration until the molecular weight and peptide content are applied.

The only defensible approach is to report the basis: mass of powder, purity, water content, counterion, net peptide content, molecular weight, volume, and final molarity. If a supplier or a protocol cannot state those fields, the number is not reproducible.

## What published Semax studies actually report

The Semax literature is mostly preclinical and molecular. Studies have reported changes in neurotrophin expression in rat brain, effects in cell and tissue models, and stability of the peptide in biological media. Those are research findings at the level of the model used. They are not human dose recommendations.

A 2003 study reported that the heptapeptide stimulated BDNF expression in different areas of the rat brain in vivo. A 2007 study examined neurotrophin gene expression in rat brain after Semax administration. A 2013 study examined the stability of acetylated Semax in various biological media. A 2004 clinical report discussed Semax in the context of optic-nerve disease. Each paper has its own model, endpoint, and reporting conventions.

The practical point is not that one paper is better than another. It is that "Semax dosage" is not a single variable across this literature. The route, the vehicle, the species, the exposure time, and the analytical endpoint all change the meaning of the number.

## mg, mg/kg, and molarity are different units

A milligram is a mass. A milligram per kilogram is a mass normalized to body weight. A molar concentration is a number of molecules per volume. Converting between them requires the molecular weight and, for a salt, the peptide content.

| Unit | What it expresses | What is needed to convert |
|---|---|---|
| mg | Mass of powder or peptide | Purity and peptide content to get peptide mass |
| mg/kg | Mass per body weight | Species, body weight, and route context; not directly transferable |
| mg/mL | Mass concentration | Molecular weight to convert to molarity |
| mM or µM | Molar concentration | Molecular weight and peptide content |
| mol | Amount of substance | Mass divided by molecular weight |

For Semax free peptide, the calculated molecular weight is approximately 813.9 Da. A 1 mg/mL solution of the free peptide is therefore about 1.23 mM, assuming complete dissolution and no salt correction. A 100 µM solution requires about 81.4 µg/mL of free peptide. Those are laboratory stock calculations, not dosing figures.

The N-acetyl and C-terminal amide modifications change the mass. The acetyl group adds about 42 Da, and the amide replacement removes about 1 Da, so the doubly modified analogue is roughly 41 Da heavier than the free peptide. A concentration calculated with the wrong molecular weight will be off by several percent before any analytical error is considered.

## Peptide content: why 5 mg is not 5 mg of peptide

Lyophilized peptide powder is not pure peptide. It contains water, counterions, and residual solvents from synthesis and purification. A certificate that reports 98% HPLC purity is reporting an area percentage, not a mass fraction.

A realistic mass balance for a research peptide looks like this: 98% HPLC area purity, 5% water by Karl Fischer, and an acetate counterion that contributes several percent of the mass. The net peptide content can land between 70% and 85%. That means a 5 mg vial may contain 3.5 to 4.3 mg of peptide, not 5 mg.

If a protocol calls for a mass concentration, the calculation should use net peptide content, not nominal fill. If it calls for a molar concentration, the calculation should use the peptide mass and the molecular weight. The difference between those two approaches is one of the most common sources of irreproducible results.

The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) explains how purity, water, counterion, and net content fit together. The [molecular weight verification guide](/blog/peptide-molecular-weight-verification-steps/) covers the identity side. The [Semax catalog listing](/catalog/semax/) and the [N-acetyl Semax amidate listing](/catalog/na-semax-amidate/) show the batch fields available for each form.

## Reconstitution math for laboratory stock solutions

The calculation is straightforward once the basis is defined. For a stock solution:

- mass of peptide (mg) = nominal fill (mg) × purity fraction × net peptide fraction
- concentration (mg/mL) = mass of peptide (mg) ÷ volume of diluent (mL)
- molarity (M) = concentration (g/L) ÷ molecular weight (g/mol)

A worked example: a 5 mg vial with 98% HPLC purity and 80% net peptide content contains about 3.92 mg of peptide. Dissolved in 2.00 mL of diluent, the concentration is 1.96 mg/mL. For a peptide with a molecular weight of 813.9 Da, that is about 2.41 mM.

Two practical points follow. First, the diluent volume is the final volume, not the volume added, if the powder contributes a significant volume. For most lyophilized peptides the difference is small, but it should be stated. Second, the stock should be mixed gently and inspected for undissolved particles before it is used. A cloudy stock is not a concentration; it is a suspension.

The [peptide solubility troubleshooting guide](/blog/peptide-solubility-troubleshooting/) covers pH, buffer, and counterion effects that can change the achievable concentration.

## Purity correction in practice

Purity correction is not optional when the study compares concentrations across batches. A 95% pure batch and a 98% pure batch at the same nominal mass contain different amounts of peptide. If the assay readout is concentration-dependent, that difference can look like a biological effect.

There are three common errors. The first is using the nominal fill as the peptide mass. The second is using HPLC purity as if it were a mass fraction. The third is ignoring the counterion. Each error inflates the calculated peptide amount, and the inflation is not constant across batches.

A simple correction worksheet prevents most of them. Record the nominal fill, the purity result, the water result, the counterion result, the net peptide content, the molecular weight, the final volume, and the calculated molarity. If a field is missing, write "not tested" rather than assuming a value. A missing field is a documented uncertainty; an assumed value is a hidden one.

## Stability after reconstitution

A lyophilized peptide and a reconstituted peptide are different materials for stability purposes. The lyophilized form has low water activity and usually requires cold storage. The reconstituted form is an aqueous solution where hydrolysis, oxidation, aggregation, and microbial growth can proceed.

A laboratory handling note should state the diluent, the final concentration, the storage temperature, the maximum time in use, and the freeze–thaw policy. Aliquoting before freezing reduces repeated freeze–thaw cycles. A recovery check after one freeze–thaw cycle is a useful validation step for a new formulation.

Those are handling controls, not stability claims. A supplier's stability data for a lyophilized batch does not establish the stability of a reconstituted solution. The [Semax half-life review](/blog/semax-half-life/) discusses the difference between plasma stability, tissue stability, and formulation stability, and the [analogue comparison](/blog/semax-vs-n-acetyl-semax-amidate-what-the-evidence-shows/) covers the terminal-modification question.

## What a Semax certificate should contain

A certificate for Semax should identify the molecule and the batch, and it should report the measurements that affect concentration calculations.

| Certificate field | Why it matters for a laboratory |
|---|---|
| Sequence and terminal modifications | Distinguishes Semax from N-acetyl Semax amidate and other analogues |
| Molecular weight or formula | Required for molarity calculations |
| Salt form | Changes peptide mass per milligram of powder |
| HPLC method and purity result | Defines the purity basis and the integration threshold |
| Mass spectrometry result | Confirms composition; does not confirm sequence order alone |
| Water content | Part of the net peptide content calculation |
| Counterion content | Part of the net peptide content calculation |
| Net peptide content | Converts nominal fill to peptide mass |
| Endotoxin result, if applicable | Relevant to selected preclinical protocols |
| Batch number and analysis date | Links the certificate to the vial |

A certificate that reports only "purity 99%" is not enough to calculate a concentration. It is a marketing number until the method and the mass balance are attached.

## A calculation checklist for the lab

1. Confirm the exact sequence and terminal modifications.
2. Confirm the salt form and the molecular weight used for the calculation.
3. Record the nominal fill and the batch number.
4. Apply the purity result, the water content, and the counterion result to estimate net peptide content.
5. Decide whether the protocol needs mass concentration or molar concentration.
6. Calculate the final volume, not just the volume added.
7. Record the diluent, the mixing method, and the appearance of the solution.
8. Label the stock with the concentration basis, the date, and the operator.
9. Retain a sample for a third-party retest if the batch is new.

The checklist is deliberately explicit because the alternative is a number without a basis. A concentration that cannot be reconstructed from the notebook is not a measurement.

## The Author's Take

**Position.** I would remove the phrase "Semax dosage" from a laboratory protocol entirely and replace it with "nominal concentration, basis, and route of administration in the cited model." The first phrase invites a number that travels badly. The second forces the writer to state what the number means.

**Reasoning.** The published Semax literature is mostly preclinical, and the papers differ in species, model, endpoint, and analytical method. Even if two papers use the same milligram figure, they may not be measuring the same exposure. The concentration calculation is the part the laboratory controls, and it depends on peptide content, salt form, and molecular weight. A supplier that provides those fields makes the calculation possible; one that does not makes it guesswork.

**Disclosure.** POC Tech Team is the editorial and technical team of Peptides of China, a supplier of research materials. This article is a laboratory-methods and sourcing judgement, not medical advice. It does not provide human dosing, administration, or clinical guidance, and all materials discussed are for laboratory research only.

## Sources

1. Shevchenko KV, Nagaev IY, Andreeva LA, et al. Stability of Semax acetyl to proteolysis in various biological media. *Doklady Biological Sciences*. 2013;449:110–112. https://pubmed.ncbi.nlm.nih.gov/23652441/
2. Dolotov OV, Seredenina TS, Levitskaya NG, et al. The heptapeptide SEMAX stimulates BDNF expression in different areas of the rat brain in vivo. *Doklady Biological Sciences*. 2003;391:292–295. https://pubmed.ncbi.nlm.nih.gov/14556513/
3. Agapova TY, Agniullin YV, Shadrina MI, et al. Neurotrophin gene expression in rat brain under the action of Semax, an analogue of ACTH4–10. *Neuroscience Letters*. 2007;417(2):201–205. https://doi.org/10.1016/j.neulet.2007.02.042
4. Sheremet NL, Gundorova RA, Kashnikova OA, et al. An experimental substantiation for using the Semax neuroprotector in the treatment of optic-nerve diseases. *Vestnik Oftalmologii*. 2004;120(6):25–27. https://pubmed.ncbi.nlm.nih.gov/15678666/
5. International Council for Harmonisation. ICH Q6B: Specifications — test procedures and acceptance criteria for biotechnological/biological products. https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf
6. U.S. Food and Drug Administration. Pyrogen and endotoxins testing: questions and answers. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/pyrogen-and-endotoxins-testing-questions-and-answers
7. U.S. Pharmacopeia. USP–NF general chapters, including <85> Bacterial Endotoxins Test. https://www.usp.org/usp-nf
8. U.S. Code of Federal Regulations. 21 CFR 211.94: Drug product containers and closures. https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-E/section-211.94
