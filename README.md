# Created Good skills for Claude

13 food label skills and the Created Good MCP server: 440,000 US packaged food labels with ingredients, nutrition and a derived processing level.

Data comes from USDA FoodData Central (October 2026 release, public domain). The processing level is Created Good's rules-based reading of each ingredient list, not a lab result, NOVA group or health rating. Labels change, so check the package, and never rely on this for allergies.

## Install in Claude Code

1. Get a free key at https://createdgoodtech.com/key (no card).
2. In Claude Code, run:

```
/plugin marketplace add jackferrence/created-good-skills
/plugin install created-good@created-good
```

Claude Code asks for your key once and keeps it in your credential store. If it does not ask, run `/plugin configure created-good@created-good`. The plugin connects the MCP server and adds these skills:

- **label-lookup**: Look up the ingredient list and nutrition of a packaged food by barcode or name using the Created Good API. Use when someone asks what is in a product, pastes a barcode, or needs real label data in an app.
- **compare-labels**: Compare the ingredients and nutrition of two or more packaged foods using the Created Good API. Use when someone asks how products differ, which has less sugar, or wants a comparison table.
- **ingredient-screen**: Check products against a list of ingredients, allergen groups or additives the user wants to find or avoid, using the Created Good API. Use for requests like "do any of these contain milk or red 40", "which of these has palm oil" or "find granola without honey".
- **nutrition-finder**: Find packaged foods that meet nutrition targets, such as high protein and low sugar, using the Created Good API. Use when someone wants products filtered by nutrients or is building a food finder.
- **label-watch**: Keep a watchlist of barcodes and report when a product's ingredient list or nutrition changes between checks, using the Created Good API. Use when someone wants to track reformulations.
- **processing-check**: Check how processed a packaged food is from its ingredient list, using the Created Good API. Use when someone asks if a product is ultra-processed, what makes it processed, or to compare processing between products.
- **less-processed-swap**: Suggest less processed alternatives to a packaged food in the same category, using the Created Good API. Use when someone asks for a less processed swap, a simpler version or a product without certain additives.
- **meal-log**: Log what someone ate against real food labels from the Created Good API, scaled to a stated or estimated portion, and keep running daily totals in a sheet or file they own. Use when the user sends a photo of a food label or barcode, or says what they ate, and wants it logged, totaled or sorted.
- **explain-label**: Explain in plain words why a packaged food is flagged (processing level, additives and E numbers, allergens, recalls, state laws, label changes) and how it compares with its category, using the Created Good API. Use when someone asks "why is this ultra-processed", "what is this additive", "is anything off about this product" or "how does this compare to similar products".
- **label-photo-check**: Read an ingredient list from a photo or pasted text, with no barcode needed, and check it against the user's avoid list and for processing markers, using the Created Good API. Use when someone shares a photo of a label, a menu card or a pasted ingredient list and asks what is in it, whether it has something they avoid, or how processed it is.
- **label-drops**: Find packaged foods whose label dropped (or added) an ingredient since a date, such as every product that dropped Red 40 since 2023, using the Created Good API. Use when someone asks which products removed, reformulated away from, or started adding an ingredient or additive.
- **category-compare**: Compare one packaged food with its USDA category on processing level and additive count, using the Created Good API. Use when someone asks how a product compares with similar products, whether it has more additives than usual, or why it reads as ultra-processed.
- **deadline-check**: Check a packaged food, supplement or over-the-counter drug label against dated US additive rules, federal and state, using the Created Good API. Use when someone asks which additive deadlines, food dye laws or January 2027 rules name something in an ingredient list, a formula or a barcode's label.

Then ask, for example: "Compare these two yogurts and tell me which is less processed."

## Install in the Claude app

Download https://createdgoodtech.com/skills/created-good-skills.zip and upload it under Settings > Capabilities > Skills. Then add the connector under Settings > Connectors > Add custom connector with `https://ingredients.createdgoodtech.com/mcp?key=YOUR_KEY`. Full steps: https://createdgoodtech.com/skills

## Plans

Free Explorer plan: 1,000 requests a month. Paid plans and limits: https://createdgoodtech.com/pricing

## Privacy

https://createdgoodtech.com/privacy

## License

MIT. Use and change the skills freely. The API needs a key.
