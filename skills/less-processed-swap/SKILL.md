---
name: less-processed-swap
description: Suggest less processed alternatives to a packaged food in the same category, using the Created Good API. Use when someone asks for a less processed swap, a simpler version or a product without certain additives.
---

# Less processed swap

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use `search_products` with `processing` and `sort` instead.

## Steps

1. Look up the starting product with `/products?upc=<barcode>` or `/products?q=<name>`. Note its `category`, `processing.level` and `processing.markers`.
2. Search the same category, least processed first:
   `/products?category=<category>&sort=least_processed&limit=25`
   Add `&processing=minimally_processed,processed` to leave out ultra-processed products, and `&q=<word>` to stay close to the original, such as `q=yogurt`.
3. Pick three to five candidates that are the same kind of food. Skip ones that are clearly a different product.
4. For each, show brand, product, level, the markers it has, and the markers the original has that it does not.
5. Add calories, sugars and sodium per 100 g or 100 mL when both records share the same `basis`.

## Rules

- The level is derived by Created Good from the ingredient text with fixed rules. It is not a lab result, a NOVA classification or a health rating. Say so once.
- Fewer markers is a description, not a recommendation. Do not say a swap is healthier or safer.
- Do not invent products. Only suggest records the API returned.
- Leave `null` nutrients blank. Do not treat them as zero.
- Show each `published` date and tell the user to check the package and their store.
