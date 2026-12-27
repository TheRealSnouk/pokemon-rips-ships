# Decisions — pokemon-rips-ships

Append-only, newest at the bottom. Never edit an old entry; supersede it.

## Before 2026-12-20 (seeded from layout + history)
- One static `index.html`, no framework/build: the page is a landing page,
  so zero dependencies means zero maintenance and instant hosting.
- Images live in the repo root next to the page and are referenced by
  filename: simple, but renaming a file breaks the page (see gotchas).
- Google verification file committed at root: Search Console ownership
  stays verified as long as that exact filename remains.
- Default branch stayed `master`: renaming it would risk breaking whatever
  hosting/deploy points at it, for no benefit.

## 2026-12-20
- Brain added (`AGENTS.md` + `docs/brain/`), preserve-first, additions
  only, in the rollout across all of owner's non-fork repos. No page, code,
  image, or verification file was changed.
