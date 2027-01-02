# Ingredients, recipes and production

Start with `get_materials_availability` for the selected store. Check the permissions each task needs. Purchases also need expenses and stock access. Finished production also needs catalog and stock access. Respect feature and plan limits. Report unavailable prices, margins and balances as unknown. Use store-local timestamps with an offset. Monetary fields ending in `Minor` use thousandths of store currency.

## Materials and physical stock

1. Use `list_materials` to search shop ingredients, packaging and shared references. Follow both lists' pagination. Reuse the shop's local material ID and saved stock unit.
2. With approval, `create_material` adds a shared reference or creates a shop material and submits its name, category and unit for central review. Avoid private details. This creates neither a sellable product nor a stock balance.
3. Convert kg to grams and liters to milliliters by multiplying by 1,000. Never convert weight to volume. Use `set_material_piece_measure` only for an owner-confirmed fixed amount per piece. Never guess variable weights. For alternate units, copy the exact saved measure and send the original quantity once.
4. Use `get_material` for observations, movements, actual versus expected use and suggestions. With the current revision, `record_material_observation` can set an absolute physical count, record non-purchase inputs or outputs, record known material loss or end tracking. Never repeat a purchased input.

## Ingredient purchases

Check `list_material_purchases` and `get_material_purchase` before recording or correcting an invoice. Confirm payment and physical receipt. Use `create_material_purchase` once for up to 100 lines. For two sleeves of 50 cups, quantity is 100 and pack size is 50. Use full line totals. Their sum must equal the amount paid. Keep unconfirmed details in chat.

A purchase already affects expenses, stock and costs. For `update_material_purchase` confirm all lines, receipt time, total and latest revision. Explain effects on costs, stock estimates and margins. `void_material_purchase` requires explicit approval and cannot be undone.

## Recipes and suggested corrections

Use `list_recipe_products` to identify the exact variant and `get_recipe` for its current version. Use `preview_recipe` to show portions, missing prices, cost and margin. Scaling with `targetQuantity` is a preview. Confirm the full batch yield, output unit, every ingredient and fixed packaging before `save_recipe`. Use revision zero for a new recipe. Choose `ORDER` for made-to-order food, `BATCH` for items made ahead or `DISABLED` to retire the recipe. Saving a recipe does not record production.

A usage gap cannot establish theft or its cause. For a current suggestion from `get_material`, use `prepare_recipe_correction` with unchanged evidence and recipe revision. Only the owner can approve the expiring card. The card alone calls `apply_recipe_correction`. For a changed quantity prepare another card. Never bypass approval with `save_recipe`. Use `dismiss_recipe_correction` only when the owner confirms dismissal.

## Finished batches and waste

Use `get_production_summary` for today's output, sales, waste, balance and estimated waste cost. Confirm the actual time and quantities. `record_production` adds finished goods once. `record_waste` subtracts only discarded finished items. Keep carryover. Never repeat these as a sale, delivery, expense, stock loss or ingredient movement. `undo_production_entry` requires confirmation and the exact unchanged entry made by this owner within 12 seconds.
