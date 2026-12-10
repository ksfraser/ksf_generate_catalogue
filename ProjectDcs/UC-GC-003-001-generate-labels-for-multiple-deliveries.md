# UC-GC-003-001 — Generate labels for multiple PO/deliveries

@BABOK Related: UC-GC-003-001, BR-GC-003, BR-GC-012, BR-GC-013

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
A user selects multiple purchase orders, or a low..high delivery range, and
generates labels for every delivery received in that period.

## Actors
- Warehouse / receiving user

## Preconditions
- One or more deliveries have been entered.

## Main flow
1. Select multiple POs or enter a delivery range on the form.
2. The query fetches all sequential deliveries between low and high, without
   filtering by supplier.
3. Labels are generated with the correct price (never forced to 0).
4. The last delivery used is recorded as `last_delivery_no`.

## Alternate flows
- **2a. Gap in range:** missing deliveries are skipped and noted.
- **3a. Zero price detected:** price is resolved from the item, not left at 0.

## Postconditions
- Labels cover exactly the selected deliveries; last-used delivery is accurate.

## Acceptance
- Multi-PO/range selection, price correctness and last-delivery tracking per
  UAT-GC-003.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-003-generate-catalogue-labels-for-multiple-po-deliveries.md`
**Children:** _none_
**Requirements covered:** BR-GC-003, BR-GC-012, BR-GC-013
**Tests:** UAT-GC-003
