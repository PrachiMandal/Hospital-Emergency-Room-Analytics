# Hospital Emergency Room Dashboard

An interactive Microsoft Excel dashboard designed to analyze Emergency Room (ER) operations, patient volume, wait times, satisfaction scores, admissions, and department referrals. Built using native Excel Pivot Tables, slicers, Report Connections, and Pivot Charts.

## Overview

This project transforms raw ER encounter records into a consolidated, executive-ready dashboard. It enables hospital administrators and operations teams to monitor daily arrival patterns, evaluate service timeliness, identify departmental bottlenecks, and track patient satisfaction across customizable time periods.

## Key Features & Metrics

- **Executive KPI Cards:** High-level summary tracking Total Patients, Average Wait Time, and Average Patient Satisfaction Score.
- **Interactive Filtering:** Dynamic **Year** and **Month** slicers linked across all visuals via Pivot Table **Report Connections**.
- **Daily Trend Drill-Downs:** Dedicated trend views with hyperlink navigation from the main dashboard for:
  - Daily patient visit volume
  - Daily average wait time
  - Daily patient satisfaction score
- **Operational & Demographic Breakdowns:**
  - **Admission Status:** Counts and percentage split of Admitted vs. Not Admitted patients.
  - **Age Distribution:** Patient volume segmented by age brackets.
  - **Timeliness (30-Minute SLA):** Proportion of patients attended to within 30 minutes (On Time vs. Delayed).
  - **Gender Analysis:** Patient distribution by gender.
  - **Department Referrals:** Ranked breakdown of ER referrals by medical department.

## Dashboard Preview

![Hospital Emergency Room Dashboard]()

## Workbook Structure

- **`Dashboard`** — Primary presentation layer housing KPI cards, slicers, embedded charts, and navigation links.
- **`Pivot Report`** — Working sheet containing the underlying Pivot Tables and helper summaries feeding the visuals.
- **Trend Sheets** — Expanded daily trend charts with home-button navigation back to the main dashboard.
- **Source Data** — Structured encounter dataset containing admission dates, patient demographics, wait times, referral departments, admission status, and satisfaction scores.

## Tools & Techniques Used

- **Microsoft Excel** (Pivot Tables, Pivot Charts, Slicers, Report Connections)
- **Data Cleaning & Structuring** (Standardizing text fields, date formatting, and helper columns for age grouping and 30-minute wait thresholds)
- **Dashboard Design** (KPI cards, linked visuals, hyperlink sheet navigation, and custom chart formatting)

## How to Use

1. Clone or download this repository and open **`Hospital Emergency Room Dashboard.xlsx`** in Microsoft Excel (desktop application recommended for full slicer and chart interactivity).
2. To update the dashboard after adding or modifying records in the source table, navigate to **Data → Refresh All**.
3. Use the **Year** and **Month** slicers to filter all KPIs and charts simultaneously.
4. Click any daily trend visual to navigate to its detailed view, and use the Home icon to return to the main dashboard.

## Data Privacy

Ensure the dataset used in this repository is anonymized or synthetic and contains no Protected Health Information (PHI) or real patient identifiers.

## Future Enhancements

- Automate data ingestion and transformation using Power Query.
- Build a multi-table data model or migrate the reporting layer to Power BI for scalable executive sharing.
- Add shift-level or hourly arrival heatmaps to refine staffing schedules during peak periods.
