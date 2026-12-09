# Local Switcher design system

Local Switcher’s look follows the original Switcher workspace: a quiet account sidebar, spacious account cards, and clear usage meters. Its only visual change is the Local Switcher ocean-blue, turquoise, and white palette. Everything here is implemented in [`styles.css`](styles.css); this page explains it. If the two ever disagree, `styles.css` wins and this page should be fixed.

## Principles

- **Quiet by default.** Colour carries meaning (active, usage, warnings), not decoration. Ocean blue and turquoise are the signature accents.
- **Flat.** Surfaces are separated by tone and 1px hairlines, not shadows or gradients.
- **Readable first.** Text and controls meet WCAG AA contrast in both themes, even where that means deviating from the reference palette.
- **The same on every system.** Fonts are bundled and the scrollbar is styled, so Windows, macOS and Linux look identical.
- **Follow the OS theme.** Light and dark switch with the system setting; there's no in-app toggle.
- **Keep the original workspace.** The sidebar, account cards, settings panel, tray, and usage layout remain compatible with the upstream Switcher behavior; branding and colors belong to Local Switcher.

## Logo

**Ocean Switch**: a deep ocean-blue rounded tile with turquoise and white arrows circling a clean center, representing local accounts trading places. The master is the vector [`assets/logo.svg`](assets/logo.svg), so the mark stays crisp in the desktop sidebar, documentation, and website.

| File | Use |
|---|---|
| `assets/logo.svg` | The Local Switcher mark on its rounded ocean-blue tile. Used by the desktop sidebar, README, and website |
| `assets/icon.png` | Raster icon used by Linux windows and notifications |
| `build/icon.ico`, `build/icon.icns`, `build/icons/` | Platform installer icons |

- **Platforms**: the installer icon files live under `build/`; `assets/icon.png` is used for Linux windows and notifications; `assets/tray*.png` and `assets/trayTemplate*.png` remain the platform tray assets.
- The smears are soft blurs, so the logo is a raster image, not vector paths. Export from the 1024 px master; don't redraw it at small sizes.
- **Don't** recolour it, swap the discs, add a second colourway, outline, stretch or rotate it, or put it on a light tile; below 48 px always use the small version.

## Colour

All colours are CSS custom properties on `:root`, redefined for dark mode under `@media (prefers-color-scheme: dark)`. Use the token, never a hex value.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--canvas` | `#f4fbfd` | `#071923` | Page and input background |
| `--soft` | `#eef8fb` | `#0a202d` | Sidebar and dashboard background |
| `--card` | `#ffffff` | `#102b3b` | Account cards, menus, and settings |
| `--secondary` | `#ffffff` | `#15384a` | Secondary buttons |
| `--pill` | `#dff7f5` | `#124b55` | Active badges and folder chips |
| `--ink` | `#0c2940` | `#effcff` | Primary text |
| `--muted` | `#5f7b8d` | `#9dc2cf` | Secondary text and labels |
| `--hairline` | `#cfe4eb` | `#245166` | Card and sidebar borders |
| `--track` | `#d9edf2` | `#1c485b` | Empty part of usage bars |
| `--field-line` | `#8bb5c5` | `#508398` | Input borders |
| `--primary` | `#075985` | `#38bdf8` | Primary button fill |
| `--primary-press` | `#06466b` | `#0ea5e9` | Primary button while pressed |
| `--focus` | `#0d9488` | `#2dd4bf` | Focus ring and usage bars |
| `--success` | `#0d9488` | `#2dd4bf` | Active status dot |
| `--error` | `#c53d59` | `#fb7185` | Errors and high usage |
| `--label-*` | turquoise, amber, green, cyan, blue | same | Account colour labels |

The deep ocean primary and turquoise focus colours are chosen for clear contrast against white and dark surfaces. Inputs use the stronger `--field-line` token so their boundaries remain visible in both themes.

## Typography

Fonts are bundled from `@fontsource`, so nothing loads from the network.

| Role | Font | Size / weight / line height | Notes |
|---|---|---|---|
| App title | Cormorant Garamond | 40px / 500 / 1.1 | Tracking −0.02em. The only serif in the app |
| Body | Inter | 16px / 400 / 1.55 | |
| Account name, checkbox label | Inter | 16px / 500 / 1.4 | |
| Buttons | Inter | 14px / 500 / 1 | |
| Secondary text, messages | Inter | 14px / 400 / 1.55 | `--muted` unless it's an error |
| Usage labels and reset times | Inter | 14px / 13px | |
| Plan name, badge, footer | Inter | 13px | Plan is capitalized |
| Section labels | Inter | 12px / 500, uppercase | Tracking 1.5px, `--muted` |

`--serif` and `--sans` fall back to system fonts if the bundled ones ever fail.

## Spacing and shape

- **Spacing** follows a 4px rhythm: 8, 12, 16, 24 and 32px. Cards have 14–16px padding; columns 24–32px.
- **Radius**: 8px for buttons and inputs, 12px for cards and panels, fully round (`9999px`) for badges, usage bars and the scrollbar.
- **Borders**: 1px. Shadows only appear as the input focus glow and under things that float: the card menu (`0 8px 24px` ink at 14%) and the settings dialog (`0 16px 48px` ink at 24%).

## Layout

- **Sidebar** (340px, left): Local Switcher title, active account and **Add Account**; **Settings** and the version and update area are pinned to the bottom.
- **Accounts** (the rest): one card per account, 12px apart.
- Each column scrolls on its own. Under 760px wide, it becomes one column.

## Components

| Component | Spec |
|---|---|
| **Primary button** | `--primary` fill, white text, 40px tall, 20px side padding. Used once per screen: **Add Account**, or **Update &lt;version&gt;** |
| **Secondary button** | `--secondary` fill, hairline border, ink text (**Use**, **Reconnect**) |
| **Link button** | No fill or border, `--muted` text (**⋯**, **Turn off**) |
| **Input** | 40px tall, `--canvas` fill, `--field-line` border; on focus a turquoise border plus a 3px turquoise glow at 15% |
| **Account card** | `--card` fill, hairline border, 12px radius: name and plan, email and organisation, then usage |
| **Usage meter** | Three columns: label with reset time, a 6px bar, "N% used". The bar is turquoise, `--error` at 80% or more |
| **Active badge** | `--pill` fill, round, 13px text, a 6px green dot before "Active" |
| **Most left chip** | Like the Active badge, but transparent with a 1px turquoise outline and a turquoise dot. Marks the account with the most usage left |
| **Status tag** | One per account, next to the name, from `tags.js`, by priority: **Expired**, **Sign-in expires in 2d** (amber outline), **Weekly used up · 1d** and **Session used up · 2h 5m** (red outline; the window that's full, with its reset), **Weekly almost out** and **Session almost out** (80%+, amber outline), **Most left** (turquoise outline), then plain pills: **Resets in 20m**, **Fresh**, **Session running**, **Pinned** (tray and quick switcher only). The active account keeps its **Active** badge and only gets the red and amber ones |
| **Side panel (What's new)** | A 420px panel that slides over the right of the main window (`.panel`, with a 25% ink scrim you can click to close; Esc closes it too): title and a muted line, a close button, then a scrolling list of notes. A note: a 15px title (a small turquoise dot when it's new since the user last looked), the date in `--muted`, then lines each with a tag (**New** on `--primary`, **Improved** and **Fixed** on `--pill`) and one short sentence. Opened from the sidebar's **What's new** link, which shows the same dot while something is unseen |
| **Colour dot** | 10px circle before the account name, filled with a `--label-*` token; absent when no label is set |
| **Folder chip** | Under an account's email: "Used in" in `--muted`, then one `--pill` chip per folder (folder name, full path on hover). Read-only: folders are edited in Settings → Folder accounts |
| **Setup guide panel** | A 480px side panel that slides over the right of a settings pane (Settings → Folder accounts; opens by itself the first time, and the line-icon help button at the top right of the pane title reopens it). Header with title, "Step 2 of 4" and a close button; then one step at a time (22px `--primary` circle, 15px title, 14px `--muted` line with `kbd` keys), each with a real VS Code screenshot (`assets/guide/stepN.webp`: a short before/after loop, with the place to look outlined in `--focus`; `stepN.png` is the still for reduced motion). A footer holds the progress dots (6px, current in `--primary`), **Back** (hidden on the first step) and a primary **Next** (**Done** on the last); ← and → also move between steps, and the pane behind is dimmed. Esc closes the panel before the dialog. To retake them, use a throwaway VS Code profile and empty folder so no personal data is in the shot. A Mac uses `assets/guide/mac/stepN.*` (same names) when present and falls back to the Windows ones, with a note saying so |
| **Folder row** | In Settings → Folder accounts: the folder path (ellipsis, full path on hover), an account select and a × link button; below the list, an add row: path field, Choose…, account select and a primary Add |
| **Card menu** | Opened by the **⋯** link button: `--card` fill, hairline border, 12px radius, the menu shadow. Items are 34px rows with `--pill` on hover; **Remove** is `--error` |
| **Settings dialog** | Modal, up to 860×560, 16px radius, `--card` fill, backdrop ink at 45%. Header: "Settings" (17px / 500) and a close button. Left: a 220px section list on `--soft`, 38px items, the current one on `--pill`. Right: the section title (16px / 500), then rows of label (15px; optional 13px `--muted` line under it) on the left and the control on the right, hairlines between rows. Opens from the sidebar or Ctrl/Cmd+,; Esc or a backdrop click closes it. Under 640px the section list becomes a row on top |
| **Switch** | A checkbox with `role="switch"`: 38×22 round track, `--field-line` when off, `--primary` when on, 16px white knob |
| **Icons** | 18px line icons, 1.75 stroke, `currentColor`, round caps. Only in navigation: the Settings button and the dialog's section list |
| **Tray popup** | 340 px frameless window: on Windows in the corner by the clock, 12 px above the taskbar (like Windows' own flyouts); on macOS under the menu-bar icon. `--card` fill, hairline border. Rows: a 38 px session ring (`--track` track, turquoise arc, `--error` from 80%, the % used in 11 px / 600 in the middle), the name with an Active or Most left badge, and a 4 px weekly bar. Below: Quick switcher, Open Switcher, Start at login, Quit |
| **Quick switcher** | Frameless 560×440 window: a 48px search field, rows with dot, name, email and "Session N% · Week N%", the selected row on `--pill`, and a 12px keyboard hint footer |
| **Status line** | 14px text under the form; `--error` for errors |
| **Scrollbar** | 12px slim thumb, round, no arrows; darker on hover, turquoise while dragging |
| **Focus** | 2px turquoise outline, 2px offset, on every focusable element |

## Writing

- Short, plain and specific: say what happened and what to do next ("Login expired. Reconnect to sign in again.").
- Labels name the thing: **Current session**, **This week**, **Starting message**.
- Times are shown the way Claude shows them: "Resets in 2 hr 13 min", "Resets Saturday 9:30 AM".

## Do and don't

- **Do** use the tokens, check light and dark mode, and keep one primary button per screen.
- **Don't** add new colours, heavy shadows, or fonts, use icons outside navigation, or use ocean blue as a background for large areas. Keep the original Switcher layout intact when changing the brand palette.
- **Don't** imitate Anthropic's logos or marks. Switcher is unofficial.
