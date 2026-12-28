---
name: deadline-check
description: Check a packaged food, supplement or over-the-counter drug label against dated US additive rules, federal and state, using the Created Good API. Use when someone asks which additive deadlines, food dye laws or January 2027 rules name something in an ingredient list, a formula or a barcode's label.
---

# 2027 Deadline Check

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use its tools instead: `check_deadlines` does steps 2 and 3.

## Steps

1. Get the ingredient text exactly as written, or a barcode. Ask whether it is a food, a supplement or a drug you swallow if that is unclear: the dates differ.
2. Barcode: `GET /deadlines?upc=<barcode>`. Ingredient text: `POST /deadlines` with `Content-Type: application/json` and `{"ingredients": "<text>", "product_type": "food"}`. `product_type` is `food`, `supplement` or `otc_drug`. Never put ingredient text in the web address.
3. Several products: `{"items": [{"upc": "..."}, {"ingredients": "..."}]}`, up to 10. That needs the Builder plan; a free key checks one per call.
4. Report `timeline` in this order: `already_in_effect`, `next_30_days`, `later`, `pending_not_law`. For each entry give the date, title, matched text and position, legal status with any court order, the source link and `last_checked`.
5. Report `possible` separately, with each `why`. It is not a match. A dated entry can also carry `also_possible`: report that the same way. Suggest asking the supplier which ingredient it is.
6. If `label_age.warning` is set, say it before the results.

## Rules

- Say an ingredient "is listed in" a law. Never say a product is banned, illegal or non-compliant.
- Pending bills are not law. Say so each time you list one.
- When nothing matches, say "nothing listed matches as of" the `as_of` date. That is not proof an ingredient is absent, and we do not track every rule.
- Say once that this is informational, not legal advice.
- Created Good does not store or log the ingredient text. Your own chat history is separate.
