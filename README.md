# 🏢 HR Analytics Dashboard using Power BI

## 📌 Project Overview

Employee attrition is one of the costliest and most disruptive challenges an organization can face — replacing skilled talent takes time, money, and institutional knowledge that's hard to rebuild. HR teams need clear visibility into workforce trends: where attrition is concentrated, how compensation compares across roles, and which employee groups need the most attention.

This project uses the **IBM HR Analytics dataset** to build an interactive Power BI dashboard that helps HR managers monitor workforce health, understand attrition drivers, and make data-informed retention decisions.

## 🎯 Business Objective

The dashboard is built to answer six core business questions:

1. What is the overall health of the workforce?
2. What is the organization's attrition rate?
3. Which departments and job roles experience the highest attrition?
4. How does compensation vary across employee groups?
5. Are demographic factors associated with attrition?
6. Which employee groups require more HR attention?

## 📊 Dashboard Story

The report is organized into four pages, each built around a specific business question rather than a generic set of charts.

### 📄 Page 1 — Executive Overview
**Business Question:** What is the current state of the organization's workforce?

**KPIs:** Total Employees · Employees Left · Overall Attrition Rate · Average Monthly Salary

**Visuals:** Department-wise Attrition Rate · Average Monthly Salary by Department · Employees by Gender · Employees by Age Group

**Key Insights:** Overall workforce size and attrition percentage, highest-paying departments, and departments with elevated turnover.

### 📄 Page 2 — Attrition Analysis
**Business Question:** Which factors are associated with employee attrition?

**KPIs:** Employees Left · Attrition Rate · Average Salary (Employees Left) · Average Years Since Last Promotion

**Visuals:** Department-wise Attrition Rate · Job Role-wise Attrition Rate · Relationship Satisfaction vs. Attrition · Overtime vs. Attrition

**Key Insights:** High-risk job roles, departments with elevated turnover, and the relationship between overtime, satisfaction, and attrition.

### 📄 Page 3 — Compensation & Career Growth
**Business Question:** How are employees compensated across roles and educational backgrounds?

**KPIs:** Average Monthly Salary · Average Salary Hike · Average Years in Current Role · Average Stock Option Level

**Visuals:** Average Monthly Salary by Job Role · Average Monthly Salary by Education Field · Employees by Business Travel · Years in Current Role vs. Years Since Last Promotion (Career Growth)

**Key Insights:** Highest-paying job roles, salary variation across education fields, travel patterns, and career progression trends.

### 📄 Page 4 — Demographic Analysis
**Business Question:** Do demographic characteristics show different attrition patterns?

**KPIs:** Male Employees · Female Employees · Male Attrition Rate · Female Attrition Rate

**Visuals:** Gender-wise Attrition Rate · Marital Status-wise Attrition Rate · Age Group-wise Attrition Rate · Distance Group-wise Attrition Rate

**Key Insights:** Gender comparison, marital status trends, attrition across age groups, and the relationship between commute distance and attrition.

## 🛠 Data Cleaning & Preparation

- Removed unnecessary columns
- Checked for and handled duplicate records
- Verified missing values
- Corrected data types
- Renamed fields and measures for readability
- Created DAX measures for KPIs and analysis
- Applied consistent number/percentage formatting

## 📐 Data Modeling

The dashboard uses a **single-table model**, since the IBM HR Analytics dataset is already denormalized. No lookup or dimension tables were required, so no additional relationships were built.

## 📈 DAX Measures Created

| Measure | Purpose |
|---|---|
| Total Employees | Headcount |
| Employees Left | Count of attrition = Yes |
| Attrition Rate | Employees Left ÷ Total Employees |
| Average Monthly Salary | Org-wide salary benchmark |
| Average Salary (Employees Left) | Salary profile of leavers |
| Average Years Since Last Promotion | Career stagnation indicator |
| Male / Female Employees | Gender headcount split |
| Male / Female Attrition Rate | Gender-based attrition comparison |

Core DAX functions used: `CALCULATE()`, `DIVIDE()`, `COUNTROWS()`, `AVERAGE()`, with explicit measures and careful attention to filter context.

## 📊 Visualizations Used

- KPI Cards
- Clustered Column Charts
- Clustered Bar Charts
- Slicers & Interactive Filtering
- Cross-page Navigation

## 📌 Business Insights

> ⚠️ **Placeholder insights** — the points below are hypotheses based on common attrition patterns in this dataset. Replace or confirm each one against your actual dashboard output before publishing.

- Sales department has the highest attrition rate.
- Managers receive the highest average monthly salary.
- Employees with lower relationship satisfaction tend to show higher attrition.
- Single employees show higher attrition than married employees.
- Male and female attrition rates are relatively similar.
- Attrition is higher among younger employees.
- Employees living farther from the workplace may show higher attrition.

## 🚀 Skills Demonstrated

**Power BI:** Dashboard Design · Interactive Visualizations · Slicers · KPI Cards · Report Navigation · Data Storytelling

**DAX:** Measures · `CALCULATE()` · `DIVIDE()` · `COUNTROWS()` · `AVERAGE()` · Filter Context

**Analysis:** HR Analytics · Attrition Analysis · Compensation Analysis · Workforce Analysis · Demographic Analysis

## 📂 Tools Used

Power BI Desktop · DAX · Power Query · Microsoft Excel

## 📁 Repository Structure

```
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dashboard.pbix
├── Dataset/
│   └── HR_Analytics.csv
├── Images/
│   ├── Executive_Overview.png
│   ├── Attrition_Analysis.png
│   ├── Compensation.png
│   └── Demographics.png
└── README.md
```

## 🌟 What Makes This Dashboard Valuable

This project is built around business questions, not just charts. Rather than simply visualizing data, it follows an analytical workflow:

1. **Understand** the workforce through executive-level KPIs.
2. **Identify** attrition patterns by department, role, and employee experience.
3. **Analyze** compensation and career growth to understand workforce structure.
4. **Explore** demographic trends to uncover patterns across employee groups.

This approach demonstrates not just Power BI and DAX proficiency, but the ability to translate business requirements into actionable insight — the skill hiring managers actually look for.

## ✅ Pre-Publish Checklist

- [ ] Rename all visuals with business-friendly titles (no raw column names)
- [ ] Use consistent colors (e.g., blue = workforce, red = attrition, orange = compensation)
- [ ] Format all percentages and currency values consistently
- [ ] Align all visuals and KPI cards evenly
- [ ] Add a report title and page subtitles
- [ ] Include screenshots of each dashboard page in the repository
- [ ] Add a short video or GIF walkthrough if possible
- [ ] Confirm the Business Insights section against actual dashboard results
