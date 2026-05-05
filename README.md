# My First AI Agent Workspace

A personal workspace where I use Claude (Anthropic's AI) as a research and content assistant. Instead of giving it one-off prompts, I've built reusable **workflows** — plain English recipes the AI follows every time I trigger them.

This is a living project. I add new workflows as I find patterns worth repeating.

---

## What's in here

```
workflows/   → Step-by-step instructions the AI follows
resources/   → Reusable templates
output/      → Finished reports and deliverables
```

---

## Current workflows

### Research & Report
**File:** `workflows/research-report.md`

Give it any topic. Before searching anything, it asks five intake questions:
- How deep should the research go? (Quick / Moderate / Deep dive)
- Who's the audience?
- What specific angle should it take?
- What type of report? (Overview, Trend Analysis, Comparison, Tutorial brief)
- Anything to exclude?

Then it searches the web, organises the findings, and produces a structured report saved to `output/`.

**Example output:** [`output/ai-agents-2026-report-2026-05-05.md`](output/ai-agents-2026-report-2026-05-05.md)
*(A trend analysis on the current state of AI agents — what's working, what's overhyped, where it's heading)*

---

## How the report template works

Every report follows the same skeleton (`resources/report-template.md`):

- **TL;DR** — 2–3 bullets, the most important things
- **Background** — why this topic matters
- **Key Findings** — numbered, one clear sentence each
- **Detail** — evidence and examples per finding
- **Counterpoints** — what the research misses or gets wrong
- **Implications** — what it means for the reader
- *(Trend Analysis only)* Current signals, key players, forward-looking view, what to watch
- **Key Takeaways** — the most actionable insights
- **Recommended Next Steps** — concrete things to do or read next
- **Sources** — every claim cited with a URL and date

---

## Why I built this

I make content about technology and productivity. A big chunk of that work is researching topics I don't already know well, then turning that research into something useful for an audience who doesn't want to wade through 15 tabs.

This workspace is my attempt to make that process repeatable — so I'm not reinventing the research process every time, and the AI is working from a consistent standard rather than my vibes-based prompting.

---

## Tech

- **AI:** [Claude](https://claude.ai) by Anthropic, accessed via [Claude Code](https://claude.ai/code)
- **No code required** — workflows are plain English files the AI reads and follows

---

## What's coming

- Content brief workflow (research → ready-to-write outline)
- Tool comparison workflow (evaluate two options side by side)
- Weekly digest workflow (summarise recent developments in a topic area)

---

*Built by a content creator who got tired of reinventing the research wheel. Feel free to fork and adapt the workflows for your own setup.*
