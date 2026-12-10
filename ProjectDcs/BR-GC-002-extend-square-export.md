# BR-GC-002 — Extend Square Export

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002348
Status: Imported (open / reopened) — needs review
Module: ksf_generate_catalogue

## Business Requirement

Extend Square Export

## Detail (from Mantis)

Extend Square Export to include extra columns

1 - Token (if we know it)

2 - Sales Dates (for Woo more so than Square but we are using the same file)

3 - Separate out Highland Games inventory from TOTAL inventory

--This was nullifying items where we hadn't received the vendor order into FA but had counted inventory. So +5 in HG and -5 in HOLD would show 0 available. (See 2828/998)

## Relationships

**Tests:** UAT-GC-002

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-002-001-extend-square-export-columns.md`

**Parent:** _none (root requirement)_

**Children:** `ksf_FA_Square/ProjectDcs/BR-SQ-002-new-columns-in-csv-item-type.md` ([#0002813](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2813)), `ksf_generate_catalogue/ProjectDcs/BR-GC-006-extend-square-export-token.md` ([#0002818](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2818)), `ksf_generate_catalogue/ProjectDcs/BR-GC-009-extend-square-export-sales-dates-and-prices.md` ([#0002833](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2833)), `ksf_generate_catalogue/ProjectDcs/BR-GC-010-extend-square-export-seo-values.md` ([#0002838](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2838)), `ksf_generate_catalogue/ProjectDcs/BR-GC-011-extend-square-export-non-unique-product-titles.md` ([#0002843](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2843)), `ksf_generate_catalogue/ProjectDcs/BR-GC-015-square-export-variations.md` ([#0002993](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2993))

**Related:** `ksf_FA_PriceBook/ProjectDcs/UC-PB-018-sales-order-price-lookup.md` ([#0000057](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=57)), [#0000998](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=998) (IDEA, not minted), [#0002323](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2323) (IDEA, not minted)

## Source & traceability

- **Mantis:** [#0002348](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2348) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-002-extend-square-export.md`
- **Original Mantis status:** open / reopened

## Acceptance

_To be defined when this archived requirement is promoted._
