# grimoire

A collection of Claude skills, tips, and tricks — accumulated over time and shared openly.

## Skills

Skills are the core logic files. They live in `~/.claude/skills/<skill-name>/SKILL.md` and contain the full instructions Claude follows when a skill is invoked.

### Job Hunting

Tools for navigating the job search process strategically.

| Skill | Description |
|-------|-------------|
| [company-research](skills/job-hunting/company-research/SKILL.md) | Research a company for a job application — fetches public sources, archives them, and produces a compiled briefing with a homework checklist |
| [fetch-jobs](skills/job-hunting/fetch-jobs/SKILL.md) | Fetch and save current job openings for a company, with optional fit-scoring against a candidate profile |

## Commands

Commands are the slash-command entry points that invoke a skill. They live in `~/.claude/commands/<command-name>.md` and show up as `/<command-name>` in Claude Code.

| Command | Invokes | Description |
|---------|---------|-------------|
| [/company-research](commands/company-research.md) | company-research skill | `/company-research Stripe` |
| [/fetch-jobs](commands/fetch-jobs.md) | fetch-jobs skill | `/fetch-jobs Stripe` or `/fetch-jobs https://...` |

## How to Install

Each skill has a paired command. Install both for the full experience.

**1. Copy the skill:**

```
~/.claude/skills/<skill-name>/SKILL.md
```

**2. Copy the command:**

```
~/.claude/commands/<skill-name>.md
```

**Example — installing company-research:**

```bash
mkdir -p ~/.claude/skills/company-research
cp skills/job-hunting/company-research/SKILL.md ~/.claude/skills/company-research/SKILL.md
cp commands/company-research.md ~/.claude/commands/company-research.md
```

Then invoke with `/company-research <company name or URL>`.

## Contributing

Open a PR — new skills, improvements, and new categories all welcome.
