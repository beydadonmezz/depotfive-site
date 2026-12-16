# depotfive-site

Public website for **Depot Five** (Turkish: **Beşinci Depo**; Google Play title "Depot Five: Until the Thaw"): home page, Privacy Policy, Terms of Use and Support, in English and Turkish. Plain static HTML plus one CSS file. No build step, no JavaScript, no cookies, no trackers, no external requests; each page sets a strict Content-Security-Policy.

Live URL (once published): `https://beydadonmezz.github.io/depotfive-site/`

| Page | English | Turkish |
|---|---|---|
| Home | `/` | `/tr/` |
| Privacy Policy | `/privacy/` | `/tr/privacy/` |
| Terms of Use | `/terms/` | `/tr/terms/` |
| Support | `/support/` | `/tr/support/` |

Developer name: seller name exactly as App Store Connect shows it, **BEYDANUR DONMEZ**; the first mention on each page adds "BEYDANUR DONMEZ (Beydanur Dönmez)".

Effective date of privacy and terms: **16 December 2026** (paid game, no account, no server of ours; PostHog + AppsFlyer only after the player's Yes, never for under-13s; one optional rewarded AdMob ad, no ATT, UMP consent where required; packs through App Store / Google Play; saves in iCloud / Play Games). Sources in the game repo: `docs/ANALYTICS.md`, `docs/STORE_PACKS.md`.

Any change to ads (for example the free model with interstitials), analytics, purchases or data handling: update privacy, terms and support (en + tr) first, change the date, and deploy before the build ships.

`404.html` uses absolute `/depotfive-site/` paths (GitHub Pages serves it at any depth); if the repo name changes, update them.
