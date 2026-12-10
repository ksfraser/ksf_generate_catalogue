# BR-GC-003 — Generate Catalogue - Labels for multiple PO/Deliveries

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002483
Status: Historical (resolved / fixed) — imported from archive
Module: ksf_generate_catalogue

## Business Requirement

Generate Catalogue - Labels for multiple PO/Deliveries

## Detail (from Mantis)

Be able to select multiple Purchase Orders when generating labels.



We may receive multiple orders in a short time period so want to be able to print the labels for all of them.



TODO: Be able to also do a range

*Update the FORM to select the range

*Update the query to use the correct limit



ASSUMPTION:

We are grabbing all sequential deliveries between low and high. We are not filtering by supplier.

## Relationships

**Tests:** UAT-GC-003

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-003-001-generate-labels-for-multiple-deliveries.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-001-generate-catalogue.md` ([#0000041](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=41))

**Children:** _none_

**Related:** [#0002323](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2323) (IDEA, not minted), `ksf_generate_catalogue/ProjectDcs/BR-GC-004-generate-catalogue-create-pdf-of-the-labels.md` ([#0002488](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2488)), `ksf_generate_catalogue/ProjectDcs/BR-GC-012-generate-catalogue-last-delivery-we-created-a-label-for.md` ([#0002973](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2973))

## Source & traceability

- **Mantis:** [#0002483](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2483) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-003-generate-catalogue-labels-for-multiple-po-deliveries.md`
- **Original Mantis status:** resolved / fixed

## Acceptance

_To be defined when this archived requirement is promoted._
