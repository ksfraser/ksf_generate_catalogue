# BR-GC-008 — Extend Square Export - Token - delete

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002828
Status: Imported (open / open) — needs review
Module: ksf_generate_catalogue

## Business Requirement

Extend Square Export - Token - delete

## Detail (from Mantis)

Extend Square Export to include extra columns - Token



Square uses the Token as the Primary Key for identifying products that you are updating.



Have a method to manually delete a token

*UI to select the token - Select by Stock ID

**We have the stock_id and token in the error CSV

**It is possible that the table has multiple tokens for the same stock_id. Show a list of results, with a check box to select the ones to delete?

## Relationships

**Tests:** UAT-GC-007

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-007-001-maintain-square-item-tokens.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-006-extend-square-export-token.md` ([#0002818](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2818))

**Children:** _none_

**Related:** `ksf_generate_catalogue/ProjectDcs/BR-GC-007-extend-square-export-token-import.md` ([#0002823](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2823))

## Source & traceability

- **Mantis:** [#0002828](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2828) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-008-extend-square-export-token-delete.md`
- **Original Mantis status:** open / open

## Acceptance

_To be defined when this archived requirement is promoted._
