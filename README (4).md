# Customer Churn & Retention Analysis

A customer retention analysis built for a Data Science & Analytics internship task — cleaning subscription data, analyzing churn drivers and customer lifetime patterns, and building a business-ready dashboard with actionable retention recommendations.

## 🎯 Objective

Help a subscription/SaaS-style business answer the questions a product, growth, or retention team actually asks:

- Why are customers leaving the platform?
- Which customer segments are most likely to churn?
- How long do customers typically stay active?
- What actions can improve customer retention?

## 🗂️ Dataset

**[Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)** (Kaggle / IBM Sample Data Sets) — 7,043 customers, 21 fields covering demographics, subscribed services, account info (tenure, contract, billing), and churn status.

- Raw file: [`data/WA_Fn-UseC_-Telco-Customer-Churn.csv`](data/WA_Fn-UseC_-Telco-Customer-Churn.csv)
- Cleaned file (used for analysis): [`data/telco_churn_cleaned.csv`](data/telco_churn_cleaned.csv)
- Field definitions: [`data/telco-customer-churn-metadata.json`](data/telco-customer-churn-metadata.json) (also included as a Data Dictionary tab in the workbook)

## 🛠️ Tools Used

- **Microsoft Excel** — data cleaning, churn-driver analysis (`COUNTIF`/`COUNTIFS`), cohort tables, charts
- **Power BI** (optional) — build guide included for anyone who wants to reproduce this as an interactive `.pbix` dashboard

## 📊 Deliverable

**[`Churn_Retention_Dashboard.xlsx`](Churn_Retention_Dashboard.xlsx)** — a 4-tab workbook:

| Tab | Contents |
|---|---|
| **Raw Data** | Full cleaned dataset (7,043 rows), formatted as an Excel Table |
| **Data Dictionary** | Field-by-field definitions, sourced from the dataset's official metadata |
| **Dashboard** | KPI summary, churn rate by Contract / Internet Service / Payment Method / Support Add-ons, a tenure-based retention curve, and churn by add-on count — all live formulas and charts |
| **Insights & Recommendations** | Written analysis answering each business question, plus a quantified business-impact section |

All dashboard figures are **live formulas** referencing the raw data, so they recalculate automatically if the underlying data changes.

**[`PowerBI_Build_Guide.md`](PowerBI_Build_Guide.md)** — step-by-step instructions and DAX measures to reproduce this as an interactive Power BI dashboard.

## 📈 Key Findings

- **Overall churn rate: 26.5%** (1,869 of 7,043 customers) — representing **$139,131/month** in revenue at risk (30.5% of total monthly revenue).
- **Contract type is the #1 churn driver:** Month-to-month customers churn at **42.7%**, vs. 11.3% (one-year) and just 2.8% (two-year).
- **Highest-risk segment:** Month-to-month + Fiber optic + no Tech Support → **57.5% churn** (~1,800 customers).
- **Lowest-risk segment:** Two-year contract + Tech Support → **3.5% churn**.
- **The first 6 months are critical:** 52.9% of churn happens in months 0–6, falling to 6.6% by year 5–6. Churned customers leave after a median of just 10 months; retained customers average 37.6 months.
- Customers without Tech Support or Online Security churn at ~2–3x the rate of those with them.

## 💡 Recommendations

1. Incentivize longer contracts — discount or bonus for switching month-to-month customers to annual plans.
2. Push automatic payment adoption (electronic check payers churn at 45.3% vs. ~15% for autopay).
3. Bundle Tech Support and Online Security by default, especially for Fiber customers.
4. Build a 90-day onboarding program targeting the critical first 6 months.
5. Create a senior-citizen support track (this segment churns at ~2x the average rate).

*(Full detail in the Insights & Recommendations tab.)*

## 🚀 How to Use

1. Download `Churn_Retention_Dashboard.xlsx`.
2. Open in Excel — the **Dashboard** tab is the main view.
3. Explore the **Raw Data** tab or edit it; all dashboard formulas recalculate automatically.
4. To build an interactive Power BI version, follow `PowerBI_Build_Guide.md` using `data/telco_churn_cleaned.csv`.
