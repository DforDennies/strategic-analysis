# Communication & Presentation Frameworks

---

## Pyramid Principle

**What:** Barbara Minto developed this communication structure at McKinsey. Core principle: lead with the conclusion, then expand into supporting arguments. The audience gets the answer first and can then choose whether to hear the details.

**When:** Writing emails, giving presentations, writing proposals — any situation requiring persuasion or reporting.

**Structure:**
```
         Conclusion (Governing Thought)
        /          |          \
   Argument A   Argument B   Argument C    ← MECE
  / | \        / | \        / | \
Evidence     Evidence     Evidence
```

**Rules:**
1. **Top-down:** First sentence is your conclusion or recommendation
2. **Logical grouping:** Supporting arguments are MECE
3. **Downward explanation:** Each layer answers "why?" or "how?" for the layer above
4. **Same-level consistency:** Items at the same level must be the same type (all reasons, all steps, all examples)

**Vertical Logic:**
- Q&A relationship between layers
- Reader sees the conclusion → asks "Why?" → next layer answers
- Reader sees the reason → asks "How?" → next layer answers
- **Test:** Cover the next layer — does this layer make the reader ask a question? Does the next layer answer it?

**Horizontal Logic:**
- Ordering within the same level, two approaches:

| Approach | Logic | Best for |
|----------|-------|----------|
| **Deductive** | Major premise → Minor premise → Conclusion | Persuading, controversial conclusions |
| **Inductive** | Fact A + B + C → Generalized conclusion | Presenting evidence, unsurprising conclusions |

- Same level uses only one approach (no mixing)
- Inductive item ordering: by importance / by time / by structure

**Action Title Rule:**
- McKinsey/BCG slide golden rule: every slide title must be a complete argument sentence, not a topic label
- ❌ "Market Analysis" "Competitive Landscape" "Financial Performance"
- ✅ "Target market will grow 40% in three years, driven by regulatory deregulation"
- **Test:** Read all slide titles only → should tell the complete story (storyline test)

**Example:**
```
Conclusion: We should choose Option A
├── Reason 1: Lowest cost (30% less than B)
├── Reason 2: Lowest risk (similar case studies exist)
└── Reason 3: Shortest timeline (3 months vs 6 months)
```

**Common Mistakes:**
- Starting with background story, making the audience guess your conclusion
- Arguments overlap (not ME) or have gaps (not CE)
- Mixing different types at the same level (reasons mixed with steps)
- Conclusion too vague ("we need to improve" → change to "we should do X to achieve Y")
- Slide titles are topic labels instead of argument sentences (most common consulting slide error)

---

## SCQA (Situation → Complication → Question → Answer)

**What:** The Pyramid Principle's "opening formula." Used to build consensus, create tension, and introduce your core argument in the first 30 seconds.

**When:** Presentation openings, proposal first pages, email first paragraphs. Any situation that needs to "hook" the audience's attention.

**Structure:**

| Element | Function | Tense |
|---------|----------|-------|
| **S — Situation** | Facts/context everyone agrees on | Past or present |
| **C — Complication** | What went wrong / what changed | Present |
| **Q — Question** | So what question do we need to answer? | — |
| **A — Answer** | My recommendation/conclusion (= Pyramid top) | Future |

**Example (AI Training Proposal):**
```
S: Acme Corp has deployed ChatGPT Enterprise for six months; competitors are aggressively pushing AI adoption.
C: But only a handful of employees actually use it. Most don't know how. Competitors are already producing tangible results.
Q: How should our AI training program be designed to close the gap with competitors effectively?
A: A three-wave approach — company-wide awareness → seed user deep training → use-case-driven expansion.
```

**Variants:**

| Variant | Structure | Best for |
|---------|-----------|----------|
| **SCQA** | Classic | Most situations |
| **QSCA** | Question first, then context | Audience already knows the background, wants to get to the point |
| **ASCQ** | Answer first | CEO briefing, very limited time |
| **CSA** | Skip Q (audience naturally asks it) | Internal reports |

**Worked Example (Enterprise SaaS Governance Proposal, Slide 1):**
```
S: Global financial institutions have deployed ChatGPT Enterprise across 10+ business units,
   with 2,000+ monthly active users.
   SEC and EU AI Act now require financial firms to establish AI usage audit mechanisms.
   
C: Yet there is no unified monitoring — who uses it, for what, and whether anyone is in
   violation remains invisible to management.
   Competitors (JPMorgan, Goldman) have already begun deploying AI governance platforms.
   
Q: How can we establish comprehensive AI governance without disrupting user experience?

A: Deploy the Audit platform, completing a three-phase rollout — Visibility → Control →
   Auditability — within three months.
```

**Common Mistakes:**
- S goes on too long (keep background to 2 sentences max)
- C isn't sharp enough (the audience should feel "this is indeed a problem")
- Skipping Q and jumping straight to A (audience hasn't formed the problem awareness yet)
- A is too abstract (must be specific enough to drive a decision)
- S and C mixed together (S is consensus fact; C is the tension-creating turn)

---

## Past / Present / Future Narrative

**What:** Uses a timeline as the first-level MECE split, with structured analysis nested within each time period. Story on the outside, logic on the inside.

**When:** Client consulting, kickoff meetings, situations requiring consensus-building before converging on a plan.

**Structure:**
```
Past (what happened) → Present (where's the gap) → Future (what to do)
     Diagnostic material     Problem definition        Decision convergence
```

**Each Segment Serves a Different Function:**

| Segment | Function | How to Split |
|---------|----------|-------------|
| **Past** | Create urgency | What competitors did vs what we did |
| **Present** | Define the problem | Gap analysis (capability / tools / process / governance) |
| **Future** | Converge on decisions | MECE path options (A/B/C) |

**Strength:** Naturally ME (time periods don't overlap), strong narrative arc, easy for audience to follow.
**Weakness:** CE not guaranteed (may miss parallel issues within the same time period).

**Best Practice:** Use the timeline as the surface-level narrative; nest structural analysis within each segment.

**Common Mistakes:**
- "Past" goes on too long (audience wants to hear about the future)
- "Present" only lists facts without gap analysis
- "Future" has only one option (should offer at least 2-3 MECE paths)
- No causal link between segments (Past analysis should directly derive Present gaps)

---

## So What / Why So / What Now

**What:** A three-question stress test for whether your argument holds up. Can be applied at every layer of the pyramid.

**When:** Self-checking argument quality, preparing for boss/client challenges.

**Structure:**
```
Your argument ←── "So what?" (What does this mean? What's the impact?)
     │
     └──→ Your explanation ←── "Why so?" (Why? Where's the evidence?)
                │
                └──→ Your recommendation ←── "What now?" (So what should we do?)
```

**Example:**
```
Argument: "Customer churn rate increased by 15%"
So what? → If the trend continues, annual revenue will decrease by $2M
Why so? → A new competitor launched and is stealing mid-market customers
What now? → Recommend launching a mid-market-specific plan within three months
```

**Common Mistakes:**
- Only "what," no "so what" (reporting numbers without explaining significance)
- "So what" but no "why so" (conclusion without evidence)
- Analysis but no "what now" (audience doesn't know the next step)

---

## Minto Grouping (Inductive vs Deductive Ordering)

**What:** Within the Pyramid Principle, two ways to arrange arguments at the same level.

**When:** Organizing the order of supporting arguments. Choice depends on audience preference and argument nature.

### Deductive
```
Major premise → Minor premise → Conclusion
```
- "All SaaS companies need governance" (major premise)
- "Acme Corp is a heavy SaaS user" (minor premise)
- "Therefore Acme Corp needs an AI governance solution" (conclusion)

**Best for:** When the audience needs to be convinced, when the conclusion is controversial.

### Inductive
```
Fact A + Fact B + Fact C → Generalized conclusion
```
- "Client A reduced compliance risk by 30% after deployment"
- "Client B saved 50 hours per month after deployment"
- "Client C achieved zero audit deficiencies after deployment"
- → "The Audit product has proven governance effectiveness"

**Best for:** When the audience prefers evidence, when the conclusion isn't surprising.

**Common Mistakes:**
- Deductive major premise isn't accepted (entire argument collapses)
- Inductive examples aren't MECE or too few (3 examples is the minimum)
- Mixing deductive and inductive at the same level (pick one)

---

## Hero's Journey

**What:** Joseph Campbell's monomyth, simplified by Christopher Vogler into a business storytelling tool. Core structure: hero leaves comfort zone → encounters challenges → gains insight → returns transformed.

**When:** Brand stories, keynote speeches, case studies — any long-form narrative requiring emotional connection.

**12 Steps → Business Adaptation (Simplified to 5 Acts):**

| Act | Hero's Journey | Business Narrative |
|-----|---------------|-------------------|
| **1. Ordinary World** | Hero's everyday life | Customer's current state |
| **2. Call to Adventure** | Receives a challenge | Market change / new need emerges |
| **3. Trials** | Faces difficulties | Previous solutions that failed |
| **4. Insight/Treasure** | Finds the solution | Our product/solution |
| **5. Return Transformed** | Returns changed | Results after implementation |

**Key Insight:** The customer is the hero, not you. Your product is "the mentor's weapon" (Obi-Wan giving Luke his lightsaber), not the hero itself.

**vs SCQA:** SCQA is logical structure (30-second persuasion); Hero's Journey is narrative arc (5-30 minute inspiration). Can combine: SCQA opening → Hero's Journey development.

---

## Three-Act Structure

**What:** The oldest narrative structure since Aristotle. Used in Hollywood screenplays, TED Talks, and business presentations.

**Structure:**
```
     ▲ Tension
     │        ╱╲ Climax
     │       ╱  ╲
     │      ╱    ╲
     │     ╱      ╲
     │    ╱        ╲
     │   ╱          ╲
     │──╱────────────╲──────
     │                ╲
     └──────────────────────→ Time
     Act 1    Act 2    Act 3
     Setup   Conflict Resolution
```

| Act | Function | Share | Business Context |
|-----|----------|-------|-----------------|
| **Act 1: Setup** | Establish context, introduce characters, lay groundwork | ~25% | Market background, customer pain points |
| **Act 2: Conflict** | Escalating challenges, failed attempts, peak tension | ~50% | Competitive analysis, why current solutions fall short |
| **Act 3: Resolution** | Solve the problem, show results | ~25% | Our solution, expected outcomes, call to action |

**vs SCQA:** SCQA compresses three acts into 30 seconds. Three-Act Structure is the fully expanded version.

---

## Data Storytelling

**What:** Using "Context → Data → Insight → Action" structure to make data tell a story. Cole Nussbaumer Knaflic's methodology from *Storytelling with Data*.

**Three Elements:**
```
      Data
       ╱    ╲
      ╱      ╲
Narrative    Visuals
```

All three are essential: Data alone = a report; Narrative alone = empty talk; Visuals alone = pretty but hollow.

**Seven Principles:**
1. **Understand context** — Who's the audience? What decision will they make?
2. **Choose appropriate visual** — Comparison → bar chart; trend → line chart; proportion → (almost never use pie chart)
3. **Eliminate clutter** — Remove everything that doesn't convey information (gridlines, 3D, excess color)
4. **Focus attention** — Use color/bold/size to guide eyes to the most important data point
5. **Think like a designer** — Alignment, whitespace, consistency
6. **Tell a story** — Beginning (context), middle (what the data shows), end (so what)
7. **Big idea** — One key point per page, stated in one sentence

**Chart Selection Guide:**

| Purpose | Recommended | Avoid |
|---------|------------|-------|
| Comparison | Bar Chart (horizontal) | 3D bars |
| Trend | Line Chart | Area chart (unless showing stacked) |
| Proportion | Stacked Bar / Treemap | Pie Chart (humans are bad at comparing angles) |
| Relationship | Scatter Plot | Bubble chart (unless 3rd dimension needed) |
| Distribution | Histogram / Box Plot | — |

---

## Consulting Slide Structure

**What:** McKinsey / BCG / Bain standard single-slide structure. Each slide is a self-contained argument unit.

**Anatomy of a Consulting Slide:**
```
┌────────────────────────────────────────────────────┐
│ ACTION TITLE (argument sentence, not topic label)   │
│ "Target market will grow 40% in 3 years,            │
│  driven by regulatory deregulation"                  │
├────────────────────────────────────────────────────┤
│                                                     │
│              EXHIBIT (chart or table)                │
│         (visual evidence supporting Action Title)    │
│                                                     │
│                                                     │
├────────────────────────────────────────────────────┤
│ SOURCE: Data source (adds credibility)              │
│ TAKEAWAY: One-sentence restatement of so what (opt) │
└────────────────────────────────────────────────────┘
```

**Rules:**
1. **One argument per slide** (not one topic per slide)
2. **Action Title must be a complete sentence** including the so what
3. **Exhibit must directly support the Action Title** (delete irrelevant data)
4. **All slide titles strung together = complete storyline** (Storyline Test)

**Storyline Test:**
- Extract all Action Titles and line them up
- Reading only titles should convey the complete argument logic
- If not, your structure has a problem

---

## SBI Feedback Model

**What:** Developed by the Center for Creative Leadership (CCL). Avoids subjective judgment by focusing on observable behavior and specific impact.

**When:** Giving or receiving feedback, performance reviews, coaching.

**Structure:**
- **S — Situation:** When and where
- **B — Behavior:** What specific behavior you observed (recordable, not inferring motives)
- **I — Impact:** What impact that behavior caused

**Example (Positive):**
```
S: In yesterday's client proposal meeting,
B: you proactively used the ROI calculator to address the client's pricing concern,
I: the client immediately expressed understanding of the value, the meeting tone shifted positive,
   and we secured a follow-up meeting.
```

**Example (Constructive):**
```
S: In Monday's internal review,
B: you interrupted a colleague mid-presentation and jumped straight to the conclusion,
I: that colleague didn't speak again for the rest of the meeting — I'm concerned their
   ideas went unheard.
```

**vs General Feedback:** "You did great" → too vague, they don't know what was good. "Your attitude was bad" → subjective judgment, triggers defensiveness. SBI avoids both problems.

---

## STAR Method

**What:** A structured framework for answering behavioral interview questions. Also suitable for case studies and performance reports.

**Structure:**
- **S — Situation:** Background and challenge at the time
- **T — Task:** Your role and responsibility
- **A — Action:** What you specifically did (this is the focus — be detailed)
- **R — Result:** What outcome was produced (quantify where possible)

**Example (Case Study):**
```
S: A Fortune 500 bank deployed ChatGPT Enterprise across 10 BUs but lacked unified governance.
T: As the solutions consultant, I was responsible for designing and delivering the governance platform spec.
A: Completed three cross-departmental interviews, produced an IA architecture, and ran a
   three-way gap analysis between demo, interview requirements, and existing specs.
R: Delivered complete specification within 2 weeks; client confirmed 100% requirements coverage;
   project moved to development.
```

**STAR vs SBI:** STAR tells "what I did" (case studies/interviews); SBI tells "what you did + its impact" (feedback/coaching).

---

## Monroe's Motivated Sequence

**What:** Alan Monroe (1935) designed this five-step structure for persuasive speeches. More precisely manipulates audience psychology than the three-act structure.

**When:** Sales proposals, policy advocacy, any speech requiring the audience to take action.

**Five Steps:**

| Step | Function | Psychological Mechanism | How |
|------|----------|------------------------|-----|
| **1. Attention** | Grab attention | Curiosity | Surprising data, question, story |
| **2. Need** | Build problem awareness | Pain | Show how serious the problem is |
| **3. Satisfaction** | Present the solution | Hope | How your solution solves the problem |
| **4. Visualization** | Paint the future | Desire/fear | Future with vs without the solution |
| **5. Action** | Clear next step | Momentum | Specific: "Reply by Friday" |

**Example (Enterprise Governance Sales Proposal):**
```
1. Attention: "The SEC fined three financial institutions last month for failing to establish
              AI usage governance."
2. Need: "Currently 2,000 employees' AI usage is completely invisible — who entered what,
          whether any client data was leaked."
3. Satisfaction: "The Audit platform provides real-time monitoring + automated compliance
                 reports without disrupting user experience."
4. Visualization: "After deployment, the CRO receives monthly governance reports; auditors
                   find a complete audit trail.
                   Without it? You could be next."
5. Action: "Here's a two-week POC plan at $X. Can we decide today?"
```

**vs SCQA:** SCQA leans logical (context → derivation); Monroe leans emotional manipulation (create fear → provide solution). Can be combined.

---

## Consulting Storyline Types

**What:** Three commonly used storyline structures at McKinsey that determine the entire presentation's skeleton.

**Three Types:**

### 1. Situation-based Storyline
```
Situation description → Analysis findings → Recommended actions
```
- Best for: First engagement, client unsure where the problem lies
- Tone: Exploratory, learning-oriented

### 2. Action-based Storyline
```
Recommended Action A → Recommended Action B → Recommended Action C → Expected outcomes
```
- Best for: Client already knows the problem, wants solutions directly
- Tone: Directive, results-oriented
- **Most commonly used at McKinsey**

### 3. Hypothesis-based Storyline
```
Hypothesis statement → Supporting evidence 1 → Evidence 2 → Evidence 3 → Therefore recommend
```
- Best for: Board presentations, situations requiring rigorous argumentation
- Tone: Academic, evidence-driven

**Common Mistakes:**
- Mixing storyline types within the same presentation (pick one and maintain it throughout)
- Using situation-based when the audience wants action-based (they feel you're stalling)
- Hypothesis-based without daring to state the hypothesis (becomes a meandering analysis report)

---

## Pyramid Principle Application Checklist

**Post-completion self-check for any document/presentation:**

- [ ] First sentence/slide is the conclusion or recommendation?
- [ ] Sub-arguments at each level are MECE?
- [ ] Each level uses only one ordering (inductive or deductive)?
- [ ] Items at the same level are the same type?
- [ ] Each level answers the "why" or "how" of the level above?
- [ ] Slide titles are argument sentences, not topic labels?
- [ ] Reading only titles tells the complete story? (Storyline Test)
- [ ] Has an SCQA opening?
- [ ] Every data point has a So What?
- [ ] Ending has a clear What Now / Call to Action?
