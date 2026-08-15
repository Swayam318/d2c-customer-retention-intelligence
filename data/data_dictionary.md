# Data Dictionary & Schema Specification

This document provides a comprehensive reference for both the raw transactional dataset and the 34 engineered customer intelligence features.

---

## 1. Raw Transactional Data (`data/raw/Dataset.csv`)

| Column Name | Data Type | Description | Example Values |
|---|---|---|---|
| `Customer ID` | Integer | Unique identifier for each customer | `1, 2, 3, ...` |
| `Age` | Integer | Customer age in years | `18 to 70` |
| `Gender` | String | Customer biological gender | `Male`, `Female` |
| `Item Purchased` | String | Specific item purchased | `Blouse`, `Sweater`, `Jeans`, `Handbag` |
| `Category` | String | High-level product category | `Clothing`, `Accessories`, `Footwear`, `Outerwear` |
| `Purchase Amount (USD)` | Integer | Transaction monetary value in USD | `20 to 100` |
| `Location` | String | US State where customer is located | `California`, `New York`, `Alaska`, etc. |
| `Size` | String | Item size specification | `S`, `M`, `L`, `XL` |
| `Color` | String | Item color | `Olive`, `Teal`, `Silver`, `Blue`, etc. |
| `Season` | String | Season when purchase occurred | `Spring`, `Summer`, `Fall`, `Winter` |
| `Review Rating` | Float | Product review score (1.0 to 5.0 scale) | `3.7`, `4.2`, `5.0` (missing values imputed) |
| `Subscription Status` | String | Whether customer is an active subscriber | `Yes`, `No` |
| `Shipping Type` | String | Delivery method selected | `Free Shipping`, `Express`, `2-Day Shipping`, `Standard` |
| `Discount Applied` | String | Whether a discount was applied at checkout | `Yes`, `No` |
| `Promo Code Used` | String | Whether a promo code was redeemed | `Yes`, `No` |
| `Previous Purchases` | Integer | Total number of past transactions by customer | `1 to 50` |
| `Payment Method` | String | Payment gateway/method used | `Credit Card`, `PayPal`, `Cash`, `Venmo`, `Debit Card` |
| `Frequency of Purchases` | String | Purchase cadence | `Weekly`, `Bi-Weekly`, `Monthly`, `Quarterly`, `Annually` |

---

## 2. Processed & Engineered Dataset (`data/processed/customer_features.csv`)

In addition to standardized `snake_case` raw fields, the following 16 analytical features are engineered:

| Engineered Feature | Data Type | Formulation / Logic | Business Purpose |
|---|---|---|---|
| `rating_was_null` | Binary (0/1) | `1` if original review rating was missing before median imputation | Preserves data quality audit trail |
| `freq_promo_flag` | Binary (0/1) | `1` if frequency is Quarterly/Annually, `0` for frequent buyers | Identifies deal-seeker cadence |
| `promo_dependency_score` | Integer (0?3) | `(discount==Yes) + (promo==Yes) + freq_promo_flag` | Quantifies promotional reliance (0=Organic to 3=Addicted) |
| `frequency_score` | Float (1?6) | Ordinal mapping: Weekly=6, Bi-Weekly=5, ..., Annually=1 | Converts categorical cadence to numeric scale |
| `norm_purchase_amount` | Float [0,1] | MinMax scaling of `purchase_amount_usd` | Pre-scaling for balanced composite scoring |
| `norm_previous_purchases` | Float [0,1] | MinMax scaling of `previous_purchases` | Pre-scaling for tenure weighting |
| `norm_review_rating` | Float [0,1] | MinMax scaling of `review_rating` | Pre-scaling for satisfaction weighting |
| `norm_frequency_score` | Float [0,1] | MinMax scaling of `frequency_score` | Pre-scaling for engagement cadence |
| `composite_score` | Float [0,1] | `0.35*Spend + 0.40*Tenure + 0.15*Rating + 0.10*Freq` | Holistic Customer Lifetime Value (CLV) index |
| `value_tier` | Categorical | Percentile cuts: `Diamond (p85+)`, `Gold (p50-85)`, `Silver (p25-50)`, `Bronze (<p25)` | Customer Value Pyramid stratification |
| `satisfaction_flag` | Binary (0/1) | `1` if `review_rating >= 4.0`, else `0` | Binary CSAT benchmark for satisfied cohorts |
| `loyalty_a` | Binary (0/1) | `Tenure >= Median & High Freq & Promo==No & Discount==No` | **Definition A:** Strict organic loyalty |
| `loyalty_b` | Binary (0/1) | `Composite Score >= 60th Percentile & Tenure >= Median` | **Definition B:** Value-based loyalty |
| `frequency_numeric` | Float (1?6) | Alias for numeric frequency index | Facilitates rapid aggregation in SQL/BI |
| `is_subscriber` | Binary (0/1) | `1` if `subscription_status == Yes`, else `0` | Facilitates numeric subscription rate aggregation |
| `age_bracket` | Categorical | `Young Adult (<=25)`, `Core Millennial (26-35)`, `Older Millennial (36-45)`, `Gen X (46-59)`, `Senior (60+)` | Demographic life-stage segmentation |
