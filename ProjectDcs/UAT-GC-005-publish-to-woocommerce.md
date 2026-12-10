# UAT-GC-005 — WooCommerce publishing and sync

@BABOK Related: UC-GC-005-001, BR-GC-005, BR-GC-014, BR-GC-016, BR-GC-017, BR-GC-018, BR-GC-019, BR-GC-020

| | |
|---|---|
| ID | UAT-GC-005 |
| Status | Draft — not executed |
| Module | ksf_generate_catalogue |
| Environment | FA 2.4.19 + ksf_generate_catalogue, MySQL |

## Use Cases

- `ksf_generate_catalogue/ProjectDcs/UC-GC-005-001-publish-catalogue-to-woocommerce.md`

## Test Cases

### UAT-GC-005-001-inventory-sync-from-square

**Given** Sync-to-Square enabled,
**When** the export runs,
**Then** Woo obtains the inventory count from Square.

### UAT-GC-005-002-price-only-import

**Given** a file with only SKU and Price,
**When** it is imported,
**Then** prices update without requiring other columns.

### UAT-GC-005-003-backorder-policy

**Given** a zero-stock discontinued item whose description starts with `~`,
**When** the export runs,
**Then** backorders are NO or ALLOW BUT NOTIFY and the item can be set inactive/draft.

### UAT-GC-005-004-pricing-flags

**Given** a price of 999999 and another supplier price older than a year,
**When** the export runs,
**Then** the first is Call for Price and the second appears on the price-verification report.

### UAT-GC-005-005-variations-adjective-order

**Given** a master SKU with colour/size variations,
**When** variation names are generated,
**Then** adjectives follow the Royal Order of Adjectives and link to the master.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/UC-GC-005-001-publish-catalogue-to-woocommerce.md`
**Requirements covered:** BR-GC-005, BR-GC-014, BR-GC-016, BR-GC-017, BR-GC-018, BR-GC-019, BR-GC-020
**Tests:** _none_
