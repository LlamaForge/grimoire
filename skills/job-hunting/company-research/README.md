# Company Research Skill

A Claude skill for researching a company before a job application or interview. Pulls public information into a tight briefing tailored to the company's stage, and archives every source so you can revisit specific points later.

## What you get

For each company you research, the skill produces:

- `companies/{slug}/company_research.md` — a single-document briefing covering what they do, vitals, tech stack, the role, culture & benefits, interview process, red flags, stage-tailored homework, recent news, leadership, and sources
- `companies/{slug}/research/` — every fetched source saved as a markdown file, plus an `index.md` listing each one with a one-line description
- A 5-line TL;DR posted in chat with a link to the full file

The briefing only includes sections it has real content for. Reports vary in length depending on how public the company is — a small private company might run 1.5 pages, a Databricks-scale company 3+ pages.

## Installation

Drop the folder into your skills directory:

```
~/.claude/skills/company-research/
├── SKILL.md
└── README.md
```

Once it's there, Claude will load it automatically when you mention researching a company for a job. No special invocation needed.

## How to use it

You can trigger this skill with natural language or with the `/company-research` slash command:

- "Research Stripe for me, I'm interviewing next week"
- "What do I need to know about Anthropic before I apply?"
- "I have a recruiter screen at Linear tomorrow, give me a rundown"
- "Look into Watershed — here's the posting: https://…"

The skill works best when you give it:

1. The exact company name, disambiguated if needed (e.g. "lattice.com" rather than just "lattice," since several companies may share the name)
2. A job posting URL if you have one — the posting is the most reliable source for the actual tech stack

## The TL;DR format

After the research runs, you'll get a five-line summary in chat:

```
- What: <one sentence on what they do>
- Stage: <early/growth/late_private/public/bootstrapped> — <size, last raise>
- Best signal: <strongest positive>
- Red flag: <strongest concern>
- Probe: <single most important thing to ask before going deep>
```

The full report opens with a one-line stage detection and reasoning. If that call is wrong (foreign companies, recently-public, agencies, and edge cases sometimes trip it up), tell Claude "treat as growth" — or whichever stage is right — and the Homework section will regenerate without redoing the research.

## Stages and tailoring

The Homework section adapts to the company's stage. Each stage has its own three-part bank: **Look up yourself**, **Ask the recruiter**, **Ask in the interview**.

| Stage        | Definition                                 | Probes                                            |
| ------------ | ------------------------------------------ | ------------------------------------------------- |
| early        | Pre-seed / seed / Series A, < ~50 people   | Runway, founder dynamics, customer traction       |
| growth       | Series B–D, ~50–500 people                 | Layoffs, team structure, last-fundraise dynamics  |
| late_private | Series E+ / pre-IPO, > 500 people          | IPO timing, RSU vs options, bureaucracy floor     |
| public       | Listed on a stock exchange                 | Division health, stock refresh, internal mobility |
| bootstrapped | No VC funding, or self-funded / profitable | Upside without equity, growth pace, founder veto  |

The current question banks are tilted toward engineering and data roles. If you're hiring for a different function, edit the banks in `SKILL.md` directly — they're the most opinionated part of the skill.

## Known limitations

Some sites can't be fetched directly — Glassdoor, LinkedIn, Crunchbase, Levels.fyi, Blind, Reddit, and Medium- or Notion-hosted pages. Some actively reject server-side fetches (Glassdoor being the clearest example); others require a logged-in session or JavaScript rendering that isn't available in a non-browser context. The skill expects this and falls back to search-result snippets for those sources. Sections built from snippets carry "snippet-only" markers — they're not empty, but confidence is lower than a fully-fetched page.

When a section is too thin to act on, the **Your Homework** section of the report includes a "Rescue blocked URLs (optional)" subsection listing every URL that 403'd or came back empty, split into "high-value" (0–2 URLs that would meaningfully change the report) and "other" (the rest, in case you want to fill a gap that wasn't flagged as critical). Open any of them in your browser, then paste or upload the content back — Claude will fold it into the relevant section, bump that section's confidence, remove the URL from the rescue list, without redoing the rest of the research.

**Saving a webpage to feed back.** Markdown is preferred over PDF — it's cleaner text and Claude reads it natively without layout artifacts. Quick options:

- **Browser extension:** [MarkDownload](https://chrome.google.com/webstore/detail/markdownload-markdown-web/pcmpcfapbekmbjjkdalcgopdkipoggdi) (Chrome/Firefox) saves any page as a `.md` file with one click. Similar: "Markdown Web Clipper," "Save as Markdown."
- **Pandoc:** `pandoc -f html -t markdown input.html -o output.md` if you save the page as HTML first.
- **Pasting:** for short pages (a few Glassdoor reviews, a Levels.fyi row), just select the visible text and paste it directly into chat.
- **PDF fallback:** if markdown is awkward, print-to-PDF works — just expect some formatting noise.

For deep research that bypasses fetch limits entirely, [Claude in Chrome](https://claude.com/chrome) runs as a real logged-in browser session. Overkill for routine prep but useful for the one company you're seriously considering.

## Customization

Open `SKILL.md` and tweak:

- The stage thresholds in step 7 if the cutoffs don't match your sense of "early" vs. "growth"
- The summary template if you want different sections or order
- The question banks at the bottom — most opinionated, most worth personalizing
- The search queries in step 4 if your industry has reliable aggregators worth adding

The YAML frontmatter `description` controls when the skill triggers. If it's not firing on phrases you'd expect, add those phrases to the description as examples.

## Tips

- **Run it once on a company you know well** before relying on it for a real prep cycle — that calibrates how much to trust each section.
- **Don't over-fetch.** Asking the skill to research five companies in one go is fine; it parallelizes. Asking it to deeply research one company and then immediately re-research with new queries is usually wasted effort — the original sources are already archived.
- **Use the source index.** When you remember "I read something about their CFO leaving" but can't find it, `companies/{slug}/research/index.md` tells you which file to open.
- **Override the stage when needed.** If you know the company better than the public data shows (recent down round, upcoming acquisition, etc.), telling Claude the right stage upfront saves a regeneration.