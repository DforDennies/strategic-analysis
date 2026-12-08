# Communication & Presentation Frameworks

---

## Pyramid Principle

**What:** A communication structure developed by Barbara Minto at McKinsey. Core principle: lead with the conclusion, then expand into supporting arguments. The audience gets the answer first, then decides whether to dig into the details.

**When:** Writing emails, building presentations, drafting proposals — any situation requiring persuasion or reporting.

**Structure:**
```
         Conclusion (Governing Thought)
        /          |          \
   Point A      Point B      Point C    ← MECE
  / | \        / | \        / | \
Evidence     Evidence     Evidence
```

**Rules:**
1. **Lead from the top:** Your first sentence is your conclusion or recommendation
2. **Logical grouping:** Supporting arguments must be MECE relative to each other
3. **Explain downward:** Each layer answers the "Why?" or "How?" of the layer above
4. **Same type at each level:** Items on the same layer must be the same kind (all reasons, all steps, or all examples)

**Vertical Logic:**
- Q&A relationship between layers
- Reader sees the conclusion → asks "Why?" → the next layer answers
- Reader sees the reason → asks "How?" → the layer below answers
- **Test:** Cover the layer below and check whether the current layer prompts a question → does the next layer answer it?

**Horizontal Logic:**
- The arrangement of items within the same layer, two approaches:

| Approach | Logic | Best for |
|----------|-------|----------|
| **Deductive** | Major premise → Minor premise → Conclusion | Persuasion, controversial conclusions |
| **Inductive** | Fact A + B + C → Generalized conclusion | Presenting evidence, unsurprising conclusions |

- Only one approach per layer (no mixing)
- Inductive item ordering: by importance / by time / by structure

**Action Title Rule:**
- The golden rule of McKinsey/BCG slides: every slide title must be a complete argument sentence, not a topic label
- Bad: "Market Analysis" / "Competitive Landscape" / "Financial Performance"
- Good: "Target market will grow 40% over three years, driven by regulatory deregulation"
- **Test:** Read only the slide titles in sequence → they should tell the complete story (Storyline Test)

**Example:**
```
Conclusion: We should choose Option A
├── Reason 1: Lowest cost (30% less than B)
├── Reason 2: Lowest risk (similar case precedent exists)
└── Reason 3: Shortest timeline (3 months vs. 6 months)
```

**Common Mistakes:**
- Starting with background narrative, making the audience guess the conclusion
- Arguments overlap (not ME) or have gaps (not CE)
- Mixing different types at the same layer (reasons and steps jumbled together)
- Conclusion too vague ("We need to improve" → change to "We should do X to achieve Y")
- Slide titles are topic labels instead of argument sentences (the most common consulting slide error)

---

## SCQA (Situation → Complication → Question → Answer)

**What:** The "opening formula" of the Pyramid Principle. Used to build consensus, create tension, and introduce your core argument within the first 30 seconds.

**When:** The opening of a presentation, the first slide of a proposal, the first paragraph of an email. Any situation where you need to hook audience attention.

**Structure:**

| Element | Function | Tense |
|---------|----------|-------|
| **S — Situation** | Universally agreed facts / context | Past or present |
| **C — Complication** | What went wrong / what changed | Present |
| **Q — Question** | So what question must we answer? | — |
| **A — Answer** | My recommendation / conclusion (= Pyramid top) | Future |

**Example (AI Training Proposal):**
```
S: Acme Corp deployed ChatGPT Enterprise six months ago, and competitors are aggressively advancing their AI initiatives.
C: But only a handful of employees actually use it. Most don't know how. Meanwhile, competitors are already shipping real results.
Q: How should we structure our AI training program to effectively close the gap?
A: A three-wave approach — company-wide awareness → deep training for champions → scenario-based rollout.
```

**Variants:**

| Variant | Structure | Best for |
|---------|----------|----------|
| **SCQA** | Classic | Most situations |
| **QSCA** | Lead with the question, then context | Audience already knows the background, wants to get straight to the point |
| **ASCQ** | Lead with the answer | CEO briefings, extremely limited time |
| **CSA** | Omit Q (the audience naturally asks it) | Internal reports |

**Worked Example (Enterprise SaaS Governance Proposal — Opening Slide):**
```
S: Global Financial Group's 10 business units have fully deployed ChatGPT Enterprise, with over 2,000 monthly active users.
   The SEC and EU AI Act now require financial institutions to establish AI usage audit mechanisms.
   
C: But there is no unified usage monitoring — who is using what, whether compliance lines are crossed,
   management has no visibility. Key competitors have already begun deploying AI governance platforms.
   
Q: How can Global Financial establish comprehensive AI governance without disrupting user experience?

A: Deploy the governance platform in a three-phase approach: Visibility → Control → Auditability within three months.
```

**Common Mistakes:**
- S goes on too long (keep background to 2 sentences max)
- C is not sharp enough (the audience should feel "this really is a problem")
- Skipping Q and jumping straight to A (the audience hasn't formed the question in their mind yet)
- A is too abstract (must be specific enough to drive a decision)
- S and C are blended (S is consensus fact; C is the tension-creating turn)

---

## Past / Present / Future Narrative

**What:** Uses a timeline as the first-layer MECE breakdown, with structured analysis nested inside each time segment. The exterior is narrative; the interior is logic.

**When:** Client advisory sessions, kickoff meetings, situations where you need to build consensus before deriving a recommendation.

**Structure:**
```
Past (what happened) → Present (where the gap is) → Future (how to move forward)
     Diagnostic material    Problem framing            Decision convergence
```

**Each segment serves a different function:**

| Segment | Function | Breakdown approach |
|---------|----------|--------------------|
| **Past** | Create urgency | What peers did vs. what we did |
| **Present** | Frame the problem | Gap analysis (capability / tools / process / governance) |
| **Future** | Converge to decisions | MECE path options (A / B / C) |

**Strength:** Naturally ME (time periods don't overlap), strong narrative arc, easy for the audience to follow.
**Weakness:** CE is not guaranteed (may miss parallel issues within the same time window).

**Best Practice:** Use the timeline as the surface-level narrative; embed structural analysis inside each segment.

**Common Mistakes:**
- "Past" runs too long (the audience wants to hear about the future)
- "Present" lists facts but doesn't do gap analysis
- "Future" presents only one option (should offer at least 2-3 MECE paths)
- No causal link between the three segments (Past analysis should directly lead to the Present gap)

---

## So What / Why So / What Now

**What:** A three-question stress test for whether your argument holds up. Can be applied at every layer of the Pyramid.

**When:** Self-checking the quality of your reasoning, preparing for pushback from executives or clients.

**Structure:**
```
Your argument ←── "So what?" (What does this mean? What's the impact?)
     |
     └──→ Your explanation ←── "Why so?" (Why? Where's the evidence?)
                |
                └──→ Your recommendation ←── "What now?" (So what should we do?)
```

**Example:**
```
Statement: "Customer churn rate increased by 15%"
So what? → If the trend continues, annual revenue will decline by $2M
Why so? → A new competitor launched and is capturing mid-market customers
What now? → Recommend launching a mid-market-specific retention program within three months
```

**Common Mistakes:**
- Only the "what," no "so what" (reporting numbers without explaining significance)
- "So what" without "why so" (conclusion has no supporting evidence)
- Analysis without "what now" (audience finishes listening and doesn't know the next step)

---

## Minto Grouping (Inductive vs Deductive Ordering)

**What:** Within the Pyramid Principle, the two ways to arrange arguments at the same layer.

**When:** Organizing the sequence of supporting arguments. The choice depends on audience preference and argument characteristics.

### Deductive
```
Major premise → Minor premise → Conclusion
```
- "Every enterprise deploying AI at scale needs governance (major premise)"
- "Acme Corp is a heavy AI deployer across 10 business units (minor premise)"
- "Therefore Acme Corp needs an AI governance solution (conclusion)"

**Best for:** When the audience needs convincing, or the conclusion is controversial.

### Inductive
```
Fact A + Fact B + Fact C → Generalized conclusion
```
- "Client A reduced compliance risk by 30% after deployment"
- "Client B saved 50 hours per month"
- "Client C achieved zero audit deficiencies"
- → "The governance platform has demonstrated measurable impact across diverse deployments"

**Best for:** When the audience prefers evidence-first, or the conclusion is not surprising.

**Common Mistakes:**
- The major premise in a deductive argument isn't accepted by the audience (the entire argument collapses)
- Too few inductive examples or they're not MECE (3 examples is the minimum)
- Mixing deductive and inductive at the same layer (pick one)

---

## Hero's Journey

**What:** Joseph Campbell's monomyth, simplified by Christopher Vogler into a business storytelling tool. Core structure: the hero leaves the comfort zone → faces challenges → gains insight → returns transformed.

**When:** Brand stories, keynote speeches, case study presentations — any long-form narrative that needs emotional connection.

**12 Steps → Business Adaptation (Simplified to 5 Acts):**

| Act | Hero's Journey | Business Narrative |
|-----|---------------|-------------------|
| **1. Ordinary World** | The hero's everyday life | The customer's status quo |
| **2. Call to Adventure** | A challenge appears | Market shift / new demand emerges |
| **3. Trials** | Facing difficulties | Previous solutions that failed |
| **4. Revelation / Treasure** | Finding the answer | Your product / solution |
| **5. Return Transformed** | Coming back changed | Results after implementation |

**Key Insight:** The customer is the hero, not you. Your product is the "mentor's weapon" (Obi-Wan giving Luke the lightsaber), not the hero itself.

**vs SCQA:** SCQA is a logical structure (30-second persuasion). Hero's Journey is a narrative arc (5-30 minutes of emotional engagement). They combine well: SCQA opens → Hero's Journey develops the story.

---

## Three-Act Structure

**What:** The oldest narrative structure, dating back to Aristotle. Used in Hollywood screenplays, TED Talks, and business presentations alike.

**Structure:**
```
     ▲ Tension
     |        /\ Climax
     |       /  \
     |      /    \
     |     /      \
     |    /        \
     |   /          \
     |──/────────────\──────
     |                \
     └──────────────────────→ Time
     Act 1    Act 2    Act 3
     Setup   Conflict Resolution
```

| Act | Function | Share | Business Application |
|-----|----------|-------|---------------------|
| **Act 1: Setup** | Establish context, introduce characters, set the stage | ~25% | Market background, customer pain points |
| **Act 2: Conflict** | Escalating challenges, failed attempts, peak tension | ~50% | Competitive analysis, why existing solutions fall short |
| **Act 3: Resolution** | Solve the problem, show results | ~25% | Your solution, expected outcomes, call to action |

**vs SCQA:** SCQA compresses three acts into 30 seconds. Three-Act Structure is the fully expanded version.

---

## Data Storytelling

**What:** Using a "Context → Data → Insight → Action" structure to make data tell a story. Based on Cole Nussbaumer Knaflic's methodology (*Storytelling with Data*).

**Three Elements:**
```
      Data
       /    \
      /      \
Narrative    Visuals
```

All three are essential: Data alone = a report; Narrative alone = empty talk; Visuals alone = pretty but hollow.

**Seven Principles:**
1. **Understand context** — Who is the audience? What decision are they making?
2. **Choose appropriate visual** — Comparison → bar chart; Trend → line chart; Proportion → pie chart (but almost never use pie charts)
3. **Eliminate clutter** — Remove every element that doesn't convey information (gridlines, 3D effects, excessive color)
4. **Focus attention** — Use color/bold/size to guide the eye to the most important data point
5. **Think like a designer** — Alignment, whitespace, consistency
6. **Tell a story** — Opening (context), middle (what the data shows), ending (so what)
7. **Big idea** — One key point per page, stated in a single sentence

**Chart Selection Guide:**

| Purpose | Recommended Chart | Avoid |
|---------|------------------|-------|
| Comparison | Bar Chart (horizontal) | 3D bars |
| Trend | Line Chart | Area chart (unless showing stacked data) |
| Proportion | Stacked Bar / Treemap | Pie Chart (humans are poor at comparing angles) |
| Relationship | Scatter Plot | Bubble chart (unless a third dimension is needed) |
| Distribution | Histogram / Box Plot | — |

---

## Consulting Slide Structure

**What:** The universal single-slide structure used by McKinsey / BCG / Bain. Every slide is a self-contained argumentative unit.

**Anatomy of a Consulting Slide:**
```
┌────────────────────────────────────────────────────┐
│ ACTION TITLE (argument sentence, not a topic label) │
│ "Target market will grow 40% in three years,        │
│  driven by regulatory deregulation"                 │
├────────────────────────────────────────────────────┤
│                                                     │
│              EXHIBIT (chart or table)                │
│         (visual evidence supporting the             │
│          Action Title)                              │
│                                                     │
├────────────────────────────────────────────────────┤
│ SOURCE: Data source (adds credibility)              │
│ TAKEAWAY: One-sentence restatement of so what       │
│           (optional)                                │
└────────────────────────────────────────────────────┘
```

**Rules:**
1. **One argument per slide** (not one topic per slide)
2. **Action Title must be a complete sentence** including the so what
3. **Exhibit must directly support the Action Title** (irrelevant data gets cut)
4. **All slide titles strung together = the complete storyline** (Storyline Test)

**Storyline Test:**
- Extract all slide Action Titles and line them up
- Reading only the titles should convey the full logic of the argument
- If it doesn't, the structure needs work

---

## SBI Feedback Model (Situation-Behavior-Impact)

**What:** A feedback structure developed by the Center for Creative Leadership (CCL). Avoids subjective judgment by focusing on observable behavior and concrete impact.

**When:** Giving or receiving feedback, performance reviews, coaching.

**Structure:**
- **S — Situation:** When and where it happened
- **B — Behavior:** What specific behavior you observed (recordable, not inferred motive)
- **I — Impact:** What effect the behavior had

**Example (Positive):**
```
S: During yesterday's client proposal meeting,
B: you proactively used an ROI calculator to address the client's pricing objection,
I: the client immediately said they understood the value, the meeting tone shifted positive, and we secured a follow-up meeting.
```

**Example (Constructive):**
```
S: During Monday's internal review,
B: you interrupted a colleague mid-presentation and went straight to your conclusion,
I: that colleague didn't speak up again for the rest of the meeting, and I'm concerned their perspective wasn't heard.
```

**vs General Feedback:** "You did great" → too vague; the person doesn't know what specifically was good. "Your attitude was bad" → subjective judgment; triggers defensiveness. SBI avoids both pitfalls.

---

## STAR Method (Situation-Task-Action-Result)

**What:** A framework for structuring responses to behavioral interview questions. Also works well for case study write-ups and results reporting.

**Structure:**
- **S — Situation:** Background and challenge at the time
- **T — Task:** Your role and responsibility
- **A — Action:** What you specifically did (this is the focus — be detailed)
- **R — Result:** What outcome was produced (quantify whenever possible)

**Example (Case Study):**
```
S: After a Fortune 500 bank deployed ChatGPT Enterprise across 10 business units, they lacked a unified usage governance mechanism.
T: As the solutions consultant at the vendor, I was responsible for designing and delivering the governance platform specification.
A: Completed three cross-functional stakeholder interviews, produced the information architecture, and ran a three-way comparison analysis of Demo vs. interview requirements vs. IA structure.
R: Delivered a complete specification within 2 weeks; client confirmed 100% requirements coverage; project moved into development.
```

**STAR vs SBI:** STAR tells "what I did" (case studies / interviews). SBI tells "what you did + its impact" (feedback / coaching).

---

## Monroe's Motivated Sequence

**What:** A five-step persuasive speech structure designed by Alan Monroe (1935). More precisely manipulates audience psychology than the Three-Act Structure.

**When:** Sales proposals, policy advocacy, any presentation requiring the audience to take action.

**Five Steps:**

| Step | Function | Psychological Lever | Execution |
|------|----------|-------------------|-----------|
| **1. Attention** | Capture attention | Curiosity | Surprising statistic, provocative question, vivid story |
| **2. Need** | Establish problem awareness | Pain | Show how severe the problem is |
| **3. Satisfaction** | Present the solution | Hope | How your approach solves the problem |
| **4. Visualization** | Paint the future | Desire / Fear | Life with the solution vs. life without |
| **5. Action** | Explicit next step | Momentum | Specific to "Reply by Friday" |

**Example (Enterprise Governance Sales Proposal):**
```
1. Attention: "The SEC fined three financial institutions last month for failing to establish AI usage governance."
2. Need: "Right now, 2,000 employees' AI usage behavior is entirely invisible — who entered what, whether customer data leaked."
3. Satisfaction: "Our governance platform delivers real-time monitoring plus automated compliance reporting, without disrupting workflows."
4. Visualization: "After deployment, the CRO receives a monthly governance report, and when auditors arrive, you have a complete audit trail.
                     If you don't act? You could be the next headline."
5. Action: "Here's a two-week POC plan at $X. Can we decide today?"
```

**vs SCQA:** SCQA leans on logic (establish context then derive). Monroe leans on emotional orchestration (create urgency then offer relief). They combine effectively.

---

## Consulting Storyline Types

**What:** Three storyline structures commonly used inside McKinsey that determine the skeleton of an entire presentation.

**Three Types:**

### 1. Situation-based Storyline
```
Describe the situation → Present findings → Recommend actions
```
- Best for: First engagement, client is unsure where the problem lies
- Tone: Exploratory, learning-oriented

### 2. Action-based Storyline
```
Recommended Action A → Recommended Action B → Recommended Action C → Expected outcomes
```
- Best for: Client already understands the problem, wants solutions directly
- Tone: Directive, results-oriented
- **Most commonly used at McKinsey**

### 3. Hypothesis-based Storyline
```
State hypothesis → Supporting evidence 1 → Supporting evidence 2 → Supporting evidence 3 → Therefore recommend
```
- Best for: Board meetings, situations requiring rigorous argumentation
- Tone: Academic, evidence-oriented

**Common Mistakes:**
- Mixing storyline types within the same presentation (choose one and carry it through)
- Audience wants action-based but you deliver situation-based (they feel you're stalling)
- In hypothesis-based, being afraid to state the hypothesis (it degenerates into a meandering analysis report)

---

## Pyramid Principle Application Checklist

**After completing any document or presentation, run this self-check:**

- [ ] Does the first sentence / first slide state the conclusion or recommendation?
- [ ] Are sub-arguments at each layer MECE?
- [ ] Does each layer use only one arrangement (inductive or deductive)?
- [ ] Are items at the same layer the same type?
- [ ] Does each layer answer the "Why?" or "How?" of the layer above?
- [ ] Are slide titles argument sentences, not topic labels?
- [ ] Can titles alone be read as a complete story? (Storyline Test)
- [ ] Is there an SCQA opening?
- [ ] Does every data point have a "So What?"
- [ ] Does the conclusion include a clear "What Now" / Call to Action?
