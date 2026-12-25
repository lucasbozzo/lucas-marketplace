# lucas-marketplace

Personal Claude Code plugin marketplace. One plugin per topic.

## Layout
- `.claude-plugin/marketplace.json` is the catalog. `metadata.pluginRoot` is `./plugins`, but keep `source` as `./plugins/<name>` for clarity.
- `plugins/<name>/` holds each plugin. Only `.claude-plugin/plugin.json` lives in `.claude-plugin/`; `skills/`, `agents/`, `hooks/hooks.json`, `.mcp.json` sit at the plugin root.
- `templates/plugin/` is the scaffold for a new plugin.

## Rules
- The marketplace entry `name` must equal the plugin's `plugin.json` `name`. Plugin names must not start with `claude-` or `anthropic-`.
- Set `version` in `plugin.json` only (it wins over the marketplace entry). Bump it on every change users should receive.
- Prefer `skills/` over `commands/`. Keep each `SKILL.md` under 500 lines.
- Use `${CLAUDE_PLUGIN_ROOT}` for bundled files and `${CLAUDE_PLUGIN_DATA}` for state that must survive updates.
- Run `claude plugin validate . --strict` after every edit; CI does the same.

## Releasing
Automated by release-please (manifest mode, one release PR per plugin). Hosted installs update only when `plugin.json` `version` changes; release-please makes that bump.
1. Commit with Conventional Commits (`feat(authoring): ...`, `fix: ...`, `feat!: ...`). commitlint enforces this locally via lefthook; `pr-title.yml` enforces the squash-merge title in CI.
2. Merge to `main`. release-please opens or updates a release PR per changed plugin: bumps `plugins/<name>/.claude-plugin/plugin.json`, updates `plugins/<name>/CHANGELOG.md`.
3. Merge the release PR. It tags `<name>--v<version>` and creates a GitHub Release.
4. Consumers run `claude plugin marketplace update`, then `claude plugin update <name>@lucas-marketplace`, or enable per-marketplace auto-update in `/plugin` (off by default for third-party marketplaces).

Never edit `version` or `.release-please-manifest.json` by hand.

## Adding a plugin
1. `cp -r templates/plugin plugins/<name>` and edit `plugin.json`.
2. Add an entry to `marketplace.json`.
3. Add the package to `release-please-config.json` (copy the `plugins/authoring` block) and `.release-please-manifest.json` (`"plugins/<name>": "0.1.0"`).
4. Validate, then test with `claude --plugin-dir plugins/<name>`.

## Setup
`npm install` installs commitlint and lefthook and registers the git hooks.
