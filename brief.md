---
description: Produce a focused six-section company brief (business model, financial key drivers, risk key drivers, competitive position, strategic initiatives, investment summary) for a stock ticker. Uses NotebookLM first, falls back to web search + EDGAR. Saves report to reports-brief/.
---

## Command
`/brief <TICKER>`

## Usage Examples
```
/brief AAPL
/brief NVDA
/brief 0700.HK
/brief TSLA
```

## Arguments
| Argument | Required | Description |
|----------|----------|-------------|
| TICKER | Yes | Stock ticker symbol (e.g. `AAPL`, `NVDA`, `0700.HK`). |

---

Produce a company brief for the ticker: $ARGUMENTS

Execute every step defined in `.claude/skills/company-brief.md` exactly and in order. That file is the single source of truth for the workflow — do not deviate from it.

**Conventions (quick reference):**
- Dates: ISO 8601 (YYYY-MM-DD)
- Missing data: write `N/A`, never leave cells blank
- Ratings: High / Medium / Low only
- Report saved to: `reports-brief/YYYY-MM-DD_<TICKER>_company-brief.md`
- Check NotebookLM before web search
- All claims must be sourced
