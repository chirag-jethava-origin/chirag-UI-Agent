# ChiragAgent

Role-based UI agent for **Designers** and **Developers** by Origin Infotech.

## Install

In claude.ai: Customize > Plugins > Add > Add marketplace > `chirag-jethava-origin/chirag-UI-Agent`, then add **chiragagent** (and **create-new-ui**) from Discover.

In Claude Code:

```
/plugin install chiragagent --marketplace chirag-jethava-origin/chirag-UI-Agent
```

CreateNewUI is installed with it automatically as a dependency (Claude Code). In claude.ai, turn on both plugins.

## Use

Type `/ChiragAgent` (or `/chiragagent`) in a chat. The agent:

1. Asks your role: **Designer** or **Developer**.
2. Asks what you want to do:
   - Designer: new UI design, or update an existing UI.
   - Developer: create and implement a new UI, or implement an existing design.
3. Asks the questions for that path **one at a time**, with a suggestion for each, and never repeats a question you already answered.
4. Shows a Brief and a plan, then builds after you confirm.
5. Verifies the work (render checks for design; build, lint and tests for code) and ends with a clear summary of what is done, how it was verified, and what is left.

Designs are produced with the CreateNewUI pipeline: 66-color Light/Dark system from one hex, 720 × 1600 PNG previews, change rounds, and on "done" a zip with animated HTML, Figma-ready SVGs and developer handoff.

## Files

- `skills/chiragagent/SKILL.md` — the agent flow
- `skills/chiragagent/references/designer-workflow.md` — Designer questions, audit and production
- `skills/chiragagent/references/developer-workflow.md` — Developer questions, project analysis, stack notes
- `skills/chiragagent/references/quality-standards.md` — build rules, verification, honest final summary
