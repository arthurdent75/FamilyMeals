# Family Meals

Plan lunch and dinner for the whole family from your own recipe book.
Runs as a Home Assistant add-on or as a standalone Docker container. English and Italian.

## Install

**Home Assistant:** *Settings → Add-ons → Add-on store → ⋮ → Repositories*, add
`https://github.com/arthurdent75/FamilyMeals`, install **Family Meals**, start it and open it from the sidebar.

**Docker:**

```bash
docker run -d --name familymeals -p 8099:8099 -v familymeals:/data \
  -e APP_PASSWORD=choose-one ghcr.io/arthurdent75/familymeals:latest
```

Then open `http://<host>:8099`.

## First steps

1. **Settings → People:** name the people you cook for.
2. **Recipes → New recipe:** type a title and photos are suggested automatically, or take one with the camera. Add one ingredient per line (`name: quantity`).
3. **Plan:** drag a recipe onto one person, or onto the meal title to give it to everyone.

## Home Assistant users

In the add-on, **Settings → People** lets a Home Assistant administrator link each person to a user
(suggested when the names match; press **Save** to confirm). Each linked person has a **Own meals only**
box: that user then sees and plans only their own column, without the **Shopping** and **Settings** pages
(this can be set for administrators too, who keep **Settings**).
Everyone else sees all columns. The shopping list always covers the whole family.

The filter needs the sidebar panel: with the direct port and password everyone sees all columns,
and people and links cannot be changed there.

The add-on reads the user list through the Home Assistant API, a permission that gives it
administrator access to Home Assistant.

## Dashboard card

The add-on installs a **Family Meals** card for your Home Assistant dashboards (Home Assistant 2026.12 or later).
Edit a dashboard, **Add card**, search for *Family Meals*. Each user sees the next 5 meals of the person they are
linked to, and can tap **I'm out** (✕ to cancel).

- **Show in sidebar** must be enabled for the add-on, or non-administrators cannot use the card.
- If the card is not in the list, restart Home Assistant once and reload the browser. With dashboards in YAML
  mode add the resource yourself: `/local/familymeals-card.js`, type *module*.
- To do this the add-on can write to your Home Assistant configuration folder (it only writes
  `www/familymeals-card.js`). Uninstalling leaves that file and the dashboard resource: remove them by hand.

## Planning

If your user is linked to a person, the recipe list starts filtered on you; pick another name or everyone at any time.

- On a phone, tap a box (or the meal title, for everyone), choose who it is for and tap a recipe.
  Each recipe shows when it was last used.
- On a computer, drag a recipe onto a box, or tap a recipe and then a box. When you pick an empty box first, the
  recipe list shows that person's recipes until you choose one.
- Dish not in your recipes? In **Plan**, type its name in the search field and tap **Add “…”** (or press Enter).
  It is saved as a recipe with just a title. The **Recipes** page lists these under **Recipes to complete**:
  fill them in, keep them as they are (✓) or delete them.
- A box holds up to three recipes (starter, main, side): dropping onto a filled box adds to it.
- Tap a filled box to add another recipe, give one to other people, change it or remove it.
- Open pages update by themselves within a few seconds when someone else makes a change.
- Someone not eating? In **Plan**, tap 🚫 on their box to mark them away; tap again to undo. Their recipe is
  kept but hidden, and left out of the shopping list. Users limited to their own meals can only mark themselves.
- Mark favourites with the star in the recipe list. Favourites (★) are always listed first. In **Plan**, recipes never used come first, then those not used for
  the longest time (future meals count too); the **Recipes** page lists the last cooked first.

## Writing and printing recipes

The method field has bold, italic, underline, lists and headings. **Print** (in a recipe) opens a preview fitted
to one A4 page; long recipes continue on a second page. You can also save it as PDF from the print dialog.

## Shopping list

All ingredients for the next *n* meals, with the recipes and people that need them. Tick what you have.

## Importing from the web

Put a [Gemini API key](https://aistudio.google.com/apikey) in **Settings**, then use **Recipes → Import from web**.
The page text is sent to Google Gemini. Check the preview before saving.
Model and prompt can be changed.

## Data and privacy

Recipes and photos are stored locally (in the add-on config folder, or `/data`) and are part of Home Assistant backups.
The API key is stored there too, unencrypted. Photo search sends the recipe title to Bing and Openverse.
