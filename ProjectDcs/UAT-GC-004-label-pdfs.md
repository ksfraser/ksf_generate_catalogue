# UAT-GC-004 — Label PDFs for sheet and thermal printers

@BABOK Related: UC-GC-004-001, BR-GC-004, BR-GC-021

| | |
|---|---|
| ID | UAT-GC-004 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-004-001-render-label-pdfs.md`

## Test Cases

### UAT-GC-004-001-sheet-pdf-30-per-page

**Given** label data,
**When** the 30/page layout is chosen,
**Then** a PDF renders 3of9 barcodes in the expected grid.

### UAT-GC-004-002-configurable-layout

**Given** a different labels-per-page setting,
**When** the PDF is rendered,
**Then** sizing and spacing follow the setting.

### UAT-GC-004-003-thermal-target

**Given** the thermal printer option,
**When** the PDF is produced,
**Then** the page size matches the roll media for direct printing.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-004-001-render-label-pdfs.md`
**Requirements covered:** BR-GC-004, BR-GC-021
**Tests:** _none_
