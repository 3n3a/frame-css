# frame-css

A CSS-only package: a reset, design tokens, a responsive app shell, layout primitives,
component styles (buttons, forms, tables, tags, dialogs), typography classes and the [OpenMono](https://github.com/anomalyco/openmono) font.
Pairs with [frame-js](https://github.com/3n3a/frame-js), which wires up the mobile sidebar
and renders pages, but works on its own.

## Install

Installed straight from GitHub, pinned to a tag. npm runs `prepare` on install, which builds `dist/`.

```sh
npm install github:3n3a/frame-css#v1.0.0
```

Import it once from your entry file. Vite (or another bundler) picks up the built stylesheet and bundles it:

```ts
import 'frame-css'
```

## Contents

1. [Tokens](#1-tokens)
2. [Reset](#2-reset)
3. [App shell](#3-app-shell)
4. [Layout primitives](#4-layout-primitives)
5. [Components](#5-components)
6. [Typography](#6-typography)
7. [Utilities](#7-utilities)
8. [Development](#8-development)

### 1. Tokens

All colours and sizes are CSS custom properties on `:root`. Override them anywhere,
globally or on a single element.

| Token | Default | Purpose |
| --- | --- | --- |
| `--font-sans` | system stack | Sans font (`.font-sans`, or set `--font-ui` to it) |
| `--font-mono` | OpenMono, then system monospace | Code font (`code`, `pre`, `kbd`, `samp`, `.font-mono`) |
| `--font-ui` | `var(--font-mono)` | Font for the whole UI: `body`, and through inheritance headings and form controls |
| `--color-bg` | `#fff` | Page background |
| `--color-surface` | `#f7f7f8` | Sidebar, cards |
| `--color-text` | `#1c1c1f` | Body text |
| `--color-muted` | `#6b6b73` | Secondary text |
| `--color-border` | `#e4e4e7` | Dividers, outlines |
| `--color-accent` | `#2563eb` | Links, focus ring |
| `--color-success` / `--color-warn` / `--color-danger` | green / amber / red | Tags, error text, invalid fields |
| `--space-1` … `--space-8` | `0.25rem` … `2rem` | Spacing scale (1, 2, 3, 4, 6, 8) |
| `--radius` | `0.5rem` | Corner radius |
| `--control-height` | `2.25rem` | Height of buttons, inputs and selects |
| `--header-height` | `3.5rem` | App header height |
| `--sidebar-width` | `16rem` | Sidebar width on desktop |
| `--content-max` | `72rem` | `.container` max width |

Dark mode follows the OS (`prefers-color-scheme: dark`) and only swaps the `--color-*` tokens.

```css
:root { --color-accent: #e11d48; --sidebar-width: 18rem; }
```

### 2. Reset

You get these without doing anything:

- `box-sizing: border-box` on everything; all default margins removed.
- `body` is at least full viewport height and uses the tokens for font and colour.
- Media (`img`, `svg`, `video`, `canvas`, `picture`) is `display: block; max-width: 100%`.
- Form controls inherit font and colour.
- `pre` scrolls sideways when a line is too long, instead of overflowing its container.
  It has bottom padding so the scrollbar doesn't cover the last line, and a thin scrollbar.
- Headings and paragraphs wrap nicely (`text-wrap: balance / pretty`, long words break).
- Lists with `role="list"` lose bullets and padding. Plain `<ul>` keeps them.
- The `[hidden]` attribute always hides.
- A visible focus ring (`:focus-visible`) in `--color-accent`.
- Animations and transitions are disabled for `prefers-reduced-motion: reduce`.

### 3. App shell

```html
<div class="app-shell">
  <header class="app-header">
    <button class="app-sidebar-toggle" aria-label="Menu">☰</button>
    <strong>My app</strong>
    <div class="spacer"></div>
    <nav class="cluster">…</nav>
  </header>

  <aside class="app-sidebar">
    <div class="app-nav-label">Pages</div>
    <nav class="app-nav">
      <a href="#home" aria-current="page">home</a>
      <a href="#settings">settings</a>
    </nav>
  </aside>
  <div class="app-backdrop"></div>

  <main class="app-main">…</main>
  <footer class="app-footer">…</footer>
</div>
```

| Class | Role |
| --- | --- |
| `.app-shell` | Grid wrapper, full viewport height |
| `.app-header` | Sticky top bar, flex row with gap |
| `.app-sidebar` | Navigation column (optional) |
| `.app-nav` | Vertical menu of links inside the sidebar. The link with `aria-current="page"` is bold and marked with `>` |
| `.app-nav-label` | Small muted heading above a menu group |
| `.app-backdrop` | Dim overlay behind the open sidebar on mobile (optional) |
| `.app-main` | Main content, scrolls with the page |
| `.app-footer` | Footer, muted text |
| `.app-sidebar-toggle` | Shown below 768px, hidden above |
| `.is-sidebar-open` | State class on `.app-shell`: opens the sidebar on mobile |

**Behaviour**

- **< 768px:** single column. The sidebar is off-canvas on the left. Add `is-sidebar-open`
  to `.app-shell` to slide it in and show the backdrop. `sidebar()` from
  [frame-js](https://github.com/3n3a/frame-js) does this for you.
- **≥ 768px:** the sidebar sits in its own column next to main and footer and stays
  visible while the page scrolls. `.app-sidebar-toggle` is hidden and `is-sidebar-open` has no effect.
- Without an `.app-sidebar` element the shell stays single-column at every width.

Without frame-js, the toggle needs a few lines of JS:

```js
const shell = document.querySelector('.app-shell')
const open = (on) => shell.classList.toggle('is-sidebar-open', on)
shell.querySelector('.app-sidebar-toggle').addEventListener('click', () => open(!shell.classList.contains('is-sidebar-open')))
shell.querySelector('.app-backdrop').addEventListener('click', () => open(false))
```

### 4. Layout primitives

Every primitive with a gap reads `--gap`, so spacing can be tuned per element:

```html
<div class="stack" style="--gap: var(--space-8)">…</div>
```

| Class | What it does |
| --- | --- |
| `.container` | Full width up to `--content-max`, centred, horizontal padding |
| `.stack` | Vertical flex column with `--gap` (default `--space-4`) |
| `.cluster` | Horizontal flex row that wraps, items centred vertically (default gap `--space-3`) |
| `.row` | Column on mobile, row from 768px |
| `.grid` | Auto-fill grid. Columns are at least `--min` wide (default `16rem`) and never overflow |
| `.center` | Centres its content both ways |
| `.spacer` | `flex: 1`. Pushes siblings apart inside a flex row (header, cluster) |
| `.scroll` | `overflow: auto` with `min-height: 0` so it can scroll inside flex/grid |
| `.card` | Surface background, border, radius, padding |

A `.button` directly inside a `.stack` keeps its own width instead of stretching.

```html
<div class="grid" style="--min: 12rem">
  <div class="card">A</div>
  <div class="card">B</div>
  <div class="card">C</div>
</div>
```

### 5. Components

Styles only. [frame-js](https://github.com/3n3a/frame-js) adds the behaviour (`form()`, `field()`,
`table()`, `dialog()`) and emits these class names, but plain markup works too.

**Buttons**

| Class | What it does |
| --- | --- |
| `.button` | Bordered button (also on `<a>`) |
| `.button-primary` | Filled with the text colour |
| `.button-text` | No border or background until hovered |
| `.button-sm` | Compact |
| `[aria-busy="true"]` | Shows a spinner before the label |
| `.spinner` | A standalone spinner (1em) |

**Forms**

```html
<form class="form">
  <div class="field">
    <label for="d">Domain</label>
    <input id="d" name="domain" required>
    <p class="field-hint">e.g. example.com</p>
    <p class="field-error">Domain is required</p>
  </div>
  <button class="button button-primary">Search</button>
</form>
```

| Class | What it does |
| --- | --- |
| `.form` | Fields and buttons in a wrapping row, buttons aligned with the controls; a column below 768px |
| `.field` | Label, control, hint and error stacked. At least `--field-width` (default `14rem`) wide |
| `.field-hint` | Muted help text |
| `.field-error` | Shown only once the control is `:user-invalid` (after the user touched it) |
| `.input` | The field control look, for a control outside a `.field` |
| `.segmented` | A `<fieldset>` of radio `<label>`s drawn as joined buttons |

**Tags and text:** `.tag` (muted), `.tag-success`, `.tag-warn`, `.tag-danger`, `.tag-accent`; any colour
with `style="--tag-color: …"`. `.error` is danger-coloured text.

**Tables**

```html
<div class="table-block">
  <div class="table-toolbar"><input class="table-filter" type="search"></div>
  <div class="table-wrap"><table class="table">…</table></div>
  <nav class="pagination">…</nav>
</div>
```

| Class | What it does |
| --- | --- |
| `.table` | Full width, row dividers, muted header, row hover |
| `.table-kv` | Label/value table: `<th scope="row">` labels are muted and a third wide |
| `.table-wrap` | Scrolls a wide table sideways |
| `.table-block` | Toolbar, table and pagination stacked; `aria-busy="true"` dims the table |
| `.table-toolbar`, `.table-filter` | Row above the table, and its search input |
| `.table-sort` | Header button; the `<th>`'s `aria-sort` draws ↕ / ↑ / ↓ |
| `.table-toggle-col`, `.table-toggle` | Narrow column with the expand button |
| `.table-expanded` | Row under an opened row; its content gets a bordered box |
| `.table-message` | A muted full-width row (empty, loading) |
| `.pagination`, `.pagination-status`, `.pagination-size` | Page buttons, `1–20 of 340`, rows-per-page select |

**Dialogs** on a native `<dialog>` opened with `showModal()`:

| Class | What it does |
| --- | --- |
| `dialog.drawer` | Panel from the right, `--drawer-width` (default `30rem`) wide, full width below 768px |
| `dialog.modal` | Centred box, up to `32rem` |
| `.dialog-header` | Sticky header row (title, spacer, close button) |
| `.dialog-body` | Padded content |

**Disclosure:** `<details class="disclosure">` gets a muted, clickable `<summary>`.

### 6. Typography

The package ships [OpenMono](https://github.com/anomalyco/openmono) v1.002 (SIL OFL 1.1,
licence in `src/fonts/openmono/OFL.txt`). It includes the normal width only: all
9 weights, upright and italic. The `@font-face` rules are in `src/fonts.css`.
Browsers download only the faces a page actually uses.

| Class | What it does |
| --- | --- |
| `.font-sans`, `.font-mono` | Set the font family from the tokens |
| `.font-thin` … `.font-black` | Weight 100 … 900: `thin`, `extralight`, `light`, `regular`, `medium`, `semibold`, `bold`, `extrabold`, `black` |
| `.italic`, `.not-italic` | Font style |
| `.no-ligatures` | Turn off OpenMono's code ligatures (`calt`) |
| `.tabular-nums` | Equal-width digits |

```html
<p class="font-mono font-semibold italic">const x = a => b !== c</p>
```

To add a width (SemiCondensed … UltraCondensed), copy its WOFF2 files from the
[release](https://github.com/anomalyco/openmono/releases) into `src/fonts/openmono/` and add
`@font-face` rules with the matching `font-stretch` (87.5%, 75%, 62.5%, 50%).

### 7. Utilities

| Class | What it does |
| --- | --- |
| `.visually-hidden` | Hidden on screen, still read by screen readers |
| `.truncate` | Single line with `…` overflow |
| `.muted` | `--color-muted` text |
| `.break-all` | Long unbroken strings (hostnames, hashes) wrap anywhere |
| `.pre-line` | Keeps line breaks in the text, collapses other whitespace |
| `.hide-mobile` | Hidden below 768px |
| `.hide-desktop` | Hidden from 768px |

The only breakpoint is **768px**. Media queries can't read CSS variables, so to change it,
search `src/style.css` for `768px` / `767px` (and pass the same value to frame-js's `sidebar()`).

### 8. Development

```sh
npm install
npm run dev     # rebuild dist/ on change
npm run build   # one-off build
```

- The source is `src/style.css`. The build output, `dist/frame-css.css`, is minified.
- `dist/` is git-ignored and rebuilt by `npm install` through `prepare` (also when installed from git).
- Vite can't use a CSS file as a library entry, so `src/index.js` imports the stylesheet.
  The JS file it produces is empty and can be ignored.
- `index.d.ts` is an empty type declaration, so TypeScript accepts `import 'frame-css'`.
- Fonts are not bundled into `frame-css.css`, because library mode would inline them as base64.
  A plugin in `vite.config.ts` copies `src/fonts.css` and `src/fonts/` to `dist/` and adds
  `@import './fonts.css'` to the built stylesheet, so the app's bundler emits each font as its own file.
- To work on styles inside an app, install the local checkout (`npm install ../frame-css`) and keep
  `npm run dev` running here. Changes reach the app only after a rebuild.

**Releasing:** bump `version` in `package.json` (semver), commit, `git tag vX.Y.Z`, `git push --follow-tags`.
Apps then update their `#vX.Y.Z` ref.

## Licence

ISC. OpenMono is under the SIL Open Font License 1.1.
