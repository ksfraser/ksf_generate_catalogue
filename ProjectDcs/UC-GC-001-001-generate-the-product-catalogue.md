# UC-GC-001-001 — Generate the product catalogue export

@BABOK Related: UC-GC-001-001, BR-GC-001

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
An administrator selects the products to publish and generates the catalogue
export file consumed by Square, WooCommerce and the label/CSV workflow.

## Actors
- Catalogue administrator

## Preconditions
- Products and prices exist in FrontAccounting.

## Main flow
1. Choose the export population (category/stock range) and target format.
2. The module queries item, price and inventory data.
3. Rows are emitted with the configured columns and written to the export file.
4. The file is offered for download and the run is logged.

## Alternate flows
- **1a. Empty selection:** the export is refused with a clear message.
- **2a. Missing supplier/vendor data:** affected rows are marked for review.

## Postconditions
- A single catalogue file is produced for downstream import and label printing.

## Acceptance
- Export reflects current stock and pricing per UAT-GC-001.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-001-generate-catalogue.md`
**Children:** _none_
**Requirements covered:** BR-GC-001
**Tests:** UAT-GC-001
