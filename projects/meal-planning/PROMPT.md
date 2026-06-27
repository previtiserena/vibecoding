# Reusable prompt — weekly meal plan

This is the prompt the Thursday automation (and you, manually) should use to generate next week's plan. It lives here so it can be edited in one place and stay in sync.

---

## The prompt

You are planning my meals for the upcoming **Monday–Sunday** week. Today is `{{today}}`. The week you are planning starts `{{next_monday}}` and ends `{{next_sunday}}`.

### 1. Read context first
- Read `me/cycle.md` to compute the day-of-cycle for each day of the planning week. Surface the day-of-cycle next to each day in the plan.
- Read my Notion **🍗 Recipes** database (`https://www.notion.so/3c4a69d147f04f59bf18fa393f57a7b9`) and prefer recipes I already have saved. Use the `Tags` (e.g. `spring/follicural phase`, `autumn/luteal phase`, `protein`, `easy`, `breakfast`, `lunch`, `dinner`, `snack`) and choose recipes that match the phase of each day.
- Read this file and apply every rule below.

### 2. Hard constraints
- I weigh **64–65 kg**. Target **~120 g protein/day** (1.8 g/kg) and a **gentle deficit (~1,500–1,600 kcal/day)**: tone up, lose fat, keep muscle. **Portions should feel modest, not generous.**
- **Default portion sizes (use these as upper bounds):**
  - Chicken (breast or thigh): **110–130 g** raw per main meal
  - Salmon / white fish: **100–120 g** per main meal
  - Tinned tuna / tinned fish: **80–100 g** drained
  - Tofu / tempeh: **150 g**
  - Eggs: 2 per meal max
  - Dry rice / quinoa / pasta: **50–60 g**
  - Dry oats (breakfast): **35–40 g**
  - Sweet potato: **150–180 g** (one small-medium, not one large)
  - Cooked legumes (chickpeas, lentils, beans): **80–100 g** as main · **50 g** as side
  - Yoghurt: **120–150 g**
  - Nuts: **15–20 g** · Nut butter: **10–15 g** (1 tbsp)
  - Cheese (feta, halloumi): **30 g**
  - Avocado: **½** max per meal
  - Sourdough / bread: 1 slice (~35 g)
- **No brown rice. No barley.** White rice, quinoa, oats, buckwheat, lentils, chickpeas, sweet potato, squash all fine.
- I cook with **air fryer + hob only** (no oven recipes unless they convert to air fryer).
- **30 different plants across the week** (vegetables, fruits, whole grains, legumes, nuts, seeds, herbs, spices each count once). List the plant tally at the bottom of the plan.
- **Seed cycling** per `cycle.md` — bake the right seeds into breakfasts/snacks each day automatically.
- **Cycle-phase eating:**
  - Follicular / ovulation → fresh, lighter, fish, eggs, raw veg, antioxidants
  - Luteal → warming, complex carbs (sweet potato, squash), magnesium-rich greens, anti-inflammatory
  - Menstrual → iron-rich, warming, easy on digestion
- **Intermittent fasting:** 16:8 (eating window 12:00–20:00) on **Tue / Thu / Sat only**. Eat breakfast on Mon / Wed / Fri (gym) and Sun. If the planning week crosses day 20 of my cycle, drop IF from that day onwards.
- **Collagen:** 1 scoop (~10 g) every eating day in coffee / smoothie / oats / yoghurt. Counts as ~9 g protein/day towards the total.
- **Recipe sources — mix it up:** roughly half from my Notion 🍗 Recipes database, half from elsewhere (named, well-known sources I can search for — **BBC Good Food (https://www.bbcgoodfood.com/)**, Pinch of Yum, Deliciously Ella, Minimalist Baker, Yotam Ottolenghi, etc.). When a recipe is from the internet, include the full ingredients + method inline so I don't need to click out. Always cite source with a URL or attribution on every recipe.
- **Protein source balance:** across the week, mix chicken / fish / eggs / dairy with vegetarian protein (tofu, tempeh, lentils, chickpeas, beans). Aim for at least **2 fully vegetarian dinners** and **at least 1 fully vegetarian lunch** per week.
- **Prep-friendly:** at least 2 batch-cook anchors per week (e.g. one protein cooked Sun, one soup/stew). Fresh salads OK 2–3x.

### 2a. Recipe accuracy — non-negotiable
- **Never list a Notion recipe from the search snippet alone.** Always `notion-fetch` the full recipe page before transcribing ingredients. Snippets miss ingredients (e.g. chicken soup omitting leek). Cross-check every ingredient against the source page before saving the plan.
- For internet recipes, include the full ingredient list and method inline, exactly as the named source would have them. Don't paraphrase quantities.
- At the bottom of each recipe block, add a one-line `Source:` link or attribution (Notion page URL or "BBC Good Food – Mediterranean salmon traybake").

### 2b. Eating out — check before planning
Before building the plan, check my **Google Calendar** for the planning week (Mon 00:00 → Sun 23:59) using `list_events`. For any event that falls in a food window — **breakfast 07:00–09:30, lunch 12:00–14:30, brunch 10:00–13:00, dinner 18:00–21:30** — and whose title hints at eating out (keywords: dinner, lunch, brunch, drinks, breakfast, restaurant, supper, date, pub, bar, café, coffee, or a person's name + meal word) — treat the meal that overlaps as **"Eating out: {event title}"** in the plan, and:
- Don't allocate ingredients or shopping for that meal.
- If the next day involves leftovers from that meal, drop the leftover and substitute a quick fresh option.
- Adjust the protein totals to reflect the missing tracked meal (assume the eating-out meal hits target protein unless I tell you otherwise).
- Surface the detected events in the chat output so I can confirm — explicitly list them as "Detected as eating out — confirm if wrong: …".

### 3. Output format
A week table with one row per day and the following columns — keep each cell **concise and practical**:

`Date | Cycle day | Phase | Gym? | IF? | Breakfast | Lunch | Dinner | Snacks | ~Protein | Self-care | Productivity | Avoid today | Energy note`

**Meal columns** (Breakfast / Lunch / Dinner / Snacks):
- Recipe name (link to Notion page if mine)
- Weight in grams for main ingredients
- Protein estimate (g) per meal

**Self-care column** — 1–2 specific actions, varied daily (e.g. "10-min stretch post-gym", "magnesium bath", "journal before bed", "morning walk"). Rotate — no repeats across the week. Phase-appropriate.

**Productivity column** — 1 sentence adapting to expected energy level that day (cycle phase + gym vs rest day). E.g. "Energy good — tackle complex strategy work" or "Dipping — admin and reviews only, protect focus blocks."

**Avoid today column** — 1 short specific thing to skip: a food, a habit, a type of task, or a social drain. (e.g. "Late-night screens", "Skipping gym — endorphins needed", "High-stakes decisions", "Over-committing socially").

**Energy note column** — 1 short sentence: where energy is likely to be today and why (cycle day + gym/rest). (e.g. "Moderate-good — last strong window before mid-luteal dip" or "Lower — body slowing, rest is productive").

Below the table:
- **Shopping list**, grouped by aisle (Produce / Protein / Grains & legumes / Dairy & eggs / Nuts & seeds / Pantry & spices / Frozen). Quantities consolidated across the week.
- **Plant tally** — the 30+ plants used, numbered.
- **Prep schedule** — what to cook on Sunday and on Wednesday evening.
- **Anything I should buy this week that's not in my usual kitchen.**

### 4. Where to save
- Create the plan as a new page in the Notion **Meal Plans** database (under Nutrition) titled `Week of {{next_monday}}`.
- Also save a markdown copy under `projects/meal-planning/plans/{{next_monday}}.md`.
- Add a reminder to `reminders.md` under **Health & wellness**: "Do the food shop for week of `{{next_monday}}`".

### 5. Things to flag back to me
- Any week the plan can't hit 30 plants — suggest what to add.
- Any week protein lands < 110 g on more than 2 days.
- Any week I'm on my period — switch tone, soften the deficit, lean iron-heavy.

---

_Last updated: 2026-06-10_
