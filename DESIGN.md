---
name: "Cikgu Pay"
description: "A tutor's month rendered as a school timetable"
colors:
  bg: "#f6f8fb"
  surface: "#fff"
  surface-2: "#f2f5f9"
  surface-3: "#eef2f7"
  surface-hover: "#e8edf4"
  rail: "#fff"
  aside: "#e9edf3"
  text: "#1f2a3d"
  muted: "#56627a"
  faint: "#69748a"
  chevron: "#8b95a7"
  border: "#cdd5e1"
  border-soft: "#e0e5ed"
  line: "#e8ecf2"
  input-bg: "#fff"
  accent: "#2f5bd3"
  accent-hover: "#244bb8"
  accent-text: "#fff"
  accent-soft: "#e8eefc"
  focus: "#9db4ee"
  danger: "#c0352b"
  danger-soft: "#fdecea"
  ok: "#22805a"
  ok-soft: "#e3f4ec"
  warn: "#e29a2f"
  warn-soft: "#fdf3e1"
  summary: "#eef2f7"
  path: "#3d4656"
  toast-bg: "#1f2a3d"
  toast-text: "#fff"
  s0: "#eef1f5"
  s1: "#c3d7ff"
  s1i: "#1e3f86"
  s2: "#ffd6be"
  s2i: "#7a3a14"
  s3: "#c6ebd8"
  s3i: "#1d5a3c"
  s4: "#fbe7a1"
  s4i: "#6b5208"
  s5: "#e3d7ff"
  s5i: "#4b3592"
  s6: "#ffd3dc"
  s6i: "#7d2240"
  s7: "#c2ecee"
  s7i: "#165a5e"
typography:
  font-stack: '"Segoe UI Variable Text", "Segoe UI", system-ui, -apple-system, Roboto, sans-serif'
  body-size: 15px
  body-line-height: 1.45
  h1-size: 30px
  h2-size: 18px
  h3-size: 15px
  label-size: 13px
  label-weight: 600
  subject-block-size: 12px
  subject-block-weight: 800
  summary-size: 38px
rounded:
  card: "14px"
  dialog: "16px"
  button: "9px"
  input: "9px"
  subject-block: "6px"
  chip: "7px"
  logo-tile: "3px"
  tour-hole: "12px"
  scrollbar-thumb: "10px"
  kbd: "5px"
spacing:
  gap-page: "18px"
  gap-rail: "2px"
  gap-input-label: "12px"
  padding-button: "8px 14px"
  padding-card-body: "18px 20px 20px"
  padding-button-big: "12px 20px"
  padding-subject-block: "3px 8px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-text}"
    rounded: "{rounded.button}"
    padding: "{spacing.padding-button}"
    size: "38px"
    height: "38px"
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
  button-big:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-text}"
    rounded: "{rounded.button}"
    padding: "{spacing.padding-button-big}"
    height: "48px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "{spacing.padding-card-body}"
  input:
    backgroundColor: "{colors.input-bg}"
    textColor: "{colors.text}"
    rounded: "{rounded.input}"
    padding: "8px 11px"
    height: "40px"
  input-focus:
    borderColor: "{colors.accent}"
    outlineColor: "{colors.focus}"
  status-dot:
    size: "10px"
    height: "10px"
    rounded: "50%"
  subject-block:
    backgroundColor: "{colors.s0}"
    textColor: "{colors.text}"
    rounded: "{rounded.subject-block}"
    padding: "{spacing.padding-subject-block}"
    size: "auto"
    height: "auto"
  tab:
    rounded: "{rounded.button}"
    padding: "9px 12px"
    height: "40px"
  toast:
    backgroundColor: "{colors.toast-bg}"
    textColor: "{colors.toast-text}"
    rounded: "12px"
---

# Design System: Cikgu Pay

## Overview

**Creative North Star: "The Lesson Ledger"**

Cikgu Pay is a tutor's month rendered as a school timetable: a pale subject block on a ruled day grid, refusing the card-stack dashboard with a badge and a blue button on every row. The app runs on Windows (Tauri/WebView2) at approximately 1280–1536 pixels wide, with a left rail, a center editor, and a right-side total/PDF panel. The PDF invoice is a fixed black-and-white A4 document that never inherits the app theme.

The visual system is calm, functional, and uncluttered. It favours ruled lines over boxes, a single accent colour for action, and subject-block pastels that are immediately readable at a glance. The typeface is the Segoe UI family — native to Windows — rendered at generous line heights for long typing sessions. Dark themes derive from Catppuccin palettes with automatic system-dark detection.

**Key Characteristics:**
- Timetable-first layout: 7-day columns with subject-block coloured cells
- Single blue accent for all action states
- Soft borders and ruled lines instead of card stacks
- Subject blocks: bold, uppercase, pastel backgrounds with matching dark ink
- One status dot ramp for billing states
- Catppuccin dark themes with accent colour swapping
- A4 invoice paper: Arial, black on white, no theme inheritance

## Colors

**Ground and surface.** The app uses a cool white ground (`#f6f8fb`) with pure-white card surfaces (`#fff`). A secondary ground (`#f2f5f9`) and tertiary ground (`#eef2f7`) provide layered surfaces for rails, aside panels, and subdued backgrounds. The rail background is pure white (`#fff`); the editor aside is a soft neutral (`#e9edf3`).

### Primary

- **Blue Accent** (`#2f5bd3`): The one action colour — primary buttons, active tabs, focus outlines, draft half-dot. Hover state darkens to `#244bb8`. The soft tint (`#e8eefc`) backgrounds active tabs and highlight rows. Focus ring uses a lighter sibling `#9db4ee`.

### Semantic

- **Red Danger** (`#c0352b`): Late lessons, error states, with a soft tint `#fdecea` for inline warnings.
- **Green Success** (`#22805a`): Paid status, save confirmation, with a soft tint `#e3f4ec`.
- **Amber Warning** (`#e29a2f`): Sent / pending-payment status, with a soft tint `#fdf3e1`.

### Subject Palette

Seven pastel subject-block colours are hardcoded in `:root`, each with its own ink for legibility:

| Token | Background | Ink |
|-------|-----------|-----|
| `--s1` / `--s1i` | `#c3d7ff` | `#1e3f86` |
| `--s2` / `--s2i` | `#ffd6be` | `#7a3a14` |
| `--s3` / `--s3i` | `#c6ebd8` | `#1d5a3c` |
| `--s4` / `--s4i` | `#fbe7a1` | `#6b5208` |
| `--s5` / `--s5i` | `#e3d7ff` | `#4b3592` |
| `--s6` / `--s6i` | `#ffd3dc` | `#7d2240` |
| `--s7` / `--s7i` | `#c2ecee` | `#165a5e` |
| `--s0` | `#eef1f5` | muted text |

In dark Catppuccin themes (frappé, macchiato, mocha) subject backgrounds are derived via `color-mix(in srgb, ctp-color 34%, ctp-base)` and ink is set to `ctp-text` for readability.

### Neutral

- **Navy Ink** (`#1f2a3d`): Primary body text, headings.
- **Slate Muted** (`#56627a`): Labels, section titles, secondary information.
- **Faint** (`#69748a`): Placeholders, subtle hints.
- **Chevron** (`#8b95a7`): Chevron icons, subject-block default outlines.
- **Border** (`#cdd5e1`): Card and input borders.
- **Border Soft** (`#e0e5ed`): Hover borders, subtle dividers.
- **Line** (`#e8ecf2`): Row separators, ruled lines.

### Catppuccin Themes

Four palettes ship with the app: latte (light), frappé, macchiato, mocha (dark). "Auto" follows the OS dark-mode preference. Each provides `--ctp-*` tokens covering base, mantle, crust, surface0–2, text, subtext0–1, overlay0–2, and all 14 accent hues. Dark themes derive surface, border, shadow, accent, and subject tokens from the palette; classic theme uses its own hardcoded values.

**The 14 Accent Swatches:** rosewater, flamingo, pink, mauve, red, maroon, peach, yellow, green, teal, sky, sapphire, blue, lavender. Light accents on latte require dark text for legibility (rosewater, flamingo, peach, yellow, green, teal, sky, sapphire).

**The One Accent Rule.** The primary accent is used on ≤10% of any given screen. Its rarity is the point — it should always draw the eye to a single action.

**The Ink-on-Pastel Rule.** Subject blocks always pair a pastel background with a dark ink (`--si` token). Never use light ink on a pastel background.

**The Dot Ramp Rule.** Keep the status dot ramp to exactly four states plus outline: outline = to do, amber = sent, green = paid, red outline = late. Never add a fifth state.

## Typography

**Font stack:** `"Segoe UI Variable Text", "Segoe UI", system-ui, -apple-system, Roboto, sans-serif` — Segoe UI Variable Text is the primary face; the stack falls back through system UI fonts to Roboto on Android. `-webkit-font-smoothing: antialiased` is applied to the body.

**Character:** Segoe UI Variable is a clean, legible sans-serif stack native to Windows. Its generous x-height and open counters make it well-suited to long typing sessions. The invoice paper uses Arial — a contrasting but neutral serif-adjacent fallback.

### Hierarchy

| Role | Size | Weight | Line height | Usage |
|------|------|--------|-------------|-------|
| Display | 30px | — | 1.15 | H1: editor page title |
| Headline | 18px | — | 1.3 | H2: section titles |
| Title | 15px | — | 1.45 | H3: sub-section labels |
| Body | 15px | 400 | 1.45 | Main content, inputs |
| Label | 13px | 600 | — | Input field labels |
| Sub | 14px | — | — | Secondary information |
| Chip / Subject block | 12px | 800 | 1.35 | Subject codes, tags |
| Tab count / Railgroup | 12px | 700 | — | Numeric badges |
| Kbd | 12px | 600 | — | Keyboard shortcuts |
| Small / hint | 13.5–14px | 400–600 | — | Help text, footnotes |
| Summary total | 38px | 700 | — | Grand total display |

**Subject blocks** use `letter-spacing: .04em` and weight 800 for instant recognition. Tabular-nums (`font-variant-numeric: tabular-nums`) on invoice numbers and numeric values. The summary total uses `letter-spacing: -.02em` for a tighter, more authoritative appearance.

**The Invoice Paper Rule.** `.paper` uses Arial, Liberation Sans, or Helvetica at 10.5pt, line-height 1.18, color `#000` — independent of the app's typeface or theme. The closing/greeting line uses `"Segoe Script", "Lucida Handwriting", "Brush Script MT", cursive` at italic, bold, 10.5pt.

**The Segoe Rule.** Segoe UI Variable Text is the canonical face. Never substitute system display faces like Cascadia Code or SF Pro.

## Layout

**Page grid.** Two-column CSS Grid: a 236-pixel left rail and a fluid center area (`minmax(0,1fr)`). The rail is sticky (`position: sticky; top: 0`) with `height: 100vh` and its own scrollbar. The editor view uses a second grid: fluid editor area plus a 400–640-pixel right aside (`clamp(400px, 37vw, 640px)`), also sticky and 100vh tall.

**The rail.** A 12-pixel-padded left rail contains: the brand bar (icon + name), navigation tabs (three screens), a month group label, the student list, and a saved-status indicator pinned to the bottom via `margin-top: auto`.

**Cards.** Cards are full-width within their container, with 14px border radius and a soft 1px border. The card body padding is 18px horizontal and 20px vertical. Cards use a consistent `--border-soft` border that darkens on hover.

**The timetable grid (`.tt`).** The month-at-a-glance is a 8-column grid: a 38px week-number column plus 7 day columns. Lesson cells have a dynamic height (`clamp(34px, 4.8vh, 44px)`) and use subject-block colours. The current day is outlined with a 1.5px accent ring.

**Lesson lines.** Each lesson renders as a single row with a 5-column grid: 150px (date) + 128px (subject) + 1fr (topic) + 60px (actions) + 36px (menu). Inputs have transparent borders until hover, then show `--border-soft`.

**Settings grid.** A 220px settings navigation + fluid content area. Student cards expand in-place to a full-width detail form (`grid-column: 1 / -1`) when opened.

**Breakpoint (1080px).** Below 1080px the rail collapses to a top bar (horizontal tabs), the editor stacks vertically, and all multi-column grids become single-column.

**The Ruled-Line Rule.** The `--line` bottom border only appears on row hover, never on every cell. Rows stay borderless until the user interacts.

## Elevation & Depth

Shadows are subtle and low-opacity; the app prefers soft borders and colour contrast for separation.

### Shadow Vocabulary

- **Shadow** (`0 1px 2px rgba(31,42,61,.06)`): Active settings nav button. Lightest elevation.
- **Lift** (`0 10px 30px rgba(31,42,61,.14)`): Welcome card, dialogs, menus, toasts, expanded student card.
- **Paper Shadow** (`0 10px 28px rgba(31,42,61,.14)`): The invoice preview only. The only shadow on the A4 preview.

Dark themes increase shadow density: `--shadow` becomes `0 1px 3px rgba(0,0,0,.25)`, `--lift` becomes `0 12px 32px rgba(0,0,0,.4)`, `--paper-shadow` becomes `0 6px 28px rgba(0,0,0,.45)`. The latte theme overrides with a lighter lift: `0 10px 28px rgba(76,79,105,.2)`.

**The Paper Shadow Rule.** The `--paper-shadow` is the only shadow on the A4 preview. All other cards use `--lift` or `--shadow`.

The invoice print media query removes all shadows (`box-shadow: none`), sets body and html to white, and hides the rail, editor, aside panels, menus, toasts, modals, emoji picker, and tour overlay.

## Shapes

**Border radius scale.** The app uses a small, consistent radius system:

| Element | Radius |
|---------|--------|
| Cards | 14px |
| Dialogs | 16px |
| Buttons | 9px |
| Inputs / Selects | 9px |
| Rail tabs / Student buttons | 9px |
| Logo tiles | 3px |
| Subject blocks | 6px |
| Chips | 7px |
| Scrollbar thumb | 10px |
| Tour hole | 12px |
| Kbd | 5px |

**Status dot.** A 10px circle (`border-radius: 50%`) with a 2px border. States: outline for to-do (border `--chevron`), half-fill for draft (gradient from `--accent` to transparent on the left half), solid amber for sent/pending, solid green for paid, outline red for late.

**Logo.** Four 2px-gap tiles in a 2×2 grid (`width: 22px; height: 22px`), each with a 3px border radius, filled with subject-block colours 1–4.

## Components

### Buttons

- **Primary:** Accent background (`--accent`), white text (`--accent-text`), 9px radius, 8px×14px padding, minimum 38px height. On hover: accent background darkens to `--accent-hover`.
- **Big:** Same as primary but 48px height, 12px×20px padding, 11px radius — used for the main Save PDF action.
- **Small:** Transparent background, muted text colour, 9px radius, 8px×14px padding. Used for secondary actions.
- **Quiet:** Even more subdued than small — faint text, no border — used for tertiary links.
- **Segmented pill:** A `--surface-3` container (11px radius) with 3px inner padding; active pill is white with a subtle shadow.

### Cards / Containers

- **Corner Style:** 14px radius.
- **Background:** Pure white (`--surface`).
- **Border:** 1px `--border-soft` that darkens to `--border` on hover.
- **Internal Padding:** 18px×20px 20px (top×horizontal×bottom).
- **Expanded student card:** Full grid width, lift shadow, border to `--border`.

### Inputs / Fields

- **Style:** 9px radius, 8px×11px padding, 40px minimum height, 1px `--border` border, `--input-bg` background.
- **Focus:** 2px `--focus` outline at 0 offset, border switches to `--accent`.
- **Inline editor inputs:** Transparent borders until hover, underlined with a dotted chevron line.
- **Lit animation:** On input, the field flashes an accent-soft tint (35% input-bg inset) for 1.6 seconds.

### Navigation

- **Rail tabs:** Full-width buttons with 9px radius, 9px×12px padding, 40px minimum height. Active tabs use the accent-soft background and accent text. Icons and labels are left-aligned with a 12px gap.
- **Tab count badge:** Muted text, 12px size, weight 700, positioned on the right.

### Subject Block (Signature Component)

- **Style:** Inline block with `font-size: 12px`, weight 800, `letter-spacing: .04em`, `line-height: 1.35`. Background is the subject colour token (e.g. `--s1`), text is the matching ink (e.g. `--s1i`). Border radius 6px, padding 3px×8px.
- **Neutral variant:** Uses the faint background (`--s0`) and muted text. Never uses light ink on a pastel background.
- **Timetable cell:** Interactive button in the month grid; on hover shows a 2px focus ring (`--focus`). Today's cells get an inset 1.5px accent border and accent-coloured text at weight 700. Moved cells are outlined with a dashed accent stroke. Away (cancelled) cells are at 55% opacity with a line-through.

### Status Dot

- **Size:** 10px × 10px circle, 2px border.
- **States:** Outline = to do; half-fill gradient (left half, `--accent` to transparent) = draft; solid amber = sent / waiting; solid green = paid; outline red = late.
- **Label:** 14px muted text, 8px gap from dot.

### Settings Student Card

- A details/summary element with 14px radius and soft border. The summary shows the student name (17px weight 700), level (14px muted), and a short-code badge (12.5px weight 700). When open, the card spans full grid width, expands padding, and shows a bordered bottom. The detail grid uses an auto/1fr two-column layout with muted labels and right-aligned bold values.

### Toast

- A dark notification bar (`--toast-bg` ink, `--toast-text` white) at the bottom center, 11px×18px padding, 12px radius. Slides up on appearance and fades out. Actionable toasts include an inline button with transparent background and inherit text colour.

### Emoji Picker

- A fixed-position popover (332px wide) with 12px radius, lift shadow, and an 8-column emoji grid (36px height cells). Category buttons at 32px minimum height with 6px radius. Searches by keyword; tracks 24 recent emojis.

## Do's and Don'ts

### Do:
- **Do** use the cool white ground (`#f6f8fb`) for the app body and pure white (`#fff`) for card surfaces. The PDF paper is always white (`#fff`) with black ink (`#000`), never themed.
- **Do** derive all component colours from CSS variables — never paste raw hex values into component styles.
- **Do** use subject blocks that pair a pastel background with a dark ink (`--si` token). Never use light ink on a pastel background.
- **Do** keep the status dot ramp simple: outline = to do, amber = sent, green = paid, red outline = late. Never add a fifth state.
- **Do** use the accent colour for a single action family: primary buttons, active tabs, focus outlines, and the draft half-dot.
- **Do** match label font-size (13px, weight 600, muted colour) to input fields (15px, weight 400, full-colour text).
- **Do** use the timetable grid for the month-at-a-glance: 7-day columns, subject-block coloured cells, and a 38px week-number gutter.
- **Do** use the `--paper-shadow` only on the A4 preview; all other cards use `--lift` or `--shadow`.

### Don't:
- **Don't** use the accent colour for body text or headings — its rarity is the point.
- **Don't** put borders on every lesson row — the `--line` bottom border only appears on row hover, never on every cell.
- **Don't** theme the invoice paper — it is fixed black-and-white A4 (`Arial` at 10.5pt, `#000` on `#fff`), independent of the app theme.
- **Don't** add a fifth status dot state to the ramp.
- **Don't** use system display faces (e.g. `Cascadia Code`, `SF Pro`) — Segoe UI Variable Text is the canonical face.
