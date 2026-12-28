---
name: label-drops
description: Find packaged foods whose label dropped (or added) an ingredient since a date, such as every product that dropped Red 40 since 2023, using the Created Good API. Use when someone asks which products removed, reformulated away from, or started adding an ingredient or additive.
---

# Products that dropped an ingredient

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `list_identities` for step 1, `find_label_changes` for step 2 and `label_history` (with `since`) for step 4.

Needs the Builder plan or higher (label changes).

## Steps

1. Turn the ingredient into an identity id: call `/identities` (or `/identities?kind=color` for colors) and pick the id, for example `fd-c-red-no-40`. If several fit, ask.
2. Call `/label-changes?removed=<id>&since=<YYYY-MM-DD>&limit=25`. Use `added=` instead for products that started listing it. Leave `confidence` at its default (`high`) unless the user asks for every possible change.
3. Report `total` first, then a short table: brand, product, barcode, date of the change, and what replaced it if `added` shows something (for example "beet juice color").
4. For a product the user picks, call `/label-history?upc=<barcode>&since=<date>` and quote the before and after ingredient statements.
5. Page with `offset` only if the user wants more.

## Rules

- Dates are when USDA made the new record available, not the day the package changed in stores.
- A high-confidence change means the same supplier sent both versions, the name stayed the same and the old text never came back. Say so once.
- Never say a product is "free of" the ingredient: say the newer label no longer lists it, and tell the user to check the package.
- Quote ingredient text as published.
