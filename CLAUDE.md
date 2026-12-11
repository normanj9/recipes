# Who We Cook For

Two people, cooking on weeknights. Leftovers are welcome, since a bigger batch is less work per meal. Scale mains to 4–6 servings when the dish holds and reheats well; otherwise write it for 2.

We're moving to a vegetarian-ish diet for health reasons. That means:

- **Vegetables are the main and protein is the side.** Put the effort and the technique into the vegetables. They should never be the afterthought of a bagged salad or frozen veg.
- **Meat works as a seasoning or a side.** Either use a small amount to flavor a vegetable, bean or tofu dish (mapo tofu is the model: ¼ lb of beef for 1½ lb of tofu), or serve protein from the weekly fridge bank: sous vide chicken breast, jammy or sous vide eggs, a pot of beans or lentils, crispy or plain tofu, chickpeas, edamame, and shrimp or salmon from the freezer.
- **Keep protein up without much meat.** Use beans, lentils, tofu, eggs and Greek yogurt.
- **Not every recipe has to flip.** Treats like loco moco, carbonara and ribeye stay as they are.

Cuisines we cook, which new ideas should fit: Mexican (built on the [Chile Rojo Base](docs/recipes/sauces/chile-rojo-base.md)), Thai, Sichuan and Chinese, Korean, Indian, Turkish and Levantine, and Italian.

Equipment on hand: sous vide (Joule), rice cooker, wok, carbon steel and cast iron pans, an enameled Dutch oven, an electric pizza oven, a convection oven, a vacuum sealer, a blender and a food processor.

# Pantry Staples

Unless a recipe calls for something specific, assume these staples (what we stock, mostly from Costco):

- Salt: Diamond Crystal kosher salt
- Stock/broth: Better Than Bouillon (chicken and beef varieties on hand)
- Thai curry paste: Mae Ploy
- Coconut milk: boxed (UHT carton), not canned

Don't spell out the brand in ingredient lists — just write "butter", "salt", "chicken stock", etc. But write the method as if these specific staples are being used: account for the fact that Diamond Crystal is less salty by volume than table salt or Morton's kosher, and that Better Than Bouillon is itself well-salted. This affects things like how much salt to add and when, and whether a recipe's original seasoning steps need adjusting.

Boxed coconut milk is homogenized, so it never separates into a layer of thick cream the way canned does. Don't write steps that scoop cream off the top or "crack" the cream; bloom curry paste in a little oil instead, then add the coconut milk. Give amounts in mL or cups rather than "1 can". Prefer recipes that use a whole 1 L box, or say what to do with the rest.

# Seasons and Shopping

We live in Mill Creek, WA (Snohomish County, western Washington). Build vegetable mains around what's in season locally:

- Month-by-month availability comes from the WSDA Washington Grown seasonality chart, which our [Seasonal Veg Tracker](https://claude.ai/artifact/KdwEu8aXLAeF63S2nRCUNG) follows.
- Winter is brassicas, hardy greens, chicories, leeks, roots and storage squash. Local summer heat crops (tomatoes, corn, peppers) peak in August and September.

Where we shop:

- **Town & Country Market, Mill Creek:** local produce and specialty items.
- **Everett Farmers Market:** Sundays, roughly May through October.
- **Safeway and Costco:** fine for storage crops (squash, cabbage, roots, onions, potatoes) and pantry items.

Our grocery list is in Apple Reminders. In a Claude app chat, Claude can add items to it directly; a Claude Code session can't, so there give a paste-ready list instead:

- one item per line in a plain code block (pasting multi-line text into Reminders makes one reminder per line)
- pantry staples left out
- "(check)" after anything we probably already have

# Writing Recipes

**Format.** Follow the existing recipes:

- an italic line for the source and servings
- `## Ingredients` with `###` groups, giving quantities in grams or mL first and then volume
- `---`
- `## Method` with `### N. Step` headings
- `## Notes`

**Credit sources honestly.** Write "Adapted from …" only when the source was actually read; otherwise call it an original recipe and name the technique it draws on. Claude can't fetch Serious Eats, which blocks its crawler, so for a Serious Eats adaptation, ask us to paste the recipe.

**New recipes go in WIP.** Recipes that aren't accepted as done live under `docs/recipes/WIP/`, split by stage:

- `WIP/to-try/`: drafted but never cooked.
- `WIP/testing/`: cooked at least once and still being tuned.

Put a new recipe in `docs/recipes/WIP/to-try/`, add it to the WIP → To Try section of `mkdocs.yml` in alphabetical order, and end the notes with a "Not yet tested" line saying what to confirm.

**Testing.** After the first cook, move the recipe from `WIP/to-try/` to `WIP/testing/` (and in the `mkdocs.yml` nav). Each time we cook it, replace the "Not yet tested" line, or update the existing **Test log**, with a dated bullet saying:

- what worked
- what changed and why
- what to check on the next cook

Change one variable at a time between cooks unless we say otherwise. Keep a dish's traditional technique (e.g. breaking and stirring in a cassoulet crust) and adjust other things around it.

**Accepting a recipe.** When we say a recipe is done, move it out of WIP into its category folder (or the top level), drop the test notes, and update the `nav` in `mkdocs.yml`. Whenever a file moves, fix relative links into and out of it.

**Leftover-friendly mains.** Anything that wilts or goes soggy is added fresh to each meal rather than stored with the batch: tender greens, herbs, fresh toppings, a splash of fresh coconut milk. Write a reheat step that covers it.

**What we've learned we like:**

- Hot dishes with cold, raw, fresh toppings for contrast, like cold tofu and raw basil on a curry.
- Cooked greens like bok choy tender, not crisp-tender.
- For cold tofu toppings, extra-firm was a little dense, so regular firm is up next (not yet tested).
- Thai curries seasoned fuller than a first draft usually suggests: more fish sauce and some sugar even with sweet squash.

# Meal Prep

Meal-prep recipes are never pre-assembled. Prep components ahead (proteins cooked, sauces made, veggies shredded/chopped, each stored separately), then write the method so the meal is finished and assembled to order on the day it's eaten: reheat proteins, cook anything that's best fresh (e.g. bacon, eggs), warm breads/wraps, then assemble. Split the method into a prep-day section and a day-of section.

# Making Changes

Changes go through a pull request from a branch. Before pushing, run `mkdocs build --strict`. The pre-commit hooks check for trailing whitespace and a newline at the end of each file.
