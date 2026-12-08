# Skill-On Evaluation — Test Case 2: Competitive Response

**Prompt:** You're a mid-sized cloud kitchen company (200 kitchens across 5 cities). DoorDash just announced they're launching their own cloud kitchen network in 2 of your cities with 30% lower prices. How should you respond?

**Mode:** B (Full Analysis — complex, multi-framework, adversarial)

---

## Step 1 — Problem Diagnosis

1. **Core problem:** A well-capitalized platform incumbent (DoorDash) is vertically integrating into our core business in 2 of 5 cities, using aggressive pricing (30% below ours) as the entry weapon. We need to decide whether and how to fight, concede, or reposition.

2. **Problem type:** Primarily **Prescriptive** (what to do) with a strong **Predictive** component (what will DoorDash do next, and how will the market react to our response).

3. **Audience:** Executive team / Board — this is a survival-level strategic decision requiring both analytical rigor and a clear action plan.

4. **Constraints:**
   - **Capital asymmetry:** DoorDash has ~$4B+ in cash/credit; we're a mid-sized operator. We cannot sustain a prolonged cash-burning price war.
   - **Time pressure:** DoorDash has announced but presumably not fully launched. There is a window to act before they achieve operational traction.
   - **Geography:** Only 2 of 5 cities are under immediate threat, but the other 3 are likely next if DoorDash succeeds.
   - **Operational lock-in:** Our 200 kitchens represent sunk physical assets with leases and equipment.

5. **Decision this analysis must drive:** A specific competitive response strategy with city-level resource allocation, pricing adjustments, and a 6-12 month timeline.

---

## Step 2 — Framework Selection

This is a competitive strategy problem with an adversarial dynamic (incumbent vs. entrant). The decision tree points to:

- **Prescriptive → needs strategic response design** → Five Forces + Game Theory + Blue Ocean
- **Predictive → needs interaction modeling** → Game Theory (specifically Entry Deterrence, Stackelberg, Bertrand, War of Attrition)

**Selected combination pattern: Adversarial**
```
Our VRIO (what advantages do we have?) 
  → Their Five Forces (what structural position is DoorDash exploiting?)
  → Game Theory (model the strategic interaction)
  → Blue Ocean (find repositioning space if direct fight is unwinnable)
```

**Why this combination, not others:**
- Pure Five Forces would diagnose the industry structure but not model the DoorDash-specific interaction
- Pure Game Theory would model the interaction but miss our resource advantages and their structural position
- SWOT alone would generate a list without the strategic logic connecting diagnosis to action
- The adversarial pattern connects all four: our strengths → their structural position → interaction dynamics → escape routes

**Alternatives considered and rejected:**
- Diagnosis-Prescription pattern (5 Whys → Decision Matrix → Kotter): Not appropriate — this isn't a "root cause" problem. The cause is obvious (DoorDash is entering). The question is what to do about it.
- Funnel pattern (Five Forces → SWOT → RICE): Too passive. SWOT + RICE would generate a prioritized list but wouldn't model the game-theoretic dynamics that are central to competitive response.

---

## Step 3 — Rigorous Application

### 3A. VRIO Analysis — Our Defensible Advantages

| Resource/Capability | V (Valuable?) | R (Rare?) | I (Costly to Imitate?) | O (Organized to Exploit?) | Competitive Implication |
|---------------------|:---:|:---:|:---:|:---:|--------------------------|
| **200 kitchens across 5 cities (physical network)** | ✅ Scale and geographic coverage | ✅ Among pure-play cloud kitchens | ⚠️ Medium — DoorDash can build/lease kitchens with capital | ✅ Already operational | **Temporary advantage** — replicable with capital but takes 12-18 months |
| **Operational expertise (kitchen ops, supply chain, food safety)** | ✅ Core to the business | ⚠️ Moderately — other cloud kitchen operators have it too | ✅ Tacit knowledge, built over years, not transferable via hiring alone | ✅ Embedded in processes | **Sustained advantage** — DoorDash's tech DNA ≠ food operations DNA |
| **Restaurant brand relationships** | ✅ Revenue source | ✅ Built over time, trust-based | ✅ Relationship capital is path-dependent | ⚠️ Depends on contract structure | **Sustained advantage IF** contracts have lock-in; **Temporary** if month-to-month |
| **Local market knowledge (5 cities)** | ✅ Menu optimization, demand patterns | ⚠️ Somewhat — DoorDash has delivery data | ❌ DoorDash has superior demand data from their platform | ✅ | **Competitive parity** — DoorDash's demand data may actually be superior |
| **Multi-city diversification** | ✅ Risk spread across 5 cities | ✅ DoorDash is only entering 2 | ✅ They'd need to invest in all 5 to replicate | ✅ | **Temporary advantage** — strategic buffer for now |

**VRIO Judgment (So What):**
- Our **strongest defensible advantage** is operational expertise — running kitchens profitably is fundamentally different from running a delivery platform. DoorDash will face a learning curve in food preparation logistics, health compliance, equipment maintenance, and multi-brand kitchen workflow management.
- Our **most vulnerable position** is local demand knowledge — DoorDash literally owns the demand data from their delivery platform. They know what customers order, when, and where, at a granularity we can't match.
- Our **time-limited advantage** is the installed base of 200 kitchens. Capital can replicate this, but not overnight. The 12-18 month build-out window is our strategic window.

**Uncertainty flag:** We don't know the structure of our restaurant brand contracts. If they're month-to-month, brands could switch to DoorDash kitchens when offered 30% lower costs. If we have 12-24 month contracts, that's a critical defensive asset. **This is the single most important piece of information to verify before finalizing strategy.**

---

### 3B. Five Forces Analysis — DoorDash's Structural Position

**Industry defined as:** Cloud kitchen infrastructure services (providing kitchen space + operations for restaurant brands to serve delivery orders).

#### Force 1: Threat of New Entrants — HIGH (this is the force that just activated)

DoorDash's entry is precisely this force materializing. Key sub-factors:

- **Capital requirements:** HIGH for a pure startup, but LOW for DoorDash — they already have massive capital reserves and existing infrastructure (logistics network, driver fleet, customer base)
- **Economies of scale:** DoorDash has demand-side economies — they control the customer-facing marketplace. Each kitchen they open immediately has access to DoorDash's order flow.
- **Switching costs for restaurant brands:** LOW if our contracts are short-term. Brands will go where the costs are lower and the order volume is higher.
- **Network effects:** DoorDash has a devastating advantage here — their delivery platform IS the network effect. Cloud kitchens without delivery demand are just empty kitchens.
- **Channel access:** DoorDash IS the channel. They're vertically integrating from distribution into production.

**Judgment:** This is not a typical new entrant. DoorDash is entering from the strongest possible position — they control the demand channel. This is analogous to Amazon launching Amazon Basics: the platform owner becomes the competitor.

#### Force 2: Bargaining Power of Suppliers — MEDIUM

- Our suppliers are food ingredient distributors, kitchen equipment vendors, and commercial real estate landlords
- These are relatively fragmented and substitutable
- DoorDash doesn't change this dynamic significantly
- **However:** If DoorDash operates at larger scale, they may achieve better supplier terms than us

#### Force 3: Bargaining Power of Buyers — HIGH (and getting worse)

- Our "buyers" are restaurant brands who rent kitchen space
- DoorDash's entry gives them a powerful alternative: cheaper kitchens WITH guaranteed delivery demand
- Brand concentration varies, but any single brand can credibly threaten to switch
- **Critical sub-factor — backward integration threat:** DoorDash is literally the buyer (delivery platform) integrating backward into kitchen operations. This is the ultimate buyer power move.

#### Force 4: Threat of Substitutes — MEDIUM

- Substitutes include: restaurant brands operating their own delivery kitchens, dark stores, and direct-to-consumer models
- Ghost kitchen alternatives (Reef Technology, Kitchen United, CloudKitchens) exist but face similar DoorDash pressure
- Not the primary threat vector right now

#### Force 5: Competitive Rivalry — INCREASING TO HIGH

- DoorDash's entry with 30% lower prices signals they're willing to compete on cost
- This may trigger a broader price war across the cloud kitchen industry
- High fixed costs (leases, equipment) in cloud kitchens create pressure to maintain utilization, even at lower prices
- Exit barriers are moderate (lease obligations, equipment depreciation)

**Five Forces Judgment (So What):**

The strongest force is **Force 1 (Threat of New Entrants)** combined with **Force 3 (Buyer Power)** — and they're linked. DoorDash isn't just a new entrant; they're a vertical integrator who controls the demand side. This is structurally the worst kind of competitive threat because:

1. They have information asymmetry in their favor (they see all order data)
2. They can subsidize kitchen operations from platform revenue (cross-subsidy)
3. They can preferentially route orders to their own kitchens (platform self-preferencing)

**This means competing purely on price is a losing game.** DoorDash can sustain losses in cloud kitchens as long as it strengthens their platform ecosystem. We cannot.

---

### 3C. Game Theory Analysis — Modeling the Strategic Interaction

#### Game Structure Identification

This is fundamentally an **Entry Deterrence** game, but with an unusual asymmetry: the "entrant" (DoorDash) is actually MORE powerful than the "incumbent" (us), because they control the demand platform.

**Players:** Us (cloud kitchen incumbent in 5 cities) vs. DoorDash (platform giant entering cloud kitchens in 2 cities)

**DoorDash's strategic type (Bayesian assessment):**
- **Probability they're a "committed entrant" (will stay regardless of our response):** ~70%. DoorDash has publicly announced, which is a costly signal. Public announcements burn reputational capital — retreating would signal weakness to investors and competitors.
- **Probability they're "testing the waters" (will exit if resistance is strong enough):** ~30%. Even large companies abandon vertical integration experiments (see: Amazon restaurants, Google various).

#### Sub-Model 1: Bertrand Competition Analysis (Price War Feasibility)

If we match DoorDash's 30% price cut:

- **Bertrand logic:** With two players competing on price for a homogeneous service, prices converge toward marginal cost. Cloud kitchens have HIGH fixed costs (rent, equipment, staff) and MODERATE variable costs (ingredients, utilities). A 30% price cut likely pushes both players below profitable levels.
- **Asymmetry:** DoorDash can cross-subsidize from platform revenue (~$8B+ annual). We cannot. In a Bertrand price war between an integrated platform and a pure-play operator, the pure-play operator loses.
- **Conclusion: A direct price war is a negative expected value strategy for us.** This is the Bertrand Paradox made real — but worse, because one player has a subsidy the other doesn't.

#### Sub-Model 2: Entry Deterrence Analysis (Can We Deter?)

Reviewing the entry deterrence tactics from the reference:

| Tactic | Feasibility for Us | Assessment |
|--------|-------------------|------------|
| **Limit Pricing** | We'd need to cut prices ~30%+ preemptively. At our scale, this likely isn't sustainable. | ❌ Not credible — DoorDash knows our cost structure |
| **Excess Capacity** | We already have 200 kitchens. Expanding further in the 2 threatened cities would signal commitment. | ⚠️ Risky — locks up capital in the most contested markets |
| **Long-term contracts** | Sign restaurant brands to 12-24 month exclusive contracts NOW, before DoorDash approaches them. | ✅ **Most promising deterrence tactic** — reduces DoorDash's addressable market |
| **Brand loyalty investment** | Invest in service quality and brand relationships to raise switching costs. | ✅ Viable but takes time |
| **Predatory Pricing** | We'd go bankrupt before DoorDash flinches. | ❌ Suicidal |

**Deterrence credibility assessment:** 
Our deterrence threats are WEAK in the 2 targeted cities. We cannot credibly threaten a price war against a player with 100x our capital reserves. The only credible deterrence is contractual lock-in of restaurant brand partners.

#### Sub-Model 3: War of Attrition Analysis

If we do engage DoorDash in the 2 cities:

- **Expected cost:** Both sides burn cash on subsidized pricing. DoorDash's war chest is orders of magnitude larger.
- **Dollar Auction dynamics:** Once we engage in a price war, sunk cost psychology makes it hard to exit. Each month of losses makes us more reluctant to concede ("we've already invested this much").
- **Rational exit point:** We should set a strict maximum loss budget for the 2 contested cities and exit/reposition if reached. Do NOT let sunk cost fallacy drive continued investment.

**War of Attrition Judgment:** Engaging in an attrition war in the 2 cities is NEGATIVE expected value. DoorDash has demonstrated willingness to lose billions in market share fights (see: DoorDash vs. Uber Eats in delivery). We would be the second-highest bidder in a dollar auction — paying but not winning.

#### Sub-Model 4: Stackelberg Analysis (Who Is the Leader?)

Counterintuitively, **DoorDash is the Stackelberg leader** even though we're the incumbent:

- DoorDash has moved first (announced entry with 30% lower pricing)
- Their move is a credible commitment (public announcement + capital investment)
- We are the **follower** who must react to their established position

As a Stackelberg follower, our best response is NOT to match the leader's aggressive move (that's Bertrand suicide). Instead, we should **optimize our residual position** — find the best response given that DoorDash's move is locked in.

#### Sub-Model 5: Repeated Game / Folk Theorem Considerations

This is a repeated game, not a one-shot. Important implications:

- **Tit-for-Tat logic:** If we retaliate aggressively in the 2 cities, DoorDash may interpret this as "this company will fight for every city" and slow expansion into our other 3 cities. There's signaling value in fighting even if we lose the specific battle.
- **But:** Aggressive retaliation only works as a signal if DoorDash believes we can sustain it. If we retaliate and then collapse financially, the signal is "this company is desperate and irrational" — which accelerates their expansion.
- **Optimal signaling strategy:** Measured resistance (not capitulation, not all-out war) combined with visible strengthening of our position in the other 3 cities.

**Game Theory Synthesis (So What):**

| Strategy | Expected Outcome | Risk |
|----------|-----------------|------|
| Price war in 2 cities | Negative EV. We lose the war of attrition. | HIGH — bankruptcy risk |
| Complete capitulation (exit 2 cities) | Lose 40% of footprint. DoorDash emboldened to enter remaining 3. | HIGH — signals weakness |
| Selective defense + contract lock-in | Retain highest-value accounts in 2 cities, cede price-sensitive segment to DoorDash | MODERATE — requires fast execution |
| Differentiation + fortify remaining 3 cities | Avoid Bertrand trap, build defensible position where DoorDash hasn't arrived yet | LOW-MODERATE — depends on execution speed |

**The game theory analysis converges on a clear recommendation: DO NOT engage in a price war. Instead, play an asymmetric game.**

---

### 3D. Blue Ocean Strategy (ERRC) — Finding Uncontested Space

If direct price competition is a losing game, where is the uncontested space?

**Strategy Canvas — Current Industry Competitive Factors:**

```
Factor                  Us (now)    DoorDash Cloud Kitchens
─────────────────────── ────────    ──────────────────────
Price                   Medium      High (30% lower = high offering)
Delivery speed          Medium      High (owns the logistics)  
Kitchen quality         High        Unknown (new operation)
Multi-brand capability  High        Medium (learning curve)
Menu customization      High        Low (standardized)
Restaurant brand support Medium      Low (platform mindset)
Data & demand insights  Low         Very High (owns the platform)
Order channel diversity Low         Very Low (DoorDash-only)
Local food expertise    High        Low (no food operations DNA)
```

**ERRC Four Actions:**

| Action | What | Rationale |
|--------|------|-----------|
| **Eliminate** | Competing on base price in the 2 contested cities for price-sensitive accounts | We cannot win this. Let DoorDash have the low end. |
| **Reduce** | Dependence on DoorDash as an order channel | Currently a vulnerability. Reduce from ~40-60% of orders to <30% over 12 months. |
| **Raise** | Multi-brand kitchen complexity management; Restaurant brand success support (menu engineering, demand analytics we provide TO brands); Food safety and quality certifications | These are operational capabilities DoorDash can't replicate from a tech platform. |
| **Create** | Multi-platform order aggregation (DoorDash + Uber Eats + direct ordering + catering); "Kitchen-as-a-Service" premium tier (brands get a full launch package, not just kitchen space); Revenue sharing models (align our revenue with brand success, not just rent) | DoorDash CANNOT offer multi-platform aggregation because they're locked to their own platform. This is our structural advantage. |

**Blue Ocean Judgment (So What):**

The key insight from ERRC is: **DoorDash's greatest strength (platform ownership) is also their constraint.** They cannot offer multi-platform order aggregation — it would undermine their core delivery business. This creates a structural "Blue Ocean" for us:

- Position as the **platform-agnostic cloud kitchen** — "We work with ALL delivery platforms, not just one"
- This is valuable to restaurant brands who don't want to be locked into DoorDash's ecosystem
- It's particularly valuable to brands who get significant orders from Uber Eats, Grubhub, or direct channels

---

## Step 4 — Combine & Narrate (Adversarial Synthesis)

### The Strategic Logic in One Paragraph

Our VRIO shows operational expertise and multi-city presence as our strongest assets, but our capital position makes a price war suicidal. Five Forces reveals DoorDash's entry is structurally devastating because they control the demand channel — this isn't a normal new entrant, it's backward integration by the platform owner. Game theory modeling across five sub-models converges on a single conclusion: direct price competition (Bertrand) is negative expected value; war of attrition is unwinnable; and our only credible deterrence is contractual lock-in. Blue Ocean analysis reveals the escape route: DoorDash's platform ownership constrains them from offering multi-platform aggregation, creating structural uncontested space for a "platform-agnostic Kitchen-as-a-Service" positioning.

### Recommended Strategy: "Fortress & Flanking"

**Phase 1: Emergency Defensive (Weeks 1-4)**

| Action | City Scope | Purpose |
|--------|-----------|---------|
| Lock in top restaurant brand partners with 18-24 month contracts with improved terms (5-10% rent reduction + performance bonuses) | 2 contested cities FIRST, then all 5 | Entry deterrence via contractual lock-in. Reduce DoorDash's addressable market. Cost: ~$X/month in rent reduction. Worth it if it blocks DoorDash from reaching critical mass. |
| Identify which accounts are "price-sensitive" vs "quality-sensitive" vs "platform-diverse" | 2 contested cities | Segment our customer base to know WHO we'll fight for and WHO we'll let go |
| Set a maximum loss budget for the 2 contested cities | Corporate | War of Attrition exit point. If cumulative losses exceed $Y over 6 months, execute orderly retreat from low-value positions. No sunk cost escalation. |

**Phase 2: Asymmetric Repositioning (Months 2-6)**

| Action | Purpose | Game-Theoretic Logic |
|--------|---------|---------------------|
| Launch "Multi-Platform Kitchen" offering: integrate DoorDash + Uber Eats + Grubhub + direct ordering into unified kitchen operations | Create the value proposition DoorDash structurally cannot offer | Blue Ocean — this is our ERRC "Create" action. DoorDash will never route orders to competitors' platforms. |
| Upgrade to "Kitchen-as-a-Service" premium positioning: menu engineering support, demand analytics, launch packages for new brands | Move up the value chain from landlord to strategic partner | VRIO exploitation — operational expertise is our sustained advantage. Convert it from implicit to explicit value. |
| Develop direct-ordering capability for restaurant brands (white-label ordering + local delivery partnerships) | Reduce dependency on any single platform (including DoorDash) | Addresses Five Forces vulnerability — reduce buyer (DoorDash) power by diversifying channels |
| Invest in operational excellence certifications (food safety, kitchen efficiency metrics, brand success metrics) | Raise switching costs — make our quality visible and verifiable | Signaling — costly signal of quality that DoorDash (new to food ops) cannot quickly replicate |

**Phase 3: Fortification & Selective Expansion (Months 6-12)**

| Action | Purpose |
|--------|---------|
| Fortify the 3 uncontested cities: sign long-term contracts, deepen brand relationships, establish multi-platform capability as the standard | Pre-empt DoorDash expansion. Make the other 3 cities less attractive entry targets. |
| In the 2 contested cities: retain premium/multi-platform accounts, cede pure-price accounts to DoorDash | Optimize for profitability, not market share. Let DoorDash win the price-sensitive segment (which is low-margin anyway). |
| Explore strategic partnerships: Uber Eats or Grubhub may be interested in a cloud kitchen partner that ISN'T DoorDash | Coopetition logic — DoorDash's competitors have an incentive to support us as a counterweight |
| Evaluate M&A of smaller cloud kitchen operators in new cities where DoorDash hasn't entered | Stackelberg — become the first mover in new markets before DoorDash expands |

### What We're NOT Doing (and Why)

| Rejected Strategy | Why |
|-------------------|-----|
| Matching DoorDash's 30% price cut | Bertrand logic: price war converges to marginal cost. DoorDash can cross-subsidize; we can't. Negative EV. |
| Exiting the 2 cities entirely | Signals weakness (repeated game logic). DoorDash would immediately target the next 2 cities. |
| Raising prices to "go premium" in contested cities | The demand-side data advantage DoorDash has means premium positioning must be backed by genuinely different value, not just higher prices. |
| Lobbying for antitrust / platform self-preferencing regulation | Valid long-term play but cannot be the primary strategy. Regulatory timelines (2-5 years) are too slow for a survival-level competitive threat. Worth pursuing in parallel but NOT as the main response. |

---

## Assumptions, Uncertainties, and MECE Verification

### Key Assumptions (flagged)

1. **DoorDash will self-preference their own kitchens on their platform** (routing more orders to DoorDash Cloud Kitchens). If they don't, the competitive threat is significantly lower. *Confidence: 80% — platform self-preferencing is the standard playbook (see: Amazon Basics, Google Shopping).*

2. **Restaurant brands are price-sensitive enough that a 30% cost reduction will cause significant switching.** If brands value quality and stability over cost, the threat is lower. *Confidence: 60% — varies by brand size. Large established brands (McDonald's, Wendy's) won't switch for 30%. Smaller emerging brands are highly price-sensitive.*

3. **DoorDash will expand to remaining cities if they succeed in the initial 2.** *Confidence: 85% — consistent with DoorDash's historical pattern of city-by-city expansion.*

4. **We have 3-6 months before DoorDash achieves operational traction.** *Confidence: 50% — depends on their execution speed and whether they're building new kitchens or acquiring existing ones.*

### MECE Verification

**Strategic options decomposition:** Response strategies to DoorDash entry can be decomposed into:
- **Fight** (price competition in contested markets) → Rejected via Bertrand/War of Attrition analysis
- **Flight** (exit contested markets) → Rejected via repeated game signaling analysis  
- **Fortify** (strengthen defensible positions) → Selected: contract lock-in + 3-city fortification
- **Flank** (find uncontested space) → Selected: multi-platform positioning + KaaS premium tier

✅ MECE check: Fight/Flight/Fortify/Flank covers the full response space. Each is mutually exclusive (different strategic posture). Collectively exhaustive (there is no fifth posture — you either compete directly, retreat, defend, or reposition).

**Geographic decomposition:**
- 2 contested cities: Selective defense + accept partial share loss
- 3 uncontested cities: Fortify preemptively
- New cities (not yet present): Evaluate Stackelberg first-mover expansion

✅ MECE check: All geographic segments covered.

**Customer segment decomposition:**
- Price-sensitive brands (small, emerging): Likely to switch to DoorDash → let them go
- Quality-sensitive brands (established, multi-location): Defensible with operational excellence positioning
- Platform-diverse brands (using multiple delivery apps): Our strongest segment → "Multi-Platform Kitchen" is designed for them

✅ MECE check: Segments are mutually exclusive (a brand's primary decision driver) and collectively exhaustive.

---

## Summary: Three Things to Do Monday Morning

1. **Call your top 10 restaurant brand partners in the 2 contested cities.** Offer improved contract terms (rent reduction + performance alignment) in exchange for 18-24 month commitments. Every contract signed before DoorDash approaches them is a kitchen they can't fill.

2. **Set an explicit loss budget ceiling for the 2 contested cities.** Write down a number. If cumulative losses exceed this number, trigger an orderly retreat from low-value positions — no escalation, no "just one more quarter." This is the War of Attrition exit rule.

3. **Brief the product team on "Multi-Platform Kitchen" as the top strategic initiative.** This is the Blue Ocean move that DoorDash structurally cannot match. Begin integration with Uber Eats, Grubhub, and direct-ordering solutions within 60 days.

---

*Analysis generated using Strategic Analysis Skill — Mode B (Full Analysis), Adversarial combination pattern: VRIO → Five Forces → Game Theory (5 sub-models: Bertrand, Entry Deterrence, War of Attrition, Stackelberg, Repeated Games/Folk Theorem) → Blue Ocean ERRC.*
