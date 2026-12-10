# BR-GC-017 — Generate Catalogue - WooCommerce - Allow Backorders

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0003003
Status: Imported (new / open) — needs review
Module: ksf_generate_catalogue

## Business Requirement

Generate Catalogue - WooCommerce - Allow Backorders

## Detail (from Mantis)

ALLOW BACK ORDERS - Items that we don't have in stock and don't regularly carry should be set to either NO or ALLOW BUT NOTIFY. Need to decide on what criteria.



 Some items are discontinued. Right now I use a ~ as the first character of the item description. Can we trap this?

*Once inventory is set to 0 can we set Inactive? (This would be a FA trigger rather than this module).

*Can we then set to Draft/private in Woo?

## Relationships

**Tests:** UAT-GC-005

**Use Cases:** `ksf_generate_catalogue/ProjectDcs/UC-GC-005-001-publish-catalogue-to-woocommerce.md`

**Parent:** `ksf_generate_catalogue/ProjectDcs/BR-GC-005-generate-catalogue-woocommerce.md` ([#0002573](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2573))

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0003003](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3003) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-GC-017-generate-catalogue-woocommerce-allow-backorders.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
