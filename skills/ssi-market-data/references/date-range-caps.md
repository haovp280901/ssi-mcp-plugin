# SSI MCP Date-Range Caps, Enums & Resources

## General Parameter Rules

- **Exchanges (`exchange`)**: `HOSE`, `HNX`, `UPCOM`
- **Content language (`language`)**: `VN` or `EN`
- **Sort direction (`order`)**: `ASC` or `DESC` (leave `orderBy` unset when unsure rather than guessing column names)
- **Top movers ranking (`criteria` for `marketdata_list_top_stocks`)**:
  - `topIncreaseByValue` — top gainers by absolute value
  - `topDecreaseByValue` — top decliners by absolute value
  - `topIncreaseByPercent` — top gainers by %
  - `topDecreaseByPercent` — top decliners by %
  - `topByVolume` — top by trading volume
  - `topbytradingamount` — top by trading value *(note exact lowercase spelling)*
- **Date format**: `DD/MM/YYYY` (e.g., `31/03/2026`). Never pass `YYYY-MM-DD`.
  - Exception: `marketdata_list_vn_index_performance` uses `MM/YYYY` (up to 24 months).
- **Hard lookback cap**: `toDate` / `to` must be within the last **730 days** (~2 years) and cannot be in the future.
- **No `fromDate`**: Every ranged tool computes `from = toDate - range`. Example: "Q1 2026" -> `toDate="31/03/2026"`, `range="3m"`.

## Valid `range` Matrix (All 32 Time-Ranged Tools)

| Tool | Date Field | Format | Valid `range` Values |
| --- | --- | --- | --- |
| `marketdata_list_bank_interest_rate` | `toDate` | `DD/MM/YYYY` | `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_corporate_bond_profile` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_private_corporate_bond` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_covered_warrant_information` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m` |
| `marketdata_list_etf_inav_chart` | `toDate` | `DD/MM/YYYY` | `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_foreign_currency_converter` | `toDate` | `DD/MM/YYYY` | `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_fundamental_analysis_index` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_index_daily_data` | `to` | `DD/MM/YYYY` | `1d`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_intraday_stock_infor` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m` (or `latest=true` alone) |
| `marketdata_list_stock_infor` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m` |
| `technical_list_stock_performance` | `toDate` | `DD/MM/YYYY` | `1d`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_stock_statistic_by_range` | `toDate` | `DD/MM/YYYY` | `1d`, `1m` |
| `technical_list_price_range_stats` | `toDate` | `DD/MM/YYYY` | `1d`, `1m` |
| `marketdata_list_vn_index_performance` | `toDate` | `MM/YYYY` | `3m`, `6m`, `1y`, `max_range` (24 months) |
| `marketdata_list_adjusted_rate` | `toDate` | `DD/MM/YYYY` | `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_company_news` | `to` | `DD/MM/YYYY` | `1m`, `3m`, `6m` |
| `marketdata_list_corporate_actions` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_share_issue` | `toDate` | `DD/MM/YYYY` | `1w`, `1m`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_corporate_cw` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_cw_proprietary_trading` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_daily_stock_infor` | `toDate` | `DD/MM/YYYY` | `1d`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_stock_daily_data` | `toDate` | `DD/MM/YYYY` | `1d`, `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_top_stocks` | `toDate` | `DD/MM/YYYY` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y` |
| `marketdata_list_world_index` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_ratio_index` | `toDate` | `DD/MM/YYYY` | `3m`, `6m`, `1y`, `max_range` |
| `marketdata_list_finance_balance_sheet` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `marketdata_list_finance_cash_flow` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `marketdata_list_finance_income_statement` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `fundamental_list_balance_sheet_summary` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `fundamental_list_cash_flow_summary` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `fundamental_list_income_summary` | `to` | `DD/MM/YYYY` | `1y`, `max_range` |
| `fundamental_list_valuation_history` | `toDate` | `DD/MM/YYYY` | `6m`, `1y`, `max_range` |

*Range lengths: `1d`=1d, `1w`=7d, `1m`=30d, `3m`=90d, `6m`=180d, `1y`=365d, `max_range`=730d (24 months for `vn_index_performance`).*

## Built-In SSI MCP Reference Resources (9 URIs)

| Resource URI | Purpose |
| --- | --- |
| `ssi://marketdata/reference/exchanges` | Valid exchange codes (`HOSE`, `HNX`, `UPCOM`) |
| `ssi://marketdata/reference/sort-criteria` | Valid `order` and `criteria` enum values |
| `ssi://marketdata/reference/date-range-caps` | Live authoritative `range` & `toDate` limits |
| `ssi://marketdata/reference/term-glossary` | Standardized neutral definitions for 21 financial terms |
| `ssi://marketdata/reference/tool-catalog` | Live catalog of all available tools |
| `ssi://marketdata/reference/prompt-catalog` | Live catalog of all 64 ready-made prompts |
| `ssi://marketdata/reference/resource-catalog` | Live catalog of all 9 reference resources |
| `ssi://research/reference/rating-guide` | Official SSI Research FA/TA scoring & column semantics |
| `ssi://fundamental/reference/financial-data-notes` | Financial reporting quirks, TTM rules & sector zero-fields |
