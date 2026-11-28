# Connection and plans

- MakeBox for Prom is part of MakeBox for Ukraine: one account and one subscription for the Nova Poshta, Prom, Horoshop and Ukrposhta connectors.
- The seller adds a Prom.ua API token on https://ua.makebox.ai/account/connections. It is checked right away and stored encrypted. The assistant never sees it and must never ask for it in the chat.
- Where the token comes from: Prom.ua seller cabinet → Settings → API token management → Create token (owner or administrator only). The seller chooses the rights per group (orders and messages, products and groups, clients, settings) and an expiry of up to one year.
- `get_account_status` shows whether the token works and which groups it can read. A `prom-forbidden` error means the token lacks rights for that group.
- Plans and active connectors are managed on https://ua.makebox.ai/account; plan options are on https://ua.makebox.ai/pricing.
- Problems that keep happening: sales@makebox.ai.
