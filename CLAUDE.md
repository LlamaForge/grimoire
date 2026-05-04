# Grimoire

Public repo for sharing useful Claude skills, tips, and tricks.

## Structure

```
grimoire/
├── CLAUDE.md
├── README.md
└── skills/
    └── <category>/
        └── <skill-name>/
            └── SKILL.md
```

Each `SKILL.md` follows the Claude skill format with YAML frontmatter (`name`, `description`) and markdown content.

## Adding Skills

- Group skills by category (e.g., `job-hunting`, `coding`, `writing`)
- One skill per directory, always named `SKILL.md`
- Keep frontmatter accurate — the `description` field is what users see in skill listings

## Intent

This repo is structured so skills can be copied directly into `~/.claude/skills/<skill-name>/SKILL.md`, or eventually wrapped in a Claude plugin for one-command install.
