---
name: manage-products
description: Find Prom.ua products and groups, create new products, move products to another group, change prices, discounts, availability, stock, display status and texts, import products from a file link, and write uk or ru translations.
---

# Manage products

Read the [Prom.ua field guide](../../references/prom-field-guide.md).

1. Find: `list_products` (optionally `group_id` from `list_groups`), `get_product` by id or `external_id`.
2. Edit: build the list of changes as a table (product, field, old value, new value), get approval, then `edit_products` with `confirm: true` (up to 100 per call; `by: external_id` for the seller's own ids). Report `processed_ids` and `errors`.
3. Create: write the full product (Ukrainian name and description, price, availability, images, group from `list_groups`, characteristics) from facts the user gave, show it, get approval, then `create_products` with `confirm: true`. Poll `get_import_status` with `import_id`, then `get_product` with each `external_id`.
4. Move to another group: show which products move to which group, get approval, then `move_products_to_group`; poll `get_import_status` and read the products back.
5. Hide or remove: `status: not_on_display` or `deleted` through `edit_products`, after approval.
6. Import from the seller's own file: `import_products_from_url` with a public file link; explain what `updated_fields` and `mark_missing` will do before confirming; then poll `get_import_status`.
7. Translations: `get_translation` and `set_translation` (`lang` `uk` or `ru`), the latter after approval.

Never promise more views or sales from text changes.
