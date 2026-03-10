# cafe-sales-cleaning-analysis

# Café Sales Data Cleaning & Analysis Project

## Project Overview
This project involves cleaning and analyzing a real-world dirty dataset of approximately 10,000 café sales transactions. The goal was to take messy, unreliable data and transform it into a clean, analysis-ready dataset — then extract meaningful business insights from it.

The project was completed in two tools: **Microsoft Excel** and **Google BigQuery (SQL)**, demonstrating the ability to work across both spreadsheet and database environments.

---

## Dataset
- **Source:** [Café Sales Dirty Data – Kaggle](https://www.kaggle.com/)
- **Raw rows:** 10,000
- **Columns:** Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date

---

## Tools Used
- Microsoft Excel
- Google BigQuery (SQL)

---

## Part 1: Data Cleaning

### Issues Identified
| Column | Blanks | ERRORs | UNKNOWNs | Total Issues |
|---|---|---|---|---|
| Transaction ID | 0 | 0 | 0 | 0 |
| Item | 333 | 292 | 344 | 969 |
| Quantity | 138 | 170 | 171 | 479 |
| Price Per Unit | 179 | 190 | 164 | 533 |
| Total Spent | 173 | 164 | 165 | 502 |
| Payment Method | 2,579 | 306 | 293 | 3,178 |
| Location | 3,265 | 358 | 338 | 3,961 |
| Transaction Date | 159 | 142 | 159 | 460 |

### Cleaning Steps

**Step 1 – Duplicate Check**
Checked Transaction ID column for duplicates. No duplicates found.

**Step 2 – Data Quality Audit**
Used COUNTBLANK and COUNTIF to quantify blanks, ERRORs, and UNKNOWNs across all columns. Results documented in the data_quality_log sheet.

**Step 3 – Standardize ERROR and UNKNOWN Values**
Replaced 1,631 ERROR values and 1,642 UNKNOWN values with blanks using Find & Replace (Excel) and NULLIF (BigQuery).

**Step 4 – Recover Missing Total Spent Values**
Used a helper column formula in Excel and a CASE WHEN statement in BigQuery to calculate Total Spent where Quantity and Price Per Unit were both present. Recovered 502 missing values in Excel and 462 in BigQuery (difference due to processing order).

**Step 5 – Delete Rows with Blanks in Critical Columns**
Deleted rows missing values in Item, Quantity, Price Per Unit, and Transaction Date using filters (Excel) and a WHERE clause (BigQuery).

**Step 6 – Fill Non-Critical Blanks**
Replaced blank Payment Method and Location values with "Not Recorded" using Find & Replace (Excel) and COALESCE (BigQuery).

**Step 7 – Validate Total Spent**
Verified Quantity × Price Per Unit = Total Spent for all rows. Zero mismatches found.

**Step 8 – Standardize Date Formatting**
Formatted all Transaction Dates to YYYY-MM-DD. No anomalies found.

**Step 9 – Audit Categorical Columns**
Reviewed unique values in Item, Payment Method, and Location for inconsistencies. All columns clean.

### Final Dataset
- **Clean rows:** 7,774 (Excel) / 7,773 (BigQuery)
- **Reduction:** ~22% of rows removed due to critical missing data

---

## Part 2: Analysis

Analysis was performed on the cleaned dataset in both Excel and BigQuery. All results were cross-validated between the two tools.

### Key Findings

**Top Line Performance**
- Total Revenue (2023): **$69,459**
- Average Transaction Value: **$8.94**

**Item Performance**
| Item | Transactions | Total Revenue |
|---|---|---|
| Salad | 985 | $14,890 |
| Smoothie | 951 | $11,608 |
| Sandwich | 969 | $11,680 |
| Cookie | 929 | $2,775 |
| Coffee | 1,012 | $6,210 |
| Tea | 918 | $4,179 |
| Juice | 1,020 | $9,108 |
| Cake | 989 | $9,009 |

**Payment Method Distribution**
| Payment Method | Transactions | Total Revenue |
|---|---|---|
| Not Recorded | 2,454 | $21,618 |
| Digital Wallet | 1,784 | $15,886 |
| Cash | 1,774 | $16,122 |
| Credit Card | 1,761 | $15,834 |

**Location Analysis**
| Location | Avg Transaction Value |
|---|---|
| In-store | $9.08 |
| Not Recorded | $8.93 |
| Takeaway | $8.79 |

**Monthly Revenue**
Revenue was consistent throughout the year ranging from $5,421 (February) to $6,032 (October), indicating a stable customer base.

---

## Key Insights & Recommendations

1. **Salad is the top revenue item** at $14,890 — despite not being the highest transaction count item, its higher price per unit drives strong revenue.
2. **Coffee and Tea underperform on revenue** relative to their transaction counts — these are high traffic, low value items.
3. **Payment Method data quality is a concern** — 2,454 transactions (31% of cleaned dataset) have no payment method recorded. Recommend improving point-of-sale data capture.
4. **Revenue is stable year-round** — no dramatic seasonal peaks. Promotions during slower months like February and May could help boost revenue.
5. **In-store customers spend slightly more** ($9.08) than Takeaway customers ($8.79) — worth exploring upsell opportunities at the counter.

---

## SQL Cleaning Query (BigQuery)

```sql
CREATE OR REPLACE TABLE `dac5bigquery-488116.cafe_sales.sales_cleaned` AS
SELECT
  Transaction_ID,
  NULLIF(NULLIF(Item, 'ERROR'), 'UNKNOWN') AS Item,
  NULLIF(NULLIF(Quantity, 'ERROR'), 'UNKNOWN') AS Quantity,
  NULLIF(NULLIF(Price_Per_Unit, 'ERROR'), 'UNKNOWN') AS Price_Per_Unit,
  CASE
    WHEN NULLIF(NULLIF(Total_Spent, 'ERROR'), 'UNKNOWN') IS NULL
    AND NULLIF(NULLIF(Quantity, 'ERROR'), 'UNKNOWN') IS NOT NULL
    AND NULLIF(NULLIF(Price_Per_Unit, 'ERROR'), 'UNKNOWN') IS NOT NULL
    THEN CAST(NULLIF(NULLIF(Quantity, 'ERROR'), 'UNKNOWN') AS FLOAT64)
       * CAST(NULLIF(NULLIF(Price_Per_Unit, 'ERROR'), 'UNKNOWN') AS FLOAT64)
    ELSE CAST(NULLIF(NULLIF(Total_Spent, 'ERROR'), 'UNKNOWN') AS FLOAT64)
  END AS Total_Spent,
  COALESCE(NULLIF(NULLIF(Payment_Method, 'ERROR'), 'UNKNOWN'), 'Not Recorded') AS Payment_Method,
  COALESCE(NULLIF(NULLIF(Location, 'ERROR'), 'UNKNOWN'), 'Not Recorded') AS Location,
  NULLIF(NULLIF(Transaction_Date, 'ERROR'), 'UNKNOWN') AS Transaction_Date
FROM `dac5bigquery-488116.cafe_sales.sales`
WHERE
  NULLIF(NULLIF(Item, 'ERROR'), 'UNKNOWN') IS NOT NULL
  AND NULLIF(NULLIF(Quantity, 'ERROR'), 'UNKNOWN') IS NOT NULL
  AND NULLIF(NULLIF(Price_Per_Unit, 'ERROR'), 'UNKNOWN') IS NOT NULL
  AND NULLIF(NULLIF(Transaction_Date, 'ERROR'), 'UNKNOWN') IS NOT NULL;
```

---

## Repository Structure
```
cafe-sales-cleaning-analysis/
│
├── README.md
├── data/
│   └── cafe_sales_dirty.csv        # Original raw dataset
├── excel/
│   └── cafe_sales_cleaned.xlsx     # Cleaned Excel file with raw_data, clean_data, analysis, and data_quality_log sheets
└── sql/
    ├── cleaning_query.sql          # Full BigQuery cleaning pipeline
    └── analysis_queries.sql        # All analysis queries
```

---

*This project was completed as part of a self-directed data analytics portfolio building effort targeting a career transition into fraud analytics and data governance roles.*
