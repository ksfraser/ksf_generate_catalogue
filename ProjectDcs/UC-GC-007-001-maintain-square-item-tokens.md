# UC-GC-007-001 — Maintain Square item tokens (import and delete)

@BABOK Related: UC-GC-007-001, BR-GC-006, BR-GC-007, BR-GC-008

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
Tokens are Square's primary key for updating items. The module imports a Square
catalogue file to fill in missing tokens and lets users delete bad tokens.

## Actors
- Catalogue administrator

## Preconditions
- A Square catalogue export file is available.

## Main flow
1. Upload a Square catalogue file.
2. Map tokens to stock items and insert missing tokens.
3. Show a results screen: inserted, different, same, and tokens held locally but
   absent from Square.
4. Offer prompts to update differences and delete tokens Square did not mention.
5. Provide manual token deletion, searchable by stock id, with multiple tokens
   per stock shown and selectable.

## Alternate flows
- **2a. Ambiguous stock match:** the row is reported, not silently assigned.
- **5a. Multiple tokens:** the user ticks the specific rows to delete.

## Postconditions
- The token table is reconciled with Square and stale tokens are removable.

## Acceptance
- Import results and manual delete per UAT-GC-007.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-006-extend-square-export-token.md`
**Children:** _none_
**Requirements covered:** BR-GC-006, BR-GC-007, BR-GC-008
**Tests:** UAT-GC-007
