# frame-css

A CSS-only package: a reset, design tokens, a responsive app shell, layout primitives,
typography classes and the [OpenMono](https://github.com/anomalyco/openmono) font.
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
5. [Typography](#5-typography)
6. [Utilities](#6-utilities)
7. [Development](#7-development)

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
| `--space-1` … `--space-8` | `0.25rem` … `2rem` | Spacing scale (1, 2, 3, 4, 6, 8) |
| `--radius` | `0.5rem` | Corner radius |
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

```html
<div class="grid" style="--min: 12rem">
  <div class="card">A</div>
  <div class="card">B</div>
  <div class="card">C</div>
</div>
```

### 5. Typography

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

### 6. Utilities

| Class | What it does |
| --- | --- |
| `.visually-hidden` | Hidden on screen, still read by screen readers |
| `.truncate` | Single line with `…` overflow |
| `.muted` | `--color-muted` text |
| `.hide-mobile` | Hidden below 768px |
| `.hide-desktop` | Hidden from 768px |

The only breakpoint is **768px**. Media queries can't read CSS variables, so to change it,
search `src/style.css` for `768px` / `767px` (and pass the same value to frame-js's `sidebar()`).

### 7. Development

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
