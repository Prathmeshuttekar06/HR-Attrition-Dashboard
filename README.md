# HR Attrition Analytics Dashboard

An interactive Power BI dashboard that analyses employee attrition for 1,470 employees, using the IBM HR Analytics dataset from Kaggle. It shows which groups leave most often, so HR teams can see where retention is weakest.

## Key metrics

| Metric | Value |
|---|---|
| Total employees | 1,470 |
| Employees who left | 237 |
| Attrition rate | 16.1% |
| Average monthly income | 6,503 |
| Average age | 36.92 |

## Dashboard overview

The dashboard has KPI cards at the top, with slicers for department and gender. Charts compare attrition across:

- Education field (donut chart)
- Job role (bar chart)
- Age group (column chart)
- Business travel (bar chart)
- Years at company (line chart)

A table shows job satisfaction levels (1 to 4) for each job role.

## Key findings

- Employees under 30 have the highest attrition, at about 27.9%, compared with about 14.3% for ages 30 to 39 and 10.9% for ages 40 and over.
- Sales Representatives have the highest attrition by job role, at about 39.8%.
- Employees who travel frequently leave at about 24.9%, compared with about 15.0% for those who travel rarely and 8.0% for those who don't travel.
- [Add your overtime finding here, e.g. employees who work overtime leave at X%, compared with Y% for those who don't.]

## Approach

1. **Data cleaning (Power Query):** Checked data types, removed columns with a single value, and created a Department lookup table.
2. **Data model:** Built a star schema with a one-to-many relationship between Department and employee records.
3. **Calculations (DAX):** Created measures for total employees, attrition count, attrition rate, and average age.
4. **Visualisation:** Designed a single-page overview with interactive slicers, plus separate pages for overtime and job role.

## Tools

Power BI Desktop, Power Query, DAX, star-schema data modelling

## Data

IBM HR Analytics Employee Attrition & Performance, available on Kaggle: [paste the dataset link here]

## Screenshots

![KPI cards](screenshots/kpi.png)

![Overview dashboard](screenshots/overview.png)

## How to open

1. Install Power BI Desktop (free from the Microsoft Store).
2. Download the dataset from Kaggle.
3. Open `Projects_HR.pbix` and click **Refresh** if the data doesn't load.
