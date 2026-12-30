---
name: ssi-research-ssi100
description: >-
  Retrieve and interpret official SSI Research coverage for the SSI100 stock
  universe: FA & TA percentile ratings, component scores, verbatim analyst
  commentary, published recommendations, sector outlooks, peer rankings, and
  FA-vs-TA divergence screens. Use when the user asks what SSI Research thinks
  about a stock or sector, asks for FA/TA scores, or wants SSI100 rankings.
---

# SSI Research & SSI100 Coverage

Use this skill to access official SSI Research ratings, sector views, commentary, and published recommendations for stocks in the SSI100 universe, while strictly honoring SSI Research's scoring methodology.

## Before Interpreting Any Score

Read `references/rating-guide.md` (or consult the live MCP resource `ssi://research/reference/rating-guide`) so you never confuse `0–100` relative percentile scores with percentages, probabilities, or `1–5` star ratings.

## Core SSI Research Tools (`research_*`)

| Tool | Purpose | Parameters |
| --- | --- | --- |
| `research_list_ssi100_stocks` | List SSI100 stocks in a sector with summary scores, or check whether a ticker belongs to SSI100 | `industry` and/or `symbol` |
| `research_get_ssi100_industry_assessment` | Official SSI Research outlook for a sector (pass `industry`, or pass `symbol` to look up its sector) | `industry` and/or `symbol` |
| `research_get_ssi100_stock_ratings` | Complete FA & TA ratings and sub-scores for an SSI100 ticker | `symbol` (required) |
| `research_get_ssi100_stock_commentary` | Official SSI Research written commentary on an SSI100 ticker | `symbol` (required) |
| `research_get_ssi100_stock_recommendation` | Official published SSI Research recommendation verbatim | `symbol` (required) |

## Common Workflows

1. **Single-Stock SSI100 Deep Dive**:
   - First check membership via `research_list_ssi100_stocks(symbol=...)` (if not in SSI100, inform the user clearly and offer `marketdata_list_fundamental_analysis_index` + `fundamental_*` checkup instead).
   - Call `research_get_ssi100_stock_ratings`, `research_get_ssi100_stock_commentary`, and `research_get_ssi100_stock_recommendation`.
   - Optionally combine with `marketdata_list_fundamental_analysis_index` (`range="6m"` or `"1y"`) to show how the FA composite and pillars evolved over time, plus `marketdata_list_intraday_stock_infor(latest=true)` for current price context.
2. **Sector View & Peer Ranking**:
   - Call `research_get_ssi100_industry_assessment` and `research_list_ssi100_stocks` for the sector.
   - Rank constituents by FA (`fa_rating_score`) or TA (`rating_ta`) from the **same scoring date**.
3. **FA vs. TA Divergence Screen**:
   - Pull all SSI100 tickers in a sector via `research_list_ssi100_stocks`.
   - Highlight names where FA score and TA score diverge sharply (e.g., high FA relative rank with weak TA momentum/accumulation, or vice versa) without projecting future price moves.

## Strict Presentation Rules

- **Explain relative ranking clearly**: Always note that FA and TA scores (`0–100`) are **relative percentile ranks** among stocks scored on the same day—a low score does not automatically mean an insolvent business, and a high score does not guarantee price appreciation.
- **Quote commentary & recommendations faithfully**: Present SSI Research's commentary and published recommendations verbatim or clearly attributed to SSI Research; never synthesize your own buy/sell call or alter SSI's rating.
- **Watch column types**: Keep `0–100` score fields separate from `1–5` star fields (see `references/rating-guide.md`). Note that missing `Historical` scores for Banks or missing `Industry` scores for sectors without an industry model are expected, not errors.
- **TA eligibility**: TA ratings apply only to the top 500 liquid stocks across HOSE, HNX, and UPCOM (listed >= 1 year with >= 20 active sessions); `"Không xếp hạng"` (Unranked) is an eligibility status, not a low score.
