# SSI MCP Phase 1 Tool Catalog (56 Tools)

Official SSI MCP (`https://mcp.ssi.com.vn/mcp`) exposes 56 read-only tools across 4 prefixes: 40 `marketdata_*`, 9 `fundamental_*`, 5 `research_*`, and 2 `technical_*`.

## 1. Stocks, Prices & Trading (11 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_stock_infor` | Full intraday trading tape with continuous `sysToken` pagination and unadjusted raw prices | `symbol`, `range` | `toDate`, `sysToken` |
| `marketdata_list_intraday_stock_infor` | Intraday stock trading (`range` + `toDate`, OR `latest=true` — never both) | `symbol` | `range`, `toDate`, `latest` |
| `technical_list_stock_performance` | Daily price change, 1-day % change, and cumulative % change | `symbol`, `range` | `toDate` |
| `marketdata_list_stock_statistic_by_range` | High/low price, average matched volume, average matched value over range | `symbol`, `range` | `toDate` |
| `marketdata_list_stock_daily_data` | Compact daily stock OHLCV data | `range` | `symbol`, `toDate`, `exchange`, `pageSize`, `pageIndex` |
| `marketdata_list_daily_stock_infor` | Full daily stock data (prices, matched vs. put-through, foreign flow when available) | `range` | `symbol`, `toDate`, `exchange`, `pageSize`, `pageIndex` |
| `fundamental_list_valuation_snapshot` | Snapshot of P/E, P/B, ROE, ROA, and price change (query by `symbol`; exchange/industry filters currently return empty) | — (at least one filter) | `symbol`, `industryCode`, `exchange`, `language`, `pageIndex`, `pageSize` |
| `marketdata_list_top_stocks` | Top stocks by gain/loss value, gain/loss %, volume, or trading value | `criteria`, `exchange`, `range` | `toDate`, `limit` |
| `marketdata_list_symbols_by_exchange` | List of securities listed on an exchange | `exchange` | `stockType` |
| `marketdata_list_market_master_data` | Daily price bands (ceiling, floor, reference) across the market | — | — |
| `marketdata_list_adjusted_rate` | Price adjustment factors from corporate actions | `range` | `toDate` |

## 2. Market Indices (4 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_index_daily_data` | Daily domestic index data (`VNINDEX`, `VN30`, `HNX30`, etc.) | `indexCode`, `range` | `to`, `includeToday` |
| `marketdata_list_vn_index_performance` | Monthly VN-Index % change (MoM and YoY; `toDate` in `MM/YYYY`) | `range` | `toDate` |
| `marketdata_list_world_index` | Daily international market indices (`KOSPI`, `SET.BK`, etc.) | `range` | `worldIndexCode`, `toDate`, `pageIndex`, `pageSize` |
| `marketdata_list_ratio_index` | Financial valuation ratios by index basket (`VNINDEX`, `VNSML`, etc.) | `range` | `id`, `toDate`, `pageNumber`, `pageSize`, `indexName`, `dateType`, `order`, `orderBy` |

## 3. Bonds & Covered Warrants (5 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_corporate_bond_profile` | Corporate bond profile by code | `symbol`, `range` | `toDate` |
| `marketdata_list_private_corporate_bond` | Private placement corporate bond info & trades | `symbol`, `range` | `toDate` |
| `marketdata_list_covered_warrant_information` | Detailed info for one covered warrant (CW) | `symbol`, `range` | `toDate` |
| `marketdata_list_corporate_cw` | Catalog of issued covered warrants | `range` | `toDate`, `pageIndex`, `pageSize`, `dateType` |
| `marketdata_list_cw_proprietary_trading` | Proprietary trading data for covered warrants | `range` | `symbol`, `toDate`, `pageIndex`, `pageSize` |

## 4. ETFs & Mutual Funds (3 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_etf_inav_index_latest` | Latest ETF Indicative NAV (iNAV) | `etfSymbol` | — |
| `marketdata_list_etf_inav_chart` | ETF iNAV time-series chart data | `etfSymbol`, `range` | `toDate` |
| `marketdata_get_fund_information` | Mutual fund profile by fund name | `fundName` | — |

## 5. Company Profile, Leadership & Shareholders (6 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_company_profile` | Listed company profile | `symbol` | `language`, `updateDate` |
| `marketdata_list_company_leaderships` | Board & executive leadership list | `symbol` | `language`, `order`, `orderBy`, `pageSize`, `pageIndex` |
| `fundamental_list_shareholder_structure` | Aggregated ownership split (foreign, state, other) with publication date | `symbol` | — |
| `marketdata_list_share_holder_detail` | Detailed list of major shareholders | `symbol` | `language`, `order`, `orderBy`, `type`, `pageSize`, `pageIndex` |
| `fundamental_get_dividend_and_capital` | Annual history of total assets, equity, and cash dividends | `symbol` | — |
| `marketdata_list_sub_companies` | Subsidiaries and associates of a parent company | `symbol` | `language`, `pageIndex`, `pageSize` |

## 6. Full Corporate Financials & Ratios (7 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_finance_balance_sheet` | Full Balance Sheet by filing period | `symbol`, `range` | `yearReport`, `lengthReport`, `to`, `isAudit`, `pageSize`, `pageNumber` |
| `marketdata_list_finance_income_statement` | Full Income Statement by filing period | `symbol`, `range` | `yearReport`, `lengthReport`, `to`, `isAudit`, `pageSize`, `pageNumber` |
| `marketdata_list_finance_cash_flow` | Full Cash Flow Statement by filing period | `symbol`, `range` | `yearReport`, `lengthReport`, `to`, `isAudit`, `pageSize`, `pageNumber` |
| `marketdata_list_finance_indicator` | Full financial ratios (P/E, P/B, ROE, ROA, EPS, etc.) | `symbol` | `yearReport`, `lengthReport`, `pageSize`, `pageIndex`, `orderBy`, `order` |
| `marketdata_list_corp_finance_finance_indicator` | Quick financial summary (net profit, P/E, P/B) for one or more symbols | `symbols` | — |
| `fundamental_list_valuation_history` | Historical P/E and P/B series (ordered ascending by date) | `symbol`, `range` | `toDate`, `pageSize`, `pageIndex` |
| `marketdata_list_fundamental_analysis_index` | Fundamental Analysis (FA) composite & pillar score history | `symbol`, `range` | `toDate` |

## 7. News & Corporate Actions (4 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_company_news` | Company & market news headlines (max 6 months) | `range` | `isWorldNews`, `symbol`, `to`, `orderBy`, `order`, `language`, `searchText`, `newsType`, `pageSize`, `pageIndex` |
| `marketdata_get_company_news_detail` | Full text of one news article by `newsId` | `newsId`, `language` | — |
| `marketdata_list_corporate_actions` | Corporate actions (dividends, AGM, insider trades, etc.) | `range` | `eventCode`, `symbol`, `toDate`, `pageIndex`, `pageSize`, `orderBy`, `order`, `dateType`, `exchange`, `language` |
| `marketdata_list_share_issue` | Market-wide dividend, bonus share, and rights issue schedule | `range` | `toDate`, `dateType` |

## 8. Sectors & Industry Classification (3 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_icb_industry` | Average financial ratios by ICB sector (P/E, P/B, ROE, ROA, price change) | — | `icbCode`, `icbLevel`, `exchange`, `pageIndex`, `pageSize` |
| `marketdata_list_sectors_data` | ICB sector hierarchy with constituent companies | `level` | `icbCode`, `language`, `pageSize`, `pageIndex` |
| `marketdata_list_company_in_same_industry` | Full peer list in the same ICB industry | `symbol` | `pageSize`, `pageIndex`, `language`, `similarLevel` |

## 9. Macro, Interest Rates & FX (2 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `marketdata_list_bank_interest_rate` | Bank deposit interest rates by bank name | `bankName`, `range` | `toDate` |
| `marketdata_list_foreign_currency_converter` | Foreign exchange rates by bank/currency | `range` | `bank`, `toDate` |

## 10. SSI Research — SSI100 Universe (5 tools)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `research_list_ssi100_stocks` | List SSI100 stocks in a sector with summary scores, or check membership by `symbol` | — | `industry`, `symbol` |
| `research_get_ssi100_industry_assessment` | SSI Research sector outlook (by `industry` or by a stock's `symbol`) | — | `industry`, `symbol` |
| `research_get_ssi100_stock_ratings` | Full SSI Research FA & TA scores and star ratings for one SSI100 ticker | `symbol` | — |
| `research_get_ssi100_stock_commentary` | Official SSI Research written commentary for one SSI100 ticker | `symbol` | — |
| `research_get_ssi100_stock_recommendation` | Official SSI Research published recommendation verbatim for one SSI100 ticker | `symbol` | — |

## 11. Compact Fundamental Analysis (5 additional tools; 9 `fundamental_*` total)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `fundamental_list_income_summary` | Compact quarterly/annual income statement (revenue, gross profit, PBT/NPAT, EPS) | `symbol`, `range` | `to`, `yearReport`, `lengthReport`, `isAudit`, `pageSize`, `pageNumber` |
| `fundamental_list_balance_sheet_summary` | Compact balance sheet (total assets, liabilities, equity, cash, debt) | `symbol`, `range` | `to`, `yearReport`, `lengthReport`, `isAudit`, `pageSize`, `pageNumber` |
| `fundamental_list_cash_flow_summary` | Compact cash flow (operating, investing, financing, ending cash) | `symbol`, `range` | `to`, `yearReport`, `lengthReport`, `isAudit`, `pageSize`, `pageNumber` |
| `fundamental_list_financial_ratios` | Core financial ratios by period (P/E, P/B, EPS, ROE, ROA, margins, D/E, current ratio, `book_value`) | `symbol` | `yearReport`, `lengthReport`, `orderBy`, `order`, `pageSize`, `pageIndex` |
| `fundamental_list_peers` | Compact ICB peer snapshot (latest price, % change, matched volume) | `symbol` | `similarLevel`, `pageSize`, `pageIndex` |

*(The other 4 `fundamental_*` tools are listed in Sections 1, 5, and 6: `fundamental_list_valuation_snapshot`, `fundamental_list_shareholder_structure`, `fundamental_get_dividend_and_capital`, and `fundamental_list_valuation_history`.)*

## 12. Compact Technical Analysis (1 additional tool; 2 `technical_*` total)

| Tool | Purpose | Required | Optional |
| --- | --- | --- | --- |
| `technical_list_price_range_stats` | Aggregated high/low price, average matched volume, and average trading value over range | `symbol`, `range` | `toDate` |

*(The second `technical_*` tool is `technical_list_stock_performance` in Section 1.)*
