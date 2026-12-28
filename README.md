# depotfive-site

Three jobs, all permanent. **Never unpublish, rename or move this repo.**

1. **Redirects.** The Depot Five website lives at https://beydadonmezz.github.io/depotfive/ (single source: `site/` in the
   game repo). Every page here redirects to its new address and keeps the `#section`; store records, AdMob and Google's
   consent screen link to these addresses.
2. **`live/`: the files the shipped game downloads** (signed texts and settings, `docs/LIVE_CONTENT.md` in the game repo).
   Written only by the game repo's `tools/live/publish.mjs`. The game cannot follow a page redirect, so never move,
   redirect or hand-edit them.
3. **`media/<lang>/`: pictures, films and papers of the website's home page** in each language. Made by the game repo's
   `tools/site/media.py`; never edit them here. They stand here so that the shared website repo stays small.
