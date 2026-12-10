# UAT-GC-002 — Extended Square export columns

@BABOK Related: UC-GC-002-001, BR-GC-002, BR-GC-006, BR-GC-009, BR-GC-010, BR-GC-011, BR-GC-015

| | |
|---|---|
| ID | UAT-GC-002 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-002-001-extend-square-export-columns.md`

## Test Cases

### UAT-GC-002-001-token-and-sales-columns

**Given** items with known tokens and a configured sale price book,
**When** the export runs,
**Then** token and sales-date/sale-price columns are populated.

### UAT-GC-002-002-highland-vs-hold

**Given** +5 Highland Games and -5 HOLD inventory,
**When** the export runs,
**Then** the split columns show 5 and -5 rather than a net 0.

### UAT-GC-002-003-seo-and-duplicate-titles

**Given** two items with the same title,
**When** the export runs,
**Then** SEO columns are filled and the duplicate-title report lists both items.

### UAT-GC-002-004-variation-links

**Given** a master SKU and its variations,
**When** the export runs,
**Then** parent/variation relationships are emitted for Square.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-002-001-extend-square-export-columns.md`
**Requirements covered:** BR-GC-002, BR-GC-006, BR-GC-009, BR-GC-010, BR-GC-011, BR-GC-015
**Tests:** _none_
