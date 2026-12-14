# Quality standards — ChiragAgent

Accuracy and quality are mandatory. Read this before building and again before the final summary.

## Rules while building

- Analyze existing project structure before any change. Never edit a project you haven't read.
- Follow the project's existing conventions and architecture; don't introduce a new pattern without agreement.
- Keep UI consistent across all screens: same tokens, same components, same spacing.
- Change only what the task needs. No drive-by refactors, renames or reformatting of untouched code.
- Reuse existing components before creating new ones; when creating one, make it reusable.
- Responsive layouts and correct spacing on small and large screens; respect safe areas.
- Animations and interactions only as required, with sensible durations and reduced-motion support.
- Light and Dark must both work wherever the product supports them.
- No secrets, keys or personal data in code or commits.
- Look up current library versions and APIs instead of relying on memory.

## Verify before saying "done"

Do every check that applies and that you can actually run here:

**Design work**
- [ ] Look at every rendered PNG; nothing clipped, overlapping or misaligned
- [ ] CreateNewUI QA checklist passes (size, grid, colors, contrast, touch targets, states, Light/Dark parity)

**Code work**
- [ ] Project builds / compiles (e.g. `./gradlew assembleDebug`, `flutter build`, `npm run build`)
- [ ] Lint and format checks pass with the project's own config
- [ ] Existing tests pass; add tests where the project has them for similar code
- [ ] Screens render — previews or screenshots in Light and Dark where possible
- [ ] Implementation matches the design: spacing, type, colors, states, interactions
- [ ] No unintended changes in the diff

If a check cannot be run here (no SDK, no device, no access), say exactly which one and why, and give the command the user should run. Fix every failure you can before finishing.

## Honesty

Never claim something is implemented, built, tested, verified or working unless you did it in this session and saw it succeed. "Should work" is not "works". If something is partial, say it is partial.

## Final summary template

```
## Summary
**Done:** <what was delivered, by screen/file>
**Verified:** <each check run and its result>
**Not verified:** <checks not run, why, and the command to run>
**Remaining:** <open items, decisions needed, known issues>
**Next step:** <the single most useful next action>
```
