# Gotchas — pokemon-rips-ships

- **Codes are exact strings.** History shows referral codes being corrected
  more than once. Never re-type a code from memory or "fix" its casing;
  copy from the current `index.html` or owner, then diff before committing.
- **Default branch is `master`**, unlike owner's other repos. Branching from
  or PR-ing into `main` here means you are in the wrong place.
- **Image filenames are load-bearing.** `index.html` references root images
  by name; renaming or deleting one silently breaks the page/OG preview.
- **Verification file:** deleting/renaming `googlec2e02c15b4ea250b.html`
  unverifies the site in Search Console.
- **Public repo:** everything committed is world-readable, including in
  history. No private data, ever — deleting later does not unpublish it.
- **No tests/CI:** a broken tag or link ships as-is. Preview the page and
  click every outbound link after editing.
