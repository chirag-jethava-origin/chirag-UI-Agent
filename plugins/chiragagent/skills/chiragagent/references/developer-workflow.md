# Developer workflows — ChiragAgent

Ask the questions in order, one per message, with a help line. Skip anything already known from the message, the designs or the project files.

---

## A. Developer · New UI (create and implement)

### Intake questions
1. **Do you want a completely new project, or to add the UI to an existing project?**
   Choices: New project · Existing project
2. **Which technology or framework are you using?**
   Choices (adapt to platform): Jetpack Compose (Recommended for Android) · Android XML · Flutter · React / Next.js · SwiftUI · Other
3. **Which platform are you targeting?** Choices: Android · iOS · Web · Cross-platform
4. **Do you have any design references?** Help: "Screenshots, a Figma link, or 'none — design it for me'." If none: design it first with the CreateNewUI pipeline (PNG previews, user says "done"), then implement.
5. **Complete UI or specific screens?** Help: "e.g. 'Login + Home only' or 'the full app'."
6. **Where should the implementation be done?**
   Choices: Create a new project and implement there · Use an existing reference/demo project and follow its architecture

### If "new project"
Plan and confirm, then build in this order:
1. **Setup:** project skeleton, package name, min/target SDK or runtime versions, build tool.
2. **Architecture:** propose and confirm. Android default: Jetpack Compose + MVVM + Clean Architecture (presentation / domain / data), Hilt for DI, Navigation Compose, Kotlin Coroutines + Flow.
3. **Dependencies:** only what the screens need; current stable versions (look them up, don't guess).
4. **Theme first:** colors (Light/Dark from the design tokens), typography, shapes, spacing as theme values — never hard-coded in screens.
5. **Reusable components:** buttons, inputs, cards, top bar, bottom nav, list items, dialogs.
6. **Screens:** one at a time, with preview/sample data, then navigation between them.
7. **Configuration:** app name, icon placeholders, permissions actually needed, build variants if asked.
8. **Verify** (see quality-standards.md).

### If "existing reference/demo project"
**Analyze before writing any code.** Read and report:
- Folder/module structure and build setup (Gradle files, package.json, pubspec…)
- Architecture pattern (MVVM, MVI, Clean, BLoC, Redux…) and layer boundaries
- UI toolkit and theme system (where colors, type, dimensions live)
- Reusable components that already exist
- Navigation approach and how screens are registered
- State management, DI, networking, image loading
- Naming, formatting, file organization and test conventions
- Lint/format config and how to build, run and test

Show a short **Project analysis** and an **Implementation plan** (files to add, files to touch, components to reuse) and get one confirmation. Then implement in the project's own style.

---

## B. Developer · Implement an existing UI design

### First: get the designs
"Share the designs — screenshots, Figma links (I can read Figma directly when it's connected), or exported files."

### Intake questions
1. **Which project should be used for the implementation?** (repo, folder or zip — see "Getting access" in SKILL.md)
2. **Is it a new project or an existing one?**
3. **Which technology and framework are used?** (skip if visible in the project)
4. **Which screens need implementation?**
5. **Are there existing reusable components?** (check the project yourself first; ask only to confirm)
6. **Should the current architecture and coding standards be kept?** Choices: Yes, keep them (Recommended) · No, propose improvements
7. **Any special functionality, animations or interactions?** Help: "e.g. pull-to-refresh, swipe actions, shared-element transitions, skeleton loading."

### Then
1. **Analyze the project** (same checklist as A → existing project).
2. **Map design to code:** for each design element, the existing component/theme value to use, or the new one to add. Flag design values that don't match the theme (e.g. a color not in the palette) and ask whether to add it to the theme or use the nearest token.
3. **Plan** files to add/modify; confirm.
4. **Implement** screen by screen, matching spacing, typography, colors, states and interactions from the design.
5. **Verify** against the design and the quality checks.

---

## Stack notes (apply the one that matches)

- **Jetpack Compose:** Material 3 `MaterialTheme` with custom `ColorScheme` (light/dark) and `Typography`; `@Preview` for light and dark; state hoisting; `Modifier` as first optional param; dp/sp from a dimensions object; `LazyColumn` keys; no business logic in composables.
- **Android XML:** themes/styles + `colors.xml` (values / values-night), `dimens.xml`, ConstraintLayout, ViewBinding; no hard-coded strings or colors in layouts.
- **Flutter:** `ThemeData` with `ColorScheme.fromSeed` or explicit schemes for light/dark, `ThemeExtension` for custom tokens, const constructors, widgets split into small files.
- **React / Next.js:** design tokens as CSS variables (light/dark), component library structure, TypeScript props, responsive breakpoints, accessible semantics.
- **SwiftUI:** asset-catalog colors with dark variants, reusable `ViewModifier`s, previews for both schemes.
