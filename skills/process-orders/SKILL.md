---
name: process-orders
description: Review new Prom.ua orders, change statuses, write waybill numbers and fiscal receipt links into orders, and ship orders with Nova Poshta when MakeBox for Nova Poshta is connected too.
---

# Process orders

Read the [Prom.ua field guide](../../references/prom-field-guide.md).

1. New orders: `list_orders` with `status: pending` (or a date range). Summarise: number, buyer, items, sum, delivery method and payment.
2. Details: `get_order`. Delivery and payment methods of the shop: `list_delivery_options`, `list_payment_options`.
3. Change status: show the orders and the new status (and the cancellation reason and text when cancelling), then `set_order_status` with `confirm: true`. Report `processed_ids` and any `warning_message`.
4. Waybill number from another service: `save_waybill_number` with `confirm: true`, then `get_order` to read it back.
5. Fiscal receipt link: `attach_receipt` with `confirm: true`.

## Ship with Nova Poshta
If MakeBox for Nova Poshta is connected in the same chat: take the buyer, phone, town and branch from the order, prepare the waybill there and get approval; after the waybill is created, offer `save_waybill_number` with `delivery_type: nova_poshta`.

## Refunds
Refunds are done by the seller in the Prom.ua cabinet; explain where, do not try to refund.
