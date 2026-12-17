# Task 03: Management KPI Dashboard (Retail profitability, simulated)

A one-page Power BI dashboard for managers. It shows net sales, gross profit, margin % and return rate, with month, region and category filters. All figures are reconciled to the Task 02 analysis.

> All data is **synthetic practice data** supplied by the internship (Swynex). No credentials or personal information are used.

## What is in this folder

```
task03/
├── retail_dashboard.pbix          Power BI dashboard (the main deliverable)
├── README.md                      this file
├── dashboard-validation.xlsx      reconciliation of dashboard values to Task 02
├── validation-template.csv        validation tests T01-T06 (expected, observed, evidence)
├── data/
│   ├── clean_transactions.csv     cleaned input to the dashboard (483 rows, from Task 01)
│   ├── retail-sales-raw.csv       original raw data (525 rows, untouched)
│   └── data-dictionary.xlsx       column definitions supplied with the raw data
└── evidence/
    ├── dashboard_overview.png     all filters cleared
    ├── filter_north_2026-01.png   manually checked subset
    ├── edge_no_data.png           no-data state
    ├── edge_all_returned.png      group where every order is returned
    └── reset_filters.png          filters cleared again
```

## Inputs

| File | Rows | Use |
|---|---|---|
| `data/clean_transactions.csv` | 483 | The only table loaded into Power BI |
| `data/retail-sales-raw.csv` | 525 | Original source (shown for the workflow; not loaded) |
| `data/data-dictionary.xlsx` | - | Reference for column meanings |

Columns in the clean file: `order_id, date, region, category, quantity, unit_price, unit_cost, returned, revenue`.
Dates run from **2026-01-01 to 2026-05-30**. Regions: East, North, South, West. Categories: Accessories, Electronics, Home, Office.

## Workflow: original to output

1. **Task 01, clean:** raw CSV (525 rows) -> remove 25 exact duplicates -> quarantine 17 rows with an invalid date or missing unit price -> **483 clean rows** (525 = 25 + 17 + 483).
2. **Task 02, analyse:** clean CSV -> net sales, cost, gross profit, margin % and return rate by month, region and category (Excel workbook with findings).
3. **Task 03, dashboard:** the same clean CSV is loaded into Power BI, the KPIs are rebuilt as DAX measures, and the dashboard values are reconciled back to Task 02.

## KPI definitions (same as Task 02)

| KPI | Definition |
|---|---|
| Net sales | sum of quantity x unit_price on **non-returned** orders |
| Cost | sum of quantity x unit_cost on the same non-returned orders |
| Gross profit | net sales - cost |
| Margin % | gross profit / net sales (blank if net sales is 0) |
| Return rate | returned orders / all orders |

Percentages are always calculated from summed totals, never averaged.

**Units and currency:** amounts are in currency units; the currency is not specified in the source data. Dates use the format yyyy-MM-dd. On the dashboard, numbers follow the computer's regional setting (for example `6,99,180.00` is the same value as `699,180.00`).

## Dashboard contents

- Five cards: net sales, gross profit, margin %, return rate, date range (the date range changes with the filters).
- Slicers: month, region, category.
- Monthly net sales line chart, margin % by category, net sales by region.
- A text note under the cards states the units, currency convention and KPI definitions.
- When a selection has no orders, the date range card shows **"No data for this selection"**.

## Key results (no filters)

| Net sales | Gross profit | Margin % | Return rate | Date range |
|---|---|---|---|---|
| 699,180.00 | 244,662.88 | 34.99% | 8.07% | 2026-01-01 to 2026-05-30 |

## Setup (how to reproduce)

1. Install **Power BI Desktop** (free) and open `retail_dashboard.pbix`. The data is already loaded.
2. To rebuild from scratch: Get data -> **Text/CSV** -> `data/clean_transactions.csv` -> Load. Set `date` to Date, and `unit_price`, `unit_cost`, `revenue` to Decimal.
3. Add a calculated column and the measures below (Modeling -> New column / New measure).

```
Month = FORMAT(clean_transactions[date], "yyyy-MM")

Net Sales = CALCULATE(SUMX(clean_transactions, clean_transactions[quantity] * clean_transactions[unit_price]), clean_transactions[returned] = 0)
Cost = CALCULATE(SUMX(clean_transactions, clean_transactions[quantity] * clean_transactions[unit_cost]), clean_transactions[returned] = 0)
GrossProfit = [Net Sales] - [Cost]
Margin % = DIVIDE([GrossProfit], [Net Sales])
Transactions = COUNTROWS(clean_transactions)
Returned Orders = CALCULATE(COUNTROWS(clean_transactions), clean_transactions[returned] = 1)
Return Rate = DIVIDE([Returned Orders], [Transactions])
Date Range = IF(COUNTROWS(clean_transactions) = 0, "No data for this selection", FORMAT(MIN(clean_transactions[date]), "yyyy-MM-dd") & " to " & FORMAT(MAX(clean_transactions[date]), "yyyy-MM-dd"))
```

4. Build the cards, the three slicers (month, region, category) and the three charts as described above.

## Validation summary

Full detail is in `validation-template.csv` and `dashboard-validation.xlsx`.

| ID | Test | Result |
|---|---|---|
| T01 | Normal input: no filters equals Task 02 totals | PASS |
| T02 | Missing or empty input: selection with no orders shows "No data for this selection" | PASS |
| T03 | Constraint violation: group where every order is returned (margin blank, return rate 100%) | PASS |
| T04 | Manual subset: North + 2026-01 = net sales 20,150.00, return rate 10.00% (calculated by hand) | PASS |
| T05 | Reconciliation: 11 filters (All, 4 regions, 5 months, North + 2026-01) match Task 02, difference 0 | PASS |
| T06 | Reset filters returns the unfiltered values | PASS |

## Assumptions and decisions

- Returned orders (returned = 1) are excluded from net sales and cost but counted in the return rate.
- The input is the cleaned Task 01 file; the 42 removed rows (25 duplicates and 17 quarantined) are not in the dashboard.
- `Month` is derived from the order date as `yyyy-MM`.
- Margin % is blank, not 0, when net sales is 0, to avoid a misleading value.
- Test filters were chosen to cover every region and every month, plus one combined filter.

## Limitations

- The data is synthetic and covers only five months; May ends on 2026-05-30.
- The currency is not specified in the source data, so amounts are shown without a currency symbol.
- Slicers hide choices that would leave no rows (for example Office is hidden after 2026-05 and West are chosen), so the "No data" case was tested with filters applied directly on the date range card.
- Some month, region and category groups are small (one group has only two orders, both returned), so their margins are not reliable.
- The dashboard does not refresh automatically; if the clean CSV changes, use Refresh in Power BI.
- The return rate is by number of orders, not by value.