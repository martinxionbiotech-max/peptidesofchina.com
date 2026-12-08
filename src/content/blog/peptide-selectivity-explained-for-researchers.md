---
title: "Peptide Selectivity: How to Measure It and Read the Number"
slug: "peptide-selectivity-explained-for-researchers"
description: "How peptide selectivity is quantified with Kd, Ki, and IC50, which assay formats support a selectivity claim, and how sample quality changes the result."
author: "POC Tech Team"
updated: "2026-12-08"
---
**Peptide selectivity is a ratio measured under defined assay conditions, not a fixed property of a molecule.** A compound that is 100-fold selective in one receptor panel can look 10-fold selective in another, because the ratio depends on the radioligand, the receptor density, the incubation time, and the detection method. The number is useful only when the method behind it is stated.

For a research buyer, selectivity matters in two ways. It affects how a peptide is positioned in a study, and it affects whether a batch is suitable for a binding assay at all. A peptide with the right sequence but the wrong salt form, purity, or aggregation state can produce a selectivity result that belongs to the sample, not to the molecule.

## What selectivity means numerically

The simplest definition is a ratio of affinities. If a peptide binds the primary receptor with a dissociation constant (Kd) of 1 nM and an off-target receptor with a Kd of 100 nM, the selectivity ratio is 100-fold. The ratio can also be calculated from inhibition constants (Ki) or half-maximal inhibitory concentrations (IC50), but those values are not interchangeable without the correction described below.

A ratio is only as good as its denominator. A peptide that binds nothing at either receptor has no meaningful selectivity. A peptide that binds both receptors weakly can have a large ratio and still be a poor tool. The absolute affinity, the assay signal, and the confidence interval all belong next to the ratio.

| Metric | What it describes | Common use | Caveat |
| --- | --- | --- | --- |
| Kd | Equilibrium dissociation constant for a labeled ligand | Binding affinity | Depends on the labeled ligand and the receptor preparation |
| Ki | Inhibition constant corrected for ligand concentration | Comparing competitors | Requires the Cheng-Prusoff correction |
| IC50 | Concentration producing 50% inhibition | Screening and ranking | Depends on assay conditions and ligand concentration |
| Selectivity ratio | Kd or Ki of off-target divided by primary | Comparing compounds | Meaningless if either value is poorly determined |
| Fold window | Ratio between the two values | Reporting | A point estimate, not a confidence interval |

## Binding affinity, IC50, and the Cheng-Prusoff correction

In a competitive binding experiment, the test peptide competes with a fixed concentration of a labeled ligand. The concentration that displaces 50% of the label is the IC50. The IC50 is not the Ki; it shifts with the concentration of the labeled ligand and its affinity for the receptor.

The Cheng-Prusoff relationship corrects for that shift:

**Ki = IC50 / (1 + [L] / Kd)**

Here [L] is the concentration of the free labeled ligand and Kd is its dissociation constant at the receptor. If the labeled ligand is present at a concentration equal to its Kd, the denominator is 2, and the Ki is half the IC50. If the ligand is present at 10 times its Kd, the denominator is 11, and the IC50 overstates the Ki by more than tenfold.

That arithmetic is not a technicality. A selectivity ratio calculated from uncorrected IC50 values can be wrong by an order of magnitude when the two assays use different ligand concentrations. A paper or certificate that reports "100-fold selectivity" without stating [L] and Kd has not given the reader enough information to reproduce the number.

## Assay formats and what each one measures

Selectivity can be measured by binding, kinetics, or function. Each format answers a different question, and the numbers are not directly comparable across formats.

**Radioligand binding** measures the displacement of a labeled reference ligand from a receptor preparation. It reports equilibrium affinity and is the traditional basis for Ki values. The method requires a receptor source, a suitable radioligand, and a separation step that removes unbound label without disturbing the equilibrium.

**Surface plasmon resonance (SPR)** measures association and dissociation in real time. It reports kinetic rate constants (kon and koff) and a Kd derived from their ratio. SPR is label-free and useful for comparing binding kinetics, but the immobilized receptor may behave differently from a receptor in a membrane.

**Fluorescence polarization** measures the change in rotational motion when a fluorescent tracer binds a receptor. It is plate-based and suitable for screening, but the tracer chemistry can affect the apparent affinity.

**Cell-based functional assays** measure a downstream response such as calcium flux, cAMP, or reporter expression. They report potency (EC50) and efficacy, not binding affinity. A functional assay can reveal biased agonism or allosteric behavior that a binding assay misses.

| Format | What is measured | Strength | Limitation |
| --- | --- | --- | --- |
| Radioligand binding | Displacement of a labeled ligand | Direct affinity; established Ki calculation | Radioactive waste; separation step |
| SPR | Association and dissociation kinetics | Label-free; kinetic detail | Immobilization can alter receptor conformation |
| Fluorescence polarization | Tracer binding | Homogeneous; high throughput | Tracer size and chemistry can bias results |
| Cell-based functional | Downstream response | Captures signaling and bias | Receptor density and cell background vary |
| Receptor panel | Binding across many targets | Broad selectivity profile | Cost; panel composition varies by provider |

## Receptor panel design and the off-target list

A selectivity claim is only as informative as the panel behind it. A 10-receptor panel can miss an important off-target; a 168-receptor panel can generate a lot of data without a clear decision rule. The right panel depends on the receptor family and the study question.

For a GPCR peptide, the panel should include the primary receptor, the closest paralogues, and any receptor known to share the peptide's binding motif. For a peptide intended as a tool compound, a broader panel is useful at the discovery stage; for a release test, a smaller panel with validated controls is more practical.

Panel results are usually reported as percent inhibition at a single concentration, often 1 or 10 µM. A single-point screen can flag an off-target, but it cannot establish a Ki. Follow-up experiments should run a full concentration-response curve on any target that shows meaningful inhibition. A report that lists "no significant binding" without stating the threshold, the concentration, and the number of replicates is not a selectivity result.

## Functional selectivity versus binding selectivity

Binding selectivity and functional selectivity are different claims. A peptide can bind two receptors with similar affinity but activate only one, a phenomenon often described as functional selectivity or biased agonism. The reverse is also possible: a peptide can bind weakly but produce a strong response through a highly coupled receptor.

Functional selectivity is measured with downstream assays, not binding assays. The readout might be calcium mobilization, cAMP accumulation, β-arrestin recruitment, or a reporter gene. Each readout captures a different part of the signaling cascade, and a peptide that is selective in one pathway may not be selective in another.

For procurement, the distinction matters because the sample requirements differ. A binding assay needs a soluble, correctly folded peptide at a known concentration. A cell-based assay adds requirements for endotoxin, sterility, and the absence of cytotoxic impurities. A peptide that passes a binding assay can still fail a cell assay because of a pyrogen or a residual solvent.

## Sample quality and assay artifacts

A selectivity experiment measures the sample as much as the molecule. Four sample variables can change the result.

**Purity.** A co-eluting impurity with affinity for the off-target receptor can inflate the apparent off-target binding. A purity of 95% by area leaves 5% for other species; at a 10 µM assay concentration, that is 0.5 µM of impurity, which can be enough to produce a signal.

**Salt form and counterion.** Trifluoroacetate and acetate salts differ in mass, pH, and solubility. A certificate that reports the peptide mass without the counterion can lead to an incorrect molar concentration, which shifts every potency value.

**Aggregation.** A peptide that aggregates in the assay buffer can produce nonspecific binding and a false off-target signal. The [solubility troubleshooting guide](/blog/peptide-solubility-troubleshooting/) covers the buffer and handling checks that reduce this risk.

**Endotoxin.** A cell-based assay is sensitive to pyrogens. A binding assay is not, but a functional assay can be derailed by an endotoxin response that has nothing to do with the peptide. The [endotoxin testing guide](/blog/endotoxin-testing-peptide-manufacturing/) explains the LAL and rFC formats.

The analytical package for a selectivity study should therefore include identity by mass, purity by HPLC, counterion and water content, and endotoxin where cells are used. The [HPLC and LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains why a single method is not enough.

## A buyer's checklist for a selectivity study

A buyer does not need to run the assay to ask the right questions. The checklist below covers the points that decide whether a selectivity claim is interpretable.

| Item | What to request | Why it matters |
| --- | --- | --- |
| Sequence and modification | Full sequence with terminal groups and modified residues | Defines the molecule being tested |
| Identity | Intact mass within 5 ppm; MS/MS coverage ≥90% | Confirms the sequence, not just the label |
| Purity | ≥95% area at 214 or 220 nm; peak table | Limits interference from co-eluting species |
| Counterion and water | Stated identity and limit; Karl Fischer result | Supports correct molar concentration |
| Endotoxin | Numeric EU/mg result for cell-based work | Avoids a pyrogen-driven false signal |
| Solubility | Clear solution at the assay concentration | Prevents aggregation artifacts |
| Assay protocol | Receptor source, radioligand, [L], Kd, temperature, incubation time | Makes the selectivity ratio reproducible |
| Panel composition | Target list, concentrations, replicate count, threshold | Defines the scope of the claim |

The assay protocol is as important as the peptide. A selectivity ratio without the ligand concentration and the Kd is a number without a denominator. A panel result without the target list is a claim without a scope. A buyer who asks for both is in a better position than one who compares headline ratios from different laboratories.

## Reporting a selectivity result

A selectivity result should be reported with enough detail that another laboratory can repeat it. The minimum set is the receptor source, the labeled ligand and its Kd, the ligand concentration, the incubation time and temperature, the separation method, the nonspecific binding definition, the number of replicates, and the curve-fitting model. A ratio without those fields is a summary, not a result.

Two reporting habits cause most of the confusion. The first is mixing IC50 and Ki in the same table without labeling the column. The second is comparing ratios from different assay formats as if they were the same measurement. A binding ratio and a functional ratio answer different questions; presenting them side by side without a note invites a false comparison.

The same discipline applies to the sample record. A selectivity study that cannot link the result to a lot number, a certificate, and a storage history is difficult to defend later. The [COA authentication guide](/blog/coa-verified-peptides-supplier-how-to-authenticate-research-purity-in-2026/) covers lot linkage, and the [laboratory verification guide](/blog/peptide-testing-and-analysis-a-professional-guide-to-laboratory-verification/) covers third-party testing. For a first order from a new supplier, the [manufacturer verification protocol](/blog/china-peptide-manufacturer-verification-a-2026-b2b-sourcing-protocol/) sets out the documents to request before the assay.

## The Author's Take

**Position.** Treat a selectivity ratio as a result from a specific assay, not as a label on a vial. The useful question is not "is this peptide selective?" but "selective against which panel, at what ligand concentration, and with what confidence interval?" A supplier or laboratory that cannot answer the second question is offering a slogan.

**Reasoning.** The arithmetic is unforgiving. An uncorrected IC50 can differ from the Ki by more than tenfold when the labeled ligand is above its Kd. A single-point panel can flag an off-target but cannot establish a ratio. A 95% pure sample can carry enough impurity to produce a false signal at a 10 µM screen. Each of these is a source of error that can be checked before the study starts, and each is cheaper to fix than a failed experiment.

**Disclosure.** Peptides of China sells research peptides. This article describes assay interpretation and procurement judgment; it is not an effects claim, a human-use protocol, or medical advice. Products are supplied for laboratory research use only. Selectivity data generated by a buyer or a contract laboratory should be interpreted against the assay conditions, not against a marketing claim.

## Sources

1. Cheng Y, Prusoff WH. Relationship between the inhibition constant (Ki) and the concentration of inhibitor which causes 50 per cent inhibition (I50) of an enzymatic reaction. *Biochemical Pharmacology*. 1973;22(23):3099–3108. https://doi.org/10.1016/0006-2952%2873%2990196-2
2. Functional selectivity of GPCR ligand stereoisomers: new pharmacological opportunities. *Molecular Pharmacology*. 2009;75(1):13–18. https://doi.org/10.1124/mol.108.052944
3. Understanding ligand binding selectivity in a prototypical GPCR family. *Journal of Chemical Information and Modeling*. 2019;59(6):2830–2836. https://doi.org/10.1021/acs.jcim.9b00298
4. GPCR-radioligand binding assays. *Methods in Cell Biology*. 2016. https://doi.org/10.1016/bs.mcb.2015.11.004
5. ICH Q2(R2). Validation of analytical procedures (2023). https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf
6. FDA. Bioanalytical method validation: guidance for industry (2018). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/bioanalytical-method-validation-guidance-industry
7. USP &lt;1032&gt; Design and development of biological assays. United States Pharmacopeia. https://www.usp.org/usp-nf
8. D'Hondt M, et al. Related impurities in peptide medicines. *Journal of Pharmaceutical and Biomedical Analysis*. 2014;101:2–30. https://doi.org/10.1016/j.jpba.2014.06.012
