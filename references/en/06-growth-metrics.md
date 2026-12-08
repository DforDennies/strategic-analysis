# Growth & Metrics Frameworks

---

## AARRR — Pirate Metrics

**What:** Dave McClure (2007) proposed a five-stage growth funnel: Acquisition → Activation → Retention → Referral → Revenue. Named after its initials, which sound like a pirate's yell.

**When:** Need a systematic view of the entire product growth picture; find the weakest link in the funnel. Suited for early-stage through growth-stage products.

**Structure — Detailed Metrics by Stage:**

| Stage | Question | Core Metrics | Advanced Metrics | B2B SaaS Examples |
|-------|----------|-------------|-----------------|-------------------|
| **Acquisition** | Where do users come from? | Visitor count, channel CAC, CTR | CAC by channel, blended CAC, organic % | Demo request rate, SDR→SQL conversion |
| **Activation** | Did they experience core value? | Signup completion rate, Aha moment reach rate | Time to Value, setup completion, first core action | Completed first query, uploaded first document |
| **Retention** | Do users come back? | D1/D7/D30 retention | WAU/MAU ratio (stickiness), cohort retention curves | Weekly login minimum, monthly core feature usage N times |
| **Referral** | Do they recommend it? | NPS, invitation rate | K-factor, viral cycle time, organic signup % | "Recommend to a colleague," word-of-mouth inbound |
| **Revenue** | Do they pay? | ARPU, conversion rate | MRR/ARR, expansion revenue, NRR | Free→Paid conversion, seat expansion, upsell to enterprise |

**How to Use:**
1. Define 1-2 core metrics for each stage (no more than 2)
2. Measure the conversion rate at each stage
3. Identify the biggest drop-off point (bottleneck) — typically visualized with funnel analysis
4. Focus resources on fixing that one stage (Rule of thumb: fix only one stage at a time)
5. Once the bottleneck is resolved, rescan for the next biggest drop-off

**Common Mistakes:**
- Optimizing all five stages simultaneously (focus on one bottleneck at a time)
- Pouring volume into Acquisition while Activation/Retention leak (leaky bucket)
- Looking only at absolute numbers, not conversion rates
- Ignoring the Referral stage (the cheapest acquisition channel)

---

## North Star Metric

**What:** The single metric the entire product team aligns around, representing the core value the product delivers to users. Not a revenue metric — a value metric.

**When:** The team needs unified direction; avoids everyone optimizing different things. Answers: "What exactly are we optimizing?"

**Examples:**
- Spotify → Weekly listening hours
- Airbnb → Nights booked
- Facebook → DAU (Daily Active Users)
- Slack → Messages sent per week
- Typical SaaS → Weekly Active Users or core action completion count

**Structure:**
```
North Star Metric (product-level, only one)
+-- Input Metric 1 (Team A owns)
+-- Input Metric 2 (Team B owns)
+-- Input Metric 3 (Team C owns)
+-- Input Metric 4 (cross-team)
```

**Five Criteria for a Good NSM (Amplitude framework):**
1. **Reflects core value delivered to users** (not company revenue)
2. **Leading indicator** — a precursor to revenue, not a lagging indicator
3. **The team can influence it** — movable through product/growth experiments
4. **Decomposable into input metrics** — each sub-team owns one input
5. **Easy to understand and communicate** — the whole company can remember and discuss it

**NSM Decomposition Example (Amplitude):**
```
North Star: Weekly Learning Hours (online education platform)
+-- Input 1: New course completion rate (Content Team)
+-- Input 2: Weekly returning users (Growth Team)
+-- Input 3: Average session duration (Product Team)
+-- Input 4: Recommendation engine click-through rate (Data Team)
```

**NSM Examples by Company Type:**
| Type | NSM | Why |
|------|-----|-----|
| Marketplace | GMV or completed transactions | Core value exchange between supply and demand |
| SaaS | Weekly Active Users or core feature usage count | Leading indicator of paid retention |
| Media/Content | Weekly time spent browsing/listening/watching | Attention = leading indicator of ad revenue |
| E-commerce | Monthly purchasing customers | Better than GMV because it reflects breadth, not just large orders |
| Fintech | Monthly Transacting Users | Active users reflect value better than assets under management |

**Common Mistakes:**
- Choosing revenue as the North Star (revenue is an outcome, not a value signal — growth teams can't experiment with it)
- Choosing vanity metrics like total signups (only goes up; doesn't reflect health)
- Picking an NSM but not decomposing it into input metrics (nobody knows how to move it → becomes a poster on the wall)
- Changing it too frequently (commit for at least one quarter — frequent changes mean you haven't thought it through)
- Only PM knows the NSM; other departments are unaware or don't buy in

---

## OMTM — One Metric That Matters

**What:** At any given point in time, the single metric you are laser-focused on. Differs from North Star: North Star is long-term and stable; OMTM can shift with the product stage.

**When:** Team resources are limited and extreme focus is needed. From Lean Analytics (Alistair Croll & Benjamin Yoskovitz).

**How:**
1. Determine which AARRR stage the product most urgently needs to break through
2. Select the most critical metric from that stage as the OMTM
3. Everyone rallies around it for experiments and optimization
4. After the breakthrough, switch to the next OMTM

**vs North Star:** North Star is the enduring "why we exist"; OMTM is the current "one thing we must crack this quarter." Both can coexist.

---

## OKR — Objectives and Key Results

**What:** A goal-management framework. Objective = qualitative direction (where you're heading). Key Results = quantitative milestones (how you know you've arrived). Invented by Andy Grove at Intel; brought to Google by John Doerr.

**When:** Setting quarterly/annual goals, aligning team direction, tracking progress.

**Structure:**
```
Objective: [Inspirational direction, qualitative]
  KR1: [Measurable result] — current progress X%
  KR2: [Measurable result] — current progress Y%
  KR3: [Measurable result] — current progress Z%
```

**Example:**
```
O: Become the go-to platform for enterprise AI governance
  KR1: Grow paying customers from 3 to 10
  KR2: Publish 2 AI governance whitepapers
  KR3: Deliver 5 invited talks at enterprise AI governance events
```

**Rules:**
- 3-5 Objectives per level, 2-5 KRs per Objective
- KRs must be measurable (include numbers)
- 70% achievement = healthy (too easy means not ambitious enough)
- Review quarterly, not annually

**Common Mistakes:**
- Writing KRs as tasks ("Ship feature X" is not a KR; "DAU increases 20% after feature X launches" is)
- Writing Objectives as metrics ("Raise NPS to 60" is a KR, not an O)
- Too many OKRs (the antithesis of focus)
- Tying OKRs to performance reviews (drives conservative goal-setting)

---

## Flywheel

**What:** A self-reinforcing positive feedback loop. Hard to push initially, but once spinning, momentum accelerates on its own. Jim Collins introduced the concept in *Good to Great*; Amazon is the most famous business case.

**When:** Designing business models, finding network effects, assessing moat strength.

**Amazon Flywheel:**
```
Lower Prices --> More Customers --> More Sellers --> More Selection
    ^                                                     |
    |                                                     v
Scale Reduces Costs <--- More Volume <--- Better Experience
```

**How to Build:**
1. Identify the key nodes in your value cycle
2. Confirm that each node's output is the next node's input
3. Find the weakest link in the cycle and strengthen it
4. Measure flywheel "velocity" (velocity metrics)

**Common Mistakes:**
- The flywheel you drew isn't actually self-reinforcing (A → B doesn't mean B → A)
- Confusing flywheels and funnels (funnels are linear; flywheels are circular)
- Ignoring the initial investment needed to start the flywheel (cold start problem)
- Too many nodes (3-5 is clearest)

---

## Unit Economics

**What:** The revenue and cost structure of a single customer or unit. The core question: for every customer you acquire, are you making money or losing it?

**When:** Evaluating business model viability, fundraising, pricing decisions, determining whether scaling makes sense.

**Core Metrics:**

### LTV — Customer Lifetime Value
```
LTV = ARPU x Gross Margin x Customer Lifetime
    = ARPU x Gross Margin / Monthly Churn Rate
```
- ARPU = Average Revenue Per User (monthly)
- Gross Margin = Revenue minus cost of goods sold, as a percentage
- Customer Lifetime = 1 / Monthly Churn Rate

### CAC — Customer Acquisition Cost
```
CAC = Total Marketing + Sales Expense / New Customers Acquired
```
Includes: advertising, sales salaries, tools, content production, etc.

### Key Ratios

| Metric | Healthy Benchmark | Danger Signal |
|--------|-------------------|---------------|
| **LTV:CAC** | >= 3:1 | < 1:1 losing money; > 5:1 possibly underinvesting |
| **CAC Payback** | <= 12 months | > 18 months → severe cash flow pressure |
| **Gross Margin** | SaaS >= 70% | < 50% → scaling doesn't improve margins |
| **Monthly Churn** | < 2% | > 5% → leaky bucket |

### CAC Payback Period
```
CAC Payback = CAC / (Monthly Revenue per Customer x Gross Margin)
```

**Common Mistakes:**
- LTV:CAC ratio looks great but payback is very long (ratio doesn't equal cash flow health)
- CAC only counts ad spend, not headcount (underestimates true CAC)
- Using overall averages to mask cohort differences (different channels have very different LTV and CAC)
- Using logo churn instead of revenue churn (losing a small customer vs losing a large one is completely different)

---

## Cohort Analysis

**What:** Group users by a shared characteristic (usually signup date) and track each group's behavioral changes over time. Google Analytics' Cohort Report is based on this concept.

**Two Types:**

| Type | Definition | When to Use |
|------|-----------|-------------|
| **Time-based Cohort** | Grouped by signup/join date | Most common. Compare Q1 new users vs Q2 new users retention curves |
| **Behavior-based Cohort** | Grouped by behavioral trait | Those who completed onboarding vs those who didn't; Feature A users vs non-users |

**How:**
1. Define the cohort (usually by week or month of signup)
2. Define the tracked behavior (e.g., return visit, payment, core feature usage)
3. Plot the retention curve (X = time elapsed, Y = percentage of cohort still active)
4. Compare curves across cohorts → Is the trend improving or deteriorating?

**Retention Curve Interpretation:**
```
100%|*
    |  *
    |     *
    |        *  *  *  *  *  <- Curve flattens = core users found (good signal)
    |
    |*
    |   *
    |      *
    |         *
    |            *
    |               *  <- Continuous decline = no stickiness (bad signal)
  0%+--Week 1--2--3--4--5--6--7--8
```

**Key Insight:** Where the curve flattens = your natural retention rate. If it flattens at 30%, your product retains 30% of users long-term.

**Common Mistakes:**
- Looking at overall retention instead of cohort retention (overall numbers get diluted by old users)
- Cohorts too granular (daily cohorts → sample sizes too small → not statistically significant)
- Only looking at time-based, not behavior-based (behavior-based cohorts better reveal causal relationships)

---

## LTV/CAC Ratio (Deep Dive)

**What:** The ratio of Customer Lifetime Value to Customer Acquisition Cost. One of the most important health indicators in SaaS — tells you whether your customer economics work.

**Benchmarks:**
| Ratio | Meaning | Action |
|-------|---------|--------|
| **< 1:1** | Losing money on every customer | Critical — rethink pricing or CAC |
| **1:1 - 3:1** | Barely breaking even or slim margin | Needs improvement — raise LTV (upsell/reduce churn) or lower CAC |
| **3:1** | Healthy | The gold standard for VCs/investors |
| **> 5:1** | Possibly underinvesting | Can spend more aggressively on acquisition |

**Payback Period:**
```
CAC Payback = CAC / (Monthly ARPU x Gross Margin)
```
- <= 12 months: Healthy
- 12-18 months: Watch cash flow
- > 18 months: Dangerous unless retention is exceptionally strong

**Advanced: Blended vs Segmented**
- **Blended LTV/CAC:** Average across all customers → masks problems
- **Segmented:** Break down by channel (organic vs paid), segment (SMB vs enterprise), geography
- Enterprise customers might show LTV/CAC = 10:1 but payback of 24 months; SMB might show LTV/CAC = 2:1 but payback of 3 months → completely different strategies

**Common Mistakes:**
- Looking only at the ratio, not payback (high ratio + long payback = cash flow killer)
- Using gross LTV instead of net LTV (must subtract service costs)
- CAC excludes real costs (sales team salaries, tools, content production are all CAC)
- Applying mature cohort LTV to new cohorts (new customer behavior may be entirely different)

---

## Viral Coefficient (K-Factor)

**What:** Measures how many new users each existing user brings in on average. K > 1 = exponential (viral) growth. K < 1 = continuous acquisition investment required.

**Formula:**
```
K = Invitations per User x Conversion Rate of Invitations

Example:
  Each user invites an average of 5 people
  20% of invitees sign up
  K = 5 x 0.2 = 1.0 -> exactly self-sustaining
```

**Viral Loop — Four Steps:**
1. User uses the product → 2. User invites others (or the product naturally gets exposure) → 3. Invitees see it → 4. Some sign up as new users → back to 1

**Viral Cycle Time** is equally critical:
- K = 2, Cycle Time = 2 days → explosive growth
- K = 2, Cycle Time = 2 months → looks like slow linear growth

**Common Mistakes:**
- Thinking an "Invite a Friend" button creates virality (true virality usually comes from the product itself having a reason to share)
- Tracking K-factor but not cycle time
- Confusing word-of-mouth with viral (WOM has K < 1 but accelerates growth; viral means K > 1)

---

## Growth Accounting

**What:** A user growth decomposition method popularized by Jonathan Hsu (Social Capital). Breaks down changes in Active Users into four sources.

**Formula:**
```
Active Users(t) = Active Users(t-1) + New + Resurrected - Churned

Where:
  New = Users appearing for the first time this period
  Resurrected = Users who previously churned but returned this period
  Churned = Users active last period but inactive this period
  Retained = Active last period and still active (implicit in the equation)
```

**Visualization (Growth Accounting Chart):**
```
     +-------------+
     |   New  (+)   |  <- green
     +-------------+
     | Resurrected |  <- light green
     |    (+)       |
  ---+-------------+---  Net growth line
     |  Churned    |
     |    (-)       |  <- red
     +-------------+
```

**Quick Ratio (Growth Quality):**
```
Quick Ratio = (New + Resurrected) / Churned
```
- Quick Ratio > 4 → Very healthy growth
- Quick Ratio 2-4 → Healthy
- Quick Ratio < 2 → Serious leaky bucket problem

**When:** Need to understand the "quality" of Active User growth — is it driven by pumping in new users or retaining existing ones?

**Common Mistakes:**
- Looking only at Net growth (+500 users could be New 2000 + Resurrected 500 - Churned 2000 → massive churn hidden inside)
- Not tracking Resurrected (resurrection numbers reflect the effectiveness of re-activation strategies)
- Defining "Active" too loosely (login does not equal active — define it by core actions)

---

## Sean Ellis Test (PMF Test)

**What:** A quantitative Product-Market Fit test proposed by Sean Ellis (founder of GrowthHackers). Ask users one question: **"If you could no longer use this product tomorrow, how disappointed would you be?"**

**How:**
1. Send a survey to active users
2. Four options: Very disappointed / Somewhat disappointed / Not disappointed / N/A (don't use it)
3. Calculate the percentage who chose "Very disappointed"

**Benchmark:**
| Percentage | Meaning |
|------------|---------|
| **>= 40%** | Product-Market Fit achieved — start scaling |
| **25-39%** | Approaching PMF — iterate but direction is correct |
| **< 25%** | No PMF yet — don't spend on acquisition; fix the product first |

**When:** Early product PMF validation; deciding whether to invest in growth.

**Companion Questions (Sean Ellis Full Survey):**
1. How disappointed would you be if this product disappeared tomorrow?
2. What do you consider the main benefit of this product?
3. What type of person would you recommend this to?
4. How can we improve this product?

**Common Mistakes:**
- Running it on all users (should only ask active users — those who've used it at least twice)
- Sample too small (need at least 40-50 respondents for statistical significance)
- Giving up when PMF < 40% (first examine the "Very disappointed" respondent profiles — they are your ideal customers)

---

## Net Revenue Retention (NRR)

**What:** Measures whether revenue from existing customers is growing or shrinking. The gold metric in SaaS — answers: "If we never acquired another new customer, what would happen to revenue?"

**Formula:**
```
NRR = (Beginning MRR + Expansion - Contraction - Churn) / Beginning MRR x 100%

Where:
  Expansion = Upgrades, add-ons, seat expansion
  Contraction = Downgrades, seat reductions
  Churn = MRR from fully churned customers
```

**Benchmarks:**
| NRR | Meaning | Example Companies |
|-----|---------|-------------------|
| **> 130%** | World-class — customers spend more every year | Snowflake (~170%), Datadog (~130%) |
| **110-130%** | Excellent — strong expansion | Slack, Zoom |
| **100-110%** | Healthy — expansion > churn | Most good SaaS companies |
| **< 100%** | Dangerous — existing customers are shrinking | Must rely on new customers to maintain revenue |

**Why NRR > 100% is so important:**
- NRR = 120% means even without signing any new customers, revenue grows 20% annually
- This is the most powerful trait of the SaaS business model: **compounding from the existing base**
- One of the most valued metrics by investors (harder to game than acquisition growth)

**Common Mistakes:**
- Confusing NRR with Gross Revenue Retention (GRR) — GRR excludes expansion
- Only looking at company-wide NRR, not by segment (enterprise and SMB NRR can differ enormously)
- Using logo retention (customer count) as a substitute for revenue retention (dollar amount)

---

## Framework Combination Guide

| Goal | Recommended Combination |
|------|------------------------|
| Determine if you have PMF | Sean Ellis Test + Cohort Retention Curve |
| Diagnose growth problems | AARRR Funnel + Growth Accounting |
| SaaS health check | NRR + LTV/CAC + Quick Ratio |
| Set growth targets | North Star + OKR (input metrics = KRs) |
| Assess viral potential | K-Factor + Viral Cycle Time |
| Quarterly focus | OMTM (pick the weakest AARRR stage) |
