---
title: "Peptide Molecular Weight Verification: An MS Workflow"
slug: "peptide-molecular-weight-verification-steps"
description: "How to calculate theoretical peptide mass, choose MALDI-TOF or LC-ESI-MS, and set acceptance criteria that a supplier COA can be audited against."
author: "POC Tech Team"
updated: "2026-12-07"
---
**Verification is a comparison, not a measurement.** You calculate the theoretical mass of the stated sequence, acquire an intact mass on a named instrument, and decide whether the difference falls inside a tolerance you declared before the run — typically ±0.1% on MALDI-TOF or under 5 ppm on a Q-TOF or Orbitrap. A mass spectrum on its own proves that something ionized. Only the comparison proves that the vial contains the peptide on the label.

That distinction matters at the procurement stage, because many certificates of analysis report a number without the context needed to audit it. This guide covers the arithmetic, the platform choice, the sample preparation that decides whether the spectrum is interpretable, and the acceptance criteria worth writing into a purchase specification.

## What the comparison requires

Four inputs have to be fixed before any instrument time is booked:

1. **The sequence**, in single-letter code, including non-standard residues and terminal modifications.
2. **The mass mode** — monoisotopic or average — stated explicitly for both the theoretical and observed values.
3. **The charge state and adducts** assumed in the assignment, because a peak at m/z 1,160 can be a singly charged 1,159 Da peptide or a doubly charged 2,318 Da peptide.
4. **The tolerance**, in daltons or parts per million, with the instrument and calibration standard named.

A certificate that gives only "MW: 2411.7" has supplied a number that could be average mass, monoisotopic mass, or the mass of the previous lot. It cannot be audited without the other three inputs.

The four inputs are not optional metadata. A single residue change moves mass by 1–129 Da; a misassigned charge state doubles or halves the apparent mass; a sodium adduct adds 21.98194 Da; and a tolerance of 5 ppm at 4,800 Da allows only 0.024 Da of error. Each one changes the pass or fail answer.

## Mass arithmetic: monoisotopic, average, and the terminal water

A peptide is a chain of amino acid residues linked by peptide bonds. The mass of the free peptide is the sum of the residue masses plus one water molecule, because each peptide bond removes water during synthesis and the terminal groups restore it.

**Monoisotopic mass** uses the mass of the most abundant isotope of each element: carbon-12 at exactly 12.000000, hydrogen-1 at 1.007825, nitrogen-14 at 14.003074, oxygen-16 at 15.994915, and sulfur-32 at 31.972071. **Average mass** uses the natural-abundance weighted average of the isotopes. The two values are close for small peptides and diverge as the molecule grows.

A worked example with alanine is enough to show the arithmetic. The alanine residue mass is 71.03711 Da. Three residues give 213.11133 Da. Adding water at 18.01056 Da gives a monoisotopic mass of 231.12189 Da. The average mass, using an alanine residue of 71.0788 Da, is 231.25168 Da. The difference is 0.13 Da, or about 0.056%. At 4,800 Da, the same proportional difference is more than 2.5 Da, which is larger than many instrument tolerances.

| Term | Monoisotopic (Da) | Average (Da) | Note |
| --- | ---: | ---: | --- |
| Alanine residue | 71.03711 | 71.0788 | One residue in the chain |
| Water | 18.01056 | 18.01528 | Added for the free acid |
| Ala-Ala-Ala | 231.12189 | 231.25168 | Three residues plus water |
| N-terminal acetylation | +42.01057 | +42.0367 | Common modification |
| C-terminal amidation | −0.98402 | −0.9847 | Replaces OH with NH2 |
| Met oxidation | +15.99491 | +15.9994 | Sulfoxide formation |
| Deamidation | +0.98402 | +0.9847 | Asn or Gln to Asp or Glu |

The practical rule is to use monoisotopic mass for peptides below roughly 5 kDa when the instrument resolves the isotope envelope, and average mass when it does not. For a large or heavily modified peptide, the isotope envelope merges and the average mass becomes the more stable assignment. The certificate should say which one it used.

## Choosing the platform: MALDI-TOF, LC-ESI, or MS/MS

The platform determines what the number means and how much confidence to place in it.

MALDI-TOF is fast, tolerant of salts and buffers, and well suited to a quick intact-mass check. A matrix absorbs laser energy and transfers it to the analyte, producing mostly singly charged ions. The typical accuracy is ±0.1% of the mass, which is about ±1.4 Da at 1,400 Da and ±4.8 Da at 4,800 Da. That is enough to distinguish a peptide from a truncation of several residues, but not enough to confirm a single deamidation.

LC-ESI-MS couples a liquid chromatograph to an electrospray source. The peptide elutes from a column, is ionized into multiple charge states, and is measured with a mass analyzer. A Q-TOF or Orbitrap typically reaches 5 ppm or better, which is about ±0.024 Da at 4,800 Da. The chromatographic step adds a purity dimension: the mass spectrum is acquired on a peak, not on a mixture.

Tandem mass spectrometry adds sequence information. The precursor ion is fragmented, and the fragment masses are compared with the expected series. This is the method that distinguishes a scrambled sequence from the correct one, locates a modification, and confirms a disulfide pairing.

| Platform | Typical accuracy | What it answers | What it misses |
| --- | --- | --- | --- |
| MALDI-TOF | ±0.1% (1,000 ppm) | Intact mass, rough purity | Sequence, isoforms, low-abundance impurities |
| ESI-QTOF | 5 ppm or better | Intact mass with chromatographic context | Sequence without fragmentation |
| Orbitrap | 3–5 ppm | High-resolution intact mass, isotope fine structure | Sequence without MS/MS |
| LC-MS/MS | Fragment-level | Sequence, modification site, disulfide pairing | Quantitation without standards |

The choice should follow the question. A routine release test for a well-characterized peptide can use MALDI-TOF plus HPLC. A first-lot qualification, a modified peptide, or a disputed batch deserves LC-MS/MS.

## Sample preparation decides the spectrum

A mass spectrometer measures ions, not powder. Sample preparation determines whether the ions represent the peptide or the buffer.

For MALDI-TOF, the peptide is mixed with a matrix and dried on a target. Common matrices are α-cyano-4-hydroxycinnamic acid for peptides below about 3 kDa, 2,5-dihydroxybenzoic acid for a broader range, and sinapinic acid for larger proteins. A matrix-to-analyte ratio of roughly 1,000:1 to 10,000:1 is typical. Too little matrix suppresses the signal; too much creates matrix clusters that obscure the low-mass region.

For LC-ESI-MS, the sample is dissolved in a solvent compatible with the column and the source, usually water with acetonitrile and 0.1% formic acid. Trifluoroacetic acid at high concentration suppresses electrospray ionization, so a sample that was purified with TFA may need solvent exchange before infusion. A C18 desalting tip removes salts and buffers that would otherwise form adducts.

Three preparation failures account for most uninterpretable spectra:

- **Salt adducts.** Sodium and potassium ions replace protons and shift the peak by 21.98194 or 38.96371 Da. A spectrum with a ladder of adducts can be deconvoluted, but a clean spectrum is easier to audit.
- **Poor solubility.** A peptide that aggregates or precipitates never reaches the detector. The [solubility troubleshooting guide](/blog/peptide-solubility-troubleshooting/) covers the solvent and pH decisions.
- **Contaminants.** Polymers, detergents, and plasticizers dominate the low-mass region and suppress the peptide signal. A blank injection and a matrix-only spot are cheap controls.

## Reading the spectrum: charge states, isotopes, and artifacts

The first step in reading a spectrum is to identify the charge state. For a singly charged ion, the m/z spacing between isotope peaks is about 1.0 Da. For a doubly charged ion, the spacing is about 0.5 Da. For a triply charged ion, about 0.33 Da. The spacing is a direct readout of charge, and it is more reliable than guessing from the mass.

The second step is to deconvolute the multiple charge states into a single mass. Software does this routinely, but the assignment should be checked against the expected mass and the isotope pattern. A deconvoluted mass that is 22 Da above the theoretical value is probably a sodium adduct; one that is 80 Da above may be a phosphate; one that is 114 Da above may be a TFA adduct.

The third step is to inspect the baseline. A clean spectrum has a flat baseline and a signal-to-noise ratio high enough to distinguish the isotope envelope. A spectrum with a rising baseline, a broad hump, or a cluster of peaks at low mass is telling you that the sample contains something else.

- **Sodium adduct:** +21.98194 Da per sodium, visible as a ladder spaced by 22 Da.
- **Potassium adduct:** +38.96371 Da per potassium, visible as a ladder spaced by 39 Da.
- **TFA adduct:** about +113.995 Da, a peak 114 Da above the target.
- **Met oxidation:** +15.99491 Da, a peak 16 Da above the target.
- **Deamidation:** +0.98402 Da, a peak about 1 Da above the target.
- **Disulfide formation:** −2.01565 Da, a peak 2 Da below the reduced mass.

A peak that matches none of these may be a truncation, a deletion, or a different peptide. The next step is MS/MS, not a bigger tolerance.

## Acceptance criteria and ppm arithmetic

A tolerance is a decision rule, and it should be written before the data arrive. The two common expressions are relative mass accuracy and parts per million.

**Relative accuracy** is the absolute difference divided by the theoretical mass, expressed as a percentage. A 1.4 Da difference at 1,400 Da is 0.1%. **Parts per million** is the same difference multiplied by one million: 1,000 ppm. A 5 ppm tolerance at 4,800 Da is 0.024 Da.

The arithmetic is simple enough to do on a phone:

**ppm = (observed − theoretical) / theoretical × 1,000,000**

If the theoretical mass is 2,411.70 Da and the observed mass is 2,411.74 Da, the difference is 0.04 Da, or about 16.6 ppm. That passes a 20 ppm specification and fails a 10 ppm specification. The number is meaningless without the rule.

A practical acceptance scheme has three tiers:

1. **Identity screen:** observed mass within ±0.1% of theoretical. Suitable for MALDI-TOF and routine release.
2. **Confirmation:** observed mass within 10 ppm of theoretical on LC-ESI. Suitable for a first lot or a modified peptide.
3. **Structural confirmation:** MS/MS sequence coverage of at least 90% with the expected fragment ions. Suitable for a disputed batch or a new supplier.

The scheme should also state what happens when the result is outside tolerance. A retest on a fresh sample is reasonable; a retest on the same sample is not. If the second result agrees with the first, the batch fails identity and the buyer should not accept a "within instrument error" explanation without a calibration record.

## When intact mass is not enough

Intact mass confirms the composition, not the arrangement. Four problems survive an accurate intact mass:

**Sequence scrambling.** A peptide with the same amino acid composition but a different order has the same mass. Only MS/MS or peptide mapping can distinguish it.

**Modification position.** A phosphorylated peptide with the phosphate on the wrong residue has the same mass. MS/MS locates the modification.

**Disulfide pairing.** A peptide with two cysteines can form the correct disulfide or a scrambled one. The mass is the same after oxidation; the pairing is not. Enzymatic digestion and MS/MS are the usual confirmation.

**Epimerization.** A single D-amino acid changes the shape and the biological behavior without changing the mass. Chiral analysis or enzymatic digestion is needed.

For a research peptide used in a quantitative assay, these differences can matter more than a 0.1% purity shift. The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) explains how identity, purity, and content fit together, and the [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains which method answers which question.

## Auditing a supplier COA

A supplier certificate should let a reviewer reproduce the comparison. The checklist below turns that into a yes-or-no review.

| Check | Acceptable evidence | Red flag |
| --- | --- | --- |
| Theoretical mass | Stated with sequence and modifications | No sequence, no mass |
| Mass mode | Monoisotopic or average, stated | A number with no mode |
| Observed mass | Numeric value with units | "Consistent with theory" |
| Tolerance | ppm or % with the instrument named | No tolerance |
| Spectrum | Raw or annotated spectrum | A table with no spectrum |
| Calibration | Standard and date | No calibration record |
| Lot linkage | Same lot on vial, COA, and invoice | Generic COA |
| Method | Ionization, matrix or solvent, analyzer | "MS" with no detail |

A supplier that provides the first four but not the last four has given a result without a record. For a first order, ask for the raw spectrum and the calibration standard. For a repeat order, a summary may be enough if the method and lot linkage are unchanged.

The [documentation package guide](/blog/peptide-documentation-package/) lists the records that should travel with each lot, the [supplier verification protocol](/blog/china-peptide-manufacturer-verification-a-2026-b2b-sourcing-protocol/) covers the site-level checks behind the certificate, and the [quality testing framework](/peptide-quality-testing/) shows how identity results feed a release decision.

## The Author's Take

**Position.** The mass mode, not the mass value, is where most sourcing disputes are decided. A COA that reports a number without saying whether it is monoisotopic or average is not a weaker document — it is an unauditable one, and it should be treated that way in procurement.

**Reasoning.** Intact mass is only meaningful relative to a stated theoretical value at a stated tolerance on a stated platform. Remove any one of those and the number becomes decorative. Buyers who ask for monoisotopic mass, the instrument model, and the ppm figure get a document they can check in ten minutes. Buyers who accept "MW: 2411.7" get a number that could be right, could be average mass, and could belong to the previous lot. The request itself is cheap, and suppliers with real analytical control answer it without friction. Suppliers who cannot answer it have told you something useful.

**Disclosure.** Peptides of China sells research peptides. This article reflects sourcing and documentation judgment, not a claim about any compound's effects. Products are supplied for laboratory research use only, as the [research-use disclaimer](/research-use-disclaimer/) sets out, and are not for human or veterinary use. Analytical results vary by product and batch, and buyers who need independent confirmation should arrange third-party testing after receipt.

## Sources

1. United States Pharmacopeia. General Chapter <736>: Mass Spectrometry. https://www.usp.org/usp-nf
2. United States Pharmacopeia. General Chapter <1058>: Analytical Instrument Qualification. https://www.usp.org/usp-nf
3. International Council for Harmonisation. ICH Q2(R2): Validation of Analytical Procedures. https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf
4. International Council for Harmonisation. ICH Q6A: Specifications — Test Procedures and Acceptance Criteria for New Drug Substances and New Drug Products. https://database.ich.org/sites/default/files/Q6A%20Guideline.pdf
5. Swiss Institute of Bioinformatics. Expasy Compute pI/Mw Tool. https://web.expasy.org/compute_pi/
6. Glish GL, Vachet RW. The basics of mass spectrometry in the twenty-first century. Nature Reviews Drug Discovery. 2003;2:140–150. https://doi.org/10.1038/nrd1011
7. Domon B, Aebersold R. Mass spectrometry and protein analysis. Science. 2006;312(5771):212–217. https://doi.org/10.1126/science.1124619
8. U.S. Code of Federal Regulations. 21 CFR 211.194: Laboratory Records. https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J/section-211.194
9. United States Pharmacopeia. General Chapter <621>: Chromatography. https://www.usp.org/usp-nf
