# Prioritization & Decision Frameworks

---

## Value vs Complexity Matrix

**What:** Plot initiatives on a 2x2 matrix by "business value" and "implementation complexity/effort." The most widely used starting point for prioritization. Also called Impact vs Effort Matrix.

**When:** Quickly screening a large backlog, aligning the team on priorities, early-stage roadmap planning.

**Four Quadrants:**
```
              Low Complexity     High Complexity
High Value │  Quick Wins       │  Strategic      │
Low Value  │  Fill-ins         │  Avoid          │
```

| Quadrant | Action |
|----------|--------|
| **Quick Wins** High value, low complexity | Do immediately — highest priority |
| **Strategic** High value, high complexity | Plan then execute — requires dedicated resources |
| **Fill-ins** Low value, low complexity | Do when capacity allows, or assign to junior team members for practice |
| **Avoid** Low value, high complexity | Drop entirely, or redesign the approach |

**How:**
1. Score as a team (never one person's call)
2. Scores are relative (compare within the same batch of items)
3. Execute Quick Wins first, then plan Strategic items, slot Fill-ins into gaps, discard Avoid items

**Scoring Guide (H/M/L):**
| Dimension | High | Medium | Low |
|-----------|------|--------|-----|
| **Value** | Directly impacts revenue or core KPIs; strong customer demand | Improves efficiency or experience but not a direct revenue driver | Nice-to-have with no impact on core business |
| **Complexity** | >1 month, cross-team, high technical uncertainty | 1-4 weeks, single team, known technology | <1 week, one person can deliver |

**Common Mistakes:**
- Everything gets rated "high value" (no forced ranking applied)
- Only chasing Quick Wins while ignoring Strategic items (short-termism)
- Over-optimistic complexity estimates
- Evaluating value only on short-term revenue, ignoring long-term strategic value (brand, platform play, defensibility)
- Team members score independently without calibration (anchor on 1-2 reference items first)

---

## RICE Scoring

**What:** A quantitative prioritization formula developed internally at Intercom, publicly shared by Sean McBride in 2016. Designed so different teams can compare priorities using a common language.

**Formula:** `RICE Score = (Reach x Impact x Confidence) / Effort`

| Factor | Definition | How to Quantify |
|--------|-----------|----------------|
| **R**each | How many people/events are affected within a time period | Number of users reached per quarter (absolute figure) |
| **I**mpact | Degree of impact on each person reached | 3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal |
| **C**onfidence | How confident you are in the above estimates | 100% = high (data-backed), 80% = medium (informed judgment), 50% = low (pure guess) |
| **E**ffort | How many person-months are required | Person-months (all contributors combined) |

**Worked Example:**
```
Feature A: Redesigned onboarding flow
  Reach = 500 (new users per quarter)
  Impact = 2 (high — improves first-run experience)
  Confidence = 80% (supported by A/B test data)
  Effort = 2 person-months
  RICE = (500 x 2 x 0.8) / 2 = 400

Feature B: Advanced reporting
  Reach = 100 (paying users only)
  Impact = 3 (massive — solves a core pain point)
  Confidence = 50% (demand not yet validated)
  Effort = 3 person-months
  RICE = (100 x 3 x 0.5) / 3 = 50

-> Feature A takes priority (RICE 400 vs 50)
```

**When:** Large backlogs needing quantitative comparison, data-driven decision-making (vs gut feel), cross-team resource contention requiring a shared language.

**When NOT to Use:** Pure tech debt paydown (no direct Reach), urgent hotfixes (just do them — no scoring needed).

**Common Mistakes:**
- Double-counting Reach and Impact (Reach is headcount, Impact is per-person magnitude — don't weight Reach)
- Inflating Confidence (assumptions without supporting data should be capped at 50%)
- Inconsistent Effort calibration across teams (align first: what does 1 person-month actually mean?)
- Comparing only final scores without examining structure (a RICE of 400 from massive Reach but tiny Impact has very different strategic implications than the reverse)

---

## ICE Scoring

**What:** A simplified variant of RICE — three dimensions multiplied together.

**Formula:** `ICE Score = Impact x Confidence x Ease`

| Factor | How to Quantify |
|--------|----------------|
| **I**mpact | 1-10 scale |
| **C**onfidence | 1-10 scale |
| **E**ase | 1-10 scale (higher = easier) |

**When:** Rapid decision-making, experiment-heavy teams, growth hacking contexts.

**vs RICE:** No Reach dimension — best suited when all items affect roughly the same audience size.

---

## MoSCoW Method

**What:** Categorize requirements into four priority tiers. The name is an acronym (the "o"s are just for pronunciation).

**Four Categories:**

| Category | Meaning | Suggested Allocation |
|----------|---------|---------------------|
| **M**ust have | Cannot ship without it | ~60% |
| **S**hould have | Important but workarounds exist | ~20% |
| **C**ould have | Nice-to-have enhancements | ~20% |
| **W**on't have (this time) | Explicitly out of scope for this cycle (not forever) | List explicitly |

**When:** Fixed-deadline projects, sprint planning, scope alignment with stakeholders.

**How (Stakeholder Negotiation Tactics):**
1. **Let stakeholders dump everything into Must first** — don't push back immediately
2. **Ask stress-test questions:** "If we couldn't deliver this, could we still launch?" — if yes, it's not a Must
3. **Use Won't have to protect Must:** "To ensure X ships well, we need to drop Y — which matters more to you?"
4. **60/20/20 ratio as a guardrail:** If Must exceeds 60%, that's a red flag — scope is too large
5. **Won't have must be documented and signed off** — prevents scope creep after the fact

**Common Mistakes:**
- Everything is a Must have (no trade-offs — counter with stress-test questions)
- Forgetting to explicitly list Won't have items (stakeholders assume they're included, leading to conflict)
- Blurring the line between Must and Should
- Not revisiting MoSCoW when new requirements arrive (no reclassification)
- Treating Won't have as "never" (it means "not this time")

---

## Kano Model

**What:** A customer satisfaction classification framework developed by Noriaki Kano (1984). The relationship between feature presence/quality and customer satisfaction is nonlinear.

**When:** Unclear what customers truly care about; need a customer lens for feature trade-offs.

**Five Categories:**

| Category | When Present | When Absent | Example |
|----------|-------------|-------------|---------|
| **Must-be** (Basic) | No added satisfaction | Major dissatisfaction | Seatbelts, login functionality |
| **One-dimensional** (Performance) | More = more satisfied | Less = less satisfied | Battery life, page load speed |
| **Attractive** (Delight) | Major satisfaction boost | No dissatisfaction | Unexpected delight features |
| **Indifferent** | No effect | No effect | Features customers don't care about |
| **Reverse** | Causes dissatisfaction | Causes satisfaction | Overly complex features |

**How — Kano Questionnaire and Classification Matrix:**

For each feature, ask two questions (functional + dysfunctional):
1. "If this feature were present, how would you feel?" (functional question)
2. "If this feature were absent, how would you feel?" (dysfunctional question)

Each question has five response options: I like it / I expect it / I'm neutral / I can tolerate it / I dislike it

**Classification Matrix:** Cross-reference both answers:
```
Dysfunctional ->    Like    Expect   Neutral  Tolerate  Dislike
Functional v
Like              Q        A        A        A         O
Expect            R        I        I        I         M
Neutral           R        I        I        I         M
Tolerate          R        I        I        I         M
Dislike           R        R        R        R         Q

A=Attractive  O=One-dimensional  M=Must-be
R=Reverse     I=Indifferent      Q=Questionable
```

**Advanced Analysis:**
- For each feature, calculate the percentage of responses in each category (don't just take the majority)
- Use the Customer Satisfaction Coefficient:
  - Better = (A + O) / (A + O + M + I) — satisfaction uplift when feature is present
  - Worse = (O + M) / (A + O + M + I) x -1 — dissatisfaction when feature is absent
- Scatter plot: X = Better, Y = Worse — instantly reveals feature priority

**Common Mistakes:**
- Skipping the questionnaire and guessing (Kano's value comes from real customer data)
- Forgetting that classifications shift over time (today's Attractive becomes tomorrow's Must-be — retest annually at minimum)
- Building Indifferent features anyway (wasted resources)
- Writing questions too abstractly ("better performance" — be specific at the feature level)
- Looking only at the final classification, not the distribution (40% Must-be + 35% Attractive = ambiguous positioning — split the feature further)

---

## Decision Matrix / Weighted Scoring

**What:** List options and evaluation criteria, assign weights to each criterion, score each option against each criterion, and rank by weighted total.

**When:** Systematic comparison of multiple options (vendor selection, technology choice, solution evaluation).

**How:**
1. List all options (rows)
2. Define evaluation criteria (columns)
3. Assign weights to each criterion (summing to 100%)
4. Score each option on each criterion (1-5 or 1-10)
5. Weighted Total = Sum of (Score x Weight)

**Example:**
```
              Cost(30%)  Features(40%)  Usability(20%)  Support(10%)  Weighted Total
Option A        4            3              5              4            3.7
Option B        3            5              3              3            3.8
Option C        5            2              4              5            3.4
```

**Common Mistakes:**
- Weights dominated by one person (should be a team discussion)
- Correlated criteria (leads to double-counting)
- Too little spread in scores (no differentiation)

---

## Eisenhower Matrix

**What:** A 2x2 time management matrix named after U.S. President Eisenhower.

**Structure:**
```
              Urgent          Not Urgent
Important │  Do First      │  Schedule      │
Not Imp.  │  Delegate      │  Eliminate     │
```

| Quadrant | Action |
|----------|--------|
| **Q1 Urgent + Important** | Do immediately |
| **Q2 Not Urgent + Important** | Schedule dedicated time (the highest-value quadrant) |
| **Q3 Urgent + Not Important** | Delegate to others |
| **Q4 Not Urgent + Not Important** | Eliminate |

**When:** Personal time management, team workload prioritization.

**Key Insight:** High-performance individuals spend the most time in Q2 (not urgent but important), because Q1 crises typically arise from neglecting Q2 work.

---

## Opportunity Scoring

**What:** Compare the gap between how important a feature is to customers and how satisfied they currently are. The larger the gap, the bigger the opportunity.

**Formula:** `Opportunity = Importance + max(Importance - Satisfaction, 0)`

**When:** You have customer survey data and need to identify the highest-potential improvement areas.

**How:**
1. Survey customers: "How important is this feature? (1-10)" and "How satisfied are you currently? (1-10)"
2. Plot a scatter chart: X = Importance, Y = Satisfaction
3. Bottom-right quadrant (high importance, low satisfaction) = biggest opportunities

**vs Kano:** Kano classifies the nature of features (Must-be vs Attractive); Opportunity Scoring quantifies improvement priority. The two complement each other well.

---

## WSJF — Weighted Shortest Job First

**What:** The core prioritization method in SAFe (Scaled Agile Framework). Theoretical foundations laid by Don Reinertsen in *The Principles of Product Development Flow*. Central concept: **Cost of Delay divided by Duration** — do the highest-ratio items first.

**Formula:**
```
WSJF = Cost of Delay / Job Duration (or Job Size)

Cost of Delay = User-Business Value + Time Criticality + Risk Reduction/Opportunity Enablement
```

**Three Cost of Delay Components:**

| Factor | Definition | High Score (20) Example |
|--------|-----------|----------------------|
| **User-Business Value** | Direct value to users or the business | Strong customer demand; directly impacts revenue |
| **Time Criticality** | How much damage does delay cause | Regulatory deadline; competitive window closing |
| **Risk Reduction / OE** | Reduces risk or enables future opportunities | Removes a technical bottleneck; unlocks platform integration |

**How:**
1. As a team, use relative sizing (Fibonacci: 1, 2, 3, 5, 8, 13, 20) to score each factor
2. Sum the three factors = Cost of Delay
3. Estimate Job Duration (also using relative sizing)
4. WSJF = CoD / Duration — highest score goes first

**Worked Example:**
```
Feature       User-Biz  Time-Crit  Risk/OE  CoD   Duration  WSJF
SSO Integration  8         13         5       26     3        8.7  <- Do first
Report Upgrade  13          3         2       18     8        2.3
API v2           5          5        13       23     5        4.6
```

**When:** Large-scale agile environments (multi-team PI Planning), situations where delay cost matters.

**When NOT to Use:** Very early exploration (Cost of Delay can't be estimated), solo side projects.

**vs RICE:** RICE has a Confidence dimension but no Time Criticality; WSJF accounts for delay cost but not audience reach. The two are complementary.

**Common Mistakes:**
- Scoring everything high on Time Criticality (ask specifically: "If we delay this one sprint, what do we lose?")
- Using absolute values for Duration instead of relative sizing (compare within the same batch)
- Forgetting to re-score periodically (Cost of Delay changes over time)

---

## Opportunity Cost Framework

**What:** The true cost of any choice = the value of the **best alternative you gave up**. It's not what you spent — it's what you missed. A foundational economics concept, yet frequently overlooked in product management.

**When:** Any resource-constrained decision (time, engineering capacity, budget, management attention).

**How:**
1. **List all alternatives** (including "do nothing" and "do later")
2. **Estimate each alternative's value** (revenue, impact, strategic value, etc.)
3. **Choose the highest-value alternative**
4. **Document the second-best option you're giving up** — that's your opportunity cost

**Example:**
```
You have a 3-person engineering team. This quarter you can tackle only one major project:
  A: New AI feature -> estimated +$200K ARR
  B: Performance optimization -> estimated 15% churn reduction (equivalent to $150K ARR)
  C: API marketplace -> estimated $50K ARR but opens the platform ecosystem

Choose A -> Opportunity cost = $150K (the value of B you gave up)
Choose B -> Opportunity cost = $200K (the value of A you gave up)
```

**Advanced Application — Attention Opportunity Cost:**
- CEO/CPO attention is the scarcest resource
- Every additional project dilutes attention per project
- The hidden cost of "doing more" = declining quality across everything

**Common Mistakes:**
- Focusing only on explicit costs (money) while ignoring implicit opportunity costs (time, attention, team morale)
- Not considering "do nothing" as an option (sometimes the highest-ROI action is inaction)
- Substituting sunk cost thinking for opportunity cost thinking ("we've already invested so we must continue" is a fallacy)

---

## Stack Ranking (Forced Ranking)

**What:** Rank every item from #1 to last — **no ties allowed**. Originally used heavily in employee performance reviews (Jack Welch-era management at Microsoft and GE); in product management, applied to feature prioritization.

**When:** The team is deadlocked on priorities, everything is labeled P0, ruthless trade-offs are needed.

**How:**
1. List all items to be ranked
2. Rule: **No ties, no grouping — every item gets a unique rank**
3. Start from both ends — the most important and least important — then work inward (easier than starting from the middle)
4. Key question: "If you could only do one thing, which would it be?" — that's #1. "If you could do one more?" — that's #2. Continue.
5. **Cut line:** Draw a line — above the line gets built, below does not

**Core Value:** Forces genuine trade-off conversations. When a stakeholder says "These are all important" — respond with "Agreed, but if only one could be #1, which is it?"

**When NOT to Use:** Employee performance reviews (abandoned by Microsoft, GE, and others due to toxic internal competition).

**Common Mistakes:**
- Ranking too many items (ranking 50 items individually is pointless — first rough-screen to 10-15 with MoSCoW or RICE, then stack rank)
- Ranking without cutting (the purpose of ranking is deciding what NOT to do)
- One person ranks alone without team calibration (personal bias dominates)

---

## Buy-a-Feature Game

**What:** A collaborative prioritization method from Luke Hohmann's *Innovation Games* (2006). Give participants a fixed budget of play money and have them "purchase" the features they want most.

**When:** Need direct customer/stakeholder involvement in prioritization, want to observe the discussion process (richer insight than a simple vote), feature set is 5-15 items.

**How:**
1. **Prepare the feature list** (5-15 items with brief descriptions)
2. **Price each feature** (reflecting estimated cost) — **some features should be too expensive for any one person** to force collaboration
3. **Distribute play money:** Each person gets enough to buy roughly 1/3 to 1/2 of the features
4. **Buying round:** Participants freely allocate budgets and can pool money for expensive features
5. **Analysis:** Track how many people invested in each feature, total investment amount, and collaboration patterns

**Core Insights:**
- Superior to simple voting because there's a **cost** (voting is free, so people vote for everything)
- Observing **collaboration dynamics** is more valuable than the final tally (Who lobbied whom? Which features sparked the most debate?)
- Co-investment patterns reveal stakeholder alliance structures

**Common Mistakes:**
- Pricing features too low (everyone can afford everything — eliminates the trade-off)
- Looking only at results, not the process (the discussions during the game are the richest source of insight)
- Not mixing participant roles (PMs only vs PMs + customers + engineers produce entirely different outcomes)

---

## Story Mapping

**What:** Proposed by Jeff Patton in *User Story Mapping* (2014). Organize user stories on a two-dimensional map: the horizontal axis is the user activity flow (narrative flow), the vertical axis is importance (decreasing from top to bottom).

**Structure:**
```
Activities ->  Search Products   Add to Cart      Checkout          After-Sales
               ---------------  ---------------  ----------------  ---------------
User Tasks     Keyword search   View details     Enter address     Track order
               Browse categories Select options   Choose payment    Request return
               Apply filters    Add to favorites  Apply coupon      Contact support
               --- MVP cut line ───────────────────────────────────
               Recommendation   Compare feature  Installment pay   Review/rating
               AI search        Wishlist sharing  Crypto payment    Social sharing
```

**When:** Planning MVP or release scope, cutting scope from a user perspective (not a technical one).

**How:**
1. **Walking Skeleton:** Walk through the complete user journey left to right (activities)
2. **Fill in Tasks:** List specific user tasks under each activity
3. **Prioritize Vertically:** Within each column, order by importance from top to bottom
4. **Horizontal Cut Lines:** Draw release boundaries — above the line is R1, below is R2, R3, etc.
5. **Validate:** Every horizontal slice should be a usable end-to-end experience (not a half-built fragment)

**vs MoSCoW:** MoSCoW categorizes individual features; Story Mapping places features in the context of the user journey — ensuring every release delivers a complete user flow rather than disconnected feature fragments.

**Common Mistakes:**
- Sorting the vertical axis by technical difficulty instead of user value
- Cutting a horizontal slice that covers only half the flow (user gets to checkout and finds no payment option)
- Treating the Story Map as a one-time exercise (it should be continuously updated)
- One person builds the map without walking through it with the team (the consensus-building process is Story Mapping's core value)

---

## Framework Comparison & Selection Guide

| Situation | Recommended Framework | Why |
|-----------|----------------------|-----|
| Large backlog needing quantitative ranking | RICE | Provides comparable scores |
| Delay cost pressure | WSJF | Accounts for Time Criticality |
| Fixed deadline, need to cut scope | MoSCoW | Simple and effective four-tier classification |
| Customer-centric feature prioritization | Kano + Opportunity Scoring | Data-driven customer needs understanding |
| Team deadlocked on priorities | Stack Ranking | Forces trade-off conversations |
| Planning MVP/release scope | Story Mapping | Ensures end-to-end experience completeness |
| Customer/stakeholder co-decision | Buy-a-Feature | Reveals true preferences and alliances |
| Growth team running rapid experiments | ICE | Fastest — three dimensions suffice |
| Personal time management | Eisenhower | Intuitive four-quadrant model |
| Technology/vendor selection | Decision Matrix | Multi-criteria weighted comparison |
