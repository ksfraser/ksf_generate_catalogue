# UAT-GC-001 — Generate the product catalogue

@BABOK Related: UC-GC-001-001, BR-GC-001

| | |
|---|---|
| ID | UAT-GC-001 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-001-001-generate-the-product-catalogue.md`

## Test Cases

### UAT-GC-001-001-export-selected-products

**Given** a populated category,
**When** the administrator generates the catalogue,
**Then** the file contains exactly the selected products with current stock and price.

### UAT-GC-001-002-empty-selection-refused

**Given** no products selected,
**When** generate is pressed,
**Then** the run is refused with a message and no empty file is written.

### UAT-GC-001-003-missing-vendor-data

**Given** an item without received vendor stock,
**When** the export runs,
**Then** the row is marked for review rather than silently zeroed.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-001-001-generate-the-product-catalogue.md`
**Requirements covered:** BR-GC-001
**Tests:** _none_
