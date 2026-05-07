---
name: company-research
description: Research a company for a job. Use when the user is interviewing at, applying to, evaluating an offer from, or sizing up a potential employer — triggers on phrases like "research {company}", "I have an interview at {company}", "should I apply to {company}", "what do I need to know about {company}", or when a job posting URL is shared with intent to apply. Auto-detects company stage (early startup, growth, late-stage private, public, bootstrapped) and tailors the homework and interview-question sections to that stage. Produces a tight briefing at companies/{slug}/company_research.md and archives source material under companies/{slug}/research/ with an index.

---

# Company Research

## Inputs

- **Company name** — required. Ask if not provided.
- **Job posting URL** — optional but useful. The posting is the single best primary source for the actual tech stack.

## Process

### 1. Set up the directory

Create `companies/<slug>/research/` if it doesn't exist. The slug is a short, obvious lowercased form of the company name (e.g. "Afresh Technologies" → `afresh`, "Stripe Inc." → `stripe`).

### 2. Get the current date

Funding/news queries need real years, not stale ones. Use bash `date +%Y` to get the current year. Refer to it and the previous year in queries. Never hard-code years in this file.

### 3. Fetch the job posting (if provided)

Save to `companies/<slug>/research/job_posting.md` with a source URL and fetch date header. Extract any tech stack mentions verbatim — frameworks, languages, cloud providers, data tools — these go directly into the Tech Stack table later, ahead of any third-party tracker.

### 4. Run searches in parallel

Run these all at once. Substitute `<YEAR>` and `<YEAR-1>` with the current and previous year. The first six are general queries; the last three target aggregators that consistently carry useful snippets even when the underlying gated sites can't be fetched.

1. `<company> company overview funding <YEAR-1> <YEAR>`
2. `<company> engineering blog tech stack`
3. `<company> Glassdoor reviews <YEAR-1> <YEAR>`
4. `<company> layoffs leadership news <YEAR-1> <YEAR>`
5. `<company> interview process site:reddit.com OR site:teamblind.com OR site:glassdoor.com`
6. `<company> employees headcount site:linkedin.com`
7. `<company> site:tracxn.com OR site:sacra.com OR site:cbinsights.com` — funding, valuation, headcount aggregators
8. `<company> site:levels.fyi` — verified comp data (best for growth-stage and larger)
9. `<company> site:news.ycombinator.com` — insider commentary on launches, layoffs, leadership

### 5. Fetch top URLs in parallel

Two-tier fetch policy. Don't waste turns fighting blocks.

**Fetch directly** (these usually work):

- Official company site (homepage + careers/about)
- Most recent funding announcement on TechCrunch, PR Newswire, BusinessWire, the company's own newsroom
- Engineering blog hosted on the company's own subdomain (e.g. `engineering.<company>.com`, `<company>.com/blog`, `<company>.com/engineering`)
- Recent product launches on the company's blog or major tech press
- Hacker News threads
- GitHub org/profile if relevant
- Wikipedia for established companies

**Skip the direct fetch — go straight to search snippets** (these almost always 403, JS-render, or require login):

- Glassdoor (any URL)
- LinkedIn (any URL — including company pages and employee searches)
- Crunchbase, PitchBook, CB Insights detail pages
- Levels.fyi detail pages
- Blind / TeamBlind threads
- Reddit (snippets are reliable; direct fetches less so)
- Medium and Notion-hosted pages (JS-render to empty)
- Indeed, Comparably, Built In review pages

For skipped sources, save the search-result snippets to `companies/<slug>/research/<source>_snippets.md` with a header line: `# <Source> — snippet-only (gated/JS-rendered, not fetched directly)`. This is the **normal path** for these sources, not a failure mode — narrate them as snippet-sourced rather than as "blocked."

### 6. Edge cases

- **No engineering blog exists** — Note the absence in the summary. That's a signal about engineering culture, not a fetch failure.
- **A directly-fetched page comes back empty** (just nav chrome, "loading…", or a redirect to a login wall) — treat it as JS-rendered, fall back to search snippets, label the snippet file accordingly. Don't retry.
- **Search returns nothing for a query** — Note the gap in the summary as "not surfaced." Don't fabricate; don't fetch random adjacent pages hoping something appears.
- **Disambiguation needed** — If the company name is ambiguous (e.g. "lattice" — multiple companies exist ex. lattice.com (HR SaaS) or latticesemi.com (chips)), fetch the canonical domain first to confirm what you're researching, then build searches around the actual company name from that homepage. Add a "Disambiguation" line at the top of the summary stating which company this is and which it is NOT.

### 7. Detect company stage

Classify into one of:

- **early** — pre-seed / seed / Series A, < ~50 people
- **growth** — Series B–D, ~50–500 people
- **late_private** — Series E+ / pre-IPO / > 500 people, still private
- **public** — listed on a stock exchange
- **bootstrapped** — no VC funding visible, or explicitly self-funded / profitable

Signals to use: most recent funding round and date, headcount on LinkedIn, public-vs-private status, founder commentary, age of the company. Pick the closest fit when signals conflict, and call out uncertainty.

State the detected stage and your one-line reasoning at the top of the summary so the user can override.

### 8. Write the summary

Save to `companies/<slug>/company_research.md` using the template below. **Omit sections that have nothing real in them** — don't leave empty skeletons. "Not surfaced" is fine when called for; never fabricate. Pull the right question bank for the detected stage from the banks at the bottom of this file.

### 9. Write the source index

Save `companies/<slug>/research/index.md` listing each archived source file with a one-line description and the source URL. Format:

```
# Sources Index
- `job_posting.md` — Original posting (acme.com/careers/123), fetched <date>
- `techcrunch_series_b.md` — Series B announcement (TechCrunch), Mar <YEAR>
- `glassdoor_snippets.md` — Review snippets only (Glassdoor not fetched directly)
- `tracxn_snippets.md` — Funding and headcount aggregator snippets
```

This makes it easy to revisit specific sources later without re-running the research.

### 10. Track blocked URLs and surface them inside Homework

Throughout steps 4–6, keep a running list of every URL that came back blocked, 403'd, JS-rendered to empty, or otherwise didn't yield full content — including the snippet-mode sources you didn't even try to fetch. For each one, note in one short phrase what content was being hoped for (e.g. "full Glassdoor reviews," "Levels.fyi comp detail," "headcount tenure breakdown").

Add a fourth subsection to the **Your Homework** section of the report: **Rescue blocked URLs (optional)**. Tier it:

- **High-value** — would meaningfully change the report if rescued. Usually 0–2 URLs. Examples: top Glassdoor reviews when the culture section is the thin link, a specific Levels.fyi page when comp is decision-critical, a specific Blind thread with a strong snippet signal.
- **Other** — everything else that hit a wall. The user may or may not care to rescue these.

Format:

```markdown
**Rescue blocked URLs (optional):**

Open any of these in your browser, save as markdown (preferred — see README) or PDF, and paste/upload back to deepen the relevant section without redoing the rest.

High-value (would meaningfully change the report):
- https://glassdoor.com/Reviews/Acme-... — full reviews to close the culture red flag
- https://levels.fyi/companies/acme — verified comp bands

Other:
- https://crunchbase.com/organization/acme — funding history detail
- https://linkedin.com/company/acme/people — headcount tenure breakdown
- https://medium.com/acme-engineering/post-x — engineering blog post
```

Reference the count in the chat output (next step) so the user knows where to look. If absolutely nothing was blocked (rare), omit this subsection.

### 11. Output in chat

Post the file link followed by a 5-line TL;DR. **Do not paste the full doc into chat.** If the Homework section ended up with a "Rescue blocked URLs" subsection, add a single line below the TL;DR noting the count.

```
[View the research](computer://...path to company_research.md...)

- **What:** <one sentence on what they do>
- **Stage:** <early/growth/late_private/public/bootstrapped> — <size, last raise>
- **Best signal:** <strongest positive>
- **Red flag:** <strongest concern>
- **Probe:** <single most important thing to ask before going deep>

_<N> blocked URLs (incl. <H> high-value) under Homework — paste/upload any to deepen specific sections._
```

If nothing was blocked, omit the trailing line.

---

## Summary template

Use this structure. Skip any section where you have nothing concrete.

```markdown
# <Company> — Company Research

**Date:** <date>
**Stage:** <early | growth | late_private | public | bootstrapped> — <one-line reasoning, e.g. "Series B Mar 2024, ~180 on LinkedIn">
**Source:** <how this came up — recruiter, job board, referral>
**Role:** <title and team if known>
**Website:** <URL>

## What They Do
- Product, who pays, value prop
- Notable customers
- Key competitors

## Vitals

| | |
|---|---|
| Founded | |
| Stage | |
| Total raised | |
| Last round | <amount, date, lead> |
| Headcount | |
| HQ / Remote | |
| Health | <growth signals, layoffs, retention> |

**Investors:** ...

## Tech Stack

Pull from the job posting first, engineering blog second, third-party trackers last. Mark any layer "(unconfirmed)" if it came from StackShare/Himalayas only.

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

Note relevant absences (e.g. no Spark/Kafka/Kubernetes) only if material to the role.

## The Role
- What's open
- Focus / scope / seniority
- Comp (stated or estimated; mark unconfirmed)
- Why the role is open (stated or unconfirmed)

**What they look for:** <from job description language>

## Culture & Benefits
- Remote policy
- Engineering culture signals
- Glassdoor: <rating, themes, recency — or "snippet-only">
- Benefits surfaced

## Interview Process
What's known, with source. Note confidence (full page vs. snippets).

## Red Flags to Probe
- Concerns surfaced
- Conspicuous absences
- Anything warranting a direct question before going deep

## Your Homework
<Use the stage-tailored set from the question banks at the bottom of the skill file. Three subsections from the bank: "Look up yourself," "Ask the recruiter," "Ask in the interview." Add a fourth subsection — "Rescue blocked URLs (optional)" — populated per step 10, tiered into high-value and other. Omit the rescue subsection only if literally nothing was blocked.>

## Recent News
Bullet list, past 12–18 months. Launches, funding, leadership, layoffs.

## Leadership

| Name | Role | Background |
|------|------|------------|
| | | |

## Sources
- [Title](URL)
```

---

## Stage-tailored question banks

Pick the bank matching the detected stage. Each bank populates the three subsections of "Your Homework" in the summary.

### early (pre-seed / seed / Series A)

**Look up yourself:**

- Founder backgrounds (LinkedIn, prior companies, prior exits)
- Cap-table signals (AngelList, Crunchbase) — board composition, investor reputation
- Estimate runway from last raise + plausible burn
- Any cofounder departures or early exec turnover

**Ask the recruiter (screen call):**

- Current burn and runway
- Customer traction — paying customers, ARR if disclosed
- Next-milestone metrics (Series A/B targets)
- Option pool size and equity refresh policy
- Vesting cliff and acceleration on change of control

**Ask in the interview:**

- Who are the first 10–20 customers and how were they acquired
- How is the product roadmap decided — founder-led, customer-led, hybrid
- What does the 12-month plan look like and what would derail it
- How are technical decisions made — what would you push back on today
- What would you change about engineering today if you could

### growth (Series B–D)

**Look up yourself:**

- Levels.fyi for comp (often partial at this stage)
- Blind for insider takes (requires account)
- LinkedIn: recent departures (past employees filter, sorted by end date)
- LinkedIn: tenure of hiring manager and skip-level
- Any down-round or layoff news in the past 18 months

**Ask the recruiter (screen call):**

- Backfill or new headcount
- Why the role is open
- Interview process and timeline
- Remote policy and eligible states/countries
- Equity refresh cadence

**Ask in the interview:**

- How is the team structured and where does it sit in the org
- What does success look like in the first 6 months
- Ratio of new feature work vs. platform/scale work
- Has the team grown or contracted in the last year
- What changed at the last fundraise — strategy, hiring bar, ownership
- For private companies: equity/options situation, last 409A

### late_private (Series E+ / pre-IPO)

**Look up yourself:**

- Levels.fyi (usually solid at this size)
- Secondary market signals (Forge, EquityZen) for last tender pricing
- Recent exec turnover — especially CFO, often an IPO signal
- News on IPO timeline / S-1 filing rumors
- Glassdoor trend — improving or declining over the last year

**Ask the recruiter (screen call):**

- IPO timeline if any
- RSU vs options, vesting schedule, refresh policy
- Internal mobility — how often do people change teams
- Comp band for the level — willingness to share

**Ask in the interview:**

- Which org / division and how does it interact with the rest of the company
- How are decisions made — top-down, team-led, RFC culture
- Where does bureaucracy slow you down — what's the floor
- How is performance evaluated and calibrated
- What's the attrition story on this team in the last year

### public

**Look up yourself:**

- Latest 10-K and most recent earnings call (look for division mentions)
- Stock performance over last 1–3 years
- Recent layoffs or restructuring announcements
- Levels.fyi — should be reliable at this size
- Glassdoor — division-specific reviews if findable

**Ask the recruiter (screen call):**

- Stock refresh / RSU schedule and policy
- Division-specific comp bands
- Internal mobility / transfer policy
- Sign-on stock and vesting cliff

**Ask in the interview:**

- Which BU / division and its P&L health
- Has this division had layoffs or hiring freezes
- How is engineering investment decided — division leadership or corporate
- Team stability — manager tenure, IC tenure
- Politics between this team and adjacent teams

### bootstrapped

**Look up yourself:**

- Founder interviews / podcasts (founders of bootstrapped companies talk publicly more often than VC-backed ones)
- Any disclosed revenue, profitability, or growth numbers
- Glassdoor reviews — culture is usually founder-shaped
- Recent product cadence — slow can be deliberate or a problem

**Ask the recruiter (screen call):**

- Profit-sharing, bonus structure, or any equity-equivalent
- Comp transparency and band
- Remote policy and time-zone expectations

**Ask in the interview:**

- How is engineering investment decided without VC pressure
- What's the growth pace — what does ambitious look like here
- How are technical decisions made — founder veto, team-led, hybrid
- What's the upside trajectory for someone joining now
- How does the team avoid burnout without a VC-funded clock

---

## Notes & constraints

- Save source files before writing the summary. Synthesize from what's actually fetched, not memory.
- "Not surfaced" beats fabrication. Always.
- State the detected stage and reasoning at the top — easier for the user to override than to relitigate.
- Job posting > engineering blog > third-party trackers, for tech stack truth.
- Don't directly fetch Glassdoor, LinkedIn, Crunchbase, Levels.fyi, Blind, Medium, or Notion-hosted pages — go straight to search snippets for those. It's the normal mode, not a failure.
- If only a company name was provided (no posting), search for current open roles and note what was found, but don't block on it.
- If the user later says "treat as growth" (or any other stage), regenerate just the Homework section using that bank — don't redo the research.
- If the user pastes/uploads content from a blocked URL, fold it into the relevant section, bump that section's confidence, and remove the URL from the Blocked Sources list. Don't redo the rest of the research. Pasted markdown, pasted plain text, and uploaded PDFs all work — markdown is cleanest because PDFs introduce layout artifacts.