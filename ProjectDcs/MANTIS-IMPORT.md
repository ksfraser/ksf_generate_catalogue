# MANTIS-IMPORT — Imported Mantis items for ksf_generate_catalogue

**Repo:** `ksf_generate_catalogue`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 27 total (22 active, 5 resolved historical) — Business Requirement 24, Idea 3

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0000041 — [BReq] Generate Catalogue
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000041 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=41
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Code mostly exists in various places.
> 
> Generate a print similar to stock check sheets by category
> 
> *Include name, retail price
> 
> *Config value to include other price books
> 
> **multi-select to choose which price books
> 
> *Config to include pics
> 
> *Config to include bar code
> 
> Co-ordinate code with stock check sheets.


### Mantis #0002348 — [BReq] Extend Square Export
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: reopened
- **Source:** mantis #0002348 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2348
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Extend Square Export to include extra columns
> 
> 1 - Token (if we know it)
> 
> 2 - Sales Dates (for Woo more so than Square but we are using the same file)
> 
> 3 - Separate out Highland Games inventory from TOTAL inventory
> 
> --This was nullifying items where we hadn't received the vendor order into FA but had counted inventory. So +5 in HG and -5 in HOLD would show 0 available. (See 2828/998)


### Mantis #0002483 — [BReq] Generate Catalogue - Labels for multiple PO/Deliveries
- **Type:** Business Requirement (BR)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0002483 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2483
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> Be able to select multiple Purchase Orders when generating labels.
> 
> We may receive multiple orders in a short time period so want to be able to print the labels for all of them.
> 
> TODO: Be able to also do a range
> 
> *Update the FORM to select the range
> 
> *Update the query to use the correct limit
> 
> ASSUMPTION:
> 
> We are grabbing all sequential deliveries between low and high. We are not filtering by supplier.


### Mantis #0002488 — [BReq] Generate Catalogue - Create PDF of the labels
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002488 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2488
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Right now, we generate a CSV file which is then loaded into LibreOffice and MailMerged into doc printing 3of9 labels.
> 
> Can we create the labels right out of FrontAccounting?
> 
> *Can we use the 3of9 font file?
> 
> Can we change the number of labels on a page (therefore the sizing/spacing...)
> 
> *Lets start with the 30/page return address labels we've been using


### Mantis #0002573 — [BReq] Generate Catalogue - WooCommerce
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002573 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2573
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Generate Catalogue currently creates an export file.
> 
> However, WOO has some features we could use further.


### Mantis #0002818 — [BReq] Extend Square Export - Token
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002818 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2818
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Extend Square Export to include extra columns - Token
> 
> Square uses the Token as the Primary Key for identifying products that you are updating.
> 
> We've come upon an error: Invalid token in cell A6434. To create a new item variation, leave the token value blank.


### Mantis #0002823 — [BReq] Extend Square Export - Token - Import
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002823 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2823
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Extend Square Export to include extra columns - Token
> 
> Square uses the Token as the Primary Key for identifying products that you are updating.
> 
> Have a way to import a Square Catalogue file. Import any missing items/tokens into the Token field.
> 
> *Upload form to select file
> 
> *Form processessor to take uploaded file and insert missing tokens
> 
> *Results screen telling us how many tokens inserted, how many tokens are different, how many tokens the same, how many tokens we have but Square doesn't.
> 
> **Prompt to update different/missing?
> 
> ***Prompt to delete tokens Square didn't mention
> 
> ***Prompt to update tokens that are different.


### Mantis #0002828 — [BReq] Extend Square Export - Token - delete
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002828 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2828
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Extend Square Export to include extra columns - Token
> 
> Square uses the Token as the Primary Key for identifying products that you are updating.
> 
> Have a method to manually delete a token
> 
> *UI to select the token - Select by Stock ID
> 
> **We have the stock_id and token in the error CSV
> 
> **It is possible that the table has multiple tokens for the same stock_id. Show a list of results, with a check box to select the ones to delete?


### Mantis #0002833 — [BReq] Extend Square Export - Sales Dates and Prices
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002833 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2833
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Extend Square Export to include extra columns
> 
> 2 - Sales Dates (for Woo more so than Square but we are using the same file)
> 
> *Have a config variable for which pricebook to use as the sale price.


### Mantis #0002838 — [BReq] Extend Square Export - SEO values
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002838 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2838
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> We added SEO columns from a previous Square update.
> 
> Now we get errors:
> 
> An item and its variations must have the same SEO page description. Update the SEO page description for the following rows:


### Mantis #0002843 — [BReq] Extend Square Export - Non Unique Product Titles
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002843 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2843
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Square treats identical product titles as variations. It expects certain other fields to be identical (Title, SEO title, SEO description, description).
> 
> Have a report indicate duplicate titles when generating the file.


### Mantis #0002973 — [BReq] Generate Catalogue - Last Delivery we created a label for
- **Type:** Business Requirement (BR)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0002973 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2973
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> Lastoid was being set to delivery_no (the first selected) rather than last_delivery_no


### Mantis #0002978 — [BReq] Generate Catalogue - Labels for Delivery - Price set to 0
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002978 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2978
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> The price is being set to 0 for all products.


### Mantis #0002983 — [BReq] Generate Catalogue - WooCommerce - Sync to Square - Inventory Count
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002983 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2983
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> When Sync to Square is set, Woocommerce grabs the inventory count out of Square.


### Mantis #0002993 — [BReq] Square Export - Variations
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0002993 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2993
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Square import is creating variations.
> 
> *Multiple variations with the same price
> 
> *Multiple variations with old and new prices.
> 
> **Is this a missing token and therefore not updating?
> 
> We should be able to create attribute based variations (like Woo variable products) but we don't (yet) have a mechanism in FA to indicate parent item and variations. (Table/admin coming).


### Mantis #0002998 — [BReq] Generate Catalogue - WooCommerce - Price Updates (Limited columns)
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002998 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2998
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> We should be able to import a file that has only the SKU and the Price columns.


### Mantis #0003003 — [BReq] Generate Catalogue - WooCommerce - Allow Backorders
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003003 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3003
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> ALLOW BACK ORDERS - Items that we don't have in stock and don't regularly carry should be set to either NO or ALLOW BUT NOTIFY. Need to decide on what criteria.
> 
>  Some items are discontinued. Right now I use a ~ as the first character of the item description. Can we trap this?
> 
> *Once inventory is set to 0 can we set Inactive? (This would be a FA trigger rather than this module).
> 
> *Can we then set to Draft/private in Woo?


### Mantis #0003008 — [BReq] Generate Catalogue - WooCommerce - Pricing
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003008 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3008
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> PRICING - Call for Price - How do we get this set? Currently I have a few items that are priced 999999. What do these plugins look for?
> 
> PRICING - if a supplier price hasn't been updated in a long time (say more than a year) can we flag it? Set to Call for Price?
> 
> *We should probably have a report that shows last update date, another to flag prices to be verified.


### Mantis #0003013 — [BReq] Generate Catalogue - WooCommerce - Variations
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003013 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3013
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> WooCommerce has a Variable Product that is the same product but with different attributes (i.e. color, size, etc).
> 
> We need a way within FA to indicate the master product + the variations.
> 
> *By process I build skus as MMM-A1-A2
> 
> *I have started creating the master product as sku MMM and then adding the variations.


### Mantis #0003128 — [BReq] Generate Catalogue - WooCommerce - Variations - Royal Order of Adjectives
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003128 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3128
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> English has an order that adjectives go in for proper grammer, known as the Royal Order of Adjectives.
> 
> https://www.grammarly.com/blog/parts-of-speech/adjective-order/
> 
> Determiner (This isn’t a type of adjective, however, determiners—including articles, possessives, and demonstratives—are considered in the Royal Order of Adjectives. They must always come before adjectives and the nouns they modify.)
> 
> *The, your, our, these
> 
> Quantity
> 
> *One, seven, many, few.
> 
> Opinion
> 
> *Delicious, heroic, misunderstood, valuable. 
> 
> **Sometimes, this category is divided into two categories: general and specific opinion, with general opinion coming before specific opinion. For example, you might describe a specific tablet as a popular, perfect choice for digital illustrators. The general opinion here is that it’s popular, an opinion held by many (and easily verified). The more specific opinion is that it’s perfect for digital illustrators—it’s your personal opinion, but it might not be as widely held as the opinion that it’s popular. 
> 
> *Size
> 
> Huge, tiny, medium-sized, small.
> 
> *Age
> 
> New, old, decades-old, second-newest
> 
> *Shape
> 
> Square, round, triangular, geometric
> 
> *Color
> 
> Blue, gray, yellow, red
> 
> *Origin/material
> 
> American, wooden, velvet, African
> 
> *Qualifier
> 
> Hound dog, denim skirt, pickup truck, vampire bat


### Mantis #0003218 — [BReq] Generate Catalogue - Create PDF of the labels - Thermal Printer
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0003218 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3218
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Right now, we generate a CSV file which is then loaded into the software for the thermal printer to print.
> 
> Does the thermal printer act as a normal printer? Can we just print to the printer?
> 
> If so, can we use the report module to generate appropriate labels for products?


### Mantis #0003223 — [BReq] Generate Catalogue - Generate CSV
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003223 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3223
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Create a CSV with data for use in other programs


### Mantis #0003228 — [BReq] Generate Catalogue - Generate CSV - Generate for 1 SKU
- **Type:** Business Requirement (BR)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0003228 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3228
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> In order to print labels on demand, in real time, we need to either "print" the pdf to the label printer, or we need to generate the CSV with the data for the label printer software.
> 
> As the label software is available for cell phone and desktop, having a button in various places (e.g. inventory - item screen) to generate the file so we can then load and print would help.
> 
> Code already exists to generate the file for multiple skus via a Delivery. Adjust to take 1 sku.


### Mantis #0003233 — [BReq] Generate Catalogue - Generate CSV - Generate for ITEM
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003233 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3233
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> In order to print labels on demand, in real time, we need to either "print" the pdf to the label printer, or we need to generate the CSV with the data for the label printer software.
> 
> As the label software is available for cell phone and desktop, having a button in various places (e.g. inventory - item screen) to generate the file so we can then load and print would help.
> 
> From the ITEMS screen, have a button to create the sku file



## Ideas / Proposals

### Mantis #0000052 — Stock Check sheets - print barcodes
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000052 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=52
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Alter the stock check sheets to (optionally) include bar codes
> 
> Alter the report selection screen to print on separate pages each category.
> 
> *Allow selection of which categories to print/exclude
> 
> co-ordinate code with generate catalogue


### Mantis #0000998 — Generate Catalogue is making up inventory levels
- **Type:** Idea (IDEA)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0000998 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=998
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> Not sure where it's getting its data but the inventory count is wrong. If so, can we trust any of the data?


### Mantis #0002323 — Generate Catalogue - Labels for PO not limited to specified PO
- **Type:** Idea (IDEA)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0002323 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2323
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> When generating the labels for a specific PO, getting a large listing of items.
> 
> Fortunately the Items I was looking for was at the end of the file, so the list was in PO order, but it didn't have the limit.
> 
> TODO: Be able to also do a range
> 
> *Update the FORM to select the range
> 
> *Update the query to use the correct limit

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000041](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=41) | BR | [`BR-GC-001-generate-catalogue.md`](BR-GC-001-generate-catalogue.md) |
| [#0000052](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=52) | UC | [`UC-GC-025-stock-check-sheets-print-barcodes.md`](UC-GC-025-stock-check-sheets-print-barcodes.md) |
| [#0002348](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2348) | BR | [`BR-GC-002-extend-square-export.md`](BR-GC-002-extend-square-export.md) |
| [#0002483](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2483) | BR | [`BR-GC-003-generate-catalogue-labels-for-multiple-po-deliveries.md`](BR-GC-003-generate-catalogue-labels-for-multiple-po-deliveries.md) |
| [#0002488](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2488) | BR | [`BR-GC-004-generate-catalogue-create-pdf-of-the-labels.md`](BR-GC-004-generate-catalogue-create-pdf-of-the-labels.md) |
| [#0002573](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2573) | BR | [`BR-GC-005-generate-catalogue-woocommerce.md`](BR-GC-005-generate-catalogue-woocommerce.md) |
| [#0002818](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2818) | BR | [`BR-GC-006-extend-square-export-token.md`](BR-GC-006-extend-square-export-token.md) |
| [#0002823](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2823) | BR | [`BR-GC-007-extend-square-export-token-import.md`](BR-GC-007-extend-square-export-token-import.md) |
| [#0002828](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2828) | BR | [`BR-GC-008-extend-square-export-token-delete.md`](BR-GC-008-extend-square-export-token-delete.md) |
| [#0002833](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2833) | BR | [`BR-GC-009-extend-square-export-sales-dates-and-prices.md`](BR-GC-009-extend-square-export-sales-dates-and-prices.md) |
| [#0002838](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2838) | BR | [`BR-GC-010-extend-square-export-seo-values.md`](BR-GC-010-extend-square-export-seo-values.md) |
| [#0002843](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2843) | BR | [`BR-GC-011-extend-square-export-non-unique-product-titles.md`](BR-GC-011-extend-square-export-non-unique-product-titles.md) |
| [#0002973](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2973) | BR | [`BR-GC-012-generate-catalogue-last-delivery-we-created-a-label-for.md`](BR-GC-012-generate-catalogue-last-delivery-we-created-a-label-for.md) |
| [#0002978](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2978) | BR | [`BR-GC-013-generate-catalogue-labels-for-delivery-price-set-to-0.md`](BR-GC-013-generate-catalogue-labels-for-delivery-price-set-to-0.md) |
| [#0002983](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2983) | BR | [`BR-GC-014-generate-catalogue-woocommerce-sync-to-square-inventory-coun.md`](BR-GC-014-generate-catalogue-woocommerce-sync-to-square-inventory-coun.md) |
| [#0002993](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2993) | BR | [`BR-GC-015-square-export-variations.md`](BR-GC-015-square-export-variations.md) |
| [#0002998](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2998) | BR | [`BR-GC-016-generate-catalogue-woocommerce-price-updates-limited-columns.md`](BR-GC-016-generate-catalogue-woocommerce-price-updates-limited-columns.md) |
| [#0003003](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3003) | BR | [`BR-GC-017-generate-catalogue-woocommerce-allow-backorders.md`](BR-GC-017-generate-catalogue-woocommerce-allow-backorders.md) |
| [#0003008](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3008) | BR | [`BR-GC-018-generate-catalogue-woocommerce-pricing.md`](BR-GC-018-generate-catalogue-woocommerce-pricing.md) |
| [#0003013](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3013) | BR | [`BR-GC-019-generate-catalogue-woocommerce-variations.md`](BR-GC-019-generate-catalogue-woocommerce-variations.md) |
| [#0003128](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3128) | BR | [`BR-GC-020-generate-catalogue-woocommerce-variations-royal-order-of-adj.md`](BR-GC-020-generate-catalogue-woocommerce-variations-royal-order-of-adj.md) |
| [#0003218](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3218) | BR | [`BR-GC-021-generate-catalogue-create-pdf-of-the-labels-thermal-printer.md`](BR-GC-021-generate-catalogue-create-pdf-of-the-labels-thermal-printer.md) |
| [#0003223](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3223) | BR | [`BR-GC-022-generate-catalogue-generate-csv.md`](BR-GC-022-generate-catalogue-generate-csv.md) |
| [#0003228](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3228) | BR | [`BR-GC-023-generate-catalogue-generate-csv-generate-for-1-sku.md`](BR-GC-023-generate-catalogue-generate-csv-generate-for-1-sku.md) |
| [#0003233](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3233) | BR | [`BR-GC-024-generate-catalogue-generate-csv-generate-for-item.md`](BR-GC-024-generate-catalogue-generate-csv-generate-for-item.md) |
