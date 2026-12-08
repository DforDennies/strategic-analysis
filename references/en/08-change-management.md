# Change Management Frameworks

---

## Kotter's 8 Steps

**What:** John Kotter (Harvard Business School) proposed an eight-step sequential change model for organizations. Originally published in 1996's *Leading Change*, updated in 2014 as *Accelerate*.

**When:** Large-scale organizational change — digital transformation, AI adoption, restructuring, post-merger integration. Situations that require top-down, cascading momentum.

**When NOT to use:** Small-scope incremental improvements (use PDCA, see `references/13-management-theory.md`), individual-level behavior change (use ADKAR).

**Structure:**

| Phase | Step | Action | Key Deliverable | Common Metric |
|-------|------|--------|-----------------|---------------|
| **Create Climate** | 1. Create Urgency | Make people feel "we can't afford not to change" | Crisis awareness backed by data | Executive alignment rate |
| | 2. Form Coalition | Assemble an influential change team | Cross-functional core team | Number of departments covered by coalition |
| | 3. Create Vision | Paint a picture of what success looks like | One-sentence vision + strategy | Elevator test (can you explain it in 30 seconds?) |
| **Engage & Enable** | 4. Communicate Vision | Communicate repeatedly through multiple channels | Organization-wide understanding | Employee survey comprehension scores |
| | 5. Empower Action | Remove barriers, authorize action | Policy/process adjustments | Number of barriers removed |
| | 6. Generate Quick Wins | Deliver short-term visible results | Proof that change works | 30/60/90-day milestones |
| **Implement & Sustain** | 7. Consolidate Gains | Expand wins, maintain momentum | Broader departmental adoption | Diffusion rate |
| | 8. Anchor in Culture | Make the new way "how things are done here" | Institutionalization, KPI alignment | Sustained behavior rate |

**Deep Dive — Step 1 Create Urgency (the most critical step):**
- **Burning Platform strategy:** Use data and case studies to make people feel the cost of standing still
- **Methods:**
  - Show that competitors are already doing it
  - Quantify the cost of inaction (e.g., "GDPR enforcement ramps up in 2027 — without audit trails today, we face seven-figure fines")
  - Voice of the customer ("Our clients are asking why we don't have this yet...")
  - Internal data ("AI-related security incidents increased 300% in the past 6 months")
- **Caution:** Excessive fear leads to paralysis, not action. The tone should be "urgent but hopeful."
- **Application example:** When Microsoft rolled out Copilot internally, the urgency framing was "competitors are already shipping AI-augmented workflows — delay means lost market share."

**Deep Dive — Step 6 Quick Wins (key to sustaining momentum):**
- Three criteria for a Quick Win: (1) Clearly visible (2) Unambiguous (3) Directly tied to the change objective
- **Timeline:** First Quick Win within 30 days, 3+ within 90 days
- **Selection strategy:** Start with the department most likely to succeed -> build a showcase -> expand to others
- **Application example:** In an enterprise AI governance rollout, the Quick Win is "within the first week, leadership can see a full usage overview across all ChatGPT Enterprise seats."

**Common Mistakes:**
- Skipping Step 1 and jumping straight to execution (no urgency = no movement)
- No Quick Wins (Step 6) causing momentum to collapse
- Declaring victory too early (Step 7 -> complacency -> regression -> Kotter says sustain for at least 3 years)
- Coalition lacks people with real authority (you need people who can allocate resources, not just enthusiastic volunteers)
- Stopping at Steps 1-6 (Steps 7-8 are what make change stick)

**Kotter's Accelerate (2014 Update):**
- Original model is sequential (1->2->3->...->8)
- Updated model introduces a "dual operating system": Hierarchy (day-to-day operations) + Network (change acceleration) running in parallel
- The eight steps are no longer sequential but simultaneous, ongoing activities
- Core insight: Large organizations need "stable operations" and "rapid change" to coexist

---

## ADKAR

**What:** Prosci's individual-level change model. Each person must pass through five stages to complete a behavior change. The most widely used change management certification system globally (Prosci Certified Change Practitioner).

**When:** Kotter handles the organizational level; ADKAR handles the individual level. Use it to diagnose "where is this person stuck?"

**When NOT to use:** Organization-level strategic change planning (use Kotter), culture transformation (use Lewin + culture models).

**Structure:**

| Stage | Diagnostic Question | Signs of Being Stuck | Intervention | Owner |
|-------|---------------------|---------------------|-------------|-------|
| **A — Awareness** | Do I know why we need to change? | "Not my problem" / "Why bother?" | Communication, data, executive sponsorship | Executive / PM |
| **D — Desire** | Do I want to participate? | Knows but won't engage; passive resistance | WIIFM (What's In It For Me), peer influence, barrier removal | Direct manager |
| **K — Knowledge** | Do I know how to do it? | Willing but lacks skills | Training, materials, hands-on workshops | Training / HR |
| **A — Ability** | Can I actually do it on the job? | Trained but can't execute; lacks support | Practice exercises, coaching, removing technical barriers | Direct manager |
| **R — Reinforcement** | Is the new behavior being reinforced? | Doing it but no recognition; gradual regression | Rewards, public recognition, KPI integration | Executive / HR |

**How to Use — Barrier Point Analysis:**
1. Score each person/group across all five stages (1-5)
2. Find the lowest-scoring stage (= barrier point)
3. **Address only the barrier point** — do not skip ahead to later stages
4. Once the barrier point is resolved, reassess for the next lowest stage

**Key Insight:** If someone is stuck at Awareness, sending them to training (Knowledge) is useless. Solve "why change" before teaching "how to change."

**WIIFM (What's In It For Me) Design:**

| Role | WIIFM |
|------|-------|
| Executives | Reduced compliance risk, regulatory goodwill |
| IT | Less burden managing shadow AI |
| Frontline staff | Better AI tools, no more workarounds |
| Compliance | Audit trails, reportable dashboards |

**Application Example — Enterprise AI Training Program at a Fortune 500 Bank:**
- A (Awareness): "Peer institutions are already deploying AI governance — we need to keep pace" -- established
- D (Desire): "Using AI properly will save you 2 hours a day on repetitive tasks" -- needs activation
- K (Knowledge): Training curriculum content -- vendor delivers
- A (Ability): Post-training practice sessions, office hours -- must be designed
- R (Reinforcement): Usage tracking, monthly recognition, KPI integration -- long-term mechanism

**ADKAR for Training Design (Worked Example):**

When designing a training program, do not start by building a course schedule. First scan the target audience with ADKAR, then design interventions for each barrier point:

| Stage | Audience Barrier Point | Training Design Response | Format | Priority |
|-------|----------------------|--------------------------|--------|----------|
| **A** Don't know why | Senior staff, back-office | Kick-off with exec sponsor + peer case studies + "cost of inaction" data | All-hands 30min | Phase 1 (Week 1) |
| **D** Know but don't want to | Mid-level managers, those with mature workflows | Power User showcase (peer demos) + personalized WIIFM ROI | Department meetings + 1-on-1 | Phase 1 (Week 1-2) |
| **K** Want to but can't | Most frontline employees | Grouped hands-on workshops (by function: research/marketing/compliance) + ready-to-use prompt templates | Small class 20-30 x 2hr | Phase 2 (Week 3-6) |
| **A** Learned but can't apply | Those who completed training | Office hours, Buddy System (pair with power users), departmental practice challenges | Ongoing coaching | Phase 3 (Month 2-3) |
| **R** Doing it but not reinforced | Early adopters already using it | Monthly outcome-sharing sessions, "AI usage" added to KPIs, recognition program | Institutionalized | Phase 3 ongoing |

**Key Principles:**
1. **Don't put everyone in the same class at the same time** — People stuck at A need urgency; people stuck at K need hands-on. Mixing them satisfies neither group.
2. **Address A/D before K** — Sending unmotivated people to training wastes resources (this is why 90% of enterprise AI training programs fail).
3. **Use a Value/Complexity Matrix to sequence training modules** — Quick Wins first (prompt templates, showcases); Strategic modules later (custom departmental workflows).
4. **Quick Win within 30 days** — The first visible result (e.g., "10 ready-to-use prompt templates") should ship within the first week of launch.

**Common Mistakes:**
- Only doing K (training) without A and D (everyone finishes the course, nobody uses it) -- this is why most AI training initiatives fail
- Ignoring R (no sustained reinforcement, 6 months later everyone reverts)
- Treating everyone as if they're at the same stage (different people are stuck in different places)
- Using only carrots for Desire without addressing barriers (some people's low Desire isn't about missing upside — it's about fear)

---

## Lewin's Change Model

**What:** Kurt Lewin (1947) proposed the most concise change model: Unfreeze -> Change -> Refreeze. It is the theoretical foundation for every subsequent change model (Kotter's 8 Steps is essentially Lewin expanded).

**When:** Understanding the fundamental dynamics of change. As the underlying logic for other models. Best used for teaching and communication.

**Structure:**

| Phase | Metaphor | Action | Core Task | Duration |
|-------|----------|--------|-----------|----------|
| **Unfreeze** | Melt the ice block | Break the status quo, build motivation to change | Create dissatisfaction, reduce resistance | Usually the most time-consuming |
| **Change** | Reshape it | Implement new behaviors, processes, systems | Learn, experiment, adapt | Core implementation period |
| **Refreeze** | Solidify into new shape | Lock in new behaviors as the new normal | Institutionalize, embed in culture | At least 6-12 months |

**Lewin's Equilibrium Theory (Field Theory Foundation):**
- Organizations exist in equilibrium between "driving forces" and "restraining forces" (Quasi-Stationary Equilibrium)
- Two strategies to shift the equilibrium: (1) Strengthen driving forces (2) Weaken restraining forces
- **Lewin's core insight: Weakening restraining forces is usually more effective than strengthening driving forces** — because adding pressure triggers proportionally greater pushback

**Key Insight:** Most change fails because Unfreeze was insufficient (old behaviors are too entrenched) or Refreeze was inadequate (new behaviors never solidified).

**vs Kotter:** Kotter Steps 1-4 ~ Unfreeze, Steps 5-7 ~ Change, Step 8 ~ Refreeze.

**Criticism & Modern View:**
- Classic criticism: Too linear, assumes there's a "stable state" to Refreeze into — but modern business is in continuous flux
- Modern response: Refreeze doesn't mean returning to stasis; it means "automating the new behavior so it no longer requires conscious effort" — then the next Unfreeze begins

**Common Mistakes:**
- Jumping straight to Change (without Unfreezing first, everyone resists)
- Finishing Change and stopping (without Refreeze, gradual regression to old behavior)
- Unfreezing only through rational arguments (the emotional side must be addressed too — see Bridges Transition Model)
- Treating Refreeze as "returning to stability" rather than "making the new behavior the default"

---

## Force Field Analysis

**What:** Lewin's companion tool. Visually maps driving forces (pushing change forward) against restraining forces (holding change back).

**When:** Before launching any change initiative, systematically inventory favorable and unfavorable factors. Applicable to any situation that requires "pushing for change."

**How to Use — Six Steps:**
1. **Define the change to be analyzed** (specific, one sentence)
2. **List all Driving Forces** (left side, push)
3. **List all Restraining Forces** (right side, resistance)
4. **Score each force** (1-5, representing intensity)
5. **Strategy design:** Prioritize weakening the strongest restraints first, then strengthen drivers
6. **Action plan:** Map each strategy to specific actions and owners

**Worked Example — Deploying an AI Governance Platform at a Global Bank:**
```
Driving Forces -->   |   <-- Restraining Forces
                     |
Executive support (5) -->|<-- Employee fear of surveillance (4)
Regulatory mandate (5) -->|<-- Budget constraints (3)
Competitive pressure (4) -->|<-- Legacy system integration complexity (4)
Efficiency gains (3) -->|<-- Lack of AI governance expertise (3)
Security incidents (4) -->|<-- Departmental silos (3)
                     |
Driving total: 21    |    Restraining total: 17
```

**Strategy Design:**
- Strongest restraint "Employee fear of surveillance (4)" -> Reposition from "monitoring employees" to "protecting employees"
- Second strongest "Legacy system integration complexity (4)" -> Technical POC to prove feasibility
- Strengthen driver "Efficiency gains (3->5)" -> Quantify ROI, build a live demo

**Key Insight:**
- Strengthening drivers causes restraints to strengthen too (people push back harder when pushed) -> **Force Amplification Effect**
- Weakening restraints lets the system move naturally -> more sustainable
- **The best strategy often converts a restraining force into a driving force** (e.g., "employees fear surveillance" -> show them the platform protects them from AI-generated misinformation)

**Common Mistakes:**
- Listing only driving forces and no restraints (blind optimism)
- Treating all forces as equal weight (you must score them)
- Focusing only on strengthening drivers (should weaken restraints first)
- Ignoring emotional restraints (not just rational objections — also fear, habit, loss of status)

---

## Bridges Transition Model

**What:** William Bridges (1991) *Managing Transitions*. Distinguishes between "Change" (external, event-based) and "Transition" (internal, psychological). Change is what happens to you; Transition is your psychological journey through it.

**When:** Change has launched but people are adapting poorly — emotional issues, morale decline. Supplements what Kotter/Lewin lack on the psychological dimension.

**When NOT to use:** Purely process/system-level changes that don't involve psychological adjustment.

**Three Phases:**

| Phase | Description | How People Feel | What Leaders Should Do |
|-------|-------------|-----------------|------------------------|
| **Ending / Letting Go** | Release the old | Loss, fear, anger, denial | Acknowledge the loss, allow grieving, explain why |
| **Neutral Zone** | Old is gone, new hasn't arrived | Confusion, anxiety, sudden bursts of creativity | Provide temporary structure, encourage experimentation, be patient |
| **New Beginning** | Embrace the new | Excitement, energy returns, new identity | Celebrate, reinforce, establish the new normal |

**Key Insight — The Neutral Zone Is the Most Important:**
- Most leaders rush through the Neutral Zone — but this is where creativity and new ideas emerge
- The Neutral Zone is also the most dangerous: people are most likely to quit, most likely to revert
- **Management strategy:** Set short-term milestones (give people a sense of direction), build peer support groups, allow experimentation and mistakes

**vs Lewin:** Lewin looks at "events" (Unfreeze/Change/Refreeze); Bridges looks at "psychology" (Ending/Neutral Zone/Beginning). They don't synchronize: Change may happen on Day 1, but Transition may take 6 months.

**vs Kubler-Ross:** Both address psychological processes, but Kubler-Ross describes an individual's reaction to loss; Bridges is a model for organizational transitions. Bridges focuses more on "moving forward" rather than "processing grief."

**Application Example — AI Training Transition:**
- **Ending:** Employees must let go of "I don't need AI" and "AI will replace me"
- **Neutral Zone:** Insecurity during the learning phase -> need a safe space and support
- **New Beginning:** "AI is my tool" -> a new professional identity

---

## Kubler-Ross Change Curve

**What:** Elisabeth Kubler-Ross (1969) *On Death and Dying* proposed a five-stage model originally describing the psychology of facing death, later widely applied to organizational change to describe emotional reactions to disruption.

**When:** Predicting and managing emotional responses to change. An "emotional map" for designing communication strategies.

**Five Stages (adapted for organizational change):**

```
Emotion/Performance
  ^
  |  \ Denial          / Acceptance
  |   \               /
  |    \  Anger       /
  |     \            /
  |      \ Bargaining/
  |       \        /
  |        \ Depression
  |         \    /
  +--------------------------> Time
```

| Stage | Organizational Behavior | What Leaders Should Do |
|-------|------------------------|------------------------|
| **Denial** | "This won't really happen" / "Here we go again" | Persistent communication, provide facts and timelines |
| **Anger** | "Why us?" / "This is unfair" | Listen, allow expression, do not suppress |
| **Bargaining** | "Can we just change part of it?" / "Can we delay?" | Offer flexibility without compromising the core objective |
| **Depression** | Low output, increased absenteeism, disengagement | Provide support, one-on-one check-ins, lower short-term expectations |
| **Acceptance** | "Okay, how do we do this?" | Provide training, assign roles, build the new normal |

**Key Insight:**
- Not everyone goes through every stage
- It is not linear — people oscillate between stages
- **Different people move through stages at different speeds** -> multiple stages coexist in any team at any given time
- Do not try to "skip" negative stages — suppressing emotions only extends the transition period

**Management Strategy by Stage:**

| Stage | Communication Approach | Don'ts |
|-------|----------------------|--------|
| Denial | Facts + timeline + repeat | Don't assume one announcement is enough |
| Anger | Listen + don't get defensive + provide outlets | Don't suppress or penalize emotional expression |
| Bargaining | Conditional flexibility + hold the core | Don't make promises you can't keep just to placate |
| Depression | Empathy + practical support + reduce pressure | Don't say "buck up" or "look on the bright side" |
| Acceptance | Training + roles + celebration | Don't relax — this is the time to accelerate |

**Common Mistakes:**
- Assuming everyone's curve is identical (Early Adopters may skip most negative stages)
- Mistaking surface compliance for Acceptance (may actually still be in Bargaining)
- Panicking at Depression and adding more pressure (should give time and support instead)
- Ignoring the Anger stage (suppressed anger turns into passive resistance, which is far harder to manage)

---

## Adoption / Diffusion Curve

**What:** Everett Rogers (1962) *Diffusion of Innovations* technology adoption curve. Segments users into five groups by adoption timing. A foundational model for both market launch and internal rollout strategies.

**When:** Designing rollout strategies, understanding why some people adopt early and others don't. Applies to both new product launches and internal system deployments.

**Structure:**
```
              +---+
         +----+   +----+
    +----+    |   |    +----+
----+    |    |   |    |    +----
  2.5%  13.5%  34%   34%  16%
Innovators | Early  | Late  | Laggards
       Early  Majority Majority
       Adopters
```

| Group | Share | Core Traits | Decision Logic | How to Win Them |
|-------|-------|-------------|----------------|-----------------|
| **Innovators** | 2.5% | Love trying new things, tolerate risk, tech-oriented | "This is new" | Give them the latest, beta access |
| **Early Adopters** | 13.5% | Visionary, willing to invest, opinion leaders | "This can help me win" | Show vision and potential, ROI |
| **Early Majority** | 34% | Pragmatic, want proof, follow leaders | "Someone else already succeeded with this" | Case studies, data, peer recommendations |
| **Late Majority** | 34% | Conservative, herd-driven, fear of being left behind | "Everyone is using it" | Social proof, lower the entry barrier |
| **Laggards** | 16% | Extreme resistance to change, nostalgic, autonomous | "I have no choice" | Only mandatory adoption or obsolescence (don't over-invest) |

### The Chasm

Geoffrey Moore in *Crossing the Chasm* (1991) identified a chasm between Early Adopters and Early Majority. Many products die here.

**Why the Chasm Exists:**
- Early Adopters want "potential and vision"
- Early Majority want "complete solutions and proof"
- These two groups have entirely different buying logic -> what persuades EA is ineffective on EM

**Strategies for Crossing the Chasm (Moore's Playbook):**
1. **Pick a Beachhead Segment:** Focus on one niche market and dominate it completely
2. **Whole Product:** Deliver a complete solution, not a half-finished product (includes onboarding, training, support)
3. **Compelling Reason to Buy:** Not just "this product exists" but "here's what happens if you don't"
4. **Social proof:** Case studies, reference letters, peer adoption rates

**Application Example:**
- Salesforce in its early days was in the Early Adopter phase (a few pioneering enterprises)
- To cross the Chasm to Early Majority:
  - Beachhead = mid-market sales teams (high homogeneity, strong pain point)
  - Whole Product = CRM + onboarding + integrations + support (not just software)
  - Compelling Reason = "Your competitors are closing deals faster with pipeline visibility you don't have"
  - Social proof = Reference customer case studies

**Common Mistakes:**
- Using Early Adopter messaging to convince the Early Majority
- Ignoring the Chasm (assuming EA success means natural diffusion will follow)
- In AI training design: seed users ~ Early Adopters, but you must design mechanisms to help them cross into the Early Majority
- Targeting too many segments inside the Chasm -> resources spread thin -> none break through

---

## Nudge Theory (Applied to Organizational Change)

**What:** Richard Thaler & Cass Sunstein (2008) *Nudge*. Guides people toward better decisions by designing "choice architecture" rather than mandating or prohibiting. Thaler won the Nobel Prize in Economics in 2017 for this work.

**When:** You need to change behavior but can't/don't want to mandate it, want to increase adoption rates, or are designing UX/process flows.

**When NOT to use:** Compliance-driven change (regulations require enforcement), crisis situations (no time for gradual nudges).

**Core Principles (EAST Framework):**

| Principle | Approach | Example |
|-----------|----------|---------|
| **Easy** | Lower the barrier to action, set as default | AI tools pre-installed on everyone's machine |
| **Attractive** | Make the desired option more visible | Place the AI assistant in the most prominent position |
| **Social** | Leverage social proof and peer pressure | "80% of your department is already using it" |
| **Timely** | Intervene at the optimal moment | Pop up "Want to try AI?" when an employee is stuck on a task |

**Common Nudges for AI Adoption:**

| Nudge | Design | Expected Effect |
|-------|--------|----------------|
| **Default Opt-In** | AI tools enabled by default | Usage +50-70% (opt-in vs opt-out differential) |
| **Social Proof** | Dashboard showing "Your department's AI usage: 73%" | Herd effect driving Late Majority |
| **Commitment Device** | Have managers publicly commit to using it in a meeting | Consistency principle drives subsequent behavior |
| **Feedback Loop** | Weekly email showing "You saved X hours with AI this week" | Positive reinforcement |
| **Loss Framing** | "People not using AI spend 2 extra hours on average" | Loss aversion (more effective than "using AI saves 2 hours") |

**vs Mandate:** Nudge preserves freedom of choice; mandate does not. Nudge is more effective in voluntary adoption contexts (AI tools); mandate is more appropriate for compliance contexts (security policies). The two can be combined.

---

## Resistance Patterns (Six Modes of Change Resistance)

**What:** Synthesized from multiple change management theories, these are the six most common resistance patterns in organizations, with corresponding interventions.

| Pattern | Behavior | Root Cause | Intervention |
|---------|----------|-----------|-------------|
| **Knowledge-Based** | "I don't know how to do it" | Lacks skills or information | Training, coaching, Q&A |
| **Emotional** | "I'm afraid AI will replace me" | Fear, insecurity | Empathy, one-on-one conversations, demonstrate AI + human partnership examples |
| **Political** | "This will undermine my authority" | Power redistribution | Assign new roles, include in coalition, WIIFM |
| **Habitual** | "The old way works fine" | Path dependence, comfort zone | Make the new way easier than the old way (Nudge: Easy) |
| **Values-Based** | "This doesn't fit our culture" | Core belief conflict | Reframe the cultural narrative (not "monitoring" but "protecting") |
| **Collective** | Entire department in passive resistance | Group dynamics, herd behavior | Identify informal leaders, disrupt group dynamics |

**Diagnostic Techniques:**
- Stated reason != real reason ("I don't have time" may mean "I don't want to learn")
- Ask "If I solved [stated reason], would you use it?" -> If the answer is "hmm...maybe" -> there are other reasons
- **One-on-ones are more effective than surveys** — people won't reveal their real objections in public settings

---

## Change Readiness Assessment

**What:** Assess an organization's readiness before launching a change initiative, to calibrate the intensity and pace of the change strategy.

**Assessment Dimensions (SCORE Model):**

| Dimension | Assessment Question | Score 1-5 |
|-----------|---------------------|-----------|
| **S — Sponsorship** | Is there genuine executive support? Are resources allocated? | |
| **C — Culture** | Does the culture embrace change? Has past change succeeded here? | |
| **O — Organizational Capacity** | Can the org handle change and daily operations simultaneously? Not already overloaded? | |
| **R — Resistance** | Expected level of resistance? Known opponents? | |
| **E — Execution History** | How well has the org executed past changes? Strong program management? | |

**Score Interpretation:**
- **20-25:** High readiness -> rapid rollout feasible
- **15-19:** Medium readiness -> invest more in Unfreeze activities
- **10-14:** Low readiness -> address foundational issues before launching
- **5-9:** Very low -> reconsider whether now is the right time

**Application Example — Client Assessment:**
- Use SCORE before submitting a proposal to gauge client readiness
- Low-scoring clients -> include heavier change management consulting services -> higher deal value
- High-scoring clients -> fast-track deployment -> capture Quick Wins -> build a case study

---

## Framework Comparison & Selection Guide

| Framework | Level | Focus | Best For | Recommended Combination |
|-----------|-------|-------|----------|-------------------------|
| **Kotter 8 Steps** | Organization | Process | Large-scale digital transformation | + ADKAR (individual) + Kubler-Ross (emotional) |
| **ADKAR** | Individual | Behavior | Diagnosing individual barriers | + Kotter (organizational) |
| **Lewin** | Organization | Dynamics | Teaching, conceptual understanding | + Force Field (companion analysis tool) |
| **Force Field** | Analytical tool | Drivers/restraints | Strategic planning | + Lewin (provides the framework) |
| **Bridges** | Individual | Psychology | Emotional management | + Kubler-Ross (more granular emotional stages) |
| **Kubler-Ross** | Individual | Emotion | Predicting emotional responses | + Bridges (transition management) |
| **Adoption Curve** | Market/Org | Diffusion | Rollout strategy | + Kotter (driving mechanism) + Nudge (behavior design) |
| **Nudge** | Behavior design | Choice architecture | Increasing adoption | + Adoption Curve (segmentation strategy) |

**Golden Combination (Recommended for AI Adoption):**
1. **Change Readiness Assessment** -> Gauge organizational readiness
2. **Kotter 8 Steps** -> Organization-level change framework
3. **ADKAR** -> Individual-level diagnosis and intervention
4. **Adoption Curve + Chasm** -> Rollout strategy design
5. **Nudge** -> Behavior design to increase adoption
6. **Kubler-Ross** -> Managing emotional responses throughout the journey
