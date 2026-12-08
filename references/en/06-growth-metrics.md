# Growth & Metrics Frameworks

---

## AARRR — Pirate Metrics

**What:** Dave McClure (2007) proposed this five-stage growth funnel: Acquisition → Activation → Retention → Referral → Revenue. Named after the initials that sound like a pirate's cry.

**When:** Need a systematic view of product growth, finding the weakest link in the funnel. Suitable from early-stage to growth-stage products.

**Structure — Detailed Metrics by Stage:**

| Stage | Question | Core Metric | Advanced Metric | B2B SaaS Example |
|-------|----------|-------------|-----------------|-----------------|
| **Acquisition** | Where do users come from? | Visitors, channel CAC, CTR | CAC by channel, blended CAC, organic % | Demo request rate, SDR→SQL conversion |
| **Activation** | Did they experience core value? | Signup completion, Aha moment rate | Time to Value, setup completion, first core action | Completed first AI query, uploaded first document |
| **Retention** | Do users come back? | D1/D7/D30 retention | WAU/MAU ratio (stickiness), cohort retention curves | Weekly login ≥1, monthly core feature use ≥N |
| **Referral** | Do they recommend it? | NPS, invitation rate | K-factor, viral cycle time, organic signup % | "Recommend to a colleague," word-of-mouth inbound |
| **Revenue** | Do they pay? | ARPU, conversion rate | MRR/ARR, expansion revenue, NRR | Free→Paid conversion, seat expansion, upsell to enterprise |

**How to Use:**
1. Define 1-2 core metrics for each stage (no more than 2)
2. Measure conversion rates at each stage
3. Find the biggest drop-off (bottleneck) — typically using funnel analysis visualization
4. Focus resources on fixing that one stage (Rule of thumb: fix only one stage at a time)
5. After fixing the bottleneck, rescan for the next biggest drop-off

**Common Mistakes:**
- Optimizing all five stages simultaneously (focus on one bottleneck at a time)
- Pouring into Acquisition while Activation/Retention leak (leaky bucket)
- Looking only at absolute numbers, not conversion rates
- Ignoring the Referral stage (the cheapest acquisition channel)

---

## North Star Metric

**What:** The single metric the entire product team aligns around, representing the core value the product delivers to users. Not a revenue metric — a value metric.

**When:** Team needs unified direction, avoiding everyone working in silos. Answers "What exactly are we optimizing?"

**Examples:**
- Spotify → Weekly listening time
- Airbnb → Nights booked
- Facebook → DAU (Daily Active Users)
- Slack → Messages sent per week
- Typical SaaS → Weekly Active Users or core action completion count

**Structure:**
```
North Star Metric (product level, only one)
├── Input Metric 1 (Team A owns)
├── Input Metric 2 (Team B owns)
├── Input Metric 3 (Team C owns)
└── Input Metric 4 (cross-team)
```

**Five Criteria for a Good NSM (Amplitude framework):**
1. **Reflects core value users receive** (not company revenue)
2. **Leading indicator** — precedes revenue, not a lagging metric
3. **Team can influence it** — movable through product/growth experiments
4. **Decomposable into input metrics** — different teams each own one input
5. **Easy to understand and communicate** — entire company can remember and discuss it

**NSM Decomposition Example (Amplitude):**
```
North Star: Weekly Learning Hours (online education platform)
├── Input 1: New course completion rate (Content Team)
├── Input 2: Weekly returning users (Growth Team)
├── Input 3: Average session duration (Product Team)
└── Input 4: Recommendation engine CTR (Data Team)
```

**NSM by Company Type:**
| Type | NSM | Why |
|------|-----|-----|
| Marketplace | GMV or completed orders | Core value exchange between supply and demand |
| SaaS | Weekly Active Users or core feature usage | Leading indicator of paid retention |
| Media/Content | Weekly viewing/listening/reading time | Attention = leading indicator of ad revenue |
| E-commerce | Monthly purchasing customers | Better than GMV — reflects breadth, not just big orders |
| Fintech | Monthly Transacting Users | Active users reflect value better than AUM |

**Common Mistakes:**
- Choosing revenue as North Star (revenue is an outcome, not value — growth teams can't experiment against it)
- Choosing vanity metrics like total signups (only goes up, doesn't reflect health)
- Choosing it but not decomposing into input metrics (nobody knows how to move it → becomes a poster on the wall)
- Changing it too frequently (hold for at least one quarter — frequent changes mean you haven't thought it through)
- Only PM knows the NSM; other departments don't know or don't agree

---

## OMTM — One Metric That Matters

**What:** At any given point in time, the single metric you focus on exclusively. Differs from North Star: North Star is long-term and stable; OMTM can shift with phases.

**When:** Team resources are limited, need extreme focus. From *Lean Analytics* (Alistair Croll & Benjamin Yoskovitz).

**How:**
1. Determine which AARRR stage most needs a breakthrough right now
2. Pick the most critical metric from that stage as OMTM
3. Everyone runs experiments and optimizes around it
4. After breakthrough, switch to the next OMTM

**vs North Star:** North Star is the constant "why we exist"; OMTM is the current "one thing we need to break through this quarter." Both can coexist.

---

## OKR — Objectives and Key Results

**What:** Goal management framework. Objective = qualitative direction (where you want to go), Key Results = quantitative milestones (how you know you arrived). Invented by Andy Grove at Intel, brought to Google by John Doerr.

**When:** Setting quarterly/annual goals, aligning team direction, tracking progress.

**Structure:**
```
Objective: [Inspirational direction, qualitative]
  KR1: [Measurable result] — Current progress X%
  KR2: [Measurable result] — Current progress Y%
  KR3: [Measurable result] — Current progress Z%
```

**Example:**
```
O: Become the #1 enterprise AI governance brand in our market
  KR1: Grow Audit customers from 3 to 10
  KR2: Publish 2 AI governance whitepapers
  KR3: Get invited to 5 enterprise AI governance speaking engagements
```

**Rules:**
- 3-5 Objectives per level, 2-5 KRs per Objective
- KRs must be measurable (with numbers)
- 70% achievement = healthy (too easy means not ambitious enough)
- Quarterly review, not annual

**Common Mistakes:**
- KRs written as tasks ("Complete feature X" is not a KR; "DAU increases 20% after feature X launches" is)
- Objectives written as metrics ("Increase NPS to 60" is a KR, not an O)
- Too many OKRs (the opposite of focus)
- Tying OKRs to performance reviews (leads everyone to set conservative targets)

---

## Flywheel

**What:** A self-reinforcing positive cycle. Hard to push initially, but once spinning, momentum accelerates on its own. Jim Collins introduced the concept in *Good to Great*; Amazon is the most famous business case.

**When:** Designing business models, finding network effects, assessing moat strength.

**Amazon Flywheel:**
```
Lower prices → More customers → More sellers join → More selection
    ↑                                                    ↓
 Scale reduces costs ←──── Higher volume ←──── Better experience
```

**How to Build:**
1. Identify the key nodes in your value cycle
2. Confirm each node's output is the next node's input
3. Find the weakest link in the cycle and strengthen it
4. Measure the flywheel's "spin rate" (velocity metrics)

**Common Mistakes:**
- Drawing a flywheel that isn't actually self-reinforcing (A → B doesn't mean B → A)
- Confusing flywheel with funnel (funnels are linear, flywheels are cyclical)
- Ignoring the initial investment needed to start the flywheel (cold start problem)
- Too many nodes (3-5 is clearest)

---

## Unit Economics

**What:** Revenue and cost structure per single customer/unit. The core question: for each customer acquired, are you making or losing money?

**When:** Evaluating business model viability, fundraising, pricing decisions, determining whether scaling makes sense.

**Core Metrics:**

### LTV — Customer Lifetime Value
```
LTV = ARPU × Gross Margin × Customer Lifetime
    = ARPU × Gross Margin / Monthly Churn Rate
```
- ARPU = Average Revenue Per User (monthly)
- Gross Margin = Gross profit margin
- Customer Lifetime = 1 / Monthly Churn Rate

### CAC — Customer Acquisition Cost
```
CAC = Total Marketing + Sales Spend / New Customers
```
Includes: ad spend, sales salaries, tool costs, content production, etc.

### Key Ratios

| Metric | Healthy Benchmark | Danger Signal |
|--------|------------------|---------------|
| **LTV:CAC** | ≥ 3:1 | < 1:1 losing money; > 5:1 possibly underinvesting |
| **CAC Payback** | ≤ 12 months | > 18 months → severe cash flow pressure |
| **Gross Margin** | SaaS ≥ 70% | < 50% → scaling doesn't improve profit |
| **Monthly Churn** | < 2% | > 5% → leaky bucket |

### CAC Payback Period
```
CAC Payback = CAC / (Monthly Revenue per Customer × Gross Margin)
```

**Common Mistakes:**
- LTV:CAC ratio looks good but payback is too long (ratio ≠ cash flow health)
- CAC only counts ad spend, not people costs (underestimates true CAC)
- Using overall averages to mask cohort differences (different channels have very different LTV and CAC)
- Using logo churn instead of revenue churn (losing small customers vs. losing large ones are completely different)

---

## Cohort Analysis

**What:** Group users by a shared characteristic (usually join date) and track each group's behavior over time. Google Analytics' Cohort Report uses this exact concept.

**Two Types:**

| Type | Definition | Use Case |
|------|-----------|----------|
| **Time-based Cohort** | Grouped by signup/join date | Most common. Compare Q1 new users vs Q2 new users retention curves |
| **Behavior-based Cohort** | Grouped by behavior traits | Completed onboarding vs didn't; used Feature A vs didn't |

**How:**
1. Define cohorts (usually by week or month of joining)
2. Define tracked behavior (e.g., revisit, pay, use core feature)
3. Plot retention curves (X = time elapsed, Y = % of cohort still active)
4. Compare curves across cohorts → Is the trend improving or deteriorating?

**Retention Curve Interpretation:**
```
100%|●
    |  ●
    |     ●
    |        ●  ●  ●  ●  ●  ← Curve flattens = found core users (good signal)
    |
    |●
    |   ●
    |      ●
    |         ●
    |            ●
    |               ●  ← Continuous decline = no stickiness (bad signal)
  0%+--Week 1--2--3--4--5--6--7--8
```

**Key Insight:** Where the curve flattens = your natural retention rate. If it flattens at 30%, your product retains 30% of users long-term.

**Common Mistakes:**
- Looking at overall retention instead of cohorts (overall numbers are diluted by older users)
- Cohorts too granular (daily → too few people per group → not statistically significant)
- Only time-based, never behavior-based (the latter better reveals causation)

---

## LTV/CAC Ratio (Deep Dive)

**What:** The ratio of Customer Lifetime Value to Customer Acquisition Cost. One of the most important health metrics in SaaS — tells you "what happens to revenue even if you stop acquiring new customers."

**Benchmarks:**
| Ratio | Meaning | Action |
|-------|---------|--------|
| **< 1:1** | Losing money on every customer | Serious problem — revisit pricing or CAC |
| **1:1 ~ 3:1** | Barely break-even or thin margin | Needs improvement — increase LTV (upsell/reduce churn) or decrease CAC |
| **3:1** | Healthy | VC/investor gold standard |
| **> 5:1** | Possibly underinvesting | Can spend more aggressively on acquisition |

**Payback Period:**
```
CAC Payback = CAC / (Monthly ARPU × Gross Margin)
```
- ≤ 12 months: Healthy
- 12-18 months: Watch cash flow
- > 18 months: Dangerous unless retention is very strong

**Advanced: Blended vs Segmented**
- **Blended LTV/CAC:** Average across all customers → masks problems
- **Segmented:** Calculate separately by channel (organic vs paid), segment (SMB vs enterprise), region
- Enterprise might have LTV/CAC = 10:1 but payback of 24 months; SMB might have LTV/CAC = 2:1 but payback of 3 months → completely different strategies

**Common Mistakes:**
- Looking only at ratio, not payback (high ratio + long payback = cash flow killer)
- Using gross LTV (should use net LTV, deducting service costs)
- CAC doesn't include all costs (sales team salaries, tools, content production are all CAC)
- Applying mature cohort LTV to new cohorts (new customer behavior may be completely different)

---

## Viral Coefficient (K-Factor)

**What:** Measures how many new users each existing user brings. K > 1 = exponential growth (viral growth); K < 1 = continuous acquisition investment needed.

**Formula:**
```
K = Invitations per User × Conversion Rate of Invitations

Example:
  Each user invites an average of 5 people
  20% of invitees sign up
  K = 5 × 0.2 = 1.0 → Just self-sustaining
```

**Viral Loop — Four Steps:**
1. User uses product → 2. User invites others (or product naturally gets exposure) → 3. Invitees see it → 4. Some sign up as new users → back to 1

**Viral Cycle Time** is also critical:
- K = 2, Cycle Time = 2 days → explosive growth
- K = 2, Cycle Time = 2 months → looks like slow linear growth

**Common Mistakes:**
- Thinking an "Invite Friends" button creates virality (true virality usually comes from the product itself having reasons to share)
- Only tracking K-factor, not cycle time
- Confusing word-of-mouth with viral (WOM has K < 1 but accelerates; viral has K > 1)

---

## Growth Accounting

**What:** Popularized by Jonathan Hsu (Social Capital), this method decomposes Active User changes into four sources.

**Formula:**
```
Active Users(t) = Active Users(t-1) + New + Resurrected - Churned

Where:
  New = Users appearing for the first time this period
  Resurrected = Previously churned users who returned this period
  Churned = Users active last period but not this period
  Retained = Active both periods (implicit in the equation)
```

**Visualization (Growth Accounting Chart):**
```
     ┌─────────────┐
     │   New  (+)   │  ← Green
     ├─────────────┤
     │ Resurrected │  ← Light green
     │    (+)       │
  ───┼─────────────┼───  Net growth line
     │  Churned    │
     │    (-)       │  ← Red
     └─────────────┘
```

**Quick Ratio (Growth Quality):**
```
Quick Ratio = (New + Resurrected) / Churned
```
- Quick Ratio > 4 → Very healthy growth
- Quick Ratio 2-4 → Healthy
- Quick Ratio < 2 → Severe leaky bucket problem

**When:** Need to understand the "quality" of Active User growth — driven by new user influx or by retaining existing users.

**Common Mistakes:**
- Only looking at net growth (+500 users could be New 2000 + Resurrected 500 - Churned 2000 → actually massive churn)
- Not tracking Resurrected (resurrection count reflects reactivation strategy effectiveness)
- "Active" defined too loosely (login ≠ active — define by core action)

---

## Sean Ellis Test (PMF Test)

**What:** Sean Ellis (GrowthHackers founder) proposed this quantitative Product-Market Fit test. Ask users one question: **"How would you feel if you could no longer use this product?"**

**How:**
1. Send survey to active users
2. Four options: Very disappointed / Somewhat disappointed / Not disappointed / N/A (don't use it)
3. Calculate the percentage who chose "Very disappointed"

**Benchmark:**
| Percentage | Meaning |
|-----------|---------|
| **≥ 40%** | Has Product-Market Fit — can start scaling |
| **25-39%** | Close to PMF — needs iteration but direction is right |
| **< 25%** | No PMF yet — don't spend on acquisition, improve the product |

**When:** Early product PMF validation, deciding whether to invest in growth.

**Companion Questions (Sean Ellis Full Survey):**
1. How would you feel if you could no longer use this product?
2. What is the main benefit you receive from this product?
3. What type of person would you recommend this to?
4. How can we improve this product?

**Common Mistakes:**
- Running on all users (should only survey active users — at least used twice)
- Sample too small (need at least 40-50 respondents for statistical significance)
- Giving up when PMF < 40% (first look at the "Very disappointed" user profiles — they're your ideal customers)

---

## Net Revenue Retention (NRR)

**What:** Measures whether revenue from existing customers is growing or shrinking. SaaS's gold metric — tells you "what happens to revenue even if you never acquire another new customer."

**Formula:**
```
NRR = (Beginning MRR + Expansion - Contraction - Churn) / Beginning MRR × 100%

Where:
  Expansion = Upgrades, add-ons, seat expansion
  Contraction = Downgrades, reduced seats
  Churn = MRR from fully churned customers
```

**Benchmarks:**
| NRR | Meaning | Example Companies |
|-----|---------|-------------------|
| **> 130%** | World-class — customers spend more each year | Snowflake (~170%), Datadog (~130%) |
| **110-130%** | Excellent — strong expansion | Slack, Zoom |
| **100-110%** | Healthy — expansion > churn | Most good SaaS companies |
| **< 100%** | Dangerous — existing customer base is shrinking | Need new customers just to maintain revenue |

**Why NRR > 100% Matters So Much:**
- NRR = 120% means even without signing any new customers, revenue grows 20% annually
- This is the most powerful characteristic of the SaaS business model: **compounding from existing base**
- One of the most valued metrics by investors (harder to fake than acquisition growth)

**Common Mistakes:**
- Confusing NRR with Gross Revenue Retention / GRR (GRR doesn't include expansion)
- Only looking at company-wide NRR, not by segment (enterprise and SMB NRR differ vastly)
- Using logo retention (customer count) as a substitute for revenue retention (dollar amount)

---

## Framework Combination Guide

| Goal | Recommended Combination |
|------|------------------------|
| Assess PMF | Sean Ellis Test + Cohort Retention Curve |
| Diagnose growth problems | AARRR Funnel + Growth Accounting |
| SaaS health check | NRR + LTV/CAC + Quick Ratio |
| Set growth targets | North Star + OKR (input metrics = KRs) |
| Assess viral potential | K-Factor + Viral Cycle Time |
| Quarterly focus | OMTM (pick the weakest AARRR stage) |
