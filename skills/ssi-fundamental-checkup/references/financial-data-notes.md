# SSI MCP Financial Data Reading Notes

Reference distilled from `ssi://fundamental/reference/financial-data-notes` and SSI MCP documentation for accurately reading `fundamental_*` and `marketdata_list_finance_*` responses.

## 1. Filing Periods & Ordering

| Topic | Rule |
| --- | --- |
| `length_report` codes | `1`–`4` = Q1–Q4; `5` = Full Year (FY); `6` = 6-month YTD cumulative; `9` = 9-month YTD cumulative. Never treat `6` or `9` as a single quarter and never subtract them to derive quarterly numbers. Leave `lengthReport` blank to view `6` and `9` rows. |
| Selecting the latest period | Do **not** assume rows arrive sorted newest-first. Always sort explicitly by `(yearReport, lengthReport)`. For `fundamental_list_financial_ratios`, `orderBy="YearReport"` sorts years properly but still sort periods within each year. |
| Date filter semantics | For the three financial statements (`income`, `balance_sheet`, `cash_flow`), `range` and `to` filter by **filing publication date**, not fiscal period end date. |
| Audit status (`isAudit`) | `1` = audited, `0` = unaudited. If both appear for the same period, prefer audited (`isAudit=1`). Quarterly filings are normally unaudited and still valid. |

## 2. Missing Fields, Zeros & Sector-Specific Accounting

| Sector / Case | Behavior & Recommended Handling |
| --- | --- |
| `0` vs. missing field | A `0` value can mean "not applicable to this business model" or unpopulated source field, not a literal zero. An omitted field means no data, not `0`. |
| **Banks** | In summary tools, `revenue`, `gross_profit`, and `operating_profit` return `0` (use full `marketdata_list_finance_income_statement` and read `total_operating_income`). On the balance sheet, `cash_and_cash_equivalents` reflects only cash, gold, and gemstones; several short/long-term debt, receivable, and inventory lines are `0`. |
| **Insurance** | Summary `revenue`, `gross_profit`, and `operating_profit` return `0` (use full income statement for `net_revenue_from_insurance_business`). Some insurers may not have cash flow rows in the selected window. |
| **Brokerages (Securities)** | Summary income lines have real values, though `gross_profit` equals operating revenue minus operating expenses. Long-term borrowings, receivables, and inventory may be `0`. |
| **Quarterly EPS** | Quarterly EPS can appear as `0` even on published filings; prefer full-year (`lengthReport=5`) or ratio rows for EPS. |

## 3. Ratio Scales & Formulas

| Metric Group | Raw Representation | Display Rule |
| --- | --- | --- |
| `roe`, `roa`, `roic`, profit margins, `debt_to_asset`, `dividend_yield` | Decimal fraction (e.g., `0.134`) | Multiply by `100` -> `13.4%` |
| `pe`, `pb`, `debt_to_equity`, `current_ratio`, `quick_ratio` | Ratio / multiple | Display with `x` (e.g., `12.5x`) |
| `eps`, `book_value`, `market_cap` | Monetary amount | Display in **VND** |
| `debt_to_equity` definition | `Total Liabilities / Shareholders' Equity` | Includes all liabilities (not only interest-bearing debt) |
| Quarterly profitability ratios | Trailing 12 Months (**TTM**) | Quarterly `ROE`, `ROA`, and margin rows represent TTM figures |

## 4. Cash Flow & Valuation Caveats

- **Cash outflows are negative**: Items like `purchase_of_fixed_and_long_term_assets` (CapEx) and `dividends_paid` appear as negative numbers.
- **Ending cash reconciliation**: Ending cash includes FX translation differences, so `Ending Cash` may differ slightly from `Beginning Cash + Net Cash Flow`.
- **EPS variance**: Reported EPS can differ by ~8% from `Parent NPAT / Shares Outstanding` due to bonus/welfare fund deductions under Vietnamese accounting standards (VAS).
- **`fundamental_list_valuation_snapshot`**: Only `symbol` filtering works reliably (`industryCode` and `exchange` filters currently return empty, and only one filter is accepted per call). If one symbol returns multiple rows with differing values, display all rows and note which row is active is unspecified.
- **`fundamental_list_valuation_history`**: Ordered ascending by date and can be sparse. Rows with 2-decimal rounded P/E and P/B sharing identical dates likely reflect filing-period ratios—do not cite them as live current P/E.
- **`fundamental_list_shareholder_structure`**: Always report the accompanying publication date so the user knows the freshness of ownership percentages.
