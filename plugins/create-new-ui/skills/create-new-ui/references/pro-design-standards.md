# Pro Design Standards — CreateNewUI

Read this before building the first screen. These are the working standards of a senior product designer; apply all of them to every screen, PNG and SVG.

## 1. Canvas, density and units
- Output frame: **720 × 1600 px** (Android 20:9, xhdpi). Every PNG and every screen SVG is exactly this size.
- Design logic is in **dp**: the layout is 360 × 800 dp drawn at **2x**. 1 dp = 2 px on the canvas.
- PNG: render HTML at viewport 360 × 800 with `deviceScaleFactor: 2` → 720 × 1600 PNG.
- SVG: `width="720" height="1600" viewBox="0 0 720 1600"`, all coordinates in px (dp × 2). No scaling transforms on the root.
- HTML: CSS in dp-equivalent `px` at 1x (360 wide), fluid up to tablet.
- Write every spec value as dp first, then px: e.g. `16dp (32px)`.

## 2. Layout grid and safe areas
- 4-column grid, **16dp margins (32px)**, **8dp gutters (16px)**.
- Spacing scale (dp): 4, 8, 12, 16, 20, 24, 32, 40, 48, 64. Every gap and padding comes from this scale — no odd values.
- Baseline: 4dp. Text boxes and components snap to it.
- Status bar: 24dp (48px) at top. Gesture navigation area: 24dp (48px) at bottom. Keep content and FABs clear of both.
- Top app bar 64dp (small) or 112–152dp (medium/large). Bottom navigation bar 80dp. FAB 56dp, bottom-right, 16dp from edges.
- Keep primary actions in the thumb zone (lower half). Max 5 bottom-nav items.

## 3. Typography (Material 3 type scale)
Font: Inter (or Roboto). Gujarati/Hindi content: Noto Sans Gujarati / Noto Sans Devanagari as fallback.

| Role | Size / Line height (sp) | Weight |
|---|---|---|
| Display Small | 36 / 44 | 400 |
| Headline Large | 32 / 40 | 400 |
| Headline Medium | 28 / 36 | 400 |
| Headline Small | 24 / 32 | 500 |
| Title Large | 22 / 28 | 500 |
| Title Medium | 16 / 24 | 500 |
| Title Small | 14 / 20 | 500 |
| Body Large | 16 / 24 | 400 |
| Body Medium | 14 / 20 | 400 |
| Body Small | 12 / 16 | 400 |
| Label Large | 14 / 20 | 500 |
| Label Medium | 12 / 16 | 500 |
| Label Small | 11 / 16 | 500 |

- Max 2 font weights per screen besides labels; max 3 type sizes in one card.
- Body text never below 14sp; line length 40–70 characters.
- Use Text / Primary for content, Secondary for supporting, Tertiary for metadata, Disabled only for disabled.

## 4. Shape, elevation, icons
- Corner radius scale (dp): 4 (chips small), 8 (inputs), 12 (cards), 16 (sheets, large cards), 28 (FAB, dialogs), full (pills, avatars).
- Elevation levels 0–3 only: 0 flat, 1 cards (soft shadow `0 1dp 2dp` 8–12% black), 2 menus/sticky bars, 3 dialogs/FAB. Dark mode: show elevation with lighter Surface styles, not heavier shadows.
- Icons: 24dp (48px on canvas), outline, **2dp stroke** (drawn 4px at 2x), rounded caps/joins. 20dp inside dense lists, 24dp default, 32–40dp for empty-state illustrations made of icons.
- Touch targets ≥ 48dp (96px) even when the icon is smaller.

## 5. Components — build like a design system
- Build each component once, with all states, then reuse it on every screen.
- States for every interactive component: Default, Hover, Pressed, Focused, Disabled, Selected (and Error for inputs). Colors come from the Interactive / Border / Status styles.
- Name like Figma variants: `Component/Variant/Size/State` — e.g. `Button/Filled/Large/Pressed`, `Input/Outlined/Default/Error`, `ListItem/TwoLine/Avatar/Default`.
- Core set: Button (Filled, Tonal, Outlined, Text, Icon), FAB, Input (Outlined/Filled, with label, helper, error), Search bar, Chip (Assist, Filter, Input), Card, List item (1/2/3-line), Avatar, Badge, Top app bar, Bottom nav, Tabs, Switch, Checkbox, Radio, Slider, Snackbar, Dialog, Bottom sheet, Menu, Progress (linear/circular), Skeleton.
- Structure SVG groups like auto-layout frames: `Screen/Home` → `TopAppBar`, `Content`, `BottomNav`; inside each, children in visual order with consistent padding.

## 6. Content and data realism
- Realistic, locally plausible data: real-looking names, phone numbers, times, prices (₹ when the user is in India), dates, message previews.
- Test the layout with stress content: a very long name, a 3-line message, a 0 count, a 999+ badge, missing avatar (initials fallback).
- Truncate with ellipsis at 1–2 lines; never let text overlap or clip.

## 7. Accessibility
- Contrast WCAG AA: 4.5:1 body text, 3:1 large text, icons and input borders.
- Never use color alone for meaning — add an icon or label (e.g. error icon + text).
- Focus ring visible on every interactive element (Border / Focus, 2dp).
- Content descriptions (alt / aria-label) for every icon-only button.
- Support 200% font scaling without breaking layouts (HTML) and note it in specs.

## 8. Motion (HTML)
- Durations: 100ms micro (press), 200ms small (chips, toggles), 300ms medium (cards, sheets), 400–500ms large (screen transitions).
- Easing: emphasized `cubic-bezier(0.2, 0, 0, 1)` for enter, `cubic-bezier(0.3, 0, 1, 1)` for exit, standard `cubic-bezier(0.2, 0, 0, 1)`.
- Respect reduced motion.

## 9. Versioning and changes (pro workflow)
- Each PNG round is a version: `v1/`, `v2/`, `v3/` … Keep earlier versions; never overwrite.
- With each round send a short **changelog**: what changed, which screens, why.
- When a change affects a component, update the component first, then every screen that uses it.

## 10. Developer handoff
- `Redlines`: for each main screen one annotated PNG (720 × 1600) showing spacing (dp), sizes, type roles and color style names on key elements.
- `tokens.json`: W3C Design Tokens format with color (66 styles), typography, spacing, radius, elevation, motion.
- Android export notes: dp/sp values, icon names, and which Material component maps to each UI element.

## 11. QA checklist — run before sending ANY output
- [ ] Frame is exactly 720 × 1600 px (PNG and SVG).
- [ ] Background is one plain solid Background color.
- [ ] Every spacing value is on the scale; elements align to the 16dp margins.
- [ ] Only the 66 color styles are used; no stray hex values.
- [ ] Type roles from the scale only; no text below 14sp for body.
- [ ] Contrast passes AA in Light and Dark.
- [ ] Touch targets ≥ 48dp; icons all same style and stroke.
- [ ] Status bar and gesture area are clear.
- [ ] Light and Dark screens match in layout (parity).
- [ ] Empty, loading and error states exist for data screens.
- [ ] Long-text stress case does not break the layout.
- [ ] Look at every rendered PNG before sending; fix anything clipped, overlapping or misaligned.
