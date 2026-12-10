# BR-GC-004 — Generate Catalogue - Create PDF of the labels

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002488
Status: Imported (open / open) — needs review
Module: ksf_generate_catalogue

## Business Requirement

Generate Catalogue - Create PDF of the labels

## Detail (from Mantis)

Right now, we generate a CSV file which is then loaded into LibreOffice and MailMerged into doc printing 3of9 labels.



Can we create the labels right out of FrontAccounting?

*Can we use the 3of9 font file?



Can we change the number of labels on a page (therefore the sizing/spacing...)

*Lets start with the 30/page return address labels we've been using

## Relationships

**Tests:** UAT-GC-004, UAT-GC-025

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-004-001-render-label-pdfs.md`, `ksf_generate_catalogue/ProjectDcs/UC-GC-025-stock-check-sheets-print-barcodes.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-001-generate-catalogue.md` ([#0000041](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=41))

**Children:** _none_

**Related:** `ksf_generate_catalogue/ProjectDcs/BR-GC-003-generate-catalogue-labels-for-multiple-po-deliveries.md` ([#0002483](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2483)), `ksf_generate_catalogue/ProjectDcs/BR-GC-021-generate-catalogue-create-pdf-of-the-labels-thermal-printer.md` ([#0003218](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3218))

## Source & traceability

- **Mantis:** [#0002488](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2488) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-004-generate-catalogue-create-pdf-of-the-labels.md`
- **Original Mantis status:** open / open

## Acceptance

_To be defined when this archived requirement is promoted._
