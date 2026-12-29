# Coffee Folio

**An editorial, roast-inspired Obsidian theme by [@regawaras](https://github.com/regawaras)** *(listed in the Obsidian Community directory as **Coffee**)*

Coffee Folio pairs warm espresso-to-luwak color palettes with literary serif typography, sharp `0px` geometry, high-contrast code accents, and thesis-ready PDF print styling—built for long writing sessions and clean printed exports in both Dark and Light modes.

---

## Screenshots

<img src="ss-showcase-1.png" alt="Coffee Folio Showcase 1" />
<img src="ss-showcase-2.png" alt="Coffee Folio Showcase 2" />

### Dark Mode (Dark Roast)
<img alt="coffee-dark-theme" src="https://github.com/user-attachments/assets/2de76b8d-eedb-45e0-b2e6-ae4e40c10656" />

### Light Mode (White Luwak)
<img alt="coffee-light-theme" src="https://github.com/user-attachments/assets/abd6e207-45ef-48a5-914b-35b8185e5384" />

---

## Key Features

1. **Dual Coffee Color Palette**  
   Dedicated Dark and Light themes built around custom CSS variables named after coffee roasts and drinks (`--americano`, `--dark-beans`, `--moccacino`, `--caramel`, `--hazelnut`, `--crema`, `--latte`, `--milk-foam`, `--white-luwak`, `--green-beans`, and `--red-robusta-beans`) for straightforward customization.

2. **Editorial Serif & Print-Ready Folio Layout**  
   Uses `Times New Roman` with cross-platform serif fallbacks, justified body text, and a custom `@media print` stylesheet with balanced page margins, bottom-center page numbers, `2em` paragraph indents, and page-breaking centered `H1` headings for clean PDF exports.

3. **Sharp `0px` Geometry & High-Contrast Accents**  
   Zero-radius UI controls (tabs, checkboxes, toggles, sliders, and panels) paired with terminal-green code blocks (`--green-beans` / `--dark-green-beans`) and a bold `--red-robusta-beans` cursor caret.

4. **Active & Hover Line Highlighting**  
   Gradient-bordered active and hovered line highlights in Source View and Live Preview for effortless navigation inside long notes.

5. **Dynamic List Styling**  
   Custom `▻` bullet markers and styled list counters with collapsed and uncollapsed visual states.

6. **Wireframe Obsidian Branding**  
   Custom inline SVG Obsidian wireframe icons integrated into horizontal rule (`hr`) dividers and the sidebar toggle button.

7. **File Explorer Styling & Emoji Icons**  
   Bold explorer typography with simple customizable folder (`📂`) and note (`📝`) prefixes, plus custom color roles for Graph View nodes, tags, links, and attachments.

8. **Highlights, Callouts & Accessibility**  
   High-contrast mark highlights, dotted `--crema` callout borders, keyboard `:focus-visible` outlines, translucent command palette blur, and `prefers-reduced-motion` support.

---

## Color Palette Reference

| Variable | Hex | Role |
| :--- | :--- | :--- |
| `--americano` | `#0F0A00` | Dark primary background / Light primary text |
| `--dark-beans` | `#1F1500` | Dark secondary background / code & table base |
| `--moccacino` | `#553F00` | Dark highlight background / Light headings & muted text |
| `--caramel` | `#AA7500` | Interactive accent, `H3–H6` (dark), graph lines |
| `--hazelnut` | `#B0A050` | Dark links, tags, icons, `H1` / Light selection |
| `--crema` | `#DDAA00` | Highlights, focus rings, callout borders, `H2` (dark) |
| `--milk-foam` | `#ECDFAA` | Dark body text / Light secondary background |
| `--white-luwak` | `#F3F3C3` | Light primary background |
| `--green-beans` | `#00FF55` | Dark code text & success state |
| `--dark-green-beans` | `#005500` | Light code text & success state |
| `--red-robusta-beans` | `#FF3000` | Cursor caret & error accents |

---

## Installation

### From Obsidian Community Themes
1. Open **Obsidian**.
2. Go to **Settings** (gear icon in the bottom left).
3. Select **Appearance** from the sidebar.
4. Next to **Themes**, click **Manage**.
5. Search for **`Coffee`** *(the directory name for Coffee Folio)*.
6. Click **Install and use**.

### Manual Installation (GitHub Release)
1. Download `manifest.json` and `theme.css` from the latest GitHub release (`1.1.0`).
2. Place both files in `<your-vault>/.obsidian/themes/Coffee/`.
3. Restart Obsidian and select **Coffee** under **Settings → Appearance → Themes**.

---

## Changelog

### `1.1.1` *(CSS lint cleanup)* *(from `1.1.0`)*

#### Fixed & Cleaned Up
- **Obsidian CSS lint compliance:**
  - Removed `:not(:has(.mk-note-footer, .mk-floweditor-container))` from the active line highlight selector to avoid `:has` performance warnings.
  - Removed the duplicate `background` fallback inside `.prompt`, keeping `color-mix(...)`.
  - Removed all five `text-justify: inter-word;` declarations unsupported by Obsidian `1.11.4`.
  - Replaced `transition: none !important;` in `@media (prefers-reduced-motion: reduce)` with higher-specificity `body` selectors.
  - Replaced `text-indent: 2em;` inside `@media print` (`ul li, ol li`, `code`, `p`) with `padding-left: 2em;` to resolve partial-support warnings.
- Removed invalid `@import "pdf-print.js";` declaration.
- Fixed `@media print` nesting so `ul li, ol li` styles sit outside `@page` and removed the broken nested comment.
- Fixed CSS syntax errors: missing `:` on light-mode `--table-row-alt-background`, stray `;` on light-mode `--tag-background`, stray `x` in `input.prompt-input`, `1x solid` → `1px solid` on `.prompt`, `var(text-accent)` → `var(--text-accent)`, and `--var(--crema)` → `var(--crema)` in Graph View.
- Fixed variable typos: `--nav-indetation-guide-color` → `--nav-indentation-guide-color`, `--background-seconds-alt` → `--background-secondary-alt`, and `--code-background-hver` → `--code-background-hover`.
- Replaced undefined variables (`--background-settings`, `--background-settings-2`, `--accent`) with valid theme tokens.
- Removed invalid color values assigned to `--table-header-font`, dropped empty declarations (`--font-text-theme`, `--hr-line-offset`, `--table-column-alt-background`), and removed the duplicate `--link-decoration-hover` rule in Light Mode.
- Corrected gradient color stop order on custom `hr` dividers so both sides fade symmetrically around the center emblem.
- Closed the unclosed `/* Fonts` comment block and deduplicated repeated `body` inline SVG declarations.
- Improved contrast and semantic accuracy: readable light-mode tags (`--moccacino` on `--milk-foam`), readable `.tree-item-self.is-clickable:hover` text (`--text-normal`), light-mode success color (`--red-robusta-beans` → `--dark-green-beans`), and visible modal backdrop cover (`0.25` opacity).

### `1.1.0` *(from `1.0.2`)*

#### Added & Improved
* **Light/Dark token parity:** added missing `--blockquote-color`, `--blockquote-border-color`, `--hr-*`, `--line-active`, `--drag-ghost-background`, `--prompt-border-color`, and `--icon-*` variables to Light Mode (and `--blockquote-border-color` to Dark Mode).
* **Translucent Command Palette:** switched `.prompt` background to `color-mix()` with a solid fallback so `backdrop-filter` blur renders properly in both modes.
* **Font fallback stacks:** added cross-platform serif and monospace fallbacks to `--font-default` and `--font-monospace-default`.
* **Standard masking properties:** added unprefixed `mask-image`, `mask-size`, and `mask-repeat` alongside `-webkit-` rules for the custom `hr` logo.
* **Accessibility polish:** added `:focus-visible` outlines using `--crema` and a `@media (prefers-reduced-motion: reduce)` rule.

#### Fixed & Cleaned Up
* Removed invalid `@import "pdf-print.js";` declaration.
* Fixed `@media print` nesting so `ul li, ol li` styles sit outside `@page` and removed the broken nested comment.
* Fixed CSS syntax errors: missing `:` on light-mode `--table-row-alt-background`, stray `;` on light-mode `--tag-background`, stray `x` in `input.prompt-input`, `1x solid` → `1px solid` on `.prompt`, `var(text-accent)` → `var(--text-accent)`, and `--var(--crema)` → `var(--crema)` in Graph View.
* Fixed variable typos: `--nav-indetation-guide-color` → `--nav-indentation-guide-color`, `--background-seconds-alt` → `--background-secondary-alt`, and `--code-background-hver` → `--code-background-hover`.
* Replaced undefined variables (`--background-settings`, `--background-settings-2`, `--accent`) with valid theme tokens.
* Removed invalid color values assigned to `--table-header-font`, dropped empty declarations (`--font-text-theme`, `--hr-line-offset`, `--table-column-alt-background`), and removed the duplicate `--link-decoration-hover` rule in Light Mode.
* Corrected gradient color stop order on custom `hr` dividers so both sides fade symmetrically around the center emblem.
* Closed the unclosed `/* Fonts` comment block and deduplicated repeated `body` inline SVG declarations.
* Improved contrast and semantic accuracy: readable light-mode tags (`--moccacino` on `--milk-foam`), readable `.tree-item-self.is-clickable:hover` text (`--text-normal`), light-mode success color (`--red-robusta-beans` → `--dark-green-beans`), and visible modal backdrop cover (`0.25` opacity).

### `1.0.2`
* Initial Community Directory release with Dark and Light Coffee modes, custom print layout, glowing line highlights, and wireframe icons.

---

## Credits & Inspirations
* Line highlight and explorer accents inspired by [Obsidian-CyberGlow](https://github.com/ArtexJay/Obsidian-CyberGlow) by `@ArtexJay`.
* Cursor caret styling inspired by [Obsidian-Dune84](https://github.com/Jopp-gh/Obsidian-Dune84) by `@Jopp-gh`.
