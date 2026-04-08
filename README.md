# 📊 HR Analytics Interactive Dashboard — Microsoft Excel

> A professional-grade, interactive HR Analytics Dashboard built entirely in Microsoft Excel, leveraging Power Pivot, advanced data modeling, and dynamic visualizations to deliver actionable workforce intelligence.

---

## 📌 Project Overview

Organizations sit on enormous volumes of HR data yet struggle to translate it into strategic decisions. This project addresses that gap by transforming a raw employee dataset of 870 records into a fully interactive executive dashboard — enabling HR leaders and department heads to explore workforce composition, track compensation equity, and identify performance trends in real time.

Target Audience: HR Executives, Department Heads, and Workforce Planning Analysts.

Business Problem Solved: Consolidating fragmented workforce metrics into a single, filterable view to support data-driven retention strategies and budget planning.

---

## ✨ Features

- Dynamic KPI Cards — Instant display of Total Headcount, Average Salary, Average Performance Score, and Active Department Count; all KPIs update live on slicer interaction via Mirror Cell logic.
- 5 Interactive Visualizations — Salary progression bar chart, hiring velocity area chart, workforce composition donut chart, compensation alignment combo chart, and a pay equity scatter plot.
- Cross-Chart Slicer Interactivity — Slicers for Department and Performance Rating are connected to all 5 charts and all 4 KPI cards via Report Connections, enabling synchronized, one-click filtering across the entire dashboard.
- Pivot Cache Management — All PivotTables share a unified cache to ensure data consistency and minimize file size.
- Professional UI/UX Design — Custom #F3F4F6 background, white card-style containers, transparent slicer styling, and embedded analyst commentary for a boardroom-ready presentation.
- Data Cleaning Layer — "Not Rated" performance entries are standardized to a baseline score of 1, ensuring 100% visualization integrity with no null-value gaps.

---

## 🛠️ Technologies Used

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Core development environment |
| Power Pivot | In-memory data modeling and DAX measures |
| PivotTables & PivotCharts | Dynamic aggregation and visualization |
| Slicers + Report Connections | Cross-chart interactivity and filtering |
| Advanced Formulas (IF, AND, OR, IFERROR) | Data standardization and KPI logic |
| Mirror Cells | Live KPI card updates tied to slicer state |
| Conditional Formatting | Visual hierarchy and outlier emphasis |
| Chart Combo (Bar + Line) | Dual-axis compensation alignment analysis |

---

## 📁 Dataset Structure

| Column | Description |
|---|---|
| Employee ID | Unique identifier per employee |
| Name | Employee full name |
| Department | Finance, HR, IT, Marketing, Sales |
| Salary (₹) | Base annual compensation |
| Bonus (₹) | Performance-linked variable pay |
| Performance Score | Numeric scale: 1 (Low) → 5 (High) |
| Experience Level | Junior / Mid-Level / Senior |
| Hire Date | Date of joining (range: 2018–2024) |

Total Records: 870 unique employee rows across 5 departments.

---

## 📈 Key Insights

1. Calibrated Performance Culture
Average performance scores are tightly clustered between 3.2 and 3.4 across all departments — a statistical pattern that suggests a standardized, equitable appraisal framework rather than departmental bias.

2. Variable Pay Drives High-Performer Rewards
The organization does not significantly differentiate base salaries by performance tier. Instead, employees rated 4–5 receive disproportionately higher bonuses — indicating a deliberate strategy to reward output through variable compensation rather than fixed pay escalation.

3. Hyper-Growth Hiring Phase (2022–2024)
The hiring velocity area chart reveals a sharp inflection point beginning in 2022, with recruitment accelerating significantly through 2024. This trend likely signals a period of organizational scaling or market expansion.

4. Balanced Departmental Headcount
Workforce distribution across all five departments is near-uniform, preventing resource concentration risk and maintaining operational stability — a sign of intentional headcount planning.

5. Salary-Experience Staircase Effect
Compensation follows a clear step-function model: Junior → Mid-Level → Senior transitions are marked by meaningful salary jumps, validating a structured career-banding framework.

---

## 🚀 How to Use

### Prerequisites
- Microsoft Excel 2016 or later (Power Pivot add-in must be enabled)
- Windows OS recommended for full Power Pivot functionality

### Setup Instructions

1. Download HR_Analytic_Dashboard.xlsx from this repository and open it in Microsoft Excel.
2. Enable Editing if prompted by Excel's Protected View banner.
3. Enable Power Pivot if not already active:
   File → Options → Add-ins → COM Add-ins → Check "Microsoft Power Pivot for Excel"
4. Navigate to the **Dashboard** sheet tab to view the main interface.

### Interacting with the Dashboard

- Use Department Slicerer** to filter all visuals by one or more business units.
- Use Performance Rating Slicerer** to isolate specific performance cohortsMulti-selectct** on any slicer by holding Ctrl and clicking multiple valuesClear all filtersrs** by clicking the funnel icon (✕) on either slicer to restore the full dataset view.
- KPI cardsds** 5 chartsts** update simultaneously upon any slicer interaction — no manual refresh required.

---

## 📂 Repository Structure
hr-analytics-dashboard/
│
├── HR_Analytic_Dashboard.xlsx    # Main workbook: cleaned data, analysis & dashboard
├── raw_dataset.csv               # Original messy dataset prior to cleaning
└── README.md                     # Project documentatioWorkbook Sheet Layout:t:**
> | Sheet | Contents |
> |---|---|
> | employee_dataset | Cleaned 870-record employee dataset with standardized performance scores |
> | Analysis | PivotTables and supporting calculations powering all visualizations |
> | Dashboard | Interactive KPI cards, slicers, and 5 visualizations |Note:e:** The raw CSV reflects the dataset in its original state — including inconsistent performance labels (e.g. "Not Rated") and unstandardized fields — to document the full data cleaning process undertaken before analysis.

---

## 🙋 About

Built as part of a data analytics portfolio to demonstrate proficiency in Excel-based business intelligence, data storytelling, and dashboard design for HR use caseConnect:t:** [LinkedIn](https://www.linkedin.com/in/vivek-kaushik-cse) | [Github](https://github.com/vivek-kaushik-data)
