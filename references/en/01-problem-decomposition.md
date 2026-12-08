# Problem Decomposition Frameworks

---

## MECE (Mutually Exclusive, Collectively Exhaustive)

**What:** Each category does not overlap (ME), and all categories combined cover the entire universe (CE). Core McKinsey methodology developed by Barbara Minto in the 1960s-70s. The foundation of all structured thinking.

**When:** Any situation that requires breaking down a problem. This is the foundation for every other framework.

**When NOT to use:** When the problem is inherently highly interdependent and cannot be cleanly separated (e.g., ecosystems, complex adaptive systems). In such cases, Systems Thinking (see `references/13-management-theory.md`) is more appropriate.

**How:**
1. Define the whole (universe) you are decomposing — set clear scope boundaries
2. Choose a decomposition dimension — use only one dimension per level
3. Check ME: each element falls into exactly one bucket
4. Check CE: all buckets together = the whole, nothing is missing
5. Recurse: each bucket can be further decomposed using a different dimension

**Common Decomposition Dimensions (MECE Dimension Toolkit):**

| Dimension Type | Examples | Best For |
|---------|------|---------|
| **Time** | Past / Present / Future | Strategic planning, change narratives |
| **Process** | Input / Processing / Output | Operational issues, efficiency analysis |
| **Stakeholder** | Customers / Employees / Shareholders / Suppliers / Regulators | Stakeholder analysis |
| **Internal/External** | Internal / External | SWOT, environmental analysis |
| **Quantitative Decomposition** | Revenue = Volume × Price | Financial problems, revenue analysis |
| **Customer Segment** | New / Existing, Large / Mid / Small | Market segmentation, customer strategy |
| **Geography** | North / Central / South, Domestic / International | Market expansion |
| **Product Line** | Product A / B / C | Product portfolio analysis |
| **Value Chain** | Procurement → Production → Logistics → Sales → After-sales | Cost analysis, competitive advantage |
| **80/20** | Vital few / Trivial many | Prioritization |

**The Art of Recursive Decomposition:**
- **Level 1:** Choose the most discriminating dimension (one that splits the problem into maximally different buckets)
- **Level 2:** Each bucket is decomposed using the most appropriate dimension for it (different buckets can use different dimensions)
- **Stopping Criteria:** Leaf nodes can be directly answered or acted upon — typically 2-3 levels is sufficient
- **Golden Rule:** Better to have imperfect CE than to lose ME — overlap is harder to handle than gaps

**Worked Example — "Why did Q3 revenue decline?":**
```
Revenue Decline (-15%)
├── Customer Count Decline (-8%)
│   ├── New Customer Acquisition Down (-20%)
│   │   ├── Marketing Reach Down (ad budget cut 30%)
│   │   └── Conversion Rate Down (landing page redesign CVR -15%)
│   └── Existing Customer Churn Up (+5pp)
│       ├── Product Satisfaction Down (NPS -12)
│       └── Competitor Poaching (three accounts switched to Competitor X)
└── Average Revenue Per Customer Down (-7%)
    ├── Product Mix Shift (high-ARPU product share declined)
    └── Increased Discounting (sales reps discounting aggressively to retain accounts)
```

**Common Mistakes:**
- Categories overlap ("online customers vs. young customers" — not ME)
- Missing a bucket (only splitting into "do vs. don't" while missing "defer" and "outsource")
- Decomposing too deep, causing analysis paralysis (2-3 levels is usually enough)
- Forcing meaningless categories for MECE's sake ("Other" at 60% = wrong decomposition dimension)
- Mixing multiple dimensions in the same level ("enterprise clients / online clients / international clients" — three different dimensions)

---

## Issue Tree

**What:** Recursively decompose a core question into sub-questions, with each level being MECE, until leaf nodes can be directly answered or acted upon. The core problem-solving tool at McKinsey/BCG.

**When:** Facing complex, ambiguous business problems that require structured root cause analysis or solution finding.

**When NOT to use:** When the problem is already clear and just needs execution (no need to decompose); when creative divergence is needed (brainstorm first, then use Issue Tree to converge).

**Structure:**
```
Core Question
├── Sub-question A (MECE siblings)
│   ├── A-1 (answerable)
│   ├── A-2 (answerable)
│   └── A-3 (decompose further)
│       ├── A-3-1
│       └── A-3-2
├── Sub-question B
└── Sub-question C
```

**Two Types:**

### Diagnostic Tree (Why Tree)
- Used to find root causes
- Each level asks "Why?"
- Leaf nodes = verifiable hypotheses

**Example:**
```
Why is profit declining?
├── Revenue declining?
│   ├── Customer count declining? (→ check CRM data)
│   ├── Average order value declining? (→ check POS data)
│   └── Purchase frequency declining? (→ check repeat rate)
└── Costs rising?
    ├── Fixed costs rising? (→ check rent/payroll)
    ├── Variable costs rising? (→ check materials/logistics)
    └── One-time expenses? (→ check extraordinary charges)
```

### Solution Tree (How Tree)
- Used to find solutions
- Each level asks "How?"
- Leaf nodes = actionable items

**Example:**
```
How to increase Q1 SaaS revenue?
├── Acquire new customers
│   ├── Expand pipeline (more leads)
│   ├── Improve close rate (optimize sales process)
│   └── Enter new markets (beyond current verticals)
├── Increase average deal size
│   ├── Upsell to higher tier
│   ├── Cross-sell complementary products
│   └── Add consulting services
└── Reduce churn
    ├── Improve activation rate (get customers to adopt)
    └── Increase switching cost (deeper integrations)
```

**Building an Issue Tree — Four Steps:**
1. **Define the core question** — One sentence, with clear scope ("Why did North American Q3 revenue drop 15%?" not "Revenue is bad")
2. **First cut** — Use the highest-leverage dimension (usually a quantitative decomposition: revenue × cost, volume × price)
3. **Expand level by level** — MECE decompose each sub-question until you reach leaf nodes
4. **Mark priorities** — Not every branch needs to be pursued; mark the "most likely" and "highest impact" branches to investigate first

**Stopping Rule:** Leaf nodes must be directly answerable (data point) or directly actionable (action item). If still ambiguous, decompose further.

**Common Mistakes:**
- First-level cut is not MECE (everything downstream is skewed)
- Treating all branches with equal weight (there should be priorities)
- Mixing Diagnostic and Solution trees (finish diagnosis before finding solutions)

---

## Hypothesis Tree

**What:** A variant of the Issue Tree. Instead of open-ended exploration, you start with a hypothesis and design a validation path. McKinsey's Hypothesis-Driven Problem Solving.

**When:** Time-pressured situations that need rapid focus. More directional than Issue Tree. Typical scenario: a 48-hour due diligence deadline.

**When NOT to use:** When you have zero intuition about the problem (use Issue Tree to explore first, then switch to Hypothesis Tree).

**How:**
1. **State a hypothesis:** "I believe X is caused by Y" — specific enough to be falsifiable
2. **Decompose the hypothesis** into verifiable sub-hypotheses
3. Design a **validation method** (data/analysis) for each sub-hypothesis
4. **Attempt to falsify** the hypothesis — look for disconfirming evidence, not supporting evidence
5. Hypothesis holds up → proceed; falsified → revise the hypothesis

**Worked Example:**
```
Hypothesis: Slack's Q3 revenue decline is primarily a sales process issue, not a product issue
├── Sub-hypothesis 1: Pipeline volume hasn't declined (product attractiveness intact)
│   └── Validate: check CRM leads count YoY
├── Sub-hypothesis 2: Close rate declined (sales process has issues)
│   └── Validate: check stage-by-stage conversion rate changes
├── Sub-hypothesis 3: Sales cycle lengthened (decision process stalled)
│   └── Validate: check average days-to-close
└── Counter-hypothesis: If product is the issue → NPS should have declined
    └── Validate: check NPS trend
```

**vs Issue Tree:** Issue Tree asks "What are all the dimensions of this problem?" (open-ended). Hypothesis Tree asks "I believe the answer is X — let me prove or disprove it." (focused).

**Key Insight:** A good hypothesis = directional + falsifiable + immediately actionable if correct. "The market is bad" is a bad hypothesis (too vague, unfalsifiable). "Close rate dropped from 25% to 15% because we lack an ROI calculator" is a good hypothesis.

---

## Scenario Planning

**What:** Not about predicting the future, but about constructing multiple plausible future scenarios and designing response strategies for each. Pioneered by Shell in the 1970s, which successfully anticipated the oil crisis.

**When:** Highly uncertain environments, long-term strategic planning, when you need to prepare for multiple possibilities.

**When NOT to use:** Short-term execution problems (use Issue Tree); known, linear problems.

**How — Six Steps:**
1. **Define the core question:** "How will the enterprise AI market evolve over the next 3-5 years?"
2. **Identify key driving forces:** List all factors influencing the outcome
3. **Select the two most uncertain × highest impact axes:** Build a 2×2 matrix
4. **Construct four scenarios:** One story per quadrant (each with a name and narrative)
5. **Assess impact of each scenario:** What does this mean for our business?
6. **Design a Robust Strategy:** Strategies that work in all scenarios + contingency plans for each

**Worked Example — Enterprise AI Market, Next 3 Years:**
```
        Regulation Strict ↑
    ┌────────┬────────┐
    │ Scen C │ Scen A │
    │"Compli-│"AI Gov │
    │ ance   │ Boom"  │
    │ Fatigue│        │
AI Adoption Low ←──┼──→ AI Adoption High
    │        │        │
    │ Scen D │ Scen B │
    │"Ice    │"Wild   │
    │ Age"   │ West"  │
    └────────┴────────┘
        Regulation Loose ↓

Scenario A (most favorable): High AI adoption + strict regulation → governance is a must-have, market booms
Scenario B: High AI adoption + loose regulation → AI widely used but no one feels the need to govern it
Scenario C: Low AI adoption + strict regulation → compliance demand exists but market is small
Scenario D (least favorable): Low AI adoption + loose regulation → no market
```

**Robust Strategy Design:**
- **Do in all scenarios:** Build brand awareness, accumulate customer case studies
- **Scenario A accelerator:** Rapidly scale the sales team
- **Scenario B pivot:** Shift value proposition from "compliance" to "efficiency gains"
- **Scenario D kill switch:** If still in Scenario D by 20XX → consider pivoting the business

**Common Mistakes:**
- Only constructing scenarios you hope for (Wishful Thinking)
- Too many scenarios (4 is enough — 2 is too few, 6 is too many)
- Not designing specific strategies for each scenario (just drawing the matrix and stopping)
- Treating scenarios as predictions (the value of Scenario Planning is preparation, not prediction)

---

## Assumption Mapping

**What:** Surface all assumptions behind a business plan, arrange them by "certainty" and "impact," and prioritize validating high-impact × low-certainty assumptions first.

**When:** New product launch, new market entry, before any major decision. This is the precursor step to Lean Startup's "Build-Measure-Learn."

**When NOT to use:** Pure execution tasks; mature businesses where assumptions have already been thoroughly validated.

**Structure — 2×2 Matrix:**
```
        High Impact
    ┌──────────┬──────────┐
    │ ⚠️ Validate │ ✅ Monitor  │
    │ First      │ Only       │
    │            │            │
Low Certainty ←────┼────→ High Certainty
    │            │            │
    │ 🔍 Validate │ ✓ Ignore   │
    │ If Time     │            │
    │ Permits     │            │
    └──────────┴──────────┘
        Low Impact
```

**How:**
1. **List all assumptions:** "Customers will pay $X," "Market size is Y," "Technology can be completed in Z months"
2. **Plot on the matrix:** Assess each assumption's certainty and impact
3. **Prioritize the upper-left:** High impact × low certainty = most dangerous assumptions
4. **Design minimum viable experiments:** Validate the most critical assumptions with minimal resources

**Worked Example — New SaaS Product Assumptions:**

| Assumption | Certainty | Impact | Priority |
|------|--------|--------|--------|
| Enterprises need AI governance | High | High | ✅ Validated |
| Willing to pay enterprise tier pricing | Medium | High | ⚠️ Must validate |
| CIO is the decision maker | Medium | High | ⚠️ Must validate |
| Can deploy in 3 months | High | Medium | ✅ Have case studies |
| Non-financial verticals also have demand | Low | Medium | 🔍 Exploring |

**vs Pre-Mortem:** Assumption Mapping asks "Which assumptions might be wrong?" Pre-Mortem asks "Assuming we already failed, why?" They complement each other: use Assumption Mapping to surface assumptions, then Pre-Mortem to imagine failure scenarios.

---

## Pre-Mortem

**What:** Proposed by Gary Klein. Assume the project has already failed, then reason backward about "what caused the failure." Compared to asking "what could go wrong," Pre-Mortem bypasses cognitive biases (especially Overconfidence Bias and Planning Fallacy) by presupposing failure.

**When:** Before major decisions, at project kickoff, during Strategy Reviews.

**How — Five Steps:**
1. **Set the scene:** "Imagine it's 6 months from now, and this project has completely failed."
2. **Silent writing:** Each person independently writes "what caused the failure" (3-5 minutes)
3. **Round-robin sharing:** Each person reads one reason aloud — no discussion, only recording
4. **Categorize:** Group all failure causes (internal/external, controllable/uncontrollable)
5. **Design preventive measures:** Create specific countermeasures for the highest-risk causes

**Why it works:** Standard risk assessments are easily influenced by groupthink (everyone is optimistic). Pre-Mortem flips the stance: "Your job is to explain why we failed" → creates a safe space to express concerns.

**Worked Example — Netflix Entering Live Sports Streaming:**
```
Pre-Mortem Results (assuming failure):
1. Bidding war for rights drives costs above profitable levels → Prevention: set hard ceiling, pursue secondary/niche sports first
2. Latency and buffering issues damage brand perception → Prevention: run pilot with low-stakes event, invest in CDN
3. Core subscribers churn because they don't want sports → Prevention: make it an optional add-on tier, not bundled
4. ESPN+ and Amazon Prime Video already locked up key content → Prevention: target emerging sports (F1 was available, MLS, etc.)
5. Internal engineering resources pulled from recommendation engine → Prevention: set dedicated headcount ratio
```

**vs Assumption Mapping:** Assumption Mapping is structured (list assumptions → assess → rank). Pre-Mortem is divergent (imagine failure → free-associate). Recommended approach: Pre-Mortem first to diverge, then Assumption Mapping to converge.

---

## 5 Whys

**What:** Ask "Why?" five consecutive times, drilling deeper layer by layer until you reach the root cause. Originated from the Toyota Production System (TPS), introduced by Taiichi Ohno.

**When:** When a problem looks simple on the surface but you suspect deeper underlying causes. Best for linear deep-diving into a single issue.

**When NOT to use:** When the problem has multiple parallel causes (use Fishbone); when you need a systematic full-scope review (use Issue Tree).

**Example:**
```
Problem: Customer complaints increasing
Why 1: Response times got longer → Why?
Why 2: Customer support is understaffed → Why?
Why 3: Two people resigned → Why?
Why 4: Team morale is low → Why?
Why 5: No career development path ← Root cause (actionable)
```

**Advanced 5 Whys — Branching Method:**
Sometimes one "Why" has multiple answers — track each branch:
```
Why 2: Customer support is understaffed
├── Why 3a: Two people resigned → Why 4a: Low morale → Why 5a: No career path
└── Why 3b: No backfills hired → Why 4b: HR froze hiring → Why 5b: Company cutting costs
```
→ Root causes may be two: career development policy + budget policy

**Stopping Rule:**
- The answer is already actionable (create a career path ← executable)
- The answer reaches a level beyond your control (global recession ← stop one level up)
- It doesn't have to be exactly 5 times — might reach root cause at 3, or might need 7

**Common Mistakes:**
- Stopping at layer 1-2 and assuming you found the root cause
- Only following one path per layer (root causes can have multiple branches)
- Answers too vague ("poor management" is not a useful root cause → what *aspect* of management is poor?)
- Turning it into a blame tool instead of an analysis tool ("Because John made a mistake" → Why does the system allow this kind of mistake?)

---

## First Principles Thinking

**What:** Break a problem down to its most fundamental facts and axioms, then rebuild from there — rather than relying on analogy or convention. Originated from Aristotle; widely popularized in modern business by Elon Musk.

**When:** When the existing approach is taken for granted by everyone, but you suspect there is a fundamentally better way. Best for disruptive innovation.

**When NOT to use:** When the problem doesn't require innovation (existing best practices are sufficient); when time is tight and the current solution is good enough.

**Three Steps:**
1. **Identify assumptions:** "Everyone does it this way, so..." → List all assumptions taken for granted
2. **Reduce to fundamental facts:** What are the physical/economic/logical facts we know for certain?
3. **Rebuild from facts:** Starting from zero, based on these facts, what is the optimal approach?

**Worked Example — Tesla Battery:**
```
Conventional assumption: Batteries are expensive ($600/kWh) → EVs must be expensive
First Principles:
  Fact 1: Raw materials (cobalt, nickel, lithium, carbon) market price is only 1/3 of retail
  Fact 2: Processing and assembly technology is well-understood
  Fact 3: Economies of scale can reduce processing costs
Rebuild: Build Gigafactory → vertical integration → drive cost below $100/kWh
```

**Worked Example — Spotify Podcasting Strategy:**
```
Conventional assumption: Podcast monetization = ads (like radio) → low margin, commodity
First Principles:
  Fact 1: Podcasts are audio content users engage with for 30-60 min per session (high attention)
  Fact 2: The content graph (who listens to what) is a recommendation signal
  Fact 3: Exclusive content drives platform lock-in (proven by Netflix for video)
Rebuild: Don't just aggregate → acquire exclusive shows → use listening data to recommend → become the platform, not a player
```

**vs 5 Whys:** 5 Whys drills down into "why is there a problem" (problem-oriented). First Principles asks "if starting from scratch, what's the best approach?" (innovation-oriented).

**vs Analogical Reasoning:** Analogy is "Uber for X" → fast but error-prone. First Principles derives from facts → slower but more likely correct. In practice, combine both: use analogy to generate hypotheses, then First Principles to validate.

---

## Root Cause Analysis / Fishbone Diagram

**What:** Developed by Kaoru Ishikawa in the 1960s. A visual tool that categorizes possible causes of a problem into major bones (usually 6M), with each bone further subdivided. Also known as Ishikawa Diagram or Cause-and-Effect Diagram.

**When:** When the problem's causes may come from multiple areas and you need a systematic inventory. This is a "breadth-first" analysis.

**When NOT to use:** When the cause is already clear (just solve it); when you need to deep-track a single causal chain (use 5 Whys).

**Structure:**
```
                    ┌── Man (People)
                    ├── Machine (Systems/Tools)
Problem ←──────────┤── Method (Process)
                    ├── Material (Data/Inputs)
                    ├── Measurement (Metrics)
                    └── Mother Nature (Environment/External)
```

**The 6M can be adapted to fit your context:**

| Industry/Context | Major Bone Categories |
|----------|---------|
| Manufacturing | Man, Machine, Method, Material, Measurement, Mother Nature |
| Services | People, Process, Technology, Policy, Place |
| Software | Code, Config, Infra, Data, User, External |
| Sales | People, Process, Product, Pricing, Promotion, Competition |
| AI Projects | Model, Data, Infra, Prompt, User, Integration |

**Worked Example — Product Demo Failed to Convert:**
```
                 ┌── People: Demo presenter unfamiliar with prospect's industry
                 ├── Process: Demo flow was not customized to prospect's use case
Demo Failed ───┤── Product: Key feature was buggy in demo environment
                 ├── Data: Demo data didn't resemble real-world data
                 ├── Pricing: Quote revealed too early, caused sticker shock
                 └── External: Champion lost internal sponsorship
```

**How to Use:**
1. Draw the fishbone structure
2. Team brainstorms possible causes under each major bone
3. For each possible cause, ask "Why?" to extend into smaller bones
4. **Vote/Assess:** Which causes are most likely? Which have the highest impact?
5. Design validation and countermeasures for the highest-priority causes

**vs 5 Whys:** Fishbone is "breadth-first" (all possible causes), 5 Whys is "depth-first" (following one chain down). Best used in combination: Fishbone to inventory, then 5 Whys to deep-dive the most suspicious branches.

---

## Pareto Analysis (80/20 Rule)

**What:** Vilfredo Pareto observed that 80% of outcomes come from 20% of causes. As a decomposition tool, Pareto helps you rapidly focus after breaking down a problem.

**When:** After a problem has been decomposed using Issue Tree or Fishbone, and you need to decide which items to tackle first. Prioritization when resources are limited.

**How:**
1. List all causes/items
2. Quantify each item's impact (frequency, dollar amount, time, etc.)
3. Sort from largest to smallest
4. Calculate cumulative percentage
5. Find the 80% threshold → those are your vital few

**Worked Example — Customer Churn Reasons:**

| Reason | Churned Customers | Share | Cumulative |
|------|-----------|------|------|
| Price too high | 45 | 36% | 36% |
| Feature gaps | 30 | 24% | 60% |
| Poor support | 20 | 16% | 76% |
| Slow onboarding | 10 | 8% | 84% |
| Acquired/merged away | 8 | 6.4% | 90.4% |
| Other | 12 | 9.6% | 100% |

→ The top three reasons (36%+24%+16%=76%) account for most of the problem.

**When 80/20 Doesn't Hold:**
- Highly uniform distributions (each cause contributes roughly equally)
- Strong long-tail effects (every small cause matters)
- In these cases, switch to Decision Matrix (see `references/03-prioritization.md`)

---

## Framework Combination Patterns

Problem decomposition rarely uses a single tool. Common combinations:

| Combination | Use Case | Steps |
|------|------|------|
| **Fishbone → 5 Whys** | Breadth-first then depth-first | Fishbone to find all possible causes → 5 Whys to deep-dive the most suspicious |
| **MECE → Issue Tree → Pareto** | Structured prioritization | MECE to cut → Issue Tree to expand → Pareto to focus |
| **Pre-Mortem → Assumption Mapping** | Risk management | Pre-Mortem to diverge and find risks → Assumption Mapping to structure and rank |
| **First Principles → Hypothesis Tree** | Innovation validation | First Principles to rebuild → Hypothesis Tree to design validation |
| **Scenario Planning → Issue Tree** | Strategic planning | Construct scenarios → Issue Tree to analyze impact and strategy for each |
| **Issue Tree → Hypothesis Tree** | From exploration to focus | Issue Tree to inventory → lock in a direction, then Hypothesis Tree for rapid validation |
