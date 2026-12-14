# CreateNewUI

**CreateNewUI** by Origin Infotech is a Claude plugin that designs app screens step by step, the way a senior product designer works.

Repository: https://github.com/chirag-jethava-origin/chirag-UI-Agent

This repository is the **single source of truth**. It is a Claude plugin marketplace: every Claude account, project or machine that adds it gets the plugin from here. Edit the skill in this repository, commit, and the change reaches everyone who uses it.

- Marketplace name: `createnewui`
- Plugin: `create-new-ui`
- Install id: `create-new-ui@createnewui`
- Skill command: `/create-new-ui`

---

## 1. Add it in Claude (claude.ai, desktop app)

1. Open **Customize** in the left sidebar, then the **Plugins** tab (or go to claude.ai/customize).
2. Click **Add**, then **Add marketplace**.
3. Choose **Add from a repository** and enter:
   ```
   chirag-jethava-origin/chirag-UI-Agent
   ```
4. Open the **Discover** tab, find **create-new-ui**, and click **Add**.
5. Start a new chat and type `/create-new-ui`.

If you uploaded `create-new-ui.plugin` by hand before, remove that copy first so the skill isn't loaded twice.

## 2. Add it in Claude Code (terminal)

```bash
claude plugin marketplace add chirag-jethava-origin/chirag-UI-Agent
claude plugin install create-new-ui@createnewui
```

Or in one step inside a session:

```
/plugin install create-new-ui --marketplace chirag-jethava-origin/chirag-UI-Agent
```

Then turn on auto-update once: run `/plugin`, open **Marketplaces**, select **createnewui**, and turn on **auto-update**.

## 3. Add it to a project, for everyone who works in it

Copy [`examples/project-settings.json`](examples/project-settings.json) into the project as `.claude/settings.json` (or merge the two keys into an existing one) and commit it:

```json
{
  "extraKnownMarketplaces": {
    "createnewui": {
      "source": { "source": "github", "repo": "chirag-jethava-origin/chirag-UI-Agent" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "create-new-ui@createnewui": true
  }
}
```

When a teammate opens the project in Claude Code and trusts the folder, the marketplace is registered with auto-update on. Each teammate installs the plugin once:

```bash
claude plugin install create-new-ui@createnewui --scope project
```

## 4. Add it for a whole company (Team / Enterprise)

An Owner can put the same two keys in **Organization settings > Claude Code > Managed settings**, so every machine gets the plugin with auto-update and users can't turn it off.

---

## How updates work

1. Edit the skill on GitHub: `plugins/create-new-ui/skills/create-new-ui/SKILL.md` (or `references/pro-design-standards.md`).
2. Commit to `main`. The **Validate plugin** check runs on every push.
3. Everyone who added the marketplace gets the new version:
   - **Claude Code with auto-update on**: in the background, at the next session start.
   - **Claude Code without auto-update**: when they run `/plugin marketplace update createnewui`.
   - **claude.ai / desktop**: when Claude refreshes the marketplace. If a change doesn't show up, open the marketplace on the Plugins page and refresh or update it.

`plugin.json` deliberately has **no `version`** field. That way every commit counts as a new version, so you never have to bump a number. If you ever want controlled releases instead, add `"version": "1.0.0"` to `plugin.json` and raise it on each release; users then get updates only when the number changes.

## Repository layout

```
chirag-UI-Agent/
├── .claude-plugin/
│   └── marketplace.json          # marketplace catalog (name: createnewui)
├── plugins/
│   └── create-new-ui/            # the plugin
│       ├── .claude-plugin/plugin.json, icon.png
│       ├── skills/create-new-ui/
│       │   ├── SKILL.md          # the skill — edit this to update everyone
│       │   └── references/pro-design-standards.md
│       ├── README.md
│       └── LICENSE
├── examples/project-settings.json  # drop into a project's .claude/settings.json
├── .github/workflows/validate.yml  # checks every push
├── CHANGELOG.md
├── SECURITY.md                     # security policy and how to report issues
└── LICENSE
```

## Security

See [SECURITY.md](SECURITY.md). The plugin is instruction-only: no hooks, scripts, MCP servers or secrets.

## License

MIT © Chirag Jethva, Origin Infotech. See [LICENSE](LICENSE).
