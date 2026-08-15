# D2C Customer Intelligence & Retention Strategy

## Project Overview
This project analyzes transactional and behavioral data (3,900 customers, ~$233,000 revenue) for a US direct-to-consumer (D2C) fashion brand across Clothing, Accessories, Footwear, and Outerwear.

The primary objective was diagnosing whether sales volume is driven by genuine, organic brand loyalty or by continuous discounting, and designing an actionable retention framework to protect profit margins without hurting sales volume.

---

### Core Business Problem
The brand possessed historical transaction records but no structured customer intelligence:
- The dataset contained **no timestamps, no loyalty scores, and no churn labels**.
- Management was executing blanket promotional discounts across all customer cohorts.
- The business could not distinguish high-value organic buyers from discount-dependent bargain hunters.

### Key Finding
The analysis uncovered a major margin leak:
- **42.9% of top-tier (Diamond) customers** ($83.79 average spend, 41.4 average past purchases) were receiving discounts.
- This discount utilization rate was virtually identical to the bottom-tier (Bronze) customer base (41.6%).
- The brand was unnecessarily subsidizing purchases from customers who already demonstrated strong organic willingness to buy at full price.
- Implementing a targeted promotional sunset plan can reclaim **~$20,000+ in lost margin** while preserving core retention.

---

## Architecture & Tech Stack

```
[Raw Data] -> [Python ETL & Feature Engineering] -> [SQLite Analysis & Segmentation] -> [Power BI Founder Dashboard]
                     |                                       |                                    |
            MinMax Normalization                    5 Core Business Queries                4 Modular Panels
           Composite Value Scoring                  Geographic 2x2 Matrix                PBIP / PBIR Developer Mode
           Dual Loyalty Definitions                 Segment Cross-tabs                  Implicit Measure Binding
```

- **Data Processing & Feature Engineering:** Python (`pandas`, `numpy`, `scikit-learn`)
- **Query & Segmentation Layer:** SQL (`SQLite`) with window functions and CTEs
- **Executive Dashboard:** Power BI Desktop (`.pbip` / `.pbir` developer format) with TMDL semantic models
- **Strategic Deliverables:** Promo Sunset Playbook, Ideal Customer Profile (ICP), and Executive Summary

---

## Executive Dashboard (Power BI)

The Power BI dashboard is structured as a 4-panel executive intelligence system:

### 1. Customer Value Pyramid
Stratifies the customer base into 4 tiers (Diamond, Gold, Silver, Bronze) based on composite value score, showing customer count, revenue share, average spend, and repeat purchase depth.

![Customer Pyramid](assets/dashboard_previews/01_customer_pyramid.png)

---

### 2. Promo Dependency vs. Organic Loyalty
Plots promotional reliance by customer value tier, purchase frequency, and age cohort to identify which segments need incentives and which buy organically.

![Promo vs Organic Loyalty](assets/dashboard_previews/02_promo_vs_organic_loyalty.png)

---

### 3. Category Funnel (Entry-Point vs. Retention)
Analyzes average previous purchase count and promo sensitivity per product category to identify acquisition products versus long-term retention drivers.

![Category Funnel](assets/dashboard_previews/03_category_funnel.png)

---

### 4. Geographic Opportunity Matrix
Evaluates state-level average spend against promo dependency to uncover regional brand pull versus discount-driven strongholds across all 50 states.

![Geographic Opportunity](assets/dashboard_previews/04_geographic_opportunity.png)

---

## Methodology & Feature Engineering

Because standard CLV and churn models rely on time-series timestamps, 16 features were engineered to capture customer value, engagement cadence, satisfaction, and promo sensitivity from available transactional signals.

### 1. Composite Customer Value Score
To quantify overall customer worth without relying solely on single-order transaction value, a normalized weighted composite index was constructed:

`Composite Score = (0.35 * Spend_norm) + (0.40 * Tenure_norm) + (0.15 * Rating_norm) + (0.10 * Frequency_norm)`

- **Tenure Weight (0.40):** Historical purchase count serves as the primary proxy for long-term customer relationship depth.
- **Spend Weight (0.35):** Direct monetary contribution per transaction.
- **Rating Weight (0.15):** Product satisfaction benchmark (CSAT).
- **Frequency Weight (0.10):** Standardized purchase cadence.

### 2. Customer Value Tiers
- **Diamond (Top 15%, >= 85th percentile):** 585 customers | $83.79 avg spend | 41.4 avg previous purchases | 42.9% discount rate
- **Gold (35%, 50th-85th percentile):** 1,365 customers | $66.31 avg spend | 30.8 avg previous purchases | 43.2% discount rate
- **Silver (25%, 25th-50th percentile):** 975 customers | $55.66 avg spend | 21.3 avg previous purchases | 44.2% discount rate
- **Bronze (Bottom 25%, < 25th percentile):** 975 customers | $40.29 avg spend | 12.2 avg previous purchases | 41.6% discount rate

### 3. Dual Loyalty Definitions
To address the analytical constraint of unobserved churn, two distinct loyalty definitions were modeled and tested:

- **Definition A (Strict Organic Loyalty):** Previous purchases >= median AND frequent purchase cadence (Weekly/Bi-Weekly/Fortnightly) AND zero promo codes AND zero discounts.
  - *Result:* **461 customers (11.8% of base)** -- Represents pure brand equity and baseline demand.
- **Definition B (Value-Based Loyalty):** Composite value score >= 60th percentile AND previous purchases >= median.
  - *Result:* **1,307 customers (33.5% of base)** -- Represents high commercial value, including customers who occasionally use promotions.

---

## SQL Analysis & Strategic Findings

The complete SQL query suite (`sql/all_queries.sql`) answers 5 core business questions:

### 1. Promo Dependency by Tier
Top-tier (Diamond) customers have an average promo score of 1.19, compared to 1.38 for Bronze. While Diamond customers are slightly less promo-dependent on paper, 42.9% still receive active discounts, proving widespread over-subsidization.

### 2. Category Lifecycle Dynamics
- **Clothing & Accessories:** High purchase depth (25.5-25.7 avg past orders) and consistent spend ($59-$60), serving as the primary repeat purchase engine.
- **Outerwear:** Lower repeat frequency; acts primarily as an entry-point category.

### 3. Geographic Opportunity (2x2 Matrix)
States were classified into 4 quadrants based on state-level average spend and promo dependency:
- **Priority Expand (High Spend, Low Promo):** Alaska ($67.60 avg spend, 1.19 promo score), Arizona ($66.55, 1.09), Virginia ($62.88, 1.19), Tennessee ($61.97, 1.09), Texas ($61.19, 1.14), Illinois ($61.05, 1.16).
- **Promo-Dependent Strongholds (High Spend, High Promo):** Pennsylvania ($66.57, 1.31), West Virginia ($63.88, 1.42), Nevada ($63.38, 1.37), Washington ($63.33, 1.37).
- **Emerging Organic (Low Spend, Low Promo):** Alabama, Georgia, Louisiana, Vermont, Maine.
- **Low Priority (Low Spend, High Promo):** South Carolina, Missouri, Wisconsin, Florida.

---

## Retention Playbook: Promo Sunset Strategy

Rather than an arbitrary blanket discount cut, the retention playbook introduces a phased 5-stage rollout tailored by segment:

| Segment | Criteria | Size | Action | Rollout | Risk & Trade-off | Success Metric (90 Days) |
|---|---|---|---|---|---|---|
| **Diamond Organic** | Diamond Tier + Promo Score = 0 | 220 | Immediate complete discount removal | Month 1 | Low risk; customer has 0 promo history | Zero drop in 90-day purchase cadence |
| **Gold Low-Promo** | Gold Tier + Promo Score <= 1 | 776 | Reduce discount marketing cadence by 50% | Months 2-3 | Minor friction; protects gross margin | Conversion rate drop < 5% |
| **Gold High-Promo** | Gold Tier + Promo Score >= 2 | 589 | Replace blanket % discounts with milestone spend thresholds (e.g., Spend $150, get $20) | Months 3-5 | Volume drop if rolled out too fast | Maintain total segment revenue within 10% |
| **Silver High-Promo** | Silver Tier + Promo Score = 3 | 196 | Compress discount depth from 20% to 10% | Months 4-6 | Moderate churn risk among deal-seekers | Promo redemption elasticity |
| **Bronze** | Bottom 25% | 975 | Zero outbound promo targeting; allow natural attrition | Ongoing | Low margin risk | Maintain margin contribution share |

---

## Ideal Customer Profile (ICP)

### Profile: "The Core Loyalist"
- **Demographics:** Core Millennial (Age 26-35, median 28), skewing Female (~2:1).
- **Purchasing Behavior:** Average spend of $81.60 per order, 42.4 average past purchases, Weekly to Bi-Weekly cadence.
- **Category Preference:** Primary focus on Clothing and Accessories.
- **Fulfillment & Payment:** Prefers Free Shipping and Express delivery; pays predominantly via Credit Card and Cash.
- **Promo Sensitivity:** Zero promo code redemption (100% full-price buyer).
- **Satisfaction:** 4.2+ average review rating (100% satisfaction benchmark).

### Acquisition Strategy
1. **Lookalike Seeding:** Create 1% lookalike audiences on Meta and TikTok seeded exclusively with the top 300 promo-independent Diamond customers.
2. **Value-Led Messaging:** Test ad creatives highlighting product craftsmanship, fit, and fast shipping rather than discount percentages.
3. **Targeted Onboarding:** Use Accessories bundles as introductory products to convert new Core Millennial prospects into repeat apparel buyers.

---

## Repository Structure

```
.
|-- README.md                                  # Main project documentation and overview
|-- requirements.txt                           # Python dependencies (pandas, numpy, scikit-learn)
|-- .gitignore                                 # Git ignore rules for cache and temporary files
|
|-- data/
|   |-- raw/
|   |   `-- Dataset.csv                        # Raw transactional dataset (3,900 rows)
|   |-- processed/
|   |   |-- cleaned_data.csv                   # Cleaned, standardized snake_case dataset
|   |   `-- customer_features.csv              # 34-column dataset with all engineered features
|   `-- data_dictionary.md                     # Comprehensive data dictionary and schema reference
|
|-- src/
|   |-- feature_engineering.py                 # Data cleaning, scaling, and feature engineering ETL
|   `-- build_dashboard.py                     # Programmatic PBIR visual generator
|
|-- sql/
|   |-- all_queries.sql                        # Full SQL query suite answering all 5 business questions
|   |-- run_queries.py                         # SQLite runner script to execute queries and export CSVs
|   `-- results/
|       |-- q1_loyalty_tiers.csv               # Q1: Value tier distribution & discount usage
|       |-- q2_category_season.csv             # Q2: Category and seasonal tenure patterns
|       |-- q3_geography.csv                   # Q3: 50-state 2x2 spend vs. promo matrix
|       |-- q4_payment_shipping.csv            # Q4: Payment methods and shipping choices
|       `-- q5_ideal_customer.csv              # Q5: Raw Diamond + Loyalty A customer extract
|
|-- powerbi/
|   |-- dashboard.pbip                         # Power BI project file (Developer Mode)
|   |-- fix_paths.py                           # Utility script to re-bind local data paths
|   |-- dashboard.Report/                      # Report visual layout and page definitions
|   |-- dashboard.SemanticModel/               # TMDL model definition, tables, and measures
|   `-- Data/
|       |-- Dataset.csv                        # Local data copy for report refresh
|       `-- customer_features.csv              # Local engineered features for report refresh
|
|-- docs/
|   |-- executive_summary.md                   # 1-page executive summary for leadership
|   |-- retention_playbook.md                  # Comprehensive Promo Sunset Plan & ICP Playbook
|   |-- engineered_features_documentation.md   # In-depth technical justification of all 16 features
|   |-- loyalty_comparison.md                  # Detailed Loyalty A vs. B quantitative evaluation
|   |-- sql_summary_findings.md                # Plain-language summary of SQL analysis
|   `-- problem_statement.md                   # Original project challenge and requirements
|
`-- assets/
    `-- dashboard_previews/                    # Dashboard preview screenshots
        |-- 01_customer_pyramid.png
        |-- 02_promo_vs_organic_loyalty.png
        |-- 03_category_funnel.png
        `-- 04_geographic_opportunity.png
```

---

## How to Run & Reproduce

### 1. Set Up Environment
```bash
pip install -r requirements.txt
```

### 2. Run Data Processing & Feature Engineering
```bash
python src/feature_engineering.py
```
*Processes `data/raw/Dataset.csv` and outputs `data/processed/customer_features.csv`.*

### 3. Execute SQL Query Suite
```bash
python sql/run_queries.py
```
*Executes all segmentation queries via SQLite and updates CSV files in `sql/results/`.*

### 4. Open Power BI Dashboard
1. Open a terminal in `powerbi/` and run the path stabilizer:
   ```bash
   cd powerbi
   python fix_paths.py
   ```
2. Double-click `dashboard.pbip` to open the report in **Power BI Desktop**.
3. Click **Home -> Refresh** to load data into all visuals.

---

## Project Deliverables Summary

| Deliverable | Location | Description |
|---|---|---|
| **Python Pipeline** | `src/feature_engineering.py` | ETL, null imputation, scaling, composite scoring, and tier assignment |
| **SQL Analysis** | `sql/all_queries.sql` | 5 structured query modules with CTEs answering core strategic questions |
| **Power BI Dashboard** | `powerbi/dashboard.pbip` | 4-panel founder dashboard built in PBIP/PBIR developer mode |
| **Retention Playbook** | `docs/retention_playbook.md` | Segment-specific Promo Sunset Plan and Ideal Customer Profile (ICP) |
| **Executive Summary** | `docs/executive_summary.md` | 1-page executive summary covering key insights, risks, and actions |
| **Feature Documentation** | `docs/engineered_features_documentation.md` | Detailed business justification and formula for each engineered variable |
