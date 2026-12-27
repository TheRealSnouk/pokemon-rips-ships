# AGENTS.md — pokemon-rips-ships

Static landing page for owner's Pokémon "rips & ships" offer: one
`index.html`, images, and a Google site-verification file. Default
branch is `master` (not `main`) — check before branching or merging.
Read this file first, then the brain in `docs/brain/`.

## Brain (read before changing anything)
- `docs/brain/NOW.md` — current state, next steps, open questions.
- `docs/brain/architecture.md` — what the page is made of and how it ships.
- `docs/brain/decisions.md` — dated decisions and why; append, never rewrite.
- `docs/brain/gotchas.md` — traps, especially around codes and images.
- `docs/brain/glossary.md` — project terms in owner's words.

## Preserve-first rules
- Preserve all existing data, history, and files. Additions/appends beat
  rewrites; never delete or overwrite without owner's explicit say-so.
- `index.html` contains live referral/offer codes and links. Never change,
  "clean up", or re-type a code from memory — copy it exactly from the
  current file or from owner, and verify after editing.
- Never delete `googlec2e02c15b4ea250b.html` (Search Console verification)
  or rename the images `index.html` references.
- This is a public repo: no secrets, keys, or private customer data, ever.

## Working here
- No build step and no dependencies: edit `index.html`, preview it as a
  static page, keep it self-contained unless owner asks otherwise.
- After any meaningful change, update `docs/brain/NOW.md`; append to
  `docs/brain/decisions.md` if a choice was made.
