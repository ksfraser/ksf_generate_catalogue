# UC-GC-002-001 — Extend the Square export with new columns and variations

@BABOK Related: UC-GC-002-001, BR-GC-002, BR-GC-006, BR-GC-009, BR-GC-010, BR-GC-011, BR-GC-015

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
The Square export grows beyond the base columns: item token, sales dates and
sale price, separated Highland Games vs TOTAL/HOLD inventory, SEO values, a
duplicate-title report, and attribute-based variations.

## Actors
- Catalogue administrator

## Preconditions
- The base Square export exists.

## Main flow
1. Emit the known Square token for each item (blank means a new variation).
2. Emit sales-date columns and the sale price taken from the configured price
   book.
3. Separate Highland Games inventory from TOTAL/HOLD so +HG/-HOLD does not
   show zero availability.
4. Emit SEO page title/description values.
5. Report duplicate titles, since Square treats identical titles as variations.
6. Emit parent/variation relationships for attribute-based variations.

## Alternate flows
- **1a. Invalid token:** the row is flagged with the token error context instead
  of failing the whole export.
- **5a. Duplicate titles found:** the report lists them for correction before
  import.

## Postconditions
- The Square file imports cleanly, with distinct titles and correct inventory.

## Acceptance
- New columns, inventory split, SEO and duplicate reporting per UAT-GC-002.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-002-extend-square-export.md`
**Children:** _none_
**Requirements covered:** BR-GC-002, BR-GC-006, BR-GC-009, BR-GC-010, BR-GC-011, BR-GC-015
**Tests:** UAT-GC-002
