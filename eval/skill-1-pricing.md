# Skill-On Evaluation — Test Case 1: Pricing Strategy

**Prompt:** A B2B SaaS company sells a compliance monitoring tool. They currently charge a flat $500/month regardless of company size. Customers range from 10-person startups to 5,000-person enterprises. Design a better pricing strategy.

**Mode:** B (Full Analysis) — complex prescriptive problem requiring multiple frameworks

**References loaded:** `04-pricing-monetization.md`, `09-negotiation.md`

---

## Step 1 — Problem Diagnosis

1. **Core problem:** A flat $500/month price for a compliance monitoring tool across 10-person startups to 5,000-person enterprises is a classic **Minivation** — the product delivers significant value to larger customers but systematically under-captures it. Meanwhile, the same price may over-charge the smallest customers, suppressing acquisition.

2. **Problem type:** **Prescriptive** (What to do) — design a pricing structure that captures value proportional to customer size and usage.

3. **Audience:** Company leadership and product team making a pricing restructure decision.

4. **Constraints:**
   - Existing customer base must be migrated without mass churn
   - 500× range in company size (10 → 5,000 employees) means extreme WTP variance
   - Compliance tools are sticky (high switching cost), which gives pricing power but also means customers will push back hard on perceived unfairness
   - B2B procurement: enterprise buyers negotiate, startups self-serve

5. **Decision to drive:** What value metric, tier structure, feature packaging, and price points to adopt — plus a migration plan for existing customers.

---

## Step 2 — Framework Selection

This is a **Prescriptive pricing problem**. The decision tree points to:

| Framework | Why Selected |
|-----------|-------------|
| **Monetizing Innovation (9 Rules)** | Master framework — diagnose the current failure type, guide the redesign |
| **Leader/Filler/Killer (L/F/K)** | Classify features before packaging — prevents Feature Shock and Killer mistakes |
| **Good/Better/Best (G/B/B)** | Tier design for the 500× customer size range |
| **Value Metric Selection** | The single most critical structural decision |
| **WTP Analysis** | Validate assumptions about what different segments will pay |
| **BATNA/ZOPA** | Negotiation guardrails for enterprise deals |

**Combination pattern:** Funnel — diagnose failure → classify features → design tiers → validate with WTP → arm sales with negotiation tools.

**Alternatives considered but deprioritized:**
- Conjoint Analysis: gold standard but requires n≥200 respondents and significant time/cost — recommend for Phase 2
- Usage-Based Pricing: considered as a component (see hybrid model below), but pure usage-based creates unpredictability that compliance buyers dislike
- Penetration vs Skimming: not applicable — this is a repricing, not a launch

---

## Step 3 — Rigorous Application

### 3A. Diagnosis: Why Flat $500/month Fails (Monetizing Innovation Rule 2)

The current pricing is a **Minivation** — one of the four failure types from Simon-Kucher's methodology:

| Failure Type | Definition | Does It Apply? |
|-------------|-----------|---------------|
| Feature Shock | Overloaded product, customers confused | Possibly — but not the primary issue |
| **Minivation** | **Valuable product, systematically underpriced** | **Yes — enterprise customers get $500/mo for 5,000 people** |
| Hidden Gem | Great product, buried | No — they have customers across segments |
| Undead | Nobody wants it | No — they have paying customers |

**Evidence of Minivation:**
- A 5,000-person enterprise pays $0.10/employee/month for compliance monitoring. That's absurd. Compliance failure at that scale = millions in regulatory fines. The product is delivering enormous value and capturing almost none of it.
- A 10-person startup pays $50/employee/month — potentially prohibitive for a small team, suppressing acquisition.
- **The same price for a 10-person company and a 5,000-person company violates Rule 2** ("Don't Default to One-Size-Fits-All"): "Prince Charles and Ozzy Osbourne are the same age and gender but completely different."

### 3B. Feature Classification: Leader / Filler / Killer

Before designing tiers, classify features by WTP impact. This prevents the two most common packaging mistakes: (1) giving away Leaders in the entry tier, and (2) charging for Killers.

| Feature | Classification | Rationale |
|---------|---------------|-----------|
| Core compliance monitoring (policy tracking, violation alerts) | **Leader** | This is what customers are buying. High WTP, high differentiation. It's the reason the deal exists. |
| Compliance reporting (audit-ready reports, evidence exports) | **Leader** | Directly tied to the core value proposition — proving compliance to regulators. |
| Dashboard & analytics | **Filler** | Nice to have, adds perceived value, but nobody buys a compliance tool for its dashboard. Bundle it. |
| Email notifications | **Filler** | Expected feature, low WTP individually but adds to the package. |
| SSO / SAML integration | **Killer** | ⚠️ **This is the trap.** Charging for SSO is the most common B2B SaaS pricing mistake. Enterprise buyers consider SSO a security baseline, not a premium feature. Charging for it creates intense resistance and can kill deals. **Must be included free in all tiers.** |
| API access | **Leader** (for enterprise) | Enterprises need API access to integrate with GRC platforms. High WTP for large customers, irrelevant for startups. Put in the upper tier. |
| Custom compliance frameworks/policies | **Leader** | Enterprises have unique regulatory requirements. High customization WTP. |
| Multi-entity/subsidiary support | **Leader** (for enterprise) | Only relevant for large organizations, but extremely high WTP when needed. |
| Dedicated CSM / priority support | **Filler** (for enterprise) | Expected at enterprise price points; differentiates tiers but isn't the buying reason. |
| Advanced audit trail (immutable logs, chain of custody) | **Leader** | Directly addresses regulatory requirements. High WTP in regulated industries. |

**Key insight:** SSO/SAML is a **Killer feature**. The reference is explicit: "Pushing a Killer as a Leader (forcing customers to pay) drives them away." Many SaaS companies gate SSO behind enterprise tiers — this is a well-documented anti-pattern in compliance/security tooling where SSO is table stakes.

### 3C. Value Metric Selection

The value metric is the single most critical pricing decision. Apply the Three Tests:

| Candidate Metric | Value Alignment | Growth Alignment | Understandability | Verdict |
|-----------------|----------------|-----------------|-------------------|---------|
| **Per user/seat** | ✅ More users monitored = more compliance value | ✅ As company grows, seats grow naturally | ✅ "Pay per monitored user per month" — instant | **Best fit** |
| Per policy/framework | ❌ More policies ≠ more value necessarily | ❌ Doesn't scale with company growth | ⚠️ Moderate | Reject |
| Flat rate | ❌ 10-person and 5,000-person get same value? No. | ❌ No natural expansion revenue | ✅ Simple | **Current (broken)** |
| Per violation/alert | ❌ Perverse incentive — better compliance = less revenue | ❌ Inversely aligned | ⚠️ Confusing | Reject |
| Per entity/subsidiary | ⚠️ Partial — large companies have multiple entities | ⚠️ Only scales with M&A, not organic growth | ✅ Clear | Supplement only |

**Decision: Per-seat (monitored user) as primary metric**, with entity-based add-on for multi-subsidiary enterprises.

**Why not pure usage-based?** Compliance buyers need cost predictability — finance teams budget for compliance annually. Per-seat gives predictability while still scaling with value. Reference: "When NOT to use usage-based: Customers demand cost predictability (finance teams dislike variable expenses)."

### 3D. Good / Better / Best Tier Design

**Design principles from reference:**
- Good ≤ 30% of customers (entry), Better + Best ≥ 70% (revenue driver)
- Price jump between tiers must correspond to clear feature differences
- Best's key purpose: make Better look reasonable (Price Anchoring)
- Differences must be understandable in 30 seconds

| | **Starter** (Good) | **Professional** (Better) | **Enterprise** (Best) |
|---|---|---|---|
| **Target** | 10-50 employees | 50-500 employees | 500+ employees |
| **Price** | $8/user/month | $15/user/month | $25/user/month |
| **Core monitoring** | ✅ Standard frameworks | ✅ Standard + extended | ✅ All + custom |
| **Compliance reports** | Basic (PDF export) | Advanced (scheduled, branded) | Full audit package (immutable, chain-of-custody) |
| **SSO/SAML** | ✅ Included | ✅ Included | ✅ Included |
| **API access** | ❌ | ✅ Read-only | ✅ Full read/write |
| **Multi-entity** | ❌ | ❌ | ✅ |
| **Custom frameworks** | ❌ | ❌ | ✅ |
| **Support** | Email (48h) | Priority (24h) + Slack | Dedicated CSM + SLA |
| **Dashboards** | Basic | Advanced analytics | Custom dashboards + BI export |
| **Effective monthly for 10 ppl** | **$80** | $150 | $250 |
| **Effective monthly for 100 ppl** | $800 | **$1,500** | $2,500 |
| **Effective monthly for 1,000 ppl** | N/A | $15,000 | **$25,000** |
| **Effective monthly for 5,000 ppl** | N/A | N/A | **$125,000** (w/ volume discount: ~$80K-100K) |

**Revenue impact analysis (vs flat $500/mo):**

| Segment | Old Revenue | New Revenue | Change |
|---------|------------|------------|--------|
| 10-person startup | $500/mo | $80/mo (Starter) | -84% — but **acquisition increases** |
| 100-person company | $500/mo | $1,500/mo (Professional) | **+200%** |
| 1,000-person company | $500/mo | $25,000/mo (Enterprise) | **+4,900%** |
| 5,000-person enterprise | $500/mo | ~$100,000/mo (w/ discount) | **+19,900%** |

The Minivation correction is massive. The flat $500 was leaving potentially **99%+ of enterprise value on the table**.

**Volume discounts (enterprise tier only):**
- 500-999 seats: list price ($25/user)
- 1,000-2,499 seats: 15% discount ($21.25/user)
- 2,500-4,999 seats: 25% discount ($18.75/user)
- 5,000+ seats: 35% discount ($16.25/user) — custom negotiation

**Annual commitment discount:** 15% off monthly rate (not more — reference warns "Annual discount too steep erodes margins without improving retention").

### 3E. WTP Validation Approach

Before launching, validate the tier design with real customer data:

**Phase 1 — Van Westendorp (quick, cheap, survey-based):**
Run with 20-30 existing customers across each segment. Four questions per tier:
1. At what per-user price would you consider this tier **too cheap** to trust?
2. At what per-user price would it be a **bargain**?
3. At what per-user price does it start to feel **expensive** but you'd still consider it?
4. At what per-user price is it **too expensive** to ever consider?

The four curves intersect to give the Acceptable Price Range (PMC to PME) and the Optimal Price Point (OPP). Check that our proposed prices fall within or near these ranges.

**Phase 2 — Conjoint Analysis (gold standard, later):**
Once you have more data, run Choice-Based Conjoint with n≥200 to quantify each feature's part-worth utility and optimize feature-price combinations.

**Expected WTP by segment (hypothesis to validate):**

| Segment | Estimated WTP per user/month | Rationale |
|---------|------------------------------|-----------|
| Startups (10-50) | $5-12 | Limited budget, compliance is "nice to have" unless regulated |
| Mid-market (50-500) | $12-25 | Growing compliance needs, budget exists, comparison to hiring a compliance person ($8K+/mo) |
| Enterprise (500+) | $20-40 | Compliance is mandatory, fines are existential, cost per user is trivial vs. risk |

Our proposed pricing ($8 / $15 / $25) sits within these ranges. The Starter tier is intentionally at the upper end of startup WTP to establish a quality floor, and the Enterprise tier has headroom for negotiation.

### 3F. Price Communication (Monetizing Innovation Rule 7)

**Value Statement Formula:**
> "We help you **monitor compliance across your entire organization in real-time**, so you have **complete audit-ready evidence within 24 hours of any regulatory request**."

**Don't say:** "$15 per user per month"
**Do say:** "For less than the cost of one hour of a compliance consultant, you get continuous monitoring of your entire team."

**Build an ROI Calculator (Rule 6):**
- Input: Number of employees, industry, current compliance spend (manual audits, consultants, tools)
- Output: "You're spending $X annually on compliance. Our platform costs $Y — that's a Z% reduction with 10× better coverage."
- In sales conversations, **lead with value, then reveal price** (flip the typical SaaS demo sequence)

### 3G. Behavioral Pricing Elements (Rule 8)

1. **Decoy effect:** The three tiers already create this — Professional (the target tier) looks most reasonable compared to Enterprise (the anchor) and Starter (too basic for most).

2. **Charm pricing:** Less relevant in B2B — enterprise procurement isn't swayed by $24.99 vs $25. Keep round numbers for clarity.

3. **Annual pricing presentation:** Show monthly rate, then "Save 15% with annual billing" — framing the annual as a savings, not the monthly as a penalty.

### 3H. Pricing Integrity (Rule 9)

**Three-step response to "you're too expensive":**

| Step | Action | Script |
|------|--------|--------|
| 1 | Add value | "Let me show you the ROI calculator — most companies in your industry see 300% ROI within 6 months." |
| 2 | Adjust terms | "We can do quarterly billing instead of annual to reduce the upfront commitment." |
| 3 | Adjust scope | "We could start with the Professional tier for your core compliance team, then expand as you see results." |
| Last resort | Adjust price | Only with something in return: longer contract, case study rights, referral commitment |

**Never give unconditional discounts.** Reference: "Discounts are poison — once you give a discount, customers expect discounts forever."

---

## Step 4 — Negotiation Guardrails (BATNA/ZOPA)

For enterprise deals ($500+ seats), sales needs negotiation frameworks:

### Your BATNA (as the vendor)

Before each deal, assess:
- **Alternative A:** Other enterprise prospects in pipeline (value of this deal vs. opportunity cost)
- **Alternative B:** Time spent on this deal could go to product development or other segments
- **Alternative C:** The seat is not perishable — another enterprise will come

**Key insight:** When your product is differentiated (compliance monitoring with specific features), your BATNA is stronger than you think. Don't negotiate from fear.

### ZOPA Mapping (per deal)

```
Your range:    [$16.25/user (max volume discount) ————— $25/user (list price)]
Their range:   [Their ideal (probably $8-10) ————— Their ceiling ($30-40, based on risk/value)]
ZOPA:          ~$16-25/user (negotiation happens here)
```

### Anchoring Strategy

- **Always anchor first** at list price ($25/user/month)
- Support with objective criteria: comparable tools, compliance consultant costs, regulatory fine exposure
- **Never anchor from the volume discount** — that's your concession space

### Concession Plan

```
Concession 1: 10% volume discount ($22.50/user)     → In exchange for: Annual commitment
Concession 2: 15% discount ($21.25/user)             → In exchange for: 2-year contract
Concession 3: 20% discount ($20/user)                → In exchange for: Case study rights + referral commitment
Floor: 35% discount ($16.25/user)                    → In exchange for: 3-year contract + logo rights + reference calls
```

**Diminishing concession sizes signal approaching the floor:** 10% → 5% → 5% → (the reference says this signals "I'm nearing my limit").

### Multi-Issue Logrolling Opportunities

| Issue | Value to You | Value to Buyer |
|-------|-------------|---------------|
| Price per seat | High | High |
| Contract length | High (revenue stability) | Low (will use it anyway) |
| Logo/case study rights | High (marketing) | Low (usually don't care) |
| Custom integrations | Medium (one-time build) | High (they need it) |
| Payment terms (net-30 → net-60) | Low (cash flow impact minimal) | High (procurement loves it) |

**Logroll:** Give extended payment terms + a custom integration (low cost to you, high value to them) → Get a 2-year contract + case study rights + list price (high value to you, low cost to them).

---

## Step 5 — Migration Strategy & Risk Assessment

### Existing Customer Migration

This is the highest-risk element of the repricing. The reference on Pricing Integrity applies: protect the perception of fairness.

**Strategy: Grandfather + Sunset**
1. **Months 1-3:** Announce new pricing. Existing customers stay on $500/mo.
2. **Months 4-6:** Existing customers choose a tier. Any customer whose new price would be **lower** (startups) migrates immediately — instant goodwill.
3. **Months 7-12:** Customers whose new price would be **higher** (100+ employees) get a graduated transition: 50% of the new price in Q3, 75% in Q4, 100% in Year 2.
4. **Year 2+:** All customers on new pricing.

**Risk mitigation:** Enterprises currently paying $500/mo for 1,000+ users will see 50×+ price increases. This requires a **Challenger Sale** approach (reference: Negotiation): teach them that $500/mo for enterprise compliance monitoring was underpriced, reframe around value and regulatory risk, then introduce the new structure as an alignment of price with value.

### Assumptions & Uncertainty

| Assumption | Confidence | Risk if Wrong | Mitigation |
|-----------|-----------|--------------|------------|
| Per-seat is the right value metric | High | Customers suppress seat counts | Monitor active vs. licensed seats |
| $8/$15/$25 is in the right range | Medium | Could be too high for startups or too low for enterprise | Van Westendorp validation before launch |
| SSO should be free | High | None — this is well-established best practice | N/A |
| Enterprise WTP is $20-40/user | Medium | Could be lower in less-regulated industries | Segment by industry, not just size |
| Migration won't cause mass churn | Medium | Enterprise customers at $500/mo may resist aggressively | Grandfather period + ROI demonstration |

---

## Therefore We Should...

1. **Immediately:** Run Van Westendorp surveys with 20-30 existing customers per segment to validate price points
2. **Month 1:** Classify all features using L/F/K with the product team. Remove SSO from any premium tier.
3. **Month 2:** Launch the new pricing page with G/B/B structure for new customers only
4. **Month 3:** Build and deploy an ROI Calculator for sales conversations
5. **Months 4-12:** Migrate existing customers using the graduated approach above
6. **Ongoing:** Train sales on BATNA/ZOPA/Concession frameworks for enterprise negotiations
7. **Phase 2 (6+ months):** Run Conjoint Analysis to optimize feature-price combinations

**Expected impact:** Based on the customer size distribution, total revenue should increase 5-20× depending on enterprise concentration, while startup acquisition improves due to the lower entry price.
