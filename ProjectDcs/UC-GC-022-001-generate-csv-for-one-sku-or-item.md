# UC-GC-022-001 — Generate a label CSV on demand for one SKU or item

@BABOK Related: UC-GC-022-001, BR-GC-022, BR-GC-023, BR-GC-024

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
For real-time label printing from a phone or desktop label app, a user generates
the CSV for a single SKU (or from the Items screen) instead of a whole delivery.

## Actors
- Inventory user

## Preconditions
- The item/SKU exists.

## Main flow
1. Trigger "generate file" from the item screen or a single-SKU action.
2. Reuse the delivery CSV generator, adjusted to take one item.
3. Produce the file and offer it to the label software.

## Alternate flows
- **1a. Item not found:** a clear error is shown and no file is written.

## Postconditions
- A single-item CSV is available for on-demand label printing.

## Acceptance
- Single-SKU and item-screen generation per UAT-GC-022.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-022-generate-catalogue-generate-csv.md`
**Children:** _none_
**Requirements covered:** BR-GC-022, BR-GC-023, BR-GC-024
**Tests:** UAT-GC-022
