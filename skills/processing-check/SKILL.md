---
name: processing-check
description: Check how processed a packaged food is from its ingredient list, using the Created Good API. Use when someone asks if a product is ultra-processed, what makes it processed, or to compare processing between products.
---

# Processing check

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its `search_products` and `get_product` tools instead.

## Steps

1. Find each product with `/products?upc=<barcode>` or `/products?q=<name>`. If a name matches several products, show the top few and ask which one.
2. Read `processing.level` and `processing.markers` on each record.
3. Report the level in plain words: minimally processed, processed or ultra-processed.
4. List the markers that set it, as `term (kind)`, for example `natural flavor (flavoring)`.
5. For two or more products, put them in a table: product, level, markers, published date. Say which is less processed and why, naming the markers.

## Rules

- The level is derived by Created Good from the ingredient text with fixed rules (`processing.method`). It is not a lab result, a NOVA classification or a health rating. Say so once.
- `level: null` means the label had no usable ingredient text. Say it is unknown. Do not guess.
- Quote ingredients as published. Do not add ingredients that are not on the label.
- Do not call a product healthy, clean, safe or bad. Describe what is on the label.
- Show the `published` date. Labels change, so tell the user to check the package.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" \
      "https://ingredients.createdgoodtech.com/api/v1/products?q=greek+yogurt&limit=5"
