# Prioritization & Decision Frameworks

---

## Value vs Complexity Matrix

**What:** Plot items by "Business Value" and "Implementation Complexity/Effort" on a 2×2 matrix. The most common starting tool for prioritization. Also called Impact vs Effort Matrix.

**When:** Quick screening of a large backlog, team alignment on priorities, initial roadmap planning.

**Four Quadrants:**
```
              Low Complexity     High Complexity
High Value  │  🏆 Quick Wins  │  📋 Strategic │
Low Value   │  🤷 Fill-ins    │  ❌ Avoid     │
```

| Quadrant | Action |
|----------|------|
| **Quick Wins** High value, low complexity | Do immediately, highest priority |
| **Strategic** High value, high complexity | Plan then execute, requires resource investment |
| **Fill-ins** Low value, low complexity | Do when time permits, or give to junior team members for practice |
| **Avoid** Low value, high complexity | Don't do, or redesign entirely |

**How:**
1. Score as a team (not one person deciding alone)
2. Scores are relative (items in the same batch are compared against each other)
3. Do Quick Wins first → then plan Strategic → Fill-ins if calendar allows → Avoid gets dropped

**Assessment Criteria (H/M/L):**
| Dimension | High | Medium | Low |
|------|------|--------|-----|
| **Value** | Directly impacts revenue or core KPIs; strong customer demand | Improves efficiency or experience, but not a direct revenue driver | Nice-to-have, no impact on core business if absent |
| **Complexity** | >1 month, cross-team, high technical uncertainty | 1-4 weeks, single team can handle, known technology | <1 week, one person can do it |

**Common Mistakes:**
- Everything gets rated "high value" (no forced ranking applied)
- Only chasing Quick Wins while ignoring Strategic items (short-termism)
- Complexity estimates too optimistic
- Value only considers short-term revenue, ignoring long-term strategic value (brand, platform play, defensibility)
- Team members score independently without calibration (calibrate on 1-2 reference items first)

---

## RICE Scoring

**What:** A quantitative prioritization formula developed internally at Intercom, shared publicly by Sean McBride in 2016. Designed so different teams can compare priorities using a common language.

**Formula:** `RICE Score = (Reach × Impact × Confidence) / Effort`

| Factor | Definition | How to Quantify |
|--------|------|---------|
| **R**each | How many people/events affected in a given period | Users reached per quarter (absolute number) |
| **I**mpact | Degree of impact on each person reached | 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal |
| **C**onfidence | Confidence in the above estimates | 100%=high (data-backed), 80%=medium (informed judgment), 50%=low (pure guess) |
| **E**ffort | Person-months required | Total person-months across all contributors |

**Worked Example:**
```
Feature A: New onboarding flow
  Reach = 500 (new users per quarter)
  Impact = 2 (high — improves first-time experience)
  Confidence = 80% (supported by A/B test data)
  Effort = 2 person-months
  RICE = (500 × 2 × 0.8) / 2 = 400

Feature B: Advanced reporting
  Reach = 100 (paid users only)
  Impact = 3 (massive — solves a core pain point)
  Confidence = 50% (demand not yet validated)
  Effort = 3 person-months
  RICE = (100 × 3 × 0.5) / 3 = 50

→ Feature A gets priority (RICE 400 vs 50)
```

**When:** Large backlogs needing quantitative comparison; data-driven decisions (vs. gut feeling); cross-team resource disputes needing a common language.

**When NOT to Use:** Pure tech debt repayment (no direct Reach); urgent hotfixes (no need to score, just do it).

**Common Mistakes:**
- Double-counting Reach and Impact (Reach is headcount, Impact is per-person degree — don't weight Reach)
- Confidence rated too high (assumptions without data support should be 50% at most)
- Effort estimation standards differ across teams (calibrate first: what exactly is 1 person-month?)
- Comparing scores without examining structure (RICE 400 could mean huge Reach but tiny Impact — same score, very different strategic meaning)

---

## ICE Scoring

**What:** A simplified version of RICE, multiplying three dimensions.

**Formula:** `ICE Score = Impact × Confidence × Ease`

| Factor | How to Quantify |
|--------|---------|
| **I**mpact | 1-10 scale |
| **C**onfidence | 1-10 scale |
| **E**ase | 1-10 scale (easier = higher score) |

**When:** Quick decisions, experiment-heavy teams, Growth Hacking contexts.

**vs RICE:** No Reach dimension → best when all items have roughly the same reach scope.

---

## MoSCoW Method

**What:** Categorizes requirements into four priority levels. The name is an acronym (the o's are just for pronunciation).

**Four Categories:**

| Category | Meaning | Suggested Ratio |
|----------|------|---------|
| **M**ust have | Cannot ship without it | ~60% |
| **S**hould have | Important but has workarounds | ~20% |
| **C**ould have | Nice to have | ~20% |
| **W**on't have (this time) | Not doing this round (but not forever) | Explicitly listed |

**When:** Fixed-deadline projects, sprint planning, aligning scope with stakeholders.

**How (Stakeholder Negotiation Tactics):**
1. **Let stakeholders dump everything into Must first** — don't push back immediately
2. **Ask stress-test questions:** "If this doesn't get built, can we still launch?" → If yes, it's not a Must
3. **Use Won't have to protect Must:** "To ensure X gets built right, we need to drop Y — which matters more to you?"
4. **60/20/20 ratio as guardrail:** Must exceeding 60% is a red flag — scope is too large
5. **Won't have must be written down and signed off by stakeholders** — prevents scope creep after the fact

**Common Mistakes:**
- Everything is Must have (no trade-offs made — counter with stress-test questions)
- Forgetting to explicitly list Won't have (stakeholders assume it will get done → conflict source)
- No clear line drawn between Must and Should
- MoSCoW not revisited when new requirements come in (no reclassification)
- Treating Won't have as "never doing it" (it means "not this time")

---

## Kano Model

**What:** Noriaki Kano's (1984) customer satisfaction classification framework. The relationship between feature presence/quality and customer satisfaction is not linear.

**When:** Uncertain about what customers truly care about; need a customer-centric lens for feature trade-offs.

**Five Categories:**

| Category | When Present | When Absent | Example |
|----------|---------|-----------|------|
| **Must-be** (Basic) | No added satisfaction | Major dissatisfaction | Seatbelts, login functionality |
| **One-dimensional** (Performance) | More = more satisfied | Less = more dissatisfied | Battery life, loading speed |
| **Attractive** (Delighter) | Major satisfaction boost | No dissatisfaction | Unexpected surprise features |
| **Indifferent** | No effect | No effect | Features customers don't care about |
| **Reverse** | Actually dissatisfied | Actually satisfied | Overly complex features |

**How — Kano Questionnaire and Classification Matrix:**

For each feature, ask two questions (functional + dysfunctional):
1. "If this feature were present, how would you feel?" (functional question)
2. "If this feature were absent, how would you feel?" (dysfunctional question)

Each question has five options: I like it / I expect it / I'm neutral / I can tolerate it / I dislike it

**Classification Matrix:** Cross-reference both answers:
```
Dysfunctional →    Like    Expect   Neutral  Tolerate  Dislike
Functional ↓
Like              Q        A        A        A         O
Expect            R        I        I        I         M
Neutral           R        I        I        I         M
Tolerate          R        I        I        I         M
Dislike           R        R        R        R         Q

A=Attractive  O=One-dimensional  M=Must-be
R=Reverse     I=Indifferent      Q=Questionable
```

**Advanced Analysis:**
- For each feature, calculate the response percentage per category (don't just take the majority)
- Use Customer Satisfaction Coefficient:
  - Better = (A + O) / (A + O + M + I) → satisfaction increase when feature is present
  - Worse = (O + M) / (A + O + M + I) × -1 → dissatisfaction when feature is absent
- Scatter plot: X = Better, Y = Worse → instantly see feature priority

**Common Mistakes:**
- Not actually conducting surveys, relying purely on guesswork (Kano's value lies in customer data)
- Forgetting that classifications change over time (today's Attractive becomes tomorrow's Must-be — retest at least annually)
- Building Indifferent features (wasted resources)
- Survey questions too abstract ("better performance" → must be specific to the feature level)
- Only looking at the final classification, not the distribution (40% Must-be + 35% Attractive → ambiguous positioning, need to decompose further)

---

## Decision Matrix / Weighted Scoring

**What:** List options and evaluation criteria, assign weights to each criterion, score each option per criterion, and use weighted totals to determine rankings.

**When:** Multiple options requiring systematic comparison (vendor selection, technology evaluation, solution comparison).

**How:**
1. List all options (rows)
2. Define evaluation criteria (columns)
3. Assign weight to each criterion (totaling 100%)
4. Score each option on each criterion (1-5 or 1-10)
5. Weighted total = Σ (score × weight)

**Example:**
```
              Cost(30%)  Features(40%)  Usability(20%)  Support(10%)  Weighted Total
Option A        4          3              5               4             3.7
Option B        3          5              3               3             3.8
Option C        5          2              4               5             3.4
```

**Common Mistakes:**
- Weights dominated by one person (should be a team discussion)
- Criteria are correlated (leads to double counting)
- Score differentials too small (no discrimination)

---

## Eisenhower Matrix

**What:** A 2×2 time management matrix named after U.S. President Eisenhower.

**Structure:**
```
              Urgent          Not Urgent
Important │  🔥 Do First  │  📅 Schedule  │
Not Important │  👤 Delegate  │  🗑️ Eliminate │
```

| Quadrant | Action |
|----------|------|
| **Q1 Urgent + Important** | Do immediately |
| **Q2 Not Urgent + Important** | Schedule time for it (the most valuable quadrant) |
| **Q3 Urgent + Not Important** | Delegate to others |
| **Q4 Not Urgent + Not Important** | Eliminate |

**When:** Personal time management, team work prioritization.

**Key Insight:** High performers spend most of their time in Q2 (not urgent but important), because Q1 items usually only exist because Q2 was neglected.

---

## Opportunity Scoring

**What:** Compare the gap between how "important" a feature is to customers and their "current satisfaction" — the larger the gap, the bigger the opportunity.

**Formula:** `Opportunity = Importance + max(Importance - Satisfaction, 0)`

**When:** When you have customer survey data and need to identify the most promising improvement areas.

**How:**
1. Survey customers: "How important is this feature? (1-10)" "How satisfied are you currently? (1-10)"
2. Plot a scatter chart: X = Importance, Y = Satisfaction
3. Bottom-right (high importance, low satisfaction) = biggest opportunities

**vs Kano:** Kano classifies the nature of features (Must-be vs. Attractive). Opportunity Scoring quantifies the priority of improvements. Can be combined.

---

## WSJF — Weighted Shortest Job First

**What:** The core prioritization method in SAFe (Scaled Agile Framework). Don Reinertsen laid the theoretical foundation in *The Principles of Product Development Flow*. Core concept: **Cost of Delay divided by Duration** — the highest ratio gets done first.

**Formula:**
```
WSJF = Cost of Delay / Job Duration (or Job Size)

Cost of Delay = User-Business Value + Time Criticality + Risk Reduction/Opportunity Enablement
```

**Three Cost of Delay Components:**

| Factor | Definition | High Score (20) Examples |
|------|------|---------------|
| **User-Business Value** | Direct value to users or the business | Strong customer demand, direct revenue impact |
| **Time Criticality** | How much more it costs if delayed | Regulatory deadline, competitive window closing |
| **Risk Reduction / OE** | Reduces risk or enables future opportunities | Removes technical bottleneck, unlocks platform integration |

**How:**
1. As a team, use relative sizing (Fibonacci: 1,2,3,5,8,13,20) to assess each factor
2. Sum the three factors = Cost of Delay
3. Estimate Job Duration (also using relative sizing)
4. WSJF = CoD / Duration → highest score gets done first

**Worked Example:**
```
Feature    User-Biz  Time-Crit  Risk/OE  CoD   Duration  WSJF
SSO Integ     8         13         5       26     3        8.7  ← Do first
Reporting    13          3         2       18     8        2.3
API v2        5          5        13       23     5        4.6
```

**When:** Large-scale agile environments (multi-team PI Planning), situations where delay costs matter.

**When NOT to Use:** Very early exploration (Cost of Delay cannot be estimated); solo side projects.

**vs RICE:** RICE has a Confidence dimension but no Time Criticality; WSJF considers delay costs but no reach scope. The two complement each other.

**Common Mistakes:**
- Everything scores high on Time Criticality (ask specifically: "If we delay by one sprint, what exactly do we lose?")
- Duration uses absolute values instead of relative sizing (should use relative sizing to compare within the same batch of items)
- Forgetting to re-score periodically (Cost of Delay changes over time)

---

## Opportunity Cost Framework

**What:** The true cost of a choice = the value of the **best alternative you gave up**. It's not about what you spent, but what you missed. A foundational economics concept, yet frequently overlooked in product management.

**When:** Any resource-constrained decision (time, engineering capacity, budget, management attention).

**How:**
1. **List all alternatives** (including "do nothing" and "defer")
2. **Estimate each alternative's value** (revenue, impact, strategic value, etc.)
3. **Choose the highest-value alternative**
4. **Record the second-best alternative you passed on** — that is your opportunity cost

**Example:**
```
You have a 3-person engineering team and can only do one major project this quarter:
  A: New AI feature → estimated +$200K ARR
  B: Performance optimization → estimated 15% churn reduction (equivalent to $150K ARR)
  C: API marketplace → estimated $50K ARR but opens the platform ecosystem

Choose A → Opportunity cost = $150K (value of foregone B)
Choose B → Opportunity cost = $200K (value of foregone A)
```

**Advanced Application — Attention Opportunity Cost:**
- CEO/CPO attention is the scarcest resource
- Every additional project → less attention per project
- The hidden cost of "doing more" = quality decline across everything

**Common Mistakes:**
- Only considering explicit costs (money) while ignoring implicit opportunity costs (time, attention, team morale)
- Not considering the "do nothing" option (sometimes the highest-ROI action is to do nothing)
- Using sunk cost reasoning instead of opportunity cost thinking ("we already invested, so we must continue" is a fallacy)

---

## Stack Ranking

**What:** Rank all items from #1 to last place, **with no ties allowed**. Originally used heavily by Microsoft (Jack Welch-style management) for employee performance; in product management, used for feature prioritization.

**When:** When the team endlessly debates priorities, when everything is labeled P0, when brutal trade-offs are needed.

**How:**
1. List all items to be ranked
2. Rule: **No ties, no grouping, every item gets a unique rank**
3. Start from both ends — the most important and least important (easier than starting from the middle)
4. Key question: "If you could only do one thing, what would it be?" → That's #1. "If you could do one more?" → #2. And so on.
5. **Cut line:** Draw a line — above the line gets done, below does not

**Core Value:** Forces genuine trade-off conversations. When a stakeholder says "These are all important" → "Sure, but if only one can be #1, which one?"

**When NOT to Use:** For employee performance reviews (abandoned by Microsoft, GE, and others because it created toxic internal competition).

**Common Mistakes:**
- Ranking too many items at fine granularity (ranking 50 items one-by-one is pointless — first use MoSCoW or RICE to coarse-filter to 10-15, then stack rank)
- Ranking is complete but no one draws the cut line (the purpose of ranking is to decide what not to do)
- One person ranks alone without team calibration (too much individual bias)

---

## Buy-a-Feature Game

**What:** A collaborative prioritization method proposed by Luke Hohmann in *Innovation Games* (2006). Give participants a fixed amount of play money and let them "purchase" the features they want most.

**When:** Need customers/stakeholders to directly participate in prioritization; want to observe the discussion process (more insightful than pure voting); feature count in the 5-15 range.

**How:**
1. **Prepare the feature list** (5-15 items, each with a brief description)
2. **Set prices:** Each feature gets a "price" (reflecting estimated cost), and **some features should be too expensive for one person to buy alone** → forces collaboration
3. **Distribute play money:** Each person gets enough to buy roughly 1/3 to 1/2 of the features
4. **Buying round:** Participants freely allocate their budgets, pooling money allowed
5. **Analysis:** Track how many people invested in each feature, amounts invested, collaboration patterns

**Core Insights:**
- Better than simple voting because there is **cost** (voting has no cost, so people vote for everything)
- Observing the **collaboration process** is more valuable than the results (Who lobbied whom? Which features sparked the most discussion?)
- Pooling behavior reveals stakeholder alliance structures

**Common Mistakes:**
- Feature prices set too low (everyone can afford everything → trade-off dynamic lost)
- Only looking at final results, not the process (the discussions during the game are the richest source of insight)
- Not mixing different roles among participants (only PMs playing vs. PMs + customers + engineers → completely different outcomes)

---

## Story Mapping

**What:** Proposed by Jeff Patton in *User Story Mapping* (2014). Organizes user stories into a two-dimensional map: horizontal axis is the user activity flow (narrative flow), vertical axis is importance (decreasing from top to bottom).

**Structure:**
```
Activities →  Search Products   Add to Cart      Checkout          After-Sales
              --------          ----------       --------          -----------
User Tasks    Keyword search    View details     Enter address     Track order
              Browse categories Select options   Choose payment    Request return
              Filters           Add to wishlist  Apply promo code  Contact support
              ─── MVP cut line ──────────────────────────────────
              Recommendation    Compare feature  Installments      Review/rating
              AI search         Share wishlist   Crypto payment    Social sharing
```

**When:** Planning MVP or release scope, cutting scope from a user perspective (rather than a technical perspective).

**How:**
1. **Walking Skeleton:** First walk through the entire user journey left to right (activities)
2. **Fill in Tasks:** List specific user tasks under each activity
3. **Prioritize vertically:** Within each column, rank by importance from top to bottom
4. **Horizontal cut lines:** Draw release cut lines — above the line is R1, below is R2, R3...
5. **Validate:** Each horizontal slice must be a usable end-to-end experience (not a half-finished product)

**vs MoSCoW:** MoSCoW categorizes individual features; Story Mapping places features in the context of the user journey — ensuring each release is a complete user journey rather than a collection of feature fragments.

**Common Mistakes:**
- Vertical axis sorted by technical difficulty rather than user value
- Horizontal slice only covers half the journey (user gets to checkout and finds no payment functionality)
- Treating Story Mapping as a one-time activity (should be continuously updated)
- One person draws it alone without walking through it with the team (Story Mapping's value lies in the consensus-building process)

---

## Framework Comparison and Selection Guide

| Situation | Recommended Framework | Why |
|------|---------|--------|
| Large backlog needing quantitative ranking | RICE | Numbers to compare |
| Delay cost pressure | WSJF | Accounts for Time Criticality |
| Fixed deadline, need to cut scope | MoSCoW | Simple and effective four-way split |
| Customer-centric feature prioritization | Kano + Opportunity Scoring | Data-driven customer needs understanding |
| Team can't agree on priorities | Stack Ranking | Forces trade-offs |
| Planning MVP/Release scope | Story Mapping | Ensures end-to-end experience completeness |
| Customers/stakeholders co-deciding | Buy-a-Feature | Reveals true preferences and alliances |
| Growth team rapid experiments | ICE | Fastest, three dimensions suffice |
| Personal time management | Eisenhower | Intuitive four-quadrant layout |
| Technology/vendor selection | Decision Matrix | Multi-criteria weighted comparison |
