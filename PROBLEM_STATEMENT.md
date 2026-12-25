# Problem Statement and Business Questions

[← Back to project introduction](README.md)

---

## Business Context

An online store sells 3,788 products to customers in 164 countries. Orders, returns and customer activity are kept in separate Excel files. The files hold every transaction, but a manager cannot read them and see how the business is doing.

This is a self-directed project on a practice dataset. The questions below are the ones a sales or operations manager would normally ask of this data.

## Problem Statement

> The store has four years of order data but no single view of it. Managers cannot quickly see **whether growth is profitable, where profit is lost, whether customers come back, and where demand comes from**.

## Business Questions

### 1. Is the business growing, and is the growth profitable?
- Cost, revenue, profit and margin for each month
- Comparison with last month, the last 3 months, the last 6 months and last year

### 2. Where is profit lost?
- Profit and loss for each product category
- Cost, revenue and profit of returned orders

### 3. Do customers come back?
- New customers by month
- Retention and churn for each monthly customer group
- New, retained and recovered customers side by side

### 4. Where does demand come from?
- Order quantity by country and city
- Profit by continent
- Orders by shipping mode, customer segment and priority

## Success Criteria

| Criterion | What good looks like |
|---|---|
| **Clear** | Each page answers one question, and a non-technical reader can follow it |
| **Accurate** | Totals agree between pages, whatever filter is used |
| **Comparable** | Any year can be compared with an earlier period |
| **Explorable** | Filters by date, product, category and continent, with tooltips for detail |

## Data Used

| File | Table | Content | Period |
|---|---|---|---|
| E-commerce sales dataset.xlsx | Fact-Orders | Orders, products, customers, locations, costs, revenue, discount, profit and loss | 2012 – 2015 |
| E-commerce sales dataset.xlsx | Returns | Returned order IDs and their region | 2012 – 2015 |
| E-commerce Customer Cohort Fact.xlsx | Fact-Order-Cohort | Customer orders used for cohort analysis | 2012 |

---

[Next: My Work and Solution →](MY_WORK.md)
