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

The Overview page has KPI cards across the top, with slicers for department (Human Resources, Research & Development, and Sales) and gender. Charts below compare attrition across:

- Education field (pie chart)
- Job role (bar chart)
- Age group (column chart)
- Business travel (bar chart)
- Years at company (line chart)

A table shows job satisfaction levels (1 to 4) for each job role, with totals.

A separate Overtime page compares attrition for employees who work overtime and those who don't.

## Key findings

- Sales has the highest department attrition, at 20.63%.
- Employees under 30 have the highest attrition by age group, at about 27.9%, compared with about 14.3% for ages 30 to 39 and about 10.9% for ages 40 and over.
- Sales Representatives have the highest attrition by job role, at about 39.8%.
- Employees who travel frequently leave at about 24.9%, compared with about 15.0% for those who travel rarely and about 8.0% for those who don't travel.
- Employees who work overtime leave at X%, compared with Y% for those who don't.

## Approach

1. **Data cleaning (Power Query):** Checked data types, removed columns with a single value, and created a Department lookup table.
2. **Data model:** Built a star schema with a one-to-many relationship between Department and employee records.
3. **Calculations (DAX):** Created measures for total employees, attrition count, attrition rate, and average age.
4. **Visualisation:** Designed an Overview page with interactive slicers and a separate Overtime page.

## Tools

Power BI Desktop, Power Query, DAX, star-schema data modelling

## Data

IBM HR Analytics Employee Attrition & Performance, available on Kaggle: [paste the dataset link here]

## Screenshots

![KPI cards](kpi.png)

![Overview dashboard](DashBoard.png)

## How to open

1. Install Power BI Desktop (free from the Microsoft Store).
2. Download the dataset from Kaggle.
3. Open `Projects_HR.pbix` and click **Refresh** if the data doesn't load.
