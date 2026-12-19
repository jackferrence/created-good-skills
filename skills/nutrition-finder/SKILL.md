---
name: nutrition-finder
description: Find packaged foods that meet nutrition targets, such as high protein and low sugar, using the Created Good API. Use when someone wants products filtered by nutrients or is building a food finder.
---

# Nutrition finder

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. Pick a basis: `basis=100g` for solid food, `basis=100ml` for drinks. Nutrition filters need one.
2. Add limits with `min_` or `max_` and a field name, for example `min_protein_g=20&max_sugars_g=5`.
3. Narrow with `category=` when you can. Get exact names from `/categories`.
4. Page with `limit` and `offset`.

Fields: calories_kcal, protein_g, fat_g, saturated_fat_g, trans_fat_g, cholesterol_mg, sodium_mg, carbohydrate_g, fiber_g, sugars_g, added_sugars_g, vitamin_d_ug, calcium_mg, iron_mg, potassium_mg

## Rules

- People usually think in servings. Convert a per-serving target first: `target * 100 / serving_size`.
- Products with missing or withheld values never match a limit, so results are not the full market.
- Results come back in catalog order, not ranked. Sort them yourself after fetching.
- Show `published` with each result.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/products?category=Cereal&basis=100g&min_protein_g=20&max_sugars_g=10"
