# Skill: Company Brief

## Description
Produce a focused six-section company-level brief for any stock ticker: business model, financial key drivers, risk key drivers, competitive position, strategic initiatives, and investment summary. Uses NotebookLM as the primary data source when a matching notebook exists, with full web search + EDGAR as fallback. Saved to `reports/`.

## Trigger
`/brief <TICKER>`

Example: `/brief AAPL`

---

## Framework

### Business Model

| Dimension | Guiding Questions |
|-----------|-------------------|
| **Revenue Streams** | How does the company make money? What are the major revenue lines? |
| **Pricing Model** | Subscription, transactional, usage-based, licensing, or hybrid? |
| **Customer Segments** | Who are the buyers? B2B, B2C, enterprise, SMB, government? |
| **Value Proposition** | What problem does it solve? Why do customers pay? |
| **Unit Economics** | Key per-unit metrics: ARPU, CAC, LTV, gross margin by segment |

### Financial Key Drivers

| Dimension | Guiding Questions |
|-----------|-------------------|
| **Revenue Drivers** | What moves the top line? Volume, price, mix, new products, geographies? |
| **Margin Drivers** | What expands or compresses margins? Scale, input costs, pricing power, mix? |
| **Capital Intensity** | Capex/revenue ratio; asset-light vs capital-heavy model |
| **Cash Conversion** | FCF conversion rate; working capital dynamics |
| **Key Metrics** | 2–3 metrics management/analysts use to judge health (e.g., ARR, GMV, same-store sales) |

### Risk Key Drivers

| Dimension | Guiding Questions |
|-----------|-------------------|
| **Execution Risk** | Product roadmap, integration risk, management quality, M&A digestion |
| **Competitive Risk** | New entrants, incumbent retaliation, pricing pressure, substitutes |
| **Regulatory/Legal Risk** | Antitrust, data privacy, sector-specific regulation, litigation |
| **Financial Risk** | Leverage, covenant risk, refinancing exposure, FX/commodity sensitivity |
| **Macro/Cyclical Risk** | GDP sensitivity, rate sensitivity, demand cyclicality |

### Competitive Position

| Dimension | Guiding Questions |
|-----------|-------------------|
| **Moat** | What prevents competitors from taking share? Network effects, switching costs, IP, scale, brand? |
| **Market Share** | Approximate share vs. top 2–3 peers |
| **Differentiation** | What does this company do materially better than peers? |
| **Vulnerabilities** | Where is the competitive position weakest? |

### Strategic Initiatives

| Dimension | Guiding Questions |
|-----------|-------------------|
| **Growth Bets** | What are management's top 2–3 growth initiatives for the next 2–3 years? |
| **Efficiency** | Cost structure improvements, automation, restructuring? |
| **M&A / Partnerships** | Recent or planned acquisitions, strategic alliances |
| **Capital Allocation** | Buybacks, dividends, reinvestment priorities |

### Investment Summary

Overall quality rating: **High / Medium / Low**

2–3 sentence thesis: quality of the business model, sustainability of the financial drivers, and the key risk to the thesis.

---

## Data Sources

| Source | Usage |
|--------|-------|
| **NotebookLM** | Primary — query existing notebooks for company-specific data (10-Ks, earnings transcripts, reports) |
| **WebSearch** | Fallback and supplemental — current news, analyst commentary, competitor moves |
| **WebFetch** | Fetch specific IR pages, press releases, analyst reports |
| **SEC EDGAR (MCP)** | 10-K (business description, risk factors, MD&A, segment data), 10-Q, 8-K |
| **Windsor.ai** | Financial metrics, revenue data where applicable |
| **Company IR pages** | Annual reports, earnings call transcripts, investor presentations |

---

## Output Format

Each brief produces a markdown report saved to `reports/YYYY-MM-DD_<TICKER>_company-brief.md`.

### Report Template

```
# [Company Name] ([TICKER]) — Company Brief
**Ticker** [TICKER]
**Company name** [Company Name]
**Date:** YYYY-MM-DD
**Sector:** [Sector Name]
**Industry:** [Industry Name]

---

## Business Model
[Narrative: revenue streams, pricing model, customer segments, value proposition, unit economics — 150–250 words]

---

## Financial Key Drivers
[Narrative: revenue drivers, margin drivers, capital intensity, cash conversion, 2–3 key metrics — 150–250 words]

---

## Risk Key Drivers
[Narrative: execution, competitive, regulatory, financial, macro risks — severity noted per risk — 150–250 words]

---

## Competitive Position
[Narrative: moat, market share, differentiation, vulnerabilities — 150–250 words]

---

## Strategic Initiatives
[Narrative: growth bets, efficiency, M&A/partnerships, capital allocation — 150–250 words]

---

## Investment Summary
**Quality Rating:** [High / Medium / Low]

[2–3 sentence thesis]

## Sources
[All URLs, filing references, and NotebookLM notebook IDs used]
```

---

## Invoked By
This skill is the execution engine for `.claude/commands/brief.md`. When a user runs `/brief <TICKER>`, the command delegates here. All workflow logic lives in this file — the command is a thin entry point only.

---

## Agent Architecture

This skill spawns **three specialist agents in parallel**, each handling a subset of the six sections. The orchestrator synthesizes the Investment Summary after all agents complete.

| Agent | Sections | Definition File |
|-------|----------|-----------------|
| **Business & Financial** | Business Model + Financial Key Drivers | `agents/brief/business-financial-agent.md` |
| **Risk & Competitive** | Risk Key Drivers + Competitive Position | `agents/brief/risk-competitive-agent.md` |
| **Strategy** | Strategic Initiatives | `agents/brief/strategy-agent.md` |
| *(orchestrator)* | Investment Summary | synthesized after all agents complete |

The main session handles: Step 0 (identify), Step 1 (deduplicate), Step 2 (seed context), Step 3 (scaffold report), agent orchestration, Step 6 (Investment Summary synthesis), and Step 7 (output report path).

---

## Execution Instructions

When this skill is invoked with a TICKER argument, follow the steps below precisely and in order.

---

### Step 0 — Parse & Identify

1. Extract the TICKER from the user's input (e.g., `AAPL`, `TSLA`, `0700.HK`).
2. Use WebSearch to identify:
   - Full company name
   - GICS Sector and Sub-Industry
   - Primary business description (1 sentence)
3. Capture: sector, sub-industry, headquarters country, fiscal year end month.

---

### Step 1 — Deduplication Check

1. List all files in `reports/` matching `*_<TICKER>_company-brief.md`.
2. **If a matching report exists:**
   - Output: "Company brief already completed for [Company Name]. See existing report: `reports/<filename>`"
   - Stop. Do not re-run.
3. **If no match:** proceed to Step 2.

---

### Step 2 — Seed Context

**2a. Check NotebookLM (always do this first):**

Invoke the `notebooklm` skill using the Skill tool. Search for any notebooks matching the ticker or company name. Note which sections have coverage and which have gaps. Pass this coverage summary to each agent so they can prioritize gap-filling.

**2b. Broad context search:**

Run 2–3 WebSearch queries to establish baseline facts all three agents will need:
- `[Company Name] [TICKER] company overview business model sector`
- `[Company Name] [TICKER] revenue earnings key metrics 2024 2025`

Capture: full company name, sector, sub-industry, headquarters country, fiscal year end month, top 2–3 peer companies.

---

### Step 3 — Scaffold Report

Create the report file at `reports/YYYY-MM-DD_<TICKER>_company-brief.md` with this exact scaffold (agents will replace the placeholders):

```
# [Company Name] ([TICKER]) — Company Brief
**Date:** YYYY-MM-DD
**Sector:** [Sector Name]
**Industry:** [Industry Name]

---

## Business Model
_[Business Model — to be completed by Business & Financial Agent]_

---

## Financial Key Drivers
_[Financial Key Drivers — to be completed by Business & Financial Agent]_

---

## Risk Key Drivers
_[Risk Key Drivers — to be completed by Risk & Competitive Agent]_

---

## Competitive Position
_[Competitive Position — to be completed by Risk & Competitive Agent]_

---

## Strategic Initiatives
_[Strategic Initiatives — to be completed by Strategy Agent]_

---

## Investment Summary
_[To be completed by orchestrator after agents finish]_

---

## Sources

### Business & Financial
_[Business & Financial sources]_

### Risk & Competitive
_[Risk & Competitive sources]_

### Strategy
_[Strategy sources]_
```

---

### Step 4 — Spawn Three Agents in Parallel

**In a single message, launch all three agents simultaneously** using the Agent tool with `subagent_type: "general-purpose"`.

Pass each agent its definition file path, seeded context, and the absolute report path. Use this prompt template for each:

---

**Agent 1 prompt (Business & Financial):**
```
Read the agent definition at `agents/brief/business-financial-agent.md` and execute it exactly.

TICKER: <ticker>
Company: <company name>
Sector: <GICS sector>
Industry: <industry name>
Date: <YYYY-MM-DD>
Report path: <absolute path to report file>

Seeded context:
- Fiscal year end: <month>
- Key peers: <top 2–3 peers>
- NotebookLM coverage: <sections covered or "none found">
- [2–3 additional facts from seed search]
```

**Agent 2 prompt (Risk & Competitive):**
```
Read the agent definition at `agents/brief/risk-competitive-agent.md` and execute it exactly.

TICKER: <ticker>
Company: <company name>
Sector: <GICS sector>
Industry: <industry name>
Date: <YYYY-MM-DD>
Report path: <absolute path to report file>

Seeded context:
- Key peers: <top 2–3 peers with approximate share %>
- NotebookLM coverage: <sections covered or "none found">
- [2–3 additional facts from seed search]
```

**Agent 3 prompt (Strategy):**
```
Read the agent definition at `agents/brief/strategy-agent.md` and execute it exactly.

TICKER: <ticker>
Company: <company name>
Sector: <GICS sector>
Industry: <industry name>
Date: <YYYY-MM-DD>
Report path: <absolute path to report file>

Seeded context:
- Fiscal year end: <month>
- Key peers: <top 2–3 peers>
- NotebookLM coverage: <sections covered or "none found">
- [2–3 additional facts from seed search]
```

---

### Step 5 — Wait & Collect

Wait for all three agents to complete. Collect their status blocks. Verify each agent confirms its sections were written to the report file.

---

### Step 6 — Write Investment Summary

Using the completed sections now in the report file as input, write the `## Investment Summary` directly to the report:

1. **Quality Rating: High / Medium / Low** — based on the combined strength of business model, financial drivers, and competitive position
2. **2–3 sentence thesis** covering: quality of the business model, sustainability of the key financial drivers, and the single biggest risk to the thesis

Use the **Edit** tool to replace:
```
_[To be completed by orchestrator after agents finish]_
```
With the completed Investment Summary section.

---

### Step 7 — Output Report Path

Output the completed report path to the user:
```
reports/YYYY-MM-DD_<TICKER>_company-brief.md
```

Example: `reports/2026-05-28_AAPL_company-brief.md`

---

## Conventions

Shared project conventions (dates, ratings, missing data, sources) are defined in `CLAUDE.md`.

Company-brief-specific:
- **File naming:** `YYYY-MM-DD_<TICKER>_company-brief.md` — keyed by ticker, not industry slug
- **Section length:** 150–250 words per section — this is a brief, not a deep dive
- **NotebookLM priority:** Always check NotebookLM before web search; notebook data takes precedence
- **Source requirement:** Every factual claim must have a source; notebook queries count as sources
- **Parallelism:** Steps 0–3 and 6–7 run in the main session. Step 4 launches all three agents simultaneously. Never run agents sequentially when parallel execution is possible.
- **USE ONLY VERIFIED/RELIABLE SOURCES**
