---
name: label-lookup
description: Look up the ingredient list and nutrition of a packaged food by barcode or name using the Created Good API. Use when someone asks what is in a product, pastes a barcode, or needs real label data in an app.
---

# Label lookup

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. With a barcode, call `/products?upc=<digits>`. Zero padding does not matter.
2. With a name, call `/products?q=<brand or product words>&limit=10`. `q` matches one continuous piece of text, so start with the most distinctive word. If nothing comes back, try fewer words.
3. If several products match, list brand, product and barcode, and ask which one. Do not guess.
4. Report `ingredients` exactly as written, then the nutrition.
5. If the user asks whether there is anything to know about the product (allergens, additives, recalls, state laws, label changes), call `/audit?upc=<digits>` instead. It returns all of it in one request, starting with an `attention` list. Read each section's own note before you summarize it.

## Reading a record

- Nutrition is per 100 g or 100 mL. Check `basis`. To get one serving, multiply by `serving_size / 100`.
- `null` means the value is not available. Never report it as zero.
- If `quality` is not `unflagged`, nutrition was withheld. Say so.
- `published` is the date of the record, not today's label. Always show it and link `source`.
- `ingredient_flags` lists allergen groups, may-contain statements, additives (with E numbers and regulatory markers) and added nutrients matched in the ingredient text. Name the `term` that matched. A missing flag does not prove absence.

## Limits

Ingredient text cannot confirm a product is safe for an allergy. Tell people to check the package.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/products?upc=071018108965"
