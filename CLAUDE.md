# Grimoire

Public repo for sharing useful Claude skills, tips, and tricks.

## Structure

```
grimoire/
├── CLAUDE.md
├── README.md
├── commands/
│   └── <skill-name>.md
└── skills/
    └── <category>/
        └── <skill-name>/
            └── SKILL.md
```

Each `SKILL.md` follows the Claude skill format with YAML frontmatter (`name`, `description`) and markdown content.

Each command file in `commands/` is a thin shim with a `description` frontmatter field and a one-liner that delegates to the skill via `$ARGUMENTS`. Commands and skills are 1:1 — every skill should have a paired command.

## Adding Skills

- Group skills by category under `skills/` (e.g., `job-hunting`, `coding`, `writing`)
- One skill per directory, always named `SKILL.md`
- Keep frontmatter accurate — the `description` field is what users see in skill listings
- Add a matching command file at `commands/<skill-name>.md`

## Intent

Skills install to `~/.claude/skills/<skill-name>/SKILL.md`. Commands install to `~/.claude/commands/<skill-name>.md`. Both are needed for the `/<skill-name>` slash command to work in Claude Code.
