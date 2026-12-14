# Security Policy

## Supported versions

This repository is a Claude plugin marketplace. Only the latest commit on `main` is supported; every commit is a release.

## What this plugin can do

Both plugins (ChiragAgent and CreateNewUI) contain **instructions only** (Markdown skill files). It has:

- no hooks, scripts or executables,
- no MCP servers or network calls of its own,
- no credentials, tokens or secrets.

Any change that adds hooks, scripts, MCP servers or executables must be reviewed before merging.

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

- Use GitHub's **Report a vulnerability** button (Security tab → Advisories), or
- email **chirag.jethava@origininfotech.in** with the subject `SECURITY: chirag-UI-Agent`.

Include what you found, how to reproduce it, and the commit or file affected. You will get a reply within 5 working days. Confirmed issues are fixed on `main`; because users track `main`, the fix reaches everyone automatically.

## Rules for contributors

- Never commit secrets, API keys or personal data.
- Keep the plugin instruction-only unless a reviewed change says otherwise.
- All changes to `main` should go through the **Validate plugin** check.
