# US Radiology Revenue Analysis — Mini Project (Excel & Power BI)

## Table of Contents

- [Project Overview](#project-overview)
- [Data Source](#data-source)
- [Tools & Technologies](#tools--technologies)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [How to Use](#how-to-use)

---

## Project Overview

Healthcare organizations in the United States generate large volumes of radiology and laboratory service data through diagnostic procedures such as X-rays, CT scans, MRI scans, and lab tests. Managing and analyzing this data efficiently is essential for improving operational performance, monitoring service utilization, and increasing revenue generation.

Many providers face challenges in tracking service performance, identifying high-revenue procedures, analyzing patient trends, and monitoring operational efficiency due to fragmented and unorganized data.

This project analyzes US radiology and laboratory services data using **Excel** and **Power BI** to identify key performance indicators, revenue trends, service utilization patterns, and operational insights. The dashboard enables management and operational teams to make data-driven decisions through interactive visualizations covering:

- Procedure-wise analysis
- Department performance
- Patient volume trends
- Revenue monitoring

**Objective:** Improve operational efficiency, optimize resource utilization, and support strategic healthcare decision-making.

---

## Data Source

**Dataset:** [Medical Billing RCM — Hugging Face](https://huggingface.co/datasets/Abdoo0010/Medical_Billing_RCM/tree/main)

| Detail | Value |
|---|---|
| Full dataset size | 8,74,888 claim records |
| Working subset | 4,434 records |
| Variables | 30 |
| Period covered | Jan 2023 – Jun 2025 (2.5 years) |

---

## Tools & Technologies

- **Microsoft Excel** — Data cleaning, preparation, and calculated columns
- **Power BI** — Interactive dashboard and visualizations

---

## Data Cleaning & Preparation

### 1. Removed Duplicates
Identified and removed duplicate claim records to ensure data integrity.

### 2. Handled Missing Values

| Column | Method |
|---|---|
| Age | Mean value imputed, grouped by Service Line and Procedure Description |
| Location | Mode value imputed, grouped by Location |

### 3. Formatted Data Types

| Column | Format Applied |
|---|---|
| Submission Date, Final Payment Date | Date |
| Billed Amount, Collected Amount, Adjustment, Outstanding Balance | Currency |
| Aging Days | Whole Number |

### 4. Created Calculated Columns

- **Aging Days** = Final Payment Date − Submission Date
- **Aging Buckets** = 0–30 days, 31–60 days, 61–90 days, 91–120 days, 121–180 days, Above 180 days
- **Outstanding Balance** = Calculated for rejection claims only

---

## Exploratory Data Analysis

### Missing Value Findings

- `Empty Column` contains entirely blank values — removed.
- Rejection reason may be blank for approved claims — expected behavior.

### Columns Excluded from Reporting

The following columns were found to have low analytical value and were excluded:

- Random Note
- Constant Flag
- Unrelated Metric
- Empty Column
- Claim Meta ID

### Key Metrics Calculated

**Collection Rate**
```
Collection Rate (%) = (Collected Amount / Billed Amount) × 100
```

**Rejection Rate**
```
Rejection Rate (%) = (Rejected Claims / Total Claims) × 100
```

### Analysis Focus Areas

- Claims aging buckets distribution
- High-risk overdue claims identification
- Outstanding balance segmented by aging category

> 💡 **Tip:** Add a screenshot of a key dashboard visualization here to give readers a quick preview.

---

## Key Insights

### ✅ Positive Indicators

- Strong overall collections totaling **$2.43M**
- Limited long-term aging — minimal claims beyond 90 days
- Healthy claim movement cycle within 60 days
- One high-performing facility driving strong revenue

### ⚠️ Areas of Concern

- High rejection volume — **763 claims** rejected
- Outstanding balance of **$0.71M** unresolved
- Documentation and authorization issues contributing to rejections
- Revenue heavily concentrated in a single facility

---

## Recommendations

### Revenue Cycle Improvements

- Implement pre-submission claim validation workflows.
- Improve the insurance verification process before claim submission.
- Automate authorization tracking to prevent lapses.

### Denial Reduction

- Conduct documentation training for billing and clinical staff.
- Standardize patient registration workflows to reduce data entry errors.
- Monitor rejection trends on a monthly basis and act on patterns.

### Aging Reduction

- Prioritize collection follow-ups for claims in the **31–90 day** aging bucket.
- Create escalation workflows for accounts that become overdue.

### Facility Optimization

- Study and replicate operational strategies used by the top-performing General Hospital.
- Improve billing efficiency and workflows at Health Center A.

---

## How to Use

1. **Clone or download** this repository to your local machine.
2. Open the **Excel workbook** to review the cleaned dataset and calculated columns.
3. Open the **Power BI (.pbix) file** to explore the interactive dashboard.
4. Use the slicers and filters in Power BI to drill down by facility, procedure, date range, or aging bucket.
5. Refer to the data cleaning steps above if you wish to reproduce the preparation process from the raw dataset.

---

*Mini Project — Excel & Power BI | Healthcare Revenue Cycle Management*
