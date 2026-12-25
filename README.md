# lucas-marketplace

Personal plugin marketplace for Claude and Claude Code. Plugins are grouped by topic.

## Install

```bash
claude plugin marketplace add <github-user>/lucas-marketplace   # or a local path
claude plugin install authoring@lucas-marketplace
```

## Plugins

| Plugin | Description |
| :- | :- |
| `authoring` | Skills for authoring Claude Code extensions |

## Develop

```bash
npm install   # commitlint + lefthook git hooks
claude plugin validate . --strict
claude --plugin-dir plugins/authoring
```

See `CLAUDE.md` for conventions and how to add a plugin.
