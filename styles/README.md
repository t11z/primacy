# Design system

Primacy's interface is **Deep Field** ([t11z/deepfield](https://github.com/t11z/deepfield)),
dark theme, compact register, tint G.

```
styles.css              app chrome: composes Deep Field tokens and --ts-* register variables
styles/deepfield/       tokens.css, bundle.css, version.json, fonts/ copied unchanged from dist/ of a deepfield release
```

## The rules the chrome follows

- `<html data-theme="dark" data-tint="g" data-register="compact">` in
  `index.html` sets theme, tint and register for the whole app. The theme is
  pinned: the star field is dark whatever the OS prefers.
- The tint is the project's identity, never a state. State uses `--ok` and
  `--alert` only; a caveat (flare star, artist impression, candidate) is a
  chip with a dashed edge, not an alert.
- Panels follow the compact `ts-panel`: opaque `--surface`, `--line` edge,
  `--ts-panel-r` corners. Opaque panels keep text readable over the scene.
- Controls follow `ts-btn` / `ts-iconbtn` / `ts-seg`: pills and circles with a
  `--line-strong` edge, sized by `--ts-ctl-h`, sentence case in `--ts-ctl-font`.
  Labels (chips, body labels, eyebrows) are mono caps in `--ts-label`.
- Deep Field has no icon set; the top-bar icons are line drawings in the
  `ts-iconbtn` stroke style, built from circles, rings and dots where possible.
- Motion (`--ease`, 120 / 200 / 320 ms) and the panel shadow (`--hud-shadow`)
  are the app's own, since Deep Field has no tokens for them.

## The one colour that is not a token

`--scene-void` (`#010208`) is the ground behind the 3D canvas. It matches what
the scenes clear to (`src/core/Engine.js`), so the page and the renderer paint
the same void whichever layer shows.

## Layout

Panels offset themselves against the two fixed bars via `--topbar-h` and
`--timebar-h`. Those are **measured** at runtime by `src/ui/ChromeMetrics.js`
and written back onto `<html>`; the stylesheet only declares minimums
(`--topbar-min`, `--timebar-min`) for the first paint. A wrapped top bar or a
larger touch target therefore can never leave a panel offset against a stale
number.

Breakpoints: the top bar folds its system switch onto a second row at
≤ 1180px; the left tree yields and the encyclopedia becomes a bottom sheet at
≤ 720px; a phone in landscape (`max-height: 560px`) gets short bars and a side
panel again. `env(safe-area-inset-*)` is honoured throughout.

`tools/verify/milestones/m11-responsive.mjs` walks seven device viewports and
fails on any element whose content spills out of its box, leaves the viewport,
or collides with a bar. Run it with `npm run verify`.

## Updating Deep Field

Copy `tokens.css`, `bundle.css`, `version.json` and `fonts/` from `dist/` of the
new deepfield tag over `styles/deepfield/`, unchanged. The `deepfield` workflow
fails when the copy differs from the tag named in `version.json`, and
`m11-responsive` checks that `--deepfield-version` in `tokens.css` matches
`version.json` and that the accent resolves to tint G.
