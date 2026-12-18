# peptidesofchina.com — content quality audit, 2026-12-18

Scope: content quality only (no technical SEO, deployment or performance review).
Method: read-only measurements on `src/content` markdown bodies plus a link check on the built `dist` output. Word counts are whitespace tokens after stripping markdown link syntax and markup. Similarity is 5-gram token Jaccard on the body text (lowercased).

## Result

| Dimension | Weight | Previous (2026-12-18 09:37) | Now | Main basis |
|---|---:|---:|---:|---|
| Accuracy and claim safety | 20% | 62 | 86 | All six dosage-route pages rewritten; no numeric human dose ranges remain; every claim has a source |
| Content depth | 20% | 82 | 84 | Blog median 2,429 words; six rewritten pages 2,228–2,300 words; five trust pages expanded |
| Originality and duplication | 15% | 74 | 78 | Desk simulations and original analysis in six pages; no ≥0.30 duplicate pair; news cluster still formulaic |
| Reader value | 15% | 78 | 82 | Contact, custom services, manufacturing partners, company and author expanded with process detail |
| Structure and evidence | 15% | 85 | 86 | 382/382 files have author and date; products, blog, news 100% have Sources; six rewrites each carry 5–6 verified sources |
| Coverage | 15% | 88 | 88 | 127 products, 195 blog, 38 news, 22 pages |
| **Total** | | **77.6** | **84.1** | |

Quality gate: **PASS** for this round, with the residual items below.

## What changed in this round

1. `aod-9604-dosage`, `tb-500-daily-vs-pulsed-dosing`, `5-amino-1mq-dosage`, `semax-dosage-mg-per-day`, `ghk-cu-dosage-benefits` — rewritten as research-use analytical guides; each has one desk simulation with Assumptions / Parameters / Calculation / Result / Sensitivity / Limits, an Author's Take (Position / Reasoning / Disclosure), and 5 sources.
2. `p21-nasal-spray` — rewritten from a community-dosing and administration-protocol page into an identity, literature and batch-verification guide; the dose table, the stepwise intranasal protocol and a broken table row were removed. Desk simulation: assigning an intact mass to Ac-DGGLAG-NH2 (529.52 Da) versus PubChem P021 (578.7 Da).
3. Trust pages expanded: contact 181→669 words, custom-peptide-services 197→670, manufacturing-partners 246→734, company 334→690, author page ~150→365 visible words. No new company facts, contacts, credentials or certificates were added; all statements reuse facts already on the site.
4. Fixed an unrendered markdown table in `peptides-in-immune-response-research-2026-guide.md` (missing blank line before the header row).

## Measurements

- Content files: 382 (127 products, 195 blog, 38 news, 22 pages); 859,216 words in total.
- Word counts (min / mean / median / max): products 2,081 / 2,583 / 2,612 / 3,230; blog 667 / 2,457 / 2,429 / 3,224; news 155 / 268 / 250 / 671; pages 274 / 1,902 / 634 / 6,104.
- Author / date: 382/382. Sources: products 127/127, blog 195/195, news 38/38, pages 5/22. Author's Take: products 127/127, blog 195/195, pages 6/22.
- Duplicate titles: 0. Duplicate descriptions: 0.
- 5-gram Jaccard > 0.12: products 2 (max 0.129), blog 2 (max 0.135), pages 2 (max 0.157), news 582 (max 0.290). No pair ≥ 0.30.
- Desk simulation pages: 6; all six contain the six required subsections.
- `mg/day` appears on 2 pages, both ICH Q3C/Q3A regulatory context (residual-solvent PDEs and impurity thresholds), not as doses; `µg/day` 1 page, same context.
- Built output: 387 `index.html` pages, 387 sitemap URLs, 0 broken internal hrefs.
- Source links checked: all 8 PubChem CIDs returned 200; all 10 DOIs cited in the six rewritten pages resolved to matching titles in Crossref; publisher 403s were bot blocks, not dead DOIs.
- Filler words: robust 2, elevate 4, crucial 1, unlock 1 (mostly in a paper title or a news line).

## Residual issues (not blocking)

1. **News cluster repetition**: 38 news posts are short and formulaic — 582 pairs > 0.12, max 0.290. Low stakes for search, but the cluster reads as a template.
2. **Pages without Sources**: 17/22 static pages still have no Sources section; the legal and alternative-comparison pages are the shortest (274–395 words).
3. **No named reviewer**: the byline is `POC Tech Team`; no named technical reviewer with verifiable credentials. Needs an owner-supplied identity before it can be improved.
4. **News and legal page depth**: news median 250 words; several policy pages remain 274–395 words.
5. **Similarity baseline**: this audit uses body-text 5-gram Jaccard, which reads lower than the earlier ad-hoc scan; compare dimensions and direction, not the raw pair count.
