# UC-GC-004-001 — Render label PDFs for sheet and thermal printers

@BABOK Related: UC-GC-004-001, BR-GC-004, BR-GC-021

Status: Draft — design only
Module: ksf_generate_catalogue

## Summary
Instead of mailing out a CSV, the module renders 3of9 barcode labels directly as
a PDF for both return-address sheets and thermal label printers.

## Actors
- Warehouse / receiving user

## Preconditions
- Label data is available from the delivery selection.

## Main flow
1. Choose label layout (labels per page, starting with 30/page).
2. Render 3of9 barcode text with the barcode font.
3. Produce a PDF ready for the selected printer (sheet or thermal).
4. Offer the PDF for download/print.

## Alternate flows
- **2a. Unsupported character:** the value is normalised or the label is flagged.
- **3a. Thermal printer:** the PDF page size matches the roll media.

## Postconditions
- Labels print without a manual LibreOffice mail-merge step.

## Acceptance
- PDF layout, barcode rendering and printer targeting per UAT-GC-004 and
  UAT-GC-025.

## Relationships

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-004-generate-catalogue-create-pdf-of-the-labels.md`
**Children:** _none_
**Requirements covered:** BR-GC-004, BR-GC-021
**Tests:** UAT-GC-004
