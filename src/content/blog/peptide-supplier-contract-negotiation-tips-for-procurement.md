---
title: "Peptide Supplier Contracts: Clauses That Decide a Dispute"
slug: "peptide-supplier-contract-negotiation-tips-for-procurement"
description: "The clauses that decide whether a peptide order is recoverable: specification, inspection window, sampling, change control, delivery terms, and remedies."
author: "POC Tech Team"
updated: "2026-12-07"
---
**A peptide supply contract is only as strong as its specification schedule and its notice procedure.** Price, lead time, and payment terms get negotiated because they are visible. The clauses that decide whether a failed batch is recoverable — conformity definition, inspection window, sampling plan, change notification, and remedy — are usually copied from a template written for a different product.

The asymmetry is easy to miss. A buyer who overpays by three percent loses three percent. A buyer who cannot reject a batch that fails identity loses the order, the study schedule, and the cost of the independent testing that proved the failure. The contract does not need to be long. It needs to attach a measurable specification, define how conformity is tested, and give the buyer a procedure when the answer is no.

This article sets out the terms worth fixing before a purchase order is issued, with the convention or statute behind each one. It is commercial drafting guidance for procurement teams, not legal advice. Governing law and enforceability vary by jurisdiction, and a contract review should involve counsel in the buyer's jurisdiction.

## Put the specification in a numbered schedule

The specification is the contract's technical center of gravity. Every other clause refers back to it, so an ambiguous specification makes rejection, replacement, and damages arguments unwinnable.

Write the specification as a numbered document with a version, and attach it to the agreement by reference. At minimum it should name the product, the sequence or catalog identifier, the lot size, the purity method with column and gradient, the identity method with mass tolerance, the counterion, the water limit, the fill convention, and the documentation set. The [supplier contract guide](/blog/how-peptide-sourcing-contracts-work-a-procurement-guide/) covers the commercial structure around it.

A useful test is whether a laboratory that has never spoken to the supplier could test the batch against the schedule and reach the same pass or fail answer. If the schedule says "≥98% HPLC" without a wavelength, column, and gradient, two laboratories can produce different results on the same vial. If it says "≥98.0% area at 220 nm on a C18 column, 4.6 × 250 mm, 5 µm, with the gradient in Annex A," the result is reproducible.

| Specification field | What to write | Why it matters |
| --- | --- | --- |
| Identity | Sequence, modifications, monoisotopic mass, mass tolerance | Separates the target peptide from truncations and analogues |
| Purity | Method, column, mobile phase, gradient, wavelength, limit | Makes the percentage comparable across labs |
| Assay or content | Basis (as-is, anhydrous, peptide base), method | Converts a label mass into peptide mass |
| Counterion | TFA, acetate, or chloride, with limit | Changes mass, pH, and chromatographic behavior |
| Water | Karl Fischer limit, typically ≤5–8% | A 2% water shift changes every concentration calculation |
| Fill | Nominal mass, tolerance, fill record | Turns "10 mg" from a label into a measurement |
| Documentation | COA, batch record, raw data, method summaries | Makes the release decision reviewable |
| Microbiology | Endotoxin method and limit, sterility if claimed | Separates two tests that fail independently |

The schedule should also state what counts as a deviation. A result of 97.9% against a 98.0% limit is a failure, not a rounding event. A counterion change from trifluoroacetate to acetate is a different product for many assays, even when the sequence is unchanged.

## Define conformity and the inspection window

Conformity is a legal conclusion built on a technical one. The contract should say which specification version applies, which methods decide each attribute, and what happens when the parties disagree.

Under the United Nations Convention on Contracts for the International Sale of Goods, Article 35 requires goods to conform to the quantity, quality, and description in the contract and to be packaged in the manner required. Article 38 requires the buyer to examine the goods, or have them examined, within as short a period as is practicable. Article 39 requires notice of a lack of conformity within a reasonable time, and Article 40 prevents a seller from relying on the notice rules when it knew or could not have been unaware of the defect and did not disclose it. Article 44 preserves a remedy where the buyer has a reasonable excuse for failing to notify.

The practical translation is a two-tier notice window. Visible discrepancies — wrong vial count, damaged packaging, a label that does not match the invoice — should be notified within 5 to 10 business days of receipt. Latent defects — identity, purity, water, or endotoxin results that require testing — should be notified within 30 days, with a longer window for defects that could not have been discovered by reasonable inspection. The contract should say which tier applies to which test.

In the United States, Uniform Commercial Code § 2-513 gives the buyer a right to inspect the goods before payment or acceptance when the goods are tendered or delivered. That right can be waived by agreement, and it is often effectively waived by a payment term that requires full payment before shipment. A buyer who wants an inspection right should either retain a balance payment until receipt or write an explicit acceptance procedure into the contract.

## Put sampling and acceptance criteria in the contract

A specification without a sampling plan is a statement about an ideal vial, not about the lot. The contract should state how many vials are drawn, how they are selected, which tests are destructive, and what happens to the retain samples.

For attribute sampling, ISO 2859-1 and its U.S. counterpart ANSI/ASQ Z1.4 provide accepted plans. A common starting point for a lot of 501 to 1,200 vials is general inspection level II, sample size code letter J, which calls for 80 units. The standard's tables then supply the acceptance and rejection numbers for the acceptable quality limit chosen in the schedule. At an AQL of 1.0, the plan is usually 2 accept and 3 reject; at 2.5, it is usually 5 accept and 6 reject. The exact numbers should be checked against the current edition and written into the schedule, not left to the inspector.

For analytical testing, the plan is different. A workable default is to sample three vials per lot, test one for identity and purity, test a second for water and counterion, and retain the third unopened. The [quality testing framework](/peptide-quality-testing/) explains how those results fit into a release decision. If the first result is near a limit, test the retain vial before making a disposition. This is not a statistical guarantee, but it catches the common failure modes: a mislabeled lot, a fill problem, and a moisture excursion.

| Lot size (vials) | Code letter | Sample size | Typical use |
| --- | --- | ---: | --- |
| 151–280 | G | 32 | Small pilot lot |
| 281–500 | H | 50 | Mid-size lot |
| 501–1,200 | J | 80 | Standard production lot |
| 1,201–3,200 | K | 125 | Large lot or multi-lot shipment |

The table is illustrative and should be checked against the current standard before it is used in a binding schedule. The point is not the specific numbers; it is that the contract names a plan and a decision rule.

## Make change control a notification obligation

The most expensive quality failure is a silent change. A supplier switches synthesis sites, moves to a new purification column, changes the counterion, or substitutes a vial supplier. The product page stays the same. The next batch behaves differently.

ICH Q7, the Good Manufacturing Practice guide for active pharmaceutical ingredients, requires a formal change control system to evaluate changes that may affect production and control. The contract should turn that internal system into an external obligation: the supplier must notify the buyer in writing at least 30 days before any change to the synthesis site, the purification method, the counterion, the container closure, or the specification. The buyer then decides whether to accept the change, require re-qualification, or terminate the supply.

A workable re-qualification rule is three consecutive lots tested against the full specification before the change is released for regular orders. For a research peptide, a single lot may be enough for a screening study, but it is not enough to establish that the process change did not alter the impurity profile.

The clause should also cover sub-suppliers. If the supplier buys bulk peptide from a third party and repackages it, the identity of that third party is part of the product definition. A contract that permits undisclosed subcontracting has no change control, because the most important change can happen one tier upstream.

## Fix delivery terms and where risk transfers

Delivery terms decide who pays for freight, who clears customs, and who owns the loss when a parcel is damaged or seized. They should be written as Incoterms 2020 rules with a named place, not as loose phrases like "FOB China" or "DDP."

| Rule | Risk transfers | Freight and insurance | Best use |
| --- | --- | --- | --- |
| EXW | At the seller's premises | Buyer arranges both | Buyer has a strong forwarder and export team |
| FCA | When goods are loaded on the buyer's carrier, or placed at the buyer's disposal | Buyer arranges main carriage | Buyer wants control of the forwarder |
| CPT | When goods are handed to the first carrier | Seller pays carriage; insurance is buyer's choice | Routine air freight |
| CIP | When goods are handed to the first carrier | Seller pays carriage and all-risk insurance at 110% of contract value | High-value or temperature-sensitive shipments |
| DAP | At the named destination, ready for unloading | Seller pays carriage; buyer clears import | Buyer is the importer of record |
| DDP | At the named destination, import cleared | Seller pays duty and clears import | Seller has a local importer entity |

For peptide shipments, CIP is often the cleanest compromise: the seller buys the freight and the insurance, while the buyer retains control of the import declaration. DDP looks convenient, but it can put the seller in the position of importing a research chemical without the right registration. The contract should also require the seller to provide the commercial invoice, packing list, certificate of analysis, and any safety data sheet before dispatch. The [shipping documentation guide](/blog/why-legitimate-documentation-matters-in-peptide-shipping/) lists the fields that customs and receiving teams check first. The [customs clearance guide](/blog/research-peptide-customs-clearance-a-professional-b2b-sourcing-guide-2026/) covers the entry documents that sit behind those terms.

Insurance deserves its own sentence. A policy that covers "goods in transit" at a generic value may not respond to a temperature excursion, a customs hold, or a seizure. The buyer should ask for the policy wording, not just the certificate.

## Structure payment around acceptance, not hope

Payment terms are a risk allocation. A 100% advance payment transfers all performance risk to the buyer. A 30% deposit with 70% before shipment is common, but it still pays the balance before the buyer has tested anything. A letter of credit at sight adds a bank's documentary check, but it does not check the chemistry.

A more balanced structure is a deposit, a balance on dispatch against a complete document set, and a retention released after the buyer's receipt inspection. For a first order, a 30/60/10 split is reasonable: 30% deposit, 60% against the shipping documents, 10% after acceptance. For repeat orders, net 30 terms may be justified once the supplier has a documented batch history.

The contract should say what happens if the documents are incomplete. A certificate without a lot number, a packing list without vial weights, or a COA without a method is a documentary failure, and the balance should not be released until it is cured. That is a stronger control than a promise to "provide full documentation."

## Write remedies that a buyer can actually use

A remedy clause should answer four questions: what counts as a failure, who decides, what the supplier must do, and what the buyer can recover.

Define failure objectively: any specification parameter outside its limit, confirmed by a laboratory accredited to ISO/IEC 17025 for the method, using a sample drawn from the delivered lot. Give the supplier a right to retest the retain sample, but not a veto. Set a timeline: replacement or refund within 30 days of the confirmed failure, with the supplier bearing the cost of the return and the buyer's reasonable testing cost.

The remedy menu should include replacement, credit, and refund. Replacement is usually the buyer's preference, but it is only useful if the supplier can produce a conforming lot within the study timeline. A credit preserves the relationship but does not solve the experiment. A refund returns the cash but not the time. The contract should let the buyer choose, rather than leaving the choice to the seller.

Liability caps are normal, but they should not swallow the remedy. A cap at 100% of the invoice value is common; a cap at 50% is not a serious commitment. Consequential damages are usually excluded, which is why the specification and the testing cost matter more than the liability clause. If the peptide is custom-synthesized for a regulated program, the buyer should negotiate a higher cap or a specific performance clause.

## Audit rights, records, and an exit that works

A supplier that cannot show records cannot prove conformity. The contract should give the buyer a right to audit the manufacturing site and the quality system, with reasonable notice and confidentiality protection. For a distributor or repackager, the audit right should extend to the sub-supplier that made the bulk material.

Record retention should be at least three years after the last shipment, and longer if the product supports a regulated study. The records should include the batch record, the analytical raw data, the deviation reports, and the shipping temperature records. The [documentation package guide](/blog/peptide-documentation-package/) lists the fields that should travel with each lot, and the [GMP assessment guide](/blog/how-to-assess-peptide-supplier-gmp-compliance-in-2026/) covers the site evidence behind them.

The exit clause matters as much as the entry clause. If the supplier changes ownership, loses a site, or fails two consecutive lots, the buyer needs a way to transition to a new source without losing the specification history. A good exit clause requires the supplier to provide the last batch record, the analytical methods, and a reasonable transition period. It also returns or destroys the buyer's confidential specifications.

## The Author's Take

**Position.** Procurement should spend its negotiating capital on the specification schedule, the notice window, and the remedy clause, and treat the unit price as the last variable. A three percent discount on a batch that cannot be rejected is not a saving.

**Reasoning.** Peptide supply failures are rarely dramatic. They look like a purity result at 97.4% against a 98.0% specification, a counterion that changed from trifluoroacetate to acetate, or a replacement batch that arrives six weeks after the study was scheduled to start. Each of those is a contract problem before it is a chemistry problem, because the contract either gives the buyer a procedure or leaves them with an argument. The CISG and Incoterms references in this article exist to give that procedure a shared vocabulary; they do not replace local counsel. A buyer who can point to a numbered specification, a 30-day notice, and a named remedy has a position. A buyer who can point only to an email chain has a hope.

**Disclosure.** Peptides of China sells research peptides. This article describes commercial terms and sourcing judgment; it is not legal advice, an effects claim, a dosing guide, or medical advice. Products referenced on this site are supplied for laboratory research use only, as the [research-use disclaimer](/research-use-disclaimer/) sets out. Contract terms are agreed case by case, and buyers should have agreements reviewed under their own governing law.

## Sources

1. United Nations Commission on International Trade Law. United Nations Convention on Contracts for the International Sale of Goods (CISG), Articles 35, 38, 39, 40, and 44. https://uncitral.un.org/en/texts/salegoods/conventions/sale_of_goods/cisg
2. Cornell Law School. Uniform Commercial Code § 2-513: Buyer's Right to Inspection of Goods. https://www.law.cornell.edu/ucc/2/2-513
3. International Chamber of Commerce. Incoterms 2020. https://iccwbo.org/resources-for-business/incoterms-rules/incoterms-2020/
4. International Organization for Standardization. ISO 2859-1: Sampling procedures for inspection by attributes — Part 1. https://www.iso.org/standard/1141.html
5. International Council for Harmonisation. ICH Q7: Good Manufacturing Practice Guide for Active Pharmaceutical Ingredients, Section 12 (Change Control). https://database.ich.org/sites/default/files/Q7%20Guideline.pdf
6. International Council for Harmonisation. ICH Q6A: Specifications — Test Procedures and Acceptance Criteria for New Drug Substances and New Drug Products. https://database.ich.org/sites/default/files/Q6A%20Guideline.pdf
7. U.S. Code of Federal Regulations. 21 CFR 211.194: Laboratory Records. https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211/subpart-J/section-211.194
8. International Organization for Standardization. ISO/IEC 17025: General Requirements for the Competence of Testing and Calibration Laboratories. https://www.iso.org/standard/66912.html
9. U.S. Customs and Border Protection. 19 CFR Part 163: Recordkeeping. https://www.ecfr.gov/current/title-19/chapter-I/part-163
