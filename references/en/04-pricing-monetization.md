# Pricing & Monetization Frameworks

---

## Monetizing Innovation — Nine Rules (Ramanujam & Tacke, Simon-Kucher)

**What:** Nine rules for designing products around price. Core thesis: 72% of new products fail to meet financial targets because pricing is an afterthought. Simon-Kucher & Partners is the world's largest pricing consultancy; this book distills their methodology.

**When:** Any new product pricing, repricing an existing product, repackaging a product line.

### Four Failure Types

| Type | Problem | Symptoms | Fix |
|------|---------|----------|-----|
| **Feature Shock** | Feature overload, too complex | Customers think it's too expensive or confusing; don't know what they're buying | Unbundle the product; each product focuses on one core value |
| **Minivation** | Valuable but underpriced | Strong sales volume but weak margins; missed the WTP ceiling | Reprice; conduct WTP research |
| **Hidden Gem** | High potential but buried | No internal champion, market unaware, wrong positioning | Reposition + launch independently + retarget the segment |
| **Undead** | Nobody wants it but it won't die | Internal politics keep it alive; zero market response | Kill it. Kill it fast. |

**Porsche Cayenne vs Dodge Dart — Classic Contrast:**
- Porsche: Conducted WTP research before development → massive success
- Dodge: Built the car first, then looked for a market → disaster

### Nine Rules — Deep Dive

#### Rule 1 — Have the WTP Talk Early
- **Timing:** During early product design (concept stage), not after the product is built
- **Method:** Ask customers directly: "How much would you pay for this?" "At what price does it feel too expensive?" "At what price is it so cheap you'd question quality?"
- **Gillette Guard case:** P&G researched WTP for the Indian market first (15 rupees), then reverse-engineered the product → 60% market share within 2 years
- **Pitfall:** Don't wait until the product is built — sunk cost bias makes you reluctant to change

#### Rule 2 — Don't Default to One-Size-Fits-All
- **Core:** Different customers have different WTP. Prince Charles and Ozzy Osbourne are the same age and gender but completely different
- **Segmentation dimensions:** Not just company size → look at needs + value + WTP
- **Paper company case:** Shifted from "large/medium/small" to "price-only," "speed-focused," "quality-focused," "full-service" → each segment gets a tailored product
- **Golden rule:** Segmentation must be based on customers' needs, value, and WTP

#### Rule 3 — Configuration & Bundling
- **Leader/Filler/Killer classification** (see standalone section below)
- **Good/Better/Best strategy** (see standalone section below)
- **Bundling 10 Tips:**
  1. Align with segments (bundles should match the same group's needs)
  2. Don't exceed 9 benefits or 4 products
  3. Both sides must benefit (not just clearing inventory)
  4. Don't give too much at the entry tier (land but can't expand)
  5. Hard bundling only works for market leaders
  6. Mixed bundle stand-alone prices should be higher than individual pricing
  7. Communicate pricing with finesse ("Product A at 60% off" beats "20% off total")
  8. Integrate value so 1+1=3 (software can charge a premium for integration)
  9. Don't bundle for bundling's sake
  10. Use inverse preferences (repackage what customers don't want)

#### Rule 4 — Beyond the Price Point: Five Monetization Models
- **Core insight:** How you charge matters more than how much you charge (see Five Monetization Models section below)
- **Michelin case:** New tires last 20% longer → traditional per-unit pricing means customers buy 20% less often → switched to per-kilometer billing (ton-km) → the more durable the tire, the more Michelin earns → profit is 1.25x Bridgestone's, 3x Goodyear's
- **SaaS pricing case:** A warehouse optimization startup → competitors all charge per-user $50/month → this company built a Value Calculator (input labor hours/inventory/error rates → compute ROI) → customers see "300% ROI" instead of "$50 per person" → multi-fold increase in sales

#### Rule 5 — Pricing Strategy
- New products: set the price first, then build the features
- Mature products: defensive pricing, guard against discount erosion
- Distinguish skim (premium pricing) vs penetration (low-price entry) → see standalone section below

#### Rule 6 — Build a Business Case
- Use data to justify pricing decisions, not gut feeling
- Build an ROI Calculator / Value Calculator
- Internally: convince leadership. Externally: convince customers.

#### Rule 7 — Communicate Value
- Customers want to hear value, not features
- **Value Statement formula:** "We help you [verb] [quantified outcome], so you can [business outcome]."
- Example: "We help you detect shadow AI usage across your organization within 24 hours, so you have complete evidence for compliance audits." (Governance SaaS)

#### Rule 8 — Understand Irrational Customer Behavior
- Behavioral economics influences purchase decisions
- Reference: Prospect Theory, Anchoring, Endowment Effect in `references/12-mental-models.md`
- **Decoy Effect:** Introduce an obviously inferior option to make another option look more attractive
- **Charm Pricing:** $99 outsells $100 significantly (left-digit effect)

#### Rule 9 — Maintain Pricing Integrity
- **Three-step response to price pushback:** Offer three non-price counters first (add features, adjust payment terms, provide more support), then discuss price adjustments
- **Discounts are poison:** Once you give a discount, customers expect discounts forever
- **Be a Value Defender, not a Price Defender:** Protect the perception of value, not just the number
- **Example application:** When a prospect challenges per-seat pricing → first explain that seats = governance coverage = value metric (not a cost metric), then provide an ROI calculator, only then discuss tier adjustments

---

## WTP Analysis (Willingness to Pay)

**What:** Research into how much customers are willing to pay for a product. The data foundation for pricing decisions. Not "how much do you want to pay?" but structured methods to measure true payment willingness.

**When:** New product pricing, price adjustments, market segmentation, validating pricing assumptions.

**When NOT to use:** When the product has no concept yet (customers can't bid on vapor), or when you already have abundant transaction data (analyzing actual behavior is more accurate than asking).

**Methods (from shallow to deep):**

### 1. Direct Questioning
- Simplest but least accurate
- "How much would you pay?" → customers lowball (fear of overpaying)
- "At what price would you consider it too expensive?" → relatively reliable
- Best for: early exploration, informal customer conversations

### 2. Van Westendorp Price Sensitivity Meter
- **Four questions:**
  1. At what price would you consider the product **so cheap** you'd question its quality?
  2. At what price would you consider the product a **bargain** — a great buy for the money?
  3. At what price would the product start to feel **expensive**, but you'd still consider buying?
  4. At what price would the product be **too expensive** to ever consider?
- **Analysis:** Four curves intersect to yield four price points
  - PMC (Point of Marginal Cheapness): "too cheap" x "expensive" intersection
  - IDP (Indifference Price Point): "bargain" x "expensive" intersection → **best middle price**
  - OPP (Optimal Price Point): "too cheap" x "too expensive" intersection → **price of least resistance**
  - PME (Point of Marginal Expensiveness): "bargain" x "too expensive" intersection
  - **Acceptable price range = PMC to PME**
- **Pros:** Simple, cheap, survey-based, easy for customers to understand
- **Cons:** Hypothetical responses, not actual purchase behavior; doesn't account for feature differences

### 3. Conjoint Analysis
- **What:** Test price sensitivity through feature combinations. Show respondents different feature x price packages; have them rank or choose.
- **Principle:** Instead of asking "how much would you pay," reverse-engineer each feature's value and price sensitivity from choice behavior
- **Types:**
  - **Choice-Based Conjoint (CBC):** Most common; each time, show 3-4 options and pick one
  - **Adaptive Conjoint (ACA):** Adjusts later options based on earlier answers
  - **MaxDiff:** Rank only best and worst
- **Output:** Part-worth utilities → how much each feature is worth → optimal pricing and feature combinations
- **When:** Multiple features to trade off, need to quantify each feature's value
- **Cons:** Complex to design, requires larger sample (n >= 200), expensive

### 4. A/B Testing
- Actually test conversion rates at different prices
- **Most accurate but requires traffic and time**
- **Caveat:** Hard to run in B2B (small customer volumes, every customer is different)

**Common Mistakes:**
- Asking only one question (get a range, not a point estimate)
- Asking the wrong people (decision-makers vs end-users have different WTP)
- Treating stated WTP as real WTP (usually discount by 10-20%)
- Skipping segmented analysis (different customer groups may have vastly different WTP)

---

## Good / Better / Best (G/B/B) Strategy

**What:** Three-tier product tiering strategy. The core of Rule 3. Fundamentally a **Screening Mechanism** — it lets customers with different WTP self-select into the appropriate price point (see `references/11-game-theory.md`, Screening section).

**History:** Ubiquitous across industries — airlines (economy/business/first), hotels (standard/deluxe/suite), SaaS (Basic/Pro/Enterprise).

**When:** Customer WTP varies significantly; you want one product line to cover multiple market segments.

**When NOT to use:** Too few features to split into three tiers; market too small for tiering; brand positioning is single high-end only.

**Structure:**

| Tier | Features | Purpose | Pricing Logic |
|------|----------|---------|---------------|
| **Good** | Core features | Attract price-sensitive customers, lower the entry barrier | Below IDP — make them willing to try |
| **Better** | Good + advanced features | Main revenue driver, largest customer segment | Near the IDP |
| **Best** | Better + premium features | Maximize margins, elevate brand | Upper WTP limit, serves as price anchor |

**Ideal Distribution:** Good <= 30%, Better + Best >= 70%, Best >= 10%

**Key Rules:**
- If Good exceeds 50% of customers, your entry tier gives away too much → land but can't expand
- The price jump from Good to Better must correspond to clear feature differences
- **One key purpose of Best is to make Better look reasonable (Price Anchoring)**
- Differences between tiers should be understandable by customers in 30 seconds

**Example — Slack:**
- Free (Good) → enough for small teams, limited message history
- Pro (Better) → main revenue driver, unlimited history + integrations
- Business+ / Enterprise Grid (Best) → compliance, SSO, advanced admin — anchors Pro's perceived value

**Common Mistakes:**
- Good tier is too generous (cannibalizes Better/Best)
- Unclear differences between tiers (customers can't see the upgrade value)
- No upgrade path from Good → Better (no Expansion Revenue)
- Best and Better differ only slightly in features but have a huge price gap (feels like a rip-off)
- Forgetting Best's anchoring effect (even if nobody buys Best, it makes Better look reasonable)

---

## Leader / Filler / Killer Classification

**What:** Categorize features into three types to decide how to package them. Companion tool for Rule 3.

| Type | Definition | How to Identify | Action |
|------|-----------|-----------------|--------|
| **Leader** | Core features customers will pay a premium for | High WTP + strong differentiation | Lead with it in sales; make it the bundle's centerpiece |
| **Filler** | Nice-to-have; adds value but isn't the deciding factor | Moderate WTP, not differentiated but in demand | Include in bundles to boost perceived value |
| **Killer** | Charging for it destroys the deal | Customers are extremely resistant to paying for this | Remove the charge or give it away free |

**How to identify:**
1. List all features
2. Run WTP research on each feature
3. Cross-reference: High WTP + customer priority = Leader; Low WTP + low priority = potential Killer
4. **Note:** A feature's classification can differ across customer segments

**Example — Spotify:**
- Leader = unlimited on-demand music streaming (the killer feature)
- Filler = curated playlists, social sharing, lyrics
- Potential Killer = if Spotify charged extra for basic shuffle play

**Common Mistakes:**
- Pushing a Killer as a Leader (forcing customers to pay drives them away)
- Stacking too many Fillers (Feature Shock)
- Same packaging for all segments when classifications differ across them

---

## Five Monetization Models

**What:** The core of Rule 4. How you charge matters more than how much you charge.

| Model | Definition | When to Use | Classic Example | Risk |
|-------|-----------|-------------|-----------------|------|
| **Subscription** | Recurring payment for ongoing access | Continuous usage, SaaS, competitive markets | Netflix, Spotify, Salesforce | Low-usage customers feel it's not worth it → churn |
| **Dynamic Pricing** | Price fluctuates with supply/demand/timing | High demand volatility, capacity-constrained, real-time pricing | Uber surge, airlines, Amazon | Customers perceive unfairness; brand damage |
| **Auction** | Bidding determines price | Seller's market, limited inventory, hard-to-price goods | Google Ads, eBay | Winner's Curse, low-price spirals |
| **Alternative Metric** | Charge on a non-traditional metric | Traditional pricing doesn't reflect value | Michelin per-km, GE per flight-hour | Hard to measure; customers don't understand billing logic |
| **Freemium** | Free + paid tiers | Near-zero marginal cost, can acquire users at scale | LinkedIn, Dropbox, Slack | Low conversion (typically 2-5%), free users overwhelm |

**Selection logic:**
- Continuous usage + ongoing costs for you → Subscription
- Value varies with consumption → Usage-based (a subset of Alternative Metric)
- The better your product, the more the customer uses it → Alternative Metric (interest alignment)
- High market uncertainty → Freemium (acquire first, monetize later)
- High supply/demand volatility → Dynamic Pricing

---

## Price Elasticity

**What:** The percentage change in demand when price changes by 1%. Measures how sensitive customers are to price changes.

**Formula:** E = (% change in demand) / (% change in price)

**Classification:**
| Type | Elasticity | Meaning | Example |
|------|-----------|---------|---------|
| **Elastic** | |E| > 1 | Price changes have a large impact; lowering price can increase revenue | Airlines, retail |
| **Inelastic** | |E| < 1 | Price changes have little impact; raising price can increase revenue | Insulin, enterprise software |
| **Unit Elastic** | |E| = 1 | Price and demand changes are proportional | Theoretical scenario |

**Cross-Price Elasticity:**
- Positive = substitutes (A's price rises, B's demand increases)
- Negative = complements (A's price rises, B's demand decreases)
- **Example:** If Salesforce raises prices → demand for a CRM analytics add-on is likely inelastic (complement — if you're already on Salesforce, you still need analytics)

**When:** Deciding how much to raise or lower prices; assessing the impact of competitor price changes.

**Common Mistakes:**
- Assuming elasticity is constant (elasticity differs across price ranges)
- Ignoring long-term vs short-term differences (short-term inelastic can become elastic over time)
- Applying market-wide elasticity to individual customer segments

---

## Price Anchoring Strategies

**What:** Leveraging the Anchoring Bias from behavioral economics (see `references/12-mental-models.md`) — using the first number presented to shape how customers perceive price.

**Common Techniques:**

### Decoy Effect
- Introduce an "obviously poor value" option to make the target option look better
- **Classic case — The Economist:**
  - Online-only $59
  - Print-only $125
  - Online + Print $125 ← adding this "decoy" dramatically boosted combo sales
- **Application:** When presenting three pricing options, the middle one is what you want to sell; let the most expensive option serve as the anchor

### Charm Pricing
- $99 significantly outsells $100 → Left-Digit Effect
- **Less effective in B2B** (enterprise procurement isn't swayed by $99 vs $100), but powerful in B2C/self-serve

### Price Anchoring in Negotiation
- Lead with a high price → the counterparty's counter-offer will orbit around your anchor
- See `references/09-negotiation.md`, Anchoring section

---

## Penetration vs Skimming Pricing

**What:** Two pricing strategies for launching new products.

| Strategy | Approach | When to Use | Risk |
|----------|----------|-------------|------|
| **Penetration** | Enter low, grab market share fast | Strong economies of scale, strong network effects, fast-growing market | Low margins, hard to raise prices later, attracts low-value customers |
| **Skimming** | Enter high, lower prices over time | Innovative product, no early competition, high-WTP early adopters | Attracts competitors, early-adopter market is limited |

**Decision Framework:**
- Strong network effects → Penetration (land-grab to build a moat)
- Patents/technology barriers → Skimming (maximize profit during protection period)
- High marginal costs → Skimming (low price is unsustainable)
- Near-zero marginal cost + large market → Penetration

**Examples:**
- Amazon (early years): Penetration — deliberately operated at a loss to build scale and network effects
- Tesla (Roadster → Model S → Model 3): Skimming — started ultra-premium, then expanded downmarket as costs dropped
- Zoom (2020): Penetration + Freemium — free tier drove viral adoption; network effects locked in teams

---

## Usage-Based Pricing

**What:** Charge customers based on actual consumption. A subset of the Alternative Metric model. Increasingly popular in SaaS.

**Three Models:**

| Model | Approach | Example |
|-------|----------|---------|
| **Pure Usage** | 100% consumption-based | AWS (compute hours), Twilio (API calls) |
| **Base + Overage** | Fixed base fee + overage charges | Cellphone plans (base minutes + overage per minute) |
| **Tiered Usage** | Usage-bracket pricing | Stripe (<$10K at 2.9%, >$10K at 2.4%) |

**When:** Customer usage varies widely; value is highly correlated with usage; you want to lower the entry barrier.

**When NOT to use:** Customers demand cost predictability (finance teams dislike variable expenses); usage is hard to measure.

**Hybrid (most common):**
- **Base + Usage = Platform Fee + Metered:** Base fee guarantees minimum revenue; usage captures the upside
- Example: Snowflake charges for compute + storage, with a base commitment. HubSpot charges a platform fee plus per-contact overage.

---

## Value Metric Selection

**What:** Deciding "what axis to charge on." This is the single most critical decision in the entire pricing structure.

**Principle:** The value metric should scale proportionally with the value customers perceive.

**Common Value Metrics:**

| Metric | Example | Best For | Risk |
|--------|---------|----------|------|
| **Per User/Seat** | Salesforce $25-$300/user/month | Value scales with headcount | Customers suppress seat counts |
| **Per Usage** | AWS, Twilio | More usage = more value | Customers hesitate to use it (bill shock fear) |
| **Per Transaction** | Stripe 2.9%+$0.30 | Transaction volume = revenue = value | Large clients face disproportionate unit costs |
| **Per Outcome** | Performance marketing (CPA) | Directly aligned with value | Attribution is difficult |
| **Per Asset** | GitHub per repo, Figma per project | Asset count = scale = value | Asset count doesn't always reflect actual usage |
| **Flat Rate** | Netflix | Simple, easy for customers to understand | Heavy and light users pay the same |

**Selection Framework — Three Tests:**
1. **Value Alignment:** When the customer uses more / succeeds more, do you earn more?
2. **Growth Alignment:** When the customer grows, does your revenue naturally grow?
3. **Understandability:** Can the customer understand the billing logic in 10 seconds?

**Example — Slack:**
Slack uses per-seat as its value metric → passes all three tests:
1. More seats = more collaboration value = greater value delivered (check)
2. As the customer's team grows, Slack revenue naturally grows (check)
3. "Pay per active user, per month" — instant comprehension (check)

---

## Value-Based Pricing

**What:** Price based on the value customers perceive, not cost or competitors. The gold standard for B2B SaaS.

**Historical context:** Traditional pricing started with Cost-Plus (cost + margin), then evolved to Competitive (match competitors), and finally to Value-Based (price to customer value). Most companies start at Competitive and shift to Value-Based as market confidence grows.

**Formula:** Price = Value created for the customer x 10-30% (depends on competitive intensity)
- Low competition, high differentiation → capture 25-30%
- High competition, many alternatives → capture 10-15%

**How to implement:**
1. **Quantify customer value:** Time saved (x hourly rate = $), cost reduced (direct savings = $), revenue gained (x margin = $)
2. **Build a Value Calculator / ROI Calculator**
3. **Set pricing at 10-30% of the customer's ROI**
4. **In sales, lead with value, then reveal price** (flip the sequence)

**Example — Amazon Web Services:**
- Input: Customer's current on-premise server costs ($500K/year) + IT headcount (5 FTEs x $120K)
- Output: AWS total cost = $280K/year → savings = $820K/year
- Talk track: "You're spending $1.1M annually on infrastructure. For less than a third of that, you get elastic scaling, global reach, and zero hardware management."

---

## Cost-Plus Pricing

**What:** Cost + fixed margin = selling price. The oldest, simplest pricing method.

**Formula:** Price = Unit Cost x (1 + markup %)

**When:** Manufacturing, government procurement (cost transparency required), low-differentiation commodities.

**When NOT to use:** SaaS (marginal cost approaches zero — cost-plus is meaningless), high-differentiation products.

**SaaS relevance:** Almost never appropriate. For a SaaS platform with near-zero marginal cost per additional user, cost-plus dramatically underprices. The right model is value-based, not cost-plus.

---

## Competitive Pricing

**What:** Reference competitor prices to set your own.

**Three Approaches:**
1. **Price Leader:** Price above competitors → requires differentiation to support it
2. **Price Match:** Match competitor pricing → compete on non-price dimensions
3. **Price Undercutter:** Price below competitors → win on volume or efficiency

**When:** Mature markets, homogeneous products, customers comparison-shop easily.

**Risk:** Falling into a price war (Bertrand Competition → equilibrium = marginal cost → zero profit. See `references/11-game-theory.md`, Bertrand section).

**Example — Cloud Computing:** AWS, Azure, and GCP largely price-match on commodity compute. Differentiation happens through platform services, ecosystem lock-in, and enterprise support — not base price.

---

## Price Structure Design

**What:** Pricing is not a single number — it's a structure. This is the integrated output of all the frameworks above.

**Key Decisions:**

| Decision | Options | How to Decide |
|----------|---------|---------------|
| **Pricing Metric** | Per user / per usage / per transaction / per outcome / flat | Correlation with value (see Value Metric Selection) |
| **Fee Structure** | Fixed / variable / hybrid | Customer need for predictability |
| **Billing Frequency** | Monthly / quarterly / annual / one-time | Customer cash flow preferences, your cash flow needs |
| **Tier Design** | How many tiers, where the break points are | Customer WTP distribution (use Van Westendorp or Conjoint) |
| **Bundling** | Stand-alone / bundle / mixed | Leader/Filler/Killer analysis results |
| **Commitment** | Monthly / annual / multi-year | Discount in exchange for lock-in (annual typically 85% of monthly rate) |

**Rule of Thumb:** The pricing metric should scale proportionally with the value the customer perceives. Seats = coverage = value metric (not a cost metric).

**Common Mistakes:**
- Structure too complex (customers who don't understand it won't buy)
- Only one tier (misses different WTP segments)
- Annual discount too steep (erodes margins without improving retention)
- No expansion revenue path (customers can only buy once, can't grow naturally)
