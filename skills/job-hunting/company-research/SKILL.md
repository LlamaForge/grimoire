---
name: Company Research
description: Research a company for job application purposes. Produces a compiled research summary and archives all source material.
---

# Company Research

Research a company for job application purposes. Produces a filled-in research checklist and archives all source material.

## Usage

`/company-research <company name> [job posting URL]`

## Instructions

You are helping the user research a company they're considering applying to. Follow these steps exactly.

### Step 1 — Set up the directory

Create `jobs/<company-slug>/research/` if it doesn't exist. The company slug is the company name lowercased with spaces replaced by underscores (e.g. "Afresh Technologies" → `afresh`; use a short, obvious slug).

### Step 2 — Fetch the job posting (if URL provided)

Fetch the job posting URL. Save the raw content to `jobs/<slug>/research/job_posting.md` with a source URL header and fetch date.

### Step 3 — Run research searches in parallel

Run all of the following searches simultaneously:

1. `<company> company overview funding 2025 2026`
2. `<company> engineering blog tech stack data`
3. `<company> Glassdoor reviews 2025 2026`
4. `<company> layoffs news leadership 2025 2026`
5. `<company> interview process`

### Step 4 — Fetch promising URLs in parallel

From the search results, identify the best 4-6 URLs to fetch. Prioritize:
- Official company website (main page + careers/about)
- Most recent funding announcement (PR Newswire, TechCrunch, etc.)
- Tech stack source (Himalayas, StackShare, engineering blog)
- Glassdoor (may return 403 — save snippets from search results if so)
- Any product blog posts
- Any engineering blog posts
- Interview process pages (Glassdoor, Blind snippets, Notion careers pages)

Fetch them in parallel. Save each fetched page to `jobs/<slug>/research/` as a descriptive markdown filename (e.g. `techcrunch_series_b.md`, `afresh_com_overview.md`). Each file must include a source URL and fetch date at the top.

### Step 5 — Save Glassdoor/review snippets

If Glassdoor blocks the fetch (403), save a file `jobs/<slug>/research/glassdoor_snippets.md` with whatever review content was available in the search snippets. Note clearly that it's partial/snippet-only.

### Step 6 — Write the compiled research summary

Write `jobs/<slug>/company_research.md` using the structure below. Be honest about gaps — if something wasn't surfaced, say so rather than leaving a blank or fabricating.

---

```markdown
# <Company> — Company Research

**Date:** <date>
**Source:** <how this came up — recruiter, job board, referral, etc.>
**Role:** <title and team if known>
**Website:** <URL>

---

## What They Do
- What the product does and who pays for it
- The core value proposition / product thesis
- Notable customers
- Key competitors

## Company Vitals

| | |
|---|---|
| Founded | |
| Stage | |
| Total raised | |
| Last round | <amount, date, lead investor> |
| Headcount | |
| Growth | |
| Health | <layoffs? retention signals? growth vs. contraction?> |
| HQ / Remote | |

**Investors:** ...

**Funding history:**

| Round | Amount | Date | Lead |
|-------|--------|------|------|
| Seed | | | |
| Series A | | | |
| Series B | | | |

## Tech Stack
- **Tech stack:** <stated synopsis; note if unconfirmed>
- **Data maturity:** ...
- **Engineering blog:** ...

| Layer | Technologies |
|-------|-------------|
| Cloud | |
| Backend | |
| Frontend | |
| Databases | |
| Data / pipelines | |
| Auth | |
| Observability | |
| CI/CD | |
| Security | |

Note any relevant absences (e.g. no Spark/Kafka/Kubernetes).

## The Role & Team
- **What's open:** ...
- **Role focus:** ...
- **Seniority:** ...
- **Scope:** ...
- **Comp:** <stated range or estimate; note if unconfirmed>
- **Why the role is open:** <stated reason; note if unconfirmed>

**What they look for:** (from job description language)

**Culture emphasis:** (any hiring philosophy language — "we hire for slope", etc.)

## Culture & Benefits

- Remote policy and office situation
- Team size and ownership model
- Engineering culture signals (blog, talks, etc.)
- Glassdoor signal: <rating, common themes, recency>

**Benefits (if found):**
- Health/dental/vision
- 401(k)
- PTO
- Equity
- Other

## Interview Process

What's known about the process — stages, format, who's involved, what the technical challenge looks like. Note the source (Glassdoor snippets, Notion page, direct research) and how confident you are in it.


## Red Flags to Probe

- Any concerns surfaced in research
- Things that were conspicuously absent
- Anything that warrants a direct question before going deep

## Your Homework

Things that couldn't be confirmed through public research. Check these before or during the interview process.

**Look up yourself:**
- [ ] Blind reviews (requires account) — search "<company>" for insider comp and culture takes
- [ ] Levels.fyi for verified comp data if it's a larger or well-known company
- [ ] LinkedIn: look at recent departures ("past employees" filter, sorted by end date)
- [ ] LinkedIn: check tenure of the hiring manager and their direct reports

**Ask the recruiter (screen call):**
- [ ] Is this role a backfill or new headcount?
- [ ] What's the interview process and timeline?
- [ ] Confirm remote policy and which states are eligible

**Ask in the interview:**
- [ ] Why is this role open?
- [ ] How is the data/engineering team structured and where does it sit in the org?
- [ ] What does "success" look like in the first 6 months?
- [ ] What's the ratio of new customer onboarding work vs. platform improvement work?
- [ ] How are headcount decisions made — has the team grown or contracted recently?
- [ ] What does the equity/options situation look like (for private companies)?
- [ ] What happened to the perks/benefits that were cut? (if Glassdoor flagged this)

## Recent News

Bullet list of notable news from the past 12–18 months. Include launches, funding, leadership changes, layoffs.

## Leadership

| Name | Role | Background |
|------|------|------------|
| | | |

Note anything relevant: new hires, recent departures, founder involvement in eng, etc.

## Sources
- [Title](URL)
```

---

### Step 7 — Output the summary in the conversation

Print the full contents of `company_research.md` in the conversation so the user can read it without opening the file.

## Notes

- Don't invent information. If a data point wasn't found, say "not surfaced" and suggest where to look (e.g. "ask the recruiter").
- Glassdoor often blocks fetches — always try, but fall back to search snippets and note the limitation.
- Engineering blogs on Medium and similar SPA sites often don't render — note this if it happens.
- If the job posting URL is not provided, search for open roles at the company and note what was found.
- Always save source files before writing the summary — the summary should be synthesized from what was actually fetched, not from memory.
- Notion pages at companies often JS-render and return blank — note this and try to infer content from search snippets or other sources.
