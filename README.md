# Finance Reporting Models
### Lakshmi Surya — Lead Data Analyst / Analytics Engineer

> Financial analytics framework covering P&L reporting, budget vs actuals, and revenue forecasting. Built with SQL, Power BI, and DAX for Finance and FP&A teams.

---

## 📊 What's Included

| Model | Tools | Use Case |
|---|---|---|
| P&L Summary | SQL + Power BI | Monthly/quarterly income statement by department |
| Budget vs Actuals | SQL + DAX | Variance reporting with drill-through |
| Revenue Waterfall | SQL + Power BI | Bridge chart for revenue changes QoQ |
| Headcount & Labor | SQL | HC tracking, cost per FTE by department |
| Forecasting Model | SQL + Python | Rolling 3-quarter revenue forecast |

---

## 📐 Key DAX Measures (Power BI)

### Core Financial Measures
```dax
// Year-to-Date Revenue
YTD Revenue =
CALCULATE(
    SUM(fct_gl[amount]),
    DATESYTD(dim_date[date])
)

// Prior Year Same Period
PY Revenue =
CALCULATE(
    [YTD Revenue],
    SAMEPERIODLASTYEAR(dim_date[date])
)

// YoY Growth %
YoY Growth % =
DIVIDE(
    [YTD Revenue] - [PY Revenue],
    ABS([PY Revenue]),
    BLANK()
)

// Budget Variance %
Budget Variance % =
DIVIDE(
    [Total Actuals] - [Total Budget],
    ABS([Total Budget]),
    BLANK()
)

// Rolling 3-Month Average
Rolling 3M Revenue =
CALCULATE(
    AVERAGEX(
        DATESINPERIOD(dim_date[date], LASTDATE(dim_date[date]), -3, MONTH),
        [Monthly Revenue]
    )
)
```

---

### Budget Variance Flag (Conditional Column)
```dax
Budget Status =
SWITCH(
    TRUE(),
    [Budget Variance %] > 0.10,  "Over Budget",
    [Budget Variance %] > 0.05,  "Watch",
    [Budget Variance %] < -0.10, "Under Budget",
    "On Track"
)
```

---

## 🔍 SQL Models

### P&L by Department
```sql
WITH gl_actuals AS (
    SELECT
        department,
        gl_account,
        gl_category,                            -- Revenue / COGS / OpEx
        DATE_TRUNC('month', posting_date)       AS month,
        SUM(CASE WHEN debit_credit = 'C' THEN amount
                 ELSE -amount END)              AS net_amount
    FROM general_ledger
    WHERE fiscal_year = 2024
    AND status = 'posted'
    GROUP BY 1, 2, 3, 4
)
SELECT
    month,
    department,
    SUM(CASE WHEN gl_category = 'Revenue'   THEN net_amount ELSE 0 END) AS revenue,
    SUM(CASE WHEN gl_category = 'COGS'      THEN net_amount ELSE 0 END) AS cogs,
    SUM(CASE WHEN gl_category = 'Revenue'   THEN net_amount ELSE 0 END)
  - SUM(CASE WHEN gl_category = 'COGS'      THEN net_amount ELSE 0 END) AS gross_profit,
    SUM(CASE WHEN gl_category = 'OpEx'      THEN net_amount ELSE 0 END) AS opex,
    SUM(CASE WHEN gl_category = 'Revenue'   THEN net_amount ELSE 0 END)
  - SUM(CASE WHEN gl_category = 'COGS'      THEN net_amount ELSE 0 END)
  - SUM(CASE WHEN gl_category = 'OpEx'      THEN net_amount ELSE 0 END) AS ebitda,
    ROUND(
        (SUM(CASE WHEN gl_category = 'Revenue' THEN net_amount ELSE 0 END)
       - SUM(CASE WHEN gl_category = 'COGS' THEN net_amount ELSE 0 END)
       - SUM(CASE WHEN gl_category = 'OpEx' THEN net_amount ELSE 0 END))
        / NULLIF(SUM(CASE WHEN gl_category = 'Revenue' THEN net_amount ELSE 0 END), 0) * 100
    , 2) AS ebitda_margin_pct
FROM gl_actuals
GROUP BY 1, 2
ORDER BY month, department;
```

---

### Revenue Waterfall Bridge
```sql
-- Quarterly revenue waterfall: what drove the change QoQ?
WITH quarterly_revenue AS (
    SELECT
        DATE_TRUNC('quarter', posting_date)     AS quarter,
        revenue_type,                           -- new_logo / expansion / renewal / churn / contraction
        SUM(amount)                             AS revenue
    FROM revenue_detail
    GROUP BY 1, 2
),
waterfall AS (
    SELECT
        quarter,
        SUM(CASE WHEN revenue_type = 'renewal'     THEN revenue ELSE 0 END) AS renewal,
        SUM(CASE WHEN revenue_type = 'expansion'   THEN revenue ELSE 0 END) AS expansion,
        SUM(CASE WHEN revenue_type = 'new_logo'    THEN revenue ELSE 0 END) AS new_logo,
        SUM(CASE WHEN revenue_type = 'contraction' THEN revenue ELSE 0 END) AS contraction,
        SUM(CASE WHEN revenue_type = 'churn'       THEN revenue ELSE 0 END) AS churn,
        SUM(revenue)                                                         AS total_revenue
    FROM quarterly_revenue
    GROUP BY 1
)
SELECT
    quarter,
    renewal,
    expansion,
    new_logo,
    contraction,
    churn,
    total_revenue,
    LAG(total_revenue) OVER (ORDER BY quarter)  AS prior_quarter_revenue,
    total_revenue - LAG(total_revenue) OVER (ORDER BY quarter) AS qoq_change
FROM waterfall
ORDER BY quarter;
```

---

## 📊 Power BI Report Pages

1. **Executive Summary** — Revenue, Gross Profit, EBITDA, YoY comparisons (card visuals + trend lines)
2. **Budget vs Actuals** — Variance table with drill-through to GL account level
3. **Revenue Waterfall** — Bridge chart showing QoQ revenue movements
4. **Department P&L** — Matrix visual with conditional formatting (red/yellow/green)
5. **Headcount & Labor** — HC by dept, cost per FTE, open reqs

---

## 🗂️ Data Sources Connected

| Source | System | Refresh |
|---|---|---|
| General Ledger | NetSuite / Sage Intacct | Daily |
| Budget | Excel / Adaptive Insights | Monthly |
| Headcount | Workday / BambooHR | Daily |
| Revenue | Salesforce + Stripe | Hourly |

---

## 🧰 Stack
`Snowflake` `dbt` `Power BI` `DAX` `NetSuite` `Sage Intacct` `Salesforce` `Python (forecasting)`

## 📬 Contact
**Lakshmi Surya** · lakshmibicog@gmail.com · [Portfolio](https://lakshmisrisurya.github.io)
