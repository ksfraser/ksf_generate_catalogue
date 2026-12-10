# UAT-GC-022 — On-demand label CSV

@BABOK Related: UC-GC-022-001, BR-GC-022, BR-GC-023, BR-GC-024

| | |
|---|---|
| ID | UAT-GC-022 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-022-001-generate-csv-for-one-sku-or-item.md`

## Test Cases

### UAT-GC-022-001-single-sku-file

**Given** one SKU,
**When** generate-file is triggered,
**Then** a CSV is produced for that SKU only.

### UAT-GC-022-002-items-screen-button

**Given** the Items screen for a product,
**When** the button is pressed,
**Then** the label CSV downloads without entering a delivery.

### UAT-GC-022-003-unknown-item

**Given** a non-existent item,
**When** generate-file is triggered,
**Then** an error is shown and no file is written.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-022-001-generate-csv-for-one-sku-or-item.md`
**Requirements covered:** BR-GC-022, BR-GC-023, BR-GC-024
**Tests:** _none_
