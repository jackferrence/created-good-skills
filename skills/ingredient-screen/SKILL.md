---
name: ingredient-screen
description: Check products against a list of ingredients the user wants to find or avoid, using the Created Good API. Use for requests like "which of these contain palm oil" or "find granola without honey".
---

# Ingredient screen

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`.

## Steps

1. Get the user's list. Ask which spellings count. Palm oil can also appear as "palm kernel oil" or "palm olein".
2. To find products that contain a term: `/products?ingredient=<term>&category=<category>`. Get exact category names from `/categories`.
3. For allergen groups and common additives, use identity ids: `/products?category=<category>&without=milk,peanut` excludes products whose ingredient text or may-contain statement names them, and `contains=sesame` keeps only products that list it. Get ids from `/identities` (add `?kind=allergen` or `?kind=additive`). For any other term, fetch the category and filter the results yourself.
4. For each product, quote the part of the ingredient text that matched. With identity filters, `ingredient_flags` gives the matched `term`.

## Rules

- Matching is plain text. "nut" also matches "coconut" and "nutmeg", so check each hit.
- Say "not listed on this record", never "free from". Labels change, and terms like "natural flavors" hide detail.
- Never use this to clear a product for someone with an allergy. Say that plainly if allergies come up.
- If `total_capped` is true there are more than 10,000 matches. Narrow the search.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/products?category=Cereal&ingredient=honey&limit=5"
