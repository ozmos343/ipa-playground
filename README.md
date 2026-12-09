# ipa playground

an interactive playground for the international phonetic alphabet, built on
a 135,166-entry / 126,052-word lexicon (english only). type, hear, and
explore ipa transcriptions.

live: https://ipa.casuconsulto.click

## files
- `index.html` — the playground
- `app.js`, `ipa-core.js` — the app
- `lexicon.json` — the lexicon
- `fonts/` — ipa fonts

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use. default `"casuconsulto-theme"`, shared with the other
  explorer/reader sites so the theme choice follows the reader across
  them.
- `hubUrl` — the projects hub this site belongs to.
  default `https://casuconsulto.click`. (this repo has no hub link in
  its pages; the value is kept so the config shape matches the other
  explorer/reader sites.)
- `siteUrl` — this site's own canonical url, used in the og tags.
  default `https://ipa.casuconsulto.click`.

`VERCEL_SCOPE` — the vercel scope in the deploy line above
(default `ozmos`).
