# D2C Customer Retention Playbook

## Section A — Promo Sunset Plan

The goal of this plan is to safely transition the brand away from a high-discount dependency model toward organic, loyalty-driven revenue. Over 40% of even our top-tier Diamond customers currently use discounts. This suggests that we are over-subsidizing sales that would have happened organically. 

### The Sunset Table

| Segment | Definition | Size (approx) | Action | Timeline | Risk | Success Metric |
|---|---|---|---|---|---|---|
| **Diamond Organic** | Diamond tier + promo score = 0 | 220 customers | Remove discounts immediately | Month 1 | Low — these customers don't need discounts | No drop in purchase frequency in 90 days |
| **Gold Low-Promo** | Gold tier + promo score ≤ 1 | 776 customers | Reduce discount frequency by 50% | Months 2–3 | Medium — some may shift to Silver | <5% drop in conversion rate |
| **Gold High-Promo** | Gold tier + promo score ≥ 2 | 589 customers | Replace blanket discounts with earned rewards (milestone-based) | Months 3–5 | High — revenue risk if done abruptly | Maintain revenue within 10%; watch for tier migration |
| **Silver + High-Promo** | Silver tier + promo score = 3 | 196 customers | Reduce discount depth (e.g., 20% → 10%) before removing | Months 4–6 | Medium-High — may churn | Track whether they accept reduced discount or disappear |
| **Bronze All** | Bronze tier, any promo score | 975 customers | Do not invest in discounts; let attrition happen naturally | Ongoing | Low — low revenue concentration | Monitor revenue share; should not exceed current level |

### Action Narrative Per Segment

#### 1. Diamond Organic
- **Why this segment specifically:** These 220 customers score highly on spend and frequency and have a zero promo-dependency score. They represent pure brand pull.
- **The trigger behaviour:** Discount access is removed entirely for this group on their next site visit. 
- **The rollout mechanism:** Silent exclusion via checkout targeting—promo codes simply will not be sent to these emails anymore.
- **The trade-off:** The risk is very low, as these customers rarely use codes anyway. The risk of *not* doing this is continuing to erode margins unnecessarily.
- **The 90-day check:** Monitor their *purchase frequency*. If it remains stable over 90 days, the sunsetting was successful.

#### 2. Gold Low-Promo
- **Why this segment specifically:** This is a large segment (776 customers) showing mild promo sensitivity. They are valuable but have formed a slight habit of using codes.
- **The trigger behaviour:** They will receive 50% fewer promotional emails or targeted site banners.
- **The rollout mechanism:** Email marketing suppression logic (e.g., placing them on a "skip every other promo" cadence).
- **The trade-off:** We risk a slight dip in their short-term purchase volume. But failing to do this prevents them from graduating into pure organic Diamond status.
- **The 90-day check:** Monitor their *conversion rate* from site visits. A drop of less than 5% is an acceptable margin-tradeoff.

#### 3. Gold High-Promo
- **Why this segment specifically:** These 589 customers are valuable but heavily reliant on discounts. Taking away discounts cold turkey would destroy revenue.
- **The trigger behaviour:** Earning a discount only after spending a specific threshold (e.g., "Spend $150 to get $20 off").
- **The rollout mechanism:** Transitioning them to a milestone-based loyalty portal rather than standard promo codes.
- **The trade-off:** High revenue risk. If they reject the milestone program, we could lose significant volume. 
- **The 90-day check:** Monitor their *total revenue*. The goal is to maintain revenue within a 10% variance while watching to see if their value tier drops to Silver.

#### 4. Silver + High-Promo
- **Why this segment specifically:** These 196 customers are not the highest spenders, but they are absolutely addicted to promos. 
- **The trigger behaviour:** Applying a discount code at checkout will yield a lower percentage off (e.g., 10% instead of 20%).
- **The rollout mechanism:** Changing the discount depth dynamically in the cart for these users.
- **The trade-off:** Moderate-high risk of churn. But they are lower-tier customers, so the absolute revenue loss is contained.
- **The 90-day check:** Monitor *promo code redemption rates*. We want to see if they still convert at the lower discount depth, or if they simply abandon carts.

#### 5. Bronze All
- **Why this segment specifically:** These 975 customers are the bottom 25% of our value base. Investing margin to retain them is fundamentally unprofitable.
- **The trigger behaviour:** Halting all outbound discount communications.
- **The rollout mechanism:** Removing them from the promotional email list entirely.
- **The trade-off:** Low risk. They may churn, but we lose very little margin.
- **The 90-day check:** Monitor their *revenue share*. We expect it to shrink slightly; success is keeping their overall share from growing through unprofitable discounts.

---

## Section B — Ideal Customer Profile

### Profile Name: "The Core Loyalist"

*Note: Due to the extreme strictness of the Definition A loyalty filter (0 promo codes, high frequency, above median purchases), the intersection of Diamond Tier + Loyalty A yields a highly exclusive cohort of ~30 core customers. The demographics below reflect this purest signal of organic loyalty.*

**Demographic snapshot:**
- Age range: 26–35 (median: 28)
- Gender distribution: Skews heavily Female (roughly 2:1 Female to Male)
- Top age bracket: Core Millennial

**Purchase behaviour:**
- Average transaction value: $81.60
- Average previous purchase count: 42.4
- Purchase frequency: Bi-Weekly and Weekly are dominant
- Preferred category: Clothing & Accessories
- Preferred season to buy: Highly consistent across Spring and Fall

**Operational preferences:**
- Top payment method: Cash and Credit Card are prominent
- Preferred shipping: Free Shipping and Express
- Subscription status: High baseline conversion (subscription adoption is strong across the board)

**Promo profile:**
- Average promo dependency score: 0
- Discount usage rate: 0%
- What this means: These customers possess immense lifetime value because they buy frequently without ever requiring margin-eroding incentives.

**Satisfaction:**
- Average review rating: 4.2
- Satisfaction flag rate: 100%

**Why this profile matters:**
This profile proves that the brand possesses authentic market pull among Core Millennials (ages 26–35) seeking Clothing and Accessories. Because these customers buy organically at a high rate, marketing acquisition budgets should be disproportionately allocated to finding more of them. The message that resonates here is product quality and convenience (fast/free shipping), rather than price or discounts.

**How to acquire more of them:**
1. **Lookalike Audiences on Meta/TikTok:** 
   - *Lever:* Build a 1% lookalike audience using the emails of the top 300 Diamond-tier Core Millennials. 
   - *Rationale:* Social algorithms are highly adept at finding similar high-frequency buyers if seeded with a clean, promo-free customer list.
   - *Risk:* CPA (Cost Per Acquisition) may be high initially compared to broad discount campaigns.

2. **Omnichannel Fulfillment Messaging:** 
   - *Lever:* Highlight "Free & Express Shipping" in ad creatives instead of "20% Off".
   - *Rationale:* The Core Loyalist highly values Free Shipping and Express delivery. Messaging convenience rather than price filters out bargain-hunters.
   - *Risk:* Click-through rates may dip compared to aggressive discount ads.

3. **Premium Accessory Cross-Sells for First-Time Buyers:** 
   - *Lever:* Run targeted campaigns pushing Accessories as an entry-point purchase for the 26-35 demographic.
   - *Rationale:* Accessories are a strong retention category that converts Millennials well without needing a promo.
   - *Risk:* Accessories might have lower initial AOV (Average Order Value) than Outerwear, extending the payback period slightly.
