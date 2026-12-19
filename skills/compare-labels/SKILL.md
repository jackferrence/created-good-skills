---
name: compare-labels
description: Compare the ingredients and nutrition of two or more packaged foods using the Created Good API. Use when someone asks how products differ, which has less sugar, or wants a comparison table.
---

# Compare labels

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. Fetch each product with `/products?upc=<barcode>` or `/products?q=<name>`.
2. Check that every record has the same `basis`. Do not compare 100 g with 100 mL.
3. Split each `ingredients` string on commas that are outside parentheses and brackets. Drop a leading "INGREDIENTS:".
4. Compare names after lowercasing and trimming. Report three groups: shared, only in A, only in B.
5. Build a table of calories, protein, fat, carbohydrate, sugars and sodium per 100 g or 100 mL.

## Rules

- US labels list ingredients by weight, largest first. Position says something about order, not about amounts.
- Different names can mean the same thing, such as "sea salt" and "salt". Flag likely matches instead of merging them.
- Leave `null` values blank. Do not treat them as zero.
- Show the `published` date for each product. Labels may be years apart.
- Describe differences. Do not call one product healthy or clean.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/products?q=oat+milk&basis=100ml&limit=5"
