# caisse.tn for Claude

Connect Claude to a caisse.tn store you own or co-own. Ask in your own language, including Tunisian Arabic. For example, ask Claude to find the missing sizes on a shelf, add cheese as an optional extra or estimate the cost of a batch of pastries.

## Connect

Add Caisse TN in Claude, open **Connectors**, then connect your account. Confirm your linked Google or Apple account or use your passkey. Review the permissions before approving. **Stores and sales** is required. You can deselect other groups or reconnect to change access later. Each request is checked against your permissions, selected store and available features.

## What you can do

- **Products and prices.** Search your store and the shared catalog. Import the exact size or flavor with its photo and barcode when available. Choose selling prices, group variants, edit extras for items sold by the piece and archive products. A photo or supported shelf video can help draft the list. Only product photos can be sent to the photo tool.
- **Ingredients and recipes.** Find or add materials, set a confirmed measure per piece, calculate recipe costs and margins, review suggested corrections and track ingredient movements. Record finished batches and waste once.
- **Expenses, suppliers and stock.** Match invoice lines, review drafts, record paid purchases, check stock and movements, or confirm a count or loss. Invoice originals stay out of the connector. The owner can attach them in the dashboard.
- **Sales, promotions and loyalty.** Compare periods, products and variants. Check receipt lines, purchase patterns and gross profit where costs are available. Preview offers, publish through an approval card, pause or resume promotions and set the loyalty rate.
- **Stores and people.** Create a store, edit its contact details, check register status, manage cashier profiles and review customers, purchases and balances.

**Tables are managed on the POS.** Claude can walk you through setting up areas, seating guests and sending orders to the counter. It cannot see live tables or change their state. The main register handles checkout. PINs, register pairing, co-owners, payments, refunds, credit settlement, payroll and billing stay outside the assistant.

## What the plugin sends

The [guide](skills/caisse-tn-guide/SKILL.md) contains instructions and local references. The connector calls https://caisse.tn/mcp with the values needed for your request and returns the result to Claude. The package contains no credentials.

caisse.tn uses PostHog to diagnose failures and improve the connector. Basic analytics include the tool, time, duration, outcome, account and store identifiers, Claude app and an identifier grouping related calls. These analytics continue when content recording is off.

**Recording tool contents is off by default on new connections.** Only if you explicitly turn on the PostHog option when connecting can caisse.tn also record the tool inputs, responses and error messages. The connector masks customer, supplier and cashier names, contact details, tax numbers, private notes, photo links and approval secrets in structured records. Product, category and promotion names may be retained. A missing capability report may describe a task in general terms when reporting is available. Disconnect from Claude's connector settings at any time.

## Privacy and support

- [Privacy policy](https://caisse.tn/legal/privacy-policy?lang=en)
- [Guide for AI assistants](https://caisse.tn/en/for-agents)
- Support at contact@caisse.tn
