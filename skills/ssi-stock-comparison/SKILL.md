---
name: ssi-stock-comparison
description: >-
  Run side-by-side comparisons of two or more Vietnam stocks—or benchmark one
  ticker against its ICB industry peers—using live SSI MCP data covering
  valuation (P/E, P/B), profitability (ROE, ROA, margins), leverage, dividends,
  price performance, liquidity, and SSI100 FA/TA ratings. Use when the user
  asks to compare stocks, evaluate peers, or rank tickers side by side.
---

# SSI Stock & Peer Comparison

Use this skill to produce structured, apples-to-apples comparisons of Vietnamese stocks using live SSI MCP data.

## Step 1 — Gather Data Across Comparable Periods

For each target ticker (e.g., `VCB` vs `BID`, or `FPT` vs its ICB peers):

1. **Identify peers (if only 1 ticker was given)**: Call `fundamental_list_peers` (compact snapshot) or `marketdata_list_company_in_same_industry` (full list), plus `marketdata_list_icb_industry` for sector averages.
2. **Core financial ratios**: Call `fundamental_list_financial_ratios` for each ticker (`orderBy="YearReport"` to sort years, then manually sort by `(year, length_report)` to align the latest comparable period across tickers).
3. **Current valuation & price performance**:
   - Call `fundamental_list_valuation_snapshot` **per ticker** (`symbol=...`; do not rely on exchange or industry filters).
   - Call `technical_list_stock_performance` (e.g., `range="3m"`, `6m`, or `1y`) and `technical_list_price_range_stats` (`range="1m"`) for each ticker over the **exact same `range` and `toDate`**.
4. **SSI100 FA/TA overlay (optional when covered)**: Call `research_get_ssi100_stock_ratings` (or `research_list_ssi100_stocks` by `symbol` first to check SSI100 membership) and compare only scores from the **same scoring date**.
5. **Dividends & ownership (when relevant)**: Call `fundamental_get_dividend_and_capital` and `fundamental_list_shareholder_structure`.

## Step 2 — Normalize Units & Sector Differences

- Convert fractional ratios (`roe`, `roa`, `roic`, margins, `dividend_yield`, `debt_to_asset`) from decimals to percentages (`0.185` -> `18.5%`). Keep `pe`, `pb`, `debt_to_equity`, and `current_ratio` as multiples (`x`).
- Label the exact filing period (e.g., `Q3/2026 TTM`, `FY2025 Audited`) for every ticker; explicitly flag if one company has reported a newer quarter than another.
- If comparing across sectors (e.g., a bank vs. a non-financial firm), note that bank `debt_to_equity` reflects deposit leverage and bank summary `revenue`/`gross_profit` fields return `0` as not applicable.

## Step 3 — Present Side-by-Side Comparison

Organize the output into:

1. **Comparison Matrix**: One table with rows for Latest Price (VND), Period Return (%), Avg Liquidity, Market Cap, P/E, P/B, ROE (%), ROA (%), D/E (x), Cash Dividend History, Foreign Ownership (%), and SSI100 FA/TA Score (with scoring date).
2. **Relative Valuation & Growth Takeaways**: Neutral, data-backed bullet points highlighting where each ticker leads or lags (valuation premium/discount, profitability spread, price momentum, foreign ownership room).
3. **Caveats & Disclaimer**: Mention any reporting-period mismatch, sector accounting difference, and include the informational non-advice disclaimer.
