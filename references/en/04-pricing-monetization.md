# Pricing & Monetization Frameworks

---

## Monetizing Innovation — Nine Rules (Ramanujam & Tacke, Simon-Kucher)

**What:** Nine rules for designing products around price. Core thesis: 72% of new products miss their financial targets because pricing is an afterthought. Simon-Kucher & Partners is the world's largest pricing consultancy; this book distills their methodology.

**When:** Any new product pricing, repricing an existing product, repackaging a product line.

### Four Failure Types

| Type | Problem | Symptoms | Fix |
|------|---------|----------|-----|
| **Feature Shock** | Feature overload, excessive complexity | Customers find it too expensive or too confusing; they don't know what they're buying | Unbundle the product — each sub-product focuses on one core value |
| **Minivation** | Valuable product priced too low | Sales volume is good but margins are thin; WTP isn't captured | Reprice; conduct WTP research |
| **Hidden Gem** | High potential but buried | Nobody internally champions it; market doesn't know it exists; wrong positioning | Reposition + launch independently + retarget the right segment |
| **Undead** | Nobody wants it but it won't die | Internal politics keep it alive; market shows zero traction | Kill it. Kill it fast. |

**Porsche Cayenne vs Dodge Dart — Classic Contrast:**
- Porsche: Conducted WTP research before development — massive success
- Dodge: Built the car first, then went looking for a market — commercial failure

### Nine Rules — In Depth

#### Rule 1 — Have the WTP Talk Early
- **Timing:** During early product design (concept stage), not after the product is built
- **Method:** Ask customers directly: "How much would you pay for this?" "At what price does it feel too expensive?" "At what price is it so cheap you'd question quality?"
- **Gillette Guard case:** P&G researched WTP for the Indian market first (15 rupees), then reverse-engineered the product — captured 60% market share within 2 years
- **Pitfall:** Don't wait until the product is built — by then, sunk costs make you reluctant to change

#### Rule 2 — Don't Default to One-Size-Fits-All
- **Core idea:** Different customers have different WTP. Prince Charles and Ozzy Osbourne are the same age and gender but entirely different buyers
- **Segmentation dimensions:** Don't just segment by company size — segment by needs + value + WTP
- **Paper manufacturer case:** Shifted from "large/medium/small" to "price-only," "speed-first," "quality-first," "full-service" segments — each served with a tailored product
- **Golden rule:** Segmentation must be based on customers' needs, value, and WTP

#### Rule 3 — Configuration & Bundling
- **Leader/Filler/Killer classification** (see standalone section below)
- **Good/Better/Best strategy** (see standalone section below)
- **10 Bundling Tips:**
  1. Align with customer segments (bundles should match the same group's needs)
  2. Don't exceed 9 benefits or 4 products per bundle
  3. Both sides must benefit (not just a clearance play)
  4. Don't over-deliver on the entry tier (land but can't expand)
  5. Hard bundling only works for market leaders
  6. In a mixed bundle, individual prices must exceed standalone prices
  7. Frame pricing strategically ("Product A at 60% off" is more compelling than "20% off the total")
  8. Integrate value so 1+1=3 (in software, charge a premium for integration)
  9. Don't bundle for the sake of bundling
  10. Leverage reverse preferences (package what some customers don't want as an add-on for those who do)

#### Rule 4 — Beyond the Price Point: Five Monetization Models
- **Core insight:** *How* you charge matters more than *how much* you charge (see standalone Five Monetization Models section below)
- **Michelin case:** New tires last 20% longer — but under traditional pricing, customers buy 20% less often. Switched to per-kilometer billing (ton-km) — the more durable the tire, the more Michelin earns. Result: profits 1.25x Bridgestone, 3x Goodyear
- **SaaS pivot case:** A warehouse optimization startup faced competitors all charging $50/user/month. They built a Value Calculator (input: labor hours, inventory, error rates -> output: ROI). Customers saw "300% return on investment" instead of "$50 per seat" — sales increased several-fold

#### Rule 5 — Pricing Strategy
- New products: Set the price first, then build to it
- Mature products: Defensive pricing — guard against discount erosion
- Distinguish skim (premium entry) vs penetration (volume entry) — see standalone section below

#### Rule 6 — Build a Business Case
- Use data to justify pricing decisions, not intuition
- Build an ROI Calculator / Value Calculator
- Internal use: persuade leadership. External use: persuade customers

#### Rule 7 — Communicate Value
- Customers want to hear about value, not features
- **Value Statement formula:** "We help you [verb] [quantified outcome], so you can [business outcome]"
- Example: "We help you detect compliance gaps across all AI usage within 24 hours, so you have auditable evidence when regulators come knocking." (Compliance monitoring platform)

#### Rule 8 — Understand Irrational Customer Behavior
- Behavioral economics shapes purchase decisions
- See `references/12-mental-models.md` for Prospect Theory, Anchoring, Endowment Effect
- **Decoy Effect:** Add a clearly inferior option to make the target option look more attractive
- **Charm Pricing:** $99 outsells $100 significantly (left-digit effect)

#### Rule 9 — Maintain Pricing Integrity
- **Three steps before discounting:** Offer three non-price concessions first (additional features, adjusted payment terms, enhanced support), then discuss price adjustments
- **Discounts are poison:** Once given, customers expect them forever
- **Be a Value Defender, not a Price Defender:** Protect the perception of value, not just the number
- **Application example:** When Atlassian faces pushback on per-seat pricing, the response is: seats = coverage breadth = the value metric (not a cost metric). Provide an ROI calculator first, then discuss tier adjustments only as a last resort

---

## WTP Analysis (Willingness to Pay Analysis)

**What:** Researching how much customers would pay for a product. The empirical foundation of pricing decisions. Don't ask "how much do you want to pay" — use structured methods to measure actual willingness.

**When:** New product pricing, price adjustments, market segmentation, validating pricing hypotheses.

**When NOT to use:** When the product has no concept yet (customers can't bid on vapor), or when you already have abundant transaction data (analyzing real behavior beats asking).

**Methods (from lightest to most rigorous):**

### 1. Direct Questioning
- Simplest but least accurate
- "How much would you pay?" — customers understate (fear of overpaying)
- "At what price would it feel too expensive?" — relatively reliable
- Best for: Early exploration, informal customer conversations

### 2. Van Westendorp Price Sensitivity Meter
- **Four questions:**
  1. At what price would you consider it **so cheap** you'd question its quality?
  2. At what price would you consider it a **bargain** — a great deal?
  3. At what price does it start to feel **expensive**, but you'd still consider buying?
  4. At what price is it **too expensive** — you'd never buy it?
- **Analysis:** Four curves intersect to yield four price points
  - PMC (Point of Marginal Cheapness): Too Cheap x Expensive intersection
  - IDP (Indifference Price Point): Bargain x Expensive intersection — **best middle price**
  - OPP (Optimal Price Point): Too Cheap x Too Expensive intersection — **price of least resistance**
  - PME (Point of Marginal Expensiveness): Bargain x Too Expensive intersection
  - **Acceptable price range = PMC to PME**
- **Strengths:** Simple, low-cost, survey-deployable, easy for respondents to understand
- **Weaknesses:** Hypothetical responses (not real purchase behavior); doesn't account for feature trade-offs

### 3. Conjoint Analysis
- **What:** Tests price sensitivity through feature-combination trade-offs. Show respondents different feature x price bundles and have them rank or choose.
- **Principle:** Instead of asking "how much would you pay," infer per-feature value and price sensitivity from observed choices
- **Types:**
  - **Choice-Based Conjoint (CBC):** Most common — present 3-4 options, pick one
  - **Adaptive Conjoint (ACA):** Adjusts subsequent options based on earlier answers
  - **MaxDiff:** Rank only the best and worst
- **Output:** Part-worth utilities — how much each feature is worth in dollar terms — optimal price-feature combination
- **When:** Multiple features to trade off, need to quantify each feature's dollar value
- **Weaknesses:** Complex to design, requires a larger sample (n >= 200), higher cost

### 4. A/B Testing
- Test actual conversion rates at different price points
- **Most accurate but requires traffic and time**
- **Note:** Difficult in B2B environments (small customer base, every customer is different)

**Common Mistakes:**
- Asking only one question (capture a range, not a point estimate)
- Asking the wrong people (decision-makers vs end-users have different WTP)
- Treating expressed WTP as actual WTP (typically discount 10-20%)
- Not segmenting the analysis (different customer segments can have vastly different WTP)

---

## Good / Better / Best (G/B/B) Strategy

**What:** A three-tier product packaging strategy. Central to Rule 3. At its core, it's a **Screening Mechanism** — letting customers with different WTP self-select into the right price tier (see `references/11-game-theory.md`, Screening section).

**History:** Ubiquitous across industries — airlines (economy/business/first), hotels (standard/deluxe/suite), SaaS (Basic/Pro/Enterprise).

**When:** Customer WTP varies significantly; you want one product line to cover multiple market segments.

**When NOT to use:** Too few features to differentiate three tiers, market too small to justify segmentation, brand positioned as single-tier premium.

**Structure:**

| Tier | Features | Purpose | Pricing Logic |
|------|----------|---------|--------------|
| **Good** | Core features only | Attract price-sensitive customers; lower the entry barrier | Below IDP — make it easy to try |
| **Better** | Good + advanced features | Primary revenue driver; serves the largest segment | Near the IDP |
| **Best** | Better + premium features | Maximize margins; elevate brand perception | At WTP ceiling; serves as a price anchor |

**Ideal Distribution:** Good <= 30%, Better + Best >= 70%, Best >= 10%

**Key Rules:**
- If Good exceeds 50% of sales, the entry tier is too generous — you can land but can't expand
- The price jump from Good to Better needs a clearly corresponding feature gap
- **One of Best's key functions is making Better look reasonable (Price Anchoring)**
- Tier differences must be understandable by a customer within 30 seconds

**Application Example (HubSpot-style SaaS):**
- Good (Starter, $20/mo) — essential CRM, enough to get started
- Better (Professional, $800/mo) — primary market, mid-to-large teams
- Best (Enterprise, $3,600/mo) — large organizations, advanced governance needs

**Common Mistakes:**
- Good tier is too generous (cannibalizes Better/Best)
- Insufficient differentiation between tiers (customers don't see the upgrade value)
- No designed upgrade path from Good to Better (missing expansion revenue)
- Best and Better differ only slightly in features but have a large price gap (customers feel it's not worth it)
- Forgetting the Anchoring effect of Best (even if nobody buys Best, it makes Better look reasonable)

---

## Leader / Filler / Killer Classification

**What:** Classify features into three types to inform packaging decisions. A companion tool for Rule 3.

| Type | Definition | How to Identify | Action |
|------|-----------|----------------|--------|
| **Leader** | Core features customers will pay a premium for | High WTP + strong differentiation | Headline the offer; make it the bundle anchor |
| **Filler** | Nice-to-have additions that add perceived value | Moderate WTP; not differentiated but in demand | Bundle in to increase perceived value |
| **Killer** | Features that destroy the deal if priced separately | Customers are deeply averse to paying for them | Remove the charge or offer for free |

**Identification Method:**
1. List all features
2. Conduct WTP research on each
3. Cross-reference: High WTP + customer priority = Leader; Low WTP + customer indifference = potential Killer
4. **Note:** A feature's classification can differ across customer segments

**Application Example (Zoom-style collaboration platform):**
- Leader = HD video calling with breakout rooms (the killer feature customers pay for)
- Filler = Custom backgrounds, waiting room branding
- Potential Killer = Charging separately for basic screen sharing

**Common Mistakes:**
- Pushing a Killer as a Leader (charging for something that should be free and losing the deal)
- Piling too many Fillers together (Feature Shock)
- Using the same classification across segments when they differ

---

## Five Monetization Models

**What:** The core of Rule 4. *How* you charge matters more than *how much* you charge.

| Model | Definition | Best For | Classic Examples | Risks |
|-------|-----------|----------|-----------------|-------|
| **Subscription** | Recurring payment for continuous access | Ongoing usage, SaaS, competitive markets seeking share | Netflix, Spotify, Slack | Low-usage customers feel it's not worth it -> churn |
| **Dynamic Pricing** | Price fluctuates with supply/demand/timing | High demand variability, capacity constraints, real-time pricing | Uber surge pricing, airlines, Amazon | Perceived unfairness; brand damage |
| **Auction** | Competitive bidding sets the price | Seller's market, constrained inventory, hard-to-price goods | Google Ads, eBay | Winner's Curse, downward price spirals |
| **Alternative Metric** | Charge on a non-traditional unit | Traditional pricing doesn't reflect value | Michelin per-km, GE per-flight-hour | Measurement difficulty; customers confused by billing logic |
| **Freemium** | Free tier + paid tier | Near-zero marginal cost, high acquisition volume | LinkedIn, Dropbox, Slack | Low conversion rates (typically 2-5%); free users overwhelm paid |

**Selection Logic:**
- Continuous customer usage + ongoing costs for you -> Subscription
- Value varies with usage volume -> Usage-based (a subtype of Alternative Metric)
- The better your product, the more the customer uses it -> Alternative Metric (interest alignment)
- High market uncertainty -> Freemium (acquire first, monetize later)
- Volatile supply and demand -> Dynamic Pricing

---

## Price Elasticity

**What:** The percentage change in demand when price changes by 1%. Measures how sensitive customers are to price changes.

**Formula:** E = (% change in quantity demanded) / (% change in price)

**Classification:**
| Type | Elasticity Value | Meaning | Examples |
|------|-----------------|---------|----------|
| **Elastic** | |E| > 1 | Price changes have an outsized demand impact; cutting price can increase revenue | Airlines, retail consumer goods |
| **Inelastic** | |E| < 1 | Price changes have a muted demand impact; raising price can increase revenue | Insulin, enterprise software |
| **Unit Elastic** | |E| = 1 | Price and demand changes are proportional | Theoretical scenario |

**Cross-Price Elasticity:**
- Positive = substitutes (A's price rises, B's demand increases)
- Negative = complements (A's price rises, B's demand falls)
- **Example:** When Salesforce raises CRM prices, demand for HubSpot (a substitute) may rise. But when Salesforce raises prices, demand for AppExchange add-ons (complements) may fall since the installed base shrinks.

**When:** Deciding how much to raise or lower prices; assessing the impact of a competitor's price move.

**Common Mistakes:**
- Assuming elasticity is constant (it varies across different price ranges)
- Ignoring long-term vs short-term differences (inelastic in the short run can become elastic over time)
- Applying market-level elasticity to individual customer segments

---

## Price Anchoring Strategies

**What:** Leveraging the Anchoring Bias from behavioral economics (see `references/12-mental-models.md`) — the first number customers encounter shapes their perception of subsequent prices.

**Common Techniques:**

### Decoy Effect
- Introduce a "clearly inferior" option to make the target option look better
- **Classic case — The Economist:**
  - Online-only: $59
  - Print-only: $125
  - Online + Print: $125 <- Adding this "decoy" dramatically increased combo sales
- **Application:** When presenting three pricing tiers, make the most expensive tier the anchor that makes the middle tier (your target) look like a smart choice

### Charm Pricing
- $99 significantly outsells $100 — the left-digit effect
- **Less effective in B2B** (enterprise procurement isn't swayed by $99), but powerful in B2C/self-serve

### Price Anchoring in Negotiation
- Lead with a high number — the counterparty's response will orbit around your anchor
- See `references/09-negotiation.md`, Anchoring section

---

## Penetration vs Skimming Pricing

**What:** Two pricing strategies for launching new products.

| Strategy | Approach | Best For | Risks |
|----------|----------|----------|-------|
| **Penetration** | Enter low, capture market share fast | Strong economies of scale, network effects, fast-growing markets | Low margins, difficult to raise prices later, attracts low-value customers |
| **Skimming** | Enter high, lower price over time | Innovative products, little early competition, early adopters with high WTP | Attracts competitors, early-adopter market is limited |

**Decision Framework:**
- Strong network effects -> Penetration (race to establish market position)
- Patent/technology barriers -> Skimming (maximize profits during the protection window)
- High marginal costs -> Skimming (low prices are unsustainable)
- Near-zero marginal costs + large market -> Penetration

**Application Example (Stripe-style payment platform):**
- Stripe used Penetration: simple, transparent pricing (2.9% + $0.30) undercut complex legacy processors, capturing developers and startups first, then expanding to enterprise
- If a product has first-mover advantage in an emerging regulatory category with no direct competitors, Skimming makes sense — premium positioning builds brand authority. As competitors emerge, consider shifting toward Penetration to defend market share

---

## Usage-Based Pricing

**What:** Charge customers based on actual usage. A subtype of Alternative Metric pricing. Increasingly popular in SaaS.

**Three Models:**

| Model | Approach | Examples |
|-------|----------|----------|
| **Pure Usage** | 100% usage-based | AWS (compute hours), Twilio (API calls) |
| **Base + Overage** | Fixed base fee + per-unit charge for overages | Mobile plans (base minutes + per-minute overage) |
| **Tiered Usage** | Usage-bracket pricing | Stripe (<$10K volume at 2.9%, >$10K at 2.4%) |

**When:** Customer usage varies widely, value correlates highly with usage, you want to lower the entry barrier.

**When NOT to use:** Customers demand cost predictability (finance teams dislike variable expenses), usage is hard to measure.

**Hybrid (the most common approach):**
- **Base + Usage = Platform Fee + Metered:** Base fee guarantees minimum revenue; usage captures the upside
- Example: Datadog charges a per-host base plus per-GB ingestion — predictable baseline for the customer, but revenue scales with growth

---

## Value Metric Selection

**What:** Deciding *what axis to charge on*. This is the single most critical decision in the entire pricing structure.

**Principle:** The value metric should scale proportionally with the value the customer perceives.

**Common Value Metrics:**

| Metric | Examples | Best When | Risk |
|--------|----------|-----------|------|
| **Per User/Seat** | Slack $12.50/user/month | Headcount correlates with value | Customers suppress seat counts |
| **Per Usage** | AWS, Twilio | More usage = more value | Customers hesitate to use it (fear bill shock) |
| **Per Transaction** | Stripe 2.9%+$0.30 | Transaction volume = revenue = value | Per-unit cost feels high for large customers |
| **Per Outcome** | Performance marketing (CPA) | Directly aligns with value delivered | Attribution is difficult |
| **Per Asset** | GitHub per repo, Figma per project | Asset count = scale = value | Asset count doesn't always reflect actual usage |
| **Flat Rate** | Netflix | Simple, easy for customers to understand | Heavy and light users pay the same |

**Selection Framework — Three Tests:**
1. **Value Alignment:** When the customer uses more or succeeds more, do you earn more?
2. **Growth Alignment:** When the customer grows, does your revenue grow naturally?
3. **Understandability:** Can the customer grasp the billing logic within 10 seconds?

**Application Example (Zoom):** Zoom uses seats as its value metric for Zoom Workplace:
1. More seats = broader team collaboration coverage = more value delivered
2. As customers hire and grow, Zoom revenue scales naturally
3. "Per user per month" — customers understand it instantly

---

## Value-Based Pricing

**What:** Price based on the value the customer perceives, not on cost or competitors. The gold standard for B2B SaaS pricing.

**Historical context:** Traditional pricing started with Cost-Plus (cost + margin), evolved to Competitive (benchmark against rivals), and reached its highest form in Value-Based (price to customer value). Most companies start with Competitive and shift to Value-Based as market confidence builds.

**Formula:** Price = Value created for customer x 10-30% (depending on competitive intensity)
- Low competition, high differentiation -> capture 25-30%
- High competition, many substitutes -> capture 10-15%

**How to implement:**
1. **Quantify customer value:** Time saved (x hourly rate = $), cost saved (direct savings = $), revenue gained (x margin = $)
2. **Build a Value Calculator / ROI Calculator**
3. **Set price at 10-30% of customer ROI**
4. **In sales conversations, lead with value, then reveal price** (flip the typical order)

**Application Example — Atlassian ROI Pitch:**
- Input: Team size x average salary x hours spent on manual project tracking per month
- Output: "Your team wastes $180K/year on manual coordination. Jira at $15/user/month costs $18K/year — a 10:1 return."
- Talk track: "You're investing $X in human capital for coordination. For less than 10% of that waste, you get full visibility and twice the throughput."

---

## Cost-Plus Pricing

**What:** Cost + fixed margin = selling price. The oldest, simplest pricing method.

**Formula:** Selling Price = Unit Cost x (1 + markup %)

**When:** Manufacturing, government procurement (cost transparency required), low-differentiation commodities.

**When NOT to use:** SaaS (marginal cost approaches zero — Cost-Plus produces meaninglessly low prices), highly differentiated products.

**SaaS applicability:** Almost never appropriate. When marginal cost per additional user is near zero, Cost-Plus massively underprices the product. The right model for SaaS is Value-Based — pricing indexed to customer outcomes, not to your hosting bill.

---

## Competitive Pricing

**What:** Setting your price relative to competitors' prices.

**Three Approaches:**
1. **Price Leader:** Price above competitors — requires differentiation to justify the premium
2. **Price Match:** Match competitors — compete on non-price dimensions
3. **Price Undercutter:** Price below competitors — win on volume or operational efficiency

**When:** Mature markets, homogeneous products, customers who actively comparison-shop.

**Risk:** Triggering a price war (Bertrand Competition -> equilibrium at marginal cost -> zero profit. See `references/11-game-theory.md`, Bertrand section).

**Example:** In cloud infrastructure, AWS uses Price Leader positioning (premium with the broadest service catalog), while DigitalOcean undercuts on price targeting developers and SMBs. In markets with no direct competitor, Competitive Pricing is unnecessary — but track adjacent categories for indirect reference points.

---

## Price Structure Design

**What:** Pricing is not a single number — it's a structure. This section integrates all frameworks above into a coherent design output.

**Key Decisions:**

| Decision | Options | Decision Criteria |
|----------|---------|------------------|
| **Pricing Metric** | Per user / per usage / per transaction / per outcome / flat | Correlation with value (see Value Metric Selection) |
| **Fee Structure** | Fixed / variable / hybrid | Customer need for cost predictability |
| **Billing Frequency** | Monthly / quarterly / annual / one-time | Customer cash flow preferences; your own cash flow needs |
| **Tier Design** | Number of tiers, where to draw boundaries | Customer WTP distribution (use Van Westendorp or Conjoint to determine) |
| **Bundling** | Standalone / bundle / mixed | Leader/Filler/Killer analysis results |
| **Commitment** | Month-to-month / annual / multi-year | Discount in exchange for lock-in (annual typically 85% of monthly rate) |

**Rule of Thumb:** The pricing metric should scale proportionally with the value customers perceive. Seats = coverage breadth = value metric (not a cost metric).

**Common Mistakes:**
- Structure too complex (customers who don't understand won't buy)
- Only one tier (misses different WTP segments)
- Annual discount too aggressive (erodes margins without meaningfully improving retention)
- No designed expansion revenue path (customers can only buy once — no natural growth mechanism)
