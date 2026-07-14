---
doc_id: SEC-FIP-SPEC-001
doc_type: product_functional_specification
product_name: SEC Filing Intelligence Platform
version: "1.0"
status: draft
date: 2026-06
classification: internal
author: generated
total_sections: 11
requirement_ids: [FR-001, FR-002, FR-003, FR-004, FR-005, FR-006, FR-010, FR-011, FR-012, FR-013, FR-014, FR-020, FR-021, FR-022, FR-023, FR-024, FR-025, FR-030, FR-031, FR-032, FR-033, FR-034, FR-035, FR-040, FR-041, FR-042, FR-043, FR-044, FR-045, FR-050, FR-051, FR-052, FR-053, FR-054, AI-001, AI-002, AI-003, AI-004, AI-005]
nfr_ids: [NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-09, NFR-10, NFR-11, NFR-12, NFR-13]
open_question_ids: [Q1, Q2, Q3, Q4, Q5, Q6, Q7]
persona_ids: [U1, U2, U3, U4, U5]
screen_ids: [SCREEN-1, SCREEN-2, SCREEN-3, SCREEN-4, SCREEN-5, SCREEN-6]
---

# SEC Filing Intelligence Platform — Product & Functional Specification

---

## DOCUMENT MAP

| Section ID | Title                              | Content Type                    |
|------------|------------------------------------|---------------------------------|
| S1         | Executive Summary                  | Narrative                       |
| S2         | Product Vision & Objectives        | Goals + Measurable Targets      |
| S3         | Target Users                       | Personas                        |
| S4         | Scope                              | Boundaries + Assumptions        |
| S5         | Data Sources & Filing Coverage     | Integration Reference           |
| S6         | Functional Requirements            | Requirements (FR-### + AI-###)  |
| S7         | User Experience & Interface        | UX Flows + Screen Specs         |
| S8         | Technical Architecture             | System Design                   |
| S9         | Non-Functional Requirements        | Constraints (NFR-##)            |
| S10        | Open Questions & Future Roadmap    | Decision Log + Roadmap          |
| S11        | Appendix: Glossary                 | Term Definitions                |

---

## S1 — EXECUTIVE SUMMARY

```
section_id: S1
content_type: narrative
purpose: High-level product description for stakeholder alignment
```

The SEC Filing Intelligence Platform is a web application that enables investors, analysts, and finance professionals to rapidly assess a company's financial health and near-term growth trajectory. By automatically retrieving, parsing, and analyzing the last three years of 10-K (annual) and 10-Q (quarterly) filings from the SEC's EDGAR database, the platform converts thousands of pages of regulatory disclosures into structured, actionable intelligence.

The platform combines structured financial data extraction with AI-powered qualitative analysis to deliver a unified research experience — from raw financial metrics and trend charts to plain-language summaries of management commentary, risk factor changes, and forward guidance. A built-in forecasting module projects revenue, margins, and key indicators through the end of the next fiscal year, integrating both statistical trend modeling and any explicit management guidance found within the filings.

The result is a research workflow that previously required hours of manual extraction condensed into minutes, with every data point traceable back to its source filing on SEC.gov.

---

## S2 — PRODUCT VISION & OBJECTIVES

```
section_id: S2
content_type: goals_and_metrics
```

### S2.1 — Vision Statement

> Democratize institutional-grade financial research by transforming dense SEC regulatory filings into clear, actionable company intelligence — available to any analyst or investor in minutes, not hours.

### S2.2 — Primary Objectives

```
type: ordered_list
items_are: goals
```

1. Automatically retrieve and parse up to 3 years of 10-K and 10-Q filings from SEC EDGAR for any U.S. publicly traded company.
2. Extract, normalize, and visualize key financial metrics (revenue, margins, cash flow, leverage) across all filing periods.
3. Apply AI-driven natural language analysis to MD&A sections, risk factors, and management forward guidance.
4. Generate a data-driven growth forecast through the next fiscal year using trend modeling and management guidance signals.
5. Produce an exportable, publication-quality research summary suitable for investment committees and deal teams.

### S2.3 — v1.0 Success Metrics

```
type: table
rows_are: measurable_targets
```

| Metric                                              | v1.0 Target       |
|-----------------------------------------------------|-------------------|
| End-to-end analysis time per company                | < 3 minutes       |
| Financial extraction accuracy vs. source filing     | ≥ 95%             |
| User task completion rate (search → report)         | ≥ 80%             |
| Net Promoter Score (NPS)                            | ≥ 40              |
| AI summary quality rating (user-rated 1–5)          | ≥ 4.0 average     |

---

## S3 — TARGET USERS

```
section_id: S3
content_type: personas
```

| Persona ID | Persona Name                  | Role Description                                                    | Primary Use Case                                             |
|------------|-------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------|
| U1         | Individual Investor           | Self-directed retail investor doing pre-investment due diligence    | Assess financial health before taking a position             |
| U2         | Equity Analyst                | Buy-side or sell-side analyst maintaining a coverage universe       | Accelerate earnings review; supplement primary research      |
| U3         | Corporate Development / M&A   | Corp dev or PE professional evaluating acquisition targets          | Rapid target screening and financial health triage           |
| U4         | FP&A / Strategy Professional  | Internal finance team benchmarking against public-market peers      | Competitive analysis; board-level reporting context          |
| U5         | Startup Founder / Operator    | Founder benchmarking against public companies in their sector       | Understand competitive dynamics and unit economics           |

---

## S4 — SCOPE

```
section_id: S4
content_type: scope_boundaries
```

### S4.1 — In Scope (Version 1.0)

```
type: inclusion_list
version: v1.0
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

### S4.2 — Out of Scope (Version 1.0)

```
type: exclusion_list
version: v1.0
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
note: These are treated as true for v1.0 design purposes. Violations require re-scoping.
```

- All target companies file electronically with SEC EDGAR in HTML or XBRL format.
- SEC EDGAR APIs (data.sec.gov) remain publicly available and free to access without authentication.
- XBRL-tagged financial data is available for all exchange-listed companies within the target filing window.
- Analysis is performed on-demand (user-initiated) rather than pre-cached across all public companies.
- AI analysis outputs are advisory only and do not constitute investment advice.

---

## S5 — DATA SOURCES & FILING COVERAGE

```
section_id: S5
content_type: integration_reference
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

## S6 — FUNCTIONAL REQUIREMENTS

```
section_id: S6
content_type: functional_requirements
requirement_format: ID | Title | Description
total_requirements: 40
subsections: [S6.1, S6.2, S6.3, S6.4, S6.5, S6.6, S6.7]
```

---

### S6.1 — Company Search & Filing Discovery

```
subsection_id: S6.1
user_flow_step: 1-3
screens: [SCREEN-1, SCREEN-2]
```

---

```
id: FR-001
title: Ticker & Name Search
subsection: S6.1
```
The user can search for any U.S. publicly traded company by stock ticker symbol or company name. The system resolves the input to an SEC CIK (Central Index Key) and returns a company confirmation card showing: full legal name, primary ticker, exchange, SIC industry code, and CIK.

---

```
id: FR-002
title: Typeahead Autocomplete
subsection: S6.1
performance_constraint: results within 200ms of keystroke
```
As the user types, up to 8 matching suggestions appear within 200 ms, ranked by relevance (exact ticker match first, then name prefix match). Each suggestion displays company name, ticker, and exchange badge.

---

```
id: FR-003
title: Filing Index Construction
subsection: S6.1
```
Upon company confirmation, the system queries EDGAR for all 10-K, 10-K/A, 10-Q, and 10-Q/A filings. It filters to the most recent 3 fiscal years and all quarters within that window, preferring amendments over originals. The resulting filing list — with date, type, and SEC.gov link — is displayed to the user before analysis begins.

---

```
id: FR-004
title: Date Range Adjustment
subsection: S6.1
```
The user can optionally adjust the analysis window (e.g., extend to 4 years or narrow to 2 years) before triggering the analysis pipeline.

---

```
id: FR-005
title: EDGAR Rate Limit Compliance
subsection: S6.1
type: compliance_requirement
regulation: SEC EDGAR Fair Access Policy
```
The backend enforces a maximum of 10 EDGAR API requests per second. Requests are queued accordingly. All requests include a User-Agent header identifying the application, per EDGAR requirements.

---

```
id: FR-006
title: Document Caching
subsection: S6.1
cache_ttl: 24 hours
```
Retrieved filing documents are cached with a 24-hour TTL. If the same company is requested again within the cache window, raw documents are served from cache to avoid redundant EDGAR fetches.

---

### S6.2 — Document Ingestion & Parsing

```
subsection_id: S6.2
pipeline_steps: [2, 3, 4]
```

---

```
id: FR-010
title: Multi-Format Ingestion
subsection: S6.2
parsing_priority_order: [XBRL, HTML, PDF/OCR]
```
The system ingests filing documents in HTML (with inline XBRL), plain-text (.txt), and PDF formats. Parsing strategy: XBRL-tagged structured data is used first for financial tables; HTML parsing is the fallback for non-XBRL content; PDF/OCR parsing is last resort.

---

```
id: FR-011
title: Section Extraction
subsection: S6.2
target_sections: [Item 1, Item 1A, Item 7, Item 2, Item 8]
```
The parser reliably identifies and extracts: Item 1 (Business), Item 1A (Risk Factors), Item 7 / Item 2 (MD&A), and Item 8 / Item 1 (Financial Statements) by header text matching and positional heuristics. Extracted sections are stored as clean plain text with paragraph structure preserved.

---

```
id: FR-012
title: Financial Table Normalization
subsection: S6.2
anomaly_handling: flag_for_user_review
```
Extracted line items are mapped to a canonical schema with standardized metric names (e.g., `us-gaap:Revenues` → `revenue`). The system detects and normalizes unit differences (thousands vs. millions). Anomalies — unexpectedly negative values, missing periods, or apparent restatements — are flagged for user review.

---

```
id: FR-013
title: XBRL-First Extraction
subsection: S6.2
```
When XBRL data is available via the companyfacts API, it is used as the primary financial data source. The UI indicates which periods are XBRL-sourced versus HTML-parsed, giving users confidence in data fidelity.

---

```
id: FR-014
title: Annual / Quarterly Reconciliation
subsection: S6.2
discrepancy_threshold: 1%
conflict_resolution: annual_is_authoritative
```
Annual (10-K) figures are cross-referenced against the sum of the corresponding four quarterly (10-Q) figures. Discrepancies exceeding 1% are flagged. The annual figure is treated as authoritative where conflicts exist.

---

### S6.3 — Financial Health Dashboard

```
subsection_id: S6.3
screen: SCREEN-4
tabs_covered: [Income Statement, Balance Sheet, Cash Flow, Overview]
```

---

```
id: FR-020
title: Income Statement Panel
subsection: S6.3
metrics_displayed: [revenue, gross_profit, gross_margin_pct, operating_income, operating_margin_pct, net_income, net_margin_pct]
period_toggle: [quarterly, annual]
```
Displays quarterly and annual revenue as a combined bar/line chart. Supporting panels show gross profit and gross margin %, operating income and operating margin %, and net income and net margin %. All panels support a period toggle (quarterly / annual). YoY % change is displayed for every metric.

---

```
id: FR-021
title: Balance Sheet Panel
subsection: S6.3
metrics_displayed: [cash_and_equivalents, long_term_debt, net_debt, debt_to_equity, current_ratio, quick_ratio]
```
Displays trends for: cash and equivalents (plus short-term investments), long-term debt, net debt (debt minus cash), debt-to-equity ratio, current ratio, and quick ratio. Values reflect each filing period-end date.

---

```
id: FR-022
title: Cash Flow Panel
subsection: S6.3
metrics_displayed: [operating_cash_flow, capex, free_cash_flow, fcf_margin_pct, cash_conversion_ratio]
note: capex displayed as negative bars
```
Displays trends for operating cash flow, capital expenditures (negative bars), free cash flow (operating CF minus CapEx), and FCF margin (FCF as % of revenue). The cash conversion ratio (FCF / Net Income) is a secondary metric.

---

```
id: FR-023
title: Financial Health Score
subsection: S6.3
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
```
A composite score (0–100) is prominently displayed. Each component is scored individually and shown with a brief plain-language rationale. The score and each sub-score are stored for trend tracking across analysis runs.

---

```
id: FR-024
title: Interactive Charts
subsection: S6.3
```
All charts support: hover tooltips showing exact values and source filing period; clickable data points revealing the extracted source table from the original document; period range selector (all / last 8 quarters / last 3 years); and PNG download.

---

```
id: FR-025
title: Key Metrics Summary Card
subsection: S6.3
placement: persistent sticky header on dashboard
metrics: [revenue_ttm, revenue_yoy_growth_pct, gross_margin_pct_mrq, net_margin_pct_ttm, fcf_margin_pct_ttm, net_debt_to_ebitda, latest_filing_date]
```
A persistent summary card at the top of the dashboard shows the above metrics. Revenue uses TTM (trailing twelve months); Gross Margin uses the most recent quarter (MRQ); all other margin metrics use TTM.

---

### S6.4 — AI-Powered Analysis Engine

```
subsection_id: S6.4
pipeline_step: 5
ai_model: claude-sonnet-4-6
screen: SCREEN-4 (AI Insights tab)
```

---

```
id: FR-030
title: MD&A Tone Analysis
subsection: S6.4
tone_classification_values: [Optimistic, Cautiously Optimistic, Neutral, Cautious, Negative]
output_includes: [tone_score, period_over_period_shift, supporting_excerpts]
```
The AI model analyzes the MD&A section of each filing period and assigns a tone classification. Period-over-period tone shifts are surfaced as signals. Specific language excerpts from the filing that support each assessment are highlighted for the user.

---

```
id: FR-031
title: Risk Factor Year-over-Year Comparison
subsection: S6.4
classification_values: [New, Modified, Removed, Unchanged]
dashboard_highlight: top_5_new + top_5_modified
filing_type_scope: 10-K only (annual)
```
The AI compares Item 1A Risk Factors across consecutive 10-K filings and classifies each risk by change type. The top 5 New and top 5 Modified risks are surfaced as priority signals on the dashboard.

---

```
id: FR-032
title: Management Guidance Extraction
subsection: S6.4
output_schema:
  - field: metric
  - field: guided_range
  - field: filing_period
  - field: actual_result (populated in subsequent period)
  - field: guidance_accuracy_score
```
The AI scans MD&A and forward-looking statement sections of all filings to extract explicit numerical guidance (revenue ranges, margin targets, CapEx guidance). A guidance accuracy score is computed where prior guidance can be compared against subsequent actual results.

---

```
id: FR-033
title: Per-Filing Narrative Summary
subsection: S6.4
length: 200-400 words
label_requirement: All summaries labeled "AI-Generated Summary — Not Investment Advice"
coverage:
  - what drove performance vs. prior period
  - key operational milestones mentioned by management
  - management's assessment of market conditions
  - strategic pivots or headwinds called out
```
The AI generates a narrative summary for each 10-K and 10-Q. Summaries are per-filing and linked to the source filing accession number.

---

```
id: FR-034
title: Segment & Geographic Analysis
subsection: S6.4
conditional: applies only when segment/geographic data is disclosed in filing
```
Where segment or geographic breakdowns are disclosed, the AI extracts and structures them to display segment-level revenue trends and geographic revenue mix. Narrative commentary on segment performance from MD&A is associated with the relevant segment data.

---

```
id: FR-035
title: AI Output Transparency
subsection: S6.4
confidence_values: [High, Medium, Low]
```
Every AI-generated insight includes: (1) the source filing(s) it derives from, (2) the specific text passage informing the conclusion with a link to view source, and (3) a confidence indicator based on explicitness of the source material. Users can expand any insight to view the raw source text.

---

### S6.5 — Growth Forecasting Module

```
subsection_id: S6.5
screen: SCREEN-5
forecast_horizon: 4 quarters forward (next full fiscal year)
disclaimer_required: true
```

---

```
id: FR-040
title: Trend-Based Revenue Projection
subsection: S6.5
methods:
  - name: CAGR-based extrapolation
    input: last 3 years of annual data
  - name: Seasonality-adjusted quarterly model
    input: last 12 quarters
user_control: user selects which method to use as base case
```
Both projection methods are computed and displayed. The user selects which to use as the base scenario. The alternative method is shown as a secondary reference line.

---

```
id: FR-041
title: Scenario Modeling
subsection: S6.5
scenarios:
  - name: Bear
    description: Historical downside volatility applied to base trend
  - name: Base
    description: Trend projection (default)
  - name: Bull
    description: Upside using highest recent growth rate and optimistic management tone signals
display: confidence bands on forecast chart
user_control: toggle between scenarios; chart updates in place
```

---

```
id: FR-042
title: Management Guidance Overlay
subsection: S6.5
depends_on: FR-032
label: "Management Guidance" (distinct from model trend)
```
If management has provided explicit numerical guidance (extracted by FR-032), the guidance range is overlaid on the forecast chart as a distinct labeled band. Where the model's trend and management guidance diverge materially, the system flags the direction and magnitude of divergence.

---

```
id: FR-043
title: Margin & Profitability Forecast
subsection: S6.5
metrics: [gross_margin_pct, operating_margin_pct, net_margin_pct]
signal_threshold: consistent directional movement over 3+ consecutive quarters
```
Gross, operating, and net margin are projected forward using the same trend methodology as revenue. Sustained directional movement (margin compression or expansion) is explicitly called out as a signal.

---

```
id: FR-044
title: Leading Indicator Panel
subsection: S6.5
conditional: displayed only when data is present in filings
indicators: [RPO, deferred_revenue_balance, deferred_revenue_change, customer_count, NRR, order_backlog, rd_pct_of_revenue]
```
Leading indicators are extracted from filings and displayed as forward signals alongside the forecast chart.

---

```
id: FR-045
title: Forecast Disclaimer
subsection: S6.5
placement: permanent banner on all forecast views and PDF exports
disclaimer_text: >
  All projections are model-generated estimates based on historical SEC filings 
  and are not investment advice. Actual results may differ materially.
includes: link to methodology explanation
```

---

### S6.6 — Report Generation & Export

```
subsection_id: S6.6
screen: SCREEN-6
```

---

```
id: FR-050
title: PDF Research Report
subsection: S6.6
contents: [company_overview, key_metrics_card, financial_trend_charts, ai_analysis_summaries, risk_factor_highlights, forecast_charts, data_sources_appendix]
metadata_included: [generation_timestamp, platform_branding, page_numbers]
```

---

```
id: FR-051
title: CSV Data Export
subsection: S6.6
csv_columns: [metric_name, period_fiscal_quarter_or_year, value, unit, source_accession_number]
data_included: [income_statement, balance_sheet, cash_flow_statement]
granularity: [annual, quarterly]
```

---

```
id: FR-052
title: Analyst Notes
subsection: S6.6
max_length: 2000 characters
storage: session-local only (not persisted server-side)
placement_in_report: distinct labeled section in PDF
```

---

```
id: FR-053
title: Report Customization
subsection: S6.6
```
Users can toggle individual sections on/off in the PDF export. A structural preview is shown before download so users can verify included content before generating.

---

```
id: FR-054
title: Source Traceability
subsection: S6.6
```
Every data table and chart in the exported PDF includes a footnote citing the SEC accession number and filing date of the source document, enabling verification directly on SEC.gov.

---

### S6.7 — AI Integration Requirements

```
subsection_id: S6.7
pipeline_step: 5
provider: agnostic (shoud get from .env file)
model: agnostic (should get  from .env file)
api: agnostic (should get from .env file)
```

---

```
id: AI-001
title: Model Selection
subsection: S6.7
```
Any configurable model can be configured in .env file for all LLM tasks. Called via the  Messages API with structured JSON output requirements for each analysis type.

---

```
id: AI-002
title: Input Chunking
subsection: S6.7
strategy: sentence-boundary splitting
overlap: 10%
synthesis: second AI pass merges chunk results into single output
```
Filing sections exceeding the model's context window are chunked with overlap to prevent information loss at boundaries. A second synthesis pass produces a single coherent output from the chunks.

---

```
id: AI-003
title: Prompt Versioning
subsection: S6.7
storage: prompt version tag stored alongside every AI output
purpose: [reproducibility, regression_testing]
```
All prompts are version-controlled in the codebase as versioned prompt files. The prompt version is stored with each output to ensure outputs can be regenerated identically if needed.

---

```
id: AI-004
title: Output Caching
subsection: S6.7
cache_key: (CIK, accession_number, prompt_version)
cache_ttl: indefinite
invalidation_triggers: [prompt_version_change, user_initiated_rerun]
```

---

```
id: AI-005
title: Structured Output Enforcement
subsection: S6.7
format: JSON with defined schema per analysis type
validation: schema validation before storage
fallback: plain-text extraction with confidence = Low
```

---

## S7 — USER EXPERIENCE & INTERFACE REQUIREMENTS

```
section_id: S7
content_type: ux_specification
```

### S7.1 — Application Flow

```
type: sequential_user_flow
```

| Step | Screen ID  | User Action                          | System Response                                      |
|------|------------|--------------------------------------|------------------------------------------------------|
| 1    | SCREEN-1   | Enter ticker or company name          | Return typeahead suggestions (<200 ms)               |
| 2    | SCREEN-2   | Confirm company selection             | Display filing list, metadata, date-range selector   |
| 3    | SCREEN-2   | Click "Analyze Company"              | Begin async pipeline; return job_id                  |
| 4    | SCREEN-3   | Wait (< 3 min)                       | Step-by-step status updates via WebSocket            |
| 5    | SCREEN-4   | Explore financials and AI insights    | Interactive charts, Health Score, AI summaries       |
| 6    | SCREEN-5   | Select scenario; toggle guidance      | Forecast chart updates dynamically                   |
| 7    | SCREEN-6   | Configure sections and download       | Generate and serve PDF / CSV                         |

### S7.2 — Screen Specifications

---

```
screen_id: SCREEN-1
title: Landing & Search
```
- Full-width centered search input. Placeholder: `"Search by ticker or company name (e.g., AAPL, Microsoft)"`
- Typeahead dropdown: company name, ticker, exchange badge per result
- Last 5 recent searches displayed below (session-local storage)
- Brief platform description and example companies for first-time visitors

---

```
screen_id: SCREEN-2
title: Company Confirmation
```
- Company header: legal name, ticker, exchange, SIC sector code, CIK
- Filing list table: type (10-K / 10-Q), period end date, filed date, EDGAR accession number
- Date range selector (default: last 3 fiscal years)
- "Analyze Company" primary CTA; "Change Company" secondary action

---

```
screen_id: SCREEN-3
title: Loading / Processing State
pipeline_steps_displayed: [Fetching filings, Parsing documents, Extracting financials, Running AI analysis, Building forecast]
```
- Named step progress with animated progress bar and estimated time remaining
- Cancel button terminates the job and returns user to SCREEN-2

---

```
screen_id: SCREEN-4
title: Research Dashboard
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
```
- Section checklist: toggle each report section on/off with structural preview
- Analyst Notes textarea: 2,000-character limit with live character counter
- "Download PDF Report" and "Download CSV Data" as separate action buttons

---

## S8 — TECHNICAL ARCHITECTURE

```
section_id: S8
content_type: system_design
architecture_pattern: three-tier web application with decoupled async pipeline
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
    technology: PostgreSQL + S3 + Redis
external_integrations:
  - Anthropic Claude API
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
| AI Layer            | Configurable LLM                    | Long-document analysis; structured JSON extraction               |
| Primary Database    | PostgreSQL 16                      | Relational model for normalized financials and AI outputs              |
| Document Storage    | minio                             | Blob storage for raw HTML/PDFs with lifecycle TTL policies             |
| Cache               | Redis                              | EDGAR response cache, job status, WebSocket session state              |
| Frontend Hosting    | vite/docker on local           | Edge-optimized CDN delivery for SPA                                    |
| Backend Hosting     | docker on local                  | Containerized; scales horizontally for pipeline concurrency            |
| Monitoring          | simple logs            | Pipeline duration, EDGAR health, LLM latency, error rates             |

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
  cache:  Skip download if filing already in S3 cache

PIPELINE STEP 2: Document Download
  input:  Filing manifest
  action: Download HTML/XBRL/PDF documents
  output: Raw files stored in S3 with 24-hour TTL
  cache:  Check S3 before downloading

PIPELINE STEP 3: Financial Extraction
  input:  Raw documents from S3
  action: XBRL-first parse → HTML table fallback → normalize to canonical schema
  output: Structured financial time-series stored in PostgreSQL
  flags:  Unit anomalies, negative values, restatements flagged for user review

PIPELINE STEP 4: Text Section Extraction
  input:  Raw documents from S3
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
| `filings` table        | PostgreSQL    | Accession number, CIK, type, period, filed date, S3 path                |
| `financials` table     | PostgreSQL    | metric_name, value, unit, period, filing_id, extraction_method           |
| `text_sections` table  | PostgreSQL    | section_type, content, filing_id                                         |
| `ai_outputs` table     | PostgreSQL    | output_type, content_json, prompt_version, confidence, filing_id         |
| `forecast` table       | PostgreSQL    | metric, period, bear_value, base_value, bull_value, model_version        |
| `raw_documents`        | AWS S3        | Full filing HTML/PDF files keyed by accession number; 24-hr TTL          |
| `job_status`           | Redis         | job_id → { step, progress_pct, error, created_at }                       |

---

## S9 — NON-FUNCTIONAL REQUIREMENTS

```
section_id: S9
content_type: non_functional_requirements
```

| ID     | Category               | Requirement                                                                                                               |
|--------|------------------------|---------------------------------------------------------------------------------------------------------------------------|
| NFR-01 | Performance – Pipeline | End-to-end analysis completes in < 3 minutes for companies with ≤ 12 filings in scope                                   |
| NFR-02 | Performance – Dashboard| Dashboard renders initial data within 1.5 seconds of job-complete WebSocket notification                                 |
| NFR-03 | Performance – Search   | Autocomplete suggestions returned within 200 ms of keystroke                                                              |
| NFR-04 | Availability           | 99.5% monthly uptime, excluding planned maintenance and SEC EDGAR downtime                                                |
| NFR-05 | Scalability            | Support 100 concurrent analysis jobs; additional jobs queued with user-visible queue position estimate                    |
| NFR-06 | Data Accuracy          | Financial extraction accuracy ≥ 95% vs. source filing; validated quarterly against a benchmark set of 50 known companies |
| NFR-07 | Security – Secrets     |  API keys and infrastructure credentials stored in .env file       |
| NFR-08 | Security – Privacy     | No user PII stored. All processed data is publicly available SEC content                                                  |
| NFR-09 | EDGAR Compliance       | All EDGAR requests include a valid User-Agent header per SEC Fair Access Policy; rate-limited to ≤ 10 req/sec             |
| NFR-10 | Accessibility          | Frontend meets WCAG 2.1 Level AA; all charts have accessible text-based data table fallbacks                             |
| NFR-11 | Browser Support        | Fully functional on Chrome, Firefox, Safari, and Edge (latest 2 major versions each)                                     |
| NFR-12 | Legal / Disclaimer     | Investment disclaimer on all forecast views and PDF exports; AI-generated content clearly labeled throughout              |
| NFR-13 | Monitoring             | Pipeline failures and EDGAR API errors trigger alerts within 5 minutes; error rate dashboard maintained                   |

---

## S10 — OPEN QUESTIONS & FUTURE CONSIDERATIONS

```
section_id: S10
content_type: decision_log_and_roadmap
```

### S10.1 — Open Questions

```
type: table
rows_are: unresolved_decisions
status: open (requires owner resolution before engineering begins)
```

| ID | Question                                                                                                                             | Owner             | Priority |
|----|------------------------------------------------------------------------------------------------------------------------              |-------------------|----------|
| Q1 | Will v1.0 require user authentication, or is it anonymous and session-based with no persistent accounts? - A:anonymous               | Product           | High     |
| Q2 | Should analysis results be persisted server-side per user, or are they ephemeral (session-only)?A:persist in db                      | Product           | High     |
| Q3 | How should the platform handle companies with restatements or going-concern audit opinions?   A:ignore for now                       | Product / Legal   | High     |
| Q4 | What is the acceptable queue wait time when > 100 concurrent jobs are active? A: Max concurrency is 5                                | Engineering       | Medium   |
| Q5 | Should the Financial Health Score methodology be fully transparent (formula shown to user) or proprietary? A: transparent            | Product           | Medium   |
| Q6 | How should fiscal year calendar variations (non-December year-ends) be handled in cross-period comparisons?A: yes                    | Engineering       | Medium   |
| Q7 | Should the platform proactively cache S&P 500 filings to reduce first-request latency, or remain strictly on-demand? A:yes           | Engineering       | Low      |

### S10.2 — Future Roadmap (v2+)

```
type: backlog_list
version: v2+
items_are: candidate_features_not_in_v1
```

- Multi-company comparison: side-by-side financial benchmarking across 2–5 companies with shared time axes
- Sector & peer benchmarking: automatically surface comparable public companies by SIC code and display median peer metrics
- Earnings call transcript integration: combine filing data with earnings call Q&A for fuller management context
- 8-K event monitoring: surface material events (pre-announcements, executive changes, M&A) in near real time
- New filing alerts: email or push notification when a tracked company files a new 10-K or 10-Q
- International expansion: support for 20-F filers (foreign private issuers using US GAAP or IFRS)
- Analyst collaboration: shared workspaces, annotation of AI insights, comment threading
- Portfolio view: simultaneous tracking and aggregated health scoring across multiple companies

---

## S11 — APPENDIX: GLOSSARY

```
section_id: S11
content_type: term_definitions
```

| Term              | Definition                                                                                                                                                     |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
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

---

```
doc_id: SEC-FIP-SPEC-001
end_of_document: true
version: "1.0"
```
