# Example: SaaS Pricing Strategy Design

> This is an example output from the **strategic-analysis** skill, demonstrating the full 5-step process. The scenario is fictional.

> **Scenario:** An enterprise compliance monitoring SaaS company needs to design its pricing strategy. They currently charge a flat monthly fee of $5,000/month but are losing deals to competitors with more flexible pricing. Their product monitors employee AI tool usage for regulatory compliance — tracking who uses what, flagging policy violations, and generating audit-ready reports.

---

## Step 1 — Problem Diagnosis

1. **Core problem:** Flat pricing doesn't match how different customers perceive value, causing lost deals at both ends — small companies think $5,000 is too expensive, large enterprises think it's suspiciously cheap.
2. **Problem type:** **Prescriptive** — What monetization model and tier structure should we adopt?
3. **Audience:** CEO + Head of Sales (internal decision), then Sales team (execution).
4. **Constraints:** Must migrate existing customers without churn spike; engineering has ~6 weeks for billing changes.
5. **Decision to drive:** New pricing page + sales playbook by Q2 launch.

---

## Step 2 — Framework Selection

| Framework | Role | Why chosen |
|-----------|------|------------|
| **Monetizing Innovation Rules 1-4** | Strategic foundation | Rule 1 (WTP early), Rule 2 (segment), Rule 3 (bundle), Rule 4 (monetization model) directly address the problem |
| **Good/Better/Best (G/B/B)** | Tier design | The classic 3-tier SaaS structure — need to design what goes where |
| **Leader/Filler/Killer (L/F/K)** | Feature classification | Decide which features drive purchase vs. which destroy deals if charged separately |
| **WTP Analysis** | Data collection | Need actual customer willingness-to-pay data, not guesses |
| **BATNA/ZOPA** | Sales enablement | Sales team needs negotiation framework for price discussions |

**Why not Cost-Plus pricing?** The product's marginal cost per seat is near-zero (cloud infrastructure). Cost-plus would underprice the value delivered. This is a value-based pricing problem.

**Why not Usage-Based alone?** Compliance monitoring value isn't proportional to usage volume — a company that uses the tool less isn't getting less compliance protection. Per-seat better reflects the governance coverage value.

---

## Step 3 — Rigorous Application

### A. Feature Classification (L/F/K)

Before designing tiers, classify every feature:

| Feature | Classification | Reasoning |
|---------|---------------|-----------|
| AI usage dashboard | **Leader** | #1 reason customers buy — "see what everyone is doing" |
| Policy violation alerts | **Leader** | Compliance officers need this to sleep at night |
| Audit-ready reports | **Leader** | Regulatory requirement, high WTP |
| Custom policy rules | **Filler** | Nice-to-have, adds perceived value in bundles |
| SSO/SAML integration | **Killer** | Enterprise expectation — charging for this kills deals |
| API access | **Filler** | Power users want it, most don't care |
| Dedicated CSM | **Filler** | Differentiates higher tiers without feature development |
| Real-time streaming | **Filler** | Large enterprises want it, SMBs don't need it |
| Multi-platform monitoring | **Leader** | Extends value beyond one AI tool |

**Key judgment:** SSO is a Killer — enterprise buyers expect it included. Charging for SSO at any tier will lose deals. Include it in Better and Best, make it an add-on (not a gate) for Good.

### B. Value Metric Selection

| Metric | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Per-seat** | Simple, predictable, scales with company size | Customers may argue "seats ≠ value" | ✅ Primary metric |
| **Per-AI-tool monitored** | Ties to coverage breadth | Complex to explain, fluctuates | Add-on only |
| **Flat fee** | Simplest | Doesn't scale, current problem | ❌ Reject |
| **Usage-based (events)** | Aligns cost with activity | Unpredictable bills, compliance value isn't proportional | ❌ Reject |

**Decision:** Per-seat pricing with volume tiers. Seats represent **governance coverage** — 500 monitored employees deliver 10x the compliance value of 50. This is a value metric, not a cost metric.

### C. Good/Better/Best Tier Design

| | Good | Better | Best |
|---|---|---|---|
| **Target** | SMBs, 50-200 employees | Mid-market, 200-1,000 | Enterprise, 1,000+ |
| **Monitored seats** | Up to 200 | Up to 1,000 | Unlimited |
| **AI usage dashboard** | ✅ | ✅ | ✅ |
| **Policy violation alerts** | ✅ Email only | ✅ Email + Slack + Teams | ✅ + Custom webhooks |
| **Audit reports** | Monthly summary | Weekly + on-demand | Real-time + custom |
| **Custom policy rules** | 5 rules | 25 rules | Unlimited |
| **AI platforms monitored** | 1 | 3 | Unlimited |
| **SSO/SAML** | Add-on | ✅ | ✅ |
| **API access** | — | ✅ | ✅ |
| **Dedicated CSM** | — | — | ✅ |
| **SLA** | 99.5% | 99.9% | 99.99% + custom |
| **Price (annual)** | $8/seat/mo | $15/seat/mo | Custom (starting $12/seat/mo at scale) |
| **Minimum commit** | $800/mo (100 seats) | $3,000/mo (200 seats) | $12,000/mo (1,000 seats) |

**Design rationale:**
- **Good → Better jump** is clear: multi-platform monitoring + real-time alerts + API. These are the features mid-market actually needs.
- **Best exists partly for anchoring** — even if few buy it, it makes Better look reasonable.
- **Best per-seat price is lower** — volume discount rewards large enterprise commitment while maintaining higher total contract value.
- **Ideal distribution target:** Good ≤ 25%, Better 55-65%, Best 15-20%.

### D. WTP Validation Design

Before launching, validate with Van Westendorp (4 questions to 30+ prospects):

1. At what per-seat price would this feel **too cheap** (you'd question quality)?
2. At what price is it a **good deal**?
3. At what price does it start feeling **expensive** but you'd still buy?
4. At what price is it **too expensive**, no matter what?

**Expected outcome:** Acceptable price range of $6-20/seat/mo, with IDP (Indifference Price) around $12-14. Our Better tier at $15 is at the upper end — defensible if value communication is strong.

### E. ROI Calculator Concept

Sales needs a value calculator, not just a price sheet:

```
Inputs:
- Number of AI tool users (seats)
- Current compliance staff hours/month
- Estimated cost of a single data breach or regulatory fine

Outputs:
- Annual platform cost (auto-selects tier)
- Hours saved on manual compliance monitoring
- Risk reduction (% of unmonitored usage eliminated)
- ROI = (Hours saved × hourly rate + Risk reduction value) / Platform cost
- Typical result: 300-500% ROI in Year 1
```

**Key insight (Rule 7):** The customer should see "300% ROI" not "$15/seat/month." Value communication transforms the price conversation.

---

## Step 4 — Combine & Narrate

The frameworks chain logically:

```
WTP Analysis (what will they pay?)
  → L/F/K Classification (what goes in each tier?)
    → G/B/B Tier Design (3 concrete packages)
      → ROI Calculator (value > price narrative)
        → BATNA/ZOPA (negotiation guardrails)
```

### Sales Negotiation Guardrails (BATNA/ZOPA)

| Element | Our side | Customer side |
|---------|----------|---------------|
| **BATNA** | Other pipeline deals; product demo for lead gen | Build in-house; use competitor; do nothing (risk) |
| **Reservation price** | Better tier at 20% discount max | Likely $10-12/seat (based on competitor benchmarks) |
| **ZOPA** | $12-15/seat for Better tier | Exists if we demonstrate ROI clearly |
| **Anchoring strategy** | Always present Best tier first → Better looks reasonable | — |

**Rule 9 — When customer pushes back on price:**
1. First: Add value (extend onboarding, include extra platform, add training)
2. Second: Adjust terms (annual vs. monthly, longer commitment = lower rate)
3. Third: Adjust scope (fewer seats at same per-seat price)
4. Last resort: Discount — maximum 20%, requires VP approval, never without getting something back

---

## Step 5 — Deliverables

### For the CEO
- Go/No-Go: **Go** with 3-tier structure. Flat pricing is the #1 reason for lost deals.
- Expected impact: 15-25% improvement in win rate (based on industry benchmarks for companies that moved from flat to tiered pricing).
- Migration risk: Existing customers at $5,000 flat → map to Better tier (333 seats × $15 = $4,995 ≈ equivalent). Customers with >333 seats get a temporary legacy rate.

### For the Sales Team
1. **One-page pricing sheet** with 3 tiers
2. **ROI Calculator** (Google Sheet or web tool)
3. **Objection handling card:**

| Objection | Response |
|-----------|----------|
| "Per-seat is just a way to charge more" | "Seats represent governance coverage. 500 monitored employees = 10x the compliance protection of 50. The value scales with your team." |
| "Competitor X is cheaper" | "What's included? Run our ROI calculator side by side. We consistently show 3-5x ROI because [specific differentiator]." |
| "We want a flat fee" | "We used to offer that. Customers told us it penalized smaller teams. Per-seat ensures you only pay for what you use." |
| "Can you do better on price?" | (Follow Rule 9 sequence: add value → adjust terms → adjust scope → last resort: discount with VP approval) |

### For Engineering
- Billing system: Support 3 tiers + annual/monthly + volume discounts
- Self-serve: Good tier can be self-serve purchase
- Enterprise: Better/Best require sales contact
- Timeline: 6 weeks for billing, 2 weeks for pricing page

---

*Frameworks used: Monetizing Innovation (Rules 1-4, 7, 9), Good/Better/Best, Leader/Filler/Killer, WTP (Van Westendorp), BATNA/ZOPA, ROI Calculator*
