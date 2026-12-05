# Bike Sales Analysis (Excel)

An Excel-based analysis of bike purchase patterns across customer demographics, income, commute distance, and region. The workbook includes the source data, supporting worksheets, pivot tables, and a dashboard.

## Project files

- [`data/Bike Sales Analysis.xlsx`](data/Bike%20Sales%20Analysis.xlsx) — the original Excel workbook.

## Workbook sheets

- `bike_buyers` — 1,026 customer records and 13 fields.
- `Dashboad` — the workbook's bike sales dashboard.
- `Pivot table` — pivot-table summaries.
- `Woking sheet` — supporting data, including an age-bracket field.

## Dataset fields

| Field | Description |
|---|---|
| ID | Record identifier |
| Marital Status | Marital-status category |
| Gender | Gender category |
| Income | Recorded income; units are not specified in the workbook |
| Children | Number of children |
| Education | Education category |
| Occupation | Occupation category |
| Home Owner | Home-ownership category |
| Cars | Number of cars |
| Commute Distance | Commute-distance category |
| Region | Customer region |
| Age | Customer age |
| Purchased Bike | Whether a bike was purchased (`Yes` or `No`) |

## Snapshot

Based on the `bike_buyers` sheet:

- 495 of 1,026 records are marked `Yes` for bike purchase (48.2%).
- North America has the most records (508), followed by Europe (316) and Pacific (202).
- Average recorded income is approximately 57,475 for bike purchasers and 55,028 for non-purchasers. The workbook does not specify the income currency or units; this is a descriptive comparison, not evidence of causation.

## Explore the analysis

Open the workbook in Microsoft Excel. Start with the dashboard, then use the pivot-table and supporting worksheets to explore how bike purchases vary across the available customer and commute categories.

## Data-sharing note

The workbook contains row-level demographic and income data. Confirm that you have permission to share it before redistributing or reusing this public repository.
