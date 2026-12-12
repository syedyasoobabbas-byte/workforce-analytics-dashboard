
# Workforce Analytics Dashboard: HR Insights with Excel

A data cleaning and analytics project on a 260-record staff dataset. I cleaned the raw data, answered business questions about pay, employment mix, locations and hiring using Excel formulas, and presented the results in an Excel dashboard and an interactive web dashboard.

![Excel dashboard](screenshots/excel-dashboard.png)

**Live web dashboard:** https://syedyasoobabbas-byte.github.io/workforce-analytics-dashboard/

## What is in this repository

| File | What it is |
|---|---|
| `Workforce-Analytics-Dashboard.xlsx` | Main deliverable. Sheets: Dashboard, Analysis, Data, Cleaning log, About |
| `index.html` | Interactive web dashboard (filters by department, location, employee type and work type) |
| `data/Staff_Querry_raw.xlsx` | Original dataset as downloaded (260 rows) |
| `data/staff_cleaned.csv` | Cleaned dataset used for the analysis (239 rows) |
| `screenshots/` | Images of both dashboards |

## Dataset

- 239 employee records after cleaning (260 in the raw file)
- 12 departments, 7 work locations (including Remote)
- Columns: Emp ID, name, gender, department, salary, start date, pay grade, FTE, employee type, work type, work location, total years
- Start dates run from 2018 to 2021
- Source: public HR sample dataset, downloaded online. Salary currency is not stated in the source.

## Data cleaning

Every check is also recorded, with live counts, on the **Cleaning log** sheet of the workbook.

| Check | Records | Action |
|---|---|---|
| Exact duplicate rows | 21 | Removed (260 to 239 rows) |
| Rows sharing an Emp ID with another row | 20 (10 pairs) | Kept and flagged. Each pair has identical pay, start date and location but different names, so these may be data-entry duplicates |
| Gender recorded as `NA` | 7 | Kept as its own group |
| Pay Grade `50 - 100K` where salary is under 50,000 | 54 | Kept the original column, added a Salary Band column calculated from Salary |
| Start Date format | all | Stored as real Excel dates, formatted dd-mmm-yyyy |

## Analysis

The Analysis sheet holds nine formula-driven tables:

1. Department summary (headcount, total and average salary, permanent headcount, salary above 100K, FTE-adjusted headcount)
2. Employment type
3. Work type
4. Gender
5. Work location
6. Hires by start year
7. Salary distribution (editable band limits)
8. Tenure
9. Top 10 salaries

All numbers are live formulas, so changing the data or the high-earner threshold (`Analysis!K4`) updates everything.

## Key findings

- **Training** has the highest average salary (83,931) and **Marketing** the lowest (64,441).
- **Engineering** and **Product Management** are the largest departments (26 employees each). Engineering has the most employees above 100K (9).
- **Research and Development** has nobody above 100K.
- 66% of staff are permanent, and 22% work part time.
- **Remote** is the most common work location (60 people, 25% of staff), followed by Hyderabad (43) and Chennai (39).
- 43 employees (18%) earn above 100K.

## Skills and tools

- **Excel:** `COUNTIF`, `COUNTIFS`, `SUMIF`, `AVERAGEIF`, `SUMPRODUCT`, `INDEX`/`MATCH`, `RANK`, `YEAR`, `IF`, `TEXT`, Excel Tables, native charts
- **Data cleaning:** duplicate detection, label validation, derived columns, documented cleaning log
- **Dashboard design:** KPI cards, formula-driven findings, six charts
- **Web dashboard:** HTML, CSS and JavaScript (no frameworks), filter-driven views

## How to use

1. Open `Workforce-Analytics-Dashboard.xlsx` in Excel and start on the **Dashboard** sheet.
2. Change the high-earner threshold in `Analysis!K4` or the salary band limits in table 7 and watch the dashboard update.
3. Open `index.html` in any browser for the interactive version, or use the live link above.

## Possible next steps

- Add a PivotTable with slicers on the Data sheet
- Write SQL queries on `data/staff_cleaned.csv`
- Rebuild the dashboard in Power BI
- Resolve the 10 repeated Emp ID pairs with the data owner

## Author

**Syed Yasoob Abbas**, final-year BCA student, SRM College Vadapalani, Chennai
GitHub: [syedyasoobabbas-byte](https://github.com/syedyasoobabbas-byte)
