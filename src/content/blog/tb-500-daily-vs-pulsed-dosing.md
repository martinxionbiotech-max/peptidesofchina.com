---
title: "TB-500 Daily vs Pulsed Dosing: Schedules Do Not Transfer"
slug: "tb-500-daily-vs-pulsed-dosing"
description: "Why TB-500 daily versus pulsed dosing schedules from animal studies do not define human use, and how to audit a research vial for sequence, acetylation, oxidation, purity, and net content."
author: "POC Tech Team"
updated: "2026-12-18"
---

TB-500 daily versus pulsed dosing is a common search because preclinical papers and online discussions describe different timing patterns, and readers try to rank one against the other. For a laboratory buyer, that question arrives too late. Before a schedule can mean anything, the vial has to contain the intended molecule and the amount of that molecule has to be known. TB-500 is a catalogue name for synthetic thymosin beta-4: a 43-amino-acid polypeptide with an acetylated N-terminus, one methionine at position 6, and an average mass near 4,963 Da (PubChem CID 16132341). Some suppliers use the same name for shorter fragments, so the name alone does not settle identity.

This page does not provide a daily or pulsed dosing schedule, an injection frequency, a cycle length, or any human-use instruction. It explains why timing patterns from animal work do not transfer, then shows how a laboratory buyer can audit a hypothetical 10 mg fill for sequence, terminal chemistry, oxidation, purity, and net peptide content. TB-500 research material is for laboratory research use only and is not for human or veterinary use.

## Why the Daily-versus-Pulsed Question Does Not Transfer

A timing pattern is a protocol variable, not a molecular property. In an animal study, the pattern is chosen alongside the species, injury or disease model, route, formulation, tissue target, endpoint, and observation window. "Daily" and "pulsed" only have meaning inside that design. Changing the model or the route can reverse which pattern looks better without changing the peptide at all.

Literature-based statement: Goldstein and colleagues (2005) reviewed thymosin beta-4 as a major actin-sequestering molecule and described its study in dermal and corneal wound models and other tissue-injury settings. That review supports using thymosin beta-4 as a tool in cytoskeletal and repair research. It does not supply a human schedule, and it does not establish that one timing pattern is superior for human use. Those are different claims.

The comparison problem is structural. If one paper uses one timing pattern and another paper uses a different pattern, the difference between their results is not attributable to timing alone. The studies may differ in species, injury severity, route, formulation, purity, and endpoint. A reader who extracts two schedules and sets them side by side has removed the context that made each result interpretable. For a research reagent, that extraction produces false precision.

An in-vivo schedule also differs from an in-vitro exposure. A cell-culture experiment has a nominal concentration, vehicle, exposure duration, and readout, not a daily or pulsed human regimen. Those variables belong in the methods, not a catalog page.

## What the Preclinical Record Does and Does Not Establish

Thymosin beta-4 binds G-actin in a 1:1 complex and helps maintain the monomer pool available for cytoskeletal remodelling. That biochemistry is the basis for much of the research interest in the full 43-residue sequence. Preclinical work has explored cardiac injury, dermal and corneal repair, skeletal muscle, and cell-migration models. The literature is useful for identifying mechanisms and selecting assays. It is not a source of universal human timing.

The same caution applies to the name. The full 43-residue, N-terminally acetylated polypeptide differs from a short fragment in mass, actin-binding behaviour, and handling. The 1995 study by Huff and colleagues compared thymosin beta-4 sulfoxide and N-terminally truncated forms with the parent in actin-interaction experiments. The lesson for a buyer is direct: chemical modifications and truncations belong on the batch record because they describe a different material, not because a label can absorb them into a generic "TB-500" identity.

For a laboratory, the practical question is not whether daily or pulsed is "better." The practical questions are: what sequence is in the vial, is the N-terminus acetylated, how much methionine sulfoxide is present, what counter-ion is carried, and how much full-length peptide does the fill actually contain? Those are answerable from batch documentation. The timing question is not answerable from a catalog listing, and it should not be answered as human guidance.

## What the Batch Record Should Establish

The full-sequence and terminal-chemistry fields come first. Ask the supplier to state the 43-residue sequence, the N-terminal acetylation state, and the theoretical mass used for comparison. A deconvoluted mass spectrum should show an observed value close to the stated theoretical value with an isotope envelope suitable for the instrument. A single rounded molecular weight copied from a catalog is not a measurement of the lot.

Chemical calculation: the N-terminal acetyl group adds approximately 42.04 Da, so the des-acetyl peptide is about 42 Da lighter than the acetylated sequence. On a 4,963 Da average-mass basis, that is a 0.85% difference and yields a nominal mass near 4,921 Da. The shift is large enough to detect with a suitable mass measurement, but a certificate that never shows the observed spectrum cannot demonstrate that the acetyl group is present.

The single methionine at position 6 is the main oxidation site. Adding one oxygen atom produces methionine sulfoxide and increases the mass by 15.995 Da, or about 16 Da. A nominal mass near 4,979 Da is therefore an expected oxidation signal on the same average-mass scale. Oxidation can occur during synthesis, purification, or storage, and an oxidized species can co-elute with the parent under some chromatographic conditions. The batch record should report the oxidation result and show how the method resolved it.

Counter-ion and water are the third set of fields. The catalogue material is described as Thymosin Beta-4 Acetate. The acetate content is a real fraction of the powder mass and should be stated or measured, not inferred from the product name. Water and residual solvents are also part of the fill. Without those values, a purity percentage cannot be converted into milligrams of peptide.

Finally, the chromatographic method should be named. Reversed-phase HPLC at 214 nm can report the area percentage of the main peak, but the result depends on the column, gradient, pH, temperature, and integration rules. A method that does not resolve des-acetyl or oxidized forms can label a co-eluting mixture as a single main peak. The ICH Q2(R2) validation framework and the USP general chapters give laboratories a common language for method suitability and impurity control; they do not make a research reagent into a medicine.

The matching [TB-500 catalog listing](/catalog/tb-500/) is the starting point for specifications. The lot-specific spectrum and certificate are the evidence for the container in hand.

This is a desk calculation from stated assumptions. It is not a measurement, a clinical finding, or dosing advice.

## Desk Simulation: Net-Content Audit of a Hypothetical 10 mg TB-500 Fill

### Assumptions

The lot below is hypothetical and is not a test of any catalog product. It is a 10.0 mg powder fill of full-length TB-500. Water and counter-ion/residual salt percentages are treated as mass fractions of the filled powder. The 97.0% HPLC figure is treated as the share of the dry, non-salt fraction present as the full-length, N-acetylated, reduced peptide, with equal detector response assumed. The base case assumes no co-eluting variants; the sensitivity section tests that assumption. Overfill, weighing uncertainty, and fill-mass variance are omitted.

### Parameters

| Parameter | Hypothetical value | Basis |
| --- | ---: | --- |
| Label fill | 10.0 mg | Author assumption |
| Water content | 5.0% w/w | Author assumption |
| Counter-ion and residual salts | 11.0% w/w | Author assumption, acetate plus residual salts |
| HPLC purity of dry non-salt fraction | 97.0% | Author assumption |
| Full-length acetylated peptide mass | about 4,963 Da | PubChem CID 16132341 |
| Des-acetyl mass shift | about −42.04 Da | Calculation from acetyl group |
| Methionine oxidation mass shift | +15.995 Da | Calculation from added oxygen |

### Calculation

The net-content formulas are:

`Dry non-salt mass (mg) = fill (mg) × [1 − water fraction − counter-ion fraction]`

`Net target peptide (mg) = dry non-salt mass (mg) × purity fraction`

Dry non-salt mass: `10.0 × (1 − 0.05 − 0.11) = 8.40 mg`.

Net target peptide: `8.40 × 0.97 = 8.148 mg`.

Peptide-related impurity: `8.40 × 0.03 = 0.252 mg`.

Mass balance: `0.500 mg water + 1.100 mg counter-ion/residual salts + 0.252 mg peptide-related impurity + 8.148 mg target peptide = 10.000 mg`. The target peptide is 81.48% of the fill.

Under the same composition, a fill containing 10.0 mg of target peptide would require `10.0 ÷ 0.8148 = 12.273 mg` of powder.

The identity checks are separate from the mass balance. On the stated average-mass basis, des-acetylation gives `4,963 − 42.04 = 4,921 Da` (about 0.85% lower), and one methionine oxidation gives `4,963 + 16.00 = 4,979 Da` (about 0.32% higher). Those are expected shifts for an audit calculation, not measurements of a real lot.

### Result

Under the stated assumptions, the hypothetical 10.0 mg fill contains 8.148 mg of full-length peptide, or 81.48% of the label fill. The remaining 1.852 mg is water, counter-ion/residual salts, and peptide-related impurities. A certificate that reports only "10 mg fill" and "97% purity" does not tell a laboratory which of those numbers describes the active material.

If 2.0 percentage points of the reported 97.0% main peak were actually co-eluting oxidized or des-acetylated forms, the intact target share would fall to 95.0% of the dry non-salt fraction. Net intact peptide would then be `8.40 × 0.95 = 7.980 mg`, or 79.80% of the fill. That is a reduction of 0.168 mg, about 2.1% of the base-case intact peptide, without any change in the headline fill or purity numbers.

### Sensitivity

The table below shows how water, counter-ion content, purity, and co-elution move the result. Co-eluting variants are subtracted from the reported purity as percentage points of the dry non-salt fraction.

| Scenario | Water | Counter-ion | Reported purity | Co-eluting variants | Net target | Share of fill | Fill for 10.0 mg net |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Low | 7.0% | 14.0% | 95.0% | 2.0 pp | 7.347 mg | 73.47% | 13.611 mg |
| Base | 5.0% | 11.0% | 97.0% | 0.0 pp | 8.148 mg | 81.48% | 12.273 mg |
| Co-elution | 5.0% | 11.0% | 97.0% | 2.0 pp | 7.980 mg | 79.80% | 12.531 mg |
| High | 3.0% | 8.0% | 99.0% | 0.0 pp | 8.811 mg | 88.11% | 11.349 mg |

For example, the low case is `10.0 × (1 − 0.07 − 0.14) × (0.95 − 0.02) = 7.347 mg`. The high case is `10.0 × (1 − 0.03 − 0.08) × 0.99 = 8.811 mg`. Across these illustrative cases, the powder needed to provide 10.0 mg of net target peptide ranges from 11.349 mg to 13.611 mg. The point is not that one of these values is correct; the point is that label fill and net peptide are different quantities.

### Limits

This simulation is not a laboratory measurement and does not use real batch data. HPLC area percentage is not automatically a mass percentage; response factors for the parent, des-acetyl peptide, sulfoxide, and other impurities may differ. The model assumes that the main peak is the intended full-length sequence, which only MS/MS or peptide mapping can support. Counter-ion composition may include acetate and other residual ions, and water content varies with handling. Fill mass, overfill, sampling error, and instability during storage are outside the model. Net content says nothing about sterility, endotoxin, or biological activity. It also provides no basis for a human or veterinary schedule.

## The Author's Take

**Position.** I would not answer a TB-500 daily-versus-pulsed question with a timing table. I would answer it by asking for the sequence, acetylation state, oxidation result, counter-ion, and net peptide content first. If those fields are missing, the schedule question has no defined subject.

**Reasoning.** The full 43-residue protein, a short fragment, a des-acetyl sequence, and a partly oxidized lot are different research materials. A 10 mg fill can contain substantially less than 10 mg of the intended peptide once water, counter-ion, and impurities are counted. The hypothetical audit shows that a 97% purity number can coexist with an 81.48% net target content, and that a co-eluting modification can lower intact peptide again without changing the label. Animal schedules do not remove those uncertainties, and they do not convert a research reagent into human-use guidance.

**Disclosure.** POC Tech Team writes for Peptides of China, which sells TB-500 research material. The fill, water, counter-ion, purity, and co-elution values are author assumptions, not actual test data. This is a sourcing and analytical judgement, not medical advice. TB-500 is supplied for laboratory research only and is not for human or veterinary use.

## Sources

- National Center for Biotechnology Information. PubChem Compound Summary for CID 16132341, Thymosin Beta-4. [https://pubchem.ncbi.nlm.nih.gov/compound/16132341](https://pubchem.ncbi.nlm.nih.gov/compound/16132341)
- Huff T, Zerzawy D, Hannappel E. Interactions of beta-thymosins, thymosin beta4-sulfoxide, and N-terminally truncated thymosin beta4 with actin studied by equilibrium centrifugation, chemical cross-linking and viscometry. *European Journal of Biochemistry*. 1995. [https://doi.org/10.1111/j.1432-1033.1995.0650h.x](https://doi.org/10.1111/j.1432-1033.1995.0650h.x)
- Goldstein AL, Hannappel E, Kleinman HK. Thymosin beta4: actin-sequestering protein moonlights to repair injured tissues. *Trends in Molecular Medicine*. 2005. [https://doi.org/10.1016/j.molmed.2005.07.004](https://doi.org/10.1016/j.molmed.2005.07.004)
- International Council for Harmonisation. ICH Q2(R2) Validation of Analytical Procedures. [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines)
- United States Pharmacopeia. USP general chapters. [https://www.usp.org/chemical-medicines](https://www.usp.org/chemical-medicines)

## Research Material

The matching catalog entry is [TB-500 research material](/catalog/tb-500/). For adjacent analytical reading, see [how to read a peptide certificate of analysis](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) and [HPLC versus LC-MS for peptides](/blog/hplc-vs-lc-ms-peptides/).

For laboratory research use only. Not for human or veterinary use.
