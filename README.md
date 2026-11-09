# CadetX — Heavy Supplier, Inventory & Warehouse Analytics

## Week 8 submission: Customer Behaviour, RFM, Segmentation & Personas, CLV, Retention, Churn, Cohorts, High-Value & At-Risk Customers

Phase 3 (Supplier, Customer & Predictive Analytics), sprint 2 of 3.

## Team

- Odetunde Olumide Temitope — Data Scientist
- Kukoyi Zainab Omotola — Data Analyst
- Nyong Asuabiat — Data Analyst

## What's in this folder

```
week-08/
├── Week8_Customer_Analytics.ipynb   (full analysis, run end to end, outputs included)
├── README.md
├── SPRINT_NOTES_WEEK8.md
└── outputs/
    ├── validation_checks.csv, master_field_checks.csv
    ├── behaviour_group_comparison.csv, category_mix.csv
    ├── customer_rfm.csv, rfm_segments.csv, rfm_persistence.csv, rfm_segment_outcome_window_B.csv
    ├── kmeans_silhouette.csv, segment_profile_tests.csv, segment_personas.csv
    ├── customer_clv.csv, clv_backtest.csv
    ├── retention_by_year.csv, retention_quarterly.csv
    ├── churn_definition_test.csv
    ├── cohort_summary.csv
    ├── customer_concentration.csv, high_value_customers.csv, high_value_by_branch.csv
    ├── at_risk_customers.csv, at_risk_backtest.csv, decline_flag_backtest.csv
    └── charts/ (6 PNG charts)
```

To re-run the notebook, put `sales_transactions.csv` (Week 2 folder) in a `data/` folder next to the notebook, or point `DATA_DIR` at it. `customer_features.csv` is optional and is used only as a tie-out. In Google Colab the notebook switches automatically to the Drive copies (`Cadex/HEAVY_SUPPLIERS_WAREHOUSE PROJECT/week-02/week-02`) and writes outputs to `week-08/outputs` there.

## Ground rules

- Only **Delivered** orders count as sales: 18,033 orders (117,656 lines) from 500 customers. Cancelled orders (1,967 of 20,000) are used only for cancellation rates.
- Revenue = `line_total`, **ex-GST**: Rs 2,295.9 cr (22,958,987,430), tying to the Week 3 baseline. Gross profit = `line_total − quantity × unit_cost`: Rs 495.0 cr, a 21.56% margin, tying to Week 4. GST-inclusive figures are not used.
- Snapshot date 2024-12-31. Orders run 2019-01-01 to 2024-12-31. Currency is INR; 1 cr = 10 million, 1 lakh = 100,000.
- A difference between customer groups counts only if it is significant (p < 0.05) **and** the best-vs-worst gap is at least 25% (the Week 6 rule).
- To tell real patterns from noise, the notebook splits history into **window A** (before 2022) and **window B** (2022 onwards) and checks whether a pattern in A shows up in B.
- The customer-master fields `customer_since`, `last_purchase_date` and `total_purchase_value` are **not used**. They disagree with the orders (see Caveats). Tenure and cohorts use each customer's first delivered order.

## Results

### 1. Purchase behaviour
- Customers order every 59 days on average (median 41), **6.0 orders a year** each. An average order is Rs 12.7 lakh (median Rs 10.1 lakh) with 6.5 lines and 68 units.
- Revenue per customer averages Rs 4.59 cr with little spread (coefficient of variation 0.22). 496 of the 500 customers ordered in every one of the six years, and the other 4 missed a single year.
- Engine (33.0%), Hydraulic (28.4%), Transmission (14.8%) and Undercarriage (13.1%) make up 89% of revenue. Engine is the top category for 323 of 500 customers. The four sales channels are each 24–25%.
- Seasonality is mild: revenue per day runs from 0.96 (June) to 1.04 (July) of average.
- **No customer group behaves differently.** Of 24 comparisons (type, industry, region, branch, payment terms, rating × revenue, orders, order value, cancellation), 2 are significant before correction, none after Bonferroni, and none reach a 25% gap (largest 14.8%). Cancellation is 9.8% of orders, with no more spread between customers than chance gives (p = 0.84).

### 2. RFM
| Segment | Customers | Share of revenue | Revenue per customer (Rs cr) | Orders | Days since last order |
|---|---|---|---|---|---|
| Champions | 94 | 22.6% | 5.5 | 41.7 | 17 |
| Loyal | 46 | 10.6% | 5.3 | 41.5 | 47 |
| Promising | 106 | 18.1% | 3.9 | 32.1 | 16 |
| Core | 54 | 9.5% | 4.0 | 32.4 | 46 |
| At risk, high value | 73 | 17.4% | 5.5 | 40.7 | 102 |
| Lapsing | 127 | 21.8% | 3.9 | 32.2 | 119 |

Scores are quintiles, so segment sizes come from the method. Median recency is 46 days; 172 customers ordered in the last 30 days and 25 have been idle 180 days or more.

**The scores do not last.** Frequency and monetary value agree inside one window (Spearman 0.73) but not across windows (frequency 0.00, monetary −0.02). Segments scored on 2019–2021 differ by only 9% in 2022–2024 revenue (p = 0.32). RFM here describes a period, not a lasting customer trait.

### 3. Segmentation and personas
- k-means finds no clear groups: the best silhouette is 0.34 (k = 3), and k = 2 scores 0.33. Customers form a continuum along frequency and monetary value.
- RFM segments do not differ by customer type, industry, region or branch (chi-square p = 0.06 to 0.92). **Personas therefore describe behaviour only:**
  - *Champions and Loyal:* about 41 orders each, Rs 5.3–5.5 cr, the largest order values (Rs 12.7–13.3 lakh).
  - *Promising and Core:* about 32 orders, Rs 3.9–4.0 cr, and a cancellation rate of 11% against 8–9% for Champions and Loyal.
  - *At risk, high value:* Champions-level spend (Rs 5.5 cr, 41 orders) but 102 days since the last order.
  - *Lapsing:* lower spend (Rs 3.9 cr) and 119 days since the last order.

### 4. Customer lifetime value
- **Historical:** gross profit per customer averages Rs 99.0 lakh over 6 years (range Rs 40.0 to 181.8 lakh); margins by customer sit in a tight 20.7–23.2% band.
- **Projected 5-year CLV** (annual gross profit × discounted expected active years): mean **Rs 62.4 lakh** (Rs 25.2 to 114.5 lakh), Rs 311.9 cr for the whole base. Assumptions: 5-year horizon, 10% discount rate (an assumption, not a data field), observed yearly retention of 99.84%.
- **Back-test:** a customer's own 2019–2021 gross profit predicts their 2022–2024 gross profit with a 35.0% weighted error, worse than the 24.6% from using the plain average for everyone (Spearman −0.03). Customer-level CLV differences are mostly noise. Use the average, or segment averages, for planning.

### 5. Retention
| Year | Active customers | New | Retained from previous year |
|---|---|---|---|
| 2019 | 500 | 500 | — |
| 2020 | 500 | 0 | 100.0% |
| 2021 | 498 | 0 | 99.6% |
| 2022 | 498 | 0 | 99.6% |
| 2023 | 500 | 0 | 100.0% |
| 2024 | 500 | 0 | 100.0% |

- **No customer has been added since 2019.** Revenue per year slipped from Rs 387.0 cr (2019) to Rs 367.8 cr (2024), −5.0%, and revenue per active customer from Rs 77.4 lakh to Rs 73.6 lakh.
- In an average quarter 78% of customers are active (74–82%), and a customer active in one quarter is active in the next 78% of the time. A quiet quarter is normal.
- Order gaps longer than 90 days are 21.4% of gaps, longer than 180 days 4.7%, and longer than 365 days 0.2%.

### 6. Churn
No churn flag exists, so definitions were tested against history.
- **No customer has been idle for 12 months.** 115 are idle 90 days or more and 25 are idle 180 days or more (5.0% of customers, 4.6% of revenue).
- Of past lapses of 180+ days, 97% ended with the customer ordering again (the rest are the 25 still open). The return share is 97–100% at every threshold from 60 to 365 days, so being idle longer does not make a return less likely.
- Churn is therefore reported as a **watch-list**, not as lost customers.

### 7. Cohorts
By first-order quarter: 2019 Q1 382 customers, Q2 87, Q3 23, Q4 8. **Every customer first ordered in 2019**, so there is one acquisition year. Revenue per customer in 2020–2024 differs by 21% between cohorts (p = 0.03), under the 25% rule. Later cohorts earn more per year, but the groups are small, and customers who order more often tend to place their first order earlier (Spearman −0.18 between first-order date and order count), so this is most likely selection, not a real cohort effect.

### 8. High-value customers
- The top 10% (50 customers) earn **14.3% of revenue** and the top 20% earn 26.6% (Gini 0.125). Revenue is far flatter than an 80/20 pattern.
- The group earns Rs 6.58 cr per customer against Rs 4.37 cr for the rest (1.5×), with 45.4 orders against 35.0 and the same margin (21.4% vs 21.6%).
- **It is not a stable group.** Of the top 50 in 2019–2021 and the top 50 in 2022–2024, 6 overlap against 5 expected by chance (p = 0.38). 24 customers are in the overall top 50 and the top 20% in both windows (`stable_high_value` in `high_value_customers.csv`).
- One tilt: **Delhi holds 16 of the 50 against 7.1 expected** (9 and 10 in the two windows' top 50s). Delhi's average revenue per customer is only 9% above the other branches, below the 25% rule.

### 9. At-risk customers
A customer is **overdue** if the days since their last order are at least twice their own average gap between orders.
- **65 customers** are overdue (13% of customers, 12.8% of gross profit, Rs 10.6 cr a year). Their last order was 97 to 358 days ago (median 163); 25 are idle 180+ days. 37 are in the Lapsing segment and 28 in At risk, high value. `at_risk_customers.csv` lists them ranked by annual gross profit.
- **The flag does not predict returns.** In 22,991 historical customer-snapshots, flagged customers ordered within 90 days 76.9% of the time against 77.6% for the rest (p = 0.39). The list is a contact list ranked by value at stake, not a churn prediction.
- A 25% one-year revenue drop was also tested. It hits 36% of customers in an average year, and flagged customers earn the same as everyone else the next year (+1.2%, p = 0.20 to 0.91). It is chance variation, so it is shown for information and not used for the list.

## Caveats

- **Near-uniform data.** Customers resemble each other on spend, frequency, retention, cancellation and mix, and a customer's behaviour in one period does not predict the next. The analysis reports this instead of manufacturing differences.
- **Customer-master fields are unreliable.** `customer_since` is on or before the first order for only 208 of 500 customers; `last_purchase_date` equals the last order for 1 customer; `total_purchase_value` sums to Rs 124.0 cr against Rs 2,295.9 cr delivered revenue. Orders are the source of truth.
- **Closed customer base.** All 500 customers first ordered in 2019 and none were added later, so acquisition, new-customer cohorts and true churn cannot be studied from this file.
- **CLV assumptions.** The 5-year horizon and 10% discount rate are assumptions. The projection assumes each customer repeats their own average, which the back-test shows is no better than the network average.
- **Credit fields.** `credit_limit` and `current_balance` come from the master table and are not validated; `credit_util_master` in the at-risk list is shown for information only.
- **Window split.** The A/B split at 2022-01-01 is a convention; the main conclusions hold across the yearly checks (adjacent-year correlation of customer revenue is −0.05 to 0.06).
