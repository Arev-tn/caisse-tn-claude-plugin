# caisse.tn for Claude

caisse.tn is a point-of-sale and back-office service for shops. This plugin connects Claude to a shop owner's caisse.tn account and adds a guide skill, so Claude can run everyday shop work from a conversation: products and prices, stock, sales, expenses and suppliers, cashier profiles, customers, and promotions.

## What the plugin contains

- **The caisse-tn-guide skill.** Instructions for Claude, plus a reference list of caisse.tn's predefined product categories. It runs no code and fetches nothing.
- **The caisse.tn connector.** The remote MCP server at https://caisse.tn/mcp, the same server as the caisse.tn connector in the Claude directory. The plugin holds no credentials.

## What it sends and where

When you connect, you sign in to caisse.tn and choose which permission groups Claude gets. Stores and sales is required; you can untick any other group. Claude then calls only the caisse.tn tools you allowed. Each call sends the values that request needs to caisse.tn, and the result comes back to Claude. The plugin talks to no other service. caisse.tn notes each call in PostHog, its analytics service, to fix errors and improve the connector: the tool, the time, how long it took, whether it worked, your account and store identifiers, the Claude app, and a code that groups the calls of one conversation. What Claude sends and receives is recorded there too, unless you switch that off when you connect. Names, contact details, tax numbers and notes are hidden before they are sent.

The tools cover:

- **Stores:** list and create stores, update a store's name, address and phone, and see which POS machines are online.
- **Sales:** summaries, breakdowns by product, variant or period, receipt lines (with itemized-sales permission), product sales patterns, gross profit where costs are recorded.
- **Catalog:** search the store and the caisse.tn catalogue, add products and variants, stage product photos, change prices, categories, barcodes and units, and archive products.
- **Expenses and suppliers:** list, view, correct and void expenses, save invoice values as a draft, record an expense you confirm was paid, search, add and edit suppliers, and match invoice lines to your products.
- **Stock:** stock levels and movements, record a delivery you confirm arrived, a loss, or a count.
- **Cashiers:** list, create, edit and archive cashier profiles. You set each cashier's PIN in caisse.tn.
- **Customers:** search, view recent purchases and credit balance, add and edit customer profiles.
- **Promotions and loyalty:** list and preview offers, publish an offer you approve in chat, pause and resume offers, and set the loyalty rate.

caisse.tn checks your permissions and store access on every request. Payments, refunds, credit settlement, PINs, register pairing, currency and time zone stay in the caisse.tn dashboard. Invoice originals stay there too: the connector takes structured values only, never files.

## Privacy and support

- Privacy policy: https://caisse.tn/legal/privacy-policy?lang=en
- Guide for AI assistants: https://caisse.tn/en/for-agents
- Disconnect caisse.tn from Claude's connector settings at any time.
- Support: contact@caisse.tn
