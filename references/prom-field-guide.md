# Prom.ua field guide

## Orders
- Statuses read: `pending`, `received`, `delivered`, `canceled`, `draft`, `paid`, `custom-<id>`. Statuses you can set: `received`, `delivered`, `canceled`, `paid` and loan statuses; custom ones by `custom_status_id` from `list_order_statuses`.
- Cancelling needs `cancellation_reason`; `another` also needs `cancellation_text`.
- Prom may change only some orders in a batch: compare `processed_ids` with the request and report the rest with `warning_message`.
- Waybill numbers created outside Prom.ua go into the order with `save_waybill_number` (`nova_poshta`, `ukrposhta` or `meest`).

## Products
- Prom.ua has no create or delete call and no group field in edits: `create_products` and `move_products_to_group` write an import file that MakeBox hosts for 24 hours and start the import (nothing outside the file changes); then `get_import_status`. "Delete" means `status: deleted`.
- `presence` is availability (`available`, `not_available`, `order`); `status` is display (`on_display`, `draft`, `deleted`, `not_on_display`).
- `oldprice` needs `price` and cannot be combined with `discount`. `discount: null` removes a discount; discount dates are `dd.mm.yyyy`.
- An import's `mark_missing` can hide or delete every product missing from the file: always explain that before confirming.

## Paging and dates
- Lists return `next_last_id`; pass it as `last_id` for the next page.
- Dates are UTC; `yyyy-mm-dd` works.

## Buyers
- Results contain buyers' names, phones and addresses: use them only for the seller's request. MakeBox does not store them.
- Prom.ua rules forbid steering buyers off the platform: no requests to order by phone or elsewhere.
- Refunds are done by the seller in the Prom.ua cabinet; the assistant does not refund.
