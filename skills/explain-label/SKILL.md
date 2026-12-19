---
name: explain-label
description: Explain in plain words why a packaged food is flagged (processing level, additives and E numbers, allergens, recalls, state laws, label changes) and how it compares with its category, using the Created Good API. Use when someone asks "why is this ultra-processed", "what is this additive", "is anything off about this product" or "how does this compare to similar products".
---

# Explain a label

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `search_products` takes the same filters (nutrient limits go in its `min` and `max` objects) and `get_product` takes a `upc` or `id`. `screen_products` does `/screen` (avoid, upcs or ingredients) and `product_audit` does `/audit`.

## Steps

1. Get a barcode. With only a name, call `/products?q=<name>&limit=5` and ask which one.
2. Call `/audit?upc=<barcode>`. It is one request and has every section.
3. Start with the `attention` list, in plain words.
4. Processing: say the level, then each marker in `product.processing.markers` as `term`: `why`. When `basis` is `our_rule`, say it is Created Good's own rule; when it is `nova_named`, say the NOVA authors name it. Use `processing.explanation` and cite `processing.source` once.
5. Additives: for each item in `product.ingredient_flags.additives`, give the name, the E number if there is one, and what each regulatory marker means (look it up with `/identities?kind=additive`, which carries the rule and its source).
6. Compare: from `category_context`, say what share of labels in the same USDA category are at each processing level, and what share list fewer additives than this one.
7. Mention recalls, state laws and label history only when their sections have something. Each keeps its own caveat; repeat it.
8. If `product.quality` is not `unflagged`, say nutrition was withheld and why (see `/quality`). Never call it zero.

## Rules

- Describe the label. Do not call a product healthy, unhealthy, clean, safe or dangerous.
- The processing level is derived from the ingredient text by fixed rules. It is not a NOVA classification, a lab result or a health rating. Say so once.
- A missing flag does not prove an ingredient is absent. Quote ingredients as published.
- Show the `published` date and link `product.source`. Labels change: tell the user to check the package.

## Example

    curl -H "Authorization: Bearer $CREATED_GOOD_KEY" "https://ingredients.createdgoodtech.com/api/v1/audit?upc=071018108965"
