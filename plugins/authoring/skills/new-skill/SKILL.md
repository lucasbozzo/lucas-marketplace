---
description: Scaffold a new Claude Code skill with correct frontmatter and layout. Use when asked to create, write, or add a skill.
argument-hint: "[skill-name]"
disable-model-invocation: true
---

Create a new skill named `$ARGUMENTS` (ask for a name if none was given).

1. Decide where it belongs. If the current directory is this marketplace, put it in the plugin that matches the topic under `plugins/<plugin>/skills/<name>/SKILL.md`. If no plugin fits, propose a new one and copy `templates/plugin/`.
2. Use a kebab-case folder name. The folder name becomes the command: `/<plugin>:<name>`.
3. Write frontmatter with a `description` that says what the skill does and when to use it, in third person, front-loading the trigger keywords. Add only the optional fields that are needed (`argument-hint`, `allowed-tools`, `disable-model-invocation`, `paths`).
4. Keep `SKILL.md` under 500 lines. Move long reference material into sibling files and link to them. Put runnable helpers in `scripts/` and reference them with `${CLAUDE_SKILL_DIR}`.
5. Write the body as direct instructions for Claude, not documentation for humans. Prefer concrete steps and examples over explanation.
6. If working inside a marketplace repo, run `claude plugin validate . --strict` and fix every warning.
