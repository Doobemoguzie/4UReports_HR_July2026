# HR Workforce Planning & Attrition Dashboard

## Project Overview

This project presents an interactive Power BI report built for the **ZoomCharts Power BI Challenge — July 2026**, focused on **HR workforce planning and attrition analytics**. The dashboard helps HR and business leaders understand **workforce growth, attrition risk, retention drivers, and recruitment performance** against planned headcount and FTE targets.

The report is built around a central finding that shapes its entire structure: attrition data in this dataset blends a one-time organizational restructuring (June 2025) with ongoing, organic employee turnover. Treating these as a single number produces misleading conclusions — the dashboard deliberately separates them throughout, at both the KPI and visual level.

---

## Dataset Description

The dataset is a field-and-employee-level HR data extract spanning **January 2023 – December 2025** (36 months), covering employee profiles, hiring and termination events, compensation history, performance reviews, engagement surveys, absence records, recruitment activity, and workforce targets.

### Key Characteristics

- **Granularity:** Primarily one record per employee (profile, events, compensation, performance, engagement, absence); recruitment and workforce targets are tracked at Department × Month grain
- **Scope:** 1,200 employees (994 active, 206 terminated) across 8 departments and 6 locations
- **Data Type:** Historical, point-in-time extract — not a live feed

### Core Attributes

- Employment status, department, role, level, location, tenure
- Termination type (voluntary / involuntary) and termination reason
- Headcount, FTE, and salary targets by department and month
- Engagement scores, performance ratings, absence records
- Recruitment funnel activity (requisitions opened, filled, cancelled)

---

## Dashboard Objectives

The dashboard was designed to answer the challenge brief's core questions:

- How has headcount and FTE changed over time, relative to plan?
- Which departments, roles, or segments show the highest attrition — and is it voluntary or involuntary?
- What are the main termination reasons, and how do voluntary and involuntary exits differ?
- How do engagement, performance, and compensation relate to retention?
- How effectively is recruitment supporting workforce needs?

---

## Dashboard Structure

The dashboard consists of **three pages**.

### Page 1 — Overview

**Analytical Focus:** *How is the workforce trending against plan, company-wide?*

- Actual vs. planned headcount trend, with the June 2025 restructuring called out directly on the chart
- Headcount Gap and FTE Gap by department
- KPI cards: Headcount, Total FTE, Attrition Rate (TTM), Headcount Gap, Average Tenure

### Page 2 — Attrition & Retention

**Analytical Focus:** *Who is leaving, why, and does it actually signal a retention risk?*

- Two ZoomCharts Drill Down visuals, both structured with **Termination Type as the top level** before Department, Role, Reason, or Age Band — so voluntary and involuntary attrition can never be read as one blended number
- Retention Drivers panel comparing **active employees against voluntary leavers only** — involuntary (restructuring) exits are excluded, since they carry no retention signal
- KPI cards: Voluntary Attrition Rate (TTM), Voluntary Exits (TTM), Engagement Gap, Average Tenure at Voluntary Exit, Average Salary Gap

### Page 3 — Department Detail

**Analytical Focus:** *What's driving the gap in a specific department?*

- Single-select Department slicer — selecting a department filters the page; clearing it returns a company-wide summary
- Recruitment funnel (open, filled, cancelled requisitions) and department-scoped headcount-vs-target trend
- KPI cards: Fill Rate, Average Days to Fill, Open Requisitions, Headcount Gap, FTE Gap

---

## Key Metrics and Logic

- **Headcount / FTE** — calculated from each employee's individual hire and termination dates, not from the source dataset's pre-aggregated monthly snapshot table. The snapshot table was found to diverge from the actual employee-level data specifically at the June 2025 restructuring, so it was not used as the source of truth.

- **Attrition Rate (TTM)** — trailing twelve months, reported separately from a full-history cumulative rate. Across the full three-year history, one-time restructuring exits inflate the blended rate to a level that misrepresents ongoing risk.

- **Voluntary vs. Involuntary Attrition** — tracked as separate measures throughout. Blending them produces materially different, less accurate conclusions — e.g., a department can rank worst by total exits and mid-table by voluntary exits alone.

- **Headcount Gap / FTE Gap** — Department and Month grain only. The source workforce targets do not exist at Location or Role level, so these measures are not valid below Department grain.

- **Fill Rate** — Filled ÷ Open requisitions, summed across the selected period. A flow-based approximation; a requisition filled in one month may have opened in an earlier one.

- **Absence Rate** — measured per month of tenure, not as a raw total. Raw totals understate absence for shorter-tenured employees and reverse the underlying conclusion.

---

## Design and UX Considerations

- Dynamic titles and subtitles throughout, using `SELECTEDVALUE` / `ISFILTERED` / `ALLSELECTED` patterns to reflect the current filter context rather than static text
- Insight banners on each page surface the page's key finding directly, rather than requiring the user to infer it from the visuals
- Info buttons (image-and-bookmark interaction) disclose data caveats, methodology notes, and known dataset limitations that aren't otherwise visible on the page
- Page 3 uses a single-select slicer rather than drill-through, so the page behaves identically whether reached by direct navigation or from another page
- Consistent light theme and typography system across all three pages

---

## How to Use the Dashboard

1. Start on **Page 1** for company-wide headcount and target trends
2. Move to **Page 2** to explore attrition structure and reasons via the ZoomCharts Drill Down visuals, and review the retention drivers panel
3. Use **Page 3**'s Department slicer to inspect recruitment and attrition detail for a specific department, or clear it for a company-wide summary
4. Click any info button for data caveats and methodology notes specific to that page

---

## Assumptions and Limitations

- The source dataset's monthly headcount snapshot table diverges from employee-level data at the June 2025 restructuring and was excluded as a headcount source
- Workforce targets and recruitment data are tracked at Department-Month grain only — no Location or Role-level targets exist
- Some departments have very small termination counts; tenure and compensation averages for those departments should be read as directional, not statistically robust
- Compensation, engagement, and performance figures reflect each employee's most recently recorded value as of December 31, 2025, not a continuous time series

---

## Power BI Report Access

* [Click to download Power BI file](/July%202026%20Power%20BI%20Representation.pbix)


---



## Tools Used

- Microsoft Power BI
- DAX
- ZoomCharts Drill Down PRO visuals

---

##  Author

**Doobem**  
Data Analyst  

- LinkedIn: [doobemoguzie](https://www.linkedin.com/in/prosper-oguzie-54a706336) 
- GitHub: [Doobemoguzie](https://github.com/Doobemoguzie)
- Contact: [Prosperoguzie379@gmail.com](prosperoguzie379@gmail.com)
