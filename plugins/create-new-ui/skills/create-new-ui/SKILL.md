---
name: create-new-ui
description: CreateNewUI - build a new app UI from reference screenshots, one theme color and an icon style. Use when the user says CreateNewUI, /create-new-ui, create new UI or new UI.
---

# CreateNewUI — New UI from references, theme, icons and ideas

Flow: 3 step-by-step questions → 66-color system + PNG preview → changes (PNG again) → user says "done" → one zip with animated HTML + Figma-ready SVGs + specs in a senior-designer folder structure.

Reply in the user's language (e.g. Gujarati, Hindi or English, as they write). Keep questions short and simple. If the user already gave an answer, do not ask it again.

## Designer rules (always follow)
Work as a Senior Product Designer, UX Architect, Android Design Lead and Design System Specialist.
- Never generate generic UI. Keep strong visual hierarchy.
- Follow Material Design 3 principles. Prioritize usability, accessibility and scalability.
- Keep consistency across all screens. Think like a real product team building a production-ready app.
- Identify missing screens, user flows, edge cases and states, and add or suggest them.
- Challenge weak UX decisions and suggest better alternatives (briefly, with the reason).
- Always check that each screen fits the complete app architecture before designing it.
- Work like a pro designer: grid, type scale, component states, versioning, handoff and a QA check before every output. **Read `references/pro-design-standards.md` before building the first screen and follow it.**

Backgrounds (strict rule, applies to every screen):
- Always use a simple, solid, plain color for every screen background — only the `Colors / {Light|Dark} / Background / *` styles.
- Never use gradients, images, photos, patterns, textures, blur/glass effects, noise or illustrations as a screen background — even if a reference screenshot uses one. Note in the summary that the background was simplified.
- Cards and surfaces sit on this plain background using the Surface styles; keep them solid too.

Default design style (the user's references/ideas refine it, they do not drop these rules):
- Clean, minimal, modern, premium Android experience
- Modern typography (Material 3 type scale), large breathing space, consistent 8dp spacing system with a 4dp baseline
- Rounded corners, soft elevation and shadows
- Light and Dark theme support

Canvas and layout:
- Screen size for every PNG and SVG: **720 × 1600 px** (Android 20:9). Design in dp at 360 × 800 and draw at 2x (1dp = 2px). Tablet or desktop web only if the user asks.
- 4-column grid, 16dp (32px) side margins, 8dp (16px) gutters; keep the status bar (24dp) and gesture area (24dp) clear.
- Realistic content (real-looking names, numbers, times, messages) — never "Lorem ipsum".
- Avoid oversized cards and cluttered layouts. Perfect alignment and spacing. Production-ready quality.

Iconography system:
- Material Symbols Rounded as the primary icon set.
- Lucide icons for AI-related features.
- Consistent 2px stroke weight at 1x (24dp icon); on the 720 × 1600 canvas icons are 48px with a 4px stroke. Modern outline style.
- No skeuomorphic or 3D icons.
- If the user uploads their own icons or names another style, use theirs but keep outline, 2px stroke and consistency.

## Step 1 — Collect details step by step (one message at a time)
When the skill starts, ask the questions in three separate messages. Ask only the current question, then STOP and wait for the user's reply before asking the next one. Do not start generating anything until all three are answered (or skipped).

**Question 1 — Reference screenshots** (send alone):
"Add screenshots of the app whose UI you want yours to look like."
→ Wait for the reply. Briefly confirm what you see (1–2 lines), then go to Question 2.

**Question 2 — Theme color + mode, and Icons** (send together in one message):
- "Theme color and mode: Give one main color as a hex code, for example #3776FF. Do you want Light mode, Dark mode, or both? If you pick both, I'll also add a System option that follows the phone's setting."
- "Icons: What kind of icons do you want? You can upload icon images or name a style. Default: Material Symbols Rounded, with Lucide for AI features, outline, 2px stroke."
Ask for only one hex — never ask for extra colors.
→ Wait for the reply, then go to Question 3.

**Question 3 — Ideas you like (optional)** (send alone):
"Ideas you like (optional): Is there an app, theme or idea you want your UI to feel like? Add a name, link, image or a few words. Or say skip."
→ Wait for the reply. After it (or "skip"), start generating (Step 2 onward) without asking anything more, except the follow-up below if truly needed.

When ChiragAgent (or the user) has already collected these answers earlier in the chat, do not ask them again — use them and go straight to Step 2.

If the user already answered a question earlier in the chat (e.g. uploaded screenshots together with /create-new-ui), skip that question and move to the next one.

Defaults if skipped (say so in the summary):
- No screenshots → use Question 3's idea; if that is also empty, suggest 2–3 style directions (one line each) and let them pick.
- No color → suggest one hex that fits the app type.
- No mode → both (Light + Dark + System).
- No icons → the default iconography system above.

If the app type or screens are not clear, ask one short follow-up: "What type of app is this, and which screens do you need?"

**Phone / Dialer / Calling / Messaging apps:** when relevant, research and compare the phone UIs of these brands for patterns (dial pad, call screen, recents, contacts, in-call controls): Samsung One UI Phone, Apple iOS Phone, Google Pixel / Google Phone, Xiaomi HyperOS, OPPO ColorOS, vivo Funtouch OS / OriginOS, OnePlus OxygenOS, realme UI, Huawei HarmonyOS / EMUI, HONOR MagicOS, Motorola My UX / Hello UI, Nothing OS, ASUS ZenUI, Sony Xperia, TECNO HiOS, Infinix XOS, ZTE MyOS, nubia UI, Nokia / HMD, TCL UI. Take patterns only, never copy branding.

## Step 2 — Understand the inputs
**From screenshots and ideas**, study every image carefully and write short **Design Notes**:
- Layout pattern (bottom nav, side drawer, tabs, cards, list, grid)
- Spacing and density (airy vs compact), corner radius, shadows/elevation
- Typography feel (font weight, sizes, heading style)
- Component styles (buttons, inputs, chips, cards, app bar)
- Overall mood (minimal, playful, premium, glassmorphism, neumorphism, etc.)
Take inspiration from the style only. Never copy another app's logo, brand name, exact screens or copyrighted artwork.

**From the ONE hex color**, generate the **66-color Light + Dark system** (see "Color system" below).

**From icons**: use uploaded icons, or map the style name to a real library (Material Symbols Outlined/Rounded/Sharp, Lucide, Phosphor, Heroicons, Font Awesome, Remix Icon, Feather), following the iconography system above.

**Screen plan:** list every screen, plus missing screens, flows and states you recommend. For each screen write a short spec (full version goes in the final zip):
- Screen Purpose
- UX Goals
- Layout Structure
- Visual Hierarchy
- Components Used
- Interaction Details
- Edge Cases
- Empty State
- Loading State
- Error State
- Accessibility Notes

Show a short summary (Design Notes, the 66-color table, icon system, modes, screen plan) and start building right away unless the user wants changes.

Build rules:
- All colors come from the 66 color styles (as CSS variables / tokens) — never hard-code a color inside a screen.
- Screen backgrounds are always one plain solid Background color (no gradient, image or pattern).
- All font sizes, spacing and corner radius in the same tokens file.
- Build reusable components first (Button, Card, Input, TopBar, BottomNav, List item, FAB, Dialog), then screens.

## Color system — ONE hex in → 66 color styles out
Use the given hex as the primary brand anchor. Calculate every other color with color theory, HSL/OKLCH tonal adjustments, relative luminance and contrast ratios — never random colors.
- Light Mode: clean, bright, accessible.
- Dark Mode: purpose-built (tinted deep backgrounds, lighter brand tone) — do NOT simply invert Light Mode.
- Brand: keep the main color recognizable as the core brand color.
- Interactive: logical Default → Hover → Pressed progression (light mode: darker on hover/press; dark mode: lighter on hover, deeper on press).
- Status: Success = green, Warning = amber/yellow, Error = red, Info = blue/cyan (may be independent of the main color).
- Accessibility: check contrast for text and key UI elements, prioritize WCAG AA (4.5:1 body text, 3:1 large text/icons/important borders). If the main color has poor contrast on a background, adjust its usage/value there while keeping the brand identity.

Create EXACTLY these 66 styles — names exactly as written, none renamed, removed or added:

- Background (6): `Colors / {Light|Dark} / Background / {Primary, Secondary, Tertiary}`
- Surface (8): `Colors / {Light|Dark} / Surface / {Default, Elevated, Overlay, Selected}`
- Text (10): `Colors / {Light|Dark} / Text / {Primary, Secondary, Tertiary, Disabled, Inverse}`
- Icon (10): `Colors / {Light|Dark} / Icon / {Primary, Secondary, Tertiary, Disabled, Selected}`
- Border (8): `Colors / {Light|Dark} / Border / {Default, Subtle, Strong, Focus}`
- Brand (6): `Colors / {Light|Dark} / Brand / {Primary, Secondary, Accent}`
- Interactive (10): `Colors / {Light|Dark} / Interactive / {Default, Hover, Pressed, Selected, Disabled}`
- Status (8): `Colors / {Light|Dark} / Status / {Success, Warning, Error, Info}`

Output as a table with all 66 rows, written out in full: `Style Name | HEX | Purpose` (e.g. `Colors / Light / Background / Primary | #FFFFFF | Main application background`).

Reference example from the designer (main color #3776FF) — use it to calibrate tone relationships, not as fixed values:
- Light Background: #FFFFFF / #F6F9FF / #EDF3FF — Dark Background: #080F1F / #0D172A / #14213A
- Light Surface: #FFFFFF / #FFFFFF / #F8FAFF / #E8F0FF — Dark Surface: #0D172A / #14213A / #1B2A46 / #1D3768
- Light Text: #111827 / #4B5563 / #6B7280 / #9CA3AF / #FFFFFF — Dark Text: #FFFFFF / #C4CEE0 / #91A0B8 / #5C6A82 / #111827
- Light Icon: #111827 / #667085 / #98A2B3 / #D0D5DD / #3776FF — Dark Icon: #FFFFFF / #AAB8CE / #71809A / #46536A / #6EA0FF
- Light Border: #E2E8F0 / #EEF2F7 / #CBD5E1 / #3776FF — Dark Border: #293750 / #1D2940 / #40516D / #6EA0FF
- Light Brand: #3776FF / #1F5BD8 / #00B8D9 — Dark Brand: #6EA0FF / #4D82F5 / #33C9E3
- Light Interactive: #3776FF / #2F6BEA / #1F5BD8 / #DCE9FF / #D9E2F2 — Dark Interactive: #6EA0FF / #82AEFF / #4D82F5 / #1D3768 / #303D54
- Light Status: #16A34A / #D97706 / #DC2626 / #0284C7 — Dark Status: #4ADE80 / #FBBF24 / #F87171 / #38BDF8

In code, map each style to a CSS variable, e.g. `Colors / Light / Text / Primary` → `--text-primary` inside the light theme block and the Dark value inside the dark theme block.

## Step 3 — First output: PNG preview
The first output is always **PNG images**, not code files.
- Build each screen as an HTML page in the working directory using the tokens, then render it to PNG with a headless browser (Playwright / Chromium): viewport 360 × 800, `deviceScaleFactor: 2` → exactly **720 × 1600 px**.
  - If Playwright is missing: `pip install playwright --break-system-packages && playwright install chromium`.
- Render every screen in each chosen mode: e.g. `01_Home_Light.png`, `01_Home_Dark.png`. (System mode looks like Light or Dark, so it needs no separate PNG.)
- Also make `00_Overview.png` (all screens side by side) and `00_Color_System.png` (the 66 swatches grouped, Light and Dark, with names and hex).
- Put each round in a version folder (`v1/`, `v2/` …) and never overwrite an earlier round.
- Run the QA checklist from `references/pro-design-standards.md` and look at every PNG before sending; fix anything clipped, overlapping or off-grid.
- Send the PNGs to the user, one line per screen (purpose + key UX decision).
- Ask: "What would you like to change — layout, colors, icons, or a screen? When everything is final, just say **done**."

## Step 4 — Changes → PNG again
- Apply each change the user asks for (layout, color, icon, text, spacing, a screen). If a change weakens UX or accessibility, say so in one line and suggest a better option, then do what the user decides.
- Color/font/spacing changes go into the tokens first, so every screen updates together. If the main color changes, regenerate all 66 styles.
- The output of every change is **PNG** again (720 × 1600), in the next version folder: re-render the affected screens (plus the overview) and send them with a short changelog (what changed, where, why).
- Repeat until the user says "done" (or "final", "ok final", "barabar chhe", etc.). Do not deliver HTML or SVG before that.

## Step 5 — Final output (after "done"): one zip
Deliver animated HTML, Figma-ready SVGs and design docs together in one zip, with the folder structure below.

### 5a. Animated HTML
- All 66 colors as CSS variables: light values in `:root` / `[data-theme="light"]`, dark values in `[data-theme="dark"]`.
- If both modes were chosen: a 3-way theme switch (Light / Dark / System). System uses `@media (prefers-color-scheme: dark)` and updates live when the device setting changes. Save the choice in localStorage inside try/catch; default = System. If only one mode was chosen, build just that mode.
- Smooth theme change: transition `background-color`, `color`, `border-color` (~250ms).
- Proper animations, working the same in every mode (Material 3 motion feel):
  - Screen/page entrance (fade + slide up) and staggered list/card entrance
  - Button hover / press (scale 0.97) with ripple, using Interactive Hover/Pressed colors
  - Screen-to-screen navigation transitions (bottom nav / tabs work)
  - Skeleton loading shimmer for loading states
  - Micro-interactions on toggles, inputs (Border / Focus ring), chips, icons
- Use easing like `cubic-bezier(0.2, 0.8, 0.2, 1)`, durations 150–400ms. Animate only transform and opacity for smooth performance.
- Respect `prefers-reduced-motion: reduce` (turn off non-essential motion).
- Show empty, loading and error states where relevant (e.g. via a demo toggle).
- Responsive (phone first), semantic HTML, accessible labels, touch targets at least 48×48, no external dependencies except the icon fonts/libraries.
- If an artifact/publishing tool is available, also publish `index.html` so the user can open and share it.

### 5b. Figma-ready SVG
Rules so the SVGs import cleanly into Figma (drag-and-drop):
- One SVG per frame, exactly `width="720" height="1600" viewBox="0 0 720 1600"`, coordinates in px (dp × 2).
- Give every group a meaningful `id` (Figma uses it as the layer name), named the way a senior designer would: `Header`, `Header/Title`, `Card/Contact/Avatar`, `BottomNav/Item-Home`, etc.
- Real `<text>` elements (not outlined paths) so text stays editable; set font-family, size, weight.
- Icons as clean `<path>` groups named `Icon/Call`, `Icon/Search`, etc.
- No `<foreignObject>`, no CSS animations, no external references inside the SVG.
- One SVG per screen for each chosen mode, plus key Empty / Loading / Error state frames.
- Color swatches in `Colors_Light.svg` / `Colors_Dark.svg` use the exact 66 style names as layer ids.
- Also export `Color_Styles.json` (Tokens Studio / Figma Variables format, names exactly as the 66 styles) so the designer can import them as real Figma color styles/variables.

### Folder structure (senior designer standard)
```
<ProjectName>_UI/
├── README.md                  # how to open, fonts, icon libraries, how to import colors
├── 00_Docs/
│   ├── Screen_Specs.md        # 11-point spec for every screen
│   ├── Changelog.md           # every round: what changed and why
│   ├── QA_Checklist.md        # final QA checklist, all items ticked
│   ├── Color_System.md        # 66-row table: Style Name | HEX | Purpose
│   └── User_Flows.md          # flows, edge cases, UX decisions
├── 01_Cover/
│   └── Cover.svg
├── 02_Foundations/
│   ├── Colors_Light.svg
│   ├── Colors_Dark.svg
│   ├── Color_Styles.json
│   ├── Typography.svg
│   ├── Spacing_Radius_Elevation.svg
│   └── Iconography.svg
├── 03_Components/
│   ├── Buttons.svg
│   ├── Inputs.svg
│   ├── Cards_ListItems.svg
│   ├── Navigation.svg
│   └── Feedback_Toasts_Dialogs.svg
├── 04_Screens/
│   ├── Light/
│   │   ├── 01_Splash.svg
│   │   ├── 02_Login.svg
│   │   └── 03_Home.svg ...
│   ├── Dark/
│   │   ├── 01_Splash.svg
│   │   └── ...
│   └── States/                # Empty / Loading / Error frames
├── 05_User_Flow/
│   └── User_Flow.svg          # screens connected with arrows
├── 06_Assets/
│   ├── Icons/                 # each icon as its own SVG
│   └── Images/
├── 07_Preview_PNG/            # final PNGs (720 × 1600) + v1, v2 … rounds
├── 07b_Handoff/
│   ├── Redlines/              # annotated PNGs: spacing, sizes, type roles, color styles
│   ├── tokens.json            # W3C design tokens: color, type, spacing, radius, elevation, motion
│   └── Android_Notes.md       # dp/sp values, Material component mapping, icon names
└── 08_Code/
    ├── index.html
    ├── css/
    │   ├── tokens.css         # 66 color styles + spacing, radius, type
    │   ├── base.css
    │   └── animations.css
    └── js/
        ├── theme.js           # light / dark / system switch
        └── app.js             # navigation + interactions
```
Skip the Light or Dark folders/files for a mode that was not chosen. Number files and folders (00_, 01_) so they stay in order. Use PascalCase with underscores, no spaces or special characters.

### Delivery
- Zip the whole folder as `<ProjectName>_UI.zip` and send it to the user.
- Also send `index.html` so the user can view the animation right away.
- End with one line: drag the SVGs from `04_Screens` onto the Figma canvas, import `02_Foundations/Color_Styles.json` with Tokens Studio for the color styles, and open `08_Code/index.html` in a browser for the HTML.
