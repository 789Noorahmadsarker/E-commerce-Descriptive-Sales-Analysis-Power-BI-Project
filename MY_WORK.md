# My Work and Solution

[← Back to project introduction](README.md) · [← Problem statement](PROBLEM_STATEMENT.md)

---

## Summary

I built a Power BI report with a home page and four sections. Each section answers one business question, and every page shares the same filters, menu and colours.

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling · Microsoft Excel

**🔗 Live dashboard:** [Open the interactive report](https://app.powerbi.com/view?r=eyJrIjoiN2QyNzhkYzQtM2ZjNS00ZTM2LTlkYmYtYzExYzdiZGQzMzg1IiwidCI6Ijk4YzlhMDgxLWUzYjktNGM2ZS05ZDJiLTVkNDcyNTE2YzBlYSIsImMiOjEwfQ%3D%3D)

---

## 1. Data Preparation and Model

- Loaded three source tables in Power Query, set the data types and handled null and invalid values.
- Split the large order table into **dimension tables**: product, sub-category, category and continent.
- Built separate **customer and date tables** for the cohort analysis.
- Added a calculated table that lines up each sale with the same sale one month, three months, six months and one year earlier. This drives the "Compare with" filter.

## 2. Design and Navigation

- A light design on a 1920 × 1080 canvas, with one colour palette on every page.
- **Consistent colours:** the selected year is always blue and the compared period is always coral.
- A menu on every page, tabs inside the larger sections, and a button that resets the filters.
- Tooltip pages that show more detail when a reader points at a chart.

---

## 3. The Report Pages

| Section | Pages | What it shows |
|---|---|---|
| **Executive Summary** | 1 | Headline numbers, shipping mode, customer segment, profit by continent, category table |
| **Customer Performance** | 4 | Cohort, retention and churn matrices, customer groups, top customers |
| **Sales Profile** | 4 | Monthly summary, then cost, revenue and profit against an earlier period |
| **Regional Order** | 1 | World map, order priority, top cities |

---

## 4. Key Findings

### Growth is healthy, but returns grow faster
| 2015 against 2014 | 2014 | 2015 | Change |
|---|---|---|---|
| Revenue | $3.27M | $4.12M | **+25.8%** |
| Profit | $389.4K | $487.1K | **+25.1%** |
| Revenue of returned orders | $133.7K | $183.7K | **+37.3%** |

*Revenue and profit in this table leave out returned orders.*

### One category loses money
- **Tables** cost $821.1K and earned $757.0K, a net margin of **−8.5%**. It is the only category of 17 with a net loss.
- **Copiers** earn the most net profit, $258.6K, at a 17.1% margin.

### Customers come back later, not sooner
- **59%** of the 795 customers active in 2012 placed their first order in January to March.
- **29.0%** ordered again one month after their first order. After six months the share was **39.9%**.

### Profit comes from two continents
- **North America and Europe** bring in **64%** of total profit.
- New York City and Los Angeles are the two largest cities by order quantity.

---

## 5. Quality Checks

- Revenue in the Executive Summary ($12.64M) equals revenue without returns ($12.12M) plus returned revenue ($525.9K).
- The yearly totals in the Sales Profile add up to the four-year total.
- The new-customer counts of the 12 months add up to 795 active customers.
- Growth on this page is divided by the earlier year. The growth cards in the report divide by the selected year, so they show a lower number (20.5% for 2015 revenue).

## 6. What to Keep in Mind

1. The cohort analysis covers 2012 only, so it cannot show whether retention improved in later years.
2. In this report, churn means that a customer did not order in that month. The customer may still return later.
3. There is no data before 2012, so growth figures for 2012 are not complete.

---

## What This Project Shows

- Turning raw order files into a **clear data model** and reliable measures
- **Cohort, retention and churn analysis** in DAX
- **Period comparison** that the reader controls with one filter
- Presenting findings simply, with their limits stated

[← Back to project introduction](README.md)
