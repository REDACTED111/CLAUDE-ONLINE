# Investment Research Workspace — CLAUDE.md

## Purpose

A general-purpose investment research hub. Run structured analyses across multiple frameworks — industry deep dives, company briefs, and more. Each skill is fully self-contained in its spec file.

---

## Skills

| Skill | Trigger | Output | Spec |
|-------|---------|--------|------|
| Industry Analysis | `/industry <TICKER>` | Five-pillar industry report (PESTEL, Porter's, Market Share, Growth, Profitability) | `.claude/skills/industry-analysis.md` |
| Company Brief | `/brief <TICKER>` | Six-section company report (Business Model, Financial Drivers, Risk Drivers, Competitive Position, Strategy, Investment Summary) | `.claude/skills/company-brief.md` |
| NotebookLM | `/notebooklm` | Create/query notebooks, generate artifacts from loaded sources | Built-in skill |

---

## Project Structure

```
Industry Analysis_001/
├── CLAUDE.md                          # This file — project hub
├── reports/                           # Industry analysis reports
│   └── YYYY-MM-DD_<slug>_industry-analysis.md
├── reports-brief/                     # Company brief reports
│   └── YYYY-MM-DD_<TICKER>_company-brief.md
├── data/                              # Raw data, filings, notes
│   └── TICKER/
│       ├── 10k_notes.md
│       └── news_clips.md
├── agents/
│   ├── industry/                      # Specialist agents for /industry (PESTEL, Porter's, Profitability)
│   │   ├── macro-competitive-agent.md
│   │   ├── market-growth-agent.md
│   │   └── financial-agent.md
│   └── brief/                         # Specialist agents for /brief (Business Model, Risk, Strategy)
│       ├── business-financial-agent.md
│       ├── risk-competitive-agent.md
│       └── strategy-agent.md
└── .claude/
    ├── commands/
    │   ├── industry.md
    │   └── brief.md
    └── skills/
        ├── industry-analysis.md
        └── company-brief.md
```

---

## Conventions

- **Dates:** ISO 8601 — YYYY-MM-DD
- **Ratings:** Three-tier only — `High`, `Medium`, `Low`
- **Missing data:** `N/A` in table cells — never leave blank
- **Sources:** Always cite inline or in a `## Sources` section
- **Objectivity:** Base every rating on evidence; flag where data was insufficient
- **File naming:**
  - Industry reports: `YYYY-MM-DD_<industry-slug>_industry-analysis.md`
  - Company briefs: `reports-brief/YYYY-MM-DD_<TICKER>_company-brief.md`

Don't always create new files — only if necessary, otherwise update the current one.

**USE ONLY VERIFIED/RELIABLE SOURCES**
