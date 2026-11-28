# MakeBox for Prom

Run your Prom.ua shop from Claude: new orders and their statuses, waybill numbers and fiscal receipts, products, prices, stock and discounts, imports and translations, clients, inbox messages and buyer chats. You approve every change.

Also searched as: Prom.ua, Пром, Пром юа, Prom UA marketplace, кабінет продавця Prom.

## Who it is for
For Ukrainian sellers who run a shop on the Prom.ua marketplace and want orders, products and buyer messages handled from one chat.

## What you can ask
Ask in English, Ukrainian or Russian; the assistant answers in your language.

- "Show new Prom.ua orders from today and accept them."  
  «Покажи нові замовлення Prom за сьогодні й прийми їх.»
- "Set the price to 350 UAH and stock to 6 for the white 300 ml mug."  
  «Постав ціну 350 грн і залишок 6 для білої чашки 300 мл.»
- "Create three new products in the Ceramics group from these descriptions."  
  «Створи три нові товари в групі «Кераміка» з цих описів.»
- "Move all vases to the Home decor group."  
  «Перенеси всі вази в групу «Декор для дому».»
- "Draft replies to unread buyer messages; I will approve each one."  
  «Підготуй відповіді на непрочитані повідомлення покупців, я погоджу кожну.»
- "Ship order 70011 with Nova Poshta and save the TTN in the order."  
  «Відправ замовлення 70011 Новою Поштою і запиши ТТН у замовлення.»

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
