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

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).
