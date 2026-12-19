---
name: ingredient-screen
description: Check products against a list of ingredients, allergen groups or additives the user wants to find or avoid, using the Created Good API. Use for requests like "do any of these contain milk or red 40", "which of these has palm oil" or "find granola without honey".
---

# Ingredient screen

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. Get the user's list. Write each item the way they said it: ingredients ("palm oil"), allergen groups ("milk", "sesame"), additives by name or E number ("red 40", "E129").
2. If they named products, get barcodes (from `/products?q=<name>`; ask which one if several match), then call `/screen?avoid=<list>&upc=<up to 10 barcodes>`. If they pasted or photographed an ingredient list instead, call `/screen?avoid=<list>&ingredients=<the text>`.
3. Read `avoid` first: each term says whether it was matched as a known identity (expanded to every synonym we track, so milk also finds whey and casein) or as plain text. For a plain-text term, ask whether other spellings count (palm oil can be "palm kernel oil" or "palm olein") and add them.
4. Report each product by `status`: `listed`, `may_contain` (only in a may-contain or shared-facility statement), `not_found`, `no_ingredient_text` or `not_in_catalog`. For each hit, quote `matched_text`, say where it sat (`item`, `inside`, `position`), and say when it is `minor` (after a "2% or less" phrase).
5. To find products in a whole category instead: `/products?category=<category>&without=milk,peanut` or `contains=sesame`, with identity ids from `/identities`. Then screen the ones the user picks.

## Rules

- Say "not found on this record", never "free from" or "safe". `not_found` is not proof of absence: labels change, and terms like "natural flavors" hide detail.
- Matches can over-flag: soybean oil counts as soy. Say so when it matters.
- Never use this to clear a product for someone with an allergy. Say that plainly if allergies come up, and tell them to read the package.
- Show each product's `published` date.

## Example

    curl -G -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/screen" \
      --data-urlencode "avoid=milk,red 40,carrageenan" --data-urlencode "upc=071018108965,818290011305"
