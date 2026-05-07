# Fetch Jobs Skill

A Claude skill for checking what roles are currently open at a company and saving the postings locally. Designed to complement the `company-research` skill — use that for a full briefing, use this to quickly check what's open and whether anything is worth pursuing.

## What you get

For each run, the skill produces:

- A compact role table in chat showing every open role, with fit labels if a candidate profile is available
- `companies/{slug}/jobs/{Role Title}.md` — full posting text saved for each relevant role
- Tracker suggestions (if `tracker.md` is present) for moving companies between Watching and Applying

## Installation

Drop the folder into your skills directory:

```text
~/.claude/skills/fetch-jobs/
├── SKILL.md
└── README.md
```

## How to use it

Trigger with natural language or the `/fetch-jobs` slash command:

- "What's open at Stripe right now?"
- "Check jobs at Databricks"
- "Save this job posting: https://…"
- `/fetch-jobs Rippling`

The skill works best when you give it a company name or a direct job URL. If you give it a URL, it fetches and saves that specific posting. If you give it just a name, it finds the careers page and lists everything open.

## Candidate profile

If a `profile.md` file exists in the same directory as `companies/`, the skill uses it to score each role as **Strong fit**, **Possible**, or **Pass** and only saves postings for roles that aren't a clear pass. If no profile is found, it asks a few quick questions and optionally saves your answers for future runs.

Profile format (only include fields you care about):

```markdown
# Candidate Profile

**Target roles / tech:** <e.g. data engineering, backend Python, ML infra>
**Preferred level:** <e.g. Senior or Staff>
**Comp floor:** <e.g. $180K total comp>
**Location preference:** <remote only | hybrid OK | open>
```

## Tracker integration

If a `tracker.md` file exists in the same directory as `companies/`, the skill checks the company's current status in the tracker and suggests updates after fetching roles — for example, moving a company from Watching to Applying when a strong-fit role is found, or updating the "Check Back When" note when more specifics are known. Tracker edits are always suggested, never made automatically.

The tracker format the skill expects:

```markdown
## Applying
| Company | Status | Notes | Research |

## Watching
| Company | Careers Page | Check Back When | Notes | Research |

## Pass
| Company | Careers Page | Date | Reason |
```


Neither `profile.md` nor `tracker.md` is required — the skill works without them.

## Known limitations

Careers pages are often JavaScript-rendered and come back empty on a direct fetch. When that happens the skill falls back to searching the company's job board directly (Greenhouse, Lever, Ashby, Workable, etc.) rather than retrying the main site. You may occasionally need to paste a posting manually if the board is behind a login wall.

This skill does not update `company_research.md`. If a posting reveals a significant stack change or other new information, it will flag it in chat and suggest running `/company-research` to refresh the full briefing.
