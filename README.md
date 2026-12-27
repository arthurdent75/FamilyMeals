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

## Planning

- On a phone, hold a recipe briefly to drag it, or tap a recipe and then a box.
- Tap an empty box to choose a recipe for it.
- Tap a filled box to give the same recipe to other people, change it or remove it.
- Mark favourites with the star in the recipe list. Favourites (★) are always listed first; the rest are sorted by when you last cooked them.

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
