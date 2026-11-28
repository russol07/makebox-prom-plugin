---
name: talk-to-buyers
description: Read Prom.ua inbox messages and buyer chats, draft replies for the seller's approval, send them, send an order card to a chat, and look up clients.
---

# Talk to buyers

Read the [Prom.ua field guide](../../references/prom-field-guide.md).

1. Inbox: `list_messages` (`status: unread` first), `get_message`.
2. Chats: `list_chat_rooms`, then `list_chat_messages` with `room_ident`.
3. Draft a short, polite reply in the buyer's language. Do not ask buyers to order by phone or elsewhere, and do not promise what the seller did not confirm.
4. Show the exact text; after approval send with `reply_to_message` (inbox, max 1000 characters) or `send_chat_message` (chat, max 2000), both with `confirm: true`. `send_order_to_chat` sends an order card with a text.
5. Housekeeping after approval: `set_message_status`, `mark_chat_message_read`.
6. Clients: `list_clients` with `search`, `get_client`.
