---
name: Chest Counter
description: A glanceable chest count pinned over Fortnite, and a quiet settings window for tuning it and reading the treasure hunt.
colors:
  # Dark theme: the default (:root and body[data-theme='dark']). Components reference these roles;
  # Midnight and Storm reassign the same roles (prefixed keys below) through body[data-theme].
  bg-0: "#1e1f22"
  bg-1: "#2b2d31"
  bg-2: "#313338"
  bg-3: "#393b41"
  bg-4: "#45474e"
  line: "#3e4047"
  text: "#f2f3f5"
  text-2: "#b5bac1"
  text-3: "#959ba4"
  accent: "#5865e8"
  accent-hi: "#4955d4"
  accent-light: "#a3abff"
  switch-off: "#72767e"
  bar: "rgb(24 25 28)"
  # Midnight theme
  midnight-bg-0: "#08090d"
  midnight-bg-1: "#0f1117"
  midnight-bg-2: "#15181f"
  midnight-bg-3: "#1d2029"
  midnight-bg-4: "#282c37"
  midnight-line: "#242833"
  midnight-text: "#eef1f6"
  midnight-text-2: "#aeb6c4"
  midnight-text-3: "#8b94a5"
  midnight-accent: "#2f6fdb"
  midnight-accent-hi: "#2660c4"
  midnight-accent-light: "#8cbcff"
  midnight-switch-off: "#5b6372"
  midnight-bar: "rgb(10 12 18)"
  # Storm theme
  storm-bg-0: "#16121d"
  storm-bg-1: "#1f1a28"
  storm-bg-2: "#262031"
  storm-bg-3: "#30293c"
  storm-bg-4: "#3c3449"
  storm-line: "#3a3247"
  storm-text: "#f4f1f9"
  storm-text-2: "#c0b7cf"
  storm-text-3: "#9e94b1"
  storm-accent: "#8a55f0"
  storm-accent-hi: "#7843dc"
  storm-accent-light: "#c9adff"
  storm-switch-off: "#6d6480"
  storm-bar: "rgb(22 16 32)"
  # Shared by every theme
  good: "#2fb36b"
  wait: "#e3a43a"
  bad: "#d83c40"
  bad-text: "#ff8f91"
  white: "#ffffff"
  bar-label: "rgb(255 255 255 / 0.78)"
  bar-divider: "rgb(255 255 255 / 0.16)"
  # Chest-kind data series (Stats report only; set in src/renderer.ts)
  kind-normal: "#d9d4c7"
  kind-rare: "#5aa9ff"
  kind-spirit: "#b57bff"
  kind-poster: "#ff7ac6"
  kind-buried: "#c99a5b"
  kind-other: "#7c8494"
typography:
  display:
    fontFamily: "Segoe UI Variable Display, Segoe UI, system-ui, sans-serif"
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1
    fontFeature: '"tnum"'
  figure:
    fontFamily: "Segoe UI Variable Display, Segoe UI, system-ui, sans-serif"
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1
    fontFeature: '"tnum"'
  figure-bar:
    fontFamily: "Segoe UI Variable Display, Segoe UI, system-ui, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1
    fontFeature: '"tnum"'
  headline:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.25
  title:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
  button:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.4
  body-sm:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
  caption:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.4
  label:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: "0.04em"
  label-bar:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.08em"
  mono:
    fontFamily: "Cascadia Mono, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.3
rounded:
  xs: "2px"
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "10px"
  pill: "12px"
  round: "50%"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  row: "14px"
  lg: "16px"
  xl: "20px"
  section: "32px"
  gutter: "36px"
components:
  window:
    backgroundColor: "{colors.bg-2}"
    rounded: "{rounded.xl}"
    width: "880px"
    height: "660px"
  side-nav:
    backgroundColor: "{colors.bg-1}"
    width: "196px"
    padding: "16px 10px 12px"
  nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.text-2}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: "36px"
    padding: "0 10px"
  nav-item-active:
    backgroundColor: "rgb(255 255 255 / 0.1)"
    textColor: "{colors.white}"
  content-column:
    backgroundColor: "{colors.bg-2}"
    padding: "0 36px 36px"
    width: "600px"
  setting-row:
    textColor: "{colors.text}"
    typography: "{typography.title}"
    padding: "14px 0"
  button:
    backgroundColor: "{colors.bg-4}"
    textColor: "{colors.text}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: "32px"
    padding: "0 16px"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.white}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: "32px"
    padding: "0 16px"
  button-primary-hover:
    backgroundColor: "{colors.accent-hi}"
  button-danger:
    backgroundColor: "transparent"
    textColor: "{colors.bad-text}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: "32px"
    padding: "0 16px"
  button-danger-solid:
    backgroundColor: "{colors.bad}"
    textColor: "{colors.white}"
  button-icon:
    backgroundColor: "transparent"
    textColor: "{colors.text-3}"
    rounded: "{rounded.md}"
    size: "32px"
  switch:
    backgroundColor: "{colors.switch-off}"
    rounded: "{rounded.pill}"
    width: "40px"
    height: "24px"
  switch-on:
    backgroundColor: "{colors.accent}"
  slider:
    backgroundColor: "{colors.bg-4}"
    rounded: "{rounded.sm}"
    height: "8px"
  key-cap:
    backgroundColor: "{colors.bg-0}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    width: "170px"
    height: "34px"
  text-input:
    backgroundColor: "{colors.bg-0}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: "36px"
    padding: "0 12px"
  theme-card:
    backgroundColor: "{colors.bg-1}"
    rounded: "{rounded.lg}"
    padding: "8px"
  theme-card-hover:
    backgroundColor: "{colors.bg-3}"
  stat-tile:
    backgroundColor: "{colors.bg-1}"
    textColor: "{colors.text}"
    typography: "{typography.figure}"
    rounded: "{rounded.lg}"
    padding: "12px 12px 12px 14px"
  chance-meter:
    backgroundColor: "{colors.bg-4}"
    rounded: "{rounded.xs}"
    height: "4px"
  prize-tile:
    backgroundColor: "{colors.bg-1}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: "8px 8px 10px"
  prize-tile-hover:
    backgroundColor: "{colors.bg-1}"
  found-check:
    backgroundColor: "{colors.good}"
    textColor: "{colors.white}"
    rounded: "{rounded.round}"
    size: "22px"
  chip:
    backgroundColor: "rgb(255 255 255 / 0.08)"
    textColor: "{colors.text-2}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  chip-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.white}"
  treasure-hour-banner:
    backgroundColor: "{colors.bg-1}"
    rounded: "{rounded.lg}"
    padding: "12px 14px"
  danger-zone:
    backgroundColor: "transparent"
    rounded: "{rounded.lg}"
    padding: "16px 18px"
  dialog:
    backgroundColor: "{colors.bg-2}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.xl}"
    padding: "20px 20px 16px"
    width: "420px"
  overlay-bar:
    backgroundColor: "{colors.bar}"
    textColor: "{colors.white}"
    typography: "{typography.display}"
    rounded: "{rounded.xl}"
    padding: "0 8px 0 14px"
    width: "340px"
    height: "62px"
  overlay-bar-history:
    height: "82px"
  overlay-bar-label:
    textColor: "{colors.bar-label}"
    typography: "{typography.label-bar}"
---

# Design System: Chest Counter

## Overview

**Creative North Star: "The Quiet Ledger"**

Chest Counter is two surfaces under one system: a slim bar pinned over a moving game, and an 880 × 660 settings window opened between matches. The window plays the category standard straight. The user chose it on purpose, with Discord's settings screen as the quality bar: a darker rail of tabs on the left, one content column of plain rows divided by hairlines, and one accent per theme. It reads like a ledger. Every row is a line item, every count is set in the display cut with tabular figures, and nothing is decorated unless it is a count, a choice or a state.

Density is calm and moderate: 14px body, 15px row titles, 36px gutters, 14px between a row and its hairline. Colour comes in greys stepped by tone (wells darker than the rail, the rail darker than the content ground) plus a single accent. Green appears only when something is found or live. The user's complaints about the previous look (no identity, gold everywhere, card on card, too much text) are the confirmed rejections. Gold is gone from the chrome, panels never nest, and detail waits behind a one-line disclosure.

The bar is the ledger's running total: white figures over the game. A four-way text shadow keeps it readable at 0% background. It stays still because the see-through window is redrawn over the game, and main.ts sizes it to fixed heights. The bar follows the theme only through its tint and its lifted accent.

**Key Characteristics:**
- A left rail of four tabs and one hairline-divided column: the settings-screen canon, played at full fidelity.
- Three themes on one structure: Dark (indigo), Midnight (blue), Storm (violet). Only the colour roles change.
- One accent per theme; green only for found and live; red only for destructive actions and failures.
- Counts in Segoe UI Variable Display, bold, tabular; words in Segoe UI Variable Text.
- Flat: depth comes from grey steps; the confirm dialog is the only thing that floats.
- 10px windows, 8px panels, 6px controls; thin bars round to half their height.
- The overlay bar reads at 0% background and moves only to announce a counted chest.

## Colors

Neutral greys in tonal steps carry everything; one accent per theme marks what is chosen, on, or primary.

### Primary
- **Settings Indigo** (#5865e8, Dark), **Night Blue** (#2f6fdb, Midnight), **Storm Violet** (#8a55f0, Storm): the theme's one accent (`accent`). It fills on-switches, primary buttons, the slider and chance-meter fills, the picked theme's ring, the "Now" chip, today's column in the 7-day chart, and the live Treasure Hour banner (mixed 22% into the rail grey). Text on it is always white.
- **Pressed Indigo / Deep Night Blue / Deep Storm Violet** (`accent-hi`: #4955d4, #2660c4, #7843dc): the hover state of a primary button and the Lock button on the bar.
- **Overlay Periwinkle / Overlay Sky / Overlay Lilac** (`accent-light`: #a3abff, #8cbcff, #c9adff): the accent lifted for dark grounds and for the game behind the bar. It is used for focus outlines, the "+1" pop and the match-number flash, the dashed outline while the bar is being moved, and the text of a key cap that is listening.

### Status (shared by all themes)
- **Found Green** (#2fb36b): a prize found in a replay (2px ring and check badge), the live dot in the rail, the ear dot on the bar while counting, and a status line that is working.
- **Waiting Amber** (#e3a43a): waiting states (live counting on but not yet counting) and the warning badge on the bar when the last replay could not be read.
- **Stop Red** (#d83c40): fills only: error dots, the ear dot when not counting, the solid destructive button.
- **Coral Warning** (#ff8f91): red as text on the greys. Used for error lines, the outline destructive button and its ring, the "−1" pop, and the danger-zone frame at 40%.

### Neutral
Each theme sets the same roles. Components name the role, never the hex.

| Role | Dark (Graphite) | Midnight (Ink) | Storm (Plum) | Where |
|---|---|---|---|---|
| `bg-0` Well | #1e1f22 | #08090d | #16121d | Recessed: inputs, key caps, file path, prize-art wells, scrollbar thumb |
| `bg-1` Rail | #2b2d31 | #0f1117 | #1f1a28 | Side rail, and object panels: stat tiles, prize tiles, theme cards, banner, the live-counting subgroup |
| `bg-2` Ground | #313338 | #15181f | #262031 | Content column, window, dialog |
| `bg-3` Hover | #393b41 | #1d2029 | #30293c | Hover on a tile or theme card |
| `bg-4` Control | #45474e | #282c37 | #3c3449 | Neutral buttons, empty slider and meter tracks |
| `line` Hairline | #3e4047 | #242833 | #3a3247 | 1px dividers between rows, key-cap edge |
| `text` | #f2f3f5 | #eef1f6 | #f4f1f9 | Titles, values, figures |
| `text-2` | #b5bac1 | #aeb6c4 | #c0b7cf | Nav labels, section headings, status lines, disclosure text |
| `text-3` | #959ba4 | #8b94a5 | #9e94b1 | Sub-titles, notes, hints, placeholders, icon buttons |
| `switch-off` | #72767e | #5b6372 | #6d6480 | Off switch track, idle dots |
| `bar` Tint | rgb(24 25 28) | rgb(10 12 18) | rgb(22 16 32) | The bar's background, at the user's opacity (0–100%) |

The bar's own neutrals are fixed whites rather than theme greys: **Bar Label White** (`bar-label`, 78%) for MATCH / SESSION / TOTAL, **Bar Rule White** (`bar-divider`, 16%) for the 1px rules between the numbers, and pure white for the figures. Overlays on the greys use a white-alpha ladder: 5% nav hover, 6% icon-button hover and fact chips, 8% chips, 10% the active nav item, 14% the gear's hover on the bar.

### Chest-kind series (data only)
**Bone** (#d9d4c7) normal, **Rare Blue** (#5aa9ff) rare, **Spirit Violet** (#b57bff) spirit, **Poster Pink** (#ff7ac6) spirit posters, **Buried Earth** (#c99a5b) buried, **Slate** (#7c8494) other. They appear only in the Stats report: in the split chest-kinds bar and its legend swatches. They are not UI colours.

### Named Rules
**The One Accent Rule.** Each theme has exactly one accent, and only the accent says "chosen, on, or primary". A second hue in the chrome is a bug.

**The Green Means Got It Rule.** Green is reserved for a found prize and a live, working state. Never use it for a button, a decoration, or a positive-sounding number.

**The Theme Roles Rule.** Components read `bg-*`, `text-*`, `line` and `accent*`; they never hold a theme's hex. The theme picker's preview swatches are the single exception. They copy each theme's `bg-1`, `bg-2` and `accent`, so change them together.

## Typography

**Display Font:** Segoe UI Variable Display (with Segoe UI, system-ui)
**Body Font:** Segoe UI Variable Text (with Segoe UI, system-ui)
**Label/Mono Font:** Cascadia Mono (with Consolas), only for the OBS file path

**Character:** Windows' own interface face, used straight because the category standard is the commitment. The contract pins it, and the app's CSP allows no remote fonts. The Display optical cut is reserved for counted figures, which makes the numbers the loudest thing on every surface.

### Hierarchy
- **Display** (700, 32px, line-height 1, tabular): the Match number on the bar.
- **Figure** (700, 24px, line-height 1, tabular): the five stat tiles. Variants of the same voice: Session and Total on the bar (22px), the last-match chest count in Counting (30px), and the "+1" pop (14px).
- **Headline** (700, 20px, line-height 1.25): the tab title ("Counting", "Display"), or on Stats the week ("Week 4 · Oscar Arrives", the week number and a grey middle dot inline). The confirm dialog's title is the same voice at 18px.
- **Title** (600, 15px): a setting row's name. Key-binding labels use 500, the brand in the rail uses 700, and rows inside the live-counting subgroup step down to 14px.
- **Body** (400, 14px, line-height 1.4): default text, chance names, table rows, dialog copy. Buttons use the same size at 500. Disclosed paragraphs cap at 62ch.
- **Body small** (400, 13px): sub-titles, notes, status lines, disclosure summaries, the rail's live pill.
- **Caption** (600, 12px): stat-tile labels, chips, sub-block labels ("Chest kinds", "Last match"). At 400 the same size serves slider end labels, day names and stat-tile footnotes.
- **Label** (700, 12px, 0.04em, uppercase, `text-2`): section headings inside a tab ("REPLAYS", "THEME", "YOUR CHANCES").
- **Bar label** (700, 11px, 0.08em, uppercase, 78% white): MATCH / SESSION / TOTAL and the history row's LAST / AVG.

### Named Rules
**The Counted Figures Rule.** Only counted figures wear the Display cut, always bold and tabular. Every other number (percentages, table values, key names) stays in the Text cut, with tabular figures wherever numbers line up.

**The Caps Are Headings Rule.** Uppercase with tracking appears in exactly two places: a tab's section headings and the bar's labels. Each heads the content directly below it. Nothing else is set in caps.

## Layout

**Settings window.** Fixed 880 × 660, frameless and transparent, drawn as one rounded panel. On the left is a 196px rail holding the brand and version, four nav items (36px tall, 2px apart), and the live pill pinned to the foot. On the right, a 44px header carries only the close button, right-aligned, and doubles as the drag region. Below it the scroll area has 36px side and bottom gutters, a stable scrollbar gutter, and a thin themed scrollbar (a `bg-0` thumb inset 3px in the ground colour). The settings tabs hold a single column capped at 600px. Stats uses the full width.

**Rhythm.** A tab title has 20px below it. A section heading has 32px above and 8px below, so more space sits above a heading than below it. Rows take 14px top and bottom, with 4px at the top of a group. Binding rows take 10px. The footer and the danger zone sit 36px clear of the content above. Gaps inside a row are 16px between text and control, 8px between control siblings, and 2px between a title and its sub-title.

**Stats.** The order is the week headline and countdown line, the Treasure Hour banner, then five stat tiles in equal columns (8px gaps). Next, two columns (36px apart) put the chances on the left and the report on the right (kinds, table rows, last 7 days). Last comes the collection: a heading per week, then five equal prize tiles (10px gaps).

**No breakpoints.** Both windows are fixed-size. Only the bar's width adapts. It starts at 340px and hugs its numbers between 300px and 900px, keeping the edge it was placed against.

**The bar.** A two-row grid: every label on row 1, every figure on row 2, so labels share one line and figures one baseline however wide Match grows. Columns are separated by 1px rules that run through both rows. The status icon and the settings button take a final flexible column and sit at the right edge. Heights are fixed in main.ts: 62px plain, 82px with the history row, plus 30px while the bar is unlocked for moving (the move row).

## Elevation & Depth

The system is flat and tonal. Depth comes from the grey ladder: wells (`bg-0`) are recessed below the rail and object panels (`bg-1`), which sit below the content ground (`bg-2`). Hover lifts a tile one step (`bg-3`). Outlines are inset rings drawn with box-shadow, not borders, and they mean state, not height: 2px accent for a picked theme or a focused field, 2px green for a found prize, 1px hairline on a key cap. Real shadows are few and always offset and soft.

### Shadow Vocabulary
- **Dialog lift** (`box-shadow: 0 16px 40px rgb(0 0 0 / 0.5)`, over a 60% black scrim): the confirm dialog, the one surface that floats.
- **Knob** (`box-shadow: 0 1px 2px rgb(0 0 0 / 0.3)`): the switch knob. The slider thumb uses `0 1px 3px rgb(0 0 0 / 0.4)`.
- **Badge on art** (`box-shadow: 0 2px 6px rgb(0 0 0 / 0.45)`): the check badge sitting on prize art.
- **Window edge** (`box-shadow: inset 0 0 0 1px rgb(255 255 255 / 0.06)`): separates the frameless window from the desktop. The bar's edge is the same ring at 12% of its background opacity, so it vanishes at 0%.
- **Bar legibility** (`text-shadow: -1px 0 1px rgb(0 0 0 / 0.75), 1px 0 1px rgb(0 0 0 / 0.75), 0 -1px 1px rgb(0 0 0 / 0.75), 0 1px 3px rgb(0 0 0 / 0.9)`, plus `filter: drop-shadow(0 0 1px rgb(0 0 0 / 0.95)) drop-shadow(0 1px 2px rgb(0 0 0 / 0.8))` on icons): this is not depth. It is the outline that keeps white figures readable over any frame of the game.

### Named Rules
**The Flat Window Rule.** Panels never cast shadows and never nest. A `bg-1` panel sits only on the `bg-2` ground. Only the dialog floats.

**The Zero Percent Rule.** Everything drawn on the bar must stay readable with its background at 0% over a bright scene. Text is white with the bar shadow, and icons carry the icon shadow. Theme greys never appear on the bar.

## Shapes

Gentle, consistent corners. Windows, the bar and the dialog round at 10px. Panels (stat tiles, prize tiles, theme cards, the banner, the live-counting subgroup, the danger zone) use 8px. Controls (buttons, inputs, key caps, the file path) use 6px. Small chips, fact chips, prize-art wells and theme previews use 4px. The switch is a full pill (24px tall, 12px radius), and dots, knobs and check badges are circles. Lines come in one weight: 1px hairlines between rows, and no outer border on any panel. Icons come from one authored line set on a 24px grid. They use round caps and joins, a 1.9 stroke (2.1 to 3 at small sizes or over the game), draw in the colour of the text around them, and are 18px by default.

**The Half-Height Rule.** A thin bar rounds to half its height: the chance meter (4px, 2px radius), the slider track (8px, 4px), the chest-kinds bar (8px, 4px), the update bar (6px, 3px).

## Components

### Side Navigation
A dark rail that shows where every setting lives at once.
- **Structure:** 196px rail on `bg-1`. The brand sits on top (15px bold "Chest Counter" with a 12px `text-3` version). Below it are four items: Counting, Controls, Display, Stats, each an 18px line icon plus label. The live pill is pinned to the foot.
- **Item:** 36px tall, 10px side padding, 10px icon gap, 6px radius, `text-2` on transparent.
- **Hover / Active:** hover lays a 5% white wash and brightens to `text`. Active lays a 10% white wash with white text. The accent never marks navigation.
- **Live pill:** an 8px dot plus 13px `text-2` label ("Live", "Live off"). The dot is green when counting, amber when waiting, and `switch-off` when off.

### Setting Rows
The ledger line: plain rows on the content ground, divided by hairlines.
- **Row:** a 15px/600 title with at most one 13px `text-3` sub-title, and the control at the right edge, 16px clear. A 1px `line` hairline sits between rows, never around them. 14px vertical padding.
- **Whole-row target:** a switch row is one label, so clicking anywhere on it toggles the switch.
- **Subgroup:** the two live-counting methods sit in one `bg-1` panel (8px radius, 16px side padding) under their parent switch, with hairlines between them. The panel dims to 50% when the parent is off.
- **Status line:** an 8px dot plus 13px `text-2` text. It turns Coral Warning when the state is bad.
- **Disclosure:** "How it works" in 13px `text-3` with a 14px chevron that turns 90° on open (0.15s). The paragraph inside is 13px `text-2`, 62ch, indented 18px.

### Switch
- **Shape:** 40 × 24 pill track, 18px white knob inset 3px, travelling 16px.
- **Color:** off is the `switch-off` track; on is the accent track.
- **Knob glyph:** the knob carries a 10px masked glyph in the track's colour, a check when on and a cross when off. The state reads without colour.
- **Motion:** knob and glyph slide together over 0.18s on the expo ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`); the track colour fades in 0.15s.
- **Disabled:** 50% opacity.

### Slider
- **Track:** 8px, 4px radius, filled with the accent up to the knob and `bg-4` after it (a hard stop, not a gradient).
- **Thumb:** 18px white circle with the knob shadow.
- **Head and ends:** the name sits on the left and its value on the right (13px `text-2`, tabular: "45 %", "Normal"). Optional end labels go below in 12px `text-3` ("Fewer false alarms" / "Catch more chests").

### Buttons
- **Shape:** gently curved (6px), 32px tall, 16px side padding, 500 weight, 6px icon gap.
- **Neutral:** `bg-4` with `text`; hover mixes 20% white into the grey.
- **Primary:** the accent with white text; hover moves to `accent-hi`. One per view at most (Update, Lock on the bar).
- **Destructive:** outlined in Coral Warning (1px inset ring, coral text) at rest; hover fills Stop Red with white text. The dialog's confirming button is filled from the start, and its hover darkens 15%.
- **Icon:** 32px square, transparent, `text-3`; hover lays a 6% white wash and brightens to `text`.
- **Text link:** 13px `text-3`; used only for "Reset all settings", whose hover turns coral and underlines (3px offset).
- **Focus / Disabled:** a 2px `accent-light` outline at 2px offset; disabled is 45% opacity.

### Key-Binding Caps
- **Row:** a 15px/500 action name, then the cap at the right; 10px vertical padding with hairlines between rows.
- **Cap:** at least 170 × 34, on the `bg-0` well, 600 weight, 1px hairline inset ring. Hover strengthens the ring to `text-3`.
- **Listening:** the text turns `accent-light` with a 2px accent inset ring ("Press a key…").
- **Controller rows** add a 32px clear (×) icon button after the cap.

### Inputs
- **Style:** 36px tall, `bg-0` well, 6px radius, 12px side padding, no border; placeholder in `text-3`.
- **Focus:** no outline; a 2px accent inset ring instead.
- **Pairing:** a field always sits with its neutral action button (96px minimum) on the right.

### Theme Picker
- **Layout:** three equal cards, 12px apart.
- **Card:** `bg-1`, 8px radius, 8px padding. Hover lifts to `bg-3`; the picked card wears a 2px accent inset ring.
- **Preview:** a 64px miniature of the window (4px radius, 1px white-10% inner edge). A 28% rail strip in the theme's `bg-1`, a body in its `bg-2`, and two 6px bars: a grey line at 72% and an accent line at 40%. The name sits below at 14px, left-aligned.

### Stat Tiles
- **Layout:** five equal tiles in one row, 8px apart.
- **Tile:** `bg-1`, 8px radius, 12px padding (14px on the left). A 12px/600 `text-2` label, then the figure (24px Display, bold, tabular, 6px above), then an optional 12px `text-3` footnote ("+3 other modes", "1 per 65 chests"). Overflow ellipsizes; tiles never wrap.

### Chances Meters
- **Row:** the prize name, a 12px `text-3` likelihood word ("Very unlikely", "About even"), and the percent (600, tabular, right-aligned, 54px minimum), all on one baseline. A meter sits under them across the full width.
- **Meter:** 4px, 2px radius, `bg-4` track, accent fill to the chance. The fill keeps a 2px minimum so a near-zero chance still shows.
- **Report siblings:** the same quiet vocabulary. The chest-kinds bar is an 8px split with 2px gaps in the kind series, with a two-column legend of 8px swatches and counts right-aligned. Table rows are at least 40px, with a top hairline and the value right-aligned in `text`. The 7-day columns are 3px-radius bars at 50% accent, today in full accent, empty days in `bg-4`.

### Prize Collection Tiles
- **Head:** the week title (14px/600), a "Now" accent chip for the current week, and the found count on the right ("1 / 5", 13px `text-3`, tabular).
- **Tile:** five per row, 10px apart. `bg-1`, 8px radius, 8px padding (10px bottom). Square prize art in a 4px-radius `bg-0` well, the name at 13px/600, the kind at 12px `text-3`. Hover keeps `bg-1` and draws a 2px `bg-4` inset ring, so the grey hint text keeps its contrast.
- **Waiting:** the art sits greyscale at 60% brightness.
- **Found (in a replay):** a 2px Found Green inset ring and a 22px green circle with a white check (3 stroke), 13px from the top-right, with the badge shadow. The art is in full colour and the tile no longer clicks.
- **Ticked by hand:** the same check badge on `bg-4` with no ring, and the art in colour. Clicking unticks it.

### Treasure Hour Banner
- **At rest:** a `bg-1` panel (8px radius, 12 × 14px padding). A 16px bolt icon plus the 600-weight time ("Next Treasure Hour Sat 6:45 AM"), a 13px `text-2` hint ("In 5h 0m"), and a wrapping row of boost chips ("Outfit ×7.5"): 12px/600 `text-2` on 8% white, 4px radius.
- **Live:** the panel takes the accent mixed 22% into `bg-1`, the icon turns white, and the chips fill solid accent with white text.
- **Empty:** hidden.

### Danger Zone
- **Style:** a frame with no fill: a 1px Coral Warning inset ring at 40%, 8px radius, 16 × 18px padding, 36px below the content above.
- **Content:** the section heading in `text` (not grey) with its 13px note on the left, and the outlined destructive button on the right.

### Confirm Dialog
- **Character:** asks before anything is wiped. Cancel is the safe default and holds the focus.
- **Style:** a 60% black scrim over the window. A 420px panel on `bg-2`, 10px radius, 20px padding (16px bottom), with the dialog lift. The title is 18px/700 in sentence case, the body 14px `text-2`, and the buttons sit right-aligned 8px apart: neutral Cancel, then the solid destructive button.
- **Motion:** enters over 0.18s from 97% scale and 0 opacity on the expo ease-out.

### Overlay Bar (signature)
- **Character:** numbers first, read in a glance mid-fight.
- **Structure:** MATCH, SESSION, TOTAL in a label row over a figure row. Match is 32px, the others 22px, all bold Display and tabular. 1px rules at 16% white run between them, with 14px padding either side. At the right edge sit the status icon (17px headphones when listening, an eye when reading the screen) over a 6px dot (green when counting, Stop Red when not, with a 1px black ring), and the 30px settings button (85% white; hover lays a 14% white wash).
- **Background:** the theme's bar tint at the user's opacity, 10px radius, padding 0 8px 0 14px. The edge ring fades with the background.
- **History row (optional):** 12px/600 tabular. The LAST label is 11px caps at 65% white, the newest match is bold white, and AVG is pushed to the right.
- **Counting feedback:** the Match figure flashes `accent-light`, then returns to white over 0.4s. A "+1" (or coral "−1") with the counting method's icon rises 30px from the figure over 1.1s on the expo ease-out.
- **Moving:** a 2px dashed `accent-light` outline appears, plus a move row: a 12px hint, a 24px primary Lock button and a 24px hide (×) button.
- **Warning:** an amber warning icon appears when the last match's replay could not be read.
- **Cat mode:** a 30px cat with earphones replaces the status icon, and in the pop.

## Do's and Don'ts

### Do:
- **Do** put every new setting in a hairline-divided row: a 15px/600 title, at most one 13px `text-3` sub-title, and the control at the right edge.
- **Do** use the theme's accent, and only it, for selection, on-switches, primary buttons, meters, today's column and a live Treasure Hour.
- **Do** keep green for found prizes and live state, and red (Stop Red fills, Coral Warning text) for destructive actions and failures.
- **Do** set counted figures in Segoe UI Variable Display, 700, with tabular figures.
- **Do** reference theme roles (`bg-1`, `text-2`, `accent`) instead of hex values, so Dark, Midnight and Storm all follow.
- **Do** put detail behind a "How it works" disclosure rather than a paragraph under the row.
- **Do** draw everything on the bar in white with the bar shadow, and check it at 0% background over a bright scene.
- **Do** fit bar content inside 62px (82px with history, plus 30px for the move row); main.ts owns those heights.
- **Do** keep focus visible: a 2px `accent-light` outline at 2px offset, or a 2px accent inset ring on fields.

### Don't:
- **Don't** bring gold back into the chrome. Warm tones are limited to the amber waiting state and the chest-kind data series.
- **Don't** put a filled panel inside another filled panel. `bg-1` panels sit on the `bg-2` ground only.
- **Don't** add icon tiles or paragraph hints to setting rows; that is the shape this system replaced.
- **Don't** use gradients, glows or coloured halos. The slider's hard-stop fill is the only linear-gradient, and it reads as two flat colours.
- **Don't** animate anything continuously on the bar: the see-through window redraws over the game. Only the "+1" pop and the match-number flash move.
- **Don't** use theme greys for text on the bar; it sits over the game, not the window.
- **Don't** colour navigation or heading text with the accent; it means "on" or "chosen", not "here".
