---
title: "GLOW Peptide Blend: Component Identity and Blend Uniformity"
slug: "glow-peptide"
description: "GLOW is a vendor-defined blend. What a certificate must state about each component, why co-elution breaks UV purity, and how uniformity is sampled."
author: "POC Tech Team"
updated: "2026-11-30"
---
**GLOW is a vendor-defined name for a multi-component research blend, not a pharmacopoeial product, and no single certificate can describe it unless that certificate defines each component separately.** On this site the listed formulation contains GHK-Cu, BPC-157, and TB-500. Elsewhere the same name may cover different sequences, different ratios, or different quantities. A buyer who treats "GLOW" as a specification is relying on a marketing label; a buyer who asks for a per-component certificate is relying on data.

The analytical problem is harder than three single-peptide batches side by side. The components have different masses, different hydrophobicity, and different detection responses. They can co-elute, suppress each other's ionization, and separate unevenly during filling. This guide explains what a blend certificate has to contain, why a UV purity percentage from a mixture is close to meaningless, and how sampling and mass balance turn a label claim into something a laboratory can check. The [GLOW catalog listing](/catalog/glow/) states the formulation sold here.

## What GLOW Refers To on This Site

The formulation described here combines GHK-Cu, BPC-157, and TB-500 in one lyophilized vial. GHK-Cu is a copper-binding tripeptide; BPC-157 is a 15-residue synthetic peptide; TB-500 is a trade name that does not map to a single defined sequence. The three are studied in different research contexts, and the blend is marketed on the idea that the components are complementary.

That idea is a hypothesis, not a finding. Research on a single component does not establish how it behaves in a mixture, and none of the component literature was generated with this combination. The relevant question for a laboratory is narrower: does the vial contain the declared amount of each component, in a homogeneous powder, with the identity of each component confirmed?

A blend also creates a regulatory question. A research-use-only blend is not an approved product, and the name does not appear in any pharmacopoeia. The certificate is therefore the only document that defines what the batch is. If it does not define the composition, the name defines nothing.

## Why a Blend Is Not Three Certificates Stapled Together

Three separate certificates, one per component, would tell a buyer that each raw material was tested before blending. They would not tell the buyer what is in the final vial. Blending introduces new failure modes: incomplete mixing, segregation during filling, and loss of a component to the container or to the other components.

There is also an analytical difference. A single-peptide certificate can report one main peak and a purity percentage. A blend chromatogram contains several main peaks, and the area percentage of any one peak depends on the others. A 98% purity figure for the blend would mean something only if the method were calibrated to resolve and quantify every component, which is rarely the case.

The correct structure is a per-component report inside one batch record: identity and amount for each component, a homogeneity result for the blend, and a mass-balance check that accounts for water, counterions, and fill weight. That is a different document from three stapled certificates.

## Component Identity: Three Different Analytical Problems

The three components do not behave the same way in an assay, and a method that works for one may fail for another. The table below maps the differences.

| Component | Identity question | Practical assay | Main interference |
|---|---|---|---|
| GHK-Cu | Peptide sequence plus copper content | RP-HPLC at 214 nm plus ICP-MS for copper | Copper dissociation on an acidic column |
| BPC-157 | 15-residue sequence, 1419.5 Da | RP-HPLC at 214 nm; LC-MS for mass | Co-elution with similar hydrophobic peptides |
| TB-500 | Which sequence does the label mean? | LC-MS with a declared sequence and mass | Trade name does not define a structure |

GHK-Cu is the easiest to distinguish by color and the hardest to quantify by UV alone. The copper center contributes a visible band, but the peptide backbone is what absorbs at 214 nm. A blend that has lost copper during lyophilization can still show a peptide peak at the expected retention time.

BPC-157 has the sequence GEPPPGKPADDAGLV and a monoisotopic mass near 1418.7 Da. It has no aromatic residue, so it responds weakly at 280 nm and must be detected at 214 nm or by mass spectrometry. Its hydrophobicity is close to that of other small peptides, which makes co-elution a real risk in a three-component mixture. The [BPC-157 and TB-500 blend guide](/blog/bpc-157-tb-500-blend/) covers the two-component version of the same analytical problem.

TB-500 is the component that most often lacks a definition. The name is used for fragments of thymosin beta-4 and sometimes for the full-length protein. A certificate that says "TB-500" without a sequence and a mass has not identified the component. The buyer should require both before accepting the batch.

## Co-Elution, UV Purity, and Mass Spectrometry in a Mixture

In a single-peptide assay, the main peak is easy to identify because there is only one large peak. In a blend, the chromatogram may show three peaks, two peaks, or one broad peak, depending on the gradient and the column. A shallow gradient improves resolution but lengthens the run; a steep gradient saves time and merges components.

The UV purity percentage is therefore not a property of the blend. It is a property of the method and the integration window. A supplier can make the number look high by choosing a gradient that merges the components into one peak, or low by choosing a gradient that resolves an impurity that another method would ignore.

Mass spectrometry changes the question. Instead of asking how much of the total area belongs to one peak, the analyst asks whether the expected mass is present at the expected retention time. Extracted ion chromatograms for each component's charge states let the analyst see a component even when it co-elutes with another. That is the difference between "the peak is clean" and "the component is present." The [HPLC versus LC-MS comparison](/blog/hplc-vs-lc-ms-peptides/) explains the division of labor between the two methods.

For a three-component blend, a defensible method uses both: a chromatographic separation that resolves the main components where possible, and an MS channel that confirms each mass. The certificate should state the gradient, the column, the wavelength, the MS mode, and the mass tolerance. Without those, the identity claim is not reproducible.

## Blend Uniformity and Sampling

A blend can be chemically correct and still be non-uniform. If the powder segregates during filling, one vial may contain most of the GHK-Cu and another most of the BPC-157. The certificate's per-component amounts may describe the bulk powder while the vial in the buyer's hand contains something else.

Uniformity is assessed by sampling. A stratified sample takes units from the beginning, middle, and end of the fill run, and from different positions in the blender. The number of samples and the acceptance criteria should be stated in the batch record. The [characterization reporting checklist](/blog/peptide-characterization-reporting-checklist/) lists the sampling data worth keeping. A typical program assays at least ten samples, calculates the mean and relative standard deviation for each component, and sets an acceptance limit before the run rather than after.

For a research blend, a practical acceptance criterion is that each component's measured amount falls within a stated percentage of its label claim, and that the relative standard deviation across samples is below a stated threshold. The exact numbers are a supplier decision, but the certificate should state them. "Uniform" without a number is an assertion.

Fill weight is the other half of uniformity. A vial that contains the right blend at the wrong fill weight delivers the wrong amount. The certificate should report fill weight or fill volume, and the mass balance should reconcile the component amounts with the fill.

## Ratio Verification and Mass Balance

The label claim for a blend is a ratio, not just a total. If the formulation is GHK-Cu 50 mg, BPC-157 10 mg, and TB-500 10 mg, the certificate should show measured amounts for each and a calculated ratio. A batch that contains 50 mg of total peptide but the wrong proportion is not the declared product.

Mass balance works the same way as for a single peptide, with one addition. Water, counterions, and residual salts belong to the whole blend, not to one component. The sum of the measured components plus water plus counterions should approximate the fill mass. A gap that is too large suggests an unmeasured component, a salt correction that was not applied, or a fill-weight error.

The ratio also matters for handling. A laboratory that prepares a stock solution from the blend mass is assuming the ratio is correct. If the ratio is off, every concentration in the experiment is off by the same proportion. That is a silent error, because the solution looks normal.

## Reading a Blend Certificate

The table below lists the fields that make a blend certificate usable. Each row is a question the buyer would otherwise have to ask by email. The [COA reading guide](/blog/how-to-read-a-peptide-coa-a-researchers-guide-to-hplc-and-ms-reports/) explains how these fields should be laid out, and the [supplier authentication checklist](/blog/coa-verified-peptides-supplier-how-to-authenticate-research-purity-in-2026/) covers the questions to ask before an order.

| Field | What good looks like | Common gap |
|---|---|---|
| Lot number | Matches vial, certificate, and invoice | No cross-reference |
| Component list | Names plus sequences or defined identities | Trade names only |
| Amount per component | Measured mg per vial, not just label claim | Label claim repeated as result |
| Identity method | HPLC retention plus MS mass for each component | One method for the whole blend |
| Purity per component | Area% with method and threshold | Single blend purity percentage |
| Ratio | Calculated from measured amounts | Nominal ratio only |
| Uniformity | Sample count, mean, RSD, acceptance limit | "Uniform blend" |
| Fill weight | Measured fill mass or volume | Not reported |
| Water | Karl Fischer result | Not reported |
| Counterion | Identity and content | Not stated |
| Endotoxin | Method, limit, numeric result | "Tested" |
| Appearance | Cake color and form | Photograph only |

A certificate that reports a single "purity 99%" for a three-component blend is not describing the product. It is describing one peak in one run, and the buyer cannot tell which component that peak represents.

## Batch Risk and Supplier Questions

The testing plan follows the same logic as for a single peptide, with more emphasis on identity because a blend has more ways to be wrong. The [research-use disclaimer](/research-use-disclaimer/) defines the boundary that applies to every batch discussed here.

| Scenario | Minimum panel | Add | Reason |
|---|---|---|---|
| First order | Per-component HPLC and MS, uniformity, water | Endotoxin and retention sample | No history with the blend |
| Reorder, same lot | Per-component HPLC, water | MS if retention shifted | Confirms nothing changed |
| New lot | Per-component HPLC and MS, ratio, uniformity | Endotoxin | Segregation and ratio drift |
| New supplier | Full panel plus independent assay | Copper content for GHK-Cu | Different definitions of the blend |
| Disputed result | Full panel | Orthogonal method | Resolves co-elution ambiguity |

Three questions are worth asking before an order. Which sequences define the three components, and what are their theoretical masses? Is the uniformity result from the filled vials or from the bulk powder? Does the certificate report measured amounts per component, or does it repeat the label claim? A supplier who can answer all three has a batch record; one who cannot has a label.

## The Author's Take

**Position.** A GLOW certificate should be rejected if it reports a single purity percentage for the blend. The product is defined by its components and their ratio, and a single number cannot describe either.

**Reasoning.** Blends concentrate every analytical weakness of single peptides. Co-elution hides impurities, UV response varies by component, and filling can separate what the blender mixed. The only way to know what is in the vial is to measure each component, confirm each identity, and check the ratio and uniformity. A supplier who understands this will have the data; a supplier who does not will offer a number that sounds like purity but describes a chromatographic accident.

**Disclosure.** Peptides of China sells research peptides, including blends. This article describes analytical characterization and sourcing judgment; it is not an effects claim, a dosing guide, or medical advice. GLOW and its components are supplied for laboratory research use only, and the blend is not an approved product.

## Sources

- Sikirić, P., Seiwerth, S., Grabarević, Z., Rucman, R., Petek, M., Jagić, V., et al. (1997). The influence of a novel pentadecapeptide, BPC 157, on N(G)-nitro-L-arginine methylester and L-arginine effects on stomach mucosa integrity and blood pressure. *European Journal of Pharmacology*, 332(1), 23–33. [doi:10.1016/S0014-2999(97)01033-9](https://doi.org/10.1016/S0014-2999%2897%2901033-9)
- Chang, C. H., Tsai, W. C., Lin, M. S., Hsu, Y. H., & Pang, J. H. (2011). The promoting effect of pentadecapeptide BPC 157 on tendon healing involves tendon outgrowth, cell survival, and cell migration. *Journal of Applied Physiology*, 110(3), 774–780. [doi:10.1152/japplphysiol.00945.2010](https://doi.org/10.1152/japplphysiol.00945.2010)
- Pickart, L., & Margolina, A. (2018). Regenerative and protective actions of the GHK-Cu peptide in the light of the new gene data. *International Journal of Molecular Sciences*, 19(7), 1987. [doi:10.3390/ijms19071987](https://doi.org/10.3390/ijms19071987)
- United States Pharmacopeia. General Chapter &lt;905&gt; Uniformity of Dosage Units. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;621&gt; Chromatography. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;921&gt; Water Determination. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- United States Pharmacopeia. General Chapter &lt;85&gt; Bacterial Endotoxins Test. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- ICH. Q6B Specifications: Test Procedures and Acceptance Criteria for Biotechnological/Biological Products. [database.ich.org](https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf)
