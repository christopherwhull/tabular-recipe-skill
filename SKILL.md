---
name: tabular-recipe
description: >
  Converts any recipe into a beautifully designed tabular recipe card published as a Claude artifact.
  The card shows ingredients as rows and cooking actions (melt, mix, fold, bake, etc.) as numbered step columns,
  with a dot marking which ingredients belong to each step. The first row is the recipe name with a punchy sales-pitch tagline.
  Setup instructions (preheat oven, prep pan) appear below the title. The final cooking step (bake, chill, serve, etc.)
  becomes a full-width bottom row instead of a column.

  Use this skill whenever the user shares a recipe and asks to format, visualize, card-ify, or "make it pretty",
  or asks for a recipe card, recipe table, or tabular recipe layout. Also trigger when the user pastes
  a list of ingredients and steps and wants a clean visual output — even if they don't say "recipe card" explicitly.
  Trigger on: "recipe card", "format this recipe", "make a recipe table", "visualize recipe", "tabular recipe",
  "recipe layout", "clean up this recipe", or whenever a list of ingredients + steps is provided and presentation is implied.
---

# Tabular Recipe Card Skill

## What this produces

A single Claude artifact: a self-contained HTML page showing a recipe as a matrix table where:
- **Rows** = ingredients (with quantity + unit)
- **Columns** = cooking action steps (numbered Step 1, Step 2, …)
- **Cells** = a filled green dot where an ingredient is used in that step
- **Top row** = recipe name + one-line sales-pitch tagline (dark background)
- **Second row** = setup instructions (preheat oven, prep pan, etc.)
- **Bottom row** = final cooking step (bake / chill / serve) as a full-width row, NOT a column

## Step-by-step process

### 1. Parse the recipe

Extract from the user's input:
- Recipe name
- A punchy, appetising one-line tagline (you write this — make it sound delicious and specific)
- Setup steps that happen before cooking starts (e.g. "Butter and flour a 9×13 pan", "Preheat oven to 350 °F / 175 °C")
- Each ingredient with its quantity in both imperial and metric where possible
- The sequence of action steps — each step is a verb phrase like "Melt", "Mix", "Whisk", "Fold in", "Chill"
- Which ingredients participate in each step (an ingredient may appear in multiple steps)
- The final step (bake time + temp, chill time, or serving instruction) — this becomes the bottom row

**Deciding action columns**: Group the recipe's verbs into logical steps. Typically 3–6 columns work well. If two mixing actions are clearly separate (e.g. "beat butter + sugar" then "add eggs"), keep them as separate columns with a sub-label. Avoid having more than 6 columns — merge closely related sub-steps instead.

### 2. Write the tagline

The tagline goes under the recipe name in the dark header. Make it sound irresistible. Lead with the texture, occasion, or key flavor — not generic praise.

Good: *"Dense, glossy, and deeply chocolatey — one bowl, no mixer, done in under an hour."*
Good: *"Crispy outside, pillowy inside — the weeknight dinner that feels like a weekend."*
Avoid: *"A delicious recipe that everyone will love."*

### 3. Build the HTML artifact

Use this layout and style exactly:

```
┌─────────────────────────────────────────────────────┐
│  RECIPE NAME                                        │  ← dark green bg, white text
│  tagline in italic                                  │
├─────────────────────────────────────────────────────┤
│  🌡 Setup instruction 1  ·  🧈 Setup instruction 2  │  ← light green bg
├──────────────────┬────────┬────────┬────────┬───────┤
│ Ingredient       │ Step 1 │ Step 2 │ Step 3 │ Step 4│  ← green header row
│                  │ Melt   │ Mix    │ Fold   │       │
│                  │(detail)│(detail)│(detail)│       │
├──────────────────┼────────┼────────┼────────┼───────┤
│ 4 oz butter      │  ●     │        │        │       │
│ 1 cup sugar      │        │  ●     │        │       │
│ 2 eggs           │        │  ●     │        │       │
│ ½ cup flour      │        │        │  ●     │       │
├──────────────────┴────────┴────────┴────────┴───────┤
│ Step N  🔥 Bake at 350°F for 30–40 min · Cool …    │  ← full-width bottom row
└─────────────────────────────────────────────────────┘
```

**Color palette** (use CSS variables so it's easy to retheme):
- `--green-dark: #1a3d22` — title row background
- `--green-mid: #3a7d44` — column header background, borders
- `--green-light: #f0f7f1` — setup row background
- `--green-pale: #f8fdf8` — alternating ingredient row tint
- `--green-stripe: #c8dfc9` — row divider borders
- `--green-bake: #eaf4eb` — bottom bake row background
- `--dot-color: #3a7d44` — the filled dot

**Dot**: a 10×10 px filled circle (`border-radius: 50%`) in `--dot-color`. No text in action cells — just the dot or empty.

**Ingredient cell**: ingredient name in full (no abbreviations), quantity in a slightly muted `font-size: 0.8rem` span after the name.

**Column headers**: show "Step N" as a small muted label above the action verb. Add a short sub-label in `<small>` beneath the verb (e.g. "in saucepan", "off heat", "gently") when it helps clarify timing or technique.

**Bottom row**: spans all columns. Left cell shows "Step N 🔥 [Verb]" (or appropriate emoji for the action). Right cell (colspan = number of action columns) holds the full instruction: temperature, time, doneness cue, cooling note.

**Setup row**: centered, uses · as separator between setup items. Add a contextual emoji before each (🧈 for greasing, 🌡 for preheat, 🔪 for chopping, etc.).

**Typography**: Georgia or serif for the recipe name and tagline; system sans-serif (`'Helvetica Neue', Arial, sans-serif`) for table content. Keep font sizes modest — this is a reference card, not a poster.

**Responsive**: `max-width: 720px`, centered, `width: 100%`, `overflow-x: auto` on the table so it scrolls on mobile rather than breaking.

### 4. Publish as an artifact

Publish via `publish_version` with:
- `title`: the recipe name
- `icon`: "recipe" (or "food")
- `content`: the complete `<!DOCTYPE html>` page

After publishing, give the user the URL in one sentence.

## Edge cases

- **No bake step** (e.g. a salad or no-bake dessert): make the bottom row the "Serve" or "Assemble" step instead.
- **Many ingredients** (>12): group closely related ones (e.g. "dry spices: cumin, coriander, paprika") into a single row to keep the table scannable.
- **Only one or two action steps**: still use the column format — it's cleaner than prose even for simple recipes.
- **Missing quantities**: note "to taste" or "as needed" in the quantity span rather than leaving it blank.
- **Recipe already in the conversation**: use it directly — do not ask the user to paste it again.
