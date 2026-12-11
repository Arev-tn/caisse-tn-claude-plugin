# caisse.tn for Claude

caisse.tn is a point-of-sale and back-office service for shops. This plugin connects Claude to a shop owner's caisse.tn account and adds a guide skill that helps Claude handle everyday shop tasks: sales questions, stock, business expenses and invoices, store setup, and preparing products.

## What the plugin contains

- **`caisse-tn-guide` skill** (`skills/caisse-tn-guide/SKILL.md`). Instructions for Claude, plus a reference list of caisse.tn's predefined product categories. It runs no scripts and fetches nothing.
- **caisse.tn connector** (`.mcp.json`). The remote MCP server at `https://caisse.tn/mcp`, the same server as the caisse.tn connector in the Claude directory. The plugin holds no credentials.

## What it sends and where

When you connect, you sign in to caisse.tn and approve the permissions it asks for (OAuth). Claude then calls the caisse.tn tools you allowed. Each call sends the store, sales, expense or stock values that request needs to caisse.tn, and the result comes back to Claude. The plugin talks to no other service.

The tools cover:

- **Stores:** list your stores, create a store.
- **Sales:** summaries, breakdowns by product, variant or period, receipt lines (with itemized-sales permission), product sales patterns, gross profit where costs are recorded.
- **Expenses:** list expenses and drafts, save invoice values as a draft, post a draft, record an expense you confirm was paid.
- **Stock:** stock levels and movements, record a delivery you confirm arrived.

caisse.tn checks your permissions and store access on every request. Invoice originals stay in the caisse.tn dashboard: the connector takes structured values only, never files.

## Privacy and support

- Privacy policy: https://caisse.tn/legal/privacy-policy?lang=en
- Guide for AI assistants: https://caisse.tn/en/for-agents
- Disconnect caisse.tn from Claude's connector settings at any time.
- Support: contact@caisse.tn
