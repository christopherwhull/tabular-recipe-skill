# tabular-recipe

Documentation: [christopherwhull.github.io/tabular-recipe-skill/](https://christopherwhull.github.io/tabular-recipe-skill/)

A Claude skill that converts any recipe into a beautiful tabular card — ingredients as rows, cooking actions as numbered step columns, with a dot marking which ingredients belong to each step. Amounts appear twice: in cups, tablespoons and teaspoons, and in metric.

## Example

**Input** — paste a recipe in any format:

> 4 oz unsalted butter, 1 cup sugar, 1/4 tsp vanilla, 1 shot espresso, 2 eggs, 1/2 cup flour, 1/3 cup cocoa powder, 1/4 tsp baking soda, 1/4 tsp salt. Melt butter, mix in sugar and vanilla, stir in espresso and eggs, fold in dry ingredients, bake at 350°F for 30-40 min.

**Output** — a published artifact:

| Ingredient | US / Imperial | Metric | Step 1 · Melt | Step 2 · Mix | Step 3 · Stir in | Step 4 · Fold in |
|---|---|---|:---:|:---:|:---:|:---:|
| Unsalted butter | ½ cup (8 tbsp) | 115 g | ● |   |   |   |
| Granulated sugar | 1 cup | 200 g |   | ● |   |   |
| Pure vanilla extract | ¼ tsp | 1.2 mL |   | ● |   |   |
| Fresh-brewed espresso | 2 tbsp (1 shot) | 30 mL |   |   | ● |   |
| Large eggs | 2 | 100 g |   |   | ● |   |
| All-purpose flour | ½ cup | 60 g |   |   |   | ● |
| Cocoa powder | ⅓ cup | 30 g |   |   |   | ● |
| Baking soda | ¼ tsp | 1.2 g |   |   |   | ● |
| Table salt | ¼ tsp | 1.5 g |   |   |   | ● |

> **Step 5 🔥 Bake** — Pour batter into a buttered 8×8 in / 20×20 cm pan · Bake at 350 °F (175 °C) for 30–40 min · Toothpick should come out with moist crumbs · Cool completely before cutting

Live artifact: https://claude.ai/artifact/AWgC9zuLRTCL8JjS4Mv2Kp

## The same recipe as a flowchart

![Flowchart: turn on the oven, use a 9 inch round pan if there is no 8×8 inch pan, butter it, melt butter, mix in sugar and vanilla, stir in espresso and eggs, fold in dry ingredients, wait until the oven is hot, bake 30 minutes, test with a toothpick, bake a few more minutes if needed, then cool and cut.](docs/brownie-flowchart.svg)

The chart follows the same steps as the card and adds three yes/no checks:

| Check | Yes | No |
|---|---|---|
| Do you have an 8×8 in / 20×20 cm pan? | Butter it | Use a 9 in / 23 cm round pan and butter that |
| Is the oven at 350 °F / 175 °C? | Bake | Wait for it to heat up, then check again |
| Does the toothpick come out with moist crumbs? | Cool and cut | Bake a few more minutes, then test again |

- Turn the oven on first. The check comes just before baking, so you can mix the batter while it heats.
- A 9 in / 23 cm round pan has almost the same area as the 8×8 in pan, so the baking time should be about the same.

This flowchart was drawn separately. The skill itself makes only the card.

## Card layout

```
┌────────────────────────────────────────────────────────────────┐
│  Fudgy Espresso Brownies                                       │  ← recipe name + tagline
│  Dense, glossy: one bowl, done in under an hour.               │
├────────────────────────────────────────────────────────────────┤
│  Preheat to 350 °F / 175 °C  ·  Butter an 8×8 in / 20×20 cm pan│  ← setup
├────────────────┬───────────────┬────────┬──────┬──────┬────────┤
│ Ingredient     │ US / Imperial │ Metric │ Melt │ Mix  │ Fold in│  ← amounts, then steps
├────────────────┼───────────────┼────────┼──────┼──────┼────────┤
│ Sugar          │ 1 cup         │ 200 g  │      │  ●   │        │  ← dot = used in step
├────────────────┴───────────────┴────────┴──────┴──────┴────────┤
│ Bake at 350 °F / 175 °C  ·  30–40 min  ·  Cool first           │  ← final step as row
└────────────────────────────────────────────────────────────────┘
```

## Install

Open the `.skill` file in Claude desktop and click **Save skill**, or drop `SKILL.md` into your skills folder.

## Trigger phrases

- "make a recipe card for this"
- "format this recipe as a table"
- "visualize this recipe"
- paste any ingredient list + steps
