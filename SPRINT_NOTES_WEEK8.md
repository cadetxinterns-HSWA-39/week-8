# Sprint Notes — Week 8

## Team

- Odetunde Olumide Temitope — Data Scientist
- Kukoyi Zainab Omotola — Data Analyst
- Nyong Asuabiat — Data Analyst

**Scrum Master this week:** _(to be filled in by the team)_

**Sprint scope:** Customer Purchase Behaviour, RFM Analysis, Customer Segmentation & Personas, Customer Lifetime Value, Customer Retention, Customer Churn, Customer Cohorts, High-Value Customer Identification, At-Risk Customer Identification

## What was completed

- Built `Week8_Customer_Analytics.ipynb`, run end to end, producing 23 result tables and six charts, with nine data validation checks (all pass), including ties to the Week 3 revenue baseline, the Week 4 margin and `customer_features.csv`.
- Measured purchase behaviour for 500 customers and tested 24 group comparisons against the Week 6 rule.
- Scored every customer on RFM, built six segments, and tested whether the scores carry from 2019–2021 into 2022–2024.
- Tested for natural clusters (k-means, k = 2 to 8) and for differences in who the segments are.
- Estimated historical and projected 5-year CLV and back-tested it against a plain average.
- Measured yearly and quarterly retention, tested six churn definitions against history, built first-order cohorts, and measured revenue concentration.
- Identified high-value customers and an overdue watch-list of 65 customers, back-testing the overdue rule on 22,991 customer-snapshots.

## Decisions made

- Only Delivered orders are sales. Revenue is ex-GST `line_total`, gross profit is `line_total − quantity × unit_cost`, and the snapshot date is 2024-12-31.
- Customer behaviour is measured from the orders, not from the customer-master fields `customer_since`, `last_purchase_date` and `total_purchase_value`, because they disagree with the orders.
- Cohorts use the first delivered order.
- A group difference is flagged only if it is significant (p < 0.05) and the gap is at least 25%, as in Weeks 6–7.
- Every pattern is checked across two windows (before and from 2022) before it is called a customer trait.
- CLV uses a 5-year horizon and a 10% discount rate (assumptions); a lifetime without a horizon cap would be meaningless at 99.8% retention.
- Churn is reported as a watch-list ranked by gross profit at stake, not as a prediction, because the back-test shows the overdue flag does not change the chance of ordering.
- A one-year revenue drop is not used to flag customers, because it is chance variation (36% of customers hit it in an average year, with no effect on the following year).

## Findings

- Customers are very alike: revenue per customer Rs 4.59 cr (coefficient of variation 0.22), six orders a year each, and the top 10% earn only 14.3% of revenue.
- No customer group differs on revenue, frequency, order value or cancellation (0 of 24 comparisons pass the rule; largest gap 14.8%).
- RFM scores describe a period, not a lasting trait: frequency and monetary value do not carry from 2019–2021 into 2022–2024 (correlations 0.00 and −0.02), and segments differ by only 9% in the next window.
- There are no natural customer clusters (silhouette 0.34), and segments do not differ by type, industry, region or branch, so personas are behavioural only.
- A customer's own history predicts future gross profit worse than the average (35% error vs 25%), so CLV should be planned on the average of Rs 62 lakh over 5 years (gross profit).
- Retention is 99.6–100%, but **no customer has been added since 2019** and revenue fell 5.0% from 2019 to 2024 (Rs 387.0 cr to Rs 367.8 cr).
- No customer has been idle for 12 months; 25 are idle 180+ days, and 97% of past long lapses ended with an order.
- Delhi is over-represented among the top 50 customers (16 against 7.1 expected), though its average revenue per customer is only 9% above the other branches.
- The customer-master fields are not reliable: `total_purchase_value` sums to Rs 124.0 cr against Rs 2,295.9 cr of delivered revenue.

## Open items

- The customer-master fields (`customer_since`, `last_purchase_date`, `total_purchase_value`) should be corrected or removed at source. Confirm with the data owner how they were produced.
- The absence of any new customer after 2019 should be confirmed: is the customer file a fixed list, or has acquisition really stopped?
- Customer-level credit fields (`credit_limit`, `current_balance`) are unvalidated and no payment dates are in the sales file, so payment behaviour could not be analysed.
- Delhi's concentration of high-value customers is a small tilt and should be monitored.

## Next steps

Week 9: Forecasting & Predictive Analytics (product demand forecasting, stockout risk, reorder points and safety stock), using the supplier lead-time profile from Week 7 and the customer order rhythm from this week.
