# Problem Decomposition Frameworks

---

## MECE (Mutually Exclusive, Collectively Exhaustive)

**What:** Each category is non-overlapping (ME), and all categories together cover the entire space (CE). Core McKinsey methodology developed by Barbara Minto in the 1960s-70s. The foundation of all structured thinking.

**When:** Any situation that requires breaking down a problem. This is the bedrock beneath every other framework.

**When NOT to use:** When the problem is inherently interdependent and cannot be cleanly separated (e.g., ecosystems, complex adaptive systems). In those cases, Systems Thinking (see `references/13-management-theory.md`) is a better fit.

**How:**
1. Define the whole (universe) — set clear scope boundaries
2. Choose a decomposition dimension — use only one dimension per level
3. Check ME: every element falls in exactly one bucket
4. Check CE: all buckets sum to the whole, nothing is missing
5. Recurse: each bucket can be further decomposed along a different dimension

**Common Decomposition Dimensions (MECE Dimension Toolkit):**

| Dimension Type | Examples | Best For |
|---------|------|---------|
| **Time** | Past / Present / Future | Strategic planning, change narratives |
| **Process** | Input / Process / Output | Operations, efficiency analysis |
| **Stakeholder** | Customers / Employees / Shareholders / Suppliers / Regulators | Stakeholder analysis |
| **Internal vs. External** | Internal / External | SWOT, environmental analysis |
| **Quantitative Decomposition** | Revenue = Volume x Price | Financial problems, revenue analysis |
| **Customer Segment** | New / Existing, Enterprise / Mid-market / SMB | Market segmentation, customer strategy |
| **Geography** | Americas / EMEA / APAC, Domestic / International | Market expansion |
| **Product Line** | Product A / B / C | Portfolio analysis |
| **Value Chain** | Procurement → Production → Logistics → Sales → After-sales | Cost analysis, competitive advantage |
| **80/20** | Vital few / Trivial many | Prioritization |

**The Art of Recursive Decomposition:**
- **Level 1:** Choose the most discriminating dimension (the one that creates the most differentiated buckets)
- **Level 2:** Each bucket gets re-split using the dimension best suited to it (different buckets can use different dimensions)
- **Stopping Criterion:** Leaf nodes can be directly answered or acted upon — typically 2-3 levels is sufficient
- **Golden Rule:** Better to sacrifice CE than lose ME — overlap is harder to untangle than gaps

**Worked Example — "Why did Q3 revenue decline?":**
```
Revenue decline (-15%)
├── Customer count declined (-8%)
│   ├── New customer acquisition dropped (-20%)
│   │   ├── Marketing reach declined (ad budget cut by 30%)
│   │   └── Conversion rate dropped (landing page redesign caused CVR -15%)
│   └── Existing customer churn increased (churn +5pp)
│       ├── Product satisfaction declined (NPS -12)
│       └── Competitive poaching (three accounts moved to Competitor X)
└── Average revenue per customer declined (-7%)
    ├── Product mix shift (share of high-ARPU products fell)
    └── Discount depth increased (reps discounting aggressively to retain accounts)
```

**Common Mistakes:**
- Overlapping categories ("online customers vs. young customers" — not ME)
- Missing a bucket (only splitting "do vs. don't" while omitting "defer" or "outsource")
- Decomposing too deep, causing analysis paralysis (2-3 levels is usually enough)
- Forcing meaningless categories for MECE's sake ("Other" accounting for 60% = wrong dimension)
- Mixing multiple dimensions at the same level ("enterprise clients / online clients / international clients" — three different dimensions)

---

## Issue Tree

**What:** Recursively decompose a core question into sub-questions, each level MECE, until leaf nodes are directly answerable or actionable. The core problem-solving tool at McKinsey, BCG, and similar firms.

**When:** Facing a complex, ambiguous business problem that needs structured root-cause analysis or solution design.

**When NOT to use:** When the problem is already clear and just needs execution (no decomposition needed); when you need creative divergence first (brainstorm, then use an Issue Tree to converge).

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
Why did profit decline?
├── Revenue declined?
│   ├── Customer count dropped? (→ check CRM data)
│   ├── Average deal size fell? (→ check billing data)
│   └── Purchase frequency decreased? (→ check repeat rate)
└── Costs increased?
    ├── Fixed costs rose? (→ check rent/headcount)
    ├── Variable costs rose? (→ check COGS/logistics)
    └── One-time expenses? (→ check extraordinary items)
```

### Solution Tree (How Tree)
- Used to find solutions
- Each level asks "How?"
- Leaf nodes = executable actions

**Example:**
```
How to increase Salesforce platform revenue in Q1?
├── Acquire new customers
│   ├── Expand pipeline (more leads)
│   ├── Improve close rate (optimize sales process)
│   └── Enter new verticals (beyond current core segments)
├── Increase average deal size
│   ├── Upsell to higher tier
│   ├── Cross-sell additional modules
│   └── Attach professional services
└── Reduce churn
    ├── Improve adoption (drive product usage)
    └── Increase switching costs (deeper integrations)
```

**Building an Issue Tree — Four Steps:**
1. **Define the core question** — One sentence, with clear scope ("Why did North America Q3 revenue decline 15%?" not "Revenue is bad")
2. **Make the first cut** — Use the highest-leverage dimension (typically a quantitative decomposition: revenue x cost, volume x price)
3. **Expand level by level** — MECE decompose each sub-question until you reach leaf nodes
4. **Mark priorities** — Not every branch needs investigation; flag "most likely" and "highest impact" branches first

**Stopping Rule:** Leaf nodes must be directly answerable (data point) or directly actionable (action item). If still ambiguous, decompose further.

**Common Mistakes:**
- First-level cut is not MECE (everything downstream is skewed)
- Treating all branches with equal weight (there should be priorities)
- Mixing Diagnostic and Solution Trees (finish diagnosis before designing solutions)

---

## Hypothesis Tree

**What:** A variation of the Issue Tree. Instead of open-ended exploration, you start with a hypothesis and design a validation path. McKinsey's Hypothesis-Driven Problem Solving approach.

**When:** Time-constrained situations that demand rapid focus. More directional than a standard Issue Tree. Typical scenario: a 48-hour due diligence sprint.

**When NOT to use:** When you have zero intuition about the problem (start with an Issue Tree to explore, then convert to a Hypothesis Tree).

**How:**
1. **State a hypothesis:** "I believe X is caused by Y" — specific enough to be falsifiable
2. **Decompose the hypothesis** into verifiable sub-hypotheses
3. Design a **validation method** (data/analysis) for each sub-hypothesis
4. **Attempt to falsify** — look for disconfirming evidence, not confirming evidence
5. Hypothesis holds → advance; hypothesis falsified → revise

**Worked Example:**
```
Hypothesis: Uber Eats Q3 revenue decline was driven by sales process issues, not product issues
├── Sub-hypothesis 1: Pipeline volume did not decline (product attractiveness intact)
│   └── Validate: check CRM leads count YoY
├── Sub-hypothesis 2: Close rate declined (sales process problem)
│   └── Validate: check stage-by-stage conversion rates
├── Sub-hypothesis 3: Sales cycle elongated (decision-making bottleneck)
│   └── Validate: check average days-to-close
└── Counter-hypothesis: If product is the issue → NPS should have declined
    └── Validate: check NPS trend
```

**vs Issue Tree:** An Issue Tree asks "What are all the dimensions of this problem?" (open-ended). A Hypothesis Tree states "I believe the answer is X — let me prove or disprove it." (focused).

**Key Insight:** A good hypothesis = directional + falsifiable + immediately actionable if correct. "The market is bad" is not a good hypothesis (too vague, unfalsifiable). "Close rate dropped from 25% to 15% because we lack an ROI calculator" is a good hypothesis.

---

## Scenario Planning

**What:** Not about predicting the future, but constructing multiple plausible future scenarios and designing response strategies for each. Pioneered by Shell in the 1970s, famously enabling them to anticipate the oil crisis.

**When:** High-uncertainty environments, long-range strategic planning, situations requiring preparation for multiple outcomes.

**When NOT to use:** Short-term execution problems (use an Issue Tree); known, linear problems.

**How — Six Steps:**
1. **Define the core question:** "How will the enterprise AI market evolve over the next 3-5 years?"
2. **Identify key driving forces:** List all factors influencing the outcome
3. **Select the two most uncertain x most impactful axes:** Build a 2x2 matrix
4. **Construct four scenarios:** One narrative per quadrant (each with a name and a story)
5. **Assess each scenario's impact:** What does it mean for our business?
6. **Design a Robust Strategy:** Strategies viable across all scenarios + contingency plans per scenario

**Worked Example — Spotify's Next 3 Years:**
```
        Regulation Strict ↑
    ┌────────┬────────┐
    │ Scen C │ Scen A │
    │"Compli-│"Audio  │
    │ ance   │ Regu-  │
    │ Fatigue│ lation │
    │        │ Boom"  │
AI Adoption Low ←──┼──→ AI Adoption High
    │        │        │
    │ Scen D │ Scen B │
    │"Ice    │"Wild   │
    │ Age"   │ West"  │
    └────────┴────────┘
        Regulation Loose ↓

Scenario A (most favorable): High AI adoption + strict regulation → compliance tools are essential, market booms
Scenario B: High AI adoption + loose regulation → AI everywhere but no one feels compelled to govern it
Scenario C: Low AI adoption + strict regulation → compliance demand exists but market is small
Scenario D (least favorable): Low AI adoption + loose regulation → no market
```

**Robust Strategy Design:**
- **Do in all scenarios:** Build brand recognition, accumulate customer case studies
- **Scenario A accelerator:** Rapidly scale the sales team
- **Scenario B pivot:** Shift value proposition from "compliance" to "efficiency"
- **Scenario D stop-loss:** If still in Scenario D by year N → consider strategic pivot

**Common Mistakes:**
- Only constructing the scenario you hope for (Wishful Thinking)
- Too many scenarios (4 is the sweet spot; 2 is too few, 6 is too many)
- Not designing concrete strategies for each scenario (just drawing the matrix and stopping)
- Treating scenarios as predictions (the value of Scenario Planning is preparation, not prediction)

---

## Assumption Mapping

**What:** Surface all the assumptions behind a business plan, map them on "certainty" and "impact," and prioritize validation of assumptions that are high-impact and low-certainty.

**When:** New product launch, new market entry, any major decision. The prerequisite step to Lean Startup's "Build-Measure-Learn" loop.

**When NOT to use:** Pure execution tasks; mature businesses where assumptions are already well-validated.

**Structure — 2x2 Matrix:**
```
        Impact High
    ┌──────────┬──────────┐
    │ ⚠️ Validate│ ✅ Monitor │
    │ First    │ Regularly │
    │          │          │
Certainty Low ←────┼────→ Certainty High
    │          │          │
    │ 🔍 Validate│ ✓ Ignore  │
    │ If Time   │          │
    │ Permits   │          │
    └──────────┴──────────┘
        Impact Low
```

**How:**
1. **List all assumptions:** "Customers will pay $X," "Market size is Y," "Tech can be built in Z months"
2. **Plot on the matrix:** Rate each assumption on certainty and impact
3. **Validate top-left first:** High impact x low certainty = most dangerous assumptions
4. **Design minimum viable experiments:** Validate the most critical assumptions with the fewest resources

**Worked Example — Launching a new B2B analytics product:**

| Assumption | Certainty | Impact | Priority |
|------|--------|--------|--------|
| Mid-market companies need self-serve analytics | High | High | ✅ Validated |
| Willing to pay $500+/seat/month | Medium | High | ⚠️ Must validate |
| VP of Data is the buyer | Medium | High | ⚠️ Must validate |
| MVP can ship in 3 months | High | Medium | ✅ Prior evidence |
| Demand exists outside financial services | Low | Medium | 🔍 Exploring |

**vs Pre-Mortem:** Assumption Mapping asks "Which assumptions might be wrong?" Pre-Mortem asks "Imagine we've already failed — why?" They complement each other: use Assumption Mapping to surface the assumptions, then Pre-Mortem to envision failure scenarios.

---

## Pre-Mortem

**What:** Proposed by Gary Klein. Assume the project has already failed, then reason backward to identify what caused the failure. Compared to asking "What could go wrong?", a Pre-Mortem bypasses cognitive biases — particularly Overconfidence Bias and Planning Fallacy — by presupposing failure.

**When:** Before major decisions, at project kickoff, during Strategy Reviews.

**How — Five Steps:**
1. **Set the scene:** "It is 6 months from now. This project has completely failed."
2. **Silent writing:** Each person independently writes down "what caused the failure" (3-5 minutes)
3. **Round-robin sharing:** Each person reads one reason aloud — no discussion, only recording
4. **Categorize:** Group all failure reasons (internal/external, controllable/uncontrollable)
5. **Design countermeasures:** Create concrete mitigations for the highest-risk items

**Why it works:** Conventional risk assessment is susceptible to groupthink (everyone defaults to optimism). A Pre-Mortem flips the stance: "Your job is to explain why we failed" — giving psychological safety to voice concerns.

**Worked Example — Launching a new product vertical beyond core enterprise segment:**
```
Pre-Mortem results (assuming failure):
1. The new segment doesn't perceive a need for our product (demand assumption was wrong)
   → Mitigation: Conduct 10 discovery interviews before committing resources
2. Features built for enterprise don't translate to the new vertical
   → Mitigation: Build a universal MVP before vertical-specific features
3. Sales team doesn't speak the new industry's language
   → Mitigation: Hire one AE with domain experience
4. A competitor already has a foothold
   → Mitigation: Choose a defensible niche first (e.g., a specific sub-segment)
5. Internal resources get consumed by existing enterprise accounts
   → Mitigation: Set dedicated headcount allocation
```

**vs Assumption Mapping:** Assumption Mapping is structured (list assumptions → assess → rank). Pre-Mortem is divergent (imagine failure → free-associate). Recommended sequence: Pre-Mortem first to diverge, then Assumption Mapping to converge.

---

## 5 Whys

**What:** Ask "Why?" five consecutive times, drilling progressively deeper until you reach the root cause. Originated from the Toyota Production System (TPS), introduced by Taiichi Ohno.

**When:** The problem appears straightforward on the surface, but you suspect a deeper underlying cause. Best for linear deep-dives into single issues.

**When NOT to use:** When the problem has multiple parallel causes (use Fishbone); when you need a systematic full scan (use Issue Tree).

**Example:**
```
Problem: Customer complaints increasing
Why 1: Response times have increased → Why?
Why 2: Support team is understaffed → Why?
Why 3: Two people resigned → Why?
Why 4: Team morale was low → Why?
Why 5: No career development path ← Root cause (actionable)
```

**Advanced 5 Whys — Branching Method:**
Sometimes one "Why" has multiple answers — branch and trace each:
```
Why 2: Support team is understaffed
├── Why 3a: Two people resigned → Why 4a: Low morale → Why 5a: No career path
└── Why 3b: No backfills were hired → Why 4b: HR froze hiring → Why 5b: Company-wide cost cuts
```
→ There may be two root causes: career development framework + budget policy

**Stopping Rule:**
- The answer is actionable (e.g., "Design a career path" — that's executable)
- The answer reaches a level beyond your control (e.g., "Global recession" — stop one level up)
- It's not always exactly 5 — might reach root cause at 3, might need 7

**Common Mistakes:**
- Stopping at the 1st or 2nd level, assuming you've found the root cause
- Only following one path at each level (root causes can branch)
- Answers too vague ("poor management" is not a useful root cause → which aspect of management?)
- Turning it into a blame tool instead of an analysis tool ("Because John messed up" → "Why did the system allow that error?")

---

## First Principles Thinking

**What:** Decompose a problem down to its most basic, proven facts and axioms, then reason upward from there — rather than relying on analogy or convention. Originated with Aristotle; popularized in modern business by Elon Musk.

**When:** Existing approaches are taken for granted by everyone, but you suspect there is a fundamentally better way. Best suited for disruptive innovation.

**When NOT to use:** When the problem doesn't require innovation (established best practices are adequate); when time is tight and the current solution is good enough.

**Three Steps:**
1. **Identify assumptions:** "Everyone does it this way, therefore..." → list every assumption taken for granted
2. **Reduce to basic facts:** What are the physical, economic, or logical facts we know to be true?
3. **Rebuild from facts:** Starting from zero, given these facts, what is the optimal approach?

**Worked Example — Tesla Battery:**
```
Conventional assumption: Batteries are expensive ($600/kWh) → EVs must be expensive
First Principles:
  Fact 1: Raw materials (cobalt, nickel, lithium, carbon) cost only ~1/3 of retail battery price
  Fact 2: Processing and assembly technology is well understood
  Fact 3: Economies of scale can reduce processing costs
Rebuild: Build a Gigafactory → vertical integration → drive costs below $100/kWh
```

**Worked Example — Rethinking enterprise compliance software:**
```
Conventional assumption: AI governance = large GRC platform (ServiceNow, OneTrust, etc.)
First Principles:
  Fact 1: Enterprises need to know what employees are doing with AI (visibility)
  Fact 2: GenAI's core I/O is text (not traditional access logs)
  Fact 3: LLM providers already expose audit logs via API
Rebuild: No need to rebuild an entire GRC stack → focus on GenAI conversation visibility → lightweight agent
```

**vs 5 Whys:** 5 Whys drills downward to find "why something broke" (problem-oriented). First Principles asks "If we started from scratch, what's the best way?" (innovation-oriented).

**vs Analogical Reasoning:** Analogy is "Uber for X" — fast but error-prone. First Principles reasons from facts — slower but more likely correct. In practice, combine both: use analogy to generate a hypothesis, then First Principles to validate it.

---

## Root Cause Analysis / Fishbone Diagram (Ishikawa Diagram)

**What:** Developed by Kaoru Ishikawa in the 1960s. A visual tool that categorizes potential causes of a problem into major branches (typically 6M), with each branch further subdivided. Also called the Cause-and-Effect Diagram.

**When:** The problem's causes may come from multiple domains, requiring a systematic scan. This is a "breadth-first" analysis.

**When NOT to use:** When the cause is already clear (just fix it); when you need to deeply trace a single causal chain (use 5 Whys).

**Structure:**
```
                    ┌── Man (People)
                    ├── Machine (Systems/Tools)
Problem ←──────────┤── Method (Process)
                    ├── Material (Data/Inputs)
                    ├── Measurement (Metrics/KPIs)
                    └── Mother Nature (Environment/External)
```

**The 6M categories can be adapted to your context:**

| Industry/Context | Branch Categories |
|----------|---------|
| Manufacturing | Man, Machine, Method, Material, Measurement, Mother Nature |
| Services | People, Process, Technology, Policy, Place |
| Software | Code, Config, Infra, Data, User, External |
| Sales | People, Process, Product, Pricing, Promotion, Competition |
| AI Projects | Model, Data, Infra, Prompt, User, Integration |

**Worked Example — Failed product demo with a prospect:**
```
                 ┌── People: Presenter unfamiliar with the client's industry
                 ├── Process: Demo flow was not customized to the prospect
Demo failed ←──┤── Product: Key feature was buggy in the demo environment
                 ├── Data: Demo dataset didn't resemble real-world data
                 ├── Pricing: Price was disclosed too early, causing sticker shock
                 └── External: Internal champion at the prospect lost political support
```

**How to Use:**
1. Draw the fishbone structure
2. Team brainstorms potential causes under each branch
3. For each potential cause, ask "Why?" to extend into smaller bones
4. **Vote/assess:** Which causes are most likely? Which have the highest impact?
5. Design validation and countermeasures for the top-priority causes

**vs 5 Whys:** Fishbone is "breadth-first" (all possible causes), 5 Whys is "depth-first" (following one chain down). Best used in combination: Fishbone first to scan the landscape, then 5 Whys to deep-dive the most suspicious branches.

---

## Pareto Analysis (80/20 Rule)

**What:** Vilfredo Pareto observed that 80% of outcomes come from 20% of causes. As a decomposition tool, Pareto helps you prioritize after breaking down a problem.

**When:** The problem has already been decomposed via Issue Tree or Fishbone and you need to decide what to tackle first. Essential when resources are limited.

**How:**
1. List all causes/items
2. Quantify each item's impact (frequency, dollar amount, time, etc.)
3. Sort from largest to smallest
4. Calculate cumulative percentage
5. Find the 80% threshold — those items are your vital few

**Worked Example — Customer churn reasons:**

| Reason | Churned Accounts | Share | Cumulative |
|------|-----------|------|------|
| Price too high | 45 | 36% | 36% |
| Feature gaps | 30 | 24% | 60% |
| Poor support experience | 20 | 16% | 76% |
| Slow onboarding | 10 | 8% | 84% |
| Acquired by another company | 8 | 6.4% | 90.4% |
| Other | 12 | 9.6% | 100% |

→ The top three reasons (36%+24%+16%=76%) account for the vast majority of churn.

**When 80/20 Doesn't Hold:**
- Problems with highly uniform distributions (each cause has roughly equal share)
- Scenarios with strong long-tail effects (every small cause matters)
- In these cases, switch to a Decision Matrix (see `references/03-prioritization.md`)

---

## Framework Combination Patterns

Problem decomposition rarely uses just one tool. Common combinations:

| Combination | Purpose | Steps |
|------|------|------|
| **Fishbone → 5 Whys** | Breadth first, then depth | Fishbone to surface all possible causes → 5 Whys to deep-dive the most suspicious ones |
| **MECE → Issue Tree → Pareto** | Structured prioritization | MECE to decompose → Issue Tree to expand → Pareto to focus |
| **Pre-Mortem → Assumption Mapping** | Risk management | Pre-Mortem to diverge on risks → Assumption Mapping to structure and rank |
| **First Principles → Hypothesis Tree** | Innovation validation | First Principles to rebuild → Hypothesis Tree to design validation |
| **Scenario Planning → Issue Tree** | Strategic planning | Construct scenarios → Use Issue Tree to analyze impact and strategy per scenario |
| **Issue Tree → Hypothesis Tree** | Exploration to focus | Issue Tree to survey → Lock direction, then switch to Hypothesis Tree for rapid validation |
