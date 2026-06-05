# Using this repo with Cursor

This project includes a Cursor project rule so the Linus-inspired review guidelines apply automatically when working in this repository.

## In this repository

1. Open the folder in Cursor.
2. The rule [`.cursor/rules/linus-guidelines.mdc`](.cursor/rules/linus-guidelines.mdc) is committed with `alwaysApply: true`.
3. Confirm it under **Settings -> Rules** if needed.

## Use the same guidelines in another project

Copy `.cursor/rules/linus-guidelines.mdc` into that project's `.cursor/rules/` directory. Merge with existing rules if the target project already has review or coding rules.

## Claude Code vs Cursor

- **Claude Code / Codex plugin:** Use `skills/linus-guidelines/SKILL.md` through the plugin metadata in `.claude-plugin/plugin.json`.
- **Cursor:** Use the committed `.cursor/rules/` file. Cursor does not read `.claude-plugin/` by default.

## For contributors

When changing the four principles or output templates, keep these files aligned:

- `skills/linus-guidelines/SKILL.md`
- `linus-guidelines.md`
- `.cursor/rules/linus-guidelines.mdc`
- `README.md` and `README.zh.md`
