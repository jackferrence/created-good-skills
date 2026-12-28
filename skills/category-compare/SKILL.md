---
name: category-compare
description: Compare one packaged food with its USDA category on processing level and additive count, using the Created Good API. Use when someone asks how a product compares with similar products, whether it has more additives than usual, or why it reads as ultra-processed.
---

# Compare a product with its category

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `explain_processing` does step 2 and `search_products` does step 1.

## Steps

1. Get a barcode. With only a name, call `/products?q=<brand>&limit=5` and ask which one (search the brand alone, then pick).
2. Call `/processing?upc=<barcode>`.
3. Say the processing level, then each marker as `term`: `why`, with its source (NOVA, Monteiro et al. 2019, or "Created Good rule").
4. From `category_context`: say how many labels are in the category and what share are minimally processed, processed and ultra-processed. Then where this product's additive count sits: `additives.this_product` against `additives.category_median`, and `pct_with_fewer` / `pct_with_more`.
5. List the additives found, with E numbers where given.

## Rules

- These are counts of labels, not a health rating, quality score or ranking. Fewer additives does not mean better. Say this once.
- The processing level is a rules-based reading of the ingredient text, not a lab result or an official NOVA classification.
- Mention the record's `published` date and tell the user to check the package: labels change.
