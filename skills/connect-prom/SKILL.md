---
name: connect-prom
description: Check that MakeBox for Prom is active and the Prom.ua token works, explain which rights the token has, where to add or replace it, and connector errors.
---

# Connect Prom.ua and check the status

Read [connection and plans](../../references/connection-and-plans.md).

1. Call `get_account_status` at the start of any task. `reported_name` lists the rights groups the token can read.
2. `next_step`:
   - `connector-not-in-plan`: give the account page from the result.
   - `add-api-key` or `replace-api-key`: give the connections page and the path in Prom.ua (Settings → API token management). Ask the seller to say when it is done, then check again.
   - `ready`: continue.
3. `prom-forbidden` from any tool: the token lacks rights for that group; name the group (orders and messages, products and groups, clients, settings).
4. Never ask for the token, passwords or codes in the chat, and never accept one pasted there.
