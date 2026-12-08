# Customer & Innovation Frameworks

---

## Jobs to Be Done (JTBD)

**What:** Clayton Christensen's theory — customers don't "buy products," they "hire products to get a job done." Understanding the job is the key to understanding why customers buy.

**When:** New product definition, repositioning existing products, understanding that competition doesn't come from the same category.

**Core Concept:**
- **Job = The progress a customer wants to make in a specific circumstance**
- Jobs have three dimensions: Functional, Emotional, Social
- Competitors aren't same-category products — they're anything that can accomplish the same job

**Classic Example — Milkshake:**
- McDonald's wanted to sell more milkshakes → Traditional approach: bigger cups, more flavors
- JTBD discovery: morning commuters "hired" milkshakes to solve "boring drive + need to last until lunch"
- Real competitors: bananas, bagels, donuts
- Solution: make it thicker (lasts longer), add fruit chunks (more interesting)

**How:**
1. Observe customer behavior — don't just ask what they want
2. Find the job: "In what circumstance do you need to accomplish what?"
3. Understand hiring/firing: Why "hire" your product? Why "fire" the previous solution?
4. Design the product around the job, not around personas

**Three Types of Jobs:**

| Type | Definition | Example (AI Adoption) |
|------|-----------|----------------------|
| **Functional** | Complete a specific task | "I need to finish this research report in 2 hours" |
| **Emotional** | Internal feeling | "I want to feel like I'm keeping up with the times" |
| **Social** | How others perceive you | "I want my boss to know I'm learning new things" |

**Forces of Progress:**
```
         Push                          Pull
   Dissatisfaction with            Attraction to new
   current situation               solution
   "Current method is too slow"    "AI can save me 50% time"
         │                           │
         ▼          ═══════          ▼
        ═══════ → Switch  ← ═══════
         ▲       Decision    ▲
         │       ═══════          │
   Anxiety                     Habit
   Uncertainty about            Dependence on
   new solution                 current approach
   "Will AI make mistakes?"    "I've used Excel for 10 years"
```

- Switching occurs when: Push + Pull > Anxiety + Habit
- To drive adoption: increase Push/Pull, reduce Anxiety/Habit
- **Many companies only work on Pull (emphasizing how great the new solution is), neglecting Anxiety reduction (offering trials, guarantees, success stories)**

**Job Statement Formula:**
```
When [situation], I want to [motivation], so I can [expected outcome].
When I'm preparing my quarterly report, I want to quickly find key data, so I can deliver an insightful report before the deadline.
```

**Common Mistakes:**
- Writing jobs too abstractly ("want a better life" is not a job)
- Only seeing functional jobs, ignoring emotional and social
- Taking customer words at face value (dig deeper for the underlying need)
- Ignoring Forces of Progress — a great product isn't enough; address anxiety and habit
- Jobs without situation context (the same person has different jobs in different circumstances)

---

## Outcome-Driven Innovation (ODI)

**What:** Tony Ulwick (Strategyn, HBR 2002) operationalized JTBD into a quantifiable method. Uses customer-defined desired outcomes to measure innovation opportunities.

**When:** Data-driven approach to finding innovation opportunities; the quantified version of JTBD.

**How:**
1. Define the job-to-be-done
2. Collect desired outcomes (customer-defined success criteria, 100-150 of them)
3. Survey each outcome's importance and satisfaction
4. Calculate opportunity score: `Importance + max(Importance - Satisfaction, 0)`
5. High score = important but unmet = biggest opportunity

**vs JTBD:** JTBD is the theoretical framework; ODI is the execution method. JTBD tells you "look for the job"; ODI tells you "how to quantitatively find underserved outcomes."

---

## Design Thinking (Double Diamond)

**What:** A user-centered innovation methodology. The most common structure is the UK Design Council's Double Diamond model.

**When:** Solving ambiguous problems, user experience design, innovation projects.

**Four Phases (Double Diamond):**

```
   Discover          Define          Develop          Deliver
  (Diverge)         (Converge)      (Diverge)        (Converge)
   ◇                 ◇               ◇                ◇
  / \               / \             / \              / \
 /   \             /   \           /   \            /   \
/     \           /     \         /     \          /     \
       \_________/       \       /       \________/
       
       Diamond 1:               Diamond 2:
       Find the right problem    Find the right solution
```

| Phase | Activity | Tools |
|-------|----------|-------|
| **Discover** | Understand users and context | Interviews, observation, empathy maps |
| **Define** | Converge on a clear problem statement | How Might We, Problem Statement |
| **Develop** | Generate many solutions | Brainstorming, prototyping |
| **Deliver** | Test and iterate | Prototype testing, MVP |

**Each Phase Detailed:**

**1. Discover (Diverge):**
- Goal: Empathy — understand the user's world
- Methods: User interviews (open-ended), field observation (shadowing), diary studies, stakeholder mapping
- Output: Raw insights, user stories, Empathy Map
- Mindset: Suspension of judgment — absorb, don't evaluate

**2. Define (Converge):**
- Goal: Distill messy findings into a clear problem statement
- Methods: Affinity Diagram (clustering), Insight Statement, How Might We (HMW)
- Output: Problem Statement / Design Brief
- HMW format: "How might we... [verb] + [user need] + [context constraint]?"
- Example: "How might we help investment analysts produce deeper analyses without increasing work hours?"

**3. Develop (Diverge):**
- Goal: Generate many solutions
- Methods: Brainstorming (quantity over quality), Crazy 8s (8 ideas in 8 minutes), SCAMPER, Concept Sketch
- Output: Multiple concept options, low-fi prototypes
- Rules: Defer judgment, build on others' ideas, encourage wild ideas, go for quantity

**4. Deliver (Converge):**
- Goal: Test, iterate, ship
- Methods: Prototype Testing (paper/clickable/functional), Usability Testing, A/B Test, Pilot
- Output: Validated solution, learning documentation
- Key principle: Fail fast, fail cheap — failing at the prototype stage costs far less than failing after launch

**vs Lean Startup:** Design Thinking focuses on "finding the right problem + designing the solution" (desirability). Lean Startup focuses on "validating the market + scaling" (viability). Ideal flow: Design Thinking → Lean Startup.

**Common Mistakes:**
- Skipping Discover/Define and jumping straight to solutions (not finding the right problem) — most common and most fatal
- Only running through once (Design Thinking is iterative)
- Treating it as a linear process (it's actually back-and-forth)
- Converging too early in Develop (generating only 2-3 options before choosing)
- Not actually doing prototype testing (shipping based on your own opinion)

---

## Lean Startup

**What:** Eric Ries's methodology. Core loop: Build-Measure-Learn. Use a Minimum Viable Product (MVP) to rapidly validate assumptions.

**When:** New product development, high-uncertainty situations, need to validate market quickly.

**Core Loop:**
```
       Ideas
      ↗      ↘
Learn         Build
      ↖      ↙
       Data ← Measure ← Product (MVP)
```

**Key Concepts:**

| Concept | Meaning |
|---------|---------|
| **MVP** | Minimum Viable Product — the smallest version that can validate the core assumption |
| **Pivot** | Strategic direction change — keep what you've learned, change the approach |
| **Validated Learning** | Learning confirmed through experimentation, not assumption |
| **Innovation Accounting** | Methods to quantify learning progress |

**Common Mistakes:**
- MVP is too big (not "minimum")
- Treating Build-Measure-Learn as a waterfall (it's a cycle, not a sequence)
- Pivoting too early or too late (no clear validation criteria set)
- Only Building, never Measuring (no data means no learning)

---

## Customer Journey Map

**What:** Visualizes the complete customer experience from awareness through purchase, usage, and advocacy, marking touchpoints, emotions, and pain points at each stage.

**When:** Improving customer experience, identifying drop-off points, aligning cross-functional teams on the customer perspective.

**Structure:**

| Element | Content |
|---------|---------|
| **Stages** | Awareness → Consideration → Purchase → Onboarding → Usage → Advocacy |
| **Touchpoints** | Channels where the customer interacts with you at each stage |
| **Actions** | What the customer is doing |
| **Emotions** | Happy / anxious / confused / satisfied |
| **Pain Points** | Where the friction is |
| **Opportunities** | Where improvements can be made |

**Common Mistakes:**
- Drawing from the company's perspective (should be from the customer's)
- Only mapping the ideal path (real paths have many branches and backtracking)
- Finishing the map without producing action items

---

## Empathy Map

**What:** A four-quadrant tool for quickly understanding users. More focused on user thinking and feeling than personas.

**Structure:**
```
         Think & Feel
            │
  Hear ─────┼───── See
            │
         Say & Do
  ─────────────────────
   Pains          Gains
```

**When:** Design Thinking's Discover phase, quick synthesis after user interviews, aligning team understanding of users.

**Common Mistakes:**
- Filling in guesses rather than observations
- Say and Think being identical (they usually differ — what people say and what they think are different)

---

## Value Proposition Canvas

**What:** Designed by Alexander Osterwalder (author of Business Model Canvas), this tool precisely maps the customer side to the product side. It's a zoomed-in view of the "Value Proposition" and "Customer Segments" blocks from the Business Model Canvas.

**When:** Designing new products, validating product-market fit, repositioning existing products.

**Structure:**
```
┌───────────────────────────────────────────────────────┐
│  Customer Profile             │  Value Map              │
│                               │                          │
│  ┌─────────┐                  │  ┌──────────┐            │
│  │  Jobs    │  What customers  │  │Products  │  Your      │
│  │         │  need to do      │  │& Services│  offerings │
│  └────┬────┘                  │  └────┬────┘             │
│       │                       │       │                   │
│  ┌────▼────┐  ┌──────────┐   │  ┌────▼──────┐ ┌───────┐ │
│  │  Pains  │  │  Gains   │   │  │Pain       │ │Gain   │ │
│  │         │  │  Expected │   │  │Relievers  │ │Creators│ │
│  │         │  │  benefits │   │  │           │ │       │ │
│  └─────────┘  └──────────┘   │  └───────────┘ └───────┘ │
└───────────────────────────────────────────────────────┘
```

**How:**
1. Fill the customer side first (Jobs → Pains → Gains) — always start from the customer's perspective
2. Then fill the product side (Products → Pain Relievers → Gain Creators)
3. Check Fit: Does every Pain have a corresponding Pain Reliever? Does every important Gain have a Gain Creator?
4. Prioritize the customer's most important Jobs and most painful Pains

**Three Levels of Fit:**
- **Problem-Solution Fit:** Evidence that customer jobs/pains/gains exist
- **Product-Market Fit:** Evidence that your value proposition attracts customers who are willing to pay
- **Business Model Fit:** Evidence that you can be profitable and scale

**Common Mistakes:**
- Starting from the product side (always start from the customer side)
- Listing features as Pain Relievers (must connect to specific customer pain points)
- Trying to solve all Pains (focus on the most important ones)

---

## Business Model Canvas

**What:** Osterwalder & Pigneur (2010), describes an entire business model in 9 building blocks. The most widely used business model design tool.

**When:** New venture planning, business model innovation, quickly aligning teams on business model understanding.

**9 Building Blocks:**
```
┌──────────┬──────────┬──────────┬──────────┬──────────┐
│ Key      │ Key      │ Value    │ Customer │ Customer │
│ Partners │Activities│Proposit. │Relations │ Segments │
│          │          │          │          │          │
│          ├──────────┤          ├──────────┤          │
│          │ Key      │          │ Channels │          │
│          │Resources │          │          │          │
│          │          │          │          │          │
├──────────┴──────────┼──────────┴──────────┴──────────┤
│   Cost Structure    │       Revenue Streams          │
│                     │                                │
└─────────────────────┴────────────────────────────────┘
```

**Core Questions for Each Block:**
1. **Customer Segments:** Who are you creating value for?
2. **Value Propositions:** What problem are you solving / what need are you fulfilling?
3. **Channels:** How do you reach customers?
4. **Customer Relationships:** What type of relationship? (Self-service / community / dedicated / automated)
5. **Revenue Streams:** What value do customers pay for? How do they pay?
6. **Key Resources:** What critical resources are needed? (People / IP / equipment / capital)
7. **Key Activities:** What critical activities must be performed?
8. **Key Partnerships:** What external partners are needed?
9. **Cost Structure:** Largest cost items? Fixed vs. variable?

**Common Mistakes:**
- Treating the Canvas as a fill-in-the-blank exercise (each block requires strategic thinking)
- Value Proposition too vague ("provide the best service" → be specific to job/pain/gain)
- Ignoring the interconnections between all 9 blocks (changing one may require changes in others)

---

## Buyer Utility Map

**What:** A companion tool from Blue Ocean Strategy. Uses a 6 stages × 6 utility levers matrix to find untapped value spaces.

**When:** After Blue Ocean analysis, to find specific innovation opportunity points.

**Structure (6×6 Matrix):**

| | Purchase | Delivery | Use | Supplements | Maintenance | Disposal |
|---|---|---|---|---|---|---|
| **Productivity** | | | | | | |
| **Simplicity** | | | | | | |
| **Convenience** | | | | | | |
| **Risk** | | | | | | |
| **Fun/Image** | | | | | | |
| **Environmental** | | | | | | |

**How:**
1. Mark where you and competitors currently focus in the matrix
2. Find blank cells = untapped utility spaces
3. Design innovative solutions for the most valuable blanks

---

## Sprint (Google Ventures Design Sprint)

**What:** Jake Knapp developed this 5-day design sprint method at Google Ventures. Go from problem to tested prototype in one week.

**When:** Before major product decisions, high-risk/high-uncertainty projects, situations requiring rapid validation.

**Five Days:**

| Day | Name | Activity |
|-----|------|----------|
| **Mon** | Map | Define target, draw user journey, choose sprint focus |
| **Tue** | Sketch | Each person independently sketches solutions (Crazy 8s → Solution Sketch) |
| **Wed** | Decide | Team votes on best solution, draw Storyboard |
| **Thu** | Prototype | Build a realistic prototype in one day (Figma/Keynote/whatever works) |
| **Fri** | Test | 1-on-1 testing with 5 users, observe and record, identify patterns |

**Why 5 days:** Long enough to produce something meaningful, short enough to avoid over-investment (low sunk cost).

**Common Mistakes:**
- Team too large (4-7 people is optimal, including one Decider)
- Prototype too polished (it only needs to "look real," not actually work)
- Too few or too many testers (5 is enough — per Jakob Nielsen's research)

---

## Continuous Discovery Habits

**What:** Teresa Torres (2021) proposed this product discovery methodology. Core concept: talk to customers every week and structure discoveries into an Opportunity Solution Tree.

**When:** Product teams need to continuously find things worth building — not just one-off discovery.

**Opportunity Solution Tree:**
```
         Desired Outcome
                │
     ┌──────────┼──────────┐
     ▼          ▼          ▼
Opportunity  Opportunity  Opportunity
     │          │
   ┌─┴─┐     ┌─┴─┐
   ▼   ▼     ▼   ▼
 Sol  Sol   Sol  Sol (Solutions)
   │   │     │   │
   ▼   ▼     ▼   ▼
 Exp  Exp   Exp  Exp (Experiments)
```

**Core Habits:**
1. **At least one customer interview per week** (continuous input, not one-time research)
2. **Frame problems as Opportunities, not Solutions** (find the opportunity before ideating)
3. **Compare multiple solutions** (don't just build the first idea)
4. **Validate assumptions with small experiments** (assumption testing before building)

**Common Mistakes:**
- Taking what customers say as requirements (dig for the underlying opportunity)
- Outcome too vague ("improve user experience" → change to "reduce time from first use to first success")

---

## Problem-Solution Fit vs Product-Market Fit

**What:** Two different validation milestones at different stages. Many teams confuse them.

**Problem-Solution Fit:**
- **Validates:** The problem exists + your solution can theoretically solve it
- **Evidence:** User interviews confirming pain points, positive prototype test feedback
- **Stage:** Discovery / Pre-MVP
- **Not yet validated:** Whether people will pay, whether it can scale

**Product-Market Fit:**
- **Validates:** Enough people in the market are willing to pay for your product
- **Sean Ellis Test:** Ask users "How would you feel if you could no longer use this product?" → Over 40% say "Very disappointed" = PMF
- **Other indicators:** Organic growth, high retention (retention curve flattens), WTP exists
- **Stage:** Post-MVP / Growth

**Common Misjudgments:**
- People saying it's useful ≠ PMF (saying it's good and paying money are two different things)
- Paying users growing ≠ PMF (might be driven by marketing subsidies, not real demand)
- One large customer buying ≠ PMF (might be customization, not generalizable demand)

---

## Persona Development

**What:** Fictional but data-based character descriptions representing typical characteristics of target user groups.

**Data-Driven vs Assumption-Based:**

| | Data-Driven Persona | Assumption-Based (Proto-Persona) |
|---|---|---|
| **Foundation** | User research, interviews, data analysis | Team assumptions and experience |
| **Cost** | High (requires research time) | Low (one workshop can produce them) |
| **Best for** | Products with existing users | New products, quick team alignment |
| **Risk** | Research bias | Disconnection from reality |

**Persona Template:**
```
Name & Photo (makes the team remember)
Background: Age, role, work environment
Goals: What do they want to achieve?
Pain Points: What difficulties do they face?
Behaviors: How do they work? What channels do they prefer?
Quote: One representative statement
Scenario: What does a typical day look like?
```

**vs JTBD:** Personas describe "who" (demographics + psychographics); JTBD describes "why" (the job to be done). Best used in combination: Persona + JTBD = Who, in what circumstance, needs to accomplish what job.

**Common Mistakes:**
- Too many personas (3-5 is enough; each additional one dilutes focus)
- Only demographics, no behaviors (age doesn't matter — behavior does)
- Creating them and never looking at them again (integrate into daily decisions: "Would Persona A use this feature?")
