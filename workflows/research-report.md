# Research & Report Workflow

A step-by-step recipe for researching any topic and producing a clean, structured report.

---

## Step 1 — Intake (ALWAYS run first, before any research)

Before searching anything, ask the user these five questions:

1. **Depth** — How thorough should this be?
   - Quick (3–5 sources, ~500 words) — fast orientation
   - Moderate (6–10 sources, ~1,000 words) — general content creation
   - Deep dive (10–15 sources, ~2,000 words) — definitive reference piece

2. **Audience** — Who will read this?
   - General public (no assumed knowledge, plain language)
   - Tech-savvy (can assume familiarity with tools and concepts)
   - Domain experts (can use field-specific terminology)

3. **Angle** — What specific question or angle should the report answer?
   - Example: "I want to understand the business impact, not just the technical side"
   - Example: "Focus on what's changed in the last 12 months"

4. **Report type** — What shape should the output take?
   - General overview
   - Trend analysis (signals, trajectories, what to watch)
   - Product/tool comparison
   - How-to / tutorial brief

5. **Exclusions** — Any sections to skip, or topics to avoid?

Do not proceed to Step 2 until all five questions are answered.

---

## Step 2 — Research

### Source priority (highest to lowest)
1. Official documentation, whitepapers, government sources
2. Peer-reviewed studies and academic papers
3. Reputable publications (major outlets, industry analysts)
4. Well-sourced blog posts and practitioner write-ups

### Minimum source counts by depth tier
| Tier | Minimum sources |
|------|----------------|
| Quick | 3 |
| Moderate | 6 |
| Deep dive | 10 |

### What to look for
- Key facts and definitions
- Statistics and data points (with dates)
- Expert opinions and named sources
- Counterarguments or caveats
- Recent developments (flag anything older than 2 years)

### Track as you go
For every source, note:
- Title
- Author / publisher
- URL
- Date published
- Key claim or data point taken from it

---

## Step 3 — Organise Findings

Before writing, group findings into these buckets:

- **Background** — What is this? Why does it matter?
- **Key findings** — The most important facts, ranked
- **Evidence** — Data, quotes, examples supporting each finding
- **Caveats** — What the research doesn't cover, conflicting views, limitations
- **Implications** — What this means for the reader
- **Signals** (trend analysis only) — What's changing and where it's heading

---

## Step 4 — Write the Report

- Use the template at `resources/report-template.md`
- Match section depth to the chosen tier (Quick = tight bullets, Deep dive = expanded detail)
- For Trend Analysis reports, include the optional Trend sections from the template
- Save the finished report to:

```
output/[topic-slug]-report-YYYY-MM-DD.md
```

Example: `output/ai-agents-report-2026-05-05.md`

---

## Step 5 — Quality Check

Before delivering the report, verify:

- [ ] All claims are backed by a cited source
- [ ] No jargon left unexplained for the target audience
- [ ] Bullet points used in preference to long paragraphs
- [ ] Key Takeaways and Recommended Next Steps are actionable, not vague
- [ ] File is saved to `output/` with the correct naming format
- [ ] Source list at the end includes URLs and dates
