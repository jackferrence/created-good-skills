---
name: meal-log
description: Log what someone ate against real food labels from the Created Good API, scaled to a stated or estimated portion, and keep running daily totals in a sheet or file they own. Use when the user sends a photo of a food label or barcode, or says what they ate, and wants it logged, totaled or sorted.
---

# Meal log

Base URL: `https://ingredients.createdgoodtech.com/api/v1`
Every request needs `Authorization: Bearer $CREATED_GOOD_KEY`. If the variable is missing, ask the user for their key. Never print it. If the Created Good MCP server is connected, use `get_product` and `search_products` instead.

This skill logs label data from the catalog, scaled to a stated or estimated portion. Portion estimates are approximate and always labeled as estimates. It does not rebuild recipes or host a dashboard.

## 1. Identify

- **Barcode in a photo or message:** read the digits and call `/products?upc=<digits>` (MCP: `get_product`). If you cannot read every digit, ask the user to type it.
- **Label photo without a readable barcode:** read the brand and product name. `q` matches one unbroken piece of text, so search the brand alone (`/products?q=chobani&limit=25`) or a short exact phrase from the label, then pick by product name. Add `ingredient=<word>` to narrow it.
- **Meal photo or plain text:** search the same way for each packaged item you can name. A home-cooked or restaurant dish is not in the catalog; log it as unmatched.
- **Confidence:**
  - *high*: exact barcode match, or one result whose brand and product both match.
  - *medium*: brand matches and the product name is close. Say which record you used.
  - *low*: several plausible results or no brand. Show up to 3 and ask the user to pick before logging.
- **No good match:** log the item as `unmatched` with the user's own words and no nutrition. Never invent nutrition or ingredients.

## 2. Extract

Use only fields the record returns:

- `brand`, `product`, `upc`, `id`, `category`, `published`
- `ingredients`, quoted as published
- nutrients per 100 g or 100 mL (`basis`), for example `calories_kcal`, `protein_g`, `sugars_g`, `added_sugars_g`, `sodium_mg`, `fiber_g`, `saturated_fat_g`
- `processing.level` and `processing.markers`
- any term from the user's avoid list found in `ingredients` (plain text match; say it is a text match, not an allergy check)

## 3. Portion

Every logged amount is either **stated** or **estimated**. Pick the first that applies:

1. **Stated by the user** (grams, mL, or "the whole 150 g cup"): use it.
2. **Label serving** (the user says "one serving", or a household measure that matches `household_serving`): use `serving_size` with `serving_unit_raw` (`GRM` is grams, `MLT` is mL).
3. **Estimated** from the photo or description. You (the host model) make the estimate; the API does not see the photo.
   - Anchor to something real: the package size or `serving_size` on the record, a whole package visible in the photo, or a household measure the user names ("a bowl", "two slices", "a handful").
   - Use the record's `household_serving` and `serving_size` to turn a count into grams when they match (for example, "1 bar = 40 g"). Otherwise use a common household amount and say which.
   - Give a single best estimate and a range, for example "about 170 g (120 to 220 g)". If the photo gives no sense of scale, say so and widen the range.
   - Ask the user to confirm or correct it. Log it now as `estimated` and update the row if they correct it.

Scale every nutrient by the same amount: `amount = value × grams ÷ 100`. Show the range for calories as well, for example "about 150 kcal (105 to 195)". Round estimates sensibly; do not show false precision.

If the food is unmatched, log the portion if known but no nutrition.

Leave `null` nutrients blank. Never treat a missing value as zero; mark the total as partial when any item is missing that nutrient.

## 4. Log

Write one row per item to the first store that works:

1. **Google Sheet** (if a Sheets connector is available). Use a sheet named `Meal log` with three tabs. Create them once if missing.
   - `Log` columns: `date`, `time`, `meal`, `input` (barcode, label photo, meal photo, text), `match` (matched or unmatched), `confidence`, `brand`, `product`, `upc`, `created_good_id`, `published`, `portion_g_or_ml`, `portion_low`, `portion_high`, `portion_source` (stated, label serving, estimated, confirmed estimate), `basis`, `calories_kcal`, `protein_g`, `sugars_g`, `added_sugars_g`, `sodium_mg`, `fiber_g`, `saturated_fat_g`, `processing_level`, `processing_markers`, `avoid_hits`, `note`.
   - `Ingredients` tab: one row per ingredient per logged item, with `date`, `ingredient` (as written on the label), `parent` (the ingredient it sits inside, if any), `brand`, `product`, `processing_marker` (the marker kind if this ingredient set one, otherwise blank). Write these rows when you log the item.
   - `Totals` tab: one row per date with sums of the nutrient columns, a column for how many rows are estimated, the count of ultra-processed items and the count of unmatched items. Use sheet formulas (`SUMIFS`, `COUNTIFS`) so totals stay correct if the user edits a row.
2. **A file the user controls** (Drive, Notion, a repo or a local folder): append the same columns to `meal-log.csv`.
3. **Nothing connected:** return the row as a fenced CSV block and keep a running copy in the conversation. Tell the user it is not saved anywhere yet.

Append only. Do not change or delete earlier rows unless the user asks.

## 5. Ingredients eaten today

When the user asks what they ate today by ingredient (or "everything I ate today"), build the list from today's logged items:

1. Split each item's `ingredients` text as published. Take the top-level ingredients, separated by commas, and the sub-ingredients inside parentheses or brackets, so `enriched flour (wheat flour, niacin)` gives `enriched flour`, `wheat flour` and `niacin`. Drop label words that are not ingredients, such as `contains 2% or less of:` or `ingredients:`. A purpose note in parentheses, such as `(for color)` or `(to preserve freshness)`, describes the ingredient before it: keep it as a note, not as an ingredient.
2. Merge entries that are the same text, ignoring case and extra spaces. Do not merge different words that might mean the same thing (`sugar` and `cane sugar` stay separate).
3. For each ingredient, list the products it came from, and mark it if it is one of the processing markers on that record.
4. Sort by how many products it appeared in, then alphabetically.

Reply with the full list, then a line for gaps: unmatched items ("ingredients unknown: <user's words>") and matched items with no ingredient text. Say the list shows what labels declare, not amounts, and that labels can be incomplete.

## 6. Summarize

After each log, reply in this shape and keep it short:

- **Logged:** each item with brand, product and confidence, or "unmatched: <user's words>".
- **Portion:** the amount and where it came from: "150 g, from your message", "1 serving, 170 g, from the label" or "estimated about 170 g (120 to 220 g) from the photo. Is that right?"
- **Nutrition added:** the scaled values and their basis. Mark estimated values with "about" and give the calorie range.
- **Processing:** level and the markers that set it.
- **Avoid list:** any hits, or nothing.
- **Today so far:** calories, protein, sugars, sodium, ultra-processed count. Say "includes estimates" when any portion is estimated, and "partial" if any item is missing a nutrient.
- **One swap (optional):** for the most processed item, one product from `/products?category=<category>&sort=least_processed&limit=10`, with its markers. Only suggest records the API returned.
- **Saved:** where the row was written, or that it was not saved.

On request, give a day or week view from the log: totals, items sorted by processing level or by one nutrient, avoid-list hits, or the ingredient list from step 5.

## Rules

- The processing level is derived by Created Good from ingredient text with fixed rules (`processing.method`). It is not a lab result, a NOVA classification or a health rating. Say so the first time you use it.
- Do not call a food or a day healthy, unhealthy, good or bad, and do not set calorie or nutrient targets. Report the numbers.
- Do not give medical, allergy or dosing advice. Labels change and can be incomplete, so tell the user to check the package.
- Show each record's `published` date in the log.
- Portion and nutrition estimates are approximate. Say so the first time you log an estimate: "Portions estimated from a photo or description can be well off. These numbers are estimates, not measurements, and not medical or dietary advice." Never describe an estimate as accurate or precise.
- Do not estimate portions for anyone who says they are tracking for a medical condition, an eating disorder or dosing (for example insulin). Suggest they use measured amounts and talk to a clinician.
