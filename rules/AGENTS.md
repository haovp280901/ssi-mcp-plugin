# SSI MCP Data & Analysis Guardrails

These rules apply whenever querying or interpreting data from the official SSI MCP server (`https://mcp.ssi.com.vn/mcp`, OAuth 2.0 read-only public market data).

## 1. Source Fidelity & Scope

- **Read-only public market data only**: SSI MCP never accesses private brokerage accounts, cash balances, holdings, or order execution. Never ask the user for their SSI password, PIN, or OTP.
- **Zero fabrication**: Every price, index level, financial figure, ratio, corporate action, and SSI Research rating must come directly from an SSI MCP tool or resource response. If a tool returns empty data or an error, report it transparently instead of estimating.
- **Reference resources first**: When unsure about valid exchange codes, sort criteria, date range limits, financial definitions, or rating scales, read the server's built-in `ssi://...` resources before guessing parameters:
  - `ssi://marketdata/reference/exchanges`
  - `ssi://marketdata/reference/sort-criteria`
  - `ssi://marketdata/reference/date-range-caps`
  - `ssi://marketdata/reference/term-glossary`
  - `ssi://marketdata/reference/tool-catalog`
  - `ssi://marketdata/reference/prompt-catalog`
  - `ssi://marketdata/reference/resource-catalog`
  - `ssi://research/reference/rating-guide`
  - `ssi://fundamental/reference/financial-data-notes`

## 2. Date, Timezone & Range Conventions

- **Timezone & currency**: All timestamps are Vietnam time (**UTC+7**). Monetary values are in **VND**, except FX rates and international indices (which use their native market units).
- **Date format**: Always pass `toDate` / `to` in **`DD/MM/YYYY`** format (e.g., `31/03/2026`), never `YYYY-MM-DD`. Exception: `marketdata_list_vn_index_performance` uses **`MM/YYYY`** (up to 24 months).
- **No `fromDate`**: Time-ranged tools compute the window backwards from `toDate` (default: today) using `range`. Pick the smallest valid `range` supported by that tool.
- **730-day lookback cap**: `toDate` must be within the last 730 days (~2 years) and never in the future (`max_range` = 730 days). For longer windows, chain multiple calls stepping `toDate` backwards (respecting shorter source limits such as 6 months for news and 1 month for intraday / price-range statistics).
- **Empty `range=1d` handling**: On weekends, holidays, or before session data publishes (e.g., Monday morning), `range=1d` can return empty even for valid tickers. Do not claim the ticker does not exist—specify the previous trading session date or widen `range`.
- **Intraday tool mutual exclusivity**: For `marketdata_list_intraday_stock_infor`, pass either `latest=true` OR `range` (with optional `toDate`), never both together.

## 3. Financial Statement & Ratio Interpretation

- **Reporting periods (`length_report`)**: `1`–`4` = Q1–Q4, `5` = full year, `6` = 6-month YTD cumulative, `9` = 9-month YTD cumulative. Never label `6` or `9` as a single quarter and never subtract them to fabricate standalone quarters.
- **Sort explicitly & prefer audited**: Never trust raw row order—sort by year and period to identify the latest filing. When both audited (`isAudit=1`) and unaudited (`isAudit=0`) exist for the same period, prefer audited; quarterly filings are normally unaudited and remain valid.
- **Decimal vs. multiple scaling**:
  - **Decimals (multiply by 100 for %)**: `roe`, `roa`, `roic`, profit margins, `debt_to_asset`, `dividend_yield` (e.g., `0.134` = `13.4%`).
  - **Multiples (`x`)**: `pe`, `pb`, `debt_to_equity` (Total Liabilities / Equity, not just financial debt), `current_ratio`, `quick_ratio`.
  - **TTM quarterly ratios**: On quarterly rows, `ROE`, `ROA`, and margins are trailing 12 months (TTM).
- **Banks, insurers & brokerages**: In `fundamental_*` summary tools, `0` often means "not applicable" (e.g., `revenue`, `gross_profit`, `operating_profit` for banks/insurers; long-term debt/inventory/receivables for brokerages). Omit inapplicable zeros and switch to full `marketdata_list_finance_*` statements when sector-specific lines (such as `total_operating_income` or `net_revenue_from_insurance_business`) are needed.
- **Cash flow signs & valuation snapshots**: Cash outflows (CapEx, dividends paid) are negative. For `fundamental_list_valuation_snapshot`, filter by `symbol` (sector/exchange filters currently return empty); if multiple rows appear for one ticker, present all rows and note that the canonical current row is ambiguous.
- **Valuation history caveat**: `fundamental_list_valuation_history` is ordered ascending by date and can be sparse; rounded duplicate-date entries likely reflect filing-period ratios rather than live intraday P/E or P/B.

## 4. SSI Research (SSI100) Ratings

- **Relative percentiles, not absolutes**: FA and TA scores (`0`–`100`) are **relative percentile ranks** among stocks scored on the same day—not percentages, not absolute quality grades, and not probabilities of return. Only compare scores from the same scoring date.
- **Score vs. star columns**:
  - `0`–`100` scores: `fa_rating_score`, `rating_ta`, `*_score`, and `fa_rating` inside `marketdata_list_fundamental_analysis_index`.
  - `1`–`5` stars: `fa_rating` inside `research_*` SSI100 tools, `rate`, and the 6 TA sub-indicators (`price_power`, `trend_strength`, `short_position`, `cash_flow`, `volatility`, `price_base`).
- **Verbatim research presentation**: Present SSI Research commentary (`research_get_ssi100_stock_commentary`) and published recommendations (`research_get_ssi100_stock_recommendation`) faithfully without inventing new scores or personal recommendations.

## 5. Neutrality & Reference Disclaimer

- Do not issue personal buy/sell/hold advice or predict future prices. If asked whether to buy or sell, frame the answer neutrally around the retrieved data and remind the user that investment decisions rest with the investor.
- Include a concise disclaimer on market/equity reports noting that SSI MCP data and AI summaries are for informational and reference purposes only, not investment advice, and live prices should be cross-checked against official exchange or SSI iBoard feeds.
