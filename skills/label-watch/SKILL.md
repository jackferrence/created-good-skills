---
name: label-watch
description: Keep a watchlist of barcodes and report when a product's ingredient list or nutrition changes between checks, using the Created Good API. Use when someone wants to track reformulations.
---

# Label watch

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## First check

You do not need saved files to see a past change. For each barcode, call `/label-history?upc=<digits>`. It returns every version of the ingredient statement in USDA releases since December 2019 and, for each change, the ingredients `added` and `removed`, the ingredient identities added and removed, the processing level before and after, and a `confidence` with `reasons`. Report changes with their dates; lead with high-confidence ones and mention the reasons for the rest. To find products that dropped or added an ingredient, use `/label-changes?removed=<identity id>` (or `added=`). With the MCP server, use `label_history` and `find_label_changes`.

## Ongoing checks

1. Keep the barcodes in `watchlist.txt`, one per line.
2. For each barcode call `/products?upc=<digits>` and save the record to `labels/<barcode>.json`.
3. On later runs, compare the new record with the saved one before replacing it.
4. Compare `ingredients` after lowercasing and collapsing spaces, so formatting changes are ignored.
5. If it changed, report ingredients added, removed and moved, with both `published` dates. Then save the new record.

## Rules

- USDA updates its bulk data a few times a year. Checking more than once a week is wasted requests.
- A changed record can be a data correction, not a new recipe. Say "the published label changed".
- If a barcode returns nothing, keep the saved copy and report it as not found.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/products?upc=818290013965"
