---
doc_id: SEC-FIP-SPEC-001
doc_type: agile_product_backlog
product_name: SEC Filing Intelligence Platform
version: "2.0-agile"
supersedes: "1.0 (functional specification format)"
status: draft
date: 2026-07
classification: internal
author: generated
total_sections: 11
epic_ids: [EP-1, EP-2, EP-3, EP-4, EP-5, EP-6, EP-7]
story_ids: [FR-001, FR-002, FR-003, FR-004, FR-005, FR-006, FR-010, FR-011, FR-012, FR-013, FR-014, FR-020, FR-021, FR-022, FR-023, FR-024, FR-025, FR-030, FR-031, FR-032, FR-033, FR-034, FR-035, FR-040, FR-041, FR-042, FR-043, FR-044, FR-045, FR-050, FR-051, FR-052, FR-053, FR-054, AI-001, AI-002, AI-003, AI-004, AI-005]
nfr_ids: [NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-09, NFR-10, NFR-11, NFR-12, NFR-13]
decision_ids: [D1, D2, D3, D4, D5, D6, D7]
persona_ids: [U1, U2, U3, U4, U5]
screen_ids: [SCREEN-1, SCREEN-2, SCREEN-3, SCREEN-4, SCREEN-5, SCREEN-6]
id_note: >
  Story IDs intentionally retain the FR-### / AI-### keys from spec v1.0
  so existing traceability links (code, tests, @verifies markers) remain valid.
---

# SEC Filing Intelligence Platform — Agile Product Backlog

---

## DOCUMENT MAP

| Section ID | Title                                   | Content Type                       |
|------------|-----------------------------------------|------------------------------------|
| S1         | Product Vision                          | Vision Statement + Elevator Pitch  |
| S2         | Product Goals & Success Metrics         | Release Goal + Measurable Outcomes |
| S3         | Personas                                | User Personas                      |
| S4         | Release 1 Scope & Assumptions           | Backlog Boundaries                 |
| S5         | Data Sources & Filing Coverage          | Integration Reference (Enabler)    |
| S6         | Product Backlog — Epics & User Stories  | Stories (FR-### + AI-###)          |
| S7         | User Journey & Screen Map               | Story Map + Screen Specs           |
| S8         | Architectural Runway                    | Technical Enablers                 |
| S9         | Quality Attributes & Definition of Done | NFRs as System-Level ACs           |
| S10        | Decision Log & Icebox                   | Resolved Decisions + Future Backlog|
| S11        | Appendix: Glossary                      | Term Definitions                   |

---

## S1 — PRODUCT VISION

```
section_id: S1
content_type: vision
purpose: Shared understanding of the product for the whole team
```

### S1.1 — Elevator Pitch

**For** investors, analysts, and finance professionals **who** need to assess a company's financial health and near-term growth trajectory quickly, **the** SEC Filing Intelligence Platform **is a** web application **that** automatically retrieves, parses, and analyzes the last three years of 10-K and 10-Q filings from SEC EDGAR, converting thousands of pages of regulatory disclosure into structured, actionable intelligence. **Unlike** manual filing review, **our product** condenses hours of extraction work into minutes, with every data point traceable back to its source filing on SEC.gov.

### S1.2 — Vision Statement

> Democratize institutional-grade financial research by transforming dense SEC regulatory filings into clear, actionable company intelligence — available to any analyst or investor in minutes, not hours.

### S1.3 — How the Product Delivers

The platform combines structured financial data extraction with AI-powered qualitative analysis into a unified research experience — from raw financial metrics and trend charts to plain-language summaries of management commentary, risk factor changes, and forward guidance. A built-in forecasting module projects revenue, margins, and key indicators through the end of the next fiscal year, integrating statistical trend modeling and explicit management guidance found within the filings.

---

## S2 — PRODUCT GOALS & SUCCESS METRICS

```
section_id: S2
content_type: goals_and_metrics
```

### S2.1 — Release 1 Goal

Ship an end-to-end research workflow — company search → automated filing analysis → interactive dashboard → forecast → exportable report — for any U.S. publicly traded company, sourced entirely from SEC EDGAR.

### S2.2 — Product Goals (Release 1)

```
type: ordered_list
items_are: outcomes
```

1. Automatically retrieve and parse up to 3 years of 10-K and 10-Q filings from SEC EDGAR for any U.S. publicly traded company.
2. Extract, normalize, and visualize key financial metrics (revenue, margins, cash flow, leverage) across all filing periods.
3. Apply AI-driven natural language analysis to MD&A sections, risk factors, and management forward guidance.
4. Generate a data-driven growth forecast through the next fiscal year using trend modeling and management guidance signals.
5. Produce an exportable, publication-quality research summary suitable for investment committees and deal teams.

### S2.3 — Success Metrics (Release 1 Definition of Success)

```
type: table
rows_are: measurable_outcomes
review_cadence: end of each release; input to backlog re-prioritization
```

| Metric                                              | Release 1 Target  |
|-----------------------------------------------------|-------------------|
| End-to-end analysis time per company                | < 3 minutes       |
| Financial extraction accuracy vs. source filing     | ≥ 95%             |
| User task completion rate (search → report)         | ≥ 80%             |
| Net Promoter Score (NPS)                            | ≥ 40              |
| AI summary quality rating (user-rated 1–5)          | ≥ 4.0 average     |

---

## S3 — PERSONAS

```
section_id: S3
content_type: personas
usage: every user story names its primary persona(s) by ID
```

| Persona ID | Persona Name                  | Role Description                                                    | Primary Job-to-be-Done                                       |
|------------|-------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------|
| U1         | Individual Investor           | Self-directed retail investor doing pre-investment due diligence    | Assess financial health before taking a position             |
| U2         | Equity Analyst                | Buy-side or sell-side analyst maintaining a coverage universe       | Accelerate earnings review; supplement primary research      |
| U3         | Corporate Development / M&A   | Corp dev or PE professional evaluating acquisition targets          | Rapid target screening and financial health triage           |
| U4         | FP&A / Strategy Professional  | Internal finance team benchmarking against public-market peers      | Competitive analysis; board-level reporting context          |
| U5         | Startup Founder / Operator    | Founder benchmarking against public companies in their sector       | Understand competitive dynamics and unit economics           |

---

## S4 — RELEASE 1 SCOPE & ASSUMPTIONS

```
section_id: S4
content_type: backlog_boundaries
```

### S4.1 — In Scope (Release 1)

```
type: inclusion_list
release: 1
```

- U.S. publicly traded companies with filings on SEC EDGAR
- Filing types: 10-K (annual reports) and 10-Q (quarterly reports), including amendments (10-K/A, 10-Q/A)
- Coverage window: last 3 fiscal years of 10-K filings plus all quarterly 10-Q filings within that window (~12 quarterly periods)
- Financial statement extraction: Income Statement, Balance Sheet, Statement of Cash Flows
- Qualitative section extraction: MD&A (Item 7), Risk Factors (Item 1A), Business Overview (Item 1)
- AI analysis: MD&A tone, risk factor year-over-year comparison, management guidance extraction
- Growth forecasting through the end of the next fiscal year (Bear / Base / Bull scenarios)
- Single-company research mode per session
- Export to PDF and raw financial data to CSV

### S4.2 — Out of Scope (Release 1 — see Icebox, S10.2)

```
type: exclusion_list
release: 1
```

- Multi-company comparison views
- International filers and foreign private issuers (20-F filers)
- Non-10K/10Q filing types: 8-K, S-1, DEF 14A, proxy statements
- Real-time market data: stock prices, market cap, analyst consensus estimates
- Portfolio tracking or watchlist features
- Collaborative or multi-user team features
- Historical filing data older than 3 fiscal years
- Earnings call transcript analysis

### S4.3 — Assumptions

```
type: assumption_list
note: Treated as true for Release 1 planning. A violated assumption triggers backlog refinement and re-estimation.
```

- All target companies file electronically with SEC EDGAR in HTML or XBRL format.
- SEC EDGAR APIs (data.sec.gov) remain publicly available and free to access without authentication.
- XBRL-tagged financial data is available for all exchange-listed companies within the target filing window.
- Analysis is performed on-demand (user-initiated) rather than pre-cached across all public companies (see Decision D7 for the S&P 500 cache exception).
- AI analysis outputs are advisory only and do not constitute investment advice.

---

## S5 — DATA SOURCES & FILING COVERAGE

```
section_id: S5
content_type: integration_reference
backlog_role: shared enabler context for EP-1 and EP-2 stories
```

### S5.1 — SEC EDGAR Integration

```
type: api_reference
provider: SEC EDGAR (U.S. Securities and Exchange Commission)
base_urls: [data.sec.gov, efts.sec.gov, www.sec.gov]
auth_required: false
rate_limit: 10 requests/second (per SEC Fair Access Policy)
note: No third-party financial data providers required. All data sourced directly from SEC.
```

| API Endpoint                                          | Purpose                                                                     |
|-------------------------------------------------------|-----------------------------------------------------------------------------|
| `data.sec.gov/submissions/{CIK}.json`                 | Retrieve full filing history and company metadata for a given CIK           |
| `data.sec.gov/api/xbrl/companyfacts/{CIK}.json`       | Retrieve all XBRL-tagged financial facts (primary source for financial data) |
| `efts.sec.gov/LATEST/search-index`                    | Full-text EDGAR search for company name / ticker lookup                     |
| `www.sec.gov/Archives/edgar/data/`                    | Raw filing document retrieval (HTML, PDF fallback)                          |
| `data.sec.gov/api/xbrl/frames/`                       | Industry-level XBRL data for sector benchmarking (future use)               |

### S5.2 — Filing Types Covered

```
type: table
rows_are: filing_type_definitions
```

| Filing Type | Frequency          | Sections Extracted                                                                | Precedence Rule                  |
|-------------|--------------------|-------------------------------------------------------------------------------------|----------------------------------|
| 10-K        | Annual             | Item 1 (Business), Item 1A (Risk Factors), Item 7 (MD&A), Item 8 (Financials)    | Base document                    |
| 10-K/A      | As filed (amend.)  | Same as 10-K                                                                       | Supersedes 10-K for same period  |
| 10-Q        | 3× per fiscal year | Item 1 (Financial Statements), Item 2 (MD&A), Item 1A (Risk Factors)              | Base document                    |
| 10-Q/A      | As filed (amend.)  | Same as 10-Q                                                                       | Supersedes 10-Q for same period  |

### S5.3 — Financial Data Points Extracted

#### S5.3.1 — Income Statement

```
type: data_point_list
statement: income_statement
source: XBRL us-gaap tags where available; HTML table parsing as fallback
```

- `revenue` — Total revenue and by segment (where disclosed)
- `cost_of_revenue` — Cost of Revenue / Cost of Goods Sold
- `gross_profit` — Gross Profit
- `gross_margin_pct` — Gross Profit / Revenue (derived)
- `rd_expense` — Research & Development Expense
- `sales_marketing_expense` — Sales & Marketing Expense
- `ga_expense` — General & Administrative Expense
- `operating_income` — Operating Income (EBIT)
- `ebitda` — Derived: EBIT + Depreciation & Amortization (where disclosed)
- `net_income` — Net Income
- `diluted_eps` — Diluted Earnings Per Share
- `diluted_shares` — Diluted Weighted Average Share Count

#### S5.3.2 — Balance Sheet

```
type: data_point_list
statement: balance_sheet
frequency: as of each period-end date
```

- `cash_and_equivalents` — Cash, Cash Equivalents & Short-term Investments
- `total_current_assets`
- `total_current_liabilities`
- `total_assets`
- `total_liabilities`
- `shareholders_equity` — Total Shareholders' Equity
- `long_term_debt`
- `short_term_debt`

#### S5.3.3 — Cash Flow Statement

```
type: data_point_list
statement: cash_flow_statement
```

- `operating_cash_flow` — Net Cash from Operating Activities
- `capex` — Capital Expenditures (presented as negative)
- `free_cash_flow` — Derived: operating_cash_flow − capex
- `investing_cash_flow` — Net Cash from Investing Activities
- `financing_cash_flow` — Net Cash from Financing Activities

#### S5.3.4 — Qualitative / Leading Indicators (AI-Extracted)

```
type: data_point_list
extraction_method: AI
confidence: variable (High / Medium / Low per item)
```

- Revenue guidance ranges and margin targets (when explicitly stated by management)
- Customer count, Net Revenue Retention (NRR), ARR / MRR (SaaS and subscription businesses)
- Backlog, Remaining Performance Obligations (RPO), Deferred Revenue balance and change
- Headcount trends and operational KPIs mentioned in MD&A

---

## S6 — PRODUCT BACKLOG: EPICS & USER STORIES

```
section_id: S6
content_type: product_backlog
story_format: As a <persona>, I want <capability>, so that <benefit> + Given/When/Then acceptance criteria
estimation_scale: story points (Fibonacci)
prioritization: MoSCoW (Must / Should / Could / Won't-this-release)
total_stories: 39
epics: [EP-1, EP-2, EP-3, EP-4, EP-5, EP-6, EP-7]
id_note: Story IDs retain the FR-### / AI-### keys from spec v1.0 for traceability.
```

### Epic Overview

| Epic ID | Epic Name                         | Stories            | Epic Goal                                                            |
|---------|-----------------------------------|--------------------|----------------------------------------------------------------------|
| EP-1    | Company Search & Filing Discovery | FR-001 … FR-006    | A user can find any U.S. public company and see its filing history   |
| EP-2    | Document Ingestion & Parsing      | FR-010 … FR-014    | Filings are reliably converted into clean, normalized structured data |
| EP-3    | Financial Health Dashboard        | FR-020 … FR-025    | A user can read a company's financial health at a glance             |
| EP-4    | AI Insights                       | FR-030 … FR-035    | A user gets trustworthy, source-linked qualitative analysis          |
| EP-5    | Growth Forecasting                | FR-040 … FR-045    | A user can explore defensible forward projections                    |
| EP-6    | Reporting & Export                | FR-050 … FR-054    | A user can take the research out of the platform in committee-ready form |
| EP-7    | AI Platform Enablers              | AI-001 … AI-005    | The AI layer is configurable, reproducible, and resilient (technical enablers) |

---

### EP-1 — Company Search & Filing Discovery

```
epic_id: EP-1
user_journey_steps: 1-3
screens: [SCREEN-1, SCREEN-2]
```

---

```
story_id: FR-001
story_title: Ticker & Name Search
epic: EP-1
personas: [U1, U2, U3, U4, U5]
priority: Must
story_points: 5
```
**As a** platform user, **I want** to search for any U.S. publicly traded company by stock ticker symbol or company name, **so that** I can start my research on the right company without knowing SEC identifiers.

**Acceptance Criteria**
1. **Given** a valid ticker (e.g., `AAPL`), **when** I submit a search, **then** the system resolves it to an SEC CIK and displays a company confirmation card showing full legal name, primary ticker, exchange, SIC industry code, and CIK.
2. **Given** a company name (full or partial), **when** I submit a search, **then** matching companies are resolved the same way.
3. **Given** an input that matches no EDGAR-registered company, **when** I search, **then** I see a clear "no match" state rather than an error.

---

```
story_id: FR-002
story_title: Typeahead Autocomplete
epic: EP-1
personas: [U1, U2, U3, U4, U5]
priority: Should
story_points: 3
performance_constraint: results within 200 ms of keystroke (see NFR-03)
```
**As a** platform user, **I want** search suggestions to appear as I type, **so that** I can pick the right company quickly without typing the full name.

**Acceptance Criteria**
1. **Given** I am typing in the search box, **when** each keystroke lands, **then** up to 8 matching suggestions appear within 200 ms.
2. **Given** multiple matches, **when** suggestions render, **then** they are ranked by relevance — exact ticker match first, then name prefix match.
3. **Given** a rendered suggestion, **then** it displays company name, ticker, and an exchange badge.

---

```
story_id: FR-003
story_title: Filing Index Construction
epic: EP-1
personas: [U1, U2, U3, U4, U5]
priority: Must
story_points: 5
```
**As a** platform user, **I want** to see the list of filings that will be analyzed before analysis begins, **so that** I can confirm the coverage window is what I expect.

**Acceptance Criteria**
1. **Given** a confirmed company, **when** the filing index is built, **then** the system queries EDGAR for all 10-K, 10-K/A, 10-Q, and 10-Q/A filings.
2. **Given** the full filing history, **when** filtering runs, **then** only the most recent 3 fiscal years and all quarters within that window are retained, with amendments preferred over originals for the same period.
3. **Given** the filtered list, **when** it is displayed, **then** each row shows filing date, type, and a link to the document on SEC.gov — before analysis starts.

---

```
story_id: FR-004
story_title: Date Range Adjustment
epic: EP-1
personas: [U2, U3]
priority: Could
story_points: 2
```
**As an** equity analyst, **I want** to adjust the analysis window before triggering the pipeline, **so that** I can widen or narrow the study period to fit my use case.

**Acceptance Criteria**
1. **Given** the filing list is displayed, **when** I adjust the date range (e.g., extend to 4 years or narrow to 2 years), **then** the filing list updates to match before analysis is triggered.
2. **Given** no adjustment, **then** the default window of 3 fiscal years applies.

---

```
story_id: FR-005
story_title: EDGAR Rate Limit Compliance
epic: EP-1
story_type: enabler (compliance)
regulation: SEC EDGAR Fair Access Policy
priority: Must
story_points: 3
```
**As the** platform team, **we need** all EDGAR traffic to comply with the SEC Fair Access Policy, **so that** the platform is never blocked or blacklisted by the SEC.

**Acceptance Criteria**
1. **Given** any volume of concurrent user activity, **when** requests are dispatched to EDGAR, **then** the backend enforces a maximum of 10 requests per second, queueing the excess.
2. **Given** any EDGAR request, **then** it includes a User-Agent header identifying the application, per EDGAR requirements.

---

```
story_id: FR-006
story_title: Document Caching
epic: EP-1
story_type: enabler (performance)
priority: Should
story_points: 3
cache_ttl: 24 hours
```
**As the** platform team, **we need** retrieved filing documents cached with a 24-hour TTL, **so that** repeat analyses avoid redundant EDGAR fetches and stay within rate limits.

**Acceptance Criteria**
1. **Given** a company was analyzed within the last 24 hours, **when** the same company is requested again, **then** raw documents are served from cache with no new EDGAR document fetches.
2. **Given** a cached document older than 24 hours, **when** it is requested, **then** it is re-fetched from EDGAR.

---

### EP-2 — Document Ingestion & Parsing

```
epic_id: EP-2
pipeline_steps: [2, 3, 4]
```

---

```
story_id: FR-010
story_title: Multi-Format Ingestion
epic: EP-2
story_type: enabler (data pipeline)
priority: Must
story_points: 8
parsing_priority_order: [XBRL, HTML, PDF/OCR]
```
**As the** platform team, **we need** the ingestion pipeline to handle HTML (with inline XBRL), plain-text, and PDF filings, **so that** every company in scope can be analyzed regardless of filing format.

**Acceptance Criteria**
1. **Given** a filing with XBRL-tagged data, **when** it is parsed, **then** XBRL structured data is used first for financial tables.
2. **Given** non-XBRL content, **when** parsing runs, **then** HTML parsing is used as the fallback.
3. **Given** a filing available only as PDF, **when** parsing runs, **then** PDF/OCR parsing is applied as last resort.

---

```
story_id: FR-011
story_title: Section Extraction
epic: EP-2
story_type: enabler (data pipeline)
priority: Must
story_points: 8
target_sections: [Item 1, Item 1A, Item 7, Item 2, Item 8]
```
**As the** platform team, **we need** the parser to reliably extract the qualitative sections of each filing, **so that** downstream AI stories (EP-4) have clean input text.

**Acceptance Criteria**
1. **Given** a 10-K or 10-Q document, **when** section extraction runs, **then** Item 1 (Business), Item 1A (Risk Factors), Item 7 / Item 2 (MD&A), and Item 8 / Item 1 (Financial Statements) are identified via header text matching and positional heuristics.
2. **Given** an extracted section, **then** it is stored as clean plain text with paragraph structure preserved.

---

```
story_id: FR-012
story_title: Financial Table Normalization
epic: EP-2
story_type: enabler (data quality)
priority: Must
story_points: 8
anomaly_handling: flag_for_user_review
```
**As an** equity analyst (U2), **I want** extracted line items mapped to standardized metric names and units, **so that** metrics are comparable across periods and companies.

**Acceptance Criteria**
1. **Given** raw extracted line items, **when** normalization runs, **then** each maps to the canonical schema (e.g., `us-gaap:Revenues` → `revenue`).
2. **Given** filings reporting in different units, **when** normalization runs, **then** thousands-vs-millions differences are detected and normalized.
3. **Given** an anomaly — unexpectedly negative value, missing period, or apparent restatement — **when** it is detected, **then** it is flagged for user review rather than silently accepted.

---

```
story_id: FR-013
story_title: XBRL-First Extraction
epic: EP-2
personas: [U2, U4]
priority: Must
story_points: 5
```
**As an** equity analyst, **I want** XBRL used as the primary financial data source with visible provenance, **so that** I can judge the fidelity of every number I rely on.

**Acceptance Criteria**
1. **Given** XBRL data is available via the companyfacts API, **when** financials are extracted, **then** XBRL is used as the primary source.
2. **Given** the dashboard displays a period's data, **then** the UI indicates whether that period is XBRL-sourced or HTML-parsed.

---

```
story_id: FR-014
story_title: Annual / Quarterly Reconciliation
epic: EP-2
story_type: enabler (data quality)
priority: Should
story_points: 5
discrepancy_threshold: 1%
conflict_resolution: annual_is_authoritative
```
**As an** equity analyst (U2), **I want** annual figures cross-checked against the sum of quarterly figures, **so that** extraction errors surface before I trust the data.

**Acceptance Criteria**
1. **Given** a fiscal year with both 10-K and 10-Q data, **when** reconciliation runs, **then** annual figures are cross-referenced against the sum of the corresponding four quarters.
2. **Given** a discrepancy exceeding 1%, **when** it is found, **then** it is flagged to the user.
3. **Given** a conflict, **then** the annual (10-K) figure is treated as authoritative.

---

### EP-3 — Financial Health Dashboard

```
epic_id: EP-3
screen: SCREEN-4
tabs_covered: [Income Statement, Balance Sheet, Cash Flow, Overview]
```

---

```
story_id: FR-020
story_title: Income Statement Panel
epic: EP-3
personas: [U1, U2, U4]
priority: Must
story_points: 5
metrics_displayed: [revenue, gross_profit, gross_margin_pct, operating_income, operating_margin_pct, net_income, net_margin_pct]
```
**As an** investor, **I want** income statement trends charted across all filing periods, **so that** I can see revenue and profitability direction at a glance.

**Acceptance Criteria**
1. **Given** the dashboard loads, **when** I open the Income Statement tab, **then** quarterly and annual revenue render as a combined bar/line chart.
2. **Given** the panel, **then** supporting charts show gross profit + gross margin %, operating income + operating margin %, and net income + net margin %.
3. **Given** any income statement panel, **when** I use the period toggle, **then** the view switches between quarterly and annual.
4. **Given** any displayed metric, **then** its YoY % change is shown.

---

```
story_id: FR-021
story_title: Balance Sheet Panel
epic: EP-3
personas: [U1, U2, U3]
priority: Must
story_points: 5
metrics_displayed: [cash_and_equivalents, long_term_debt, net_debt, debt_to_equity, current_ratio, quick_ratio]
```
**As a** corp dev professional, **I want** balance sheet strength trends over time, **so that** I can triage leverage and liquidity risk on a target.

**Acceptance Criteria**
1. **Given** the Balance Sheet tab, **when** it renders, **then** trends display for cash and equivalents (plus short-term investments), long-term debt, net debt (debt minus cash), debt-to-equity ratio, current ratio, and quick ratio.
2. **Given** any balance sheet value, **then** it reflects the filing period-end date it was reported for.

---

```
story_id: FR-022
story_title: Cash Flow Panel
epic: EP-3
personas: [U1, U2, U3]
priority: Must
story_points: 5
metrics_displayed: [operating_cash_flow, capex, free_cash_flow, fcf_margin_pct, cash_conversion_ratio]
```
**As an** investor, **I want** cash flow trends charted per period, **so that** I can judge the quality of earnings, not just their size.

**Acceptance Criteria**
1. **Given** the Cash Flow tab, **when** it renders, **then** trends display for operating cash flow, capital expenditures (as negative bars), free cash flow (operating CF minus CapEx), and FCF margin (FCF as % of revenue).
2. **Given** the panel, **then** cash conversion ratio (FCF / Net Income) is available as a secondary metric.

---

```
story_id: FR-023
story_title: Financial Health Score
epic: EP-3
personas: [U1, U3, U5]
priority: Must
story_points: 8
score_range: 0-100
color_bands:
  - range: 75-100
    label: Healthy
    color: green
  - range: 50-74
    label: Watch
    color: amber
  - range: 0-49
    label: Concern
    color: red
components:
  - name: Revenue Growth Trajectory
    weight: 20%
  - name: Profitability Trend
    weight: 20%
  - name: Liquidity Position
    weight: 20%
  - name: Leverage Risk
    weight: 20%
  - name: Cash Flow Quality
    weight: 20%
methodology_transparency: full formula shown to user (Decision D5)
```
**As an** individual investor, **I want** a single composite health score with a visible breakdown, **so that** I can orient instantly and then drill into the weakest component.

**Acceptance Criteria**
1. **Given** analysis completes, **when** the dashboard renders, **then** a composite 0–100 score is prominently displayed with its color band (Healthy / Watch / Concern).
2. **Given** the score, **then** each of the five components is scored individually and shown with a brief plain-language rationale.
3. **Given** repeat analysis runs, **then** the score and sub-scores are stored for trend tracking across runs.
4. **Given** Decision D5, **then** the scoring methodology (components, weights, formula) is fully visible to the user.

---

```
story_id: FR-024
story_title: Interactive Charts
epic: EP-3
personas: [U1, U2, U4]
priority: Should
story_points: 5
```
**As an** equity analyst, **I want** every chart to be interactive and traceable to source, **so that** I can verify any data point against the original filing.

**Acceptance Criteria**
1. **Given** any chart, **when** I hover over a data point, **then** a tooltip shows the exact value and source filing period.
2. **Given** any data point, **when** I click it, **then** the extracted source table from the original document is revealed.
3. **Given** any chart, **then** a period range selector offers all / last 8 quarters / last 3 years, and the chart is downloadable as PNG.

---

```
story_id: FR-025
story_title: Key Metrics Summary Card
epic: EP-3
personas: [U1, U2, U3, U4, U5]
priority: Should
story_points: 3
placement: persistent sticky header on dashboard
metrics: [revenue_ttm, revenue_yoy_growth_pct, gross_margin_pct_mrq, net_margin_pct_ttm, fcf_margin_pct_ttm, net_debt_to_ebitda, latest_filing_date]
```
**As a** platform user, **I want** the headline metrics pinned at the top of the dashboard, **so that** the essentials stay visible while I explore detail tabs.

**Acceptance Criteria**
1. **Given** the dashboard, **then** a persistent summary card shows: Revenue (TTM), Revenue YoY growth %, Gross Margin % (MRQ), Net Margin % (TTM), FCF Margin % (TTM), Net Debt / EBITDA, and latest filing date.
2. **Given** the metric definitions, **then** revenue uses TTM, gross margin uses the most recent quarter (MRQ), and all other margin metrics use TTM.

---

### EP-4 — AI Insights

```
epic_id: EP-4
pipeline_step: 5
screen: SCREEN-4 (AI Insights tab)
model: configurable (see EP-7 / AI-001)
```

---

```
story_id: FR-030
story_title: MD&A Tone Analysis
epic: EP-4
personas: [U1, U2]
priority: Must
story_points: 5
tone_classification_values: [Optimistic, Cautiously Optimistic, Neutral, Cautious, Negative]
```
**As an** equity analyst, **I want** each filing's MD&A classified by management tone with period-over-period shifts surfaced, **so that** I can detect sentiment inflections without reading every MD&A myself.

**Acceptance Criteria**
1. **Given** an analyzed filing period, **when** tone analysis runs, **then** the MD&A receives one of the five tone classifications.
2. **Given** consecutive periods, **when** the tone shifts, **then** the shift is surfaced as a signal.
3. **Given** any tone assessment, **then** supporting language excerpts from the filing are highlighted for the user.

---

```
story_id: FR-031
story_title: Risk Factor Year-over-Year Comparison
epic: EP-4
personas: [U1, U2, U3]
priority: Must
story_points: 8
classification_values: [New, Modified, Removed, Unchanged]
filing_type_scope: 10-K only (annual)
```
**As a** corp dev professional, **I want** risk factors diffed across consecutive annual filings, **so that** newly disclosed or escalating risks jump out immediately.

**Acceptance Criteria**
1. **Given** consecutive 10-K filings, **when** the comparison runs, **then** each Item 1A risk factor is classified as New, Modified, Removed, or Unchanged.
2. **Given** the classification results, **when** the dashboard renders, **then** the top 5 New and top 5 Modified risks are surfaced as priority signals.

---

```
story_id: FR-032
story_title: Management Guidance Extraction
epic: EP-4
personas: [U2]
priority: Must
story_points: 8
output_schema:
  - field: metric
  - field: guided_range
  - field: filing_period
  - field: actual_result (populated in subsequent period)
  - field: guidance_accuracy_score
```
**As an** equity analyst, **I want** explicit numerical management guidance extracted from all filings and scored against later actuals, **so that** I know how much to trust this management team's projections.

**Acceptance Criteria**
1. **Given** MD&A and forward-looking statement sections, **when** extraction runs, **then** explicit numerical guidance (revenue ranges, margin targets, CapEx guidance) is captured in the defined schema.
2. **Given** prior-period guidance and a subsequently reported actual, **when** both exist, **then** a guidance accuracy score is computed and displayed.

---

```
story_id: FR-033
story_title: Per-Filing Narrative Summary
epic: EP-4
personas: [U1, U5]
priority: Must
story_points: 5
length: 200-400 words
label_requirement: All summaries labeled "AI-Generated Summary — Not Investment Advice"
```
**As an** individual investor, **I want** a plain-language summary of each filing, **so that** I understand what happened in the period without reading the document.

**Acceptance Criteria**
1. **Given** each analyzed 10-K and 10-Q, **when** summarization runs, **then** a 200–400-word narrative is generated covering: what drove performance vs. the prior period, key operational milestones, management's assessment of market conditions, and any strategic pivots or headwinds called out.
2. **Given** any summary, **then** it is labeled "AI-Generated Summary — Not Investment Advice" and linked to the source filing accession number.

---

```
story_id: FR-034
story_title: Segment & Geographic Analysis
epic: EP-4
personas: [U2, U4]
priority: Should
story_points: 5
conditional: applies only when segment/geographic data is disclosed in filing
```
**As an** FP&A professional, **I want** segment and geographic revenue breakdowns extracted where disclosed, **so that** I can benchmark my business unit against the right slice of a competitor.

**Acceptance Criteria**
1. **Given** a filing disclosing segment or geographic breakdowns, **when** extraction runs, **then** segment-level revenue trends and geographic revenue mix are structured and displayed.
2. **Given** MD&A commentary about a segment, **then** that narrative is associated with the relevant segment data.
3. **Given** a filing with no such disclosure, **then** the panel is simply absent (no error, no empty shell).

---

```
story_id: FR-035
story_title: AI Output Transparency
epic: EP-4
personas: [U1, U2, U3, U4, U5]
priority: Must
story_points: 5
confidence_values: [High, Medium, Low]
```
**As a** platform user, **I want** every AI insight to cite its sources and state its confidence, **so that** I can verify conclusions instead of taking them on faith.

**Acceptance Criteria**
1. **Given** any AI-generated insight, **then** it includes: (1) the source filing(s) it derives from, (2) the specific text passage informing the conclusion with a link to view source, and (3) a High / Medium / Low confidence indicator based on the explicitness of the source material.
2. **Given** any insight, **when** I expand it, **then** the raw source text is viewable inline.

---

### EP-5 — Growth Forecasting

```
epic_id: EP-5
screen: SCREEN-5
forecast_horizon: 4 quarters forward (next full fiscal year)
disclaimer_required: true
```

---

```
story_id: FR-040
story_title: Trend-Based Revenue Projection
epic: EP-5
personas: [U1, U2]
priority: Must
story_points: 8
methods:
  - name: CAGR-based extrapolation
    input: last 3 years of annual data
  - name: Seasonality-adjusted quarterly model
    input: last 12 quarters
```
**As an** equity analyst, **I want** two independent revenue projection methods with my choice of base case, **so that** I can sanity-check the model against my own view.

**Acceptance Criteria**
1. **Given** analysis completes, **when** the forecast view renders, **then** both a CAGR-based extrapolation (from 3 years of annual data) and a seasonality-adjusted quarterly model (from 12 quarters) are computed and displayed.
2. **Given** both projections, **when** I select one as the base scenario, **then** the other remains visible as a secondary reference line.

---

```
story_id: FR-041
story_title: Scenario Modeling
epic: EP-5
personas: [U1, U2, U3]
priority: Must
story_points: 5
scenarios:
  - name: Bear
    description: Historical downside volatility applied to base trend
  - name: Base
    description: Trend projection (default)
  - name: Bull
    description: Upside using highest recent growth rate and optimistic management tone signals
```
**As an** investor, **I want** Bear / Base / Bull scenario bands on the forecast, **so that** I understand the plausible range of outcomes, not a single point estimate.

**Acceptance Criteria**
1. **Given** the forecast chart, **then** confidence bands display for Bear (historical downside volatility applied to trend), Base (trend projection, default), and Bull (highest recent growth rate plus optimistic tone signals).
2. **Given** the scenario selector, **when** I toggle between scenarios, **then** the chart updates in place without a page reload.

---

```
story_id: FR-042
story_title: Management Guidance Overlay
epic: EP-5
personas: [U2]
priority: Should
story_points: 3
depends_on: FR-032
```
**As an** equity analyst, **I want** management's own guidance overlaid on the model forecast, **so that** divergence between the model and management is impossible to miss.

**Acceptance Criteria**
1. **Given** guidance extracted by FR-032 exists, **when** the forecast chart renders, **then** the guidance range is overlaid as a distinct band labeled "Management Guidance".
2. **Given** a material divergence between model trend and management guidance, **when** it occurs, **then** the system flags the direction and magnitude of the divergence.
3. **Given** no extracted guidance, **then** the overlay toggle is hidden.

---

```
story_id: FR-043
story_title: Margin & Profitability Forecast
epic: EP-5
personas: [U2, U4]
priority: Should
story_points: 5
metrics: [gross_margin_pct, operating_margin_pct, net_margin_pct]
signal_threshold: consistent directional movement over 3+ consecutive quarters
```
**As an** FP&A professional, **I want** margins projected forward alongside revenue, **so that** I can see whether profitability is structurally improving or eroding.

**Acceptance Criteria**
1. **Given** the forecast view, **then** gross, operating, and net margin are projected forward using the same trend methodology as revenue.
2. **Given** consistent directional margin movement over 3+ consecutive quarters, **when** it is detected, **then** margin compression or expansion is explicitly called out as a signal.

---

```
story_id: FR-044
story_title: Leading Indicator Panel
epic: EP-5
personas: [U2, U5]
priority: Could
story_points: 3
conditional: displayed only when data is present in filings
indicators: [RPO, deferred_revenue_balance, deferred_revenue_change, customer_count, NRR, order_backlog, rd_pct_of_revenue]
```
**As a** startup founder, **I want** forward-looking operational indicators shown next to the forecast, **so that** I can judge revenue visibility the way a professional analyst would.

**Acceptance Criteria**
1. **Given** filings disclosing any of the listed indicators, **when** the forecast view renders, **then** those indicators display as forward signals alongside the forecast chart.
2. **Given** an indicator absent from the filings, **then** it is omitted from the panel.

---

```
story_id: FR-045
story_title: Forecast Disclaimer
epic: EP-5
story_type: compliance
priority: Must
story_points: 1
placement: permanent banner on all forecast views and PDF exports
disclaimer_text: >
  All projections are model-generated estimates based on historical SEC filings
  and are not investment advice. Actual results may differ materially.
```
**As the** platform team, **we need** a permanent disclaimer on every forecast surface, **so that** the product meets its legal obligations (NFR-12).

**Acceptance Criteria**
1. **Given** any forecast view or PDF export containing projections, **then** the disclaimer banner is permanently displayed with the exact approved text.
2. **Given** the banner, **then** it links to a methodology explanation.

---

### EP-6 — Reporting & Export

```
epic_id: EP-6
screen: SCREEN-6
```

---

```
story_id: FR-050
story_title: PDF Research Report
epic: EP-6
personas: [U2, U3, U4]
priority: Must
story_points: 8
contents: [company_overview, key_metrics_card, financial_trend_charts, ai_analysis_summaries, risk_factor_highlights, forecast_charts, data_sources_appendix]
```
**As a** corp dev professional, **I want** a publication-quality PDF of the full analysis, **so that** I can circulate it to an investment committee without rework.

**Acceptance Criteria**
1. **Given** a completed analysis, **when** I generate the PDF report, **then** it contains: company overview, key metrics card, financial trend charts, AI analysis summaries, risk factor highlights, forecast charts, and a data sources appendix.
2. **Given** the generated PDF, **then** it includes generation timestamp, platform branding, and page numbers.

---

```
story_id: FR-051
story_title: CSV Data Export
epic: EP-6
personas: [U2, U4]
priority: Must
story_points: 3
csv_columns: [metric_name, period_fiscal_quarter_or_year, value, unit, source_accession_number]
```
**As an** FP&A professional, **I want** the normalized financials as CSV, **so that** I can pull the data into my own models.

**Acceptance Criteria**
1. **Given** a completed analysis, **when** I export CSV, **then** it includes income statement, balance sheet, and cash flow data at both annual and quarterly granularity.
2. **Given** each CSV row, **then** it carries: metric name, period (fiscal quarter or year), value, unit, and source accession number.

---

```
story_id: FR-052
story_title: Analyst Notes
epic: EP-6
personas: [U2]
priority: Could
story_points: 2
max_length: 2000 characters
storage: session-local only (not persisted server-side)
```
**As an** equity analyst, **I want** to attach my own notes to the report, **so that** my perspective ships alongside the machine-generated analysis.

**Acceptance Criteria**
1. **Given** the export screen, **when** I write notes, **then** input is limited to 2,000 characters with a live character counter.
2. **Given** notes exist at export time, **then** they appear in the PDF as a distinct labeled section.
3. **Given** the session ends, **then** notes are gone — they are stored session-local only, never server-side.

---

```
story_id: FR-053
story_title: Report Customization
epic: EP-6
personas: [U2, U3]
priority: Should
story_points: 3
```
**As a** corp dev professional, **I want** to choose which sections the PDF includes, **so that** the report fits its audience.

**Acceptance Criteria**
1. **Given** the export screen, **when** I toggle individual sections on/off, **then** the export honors my selection.
2. **Given** my selection, **when** I preview, **then** a structural preview shows included content before the PDF is generated.

---

```
story_id: FR-054
story_title: Source Traceability
epic: EP-6
personas: [U2, U3, U4]
priority: Must
story_points: 3
```
**As an** equity analyst, **I want** every exported table and chart footnoted with its SEC source, **so that** anyone reading the report can verify the data on SEC.gov.

**Acceptance Criteria**
1. **Given** any data table or chart in the exported PDF, **then** a footnote cites the SEC accession number and filing date of the source document.

---

### EP-7 — AI Platform Enablers

```
epic_id: EP-7
story_type: technical enablers
pipeline_step: 5
provider: agnostic — resolved from .env file
model: agnostic — resolved from .env file
api: agnostic — resolved from .env file
```

---

```
story_id: AI-001
story_title: Configurable Model Selection
epic: EP-7
story_type: enabler
priority: Must
story_points: 3
```
**As the** platform team, **we need** the LLM provider, model, and API endpoint to be configurable from the `.env` file, **so that** the AI layer can be swapped or upgraded without code changes.

**Acceptance Criteria**
1. **Given** a model configured in `.env`, **when** any LLM task runs, **then** that model is used for all analysis types.
2. **Given** any analysis call, **then** it is dispatched via the provider's Messages API with structured JSON output requirements per analysis type.

---

```
story_id: AI-002
story_title: Input Chunking
epic: EP-7
story_type: enabler
priority: Must
story_points: 5
strategy: sentence-boundary splitting
overlap: 10%
```
**As the** platform team, **we need** filing sections that exceed the model's context window chunked with overlap and re-synthesized, **so that** no information is lost at chunk boundaries.

**Acceptance Criteria**
1. **Given** a section exceeding the model's context window, **when** it is processed, **then** it is split at sentence boundaries with 10% overlap between chunks.
2. **Given** per-chunk results, **when** all chunks complete, **then** a second synthesis pass merges them into a single coherent output.

---

```
story_id: AI-003
story_title: Prompt Versioning
epic: EP-7
story_type: enabler
priority: Should
story_points: 2
purpose: [reproducibility, regression_testing]
```
**As the** platform team, **we need** all prompts version-controlled with the version tag stored on every output, **so that** outputs are reproducible and prompt changes are regression-testable.

**Acceptance Criteria**
1. **Given** the codebase, **then** all prompts live in version-controlled prompt files.
2. **Given** any AI output, **then** the prompt version used is stored alongside it, allowing identical regeneration when needed.

---

```
story_id: AI-004
story_title: AI Output Caching
epic: EP-7
story_type: enabler
priority: Should
story_points: 3
cache_key: (CIK, accession_number, prompt_version)
cache_ttl: indefinite
invalidation_triggers: [prompt_version_change, user_initiated_rerun]
```
**As the** platform team, **we need** AI outputs cached by (CIK, accession number, prompt version), **so that** repeat analyses don't re-spend LLM tokens on unchanged inputs.

**Acceptance Criteria**
1. **Given** an AI output exists for the same (CIK, accession_number, prompt_version) key, **when** the same analysis is requested, **then** the cached output is served.
2. **Given** a prompt version change or a user-initiated rerun, **when** either occurs, **then** the affected cache entries are invalidated and regenerated.

---

```
story_id: AI-005
story_title: Structured Output Enforcement
epic: EP-7
story_type: enabler
priority: Must
story_points: 3
format: JSON with defined schema per analysis type
```
**As the** platform team, **we need** every AI output validated against its JSON schema before storage, **so that** malformed model responses never corrupt downstream views.

**Acceptance Criteria**
1. **Given** an AI response, **when** it is received, **then** it is validated against the defined schema for its analysis type before storage.
2. **Given** a response that fails validation, **when** fallback runs, **then** plain-text extraction is stored instead with confidence set to Low.

---

## S7 — USER JOURNEY & SCREEN MAP

```
section_id: S7
content_type: story_map
```

### S7.1 — User Journey (Story Map Backbone)

```
type: sequential_user_journey
note: Steps map 1:1 to the epics that implement them.
```

| Step | Screen ID  | User Activity                        | System Response                                      | Epic  |
|------|------------|--------------------------------------|------------------------------------------------------|-------|
| 1    | SCREEN-1   | Enter ticker or company name          | Return typeahead suggestions (<200 ms)               | EP-1  |
| 2    | SCREEN-2   | Confirm company selection             | Display filing list, metadata, date-range selector   | EP-1  |
| 3    | SCREEN-2   | Click "Analyze Company"              | Begin async pipeline; return job_id                  | EP-2  |
| 4    | SCREEN-3   | Wait (< 3 min)                       | Step-by-step status updates via WebSocket            | EP-2  |
| 5    | SCREEN-4   | Explore financials and AI insights    | Interactive charts, Health Score, AI summaries       | EP-3, EP-4 |
| 6    | SCREEN-5   | Select scenario; toggle guidance      | Forecast chart updates dynamically                   | EP-5  |
| 7    | SCREEN-6   | Configure sections and download       | Generate and serve PDF / CSV                         | EP-6  |

### S7.2 — Screen Specifications

---

```
screen_id: SCREEN-1
title: Landing & Search
supports_stories: [FR-001, FR-002]
```
- Full-width centered search input. Placeholder: `"Search by ticker or company name (e.g., AAPL, Microsoft)"`
- Typeahead dropdown: company name, ticker, exchange badge per result
- Last 5 recent searches displayed below (session-local storage)
- Brief platform description and example companies for first-time visitors

---

```
screen_id: SCREEN-2
title: Company Confirmation
supports_stories: [FR-001, FR-003, FR-004]
```
- Company header: legal name, ticker, exchange, SIC sector code, CIK
- Filing list table: type (10-K / 10-Q), period end date, filed date, EDGAR accession number
- Date range selector (default: last 3 fiscal years)
- "Analyze Company" primary CTA; "Change Company" secondary action

---

```
screen_id: SCREEN-3
title: Loading / Processing State
supports_stories: [FR-010, FR-011, FR-012]
pipeline_steps_displayed: [Fetching filings, Parsing documents, Extracting financials, Running AI analysis, Building forecast]
```
- Named step progress with animated progress bar and estimated time remaining
- Cancel button terminates the job and returns user to SCREEN-2

---

```
screen_id: SCREEN-4
title: Research Dashboard
supports_stories: [FR-020, FR-021, FR-022, FR-023, FR-024, FR-025, FR-030, FR-031, FR-032, FR-033, FR-034, FR-035]
tabs: [Overview, Income Statement, Balance Sheet, Cash Flow, AI Insights, Forecast, Export]
```
- Sticky company header: Financial Health Score badge, Revenue (TTM), Latest Filing Date
- **Overview tab:** Financial Health Score breakdown card, Key Metrics Summary Card (FR-025), AI executive brief for most recent 10-K (FR-033)
- **Financial tabs (Income / Balance / Cash Flow):** Charts with period toggle, full metric tables below charts, filing source links on each data row
- **AI Insights tab:** Filing selector, per-filing narrative summaries, Risk Factor Changes panel, Guidance History table, Tone Timeline
- **Forecast tab:** Routes to SCREEN-5 content within the tab

---

```
screen_id: SCREEN-5
title: Forecast View
parent_tab: SCREEN-4 > Forecast tab
supports_stories: [FR-040, FR-041, FR-042, FR-043, FR-044, FR-045]
```
- Revenue projection chart: actuals (solid line) + forecast confidence band (shaded)
- Scenario selector: `Bear / Base / Bull` — chart updates in place
- Toggle: overlay management guidance range (shown only if FR-032 extracted guidance)
- Margin forecast panels: gross, operating, and net margin projections
- Leading Indicators panel: RPO, deferred revenue, backlog, R&D % of revenue
- Methodology tooltip per projection
- Permanent disclaimer banner (FR-045) at bottom

---

```
screen_id: SCREEN-6
title: Export
parent_tab: SCREEN-4 > Export tab
supports_stories: [FR-050, FR-051, FR-052, FR-053, FR-054]
```
- Section checklist: toggle each report section on/off with structural preview
- Analyst Notes textarea: 2,000-character limit with live character counter
- "Download PDF Report" and "Download CSV Data" as separate action buttons

---

## S8 — ARCHITECTURAL RUNWAY

```
section_id: S8
content_type: technical_enablers
architecture_pattern: three-tier web application with decoupled async pipeline
note: >
  Shared technical foundation the stories above build on. Maintained by the
  team as architectural runway; changes go through backlog refinement like
  any other work item.
```

### S8.1 — Architecture Overview

```
tiers:
  - tier: 1
    name: Frontend
    technology: React SPA
  - tier: 2
    name: Backend API + Task Queue
    technology: FastAPI + Celery
  - tier: 3
    name: Data Layer
    technology: PostgreSQL + S3-compatible object store + Redis
external_integrations:
  - Configurable LLM provider API (see AI-001)
  - SEC EDGAR APIs
realtime_protocol: WebSocket (job status updates)
```

### S8.2 — Technology Stack

```
type: table
rows_are: stack_components
```

| Layer               | Technology                         | Rationale                                                              |
|---------------------|------------------------------------|------------------------------------------------------------------------|
| Frontend            | React 18 + TypeScript              | Component model suits tab-heavy dashboard; TypeScript enforces contracts |
| UI Components       | radix-ui + Tailwind CSS           | Accessible, themeable; no heavy runtime bundle                         |
| Charts              | Recharts                           | Declarative React charts with responsive containers                    |
| State Management    | React Query + Zustand              | React Query for server state caching; Zustand for UI state             |
| Backend API         | Python 3.12 / FastAPI              | Async support critical for concurrent EDGAR requests                   |
| Task Queue          | Celery + Redis                     | Async pipeline execution, retry logic, job status tracking             |
| AI Layer            | Configurable LLM                   | Long-document analysis; structured JSON extraction                     |
| Primary Database    | PostgreSQL 16                      | Relational model for normalized financials and AI outputs              |
| Document Storage    | minio                              | Blob storage for raw HTML/PDFs with lifecycle TTL policies             |
| Cache               | Redis                              | EDGAR response cache, job status, WebSocket session state              |
| Frontend Hosting    | vite/docker on local               | Edge-optimized CDN delivery for SPA                                    |
| Backend Hosting     | docker on local                    | Containerized; scales horizontally for pipeline concurrency            |
| Monitoring          | simple logs                        | Pipeline duration, EDGAR health, LLM latency, error rates              |

### S8.3 — REST API Endpoints

```
type: table
rows_are: api_endpoint_definitions
```

| Endpoint                              | Method | Description                                                        |
|---------------------------------------|--------|--------------------------------------------------------------------|
| `/api/companies/search`               | GET    | Search by ticker or company name; returns CIK and company metadata |
| `/api/companies/{cik}/filings`        | GET    | List available 10-K and 10-Q filings with dates and accession numbers |
| `/api/companies/{cik}/analyze`        | POST   | Trigger full analysis pipeline; returns job_id                     |
| `/api/jobs/{job_id}/status`           | GET    | Return current pipeline step, % complete, and error details        |
| `/api/companies/{cik}/financials`     | GET    | Normalized income, balance sheet, and cash flow data by period     |
| `/api/companies/{cik}/insights`       | GET    | AI summaries, risk factor diffs, tone scores, guidance table       |
| `/api/companies/{cik}/forecast`       | GET    | Revenue and margin projections with Bear / Base / Bull bands       |
| `/api/companies/{cik}/report`         | POST   | Generate and return PDF report with user-selected sections         |
| `/api/companies/{cik}/export/csv`     | GET    | Download raw normalized financial data as structured CSV           |

### S8.4 — Analysis Pipeline

```
type: sequential_pipeline
execution: asynchronous (Celery tasks)
trigger: POST /api/companies/{cik}/analyze
status_channel: WebSocket
```

```
PIPELINE STEP 1: EDGAR Fetch
  input:  CIK, date_range
  action: Query EDGAR submissions API
  output: Filing manifest (accession numbers, dates, types) persisted to PostgreSQL
  cache:  Skip download if filing already in object-store cache

PIPELINE STEP 2: Document Download
  input:  Filing manifest
  action: Download HTML/XBRL/PDF documents
  output: Raw files stored in object store with 24-hour TTL
  cache:  Check object store before downloading

PIPELINE STEP 3: Financial Extraction
  input:  Raw documents from object store
  action: XBRL-first parse → HTML table fallback → normalize to canonical schema
  output: Structured financial time-series stored in PostgreSQL
  flags:  Unit anomalies, negative values, restatements flagged for user review

PIPELINE STEP 4: Text Section Extraction
  input:  Raw documents from object store
  action: Extract MD&A, Risk Factors, Business Overview by section header matching
  output: Plain-text sections stored in PostgreSQL

PIPELINE STEP 5: AI Analysis (parallelizable tasks)
  input:  Extracted text sections from PostgreSQL
  tasks:
    - MD&A tone classification (FR-030)
    - Risk factor year-over-year diff (FR-031)
    - Management guidance extraction (FR-032)
    - Per-filing narrative summary (FR-033)
    - Segment/geographic extraction (FR-034)
  output: AI outputs stored with prompt_version tag in PostgreSQL

PIPELINE STEP 6: Health Score Computation
  input:  Normalized financial data from PostgreSQL
  action: Compute Financial Health Score (5 components × 20%)
  output: Score and sub-scores stored in PostgreSQL

PIPELINE STEP 7: Forecast Generation
  input:  Normalized financial time-series
  action: Run CAGR + seasonality-adjusted models; generate Bear/Base/Bull scenario bands
  output: Projection arrays stored in PostgreSQL

PIPELINE STEP 8: Completion Signal
  action: Publish job-complete event via WebSocket
  result: Frontend loads dashboard data
```

### S8.5 — Logical Data Storage Schema

```
type: table
rows_are: data_store_definitions
```

| Store                  | Technology    | Content                                                                  |
|------------------------|---------------|--------------------------------------------------------------------------|
| `companies` table      | PostgreSQL    | CIK, name, ticker, exchange, SIC, metadata                              |
| `filings` table        | PostgreSQL    | Accession number, CIK, type, period, filed date, object-store path      |
| `financials` table     | PostgreSQL    | metric_name, value, unit, period, filing_id, extraction_method           |
| `text_sections` table  | PostgreSQL    | section_type, content, filing_id                                         |
| `ai_outputs` table     | PostgreSQL    | output_type, content_json, prompt_version, confidence, filing_id         |
| `forecast` table       | PostgreSQL    | metric, period, bear_value, base_value, bull_value, model_version        |
| `raw_documents`        | minio (S3 API)| Full filing HTML/PDF files keyed by accession number; 24-hr TTL          |
| `job_status`           | Redis         | job_id → { step, progress_pct, error, created_at }                       |

---

## S9 — QUALITY ATTRIBUTES & DEFINITION OF DONE

```
section_id: S9
content_type: non_functional_requirements
role: >
  System-level acceptance criteria. These apply across stories; a story is
  not Done if it regresses any of them. IDs retained from spec v1.0.
```

### S9.1 — Quality Attributes (NFRs)

| ID     | Category               | System-Level Acceptance Criterion                                                                                          |
|--------|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| NFR-01 | Performance – Pipeline | End-to-end analysis completes in < 3 minutes for companies with ≤ 12 filings in scope                                       |
| NFR-02 | Performance – Dashboard| Dashboard renders initial data within 1.5 seconds of job-complete WebSocket notification                                     |
| NFR-03 | Performance – Search   | Autocomplete suggestions returned within 200 ms of keystroke                                                                 |
| NFR-04 | Availability           | 99.5% monthly uptime, excluding planned maintenance and SEC EDGAR downtime                                                   |
| NFR-05 | Scalability            | Maximum analysis concurrency is 5 jobs (per Decision D4); additional jobs are queued with a user-visible queue position estimate |
| NFR-06 | Data Accuracy          | Financial extraction accuracy ≥ 95% vs. source filing; validated quarterly against a benchmark set of 50 known companies     |
| NFR-07 | Security – Secrets     | API keys and infrastructure credentials stored in `.env` file                                                                |
| NFR-08 | Security – Privacy     | No user PII stored. All processed data is publicly available SEC content                                                     |
| NFR-09 | EDGAR Compliance       | All EDGAR requests include a valid User-Agent header per SEC Fair Access Policy; rate-limited to ≤ 10 req/sec                |
| NFR-10 | Accessibility          | Frontend meets WCAG 2.1 Level AA; all charts have accessible text-based data table fallbacks                                 |
| NFR-11 | Browser Support        | Fully functional on Chrome, Firefox, Safari, and Edge (latest 2 major versions each)                                         |
| NFR-12 | Legal / Disclaimer     | Investment disclaimer on all forecast views and PDF exports; AI-generated content clearly labeled throughout                 |
| NFR-13 | Monitoring             | Pipeline failures and EDGAR API errors trigger alerts within 5 minutes; error rate dashboard maintained                      |

> **Change note vs. v1.0:** NFR-05 originally targeted 100 concurrent jobs; Decision D4 (S10.1) set maximum concurrency to 5 with queueing. NFR-05 above reflects the decided value.

### S9.2 — Definition of Done (applies to every story)

```
type: checklist
scope: every user story and enabler in S6
```

- [ ] All acceptance criteria demonstrably pass.
- [ ] Unit tests written and green; no regression in the existing suite.
- [ ] Quality attributes S9.1 not regressed (performance-relevant stories measured against NFR-01/02/03).
- [ ] AI-generated content surfaces its label and source links (NFR-12, FR-035) where applicable.
- [ ] Accessible: keyboard-navigable, WCAG 2.1 AA for any new UI (NFR-10).
- [ ] No secrets in code or version control; configuration via `.env` (NFR-07).
- [ ] Code reviewed and merged to main; deployable via the standard docker-compose stack.

---

## S10 — DECISION LOG & ICEBOX

```
section_id: S10
content_type: decision_log_and_icebox
```

### S10.1 — Decision Log (resolved during backlog refinement)

```
type: table
rows_are: resolved_decisions
note: These were open questions in spec v1.0; owners have since decided. IDs D1–D7 correspond to former Q1–Q7.
```

| ID | Question                                                                                          | Decision                                             | Owner             |
|----|---------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------|
| D1 | Will Release 1 require user authentication, or is it anonymous and session-based?                 | Anonymous, session-based; no persistent accounts     | Product           |
| D2 | Should analysis results be persisted server-side, or ephemeral (session-only)?                    | Persist server-side in the database                  | Product           |
| D3 | How should the platform handle restatements or going-concern audit opinions?                      | Out of scope for Release 1 (ignore for now)          | Product / Legal   |
| D4 | What is the acceptable concurrency / queue behavior?                                              | Maximum concurrency is 5 jobs; excess jobs queue     | Engineering       |
| D5 | Should the Financial Health Score methodology be transparent or proprietary?                      | Fully transparent — formula shown to user            | Product           |
| D6 | How should fiscal year calendar variations (non-December year-ends) be handled?                   | Handle them — normalize cross-period comparisons     | Engineering       |
| D7 | Should the platform proactively cache S&P 500 filings, or remain strictly on-demand?              | Proactively cache S&P 500 filings                    | Engineering       |

### S10.2 — Icebox (candidate epics for Release 2+)

```
type: icebox_list
release: 2+
items_are: candidate_epics_not_committed
```

- **Multi-company comparison** — side-by-side financial benchmarking across 2–5 companies with shared time axes
- **Sector & peer benchmarking** — automatically surface comparable public companies by SIC code and display median peer metrics
- **Earnings call transcript integration** — combine filing data with earnings call Q&A for fuller management context
- **8-K event monitoring** — surface material events (pre-announcements, executive changes, M&A) in near real time
- **New filing alerts** — email or push notification when a tracked company files a new 10-K or 10-Q
- **International expansion** — support for 20-F filers (foreign private issuers using US GAAP or IFRS)
- **Analyst collaboration** — shared workspaces, annotation of AI insights, comment threading
- **Portfolio view** — simultaneous tracking and aggregated health scoring across multiple companies

---

## S11 — APPENDIX: GLOSSARY

```
section_id: S11
content_type: term_definitions
```

### S11.1 — Domain Terms

| Term              | Definition                                                                                                                                                     |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 10-K              | Annual report filed with the SEC by U.S. public companies. Contains full-year audited financial statements, MD&A, risk factors, and business overview.         |
| 10-Q              | Quarterly report filed for Q1, Q2, and Q3 of each fiscal year. Contains unaudited interim financial statements and an abbreviated MD&A.                       |
| CIK               | Central Index Key — the SEC's unique numeric identifier for every registered filing entity.                                                                    |
| EDGAR             | Electronic Data Gathering, Analysis, and Retrieval — the SEC's public database and API system for all company filings.                                         |
| XBRL              | eXtensible Business Reporting Language — machine-readable financial data tagging standard mandated by the SEC for financial statement disclosures.              |
| MD&A              | Management's Discussion and Analysis — the section of a 10-K or 10-Q where management narrates financial performance and forward outlook.                      |
| EBITDA            | Earnings Before Interest, Taxes, Depreciation and Amortization — a common proxy for operating cash generation.                                                 |
| FCF               | Free Cash Flow — operating cash flow minus capital expenditures; cash available after maintaining and growing the business.                                     |
| RPO               | Remaining Performance Obligations — contracted future revenue not yet recognized; a leading indicator of near-term revenue visibility.                          |
| NRR               | Net Revenue Retention — revenue retained from existing customers including expansion, contraction, and churn; key SaaS health metric.                          |
| CAGR              | Compound Annual Growth Rate — the smoothed annualized growth rate over a multi-year period.                                                                    |
| TTM               | Trailing Twelve Months — the sum of the most recent four quarterly results, used to annualize metrics on a rolling basis.                                      |
| MRQ               | Most Recent Quarter — refers to the single most recently reported fiscal quarter.                                                                              |
| Bear / Base / Bull| Three forecast scenarios representing pessimistic, expected, and optimistic projections respectively.                                                          |
| SIC               | Standard Industrial Classification — a numeric code system the SEC uses to categorize companies by industry.                                                   |
| Accession Number  | The SEC's unique identifier for each individual filing submission (format: XXXXXXXXXX-YY-NNNNNN).                                                             |

### S11.2 — Agile Terms (as used in this document)

| Term                 | Definition                                                                                                                       |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Epic                 | A large body of work grouping related user stories toward one outcome (EP-1 … EP-7).                                              |
| User Story           | A small, testable requirement expressed as "As a \<persona\>, I want \<capability\>, so that \<benefit\>".                        |
| Enabler Story        | A story delivering technical or compliance capability rather than direct user-facing value (marked `story_type: enabler`).        |
| Acceptance Criteria  | Given/When/Then conditions that must pass for a story to be accepted.                                                              |
| Story Points         | Relative effort estimate on the Fibonacci scale (1, 2, 3, 5, 8, 13).                                                               |
| MoSCoW               | Prioritization scheme: Must have, Should have, Could have, Won't have (this release).                                              |
| Definition of Done   | The team-wide checklist (S9.2) every story must satisfy beyond its own acceptance criteria.                                        |
| Icebox               | Captured but uncommitted ideas; candidates for future release backlogs (S10.2).                                                    |
| Architectural Runway | The shared technical foundation (S8) maintained ahead of feature stories that depend on it.                                        |
| Story Map            | The user journey backbone (S7.1) that orders stories along the end-to-end user experience.                                         |

---

```
doc_id: SEC-FIP-SPEC-001
end_of_document: true
version: "2.0-agile"
```
