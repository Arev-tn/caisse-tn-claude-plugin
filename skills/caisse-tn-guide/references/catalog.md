# Products, supplements and shelf video

## Match each item before saving

Use `search_catalog` for every requested variant. Send up to 25 distinct full labels or barcodes in `queries`. Keep leading zeros. Prefer an exact barcode, then compare brand, flavor, size, pack and selling unit. Never invent a barcode. A failed lookup or partial list cannot establish absence. Narrow incomplete results and check uncertain matches with the owner.

Follow each result's `resolution` when available.

- `existing_variant` — reuse the store's variant. Keep its price, photo, category and stock unless the owner requests a change.
- `catalog_match` or `catalog_variant_match` — import only the requested `default_catalog` variant through `add_catalog_item`. Send its `sourceProductId`, `sourceVariantId` and the owner's confirmed selling price as a decimal string. For an existing store product include the matching `targetProductId` and `expectedUpdatedAt`. Use the returned local ID thereafter. A store's 100 g butter can gain the 200 g format without changing the 100 g price.
- `ambiguous` — show the distinguishing formats or thumbnails and ask which one. A similar name alone is insufficient.
- `new_variant` or `new_product` — only after both catalogs have been checked, use `add_product_variants` under an existing product or `create_product` for a new one. Group different flavors, sizes and packs of one item together. Use `list_catalog_categories` to reuse an existing category or [preset](category-presets.md). A custom category needs an explicit choice.

A whole 250 g bag is one `PIECE` at the bag price. Use `GRAMS` or `MILLILITERS` only for goods weighed or poured at sale, priced per kilogram or liter. Set the sale quantity value to 1.

## Supplements and optional extras

A size or flavor is a variant. An optional extra such as cheese is a supplement on one `PIECE` variant. Confirm the base price separately. Each `addOns` entry has a unique name and a nonnegative extra price in major currency units, up to three decimals. Use 0 for free options. Limit each menu to 50 options.

For new variants include the approved menu on each applicable variant. Shared imports never supply a supplement menu. After import, reread the local variant. To edit an existing menu, read its current `addOns`, show the full proposed list with prices and removals, and obtain explicit approval. Use `update_product_variant` with the latest product timestamp, top-level `confirmed=true` and the complete `patch.addOns`. Omission preserves the menu. An empty array clears it. Never clear a menu to work around a unit restriction.

## From photos or video

Inspect shelf video only if the host supports it. Otherwise request clear stills. Merge repeated sightings across frames. A shelf view is a draft, never a stock count. Show matches and ask only for unresolved details and selling prices. Prefer verified catalog images. Never generate branded packaging. Clearly identify and show generated previews before use.

If photo transfer is available, prepare a single item with its background removed as transparent PNG or WebP. `stage_product_photo` accepts JPEG, PNG or WebP up to 10 MB. A shared sheet can use up to 30 crop boxes, one per item. Check the crops, attach the corresponding asset IDs, and use at most two newly staged photos per product operation. Never send raw video or audio. If photos cannot be prepared or transferred, offer dashboard upload or save without one after approval.

Use `create_products` for up to 25 approved new products per batch. Report created, existing, failed and still-pending formats separately. Look up `pendingVariants` before adding them. Retry only unresolved operations.

## Later changes

Use `update_product` for product details, category or default variant. Use `update_product_variant` for a specific price, barcode, photo or unit. A unit change requires quantity 1 and no tracking, stock or sales history. Preview old and new prices before `update_prices`, which saves up to 100 variants together or none. `archive_product` takes the whole item off sale and keeps history. Direct individual variant removal or permanent deletion requests to Products in the dashboard.
