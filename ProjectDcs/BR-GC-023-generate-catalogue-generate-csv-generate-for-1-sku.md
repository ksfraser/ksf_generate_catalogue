# BR-GC-023 — Generate Catalogue - Generate CSV - Generate for 1 SKU

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0003228
Status: Historical (resolved / fixed) — imported from archive
Module: ksf_generate_catalogue

## Business Requirement

Generate Catalogue - Generate CSV - Generate for 1 SKU

## Detail (from Mantis)

In order to print labels on demand, in real time, we need to either "print" the pdf to the label printer, or we need to generate the CSV with the data for the label printer software.



As the label software is available for cell phone and desktop, having a button in various places (e.g. inventory - item screen) to generate the file so we can then load and print would help.



Code already exists to generate the file for multiple skus via a Delivery. Adjust to take 1 sku.

## Relationships

**Tests:** UAT-GC-022

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-022-001-generate-csv-for-one-sku-or-item.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-022-generate-catalogue-generate-csv.md` ([#0003223](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3223))

**Children:** _none_

**Related:** `ksf_generate_catalogue/ProjectDcs/BR-GC-024-generate-catalogue-generate-csv-generate-for-item.md` ([#0003233](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3233))

## Source & traceability

- **Mantis:** [#0003228](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3228) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-023-generate-catalogue-generate-csv-generate-for-1-sku.md`
- **Original Mantis status:** resolved / fixed

## Acceptance

_To be defined when this archived requirement is promoted._
