# MakeBox for Prom

Run your Prom.ua shop from Claude: new orders and their statuses, waybill numbers and fiscal receipts, products, prices, stock and discounts, imports and translations, clients, inbox messages and buyer chats. You approve every change.

## Install
In Claude Code:

```
/plugin install makebox-prom --marketplace russol07/makebox-prom-plugin
```

On older Claude Code versions:

```
/plugin marketplace add russol07/makebox-prom-plugin
/plugin install makebox-prom@makebox-prom
```

## How it works
1. Sign in at https://ua.makebox.ai with your MakeBox login and choose a plan that includes Prom.
2. On https://ua.makebox.ai/account/connections paste a Prom.ua API token (Settings → API token management) with the rights you want the assistant to use. It is checked right away and stored encrypted; the assistant never sees it.
3. Install this plugin (it adds the connector `https://ua.makebox.ai/mcp/prom`) and sign in when Claude asks.

## What is included
- Agent `makebox-prom-manager`.
- Skills: connect and status, process orders, manage products, talk to buyers.
- Field guide: statuses, products, paging, buyers.

## Works with MakeBox for Nova Poshta
With both connectors in one chat, the assistant can take a new order, create a Nova Poshta waybill after your approval and write its number back into the Prom.ua order.

## Safety
- Every change is shown to you and sent only with your explicit approval. Refunds stay in your Prom.ua cabinet.
- MakeBox does not store your buyers' names, phones or addresses.

## Support
sales@makebox.ai

MakeBox for Prom is a product of MakeBox AI (Cyfra LLC). It is not affiliated with, endorsed or sponsored by Prom.ua.
