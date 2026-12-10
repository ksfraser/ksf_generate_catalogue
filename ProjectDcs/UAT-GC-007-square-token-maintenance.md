# UAT-GC-007 — Square token maintenance

@BABOK Related: UC-GC-007-001, BR-GC-006, BR-GC-007, BR-GC-008

| | |
|---|---|
| ID | UAT-GC-007 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-007-001-maintain-square-item-tokens.md`

## Test Cases

### UAT-GC-007-001-import-fills-missing-tokens

**Given** a Square catalogue file missing local tokens,
**When** it is uploaded,
**Then** missing tokens are inserted and a results summary is shown.

### UAT-GC-007-002-results-categories

**Given** a mix of same/different/absent tokens,
**When** the import completes,
**Then** counts are reported per category with update/delete prompts.

### UAT-GC-007-003-manual-delete-by-stock

**Given** a stock id with two tokens,
**When** the user selects one row and deletes,
**Then** only that token is removed.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-007-001-maintain-square-item-tokens.md`
**Requirements covered:** BR-GC-006, BR-GC-007, BR-GC-008
**Tests:** _none_
