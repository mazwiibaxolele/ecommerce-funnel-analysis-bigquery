# E-Commerce Funnel & Revenue Analysis

## 📌 About
This project analyzes e-commerce user behavior and revenue performance using Google BigQuery. The objective is to evaluate sales funnel efficiency, identify user drop-offs, assess marketing channel performance, and determine the financial sustainability of customer acquisition efforts. The analysis was conducted on event-level user data covering a 30-day period, including page views, add-to-cart actions, checkout starts, payment information submissions, and completed purchases.

## 🚀 Key Insights & Findings
- **Funnel Conversion:** The overall conversion rate is ~17%, with a strong checkout-to-purchase conversion rate of ~80%, indicating an efficient payment process.
- **Traffic Source Segmentation:** Social media drives high traffic volume but converts at a lower rate compared to email, which demonstrates significantly stronger purchase intent.
- **Revenue Metrics:** Analyzed total revenue, buyers, average order value (AOV), revenue per visitor, and revenue per buyer.
- **Time-to-Conversion:** Evaluated the time it takes users to move from the initial visit to a completed purchase.
- **Customer Retention:** Identified an absence of repeat purchases during the observed period, highlighting a major opportunity to improve customer lifetime value (LTV).

## 💡 Strategic Recommendations
1. **Focus on Retention:** Shift focus toward retention strategies rather than redesigning the checkout experience, which is already highly optimized.
2. **Optimize Marketing Spend:** Prioritize high-intent channels like email. Refine social media strategies toward retargeting rather than broad top-of-funnel traffic acquisition.
3. **Monitor CAC:** Ensure customer acquisition costs (CAC) remain profitable relative to the Average Order Value (AOV).

## 🛠️ Tech Stack
- **Database / Data Warehouse:** Google BigQuery
- **Language:** Advanced SQL
- **Skills Demonstrated:** Funnel Modeling, Revenue Analysis, Marketing Performance Evaluation, Data-Driven Business Strategy

## 📂 Repository Structure
- `sql/`: Contains all the SQL scripts used to query Google BigQuery.
  - `conversion_rates_through_funnel.sql`
  - `define_sales_funnel_stages.sql`
  - `funnel_by_source.sql`
  - `funnel_counts_last_30_days.sql`
  - `revenue_funnel_analysis.sql`
  - `time_to_conversion_analysis.sql`
