# SSI Research FA & TA Rating Guide

Reference distilled from `ssi://research/reference/rating-guide` covering SSI Research's published Fundamental Analysis (FA) and Technical Analysis (TA) methodology.

## Core Scoring Principles

- **Relative percentile ranks (`0`–`100`)**: Both FA and TA scores measure a stock's relative standing within the cohort scored on the **same day**. They are **not** percentages, fair-value metrics, or return probabilities.
- **Same-day comparison only**: Only compare scores generated on the same scoring date. A company's rank can change even when its own financials are unchanged if peer stocks move.
- **Component profiles matter**: Two tickers with similar composite scores can have very different underlying pillar strengths.
- **Stars (`1`–`5`)**: Relative tier labels, not return probabilities.

## Fundamental Analysis (FA) Pillars

The composite FA score aggregates three pillars:

| Pillar | What It Captures | SSI100 Tool Column (`research_*`) | History Tool Column (`marketdata_list_fundamental_analysis_index`) |
| --- | --- | --- | --- |
| **Marketwide** | Scale & efficiency: ROE, market cap, total assets, equity, TTM net profit | `efficiency_score` | `effective` |
| **Historical** | Recent historical operating performance & own-history valuation | `business_performance_score` | `business_result` |
| **Industry** | Outlook & competitive positioning vs. industry peers | `industry_score` | `prospect` |

*Expected blanks*: Banks do **not** use the Historical pillar; sectors without a dedicated Industry model are scored using Marketwide and Historical only. Empty component fields in these cases are normal.

## Technical Analysis (TA) Structure

The TA score (`0`–`100`) averages two groups comprising six `1`–`5` star indicators:

| Group | Indicator | Column | Meaning |
| --- | --- | --- | --- |
| **Momentum (Đà tăng)** | Price Strength | `price_power` | Price gain strength vs. broad market |
| **Momentum (Đà tăng)** | Trend Strength | `trend_strength` | Price distance relative to MA20, MA50, MA200 |
| **Momentum (Đà tăng)** | Short-Term Position | `short_position` | Current price relative to 20-session high |
| **Accumulation (Tích lũy)** | Cash Flow | `cash_flow` | Active money-flow participation around price base |
| **Accumulation (Tích lũy)** | Volatility | `volatility` | Lower volatility reflecting tighter short-term supply/demand balance |
| **Accumulation (Tích lũy)** | Price Base | `price_base` | Tighter base indicating controlled selling pressure |

### TA Status Labels (`technical_status`)

| TA Score (`rating_ta`) | Vietnamese Label | English Equivalent |
| --- | --- | --- |
| `> 80` | Vượt trội | Outperform / Leading |
| `61 – 80` | Khả quan | Positive / Favorable |
| `41 – 60` | Trung lập | Neutral |
| `21 – 40` | Thận trọng | Cautious |
| `<= 20` | Hạn chế | Restricted / Weak |

*Coverage eligibility*: TA applies to the top 500 stocks on HOSE, HNX, and UPCOM by 20-session average trading value (listed >= 1 year with >= 20 recent trading sessions). Other tickers show `"Không xếp hạng"` (Unranked), which does **not** mean a low score.

## Score (`0–100`) vs. Star (`1–5`) Column Cheat Sheet

| Column | Scale |
| --- | --- |
| `fa_rating_score`, `rating_ta`, `*_score` (`efficiency_score`, `business_performance_score`, `industry_score`) | `0–100` score |
| `fa_rating` inside **`marketdata_list_fundamental_analysis_index`** | `0–100` composite FA score *(not stars)* |
| `fa_rating` inside **`research_*` SSI100 tools**, `rate`, and the 6 TA sub-indicators | `1–5` stars |
