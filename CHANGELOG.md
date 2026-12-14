# Changelog

Every commit to `main` is a release (the plugin tracks commits, not version numbers). Add a short line here when you change the skill.

## 2026-12-14 — ChiragAgent
- Added **chiragagent** plugin: `/ChiragAgent` role-based agent (Designer: new UI / update UI; Developer: new UI / implement existing design), one-question-at-a-time intake, Brief → Plan → Build → Verify → Handoff, project analysis before code changes, honest final summary.
- ChiragAgent depends on create-new-ui and reuses its design pipeline.
- CreateNewUI: shorter description; skips questions ChiragAgent already asked.

## 2026-12-14 — CreateNewUI
- Moved CreateNewUI to this GitHub marketplace (`createnewui`) for central updates.
- 720 × 1600 px screens (360 × 800 dp at 2x), pro design standards, versioned PNG rounds, developer handoff, QA checklist.
- 66-color Light/Dark system from one hex, plain solid backgrounds, Material 3, Material Symbols Rounded + Lucide.
