---
name: ssi-fundamental-checkup
description: >-
  Perform fundamental analysis on Vietnamese listed companies via SSI MCP:
  1-page financial health checkups, income statements, balance sheets, cash
  flow & earnings quality reviews, P/E & P/B valuation history, dividend &
  capital history, and shareholder structure. Use when the user asks about a
  company's revenue, profit, ROE/ROA, P/E, P/B, debt, cash flow, dividends, or
  shareholders.
---

# SSI Fundamental Analysis & Checkup

Use this skill to retrieve, verify, and synthesize corporate financial statements, valuation ratios, dividends, and ownership data from SSI MCP without falling into Vietnamese reporting quirks.

## Before Interpreting Numbers

Read `references/financial-data-notes.md` (or consult the live MCP resource `ssi://fundamental/reference/financial-data-notes`) whenever parsing `fundamental_*` outputs—especially for **Banks, Insurance, and Brokerage** stocks, reporting periods `6`/`9`, or TTM quarterly ratios.

## Recommended Tool Workflow

### 1. One-Page Company Health Checkup
1. **Profile & ownership**: `marketdata_list_company_profile`, `fundamental_list_shareholder_structure` (note publication date), and `marketdata_list_share_holder_detail` (when major holder names are requested).
2. **Core ratios**: `fundamental_list_financial_ratios` (use `orderBy="YearReport"` to sort by year, then explicitly sort by `(year, length_report)` to locate the newest filing).
3. **Summary statements** (`range="1y"` for ~4 quarters or `"max_range"` for ~8 quarters):
   - `fundamental_list_income_summary`
   - `fundamental_list_balance_sheet_summary`
   - `fundamental_list_cash_flow_summary`
4. **Valuation & FA history**:
   - `fundamental_list_valuation_snapshot` (always filter by `symbol`)
   - `fundamental_list_valuation_history` (`range="6m"`, `"1y"`, or `"max_range"`)
   - `marketdata_list_fundamental_analysis_index` (`range="1y"` or `"max_range"`)
5. **Dividends & capital**: `fundamental_get_dividend_and_capital`.

### 2. When to Escalate to Full Statements
Switch from `fundamental_*` summary tools to full `marketdata_list_finance_*` tools (`marketdata_list_finance_income_statement`, `marketdata_list_finance_balance_sheet`, `marketdata_list_finance_cash_flow`, `marketdata_list_finance_indicator`) whenever:
- The ticker is a **Bank**, **Insurance company**, or **Securities brokerage** and sector-specific line items are needed (e.g., `total_operating_income` for banks, `net_revenue_from_insurance_business` for insurers).
- The user requests granular accounting lines (e.g., receivables breakdown, interest expense, short- vs. long-term borrowings, working capital items).

### 3. Earnings Quality Check
Compare Net Profit After Tax (`fundamental_list_income_summary`) against Operating Cash Flow (`fundamental_list_cash_flow_summary`) across the last 4–8 quarters and 2 annual periods:
- Compute `OCF / NPAT` cash conversion ratio per period.
- Check CapEx (`purchase_of_fixed_and_long_term_assets`, negative sign) and cash dividends paid (`dividends_paid`, negative sign) to evaluate self-funding capacity.

## Key Interpretation Rules

- **Period codes (`length_report`)**: `1`–`4` = Q1–Q4, `5` = Full Year, `6` = 6M YTD, `9` = 9M YTD (never treat `6` or `9` as standalone quarters; omit `lengthReport` to see `6`/`9` rows).
- **Prefer audited**: If both audited (`isAudit=1`) and unaudited (`isAudit=0`) exist for a period, use audited. Quarterly statements are typically unaudited and valid.
- **Units**: Multiply fractional ratios (`roe`, `roa`, `roic`, margins, `debt_to_asset`, `dividend_yield`) by 100 for `%`. Keep `pe`, `pb`, `debt_to_equity`, `current_ratio`, `quick_ratio` as `x`. Remember `debt_to_equity` = Total Liabilities / Equity.
- **Zero vs. missing**: For banks/insurers/brokerages, `0` on inapplicable lines is not a true zero—omit those lines rather than reporting `0 VND`.

## Output Format

Structure reports clearly with:
1. **Executive Snapshot** (Latest period, audit status, key valuation & profitability ratios)
2. **Profitability & Growth** (Revenue / Operating Income, NPAT, Margins, EPS)
3. **Balance Sheet & Leverage** (Assets, Equity, Cash, Debt, D/E, Current Ratio)
4. **Cash Flow & Earnings Quality** (OCF, ICF, FCF, OCF/NPAT)
5. **Valuation, Dividends & Ownership** (P/E & P/B trend, cash dividends, foreign ownership %)
6. **Informational Disclaimer** (Reference only; not investment advice).
