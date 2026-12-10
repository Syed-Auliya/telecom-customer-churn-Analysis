# 📊 Telecom Customer Churn Analysis

An analysis of why telecom customers leave and which segments are most at risk, built with PostgreSQL and Power BI.

![Dashboard Preview](dashboard.png)

## 📌 Objective

To analyse customer behaviour, identify churn patterns and find the segments that may need better retention strategies.

## 📈 Key Metrics

| Total Customers | Churned | Retained | Churn Rate |
|:---:|:---:|:---:|:---:|
| 7,042 | 1,869 | 5,173 | 26.54% |

## 🗂️ Dataset

Telecom customer data covering demographics, services, contracts, billing and churn status.

**Source:** *add your dataset link here*

## 🛠️ Tools and Techniques

| Tool | Used For |
|---|---|
| **PostgreSQL** | Querying and analysis with CTEs, aggregate functions, window functions and CASE statements |
| **Power BI** | Interactive dashboard, KPI cards and customer segmentation |
| **DAX** | Measures and calculated columns for business metrics |

## 🔍 Approach

1. Explored customer, billing, service and contract data with SQL.
2. Compared churn across contract types, internet services, payment methods and demographics.
3. Segmented customers by tenure to understand retention patterns.
4. Validated key metrics with SQL.
5. Presented the findings in a Power BI dashboard.

## 💻 Sample Query

Churn rate by contract type:

```sql
SELECT contract,
       COUNT(*) AS total_customers,
       COUNT(*) FILTER (WHERE churn = 'Yes') AS churned_customers,
       ROUND(COUNT(*) FILTER (WHERE churn = 'Yes') * 100.0
             / COUNT(*), 2) AS churn_rate
FROM tele_churn
GROUP BY contract
ORDER BY churn_rate DESC;
```

Ranking payment methods by churn risk within each contract type, using a CTE and a window function:

```sql
WITH segment_churn AS (
    SELECT contract,
           paymentmethod,
           COUNT(*) AS total_customers,
           ROUND(COUNT(*) FILTER (WHERE churn = 'Yes') * 100.0
                 / COUNT(*), 2) AS churn_rate
    FROM tele_churn
    GROUP BY contract, paymentmethod
)
SELECT *,
       RANK() OVER (PARTITION BY contract
                    ORDER BY churn_rate DESC) AS risk_rank
FROM segment_churn
ORDER BY contract, risk_rank;
```

## 🧮 Sample DAX Measure

```dax
Churn Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(tele_churn), tele_churn[Churn] = "Yes"),
    COUNTROWS(tele_churn)
)
```

## 💡 Key Findings

| Segment | Churn Rate |
|---|:---:|
| Tenure of 0 to 12 months | 47.44% |
| Electronic check users | 45.29% |
| Month-to-month contracts | 42.71% |
| Fiber optic users | 41.89% |

Churn falls steadily as tenure increases, down to **6.61%** for customers with 61 months or more.

## ✅ Recommendations

- Strengthen onboarding and support during the first 12 months.
- Offer incentives to move month-to-month customers to longer contracts.
- Investigate pricing and service quality for fiber optic users.
- Encourage electronic check users to switch to automatic payments.

These patterns show associations, not proven causes, so each action should be tested before wider rollout.

## 🖥️ Dashboard Features

- KPI cards for customers, churn and charges
- Churn views by gender, contract, internet service, tenure and payment method
- Slicers for internet service, contract and payment method

## 🚀 How to Run

1. Download this repository.
2. Create a PostgreSQL table named `tele_churn` and import the dataset.
3. Run the SQL queries in pgAdmin or any PostgreSQL client.
4. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## 👤 Author

**Syed Auliya Mohiddin**
Aspiring Data Analyst

[GitHub](https://github.com/Syed-Auliya) · [LinkedIn](https://linkedin.com/in/syed-auliya)
