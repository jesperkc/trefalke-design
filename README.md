# @trefalke/design

The one place Trefalke's look is decided. One app consumes it:

- trefalke.com (`jesperkc/trefalke.com`)

The bag builder (`jesperkc/bike-frame-bag-configurator`, served at `/bags/builder/`)
does not yet: it keeps its own fonts and tokens, so copy changes there by hand.

| File | What it is |
| --- | --- |
| `tokens.css` | Palette, type families, easing curves, as CSS custom properties. |
| `fonts.css` | The `@font-face` rules. Urls are relative, so the app's bundler hashes them. |
| `fonts/` | The woff2 files. |
| `index.css` | Imports both of the above. |
| `DESIGN.md` | The design system document. Agents working on the design read this one. |

## Using it

```css
@import '@trefalke/design/index.css';
```

Vite resolves the import, bundles the fonts and applies the app's `base`.
To preload a font: `import url from '@trefalke/design/fonts/barlow_semicondensed_400.woff2?url'`.

## Changing the design

1. Edit the file here, commit, bump `version` in `package.json`, tag it and push the tag (`git tag v0.2.0 && git push origin main v0.2.0`).
2. In trefalke.com: `npm run design:update` (installs the newest `v*` tag), then commit `package.json` and `package-lock.json` and deploy.

The app pins a tag, so a change here never reaches the site until the site updates.
It may not redeclare a value that lives here; it aliases it instead.
