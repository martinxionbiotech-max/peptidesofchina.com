---
title: "Why Funders Require Reproducibility Plans — and What They Ask About Reagents"
slug: "why-funding-bodies-require-reproducibility-plans"
description: "What NIH and other funders actually require in a rigor and reproducibility plan, the reagent documentation reviewers expect, and the records that keep a multi-year study traceable."
author: "POC Tech Team"
updated: "2026-11-29"
---
**Funders require reproducibility plans because a grant is a claim about the future: that the work can be repeated, by someone else, with materials that are what they say they are.** For a study that runs three years, the reagent in month thirty has to be chemically comparable to the reagent in month one. NIH made that expectation explicit in 2015 with NOT-OD-15-103, which added rigor and reproducibility review criteria to applications, and the data-management policy that took effect in January 2023 extended the same logic to the records behind the results.

The practical burden falls on the reagent section of the plan. Reviewers do not expect a supplier audit, but they do expect the applicant to name what will be bought, how identity and purity will be verified, and what happens when a lot fails. A plan that says "peptides will be obtained from a reputable supplier" answers none of those questions. A plan that names the certificate fields, the acceptance criteria, and the quarantine step answers all three in a page.

## What the Requirement Actually Says

NOT-OD-15-103, issued in 2015 and effective for applications submitted on or after January 25, 2016, updated NIH's instructions for the Research Strategy section. It asks applicants to address four things: the rigor of the prior research that supports the proposal, the scientific premise of the project, the research design and methods, and the consideration of relevant biological variables such as sex.

The reagent question sits inside the third item. If the design depends on a peptide's identity and purity, the design section has to say how those properties will be established and maintained. That is not a separate bureaucracy; it is the same requirement that makes a methods section reproducible. A reviewer who cannot tell whether the peptide is the stated sequence has no basis for judging whether the experiment tests what it claims to test.

The data-management policy adds a second layer. Since January 25, 2023, NIH-funded applicants must include a data management and sharing plan that describes the data to be produced, the metadata and standards that will accompany it, the repository where it will be deposited, and the timeline. Reagent records are part of that metadata: a dataset without the lot numbers and certificate identifiers behind it is harder to reuse and harder to defend.

## What Reviewers Look For in the Reagent Section

Five elements show up repeatedly in successful plans.

**Named material, not a category.** "Synthetic peptide" is a category. A sequence, a modification, and a supplier are a material. The plan should identify the compound at the level a certificate can confirm.

| Plan element | Weak phrasing | Reviewer-grade phrasing |
|---|---|---|
| Material identity | "research-grade peptide" | "BPC-157 acetate; sequence and lot recorded at receipt" |
| Verification | "supplier COA on file" | "identity by ESI-MS within 0.1%; purity by RP-HPLC at 214 nm" |
| Acceptance | "high purity" | "≥98.0% area; no single unspecified impurity above 1.0%" |
| Traceability | "lots are tracked" | "lot number entered in the notebook and in dataset metadata" |
| Deviation | not addressed | "quarantine, supplier notice within five working days, replacement or re-test" |

**A stated verification method.** The plan should say whether identity will be confirmed by mass spectrometry, whether purity will be checked by HPLC, and whether the laboratory will rely on the supplier certificate or run an in-house check. Either answer is acceptable; silence is not.

**Numeric acceptance criteria.** "High purity" is not a criterion. "≥98.0% by RP-HPLC area at 214 nm, with mass within 0.1% of theoretical" is. The numbers can be modest as long as they are stated and applied consistently.

**A lot-tracking scheme.** Each shipment needs a lot number that appears in the laboratory notebook and in the dataset metadata. Without that link, a result cannot be traced back to the material that produced it.

**A deviation path.** What happens when a lot fails the criterion? A plan that describes quarantine, supplier notification, and replacement is more credible than one that assumes every lot will pass.

## The Documentation Fields That Satisfy a Reviewer

| Field | Why a reviewer cares | Where it appears |
|---|---|---|
| Compound name, sequence, and modification | Defines the material independent of the supplier's trade name | Certificate, methods section |
| Lot number and fill date | Links a result to a specific manufactured batch | Certificate, notebook, dataset metadata |
| Identity method and result | Shows the material is the claimed sequence | Certificate, in-house MS report |
| Purity method, wavelength, and integration threshold | Makes the purity number comparable across lots | Certificate, method SOP |
| Assay against a named standard | Converts peak area into mass of peptide | Certificate |
| Water content and counterion | Explains the difference between fill weight and peptide content | Certificate |
| Endotoxin result | Relevant for any study where pyrogen load is a variable | Certificate |
| Storage condition and expiry | Defines the usable window | Certificate, label |
| Chain of custody | Shows the vial was not substituted in transit | Shipping record, receipt log |

The table is deliberately about fields, not about a specific certificate format. Suppliers format certificates differently, and a reviewer will not know the supplier's template. What a reviewer can check is whether the applicant's plan names the fields and whether the attached documentation contains them.

For a worked example of the document itself, the [clinical research documentation checklist](/blog/clinical-research-peptide-documentation-checklist/) lists the records a study should hold, and the [COA authentication guide](/blog/coa-verified-peptides-supplier-how-to-authenticate-research-purity-in-2026/) covers how to tell a lot-specific certificate from a template.

## Lot Traceability Across a Multi-Year Award

A three-year award will typically consume multiple lots. The traceability problem is not the first lot; it is the fourth, bought eighteen months later from a supplier who has changed fill sites or subcontracted the synthesis.

Three practices keep the chain intact.

**Record the lot at the bench, not at the freezer.** The notebook entry for an experiment should carry the lot number of the vial used. A freezer inventory that records lots by box position is not enough once vials are moved.

**Keep the certificate with the shipment record.** A certificate stored in a shared drive without the corresponding packing list cannot prove that the lot in the freezer is the lot on the certificate.

**Re-verify on receipt.** A receipt check of identity and purity, even a limited one, catches the substitution case that documentation alone cannot. The [reagent sourcing and replication note](/blog/why-reagent-sourcing-affects-study-replication/) covers why this matters for replication studies specifically, and the [meta-analysis sourcing note](/blog/why-consistent-sourcing-enables-meta-analysis/) covers the same problem across studies.

## Analytical Evidence: Instruments, Methods, Criteria

A reproducibility plan does not need to reproduce a pharmaceutical quality system, but it should borrow three of its ideas.

**Instrument qualification.** USP &lt;1058&gt; describes analytical instrument qualification in four stages: design qualification, installation qualification, operational qualification, and performance qualification. A laboratory running an HPLC for release testing does not need the full pharmaceutical apparatus, but it does need to know that the instrument's performance was checked on a schedule and that the check is recorded.

**Method validation.** ICH Q2(R2), revised in 2023, sets out the characteristics that demonstrate a method is suitable: specificity, accuracy, precision, linearity, range, detection limit, quantitation limit, and tolerance to deliberate variations in method parameters. A laboratory method for peptide purity does not need to meet every characteristic at pharmaceutical rigor, but specificity and precision are the two that decide whether a purity trend is real.

**Electronic records.** 21 CFR Part 11 defines what makes an electronic record trustworthy: audit trails, access controls, and signed records that cannot be altered without a trace. A laboratory that keeps chromatograms as PDFs with no audit trail is relying on the supplier's data system rather than its own.

**A worked metadata schema.** A minimal record for a peptide lot has eleven fields: compound name, sequence, modification, supplier, lot number, certificate identifier, identity result, purity result, water content, storage condition, and date opened. That schema fits in a spreadsheet and maps cleanly onto a repository's general metadata fields. The value is not the schema itself but the discipline of filling it at receipt, when the certificate is in hand and the vial label is readable.

**What an incomplete plan costs.** A plan missing the acceptance criteria usually comes back with a reviewer comment asking for them, which costs a resubmission cycle. A plan missing the lot-tracking scheme rarely attracts a comment, because reviewers cannot see a gap they have no reason to look for. The second case is the more expensive one: the study runs, the results are published, and the material provenance is unrecoverable when someone tries to replicate the work.

The [quality assurance process guide](/blog/peptide-quality-assurance-process-a-researchers-guide-to-sourcing-integrity/) walks through how these pieces fit a sourcing workflow, and the [academic procurement guide](/blog/how-academic-peptide-procurement-works-a-2026-guide/) covers the purchasing side, including the paperwork a university office will ask for.

## Data Management and Sharing: The Reagent Metadata

The NIH data management and sharing plan asks for the metadata that will accompany a dataset. For peptide work, the useful metadata set is small and specific: compound identifier, lot number, certificate identifier, purity result, identity result, storage condition, and the date the vial was opened. That set lets a future user filter results by material and detect a lot effect.

Two practical points are easy to miss.

**Persistent identifiers.** A Research Resource Identifier, or RRID, gives a reagent a stable identifier that survives supplier website changes. Where an RRID exists, citing it in the methods section and in the dataset metadata costs nothing and improves discoverability.

**Repository choice.** The plan should name the repository, not describe one. A generalist repository, an institutional repository, and a domain-specific database all have different metadata requirements, and the reagent fields have to be mapped to whichever one is named.

The [grant reporting note](/blog/how-grant-reporting-addresses-reagent-quality/) covers how reagent quality surfaces in progress reports, which is where a lot failure becomes a timeline problem rather than a documentation problem.

## Common Failure Modes

Four patterns account for most of the friction between a plan and a reviewer.

**The plan describes a supplier, not a material.** A statement that a supplier is "ISO certified" says nothing about the peptide in the vial. Certification of a quality system is not certification of a batch.

**The acceptance criterion is a word.** "Pharmaceutical grade" and "research grade" are not criteria. Reviewers from outside the field read them as marketing.

**The certificate is not lot-specific.** A generic certificate with no lot number cannot support a traceability claim, and attaching one to a grant application is worse than attaching nothing.

**The deviation path is missing.** A plan that assumes every lot passes is a plan that has not been tested by a real supply chain. The reviewer's question is not whether a lot will fail, but what the laboratory will do when it does.

## The Author's Take

**Position.** The reagent section of a reproducibility plan should be written by the person who will open the vials, not by the grants office. The grants office can format it, but only the bench scientist knows which certificate fields the assay actually depends on.

**Reasoning.** Reviewers are not checking for a particular supplier or a particular certificate template. They are checking whether the applicant has thought about material identity as a variable. A plan that names the sequence, the verification method, the acceptance number, and the lot-tracking scheme demonstrates that thought in four sentences. A plan that names a supplier's reputation demonstrates the opposite, and it does so in a way that is hard to fix after submission.

**Disclosure.** Peptides of China sells research peptides. This article describes funder requirements and documentation practice. It is not legal advice, a compliance certification, or an effects claim, and the products referenced are supplied for laboratory research only. Applicants should confirm the current requirements of their specific funder before submitting.

## Sources

- NIH NOT-OD-15-103: Enhancing Reproducibility through Rigor and Transparency (2015). [grants.nih.gov](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-15-103.html)
- NIH Rigor and Reproducibility guidance. [grants.nih.gov](https://grants.nih.gov/policy-and-compliance/policy-topics/reproducibility/guidance)
- NIH Data Management and Sharing Policy (effective January 25, 2023). [sharing.nih.gov](https://sharing.nih.gov/data-management-and-sharing-policy)
- ARRIVE Guidelines 2.0 for reporting animal research. [arriveguidelines.org](https://arriveguidelines.org/arrive-guidelines)
- USP &lt;1058&gt; Analytical Instrument Qualification. United States Pharmacopeia. [usp.org/usp-nf](https://www.usp.org/usp-nf)
- ICH Q2(R2) Validation of Analytical Procedures (2023). [database.ich.org](https://database.ich.org/sites/default/files/ICH_Q2%28R2%29_Guideline_2023_1130.pdf)
- 21 CFR Part 11 — Electronic Records; Electronic Signatures. [ecfr.gov](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)
- ISO/IEC 17025:2017 General requirements for the competence of testing and calibration laboratories. [iso.org](https://www.iso.org/standard/66912.html)
- ICH Q6B Specifications: Test Procedures and Acceptance Criteria for Biotechnological/Biological Products. [database.ich.org](https://database.ich.org/sites/default/files/Q6B%20Guideline.pdf)
