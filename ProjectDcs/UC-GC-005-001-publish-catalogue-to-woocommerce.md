# UC-GC-005-001 — Publish and synchronise the catalogue with WooCommerce

@BABOK Related: UC-GC-005-001, BR-GC-005, BR-GC-014, BR-GC-016, BR-GC-017, BR-GC-018, BR-GC-019, BR-GC-020

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
The catalogue export feeds WooCommerce features: inventory sync from Square,
price-only updates, backorder policy, pricing flags, and variable products with
properly ordered variation names.

## Actors
- Catalogue administrator
- Store manager

## Preconditions
- WooCommerce and (optionally) Square are configured.

## Main flow
1. With Sync-to-Square enabled, take the inventory count from Square.
2. Accept a limited import file containing only SKU and Price for price updates.
3. Set backorder policy: items not stocked -> NO or ALLOW BUT NOTIFY; items whose
   description starts with `~` are treated as discontinued.
4. Flag pricing: `999999` means Call for Price; report supplier prices not
   updated in over a year for verification.
5. Model variable products as a master SKU with attribute variations, and order
   variation adjectives per the Royal Order of Adjectives.

## Alternate flows
- **3a. Zero stock:** optionally set Inactive in FA and Draft/private in Woo.
- **5a. Missing parent link:** the variation is flagged rather than mis-published.

## Postconditions
- Woo and Square agree on stock, price and variation structure.

## Acceptance
- Sync, price-only import, backorder policy, pricing flags and variations per
  UAT-GC-005.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-005-generate-catalogue-woocommerce.md`
**Children:** _none_
**Requirements covered:** BR-GC-005, BR-GC-014, BR-GC-016, BR-GC-017, BR-GC-018, BR-GC-019, BR-GC-020
**Tests:** UAT-GC-005
