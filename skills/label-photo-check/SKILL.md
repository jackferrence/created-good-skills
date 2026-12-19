---
name: label-photo-check
description: Read an ingredient list from a photo or pasted text, with no barcode needed, and check it against the user's avoid list and for processing markers, using the Created Good API. Use when someone shares a photo of a label, a menu card or a pasted ingredient list and asks what is in it, whether it has something they avoid, or how processed it is.
---

# Label photo check

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. If a barcode is visible, read it and use `/screen?avoid=<list>&upc=<barcode>` or `/audit?upc=<barcode>` instead: the published record beats a photo.
2. Otherwise transcribe the ingredient list exactly as printed, including the "contains" and "may contain" lines. Show the user your transcription and say which words you could not read. Do not guess unreadable words.
3. Get the user's avoid list. `/screen` needs at least one term. If they only ask what is in it or how processed it is, check the major allergen groups (`milk,egg,fish,crustacean-shellfish,tree-nuts,peanut,wheat,soy,sesame`) and say that is what you checked.
4. Call `/screen?avoid=<list>&ingredients=<transcribed text>` (URL-encode it; up to 5,000 characters).
5. Report each term: listed (with the ingredient it sits in and its position), only in a may-contain statement, or not found.
6. Report `processing.level` and each marker as `term`: `why`.
7. Show the parsed `ingredients_list` if the user wants the ingredients in order.

## Rules

- Your transcription can be wrong. Say the result is only as good as the photo, and ask the user to check against the package.
- `not_found` is not proof of absence. Never clear a food for an allergy.
- The processing level is derived from the text by fixed rules, not a NOVA classification or health rating.
- Do not estimate nutrition from the photo of an ingredient list. If they want nutrition, ask for the barcode or the nutrition panel.

## Example

    curl -G -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/screen" \
      --data-urlencode "avoid=sesame,carrageenan" \
      --data-urlencode "ingredients=Water, cane sugar, carrageenan, natural flavor. Contains: milk."
