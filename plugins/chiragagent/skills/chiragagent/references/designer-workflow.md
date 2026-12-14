# Designer workflows — ChiragAgent

Ask the questions in order, one per message. Under each question is the help line to show (example or suggestion) and how to adapt.

---

## A. Designer · New UI

### Intake questions

1. **What type of application or project are you designing?**
   Help: "e.g. food delivery app, fintech wallet, dialer, admin dashboard, landing page."
   Choices if useful: Mobile app · Web app · Dashboard · Website / landing page.

2. **What is the purpose of the application?** (who uses it and the main job it does)
   Help: "e.g. 'Let small shop owners take orders and track payments in one place.'"
   Follow-up only if vague: "Who is the main user?"

3. **Do you have any reference designs or inspiration?**
   Help: "Upload screenshots, share a Figma/Dribbble link, or name apps you like. Or say 'suggest' and I'll propose 2–3 directions."
   On upload: write short Design Notes (layout, spacing, type feel, components, mood). Take style only — never copy logos, brand names or exact screens.

4. **Do you have an existing design system, branding guidelines or color palette?**
   Help: "A brand hex color is enough, e.g. #3776FF. I'll build the full Light/Dark palette from it."
   If they have a full system: use its tokens instead of generating new ones. If none: ask for one hex or suggest one that fits the purpose.

5. **Which screens do you want to create?**
   Suggest a list based on the app type, e.g. food delivery: Splash, Login/OTP, Home, Restaurant, Item details, Cart, Checkout, Order tracking, Profile. Let them add or remove.
   Point out missing essentials (onboarding, empty states, error/no-network, settings, permissions).

6. **Do you have any specific UI/UX requirements?**
   Help: "e.g. one-hand use, accessibility for older users, offline mode, Gujarati/Hindi text, dark mode only, specific components."

7. **Which platform are you targeting?** Choices: Android (Recommended) · iOS · Web · All
   Skip if already clear. Android → 720 × 1600 frames; iOS/Web only if chosen.

8. **Do you have a preferred design style or layout?**
   Choices: Minimal & clean · Premium · Colorful & playful · Match my references
   Also ask icon style only if not covered: default Material Symbols Rounded + Lucide for AI, outline, 2dp stroke.

### Plan
- Brief (all answers + defaults + risks) → one confirmation.
- Screen map: every screen, the main user flows between them, and the states each data screen needs (empty, loading, error).
- Call out UX risks you see and the better alternative (one line each).

### Produce
Use the **CreateNewUI** pipeline (installed with this plugin as a dependency):
- If the `create-new-ui` skill is available, follow its build steps from "Understand the inputs" onward — the 66-color system, pro design standards, 720 × 1600 PNG previews in versioned rounds, change rounds, and on "done" the final zip (animated HTML, Figma-ready SVG, handoff, QA).
- Do **not** ask CreateNewUI's intake questions again — map the answers you already have: references → Q3, main color + mode → Q4 (ask Light/Dark/both only if unknown), icons → Q8, ideas → Q3/Q8.
- If the skill is not available, follow the same standards yourself: one hex → full Light/Dark palette, Material 3, 8dp grid, plain solid backgrounds, PNG previews first, final HTML + SVG on "done".

---

## B. Designer · Update existing UI

### First: get the existing UI
Ask for it before anything else: "Share your current design — screenshots, a Figma link, or exported files."
If Figma is connected and they share a link, read the frames from Figma.

### Intake questions
1. **Which screens need modifications?** Help: "Name them, or say 'all'. I can also suggest which ones need it most after a quick review."
2. **What changes are required?** Help: "e.g. modern look, new brand color, better spacing, add dark mode, new feature on Home."
3. **Do you have any new reference designs?** (optional — accept "no")
4. **Should the existing design system be maintained?** Choices: Keep it (Recommended) · Refresh it · Replace it
5. **Are there specific components that need redesigning?** Help: "e.g. bottom navigation, cards, buttons, input fields, dialogs."

### Audit before changing
Review the current screens and report findings, highest impact first:
- Visual hierarchy and readability
- Spacing and alignment consistency (grid, margins)
- Color use and contrast (WCAG AA)
- Typography consistency (sizes, weights)
- Component consistency (same thing looks the same everywhere)
- Touch targets, states (pressed, disabled, error), empty/loading/error screens
- Navigation and flow problems

Format: `Issue → why it matters → proposed fix`. Then a change plan that keeps everything the user wants kept.

### Produce
- Before/after PNG for each changed screen (720 × 1600 unless the source uses another size — then match it).
- Change rounds as PNG with a short changelog each time.
- If they keep the design system: reuse its colors, type and components exactly; new pieces must fit it.
- On "done": updated screens + components in the CreateNewUI final package format, plus `Changelog.md` listing every change per screen.
