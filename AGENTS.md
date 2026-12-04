# Working in this repo (humans and agents)

This is the public Alien Base documentation, published with GitBook. **Merging into `main` publishes it**, so every
merge needs a short brief to the product lead (what changes, why, the source for every fact) and their explicit go.
A build agent never merges.

## Rules

- Real, sourced facts only: link the contract, the governance proposal or the app page behind every number. No
  figures presented as live unless they come from a live source.
- Pages appear on the site only when they are listed in `SUMMARY.md`; this file is not.
- `changelog.md` is the public, dated record of what shipped (newest first). `roadmap.md` is what ships next and
  links to the changelog for what is done. When something on the roadmap ships, move it to the changelog in the same
  PR and update both "Last updated" lines.
- No secrets, internal hostnames, private plans or team-internal links in any file, PR or commit: this repo is public.
- Conventional PR titles (`docs:`, `fix:`), never `!`. Record who merged in the PR body.
