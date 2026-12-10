# BR-GC-007 — Extend Square Export - Token - Import

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002823
Status: Imported (open / open) — needs review
Module: ksf_generate_catalogue

## Business Requirement

Extend Square Export - Token - Import

## Detail (from Mantis)

Extend Square Export to include extra columns - Token



Square uses the Token as the Primary Key for identifying products that you are updating.



Have a way to import a Square Catalogue file. Import any missing items/tokens into the Token field.

*Upload form to select file

*Form processessor to take uploaded file and insert missing tokens

*Results screen telling us how many tokens inserted, how many tokens are different, how many tokens the same, how many tokens we have but Square doesn't.

**Prompt to update different/missing?

***Prompt to delete tokens Square didn't mention

***Prompt to update tokens that are different.

## Relationships

**Tests:** UAT-GC-007

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-007-001-maintain-square-item-tokens.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-006-extend-square-export-token.md` ([#0002818](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2818))

**Children:** _none_

**Related:** `ksf_generate_catalogue/ProjectDcs/BR-GC-008-extend-square-export-token-delete.md` ([#0002828](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2828))

## Source & traceability

- **Mantis:** [#0002823](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2823) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-007-extend-square-export-token-import.md`
- **Original Mantis status:** open / open

## Acceptance

_To be defined when this archived requirement is promoted._
