# UAT-GC-003 — Labels for multiple deliveries

@BABOK Related: UC-GC-003-001, BR-GC-003, BR-GC-012, BR-GC-013

| | |
|---|---|
| ID | UAT-GC-003 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-003-001-generate-labels-for-multiple-deliveries.md`

## Test Cases

### UAT-GC-003-001-multi-po-selection

**Given** three received POs,
**When** all three are selected,
**Then** labels are generated for every delivery in the selection.

### UAT-GC-003-002-delivery-range

**Given** a low..high delivery range with a gap,
**When** labels are generated,
**Then** existing deliveries print and the gap is noted, with no supplier filter applied.

### UAT-GC-003-003-price-not-zero

**Given** a delivery whose item has a price,
**When** labels are generated,
**Then** the label price is the item price, never 0.

### UAT-GC-003-004-last-delivery-recorded

**Given** deliveries 10..14 are labelled,
**When** the run completes,
**Then** last_delivery_no is 14, not 10.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-003-001-generate-labels-for-multiple-deliveries.md`
**Requirements covered:** BR-GC-003, BR-GC-012, BR-GC-013
**Tests:** _none_
