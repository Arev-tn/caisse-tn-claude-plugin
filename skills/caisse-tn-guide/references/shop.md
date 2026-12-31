# Sales, people, promotions and loyalty

## Sales and gross profit

Use the shop's currency and time zone. Compare equal periods. Follow pagination and explain partial results or plan limits. Amounts marked as thousandths use 1,000 units per currency unit.

- `get_sales_summary` gives sales totals and completed receipt counts.
- `get_sales_breakdown` compares products, variants, categories, cashiers, payment methods or periods. Distinguish line subtotals, receipt totals and net tenders.
- `list_sales_lines` gives itemized receipt details. Count each receipt total once. Use up to 31 local calendar days per breakdown or line query.
- `get_product_sales_pattern` covers trading hours, weekdays and items bought together over the last 91 days. Avoid conclusions without enough receipts.
- `get_sales_gross_profit` needs sales and expense access. Compare costed and eligible line counts. Disclose missing costs and whether estimated made-to-order recipe costs are included. Null profit means no costed lines.

## Customers and cashiers

Use `search_customers` before `create_customer`. Use `get_customer` only for needed details, account balance or up to 20 recent purchases. `update_customer` edits profile fields or changes active status. Credit limits, payments, settlements, refunds, customer invoices and personal offers belong in the dashboard.

Use `list_employees` before `create_employee`. New cashiers need a PIN set in the dashboard. `update_employee` changes the requested name, phone or active state. Phone numbers and PINs are never returned. `archive_employee` removes a cashier at the next register sync while preserving past sales. Leave payroll in the dashboard.

## Promotions and loyalty

Use `list_offers` and check sales, cost and stock. Use `preview_offer` to show a sample basket, overlaps, targeted products or variants, store-local dates and times, and the cap per receipt. Explain whether the discount applies to every eligible set or once per receipt. A member rule can depend on the local day, prior item purchases or prior spending.

Use `prepare_offer_publish` to display the exact proposal. Only the owner can select **Publish** on the approval card. The card alone calls `publish_offer`. If it expires or terms change, prepare a fresh review. For `pause_offer` or `resume_offer`, confirm the offer and use its latest revision. Changes reach registers after sync.

Read `get_loyalty_program` before `update_loyalty_program`. Confirm the new whole points per dinar from 0 to 10,000. Zero disables automatic earning. Existing points remain unchanged.
