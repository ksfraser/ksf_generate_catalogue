# UAT-GC-025 — Stock check sheets with barcodes

@BABOK Related: UC-GC-025, BR-GC-001, BR-GC-004

| | |
|---|---|
| ID | UAT-GC-025 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-025-stock-check-sheets-print-barcodes.md`

## Test Cases

### UAT-GC-025-001-optional-barcodes

**Given** a stock check sheet,
**When** the barcode option is enabled,
**Then** each item line prints its barcode.

### UAT-GC-025-002-category-page-split

**Given** multiple categories selected,
**When** the sheet prints,
**Then** each category starts on a separate page and categories can be included/excluded.

### UAT-GC-025-003-coordinated-with-catalogue

**Given** the catalogue label code,
**When** the stock-check barcode print runs,
**Then** it uses the same barcode generation as the catalogue labels.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-025-stock-check-sheets-print-barcodes.md`
**Requirements covered:** BR-GC-001, BR-GC-004
**Tests:** _none_
