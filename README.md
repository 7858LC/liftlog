# Lift Log

A single-page workout tracker for a 4-day upper/lower split. Check off
exercises, record working weights, tap **Log session** to save it.

- **Live:** https://7858lc.github.io/liftlog/ — open in Chrome on the phone,
  then ⋮ → Add to Home screen.
- **Data** lives only on the device (browser localStorage). Use
  *Export backup* / *Import backup* to move or protect it.
- **Works offline** after the first visit (service worker cache).

## Editing the plan

The program is the `PLAN` object near the top of the `<script>` in
`index.html`. Each exercise needs a unique `id` — that's what the app uses to
remember your last weight, so don't change an existing id unless you mean to
start its weight history over.

Only **Upper A** is the real plan so far; Lower A, Upper B and Lower B are
placeholders to be replaced.

After changing any file, bump `VERSION` in `sw.js` so installed copies pick
up the new version.

## Deploy

Every push to `main` deploys via `.github/workflows/deploy.yml`
(GitHub Pages, source: GitHub Actions). No build step.
