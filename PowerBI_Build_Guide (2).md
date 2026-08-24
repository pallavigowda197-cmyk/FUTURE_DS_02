# Power BI Build Guide — Customer Churn & Retention Dashboard

This guide walks you through building the retention dashboard in Power BI Desktop using `telco_churn_cleaned.csv`. All the analysis is already done — you're just wiring up the visuals.

---

## Step 1: Import the data

1. Open Power BI Desktop → **Home → Get Data → Text/CSV**.
2. Select `telco_churn_cleaned.csv` → **Load**.
3. In **Power Query Editor** (Home → Transform Data), confirm:
   - `MonthlyCharges`, `TotalCharges` → Decimal Number
   - `tenure`, `SeniorCitizen`, `AddonCount` → Whole Number
   - Everything else → Text
4. Click **Close & Apply**.

This CSV is already cleaned (blank `TotalCharges` fixed, `TenureBucket` and `AddonCount` columns added), so no further cleaning is needed.

---

## Step 2: Add DAX measures

Go to **Modeling → New Measure** and add each of these one at a time:

```dax
Total Customers = COUNTROWS('telco_churn_cleaned')
```

```dax
Churned Customers = CALCULATE(COUNTROWS('telco_churn_cleaned'), 'telco_churn_cleaned'[Churn] = "Yes")
```

```dax
Churn Rate = DIVIDE([Churned Customers], [Total Customers], 0)
```

```dax
Avg Tenure = AVERAGE('telco_churn_cleaned'[tenure])
```

```dax
Avg Monthly Charge = AVERAGE('telco_churn_cleaned'[MonthlyCharges])
```

```dax
Monthly Revenue at Risk = CALCULATE(SUM('telco_churn_cleaned'[MonthlyCharges]), 'telco_churn_cleaned'[Churn] = "Yes")
```

```dax
Retained Customers = [Total Customers] - [Churned Customers]
```

---

## Step 3: Build the KPI cards (top row)

Add **6 Card visuals** (Visualizations pane → Card) across the top of the page, one for each:
- `[Total Customers]`
- `[Churned Customers]`
- `[Churn Rate]` — format as Percentage, 1 decimal
- `[Avg Tenure]`
- `[Avg Monthly Charge]` — format as Currency
- `[Monthly Revenue at Risk]` — format as Currency

---

## Step 4: Build the churn driver charts

For each of these, use a **Clustered Bar Chart** (or Column Chart):

| Chart | Axis | Values |
|---|---|---|
| Churn Rate by Contract | `Contract` | `[Churn Rate]` |
| Churn Rate by Internet Service | `InternetService` | `[Churn Rate]` |
| Churn Rate by Payment Method | `PaymentMethod` | `[Churn Rate]` |
| Churn Rate by Tech Support | `TechSupport` | `[Churn Rate]` |
| Churn Rate by Online Security | `OnlineSecurity` | `[Churn Rate]` |
| Churn Rate by Add-on Count | `AddonCount` | `[Churn Rate]` |

**Tip:** Sort each chart by `[Churn Rate]` descending (⋯ menu on the visual → Sort by) so the biggest driver is immediately visible.

---

## Step 5: Build the retention curve (tenure cohort)

1. Add a **Line Chart**.
2. Axis: `TenureBucket` (you may need to sort this column by a custom order: Home → Sort by Column, or add an index column in Power Query for correct chronological order: 0-6mo, 7-12mo, 13-24mo, 25-36mo, 37-48mo, 49-60mo, 61-72mo).
3. Values: `[Churn Rate]`.

This is your "retention curve" — it should show a steep drop from ~53% churn in months 0–6 down to ~7% by year 5–6.

---

## Step 6: Build the segment/cohort matrix (optional but impressive)

Add a **Matrix visual**:
- Rows: `Contract`
- Columns: `InternetService`
- Values: `[Churn Rate]`

This gives a quick heatmap-style view of the highest-risk combination (Month-to-month × Fiber optic).

---

## Step 7: Add slicers

Add **Slicer** visuals for `Contract`, `InternetService`, and `SeniorCitizen` so stakeholders can filter the whole dashboard interactively — this is what makes it feel like a real product/growth team tool rather than a static report.

---

## Step 8: Layout and polish

- Arrange KPI cards across the top, driver charts in a grid below, retention curve full-width at the bottom.
- Use a consistent color: red/orange for high churn, green/blue for low churn or retained.
- Add a title text box: **"Customer Churn & Retention Dashboard — Telco Subscription Analysis"**.
- File → Export → PDF (or Export → Save as image) once done, so you have a static copy for your submission alongside the `.pbix` file.

---

## Key numbers to sanity-check your build against

(All computed from the same dataset — use these to confirm your Power BI visuals match)

- Total Customers: **7,043**
- Churned: **1,869** (Churn Rate: **26.5%**)
- Avg Tenure: **32.4 months**
- Avg Monthly Charge: **$64.76**
- Monthly Revenue at Risk: **$139,131**
- Churn by Contract: Month-to-month **42.7%**, One year **11.3%**, Two year **2.8%**
- Churn by Internet: Fiber optic **41.9%**, DSL **19.0%**, None **7.4%**
- Churn by Payment: Electronic check **45.3%**, Mailed check **19.1%**, Bank transfer **16.7%**, Credit card **15.2%**
- Highest-risk segment (Month-to-month + Fiber + No Tech Support): **57.5%** churn
- Lowest-risk segment (Two-year + Tech Support): **3.5%** churn
