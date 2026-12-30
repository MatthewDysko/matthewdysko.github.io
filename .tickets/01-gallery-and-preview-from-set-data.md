# 01: Populate the gallery and preview from the p31 set data

**What to build:** The gallery is filled from the cards in the p31 set JSON instead of the hardcoded placeholder images. Clicking a card in the gallery updates the preview to show that card's art and information.

Each card keeps all of its JSON information: `card-name`, `file-name`, `fun-fact` and `credits`. The set is grouped by rarity (`mythic`, `rare`, `uncommon`, `common`), and each group fills the matching gallery section.

The preview shows the selected card's:

- art, resolved from `file-name` (card images are served from the static folder)
- `card-name` as the title
- `fun-fact` as the description, with the existing typewriter effect
- `credits`, one line per entry

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Each rarity section shows exactly the cards listed under that rarity in the JSON, in the same order, keeping its current heading and shadow colour
- [ ] Adding, removing or editing a card in the JSON changes the page with no changes to page code
- [ ] On first load, the preview shows the first card in the gallery (highest rarity first)
- [ ] Clicking a gallery card updates the preview's art, title, fun fact and credits to that card's
- [ ] Gallery cards can also be selected with the keyboard, and have an accessible name taken from `card-name`
- [ ] Selecting a different card restarts the typewriter effect from the first character, with no leftover text or overlapping timers from the previous card
- [ ] No hardcoded card name, description, credits or image list remains on the page
- [ ] The type check and production build pass

**Notes**

- All four cards in the JSON are currently identical, so clicking between them shows no visible change. To verify selection, temporarily give the cards different values, then restore the file.
- The "Tenyo" placeholder box in the preview has no matching field in the JSON. Leave it as it is.
