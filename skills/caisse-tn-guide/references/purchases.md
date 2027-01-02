# Purchases, suppliers and stock

Send structured invoice values only. Leave originals, file IDs and links out of connector calls. The owner can attach originals in the dashboard. Keep every invoice line and its quantity even when several lines refer to the same item. Verify currency, date, reference and totals. An amount printed on a bill does not establish payment. Fields ending in `Minor` use thousandths of store currency, so 12.500 becomes 12500.

## Pick one route per transaction

- **Raw materials and packaging** — follow [ingredient purchases](ingredients.md). Never also post a generic expense or stock receipt.
- **Goods for resale** — use `match_supplier_items` to check supplier labels and barcodes. Review suggested matches and pack conversions. A shared `catalogSuggestion` needs [catalog review and import](catalog.md) before use. Confirm the selling price separately. Only a local variant ID can go on a purchase.
- **Uncertain bills or resale purchases** — check `list_expense_drafts` and `list_expenses` for duplicates. Use `capture_expense_values` for an approved draft. Drafts stay separate from spending. Use `post_expense_capture` only after confirming the missing details and payment. For stock purchases also confirm physical receipt, quantities and exact variants. Posting already records stock.
- **Fully paid non-stock bill** — use `create_paid_expense` only when complete and explicitly requested. Never charge a payment.

## Suppliers and corrections

Use `search_suppliers` before `create_supplier`. With the supplier's latest revision, `update_supplier` can correct details, archive or restore. Earlier expenses retain their saved supplier details.

Use `get_expense` and its revision before `update_expense` or `void_expense`. Route material purchases to their own tools. A purchase's products cannot be swapped. Quantity corrections adjust stock. Voiding is irreversible and reverses the stock received. If stock has moved, stop and explain the conflict.

## Finished goods

Use `list_stock` to find items, `get_stock` for a specific balance and version, and `list_stock_movements` for history. Report freshness. Untracked balances are unknown.

- `receive_stock` is for a confirmed standalone delivery only.
- `record_stock_loss` takes confirmed loss from a tracked item. Ask for the reason. A negative resulting quantity stops tracking until a count.
- `record_stock_count` replaces the balance with a physical count. Use the current stock version. All selling registers must be online with sales uploaded. If blocked, name the waiting devices and recheck after sync.
