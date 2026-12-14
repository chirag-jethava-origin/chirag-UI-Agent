# CreateNewUI (create-new-ui)

Designs app screens with you, step by step.

## Install

In Claude Code:

```
/plugin install create-new-ui --marketplace chirag-jethava-origin/chirag-UI-Agent
```

In claude.ai: Customize > Plugins > Add > Add marketplace > `chirag-jethava-origin/chirag-UI-Agent`, then add **create-new-ui** from Discover.

## How to use
Type `/create-new-ui` (or "CreateNewUI" / "create new UI") in Claude. It then asks:
1. Reference screenshots of the app you want your UI to look like
2. One main theme color (hex) + Light / Dark / both, and the icon style
3. Ideas you like (optional)

## What you get
- First: PNG previews of every screen (Light and Dark) plus a 66-color swatch sheet
- Each change: updated PNGs
- When you say "done": one zip with animated HTML (Light / Dark / System), Figma-ready SVGs, Color_Styles.json for Figma, and screen specs, in a senior-designer folder structure

## Features
- **One color in, 66 colors out:** Give one hex code. The plugin builds 66 named color styles for Light and Dark mode (Background, Surface, Text, Icon, Border, Brand, Interactive, Status) and checks contrast automatically.
- **Material Design 3, 720 × 1600 px screens:** Every PNG and SVG screen is 720 × 1600 px (Android 20:9), designed at 360 × 800 dp and drawn at 2x, on a 4-column grid with 16dp margins and an 8dp spacing system.
- **Professional type scale:** The Material 3 type scale (Display, Headline, Title, Body, Label) with fixed sizes and line heights. Body text is never smaller than 14sp.
- **Consistent icons:** Material Symbols Rounded, plus Lucide for AI features. Outline style, 24dp size, 2dp stroke, and touch targets of at least 48dp.
- **Plain backgrounds only:** Every screen background is one plain, solid color. No gradients, photos, patterns or blur.
- **Accessibility built in:** WCAG AA contrast, visible focus rings, meaning never shown by color alone, and labels for icon-only buttons.
- **Component library with all states:** Buttons, inputs, cards, lists, navigation and dialogs are built once with every state (default, pressed, focused, disabled, selected, error) and named like Figma variants.
- **Real content, tested layouts:** Realistic names, numbers and prices, plus stress tests for long text, empty data and large counts.
- **Versioned rounds with changelog:** Each preview round is saved as v1, v2, v3 with a short note on what changed and why.
- **Developer handoff:** Redline images with spacing and sizes, a tokens.json file, and Android notes in dp/sp.
- **QA check before every output:** Size, grid, colors, contrast, touch targets, Light/Dark match and empty, loading and error states are checked before anything is sent.
- **Inspiration, not copying:** Ideas come from the style of reference apps. Other apps' logos, brand names and exact screens are never copied.
