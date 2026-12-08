# Communication & Presentation Frameworks

---

## Pyramid Principle

**What:** A communication structure developed by Barbara Minto at McKinsey. Core principle: lead with the conclusion, then layer supporting arguments beneath it. The audience gets the answer first, then decides whether to dig into the details.

**When:** Writing emails, building presentations, drafting proposals, or any situation that requires persuasion or reporting.

**Structure:**
```
         Conclusion (Governing Thought)
        /          |          \
   Point A      Point B      Point C    ← MECE
  / | \        / | \        / | \
Evidence     Evidence     Evidence
```

**Rules:**
1. **Lead with the top:** Your first sentence is your conclusion or recommendation
2. **Logical grouping:** Supporting points must be MECE
3. **Downward explanation:** Each layer answers "Why?" or "How?" from the layer above
4. **Same-layer consistency:** Items at the same level must be the same type (all reasons, all steps, or all examples)

**Vertical Logic:**
- Q&A relationship between layers
- Reader sees the conclusion and asks "Why?" → next layer answers
- Reader sees the reasons and asks "How?" → layer below answers
- **Test:** Cover the layer below — does the current layer raise a question the hidden layer answers?

**Horizontal Logic:**
- Two ways to arrange items within the same layer:

| Method | Logic | Best For |
|--------|-------|----------|
| **Deductive** | Major premise → Minor premise → Conclusion | Persuasion, controversial conclusions |
| **Inductive** | Fact A + B + C → Generalized conclusion | Presenting evidence, unsurprising conclusions |

- Use only one method per layer (never mix)
- For inductive: order by importance / chronology / structure

**Action Title Rule:**
- The golden rule of McKinsey/BCG slide decks: every slide title must be a complete argument sentence, not a topic label
- Bad: "Market Analysis" "Competitive Landscape" "Financial Performance"
- Good: "Target market will grow 40% in three years, driven by regulatory deregulation"
- **Test:** Read only the slide titles in sequence — they should tell the complete storyline (storyline test)

**Example:**
```
Conclusion: We should choose Option A
├── Reason 1: Lowest cost (30% less than B)
├── Reason 2: Lowest risk (similar case studies exist)
└── Reason 3: Shortest timeline (3 months vs. 6 months)
```

**Common Mistakes:**
- Starting with the background story, making the audience guess your conclusion
- Overlap between arguments (not ME) or gaps (not CE)
- Mixing different types at the same level (reasons and steps jumbled together)
- Vague conclusions ("We need to improve" → rewrite as "We should do X to achieve Y")
- Slide titles as topic labels instead of argument sentences (the most common consulting deck error)

---

## SCQA (Situation → Complication → Question → Answer)

**What:** The "opening formula" of the Pyramid Principle. Used to build consensus, create tension, and introduce your core argument within the first 30 seconds.

**When:** The opening of a presentation, the first page of a proposal, the first paragraph of an email. Any moment where you need to hook the audience's attention.

**Structure:**

| Element | Function | Tense |
|---------|----------|-------|
| **S — Situation** | Facts/context everyone agrees on | Past or present |
| **C — Complication** | What went wrong / what changed | Present |
| **Q — Question** | What question must we answer? | — |
| **A — Answer** | Your recommendation/conclusion (= Pyramid top) | Future |

**Example (AI Platform Proposal):**
```
S: Netflix has rolled out internal AI tooling across all business units, 
   and competitors are aggressively building AI-powered workflows.
C: But adoption is stalling — most employees don't know how to use the tools, 
   and competitors are already shipping real results.
Q: How should we structure our AI enablement program to close the gap?
A: A three-wave rollout — Awareness → Power User Training → Department-Level Adoption.
```

**Variants:**

| Variant | Structure | Best For |
|---------|-----------|----------|
| **SCQA** | Classic | Most situations |
| **QSCA** | Lead with the question, then context | Audience already knows the background |
| **ASCQ** | Lead with the answer | CEO briefing, extremely short time |
| **CSA** | Drop Q (audience will naturally ask it) | Internal reports |

**Worked Example (Enterprise SaaS Governance Pitch — Page 1):**
```
S: Acme Corp's 10 business units have fully adopted ChatGPT Enterprise, 
   with 2,000+ monthly active users.
   The SEC's 2025 AI governance guidance now requires firms to establish 
   usage audit mechanisms.
   
C: But there's no unified usage monitoring — who's using it, for what, 
   whether there are violations — leadership has zero visibility.
   Competitors (JPMorgan, Goldman Sachs) are already deploying AI governance platforms.
   
Q: How can Acme establish comprehensive AI usage governance without 
   degrading the user experience?

A: Deploy the Audit platform in three phases — 
   Visibility → Control → Compliance — within 90 days.
```

**Common Mistakes:**
- S goes on too long (keep background to 2 sentences max)
- C isn't sharp enough (the audience should feel "this really is a problem")
- Skipping Q and jumping straight to A (the audience hasn't formed the question in their minds yet)
- A is too abstract (it must be specific enough to drive a decision)
- S and C blended together (S is shared facts; C is the tension-creating twist)

---

## Past / Present / Future Narrative

**What:** Uses a timeline as the first-layer MECE split, with structured analysis nested inside each time period. The outside is story; the inside is logic.

**When:** Client consultations, kickoff meetings, any situation where you need to build consensus before deriving a plan.

**Structure:**
```
Past (what happened) → Present (where's the gap) → Future (what to do)
     Diagnostic data       Problem framing           Decision convergence
```

**Each segment serves a different function:**

| Segment | Function | How to Split |
|---------|----------|-------------|
| **Past** | Create urgency | What peers did vs. what we did |
| **Present** | Frame the problem | Gap analysis (capability / tools / process / governance) |
| **Future** | Converge on decisions | MECE path options (A / B / C) |

**Strength:** Naturally ME (time periods don't overlap), strong narrative arc, easy for audience to follow.
**Weakness:** CE is not guaranteed (you may miss parallel issues within the same time period).

**Best Practice:** Use timeline as the surface narrative; embed the structural axis inside each segment.

**Common Mistakes:**
- "Past" runs too long (the audience wants to hear about the future)
- "Present" lists facts without gap analysis
- "Future" has only one option (should have at least 2-3 MECE paths)
- No causal link between segments (past analysis should directly produce the present gap)

---

## So What / Why So / What Now

**What:** A three-question stress test for whether your argument holds up. Can be used at every layer of the pyramid.

**When:** Self-checking argument quality, preparing for pushback from executives or clients.

**Structure:**
```
Your point ←── "So what?" (What does this mean? What's the impact?)
     │
     └──→ Your explanation ←── "Why so?" (Why? Where's the evidence?)
                │
                └──→ Your recommendation ←── "What now?" (So what should we do?)
```

**Example:**
```
Point: "Customer churn rate increased 15%"
So what? → If the trend continues, annual revenue drops by $2M
Why so? → A new competitor launched and is capturing mid-market accounts
What now? → Recommend launching a mid-market retention package within 3 months
```

**Common Mistakes:**
- Only "what," no "so what" (reporting numbers without explaining significance)
- Has "so what" but no "why so" (conclusion unsupported by evidence)
- Has analysis but no "what now" (audience doesn't know the next step)

---

## Minto Grouping (Inductive vs. Deductive Ordering)

**What:** The two ways to arrange same-layer arguments within the Pyramid Principle.

**When:** Organizing the sequence of supporting points. The choice depends on audience preference and argument nature.

### Deductive
```
Major premise → Minor premise → Conclusion
```
- "Every SaaS company needs AI governance (major premise)"
- "Acme Corp is a heavy SaaS user (minor premise)"
- "Therefore Acme needs an AI governance solution (conclusion)"

**Best for:** When the audience needs convincing or the conclusion is controversial.

### Inductive
```
Fact A + Fact B + Fact C → Generalized conclusion
```
- "Client A reduced compliance risk by 30% after deployment"
- "Client B saved 50 hours per month after deployment"
- "Client C passed audit with zero findings after deployment"
- → "The Audit product has proven governance impact"

**Best for:** When the audience prefers evidence and the conclusion is not surprising.

**Common Mistakes:**
- The major premise in a deductive chain isn't accepted (the entire argument collapses)
- Inductive examples aren't MECE or too few (3 examples is the floor)
- Mixing deductive and inductive at the same level (pick one)

---

## Hero's Journey

**What:** Joseph Campbell's monomyth, simplified by Christopher Vogler into a business storytelling tool. Core structure: the hero leaves the comfort zone → faces challenges → gains insight → returns transformed.

**When:** Brand stories, keynote speeches, case study presentations, any long-form narrative requiring emotional connection.

**12 Steps → Business Adaptation (simplified to 5 acts):**

| Act | Hero's Journey | Business Narrative |
|-----|---------------|-------------------|
| **1. Ordinary World** | The hero's everyday life | The customer's status quo |
| **2. Call to Adventure** | A challenge arrives | Market shift / new need emerges |
| **3. Trials** | Encounters difficulty | Previous solutions all failed |
| **4. Revelation / Treasure** | Finds the answer | Your product / solution |
| **5. Return Transformed** | Comes back changed | Results after implementation |

**Key Insight:** The customer is the hero, not you. Your product is "the mentor's weapon" (Obi-Wan handing Luke a lightsaber), not the hero itself.

**vs SCQA:** SCQA is a logical structure (30-second persuasion). Hero's Journey is a narrative arc (5-30 minutes of emotional impact). They combine well: SCQA opens → Hero's Journey develops.

---

## Three-Act Structure

**What:** The oldest narrative structure, from Aristotle onward. Used in Hollywood screenwriting, TED Talks, and business presentations alike.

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
| **Act 1: Setup** | Establish context, introduce characters, set the stage | ~25% | Market background, customer pain points |
| **Act 2: Conflict** | Escalate challenges, show failed attempts, peak tension | ~50% | Competitive analysis, why current solutions fall short |
| **Act 3: Resolution** | Solve the problem, show results | ~25% | Your solution, expected outcomes, call to action |

**vs SCQA:** SCQA compresses three acts into 30 seconds. Three-Act Structure is the fully expanded version.

---

## Data Storytelling

**What:** A framework for making data tell a story using the structure "Context → Data → Insight → Action." Based on Cole Nussbaumer Knaflic's methodology from *Storytelling with Data*.

**Three Elements:**
```
      Data
       ╱    ╲
      ╱      ╲
Narrative    Visuals
```

All three are essential: Data alone = a spreadsheet. Narrative alone = empty talk. Visuals alone = pretty but hollow.

**Seven Principles:**
1. **Understand context** — Who is the audience? What decision do they need to make?
2. **Choose appropriate visual** — Comparisons → bar chart; trends → line chart; proportions → (almost never use pie chart)
3. **Eliminate clutter** — Remove every element that doesn't convey information (gridlines, 3D effects, unnecessary color)
4. **Focus attention** — Use color / bold / size to guide the eye to the most important data point
5. **Think like a designer** — Alignment, whitespace, consistency
6. **Tell a story** — Opening (context), middle (what the data shows), ending (so what)
7. **Big idea** — One key point per page, stated in one sentence

**Chart Selection Guide:**

| Purpose | Recommended | Avoid |
|---------|------------|-------|
| Comparison | Bar Chart (horizontal) | 3D bars |
| Trend | Line Chart | Area chart (unless showing stacked values) |
| Proportion | Stacked Bar / Treemap | Pie Chart (humans are bad at comparing angles) |
| Relationship | Scatter Plot | Bubble chart (unless a third dimension is needed) |
| Distribution | Histogram / Box Plot | — |

---

## Consulting Slide Structure

**What:** The standard single-slide structure used at McKinsey / BCG / Bain. Every slide is a self-contained unit of argument.

**Anatomy of a Consulting Slide:**
```
┌────────────────────────────────────────────────────┐
│ ACTION TITLE (argument sentence, not a topic label)│
│ "Target market will grow 40% in 3 years,           │
│  driven by regulatory deregulation"                 │
├────────────────────────────────────────────────────┤
│                                                     │
│              EXHIBIT (chart or table)                │
│         (visual evidence supporting Action Title)   │
│                                                     │
│                                                     │
├────────────────────────────────────────────────────┤
│ SOURCE: Data source (adds credibility)              │
│ TAKEAWAY: One-sentence restatement of so what (opt.)│
└────────────────────────────────────────────────────┘
```

**Rules:**
1. **One argument per slide** (not one topic per slide)
2. **Action Title must be a complete sentence** including the so what
3. **Exhibit must directly support the Action Title** (delete irrelevant data)
4. **All slide titles strung together = the complete storyline** (Storyline Test)

**Storyline Test:**
- Extract the Action Title from every slide and lay them out in sequence
- Reading only these titles should convey the complete argument logic
- If it doesn't, your structure has a problem

---

## SBI Feedback Model

**What:** A feedback structure developed by the Center for Creative Leadership (CCL). Avoids subjective judgment by focusing on observable behavior and specific impact.

**When:** Giving or receiving feedback, performance reviews, coaching.

**Structure:**
- **S — Situation:** When and where it happened
- **B — Behavior:** What specific behavior you observed (recordable, not an inference about motive)
- **I — Impact:** What effect that behavior had

**Example (Positive):**
```
S: In yesterday's client proposal meeting,
B: you proactively used the ROI calculator to address the client's pricing objection,
I: the client immediately said they understood the value, the meeting tone 
   shifted positive, and we secured a follow-up meeting.
```

**Example (Constructive):**
```
S: In Monday's internal review,
B: you interrupted a colleague mid-presentation and jumped straight to your conclusion,
I: that colleague didn't speak up again for the rest of the meeting — 
   I'm concerned their ideas weren't heard.
```

**vs generic feedback:** "You did great" → too vague, the person doesn't know what was good. "Your attitude was bad" → subjective judgment, triggers defensiveness. SBI sidesteps both problems.

---

## STAR Method

**What:** A structured framework for answering behavioral interview questions. Also works well for case studies and results reporting.

**Structure:**
- **S — Situation:** Background and challenge at the time
- **T — Task:** Your role and responsibilities
- **A — Action:** What you specifically did (this is the focus — be detailed)
- **R — Result:** Outcomes produced (quantify where possible)

**Example (Case Study):**
```
S: After Acme Corp's 10 business units adopted ChatGPT Enterprise, 
   there was no unified usage governance mechanism.
T: As a solutions consultant, I was responsible for designing 
   and delivering the governance platform specification.
A: Completed three cross-departmental interviews, produced the IA architecture, 
   and ran a three-way gap analysis between Demo ↔ Interview Requirements ↔ Spec.
R: Delivered the complete specification in 2 weeks; client confirmed 100% 
   requirement coverage, and the project moved into development.
```

**STAR vs SBI:** STAR tells "what I did" (case studies / interviews). SBI tells "what you did + its impact" (feedback / coaching).

---

## Monroe's Motivated Sequence

**What:** A five-step persuasive speech structure designed by Alan Monroe (1935). More precisely manipulates audience psychology than the Three-Act Structure.

**When:** Sales proposals, policy advocacy, any speech that needs the audience to take action.

**Five Steps:**

| Step | Function | Psychological Lever | Execution |
|------|----------|-------------------|-----------|
| **1. Attention** | Grab attention | Curiosity | Surprising data, provocative question, story |
| **2. Need** | Establish problem awareness | Pain | Show how severe the problem is |
| **3. Satisfaction** | Present the solution | Hope | How your solution addresses the problem |
| **4. Visualization** | Paint the future | Desire / Fear | Life with the solution vs. life without |
| **5. Action** | Clear next step | Momentum | Specific: "Reply by Friday" |

**Example (Enterprise Governance Sales Pitch):**
```
1. Attention: "The SEC fined three firms last month for failing to establish 
              AI usage governance mechanisms."
2. Need:     "Right now, 2,000 employees' usage behavior is completely invisible —
              who entered what, whether client data was leaked."
3. Satisfaction: "The Audit platform provides real-time monitoring plus automated 
              compliance reporting, without disrupting the user experience."
4. Visualization: "After deployment, your CRO gets a monthly governance report, 
              and when auditors come, you have a complete audit trail.
              Without it? You could be the next firm fined."
5. Action:   "Here's a two-week POC plan. Cost is X. Can we lock this in today?"
```

**vs SCQA:** SCQA leans on logic (context first, then derivation). Monroe leans on emotional manipulation (create fear first, then offer the solution). The two combine well.

---

## Consulting Storyline Types

**What:** Three storyline structures commonly used inside McKinsey that determine the skeleton of an entire presentation.

**Three Types:**

### 1. Situation-based Storyline
```
Describe the situation → Present findings → Recommend a solution
```
- Best for: First engagement, client is still unsure where the problem lies
- Tone: Exploratory, learning-oriented

### 2. Action-based Storyline
```
Recommended Action A → Recommended Action B → Recommended Action C → Expected Outcome
```
- Best for: Client already knows the problem, wants to hear solutions directly
- Tone: Directive, results-oriented
- **Most commonly used at McKinsey**

### 3. Hypothesis-based Storyline
```
State hypothesis → Supporting Evidence 1 → Evidence 2 → Evidence 3 → Therefore recommend
```
- Best for: Board presentations, situations requiring rigorous argumentation
- Tone: Academic, evidence-driven

**Common Mistakes:**
- Mixing storyline types within the same deck (pick one and carry it through)
- Audience wants action-based but you're using situation-based (they feel you're stalling)
- Hypothesis-based but afraid to state the hypothesis (devolves into a meandering analysis)

---

## Pyramid Principle Application Checklist

**After completing any document or presentation, run through this self-check:**

- [ ] Does the first sentence / first slide state the conclusion or recommendation?
- [ ] Are sub-arguments at each layer MECE?
- [ ] Does each layer use only one arrangement (inductive or deductive)?
- [ ] Are items at the same level the same type?
- [ ] Does each layer answer "Why?" or "How?" from the layer above?
- [ ] Are slide titles argument sentences, not topic labels?
- [ ] Can reading only the titles tell the complete story? (Storyline Test)
- [ ] Is there an SCQA opening?
- [ ] Does every data point have a So What?
- [ ] Does the ending include a clear What Now / Call to Action?
