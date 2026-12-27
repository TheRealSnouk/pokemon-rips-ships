# Architecture — pokemon-rips-ships

Seeded 2026-12-20 from the repo layout and commit history. Correct it as
the page changes; append corrections, do not delete history.

## What this is
A single static landing page (`index.html`) promoting owner's Pokémon
"rips & ships" offer, with referral/offer codes and outbound links.
No backend, no build step, no dependencies in the repo.

## Layout (repo root, default branch `master`)
- `index.html` — the entire page: markup, styling, codes, and links.
- Images the page references: `rr-hero.jpg`, `rr-daily.jpg`,
  `charizard-pack.jpg`, `og-image.png` (social preview), `tilt-app.png`,
  `tilt-mascot.png`.
- `googlec2e02c15b4ea250b.html` — Google Search Console verification file.
  It must stay exactly as named or verification breaks.
- `AGENTS.md` + `docs/brain/` — this brain (added 2026-12-20).

## How it ships
Static files only, so any static host / GitHub Pages-style serving works;
confirm the current host in `docs/brain/NOW.md` before assuming a deploy
pipeline exists. There is no CI in this repo.

## Boundaries
Public repo. Codes on the page are intentionally public; anything private
(customer data, keys, account details) never belongs here.
