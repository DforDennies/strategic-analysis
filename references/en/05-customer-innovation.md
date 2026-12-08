# Customer & Innovation Frameworks

---

## Jobs to Be Done (JTBD)

**What:** Clayton Christensen's theory — customers don't "buy products"; they "hire products to get a job done." Understanding the job is the key to understanding why customers buy.

**When:** New product definition, repositioning existing products, recognizing that competition doesn't come from the same category.

**Core Concept:**
- **Job = the progress a customer wants to make in a specific circumstance**
- Jobs have three dimensions: Functional, Emotional, Social
- Competitors aren't same-category products — they're anything that can get the same job done

**Classic Example — Milkshake:**
- McDonald's wanted to sell more milkshakes → traditional approach: bigger cups, more flavors
- JTBD discovery: morning commuters "hire" milkshakes to solve "boring drive + need to last until lunch"
- Real competitors: bananas, bagels, donuts
- Solution: make it thicker (lasts longer), add fruit chunks (adds interest)

**How:**
1. Observe customer behavior — don't just ask what they want
2. Find the job: "In what situation do you need to accomplish what?"
3. Understand hiring/firing: Why "hire" your product? Why "fire" the previous solution?
4. Design around the job, not around a persona

**Three Types of Jobs:**

| Type | Definition | Example (AI Adoption) |
|------|-----------|----------------------|
| **Functional** | Complete a specific task | "I need to finish this research report in 2 hours" |
| **Emotional** | Internal feeling | "I want to feel like I'm keeping up with the times" |
| **Social** | How others perceive you | "I want my manager to see that I'm learning new skills" |

**Forces of Progress:**
```
         Push                          Pull
   Dissatisfaction with            Attraction to
   the current solution            the new solution
   "The current process            "AI could save me
    is way too slow"                50% of my time"
         |                              |
         v          =========          v
        ======= → Switch Decision ← =======
         ^          =========          ^
         |                              |
   Anxiety                         Habit
   Uncertainty about               Attachment to
   the new solution                current ways
   "What if the AI                 "I've used Excel
    makes mistakes?"                for 10 years"
```

- Switching happens when: Push + Pull > Anxiety + Habit
- To drive adoption: increase Push/Pull, reduce Anxiety/Habit
- **Many companies only work on Pull (how great the new solution is) while ignoring Anxiety reduction (trials, guarantees, success stories)**

**Job Statement Formula:**
```
When [situation], I want to [motivation], so I can [expected outcome].
When I'm preparing a quarterly report, I want to quickly find key data points, so I can deliver an insightful report before the deadline.
```

**Common Mistakes:**
- Writing jobs too abstractly ("want a better life" is not a job)
- Focusing only on functional jobs, ignoring emotional and social
- Taking customer quotes at face value as the job (dig deeper for the underlying need)
- Ignoring the Forces of Progress — a great product isn't enough; you must address anxiety and habit
- Job lacks situational context (the same person has different jobs in different circumstances)

---

## Outcome-Driven Innovation (ODI)

**What:** Tony Ulwick (Strategyn, HBR 2002) operationalized JTBD into a quantifiable method. Uses customer-defined desired outcomes to measure innovation opportunity.

**When:** Need a data-driven way to find innovation opportunities; the quantitative version of JTBD.

**How:**
1. Define the job-to-be-done
2. Collect desired outcomes (customer-defined success criteria, 100-150 of them)
3. Survey each outcome's importance and satisfaction
4. Calculate opportunity score: `Importance + max(Importance - Satisfaction, 0)`
5. High score = important but unmet = biggest opportunity

**vs JTBD:** JTBD is the theoretical framework; ODI is the execution method. JTBD tells you "look for the job"; ODI tells you "how to quantitatively find underserved outcomes."

---

## Design Thinking (Double Diamond)

**What:** A human-centered innovation methodology. The most common structure is the UK Design Council's Double Diamond model.

**When:** Solving ambiguous problems, user experience design, innovation projects.

**Four Phases (Double Diamond):**

```
   Discover          Define          Develop          Deliver
  (Diverge)         (Converge)      (Diverge)        (Converge)
   <>                 <>               <>                <>
  / \               / \             / \              / \
 /   \             /   \           /   \            /   \
/     \           /     \         /     \          /     \
       \_________/       \       /       \________/
       
       Diamond 1:               Diamond 2:
       Find the right           Find the right
       problem                  solution
```

| Phase | Activity | Tools |
|-------|----------|-------|
| **Discover** | Understand users and context | Interviews, observation, empathy maps |
| **Define** | Converge into a clear problem statement | How Might We, Problem Statement |
| **Develop** | Generate a wide range of solutions | Brainstorming, prototyping |
| **Deliver** | Test and iterate | Prototype testing, MVP |

**Each Phase Detailed:**

**1. Discover (Diverge):**
- Goal: Empathy — understand the user's world
- Methods: User interviews (open-ended), field observation (shadowing), diary studies, stakeholder mapping
- Outputs: Raw insights, user stories, Empathy Map
- Mindset: Suspension of judgment — absorb, don't evaluate

**2. Define (Converge):**
- Goal: Distill messy findings into a clear problem statement
- Methods: Affinity Diagram (cluster by themes), Insight Statement, How Might We (HMW) questions
- Outputs: Problem Statement / Design Brief
- HMW format: "How might we... [verb] + [user need] + [situational constraint]?"
- Example: "How might we help investment analysts produce deeper research without increasing their hours?"

**3. Develop (Diverge):**
- Goal: Generate many solutions
- Methods: Brainstorming (quantity over quality), Crazy 8s (8 ideas in 8 minutes), SCAMPER, Concept Sketch
- Outputs: Multiple concept solutions, low-fi prototypes
- Rules: Defer judgment, build on others' ideas, encourage wild ideas, go for quantity

**4. Deliver (Converge):**
- Goal: Test, iterate, ship
- Methods: Prototype Testing (paper/clickable/functional), Usability Testing, A/B Test, Pilot
- Outputs: Validated solutions, learning documents
- Key principle: Fail fast, fail cheap — failing at the prototype stage costs far less than failing after launch

**vs Lean Startup:** Design Thinking focuses on "finding the right problem + designing the solution" (desirability). Lean Startup focuses on "validating the market + scaling" (viability). Ideal flow: Design Thinking → Lean Startup.

**Common Mistakes:**
- Skipping Discover/Define and jumping straight to solutions (not finding the right problem) — the most common and most fatal error
- Running through it only once (Design Thinking is iterative)
- Treating it as a linear process (it's actually back-and-forth)
- Converging too early in Develop (generating only 2-3 options before choosing)
- Skipping prototype testing (shipping what "feels right" internally)

---

## Lean Startup

**What:** Eric Ries's methodology. Core loop: Build-Measure-Learn. Use a Minimum Viable Product (MVP) to rapidly validate hypotheses.

**When:** New product development, high-uncertainty environments, need to validate the market quickly.

**Core Loop:**
```
       Ideas
      /      \
Learn         Build
      \      /
       Data <- Measure <- Product (MVP)
```

**Key Concepts:**

| Concept | Meaning |
|---------|---------|
| **MVP** | Minimum Viable Product — the smallest version that can test the core hypothesis |
| **Pivot** | Strategic direction change — keep what you've learned, change direction |
| **Validated Learning** | Learning confirmed through experiments, not assumptions |
| **Innovation Accounting** | Methods for quantifying learning progress |

**Common Mistakes:**
- MVP is too big (not "minimum" enough)
- Treating Build-Measure-Learn as a waterfall (it's a cycle, not a sequence)
- Pivoting too early or too late (no clear validation criteria set)
- Building without measuring (no data means no learning)

---

## Customer Journey Map

**What:** Visualize the complete customer experience from awareness to purchase to usage to advocacy, mapping touchpoints, emotions, and pain points at each stage.

**When:** Improving customer experience, finding churn points, aligning cross-functional teams around the customer's perspective.

**Structure:**

| Element | Content |
|---------|---------|
| **Stages** | Awareness → Consideration → Purchase → Onboarding → Usage → Advocacy |
| **Touchpoints** | Channels where the customer interacts with you at each stage |
| **Actions** | What the customer is doing |
| **Emotions** | Happy / anxious / confused / satisfied |
| **Pain Points** | Where the friction is |
| **Opportunities** | Where improvement is possible |

**Common Mistakes:**
- Drawing from the company's perspective (should be from the customer's)
- Only mapping the ideal path (real journeys have many branches and backtracks)
- Creating the map but producing no action items

---

## Empathy Map

**What:** A four-quadrant tool for rapid user understanding. More focused on user thinking and feeling than a persona.

**Structure:**
```
         Think & Feel
        (Thoughts/Feelings)
            |
  Hear -----+------ See
(What they  |   (What they
 hear)      |    see)
            |
         Say & Do
        (Words/Actions)
  -------------------------
   Pains          Gains
  (Frustrations)  (Desires)
```

**When:** Design Thinking's Discover phase, rapid synthesis after user interviews, aligning team understanding of users.

**Common Mistakes:**
- Filling in guesses rather than observations
- Say and Think are the same (they usually aren't — what people say out loud differs from what they actually think)

---

## Value Proposition Canvas

**What:** Designed by Alexander Osterwalder (author of the Business Model Canvas), this tool precisely maps the customer side to the product side. It's a zoom-in on the "Value Proposition" and "Customer Segments" blocks of the Business Model Canvas.

**When:** Designing new products, validating product-market fit, repositioning existing products.

**Structure:**
```
+-------------------------------------------------------+
|  Customer Profile          |  Value Map                |
|                            |                           |
|  +---------+               |  +-----------+            |
|  |  Jobs   |  What the     |  | Products  |  Your      |
|  |         |  customer     |  | & Services|  offerings |
|  +----+----+  needs to do  |  +-----+-----+            |
|       |                    |        |                   |
|  +----v----+  +--------+   |  +-----v-----+ +--------+ |
|  |  Pains  |  | Gains  |   |  |   Pain    | |  Gain  | |
|  |         |  |        |   |  | Relievers | |Creators| |
|  +---------+  +--------+   |  +-----------+ +--------+ |
+-------------------------------------------------------+
```

**How:**
1. Fill the customer side first (Jobs → Pains → Gains) — always start from the customer's perspective
2. Then fill the product side (Products → Pain Relievers → Gain Creators)
3. Check Fit: Does every Pain have a corresponding Pain Reliever? Does every important Gain have a Gain Creator?
4. Prioritize the customer's most important Jobs and most acute Pains

**Three Levels of Fit:**
- **Problem-Solution Fit:** Evidence that the customer's jobs/pains/gains exist
- **Product-Market Fit:** Evidence that your value proposition attracts customers and they're willing to pay
- **Business Model Fit:** Evidence that you can be profitable and scale

**Common Mistakes:**
- Starting from the product side (always start from the customer side)
- Listing features as Pain Relievers (must connect to specific customer pains)
- Trying to solve all Pains (focus on the most important ones)

---

## Business Model Canvas

**What:** Osterwalder & Pigneur (2010) — describe an entire business model using 9 building blocks. The most widely used business model design tool.

**When:** New venture planning, business model innovation, rapid team alignment on the business model.

**9 Building Blocks:**
```
+----------+----------+----------+----------+----------+
| Key      | Key      | Value    | Customer | Customer |
| Partners |Activities|Proposit. |Relations | Segments |
|          |----------+          |----------|          |
|          | Key      |          | Channels |          |
|          |Resources |          |          |          |
|----------+----------+----------+----------+----------|
|   Cost Structure    |       Revenue Streams          |
+---------------------+--------------------------------+
```

**Core question for each block:**
1. **Customer Segments:** Who are you creating value for?
2. **Value Propositions:** What problem do you solve / what need do you satisfy?
3. **Channels:** How do you reach customers?
4. **Customer Relationships:** What type of relationship? (Self-service / community / dedicated / automated)
5. **Revenue Streams:** What value do customers pay for? How do they pay?
6. **Key Resources:** What critical resources do you need? (People / IP / equipment / capital)
7. **Key Activities:** What critical activities must you perform?
8. **Key Partnerships:** What external partners do you need?
9. **Cost Structure:** Largest cost items? Fixed vs variable?

**Common Mistakes:**
- Treating the Canvas as a fill-in-the-blank exercise (every block requires strategic thinking)
- Vague Value Proposition ("provide the best service" → must be specific to job/pain/gain)
- Ignoring interdependencies across the 9 blocks (changing one block may require changes to others)

---

## Buyer Utility Map

**What:** A companion tool from Blue Ocean Strategy. Uses a matrix of 6 usage stages x 6 utility levers to find untapped value spaces.

**When:** After a Blue Ocean analysis, to find specific innovation opportunity points.

**Structure (6x6 Matrix):**

| | Purchase | Delivery | Use | Supplements | Maintenance | Disposal |
|---|---|---|---|---|---|---|
| **Productivity** | | | | | | |
| **Simplicity** | | | | | | |
| **Convenience** | | | | | | |
| **Risk** | | | | | | |
| **Fun / Image** | | | | | | |
| **Environmental** | | | | | | |

**How:**
1. Mark where you and competitors currently focus in the matrix
2. Find blank cells = untapped utility spaces
3. Design innovations to fill the most valuable blanks

---

## Sprint (Google Ventures Design Sprint)

**What:** Jake Knapp's 5-day design sprint method, developed at Google Ventures. Go from problem to tested prototype in one week.

**When:** Before major product decisions, high-risk high-uncertainty projects, when rapid validation is needed.

**Five Days:**

| Day | Name | Activity |
|-----|------|----------|
| **Mon** | Map | Define the goal, map the user journey, choose the sprint focus |
| **Tue** | Sketch | Each person independently sketches solutions (Crazy 8s → Solution Sketch) |
| **Wed** | Decide | Team votes on the best solution; create Storyboard |
| **Thu** | Prototype | Build a realistic prototype in one day (Figma/Keynote/whatever works) |
| **Fri** | Test | 1-on-1 testing with 5 users; observe, record, identify patterns |

**Why 5 days:** Long enough to produce something meaningful; short enough to prevent over-investment (low sunk cost).

**Common Mistakes:**
- Team too large (4-7 people is ideal, including one Decider)
- Prototype too polished (it only needs to "look real," not actually work)
- Too few or too many testers (5 is enough, per Jakob Nielsen's research)

---

## Continuous Discovery Habits

**What:** Teresa Torres (2021) — a product discovery methodology. Core concept: talk to customers every week and structure findings into an Opportunity Solution Tree.

**When:** Product teams need to continuously find the right things to build — not just one-time discovery.

**Opportunity Solution Tree:**
```
         Desired Outcome
                |
     +----------+----------+
     v          v          v
Opportunity  Opportunity  Opportunity
     |          |
   +-+-+     +--+--+
   v   v     v     v
 Sol  Sol   Sol   Sol  (Solutions)
   |   |     |     |
   v   v     v     v
 Exp  Exp   Exp   Exp  (Experiments)
```

**Core Habits:**
1. **At least one customer interview per week** (continuous input, not one-time research)
2. **Frame problems as Opportunities, not Solutions** (find the opportunity before designing a fix)
3. **Compare multiple solutions** (don't just build the first idea)
4. **Run small experiments to test assumptions** (assumption testing before building)

**Common Mistakes:**
- Taking what customers say at face value as requirements (dig for the underlying opportunity)
- Setting Outcomes too vaguely ("improve user experience" → change to "reduce time from first use to first success")

---

## Problem-Solution Fit vs Product-Market Fit

**What:** Two different validation milestones at different stages. Many teams confuse them.

**Problem-Solution Fit:**
- **Validates:** The problem exists + your solution could theoretically solve it
- **Evidence:** User interviews confirm the pain point; prototype testing gets positive feedback
- **Stage:** Discovery / Pre-MVP
- **Not yet validated:** Whether people will pay; whether it can scale

**Product-Market Fit:**
- **Validates:** Enough people in the market are willing to pay for your product
- **Sean Ellis Test:** Ask users "If you could no longer use this product tomorrow, how would you feel?" → Over 40% answer "Very disappointed" = PMF
- **Other indicators:** Organic growth, high retention (retention curve flattens), WTP exists
- **Stage:** Post-MVP / Growth

**Common Misjudgments:**
- People saying it's useful does not equal PMF (saying nice things and paying money are different)
- Paid user growth does not equal PMF (might be driven by marketing subsidies, not real demand)
- One large customer buying does not equal PMF (might be a custom deal, not generalizable demand)

---

## Persona Development

**What:** Fictional but research-based character descriptions representing the typical traits of a target user group.

**Data-Driven vs Assumption-Based:**

| | Data-Driven Persona | Assumption-Based (Proto-Persona) |
|---|---|---|
| **Foundation** | User research, interviews, data analysis | Team assumptions and experience |
| **Cost** | High (requires research time) | Low (one workshop can produce them) |
| **Best for** | Products with existing users | New products, rapid team alignment |
| **Risk** | Research bias | Disconnect from reality |

**Persona Template:**
```
Name & Photo (makes the team remember)
Background: Age, role, work environment
Goals: What are they trying to achieve?
Pain Points: What difficulties do they face?
Behaviors: How do they work? Preferred channels?
Quote: One representative statement
Scenario: What does a typical day look like?
```

**vs JTBD:** Persona describes "who" (demographics + psychographics); JTBD describes "why" (the job to be done). Best used in combination: Persona + JTBD = who, in what situation, is trying to get what job done.

**Common Mistakes:**
- Too many personas (3-5 is enough; each additional one dilutes focus)
- Only demographics, no behaviors (age doesn't matter — behavior does)
- Creating them and never looking at them again (integrate into daily decisions: "Would Persona A use this feature?")
