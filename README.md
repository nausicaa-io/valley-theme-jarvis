<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Jarvis</h1>

<p align="center">
  Work inside a calm heads-up display: cyan line work on blue-black glass, wide display titles, gold section headings and corner-bracket frames, with a cool blueprint Light mode.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-jarvis%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-jarvis?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A film-club rewatch log in reading view with a checklist, a watch-order table, a tip box and a code sample, beside the open file list.">
</picture>

## Readouts you can read

The note title and H1 are set in a wide display face, H2 in gold, uppercase and tracked, and the other headings in a condensed label face. Text stays plain and unlit while cyan draws the line work, and callouts, code blocks and quotes sit in thin corner brackets with uppercase titles and table headers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same rewatch log being edited, showing the checklist, the watch-order table and the code block.">
</picture>

While you write, the caret, list markers and checkboxes are cyan, code is set in a monospaced readout face with its own syntax colours, and the active tab carries corner brackets.

## Plugins in the same look

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A movie-marathon week with timed events, an all-day row and a line marking the current time.">
</picture>

Plugin pages take the blue-black chrome, the condensed labels and the cyan accent. Every corner in the app is square, and menus, popovers, modals and tooltips are framed in brackets.

## Blueprint by day

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/modes.png">
  <img src="gallery/light/modes.png" alt="The same note in Dark and Light, split diagonally: Dark on the left, Light on the right.">
</picture>

Jarvis follows Valley's Light and Dark appearance, which you switch in the status bar: Dark is cyan on blue-black, Light a cool blueprint paper with deep teal lines and dark gold H2 headings. Choose it under **Settings → Themes** with **Apply theme**; the Settings navigation then shows the theme's own icons.

## What the theme includes

- **Icons.** Every system icon redrawn: 331 icons in `assets/icons/`, drawn as segmented reticle rings and frames with one cut corner, with active variants for four of them.
- **Startup and loading art.** A spinning ring while Valley starts and a reticle while it loads, both still when your system asks for reduced motion.
- **Details.** Square corners everywhere; 1px corner brackets on callouts, code blocks, quotes, menus, popovers, modals, tooltips and the active tab; a soft cyan glow on menus and modals in Dark, never on text; a faint 24px grid behind the sidebars; uppercase, tracked labels on buttons, panel titles, callout titles and table headers; gold for warnings and questions, red only for danger.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Background | `#f5f9fc` | `#070e16` | Editor pane, active tab |
| Chrome | `#e7eff5` | `#04090f` | Sidebars, tab bar, status bar |
| Raised | `#ffffff` | `#0b1622` | Menus, popovers, modals |
| Code | `#edf3f8` | `#050b12` | Code blocks and inline code |
| Text | `#1d3a4a` | `#c8dce8` | Body text |
| Title | `#06202d` | `#eef8ff` | Bold text, tab titles |
| Muted | `#45606f` | `#8ea8b9` | Secondary text, H6, comments |
| Accent | `#00698f` | `#4fd8ff` | Line work, internal links, list markers, checkboxes, focus |
| H1 | `#00648a` | `#4fd8ff` | Note title and H1 |
| Gold | `#8a5a00` | `#ffc24a` | H2, external links, warnings, questions |
| Success | `#1a6e47` | `#6fe3a5` | Tips, success, strings |
| Danger | `#b42318` | `#ff6b5b` | Danger, errors, deletions |
| Highlight | `#ffe3a6` | `#3a1d10` | Highlighted text |
| Rules | `#9fc3d4` | `#17465a` | Panel and tab borders |
| Control border | `#6a8293` | `#5d7a8c` | Inputs, switches, unchecked boxes |

## Fonts

- **Michroma** (note title and H1) — SIL Open Font License 1.1, text in `assets/fonts/michroma-ofl.txt`.
- **Rajdhani** (tabs, panel titles, buttons, callout titles, table headers, H2–H6) — SIL Open Font License 1.1, text in `assets/fonts/rajdhani-ofl.txt`.
- **Titillium Web** (interface and reading text) — SIL Open Font License 1.1, text in `assets/fonts/titillium-web-ofl.txt`.
- **Share Tech Mono** (code, status bar, tooltip keys) — SIL Open Font License 1.1, text in `assets/fonts/share-tech-mono-ofl.txt`.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on background | 11.29:1 | 13.71:1 |
| Muted text on background | 6.28:1 | 7.80:1 |
| Internal links on background | 5.80:1 | 11.62:1 |
| External links on background | 5.59:1 | 12.06:1 |
| Control borders on background | 3.79:1 | 4.27:1 |

Body text meets 4.5:1 in both modes. Ratios use the WCAG formula on the flat colours in `theme.css`.

---

## About this repository

`manifest.json` defines the theme identity (`jarvis`). `config.json` declares the bundled fonts, the icon set in `assets/icons/` (every system icon id, drawn for this theme, with active variants for Bookmarks, Home, Data hub and Panels) and the startup and loading artwork in `assets/art/`. `theme.css` provides the appearance for both modes in Valley design tokens, and the artwork's motion: Valley strips `<style>` and animation elements from theme SVGs, so the animation lives in classes in `theme.css` and stops under reduced motion. `SHOWCASE.md` and `gallery/` hold the Community previews; `tests/showcase/shots.json` lists the four preview shots.

The theme loader reads at most eight font faces, and Jarvis uses exactly eight: Titillium Web 400, 400 italic, 600 and 700; Rajdhani 600 and 700; Michroma; Share Tech Mono. Bold italic is synthesised. Rajdhani is subset to Latin; Share Tech Mono carries a Reserved Font Name and is shipped unmodified, only wrapped as WOFF2. The icons and artwork are generated by scripts kept outside this repository.

## Installation

Download this repository (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
