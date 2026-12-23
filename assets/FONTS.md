# Cairo — the house font

Every Arkan.inc page uses **Cairo** (SIL OFL 1.1), self-hosted from this folder.
No CDN: Google Fonts is unreliable in Egypt, so the woff2 files live in the repo.

## New page in three lines

```html
<link rel="stylesheet" href="/ghard/assets/fonts.css">
<style> body { font-family: var(--font-cairo); } </style>
```

`fonts.css` declares Cairo at weights 400 / 500 / 600 / 700 and the fallback chain
`'Cairo', 'Noto Sans Arabic', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`
as `--font-cairo`. Files: `cairo-400.woff2`, `cairo-600.woff2`, `cairo-700.woff2`
(full Arabic + Latin coverage, ~50 KB each).

## Apps

Same rule: bundle Cairo inside the app (regular / semibold / bold) and set it as the
only typeface — see حكايات's `Fonts` object in `Ui.kt` for the reference implementation.
