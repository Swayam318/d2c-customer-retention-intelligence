# ?? Decoding Customer Value: A SQL-Driven Retention Strategy & Founder Intelligence System

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-SQLite%20%7C%20PostgreSQL-orange?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Developer_Mode_(PBIP)-yellow?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](https://github.com/)
[![Domain](https://img.shields.io/badge/Domain-D2C_Retail_%26_E--Commerce-purple?style=for-the-badge)](https://github.com/)

> An end-to-end customer intelligence and retention framework for a US-wide direct-to-consumer (D2C) fashion brand. Analyzed **3,900 customer transactions ($233K+ revenue)** without timestamps or pre-existing loyalty scores to diagnose promotional dependency, build a customer value pyramid, and design a high-margin retention strategy.

---

## ?? Table of Contents

- [Executive Summary](#-executive-summary)
- [Key Strategic Insights](#-key-strategic-insights)
- [Power BI Founder Dashboard](#-power-bi-founder-dashboard)
- [Analytical Framework & Feature Engineering](#-analytical-framework--feature-engineering)
- [SQL Segmentation & Business Query Layer](#-sql-segmentation--business-query-layer)
- [Promo Sunset Playbook & Strategy](#-promo-sunset-playbook--strategy)
- [Ideal Customer Profile (ICP)](#-ideal-customer-profile-icp)
- [Repository Structure](#-repository-structure)
- [Quickstart & Reproduction Guide](#-quickstart--reproduction-guide)
- [Deliverables Mapping](#-deliverables-mapping)

---

## ?? Executive Summary

### The Core Problem
A fast-growing D2C fashion brand with 3,900 customers across all 50 US states lacked structured customer intelligence. Promotional campaigns were executed reactively without knowing whether discounts were driving sustainable loyalty or merely funding one-time bargain hunters.

### The Central Finding
The business has cultivated an exceptionally valuable core of organic loyalists, but is **fundamentally over-discounting to them**. Top-tier customers are willing to buy at full price, yet **42.9% of Diamond-tier sales are subsidized by promotions**?virtually identical to the discount rate of bottom-tier Bronze buyers (41.6%).

```
??????????????????????????????????????????????????????????????????????????????????????????
?                                STRATEGIC IMPLICATION                                   ?
?  The brand is giving away margin on guaranteed sales. A phased promotional sunset plan ?
?  reclaims ~$20,000+ in annual profit without damaging customer lifetime value (CLV).  ?
??????????????????????????????????????????????????????????????????????????????????????????
```

---

## ?? Key Strategic Insights

| Metric / Dimension | Finding | Strategic Action |
|---|---|---|
| **Margin Inefficiency** | **42.9% of Diamond Tier** ($83.79 AOV, 41.4 past orders) uses discounts | Immediately exclude Diamond Organic cohort from site-wide promo blasts |
| **Customer Stratification** | Top **15% (Diamond)** drives 23%+ revenue with 4x the tenure of Bronze | Shift marketing focus from discounting to VIP tier experiences |
| **Geographic Opportunity** | **Alaska, Arizona, Virginia** show high spend ($63?$68) + low promo score (<1.2) | Reallocate ad spend away from promo-heavy states (PA, WV) to Priority Expand states |
| **Category Funnel** | **Clothing & Accessories** drive 70%+ repeat volume; **Outerwear** serves as entry point | Use Accessories for cross-selling; preserve full price on Core Apparel |
| **Organic Loyalty Signal** | **461 pure organic loyalists (Loyalty A)** generate steady full-price revenue | Target lookalikes matching this exact 26?35 Core Millennial profile |

---

## ??? Power BI Founder Dashboard

A modular, four-panel executive dashboard built in Power BI Developer Mode (`.pbip` / `.pbir`) to provide clear visual intelligence for non-technical leadership.

### Panel 1: Customer Pyramid (Value Distribution)
*Visualizes customer volume, revenue contribution, composite score, and tenure across Diamond, Gold, Silver, and Bronze tiers.*
![Customer Pyramid](assets/dashboard_previews/01_customer_pyramid.png)

---

### Panel 2: Promo Dependency vs. Organic Loyalty
*Plots promotional reliance by customer value tier, age cohort, and purchase cadence to distinguish genuine brand pull from deal addiction.*
![Promo vs Organic Loyalty](assets/dashboard_previews/02_promo_vs_organic_loyalty.png)

---

### Panel 3: Category Funnel (Entry vs. Retention)
*Examines historical purchase depth and promo scores by category to identify entry-point products versus long-term retention drivers.*
![Category Funnel](assets/dashboard_previews/03_category_funnel.png)

---

### Panel 4: Geographic Opportunity Map
*Evaluates average spend per state against promo dependency scores to identify regional brand pull and discount-driven strongholds.*
![Geographic Opportunity](assets/dashboard_previews/04_geographic_opportunity.png)

---

## ?? Analytical Framework & Feature Engineering

Because the raw dataset contained no timestamps, churn labels, or loyalty scores, **16 analytical features** were systematically constructed in Python:

```mermaid
flowchart LR
    A[Raw Data<br/>18 Fields] --> B[Data Cleaning<br/>& Null Auditing]
    B --> C[Feature Scaling<br/>MinMaxScaler]
    C --> D[Composite Value Index<br/>Weighted RFM + CSAT]
    D --> E[Value Tiers<br/>Diamond / Gold / Silver / Bronze]
    D --> F[Promo Dependency Score<br/>0 to 3 Scale]
    D --> G[Dual Loyalty Definitions<br/>Loyalty A vs. Loyalty B]
```

### 1. Multi-Objective Composite Value Score
$$	ext{Composite Score} = 0.35 	imes 	ext{Spend}_{	ext{norm}} + 0.40 	imes 	ext{Tenure}_{	ext{norm}} + 0.15 	imes 	ext{CSAT}_{	ext{norm}} + 0.10 	imes 	ext{Cadence}_{	ext{norm}}$$

- **Diamond Tier ($\ge 85	ext{th}$ percentile):** 585 customers (15.0%) | Avg Spend: **$83.79** | Avg Previous Orders: **41.4**
- **Gold Tier ($50	ext{th}?85	ext{th}$ percentile):** 1,365 customers (35.0%) | Avg Spend: **$66.31** | Avg Previous Orders: **30.8**
- **Silver Tier ($25	ext{th}?50	ext{th}$ percentile):** 975 customers (25.0%) | Avg Spend: **$55.66** | Avg Previous Orders: **21.3**
- **Bronze Tier ($< 25	ext{th}$ percentile):** 975 customers (25.0%) | Avg Spend: **$40.29** | Avg Previous Orders: **12.2**

### 2. Dual Loyalty Formulation & Comparison
- **Loyalty A (Strict Organic):** Tenure $\ge$ Median AND High Cadence (Weekly/Bi-Weekly) AND Zero Promos AND Zero Discounts.
  - *Result:* **461 customers (11.8%)** ? Purest brand pull, zero incentive needed.
- **Loyalty B (Value-Based):** Composite Score $\ge 60	ext{th}$ percentile AND Tenure $\ge$ Median.
  - *Result:* **1,307 customers (33.5%)** ? High commercial value, but occasionally utilizes promo codes.

---

## ??? SQL Segmentation & Business Query Layer

The query suite in [`sql/all_queries.sql`](sql/all_queries.sql) answers the 5 core strategic questions using clean, modular CTEs and window functions:

1. **Q1: Customer Stratification & Promo Inefficiency:** Distribution of value tiers, margin contribution, and discount utilization across tiers.
2. **Q2: Category & Season Lifecycle Matrix:** Identifying entry-point categories (Outerwear) vs. retention engines (Clothing/Accessories).
3. **Q3: Geographic 2?2 Opportunity Classification:**
   - *Priority Expand (High Spend + Organic Demand):* Alaska, Arizona, Virginia, Tennessee, Texas, Illinois.
   - *Promo-Dependent Stronghold (High Spend + High Promo):* Pennsylvania, West Virginia, Nevada, Washington.
   - *Emerging Organic (Low Volume + Organic):* Alabama, Georgia, Louisiana, Vermont, Maine.
   - *Low Priority (Low Spend + High Promo):* South Carolina, Missouri, Wisconsin, Florida.
4. **Q4: Operational & Fulfillment Preferences:** Payment gateway breakdown and shipping choices by loyalty status.
5. **Q5: Granular ICP Profile Extraction:** Raw data extraction for the Diamond $\cap$ Loyalty A customer intersection.

---

## ?? Promo Sunset Playbook & Strategy

A structured, 5-phase operational roadmap to safely eliminate discount dependency while safeguarding volume:

| Target Segment | Criteria / Definition | Size | Action | Timeline | Trade-Off & Risk | 90-Day Guardrail Metric |
|---|---|---|---|---|---|---|
| **1. Diamond Organic** | Diamond Tier + Promo Score = 0 | 220 | Immediate complete discount removal | Month 1 | Low risk; customer has 0 promo history | Zero drop in 90-day purchase frequency |
| **2. Gold Low-Promo** | Gold Tier + Promo Score $\le$ 1 | 776 | Reduce promo frequency by 50% | Months 2?3 | Minor cart friction; protects margins | Conversion rate drop $< 5\%$ |
| **3. Gold High-Promo** | Gold Tier + Promo Score $\ge$ 2 | 589 | Replace %-off discounts with milestone rewards (e.g. Spend $150 get $20) | Months 3?5 | High volume risk if done abruptly | Total revenue retention within 10% |
| **4. Silver High-Promo** | Silver Tier + Promo Score = 3 | 196 | Compress discount depth (20% $	o$ 10%) | Months 4?6 | Moderate churn risk among bargain-seekers | Promo redemption elasticity |
| **5. Bronze All** | Bronze Tier | 975 | Zero outbound discount investment | Ongoing | Low margin risk; allow natural attrition | Margin contribution share |

---

## ?? Ideal Customer Profile (ICP)

```
??????????????????????????????????????????????????????????????????????????????????????????????????
? PROFILE: "THE CORE LOYALIST"                                                                   ?
??????????????????????????????????????????????????????????????????????????????????????????????????
? ? Demographics: Core Millennial (Age 26?35, Median 28) | Gender: Skews Female (2:1 ratio)     ?
? ? Economics: Average Order Value $81.60 | 42.4 Average Previous Transactions                   ?
? ? Behavior: Weekly to Bi-Weekly Purchase Cadence | Prefers Clothing & Accessories              ?
? ? Fulfillment & Pay: Prefers Free/Express Shipping | Cash & Credit Card Checkout               ?
? ? Promo Profile: Promo Dependency Score = 0 (100% Full-Price Organic Buyer)                    ?
? ? Satisfaction: 4.2+ Average CSAT Rating (100% Satisfaction Benchmark)                         ?
?                                                                                                ?
? ACQUISITION LEVERS:                                                                            ?
? 1. Meta / TikTok 1% Lookalike Audiences seeded exclusively with promo-free Diamond buyers.     ?
? 2. Value-led ad creatives emphasizing "Express Delivery & Craftsmanship" over "% Off Sales".  ?
? 3. Targeted Accessories onboarding bundles for initial demographic conversion.                 ?
??????????????????????????????????????????????????????????????????????????????????????????????????
```

---

## ?? Repository Structure

```
??? README.md                                  <- Executive project showcase & documentation
??? requirements.txt                           <- Python dependencies
??? .gitignore                                 <- Standard ignore rules (Python, Power BI, OS)
?
??? data/
?   ??? raw/
?   ?   ??? Dataset.csv                        <- Original raw transactional dataset (3,900 rows)
?   ??? processed/
?   ?   ??? cleaned_data.csv                   <- Standardized snake_case dataset
?   ?   ??? customer_features.csv              <- 34-column engineered customer dataset
?   ??? data_dictionary.md                     <- Comprehensive data dictionary & schema
?
??? src/
?   ??? feature_engineering.py                 <- Python ETL, scaling, composite scoring, & tiers
?   ??? build_dashboard.py                     <- Automated PBIR visual container generator
?
??? sql/
?   ??? all_queries.sql                        <- Complete 5-query SQL segmentation suite
?   ??? run_queries.py                         <- SQLite execution engine for query pipeline
?   ??? results/
?       ??? q1_loyalty_tiers.csv               <- Q1: Tier distribution & promo rates
?       ??? q2_category_season.csv             <- Q2: Category & season tenure matrix
?       ??? q3_geography.csv                   <- Q3: State-by-state 2x2 opportunity tiers
?       ??? q4_payment_shipping.csv            <- Q4: Payment & fulfillment preferences
?       ??? q5_ideal_customer.csv              <- Q5: Raw Diamond + Loyalty A customer extract
?
??? powerbi/
?   ??? dashboard.pbip                         <- Power BI Project file (Developer Mode)
?   ??? fix_paths.py                           <- One-click utility to re-bind data paths
?   ??? dashboard.Report/                      <- PBIR Report definition (pages, visuals, layouts)
?   ??? dashboard.SemanticModel/               <- TMDL semantic model & DAX measure definitions
?   ??? Data/
?       ??? Dataset.csv                        <- Local dataset copy for report binding
?       ??? customer_features.csv              <- Local engineered features for report binding
?
??? docs/
?   ??? executive_summary.md                   <- 1-page executive summary for leadership
?   ??? retention_playbook.md                  <- Full Promo Sunset Plan & ICP Playbook
?   ??? engineered_features_documentation.md   <- In-depth technical feature justification
?   ??? loyalty_comparison.md                  <- Definition A vs. B quantitative evaluation
?   ??? sql_summary_findings.md                <- Plain-language SQL analytical report
?   ??? problem_statement.md                   <- Original business problem statement
?
??? assets/
    ??? dashboard_previews/                    <- High-resolution dashboard screenshots
        ??? 01_customer_pyramid.png
        ??? 02_promo_vs_organic_loyalty.png
        ??? 03_category_funnel.png
        ??? 04_geographic_opportunity.png
```

---

## ?? Quickstart & Reproduction Guide

### 1. Environment Setup
```bash
# Clone the repository
git clone https://github.com/your-username/d2c-customer-retention-intelligence.git
cd d2c-customer-retention-intelligence

# Install dependencies
pip install -r requirements.txt
```

### 2. Run Data Cleaning & Feature Engineering
```bash
python src/feature_engineering.py
```
*Processes `data/raw/Dataset.csv` and outputs `data/processed/customer_features.csv`.*

### 3. Run SQL Segmentation Suite
```bash
python sql/run_queries.py
```
*Creates an in-memory SQLite database, runs all 5 analytical queries, and outputs result tables to `sql/results/`.*

### 4. Open Power BI Dashboard
1. Open a terminal in `powerbi/` and run the path stabilizer:
   ```bash
   cd powerbi
   python fix_paths.py
   ```
2. Double-click `dashboard.pbip` to open the report in **Power BI Desktop**.
3. Click **Home $	o$ Refresh** to view the live visuals.

---

## ?? Deliverables Mapping

| Required Deliverable | Repository Location | Description |
|---|---|---|
| **Python Pipeline** | [`src/feature_engineering.py`](src/feature_engineering.py) | Cleaned dataset + engineered features (promo score, value tiers, satisfaction flags) |
| **SQL Suite** | [`sql/all_queries.sql`](sql/all_queries.sql) | Comprehensive queries answering all 5 core business questions |
| **Power BI Dashboard** | [`powerbi/dashboard.pbip`](powerbi/dashboard.pbip) | 4-panel interactive founder dashboard in PBIP/PBIR format |
| **Retention Playbook** | [`docs/retention_playbook.md`](docs/retention_playbook.md) | Promo sunset schedule + Ideal Customer Profile (ICP) |
| **Executive Summary** | [`docs/executive_summary.md`](docs/executive_summary.md) | 1-page executive briefing for founders & leadership |
| **Feature Documentation** | [`docs/engineered_features_documentation.md`](docs/engineered_features_documentation.md) | In-depth justification of all 16 engineered features |

---

## ?? Author

- **Data Analytics & Strategy:** D2C Customer Intelligence Project
- **Tools Used:** Python (Pandas, Scikit-Learn), SQL (SQLite / PostgreSQL), Power BI (PBIP/TMDL/DAX), Git / Markdown
