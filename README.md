# E-Commerce Funnel & Revenue Analysis (BigQuery)

> Event-level analysis of a 30-day e-commerce funnel in **Google BigQuery** — from page view to purchase — to find where money leaks and where it's left on the table.

[![BigQuery](https://img.shields.io/badge/Google%20BigQuery-Data%20Warehouse-4285F4?logo=googlebigquery&logoColor=white)](https://cloud.google.com/bigquery)
[![SQL](https://img.shields.io/badge/Advanced%20SQL-Funnel%20Modeling-4479A1?logo=postgresql&logoColor=white)](https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax)

## Key Results

| Metric | Finding |
| --- | --- |
| **Overall conversion** | **~17%** visit → purchase |
| **Checkout → purchase** | **~80%** — the payment flow is already highly efficient |
| **Best channel** | **Email** converts far above social despite lower volume |
| **Biggest gap** | **Zero repeat purchases** in the window — retention, not checkout, is the opportunity |

## The Problem

An online store needed to know whether its funnel and its acquisition spend were actually sustainable — where users drop off, which channels bring buyers (not just traffic), and whether customers come back.

## Approach

Worked entirely in **BigQuery with advanced SQL** over event-level data (page views, add-to-cart, checkout starts, payment info, purchases):

- **Defined** the funnel stages and computed conversion + drop-off at each step.
- **Segmented** the funnel by traffic source to separate volume from intent.
- **Measured** revenue, buyers, average order value, revenue per visitor, and revenue per buyer.
- **Analysed** time-to-conversion and repeat-purchase behaviour.

## What the Data Shows

- The **checkout is not the problem** (~80% of checkouts complete) — redesigning it would chase the wrong lever.
- **Email out-converts social**; social is better used for retargeting than broad top-of-funnel spend.
- The standout finding is a **complete absence of repeat purchases** — the clearest path to growth is retention and lifetime value, not more acquisition.

## Strategic Recommendations

1. **Invest in retention** (post-purchase flows, loyalty) rather than re-optimising an already-efficient checkout.
2. **Reallocate marketing spend** toward high-intent channels like email; use social for retargeting.
3. **Watch CAC vs AOV** to keep acquisition profitable.

## Repository Structure

```
└── sql/    BigQuery scripts
    ├── define_sales_funnel_stages.sql
    ├── funnel_counts_last_30_days.sql
    ├── conversion_rates_through_funnel.sql
    ├── funnel_by_source.sql
    ├── revenue_funnel_analysis.sql
    └── time_to_conversion_analysis.sql
```

---

**Baxolele Mazwi** — Wits BSc Construction Studies Graduand | Accepted 2027 Wits PGDip in Data Science
[Portfolio](https://mazwiibaxolele.github.io/mazwi-portfolio/) · [LinkedIn](https://linkedin.com/in/baxolele-mazwi-9b2322267)
