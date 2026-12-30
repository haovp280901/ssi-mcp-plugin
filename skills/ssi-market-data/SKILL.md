---
name: ssi-market-data
description: >-
  Query live and historical Vietnam market data through the SSI MCP server:
  intraday & daily stock quotes, foreign trading flow, VN-Index/VN30/HNX30 &
  global indices, top movers, price bands, ETF iNAV, covered warrants,
  corporate bonds, news, corporate actions, bank deposit rates, and FX rates.
  Use whenever the user asks for Vietnam stock prices, index movements, top
  gainers/losers, market events, ETFs, CW, bonds, or macro rates.
---

# SSI Market Data Lookup

Use this skill to select the right SSI MCP market-data or technical tool, pass valid date/range parameters, and present clean, source-grounded Vietnamese market data.

## Before Calling Tools

1. Check required inputs: ticker (`symbol`, e.g., `FPT`, `VCB`, `SSI`), exchange (`HOSE`, `HNX`, `UPCOM`), index code (`VNINDEX`, `VN30`, `HNX30`), or time window. Ask a focused follow-up if the request is ambiguous.
2. Consult `references/date-range-caps.md` (or read `ssi://marketdata/reference/date-range-caps`) to pick a valid `range` for the chosen tool and ensure `toDate` / `to` uses `DD/MM/YYYY` (`MM/YYYY` only for `marketdata_list_vn_index_performance`), stays within 730 days, and is never in the future.
3. For the full list of all 56 Phase 1 tools and their required/optional parameters, read `references/tool-catalog.md`.

## Fast Workflow Selection

| User Goal | Primary Tool(s) | Key Parameter Notes |
| --- | --- | --- |
| Latest intraday price / tick snapshot | `marketdata_list_intraday_stock_infor` | Use `latest=true` alone, OR `range` (`1d`, `1w`, `1m`) + optional `toDate` — never combine both. |
| Full intraday tape (raw prices + `sysToken` pagination) | `marketdata_list_stock_infor` | Required: `symbol`, `range` (`1d`, `1w`, `1m`). |
| Daily OHLCV & volume | `marketdata_list_stock_daily_data` | Required: `range` (`1d`, `3m`, `6m`, `1y`, `max_range`). Optional: `symbol`, `exchange`, `toDate`. |
| Detailed daily trading (matched, put-through, foreign flow) | `marketdata_list_daily_stock_infor` | Includes foreign buy/sell when available (no domestic investor split). |
| Daily % change & cumulative return | `technical_list_stock_performance` | Required: `symbol`, `range` (`1d`, `3m`, `6m`, `1y`, `max_range`). |
| High/low price range & avg liquidity | `technical_list_price_range_stats` or `marketdata_list_stock_statistic_by_range` | `range`: `1d` or `1m`. |
| Top gainers / losers / volume / value | `marketdata_list_top_stocks` | Required: `criteria` (6 exact enums in `references/date-range-caps.md`), `exchange`, `range` (`1d`..`1y`). |
| Ceiling / floor / reference price band today | `marketdata_list_market_master_data` | Returns full market daily bands; filter for target `symbol`. |
| Domestic indices (`VNINDEX`, `VN30`, `HNX30`) | `marketdata_list_index_daily_data`, `marketdata_list_vn_index_performance`, `marketdata_list_ratio_index` | `vn_index_performance` uses `MM/YYYY` up to `24` months. |
| International indices (`KOSPI`, `SET.BK`, etc.) | `marketdata_list_world_index` | `range`: `3m`, `6m`, `1y`, `max_range`. |
| ETF iNAV & mutual funds | `marketdata_list_etf_inav_index_latest`, `marketdata_list_etf_inav_chart`, `marketdata_get_fund_information` | Required: `etfSymbol` or `fundName`. |
| Covered warrants (CW) & CW prop trading | `marketdata_list_covered_warrant_information`, `marketdata_list_corporate_cw`, `marketdata_list_cw_proprietary_trading` | `covered_warrant_information` max `range=1m`. |
| Corporate bonds (listed & private) | `marketdata_list_corporate_bond_profile`, `marketdata_list_private_corporate_bond` | Required: `symbol`, `range`. |
| Company news & corporate actions | `marketdata_list_company_news`, `marketdata_get_company_news_detail`, `marketdata_list_corporate_actions`, `marketdata_list_share_issue` | News max `range=6m`; fetch full article via `newsId` + `language` (`VN` or `EN`). |
| Bank interest rates & FX rates | `marketdata_list_bank_interest_rate`, `marketdata_list_foreign_currency_converter` | `range`: `1w`..`max_range`. |

## Handling Edge Cases

- **Empty `range=1d`**: Weekends, holidays, or pre-open hours can return empty rows. Retry with the most recent trading day in `toDate` or expand to `1w` / `1m` / `3m`, and state the exact session date shown.
- **Longer than 730 days (or tool cap)**: Chain calls backward by setting `toDate` to the day before the earliest date already retrieved, staying within the 730-day hard lookback limit.
- **Price adjustments**: When preparing historical series for returns or backtesting, pair daily OHLCV with `marketdata_list_adjusted_rate` and `marketdata_list_corporate_actions`.

## Output Format

- Present prices in **VND**, volumes in shares, and trading values clearly scaled (e.g., billion VND / tỷ VND) with timestamps labeled **UTC+7**.
- End with a short disclaimer that figures are sourced from SSI MCP for reference only and live trading decisions should be verified on official exchange feeds or SSI iBoard.
