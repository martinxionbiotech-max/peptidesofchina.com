---
title: "5-Amino-1MQ Dosage: In-Vitro Concentration and Impurity Carry-Over"
slug: "5-amino-1mq-dosage"
description: "Why 5-Amino-1MQ dosage tables do not define human use, and how a laboratory buyer should verify identity, salt form, purity, and impurity carry-over in an in-vitro assay."
author: "POC Tech Team"
updated: "2026-12-18"
---

5-Amino-1MQ is not a peptide, and its dosage question is different from a peptide's. It is a small-molecule methylquinolinium compound used as a nicotinamide N-methyltransferase (NNMT) inhibitor in laboratory research. PubChem lists the 5-amino-1-methylquinolinium cation as C10H11N2+ with a formula weight of about 159.21 g/mol (CID 950107). In cell work, the meaningful quantity is the concentration in the assay, the identity of the material added, and the behavior of the impurities that come with it. A table of human milligram amounts is not a laboratory specification and is not provided here.

This page explains why preclinical numbers do not become human doses, what a laboratory buyer should verify in a small-molecule batch record, and how a 2% impurity carries into a hypothetical 1 µM in-vitro assay. 5-Amino-1MQ research material is for laboratory research use only and is not for human or veterinary use.

## What "Dosage" Means for a Small-Molecule Research Reagent

The term dosage usually implies a human or veterinary administration schedule. That is the wrong frame for a research chemical supplied as a powder. A laboratory experiment is defined by a nominal concentration in a defined medium, a vehicle, an exposure time, a cell type, and a measured endpoint. The amount in the stock bottle is a material quantity. The concentration in the well is an experimental variable. Neither is a human dose.

5-Amino-1MQ has no amino-acid sequence, no disulfide bond, and no peptide content calculation of the kind used for peptides. Its quality questions are those of a small organic salt: is the cation the intended structure, what counter-ion is present, how much water and residual solvent remain, what impurities are in the lot, and are the analytical methods suitable for a molecule that absorbs ultraviolet light and can interfere with optical assays?

The 2017 structure-activity study by Neelakantan and colleagues reported that quinolinium analogues inhibited NNMT with low-micromolar potency in biochemical assays, with IC50 values around 1 µM for the series. The 2018 follow-up evaluated membrane permeability, selectivity, and cellular metabolites, and tested a potent methylquinolinium NNMT inhibitor in diet-induced obese mice. Those are literature-based preclinical findings. They support the use of 5-Amino-1MQ and related quinolinium compounds as research tools; they do not establish a human dose, a treatment schedule, or a safety margin.

## Why Preclinical Numbers Do Not Become Human Doses

A biochemical IC50 describes inhibition in a defined enzyme assay. A cell-culture response depends on how much compound reaches the cell, how it partitions into medium and plastic, how serum proteins bind it, and how long the cells are exposed. An animal experiment adds absorption, distribution, metabolism, excretion, tissue NNMT expression, and route of delivery. Each step adds variables that a simple dosage table discards.

NNMT itself changes with tissue and disease state. The enzyme transfers a methyl group from S-adenosylmethionine to nicotinamide, producing 1-methylnicotinamide and S-adenosylhomocysteine. That reaction connects NNMT activity to methyl-donor balance and NAD+ salvage. Preclinical studies use that biology to test a hypothesis, not to establish a universal exposure target. A result in cultured adipocytes or in a mouse model is a model-specific observation.

For a laboratory, the practical response to the dosage query is to define the in-vitro question. If the experiment asks whether a compound inhibits NNMT in a biochemical assay, the assay conditions and substrate concentration set the relevant concentration range. If the experiment asks whether NNMT inhibition changes a cellular readout, the nominal concentration, vehicle percentage, exposure time, and assay interference checks must be reported. That is an experimental design choice, not a human administration schedule.

Two design issues deserve attention with 5-Amino-1MQ. First, the quinolinium scaffold is a quaternary cation, so the isolated solid requires a counter-ion. The mass of that counter-ion changes how much cation is in a weighed milligram of powder. Second, methylquinolinium compounds absorb in the ultraviolet range used by many HPLC methods and can quench fluorescence in some coupled assays. A purity measurement and a biological readout can both be distorted if those optical properties are ignored.

## What a Laboratory Buyer Should Verify

Six points matter in a small-molecule lot; a purity percentage addresses one.

**1. Cation identity and salt form.** The certificate should name 5-amino-1-methylquinolinium or 5-amino-1MQ consistently and state the counter-ion. PubChem lists C10H11N2+ for the cation; a chloride, iodide, or other salt adds mass. The formula weight used to prepare a stock solution must match the actual salt form. Without the counter-ion, the buyer cannot calculate cation mass reliably.

**2. Orthogonal identity evidence.** A single HPLC peak at one wavelength does not prove structure. For a small molecule of this size, LC-MS can confirm the expected mass and fragmentation, and 1H NMR can confirm the substitution pattern and detect residual solvents. A certificate that reports only "purity 98%" cannot distinguish the intended cation from a related quinolinium or a synthesis intermediate with similar absorbance.

**3. Purity method and impurity profile.** Ask for the column, mobile phase, gradient, wavelength, sample volume, and integration rules. A method at a UV wavelength that detects the quinolinium ring should also show the related-substance peaks, not just the main peak. Area normalization does not account for water, counter-ion, or non-UV-absorbing material. The ICH Q2(R2) framework and the USP general chapters supply the validation and compendial background for judging whether the method is fit for the batch record.

**4. Water, residual solvent, and net content.** A weighed powder includes water and residual processing solvents. The batch record should report them. Salt form and net content determine the cation concentration of a nominal stock; an 80% cation powder cannot be treated as pure cation.

**5. Assay interference.** Run compound-only blanks at the excitation and emission wavelengths used in the experiment, and check absorbance at the plate-reader wavelengths. If the compound suppresses fluorescence or absorbs near the assay signal, confirm the result with an orthogonal readout such as LC-MS or a cell-free enzyme assay. Interference is a property of the molecule and the assay, not a purity grade.

**6. Lot traceability and storage.** The lot number on the certificate should match the vial. Store the powder under the supplier's stated conditions, protect it from light, and record the preparation date and storage of any DMSO stock. Repeated freeze-thaw cycles and moisture exposure can change a salt over time.

The matching [5-Amino-1MQ catalog listing](/catalog/5-amino-1mq/) gives the product specification. The lot-specific identity, counter-ion, impurity table, and method details are what make the listing usable in an experiment.

This is a desk calculation from stated assumptions. It is not a measurement, a clinical finding, or dosing advice.

## Desk Simulation: Impurity Carry-Over at a Hypothetical 1 µM In-Vitro Concentration

### Assumptions

All values are author assumptions for arithmetic only. The model describes a hypothetical cell-free or cell-culture well containing a nominal 1.00 µM total concentration of 5-Amino-1MQ. The lot is assumed to contain 2.0% mol/mol of an unspecified organic impurity, derived from a 2.0% HPLC area signal under an equal-response assumption. The impurity is assumed to have the same formula weight as the cation for the illustrative mass conversion and no precipitation, adsorption, degradation, or medium binding is modeled. The cation formula weight is taken as 159.21 g/mol from PubChem CID 950107.

### Parameters

| Parameter | Hypothetical value | Basis |
| --- | ---: | --- |
| Nominal total concentration | 1.00 µM (1,000 nM) | Author assumption |
| Assay volume used for mass example | 1.00 mL | Author assumption |
| Impurity fraction | 2.0% mol/mol | Author assumption from 2.0% HPLC area at response factor 1.0 |
| Parent fraction | 98.0% mol/mol | 100% minus impurity |
| Impurity response factor (RRF) | 1.0 | Author assumption |
| 5-Amino-1MQ cation formula weight | 159.21 g/mol | PubChem CID 950107 |

### Calculation

The concentration formulas are:

`Impurity concentration (µM) = nominal total concentration (µM) × impurity fraction`

`Parent concentration (µM) = nominal total concentration (µM) × parent fraction`

At 1.00 µM total and 2.0% impurity: `1.00 × 0.020 = 0.020 µM = 20.0 nM` impurity, and `1.00 × 0.980 = 0.980 µM = 980 nM` parent. The molar ratio is `98.0 ÷ 2.0 = 49`, so there is one impurity molecule for every 49 parent molecules, or a parent-to-impurity ratio of 49:1.

If the stated 1.00 µM refers to parent rather than total solute, the total concentration is `1.00 ÷ 0.98 = 1.0204 µM`, and the impurity concentration is `1.0204 × 0.020 = 0.0204 µM = 20.4 nM`.

For the mass example in 1.00 mL: `1.00 µmol/L × 0.001 L = 1.00 nmol` of total cation, or `1.00 nmol × 159.21 ng/nmol = 159.21 ng` on the cation basis. The 2.0% impurity share is `159.21 × 0.020 = 3.18 ng`, and the parent share is `159.21 × 0.980 = 156.03 ng`, again assuming equal formula weight. If the lot is a salt, the total weighed mass also includes the counter-ion, so the molar ratios are the primary quantities.

### Result

Under the stated assumptions, a 2.0% impurity at a 1.00 µM nominal total concentration carries through as 20.0 nM of impurity and 980 nM of parent. That is a 2% fractional carry-over of the total solute, or 20.0 nM, not a 2 µM impurity concentration. Mixing percentages with molar concentrations is a common source of large arithmetic errors.

The result does not establish whether 20 nM is biologically important. An unspecified impurity could be inert at that concentration, could inhibit NNMT or another target, or could interfere with the assay readout. Without its identity and a measured response, the carry-over number is a quantitative flag, not a conclusion.

### Sensitivity

The first table varies the impurity fraction at a fixed 1.00 µM total concentration and response factor of 1.0.

| Impurity fraction | Impurity concentration | Parent concentration |
| ---: | ---: | ---: |
| 1.0% | 10.0 nM | 990 nM |
| 2.0% | 20.0 nM | 980 nM |
| 4.0% | 40.0 nM | 960 nM |
| 8.0% | 80.0 nM | 920 nM |

The second table holds the reported HPLC area at 2.0% and varies the relative response factor (RRF) of the impurity, where molar fraction is calculated as `0.020 ÷ [RRF × (1 − 0.020) + 0.020]`.

| Impurity RRF relative to parent | Impurity molar fraction | Impurity at 1.00 µM total |
| ---: | ---: | ---: |
| 0.5 | 3.92% | 39.2 nM |
| 1.0 | 2.00% | 20.0 nM |
| 2.0 | 1.01% | 10.1 nM |

A third source of variation is the actual dissolved concentration. If the true total is 0.80 µM, a 2.0% impurity gives 16.0 nM; at 1.10 µM it gives 22.0 nM. The impurity concentration scales linearly with the amount that actually dissolves, so salt form, water content, and stock preparation all move the result.

### Limits

This is a desk model, not a measurement. The impurity is unnamed and its formula weight, response factor, potency, and stability are unknown. HPLC area is not automatically mole fraction; UV response depends on the impurity structure and wavelength. Water, counter-ion, residual solvent, and non-UV-absorbing material are outside the 2% figure. The model assumes complete dissolution and a homogeneous solution; precipitation, plastic binding, serum binding, degradation, and pH effects can change the free concentration. The 1 µM value is an in-vitro concentration and has no human or veterinary dosing meaning. A real release decision requires lot-specific identity, purity, counter-ion, and assay-interference data.

## The Author's Take

**Position.** For a 5-Amino-1MQ assay, I would treat salt identity, orthogonal identity data, and the impurity profile as more important than any "dosage" table. A 2% impurity at a 1 µM assay is small in absolute terms only until the impurity is identified and shown not to interfere.

**Reasoning.** The 2017 and 2018 NNMT studies make the compound useful as a tool, but they do not make a catalog powder self-defining. A 2% HPLC area can correspond to roughly 10 to 40 nM at a 1 µM total concentration depending on response factor, and 5-Amino-1MQ can absorb or quench the same optical signals many plate assays rely on. Those uncertainties affect the interpretation of a result before any biological question is asked. The calculation is a way to see the size of the impurity term, not to assign it a biological effect.

**Disclosure.** POC Tech Team writes for Peptides of China, which sells 5-Amino-1MQ research material. The assay concentration, impurity fraction, response factor, and mass example are author assumptions, not tests of a specific lot. This is an analytical and sourcing judgement, not medical advice. 5-Amino-1MQ is supplied for laboratory research only and is not for human or veterinary use.

## Sources

- National Center for Biotechnology Information. PubChem Compound Summary for CID 950107, 5-Amino-1-methylquinolinium. [https://pubchem.ncbi.nlm.nih.gov/compound/950107](https://pubchem.ncbi.nlm.nih.gov/compound/950107)
- Neelakantan H, Wang HY, Vance V, et al. Structure-activity relationship for small molecule inhibitors of nicotinamide N-methyltransferase. *Journal of Medicinal Chemistry*. 2017. [https://doi.org/10.1021/acs.jmedchem.7b00389](https://doi.org/10.1021/acs.jmedchem.7b00389)
- Neelakantan H, Vance V, Wetzel MD, et al. Selective and membrane-permeable small molecule inhibitors of nicotinamide N-methyltransferase reverse high fat diet-induced obesity in mice. *Biochemical Pharmacology*. 2018. [https://doi.org/10.1016/j.bcp.2017.11.007](https://doi.org/10.1016/j.bcp.2017.11.007)
- International Council for Harmonisation. ICH Q2(R2) Validation of Analytical Procedures. [https://www.ich.org/page/quality-guidelines](https://www.ich.org/page/quality-guidelines)
- United States Pharmacopeia. USP general chapters. [https://www.usp.org/chemical-medicines](https://www.usp.org/chemical-medicines)

## Research Material

The matching catalog entry is [5-Amino-1MQ research material](/catalog/5-amino-1mq/). For adjacent analytical reading, see [HPLC versus LC-MS for peptides](/blog/hplc-vs-lc-ms-peptides/) and [why purity and concentration tests are not enough](/blog/why-purity-and-concentration-tests-are-not-enough/).

For laboratory research use only. Not for human or veterinary use.
