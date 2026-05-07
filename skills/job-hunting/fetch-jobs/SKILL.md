---
name: fetch-jobs
description: Fetch and save current job openings for a company. Use when checking what roles are open at a tracked company, when the user pastes a job URL, or for periodic checks on companies in the Watching list. Does NOT redo company research — just fetches postings and saves them to companies/<slug>/jobs/. Triggers on phrases like "what's open at {company}", "check jobs at {company}", "save this job posting", or when a job URL is shared.

---

# Fetch Jobs

## Inputs

- **Company name or slug** — required. Ask if not provided.
- **Job URL(s)** — optional. If provided, fetch and save those specific postings. If not provided, find the careers page and list what's open.

## Process

### 1. Resolve the company slug

Use the existing slug from `companies/` if the company is already tracked. If it's a new company not yet in `companies/`, create the directory.

### 1.5. Check for tracker.md (optional)

Look for `tracker.md` in the same directory as `companies/`. This file is optional — if it doesn't exist, skip all tracker steps.

If found, it tracks companies across four sections: **Applying**, **Watching**, **Pass**, and others. Each section is a markdown table.

- **Applying** columns: `Company | Status | Notes | Research`
- **Watching** columns: `Company | Careers Page | Check Back When | Notes | Research`
- **Pass** columns: `Company | Careers Page | Date | Reason`

Note which section (if any) the target company already appears in. Hold this — after step 6 you'll use it to suggest tracker updates.

### 2. Get the careers page

If a job URL was provided, skip to step 3.

Otherwise, find the careers page. Try these patterns in order, stopping at the first that works:
- `<company>.com/careers`
- `<company>.com/jobs`
- `<company>.com/work-with-us`
- `<company>.com/join`
- `<company>.com/join-us`

If none of those load, search `<company> careers site:<company>.com` to find the canonical URL.

Companies that host on external job boards (Greenhouse, Lever, Ashby, Workable, Rippling, Jobvite) often redirect from their own careers page — follow the redirect.

### 3. Identify open roles

Scan the careers page (or search results if JS-rendered) for open roles. For each role:
- Title
- Team / department
- Location / remote eligibility
- Link to the full posting

If the careers page is JS-rendered and shows nothing, search `<company> jobs site:greenhouse.io OR site:lever.co OR site:ashbyhq.com OR site:workable.com` to find the board.

### 3.5 Load or build the candidate profile

Check for `profile.md` in the same directory as `companies/`.

- **If found:** load it and use it for fit scoring in step 4.
- **If not found:** ask:

  > To filter roles by fit, I need a quick profile. Answer any you'd like — skip any question to omit that filter.
  > 1. Target roles / tech stack (e.g. "data engineering, dbt/Snowflake/Python")
  > 2. Preferred level (e.g. "Senior or Staff")
  > 3. Comp floor (e.g. "$180K total comp")
  > 4. Location preference (remote only / hybrid OK / open)
  >
  > Save as `profile.md` for future runs? (yes / no — answering no uses it just for this run)

  If the user skips all questions or declines, skip fit-scoring entirely and list all roles without labels.

`profile.md` format (save only fields the user provided):

```markdown
# Candidate Profile

**Target roles / tech:** <e.g. data engineering, backend Python, ML infra>
**Preferred level:** <e.g. Senior or Staff>
**Comp floor:** <e.g. $180K total comp>
**Location preference:** <remote only | hybrid OK | open>
```

### 4. Filter and flag relevant roles

If a profile is loaded, cross-check each open role against it and mark: **Strong fit** / **Possible** / **Pass** with a one-line reason.

Flag any role where:
- The tech stack clearly mismatches the target roles
- The level appears significantly under- or over-leveled
- Stated comp falls below the comp floor (or comp is undisclosed — worth noting)
- Location requirement conflicts with the location preference

If no profile is loaded, list all roles without fit labels.

### 5. Save postings for relevant roles

If a profile is loaded, save postings for each role marked Strong fit or Possible. If no profile, save all roles.

Fetch the full job posting and save to `companies/<slug>/jobs/<Role Title>.md`.

File format:
```markdown
**Source:** <URL>
**Fetched:** <date>

<full job description text>
```

Use the actual job title as the filename. If the title is generic ("Software Engineer"), add context from the team or level: `Software Engineer - Data Platform.md`.

### 6. Output in chat

List what was found in a compact table:

```
**Open roles at <Company>** (as of <date>)

| Role | Fit | Notes |
|------|-----|-------|
| Senior Data Engineer | Strong fit | Snowflake+dbt stack, $170–200K, remote ✓ |
| Staff ML Engineer | Possible | Python/infra focus; ML not a primary target |
| Frontend Engineer | Pass | Primarily React/TypeScript |

Saved: `companies/<slug>/jobs/Senior Data Engineer.md`
```

If fit-scoring was skipped (no profile), omit the Fit column.

If nothing relevant is open, say so clearly and suggest checking back when a matching role opens.

If the company has no publicly listed openings at all, note that too.

### 6.5. Suggest tracker updates (if tracker.md was found)

After the role table, add a short "Tracker" line suggesting what to update — don't make changes automatically, just surface what makes sense:

- **Company not in tracker + strong-fit or possible role found** → suggest adding to Applying with a one-line note summarizing the role, comp, and fit.
- **Company in Watching + strong-fit role found** → suggest moving to Applying. Include a draft row with Status "Researching" and a note covering role title, comp, and stack fit.
- **Company in Watching + no fit roles** → suggest updating the "Check Back When" field if something more specific is now known (e.g. "Staff Data Eng role opens" rather than a generic note).
- **Company in Applying** → no tracker change needed; just note what was found inline.
- **Company not in tracker + no relevant roles** → suggest adding to Watching with the careers page URL and a "Check Back When" condition.
- **Company in Pass** → note the status, don't suggest any tracker change.

Format the suggestion as a blockquote so it's visually distinct from the role table:

```
> **Tracker:** Suggest moving Acme from Watching → Applying.
> Draft row: `| Acme | Researching | Senior Data Engineer; $170–200K; Snowflake+dbt stack — strong fit | [companies/acme](companies/acme/) |`
```

---

## Notes & constraints

- This skill does NOT update `company_research.md`. If a posting reveals substantial new information (e.g. a major stack change), note it in chat and suggest running `/company-research` to update the full file.
- If company research doesn't exist yet for this company, note it in chat: "No company research on file — run `/company-research` for a full briefing."
- Do not re-save a job posting that's already in `companies/<slug>/jobs/` unless the posting has changed.
- Careers pages are often JS-rendered. If a direct fetch comes back empty, go to search snippets or the job board directly — don't retry the main site.
- Keep the output tight. The user wants to know what's open and whether it's worth caring about, not a wall of text.
- `tracker.md` is optional. Never create it, never error if it's absent. Only integrate with it when it already exists at the same level as `companies/`.
- Suggest tracker edits — don't make them. The user owns the tracker; surface draft rows they can paste in.
