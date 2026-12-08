# Change Management Frameworks

---

## Kotter's 8 Steps

**What:** An eight-step organizational change process by John Kotter (Harvard Business School). A top-down, sequential change model. First published in 1996's *Leading Change*, updated in 2014's *Accelerate*.

**When:** Large-scale organizational change (digital transformation, AI adoption, restructuring, post-merger integration). Situations that require top-down initiation and layer-by-layer rollout.

**When NOT to use:** Small-scope incremental improvement (use PDCA, see `references/13-management-theory.md`), individual-level behavior change (use ADKAR).

**Structure:**

| Phase | Step | Action | Key Output | Common Metrics |
|-------|------|--------|-----------|----------------|
| **Create Climate** | 1. Create Urgency | Make people feel "we can't afford not to change" | Crisis awareness, data-backed case | Leadership buy-in rate |
| | 2. Form Coalition | Assemble an influential change team | Cross-functional core team | Departments represented in coalition |
| | 3. Create Vision | Paint the picture of post-change reality | One-sentence vision + strategy | Elevator test (can explain in 30 sec) |
| **Engage & Enable** | 4. Communicate Vision | Communicate repeatedly through every channel | Organization-wide understanding | Employee survey comprehension score |
| | 5. Empower Action | Remove obstacles, authorize action | Policy/process adjustments | Number of barriers removed |
| | 6. Generate Quick Wins | Visible short-term results | Proof that change works | 30/60/90-day outcomes |
| **Implement & Sustain** | 7. Consolidate Gains | Expand wins, maintain momentum | More departments onboarded | Adoption spread rate |
| | 8. Anchor in Culture | New practices become "just how we do things" | Institutionalization, KPI linkage | Behavior persistence rate |

**Deep Dive — Step 1 Create Urgency (the most critical step):**
- **Burning Platform strategy:** Use data and cases to make people feel "the cost of not changing"
- **Methods:**
  - Show that competitors are already doing it
  - Quantify the cost of inaction (e.g., regulators requiring AI audit trails by 2027 — unprepared means fines)
  - Customer voice ("Our clients are asking why we don't have this yet...")
  - Internal data ("AI-related security incidents increased 300% in the past 6 months")
- **Caution:** Too much fear leads to paralysis, not action. Aim for "urgent but hopeful."
- **Example application:** Spotify rolled out an internal AI tools mandate — the urgency message was "Every major label is using AI-assisted production. If we don't equip our teams, we fall behind in creator tools."

**Deep Dive — Step 6 Quick Wins (key to sustaining momentum):**
- Three criteria for a Quick Win: (1) Clearly visible (2) Unambiguously positive (3) Directly tied to the change goal
- **Timeline:** First Quick Win within 30 days, 3+ within 90 days
- **Selection strategy:** Pick the easiest-to-succeed department first → build a showcase → expand to other departments
- **Example application:** When rolling out an AI governance platform, the Quick Win = "In week one, leadership can already see a dashboard of all ChatGPT usage across the org"

**Common Mistakes:**
- Skipping Step 1 and jumping straight in (no urgency → nobody moves)
- No Quick Wins (Step 6) → momentum dies
- Declaring victory too early (Step 7 → complacency → regression → Kotter says sustain for at least 3 years)
- Coalition lacks people with real authority (you need people who can move resources, not just enthusiasts)
- Only doing Steps 1-6 and stopping (Steps 7-8 are what make it stick)

**Kotter's Accelerate (2014 Update):**
- Original version was sequential (1→2→3→...→8)
- Updated to a "dual operating system": Hierarchy (day-to-day operations) + Network (change-driving) run in parallel
- The eight steps are no longer sequential but simultaneous activities
- Core thesis: Large organizations need "stable operations" and "rapid change" to coexist

---

## ADKAR

**What:** A personal-level change model by Prosci. Each individual must pass through five stages to complete a behavior change. The world's most widely used change management certification system (Prosci Certified Change Practitioner).

**When:** Kotter handles the organizational level; ADKAR handles the individual level. Use it to diagnose "where this person is stuck."

**When NOT to use:** Organizational-level strategic change planning (use Kotter), cultural transformation (use Lewin + culture models).

**Structure:**

| Stage | Diagnostic Question | Stuck Behavior | Intervention | Owner |
|-------|-------------------|----------------|-------------|-------|
| **A — Awareness** | Do I know why we need to change? | "Not my problem" "Why bother" | Communication, data, executive sponsorship | Leadership / PM |
| **D — Desire** | Do I want to participate in the change? | Knows but won't move, passive resistance | WIIFM (What's In It For Me), peer influence, remove barriers | Direct manager |
| **K — Knowledge** | Do I know how to do it? | Wants to but can't, lacks skills | Training, materials, hands-on workshops | Training / HR |
| **A — Ability** | Can I actually do it in my real work? | Trained but can't execute, lacks support | Practice exercises, coaching, remove technical obstacles | Direct manager |
| **R — Reinforcement** | Is the new behavior being reinforced? | Did it but no one noticed, slowly reverting | Rewards, public recognition, embed in KPIs | Leadership / HR |

**How to Use — Barrier Point Analysis:**
1. Score each person/group across all five stages (1-5)
2. Find the lowest-scoring stage (= barrier point)
3. **Address only the barrier point** — don't skip ahead to later stages
4. After resolving the barrier point, reassess for the next lowest stage

**Key Insight:** If someone is stuck at Awareness, sending them to training (Knowledge) is useless. First solve "why to change" before teaching "how to change."

**WIIFM (What's In It For Me) Design:**

| Role | WIIFM |
|------|-------|
| Executives | Reduced compliance risk, regulatory goodwill |
| IT | Less shadow AI management burden |
| Frontline employees | Better AI tools, no more using them under the radar |
| Compliance | Audit trails, reportable dashboards |

**Example Application — Enterprise AI Training Program:**
- A (Awareness): "Competitors are already using AI — we need to keep up" ✓ exists
- D (Desire): "Using AI will save you 2 hours a day on repetitive tasks" → need to build
- K (Knowledge): Training course content → provider delivers
- A (Ability): Post-training practice sessions, office hours → need to design
- R (Reinforcement): Usage tracking, monthly recognition, KPI integration → long-term mechanism

**ADKAR for Training Design (Worked Example):**

When designing a training program, don't jump straight to scheduling classes. First scan the trainee population with ADKAR, then design interventions for different barrier points:

| Stage | Trainee Group's Barrier Point | Training Design Response | Format | Priority |
|-------|------------------------------|------------------------|--------|----------|
| **A** — Doesn't know why to learn | Senior staff, back-office admins | Kickoff with executive speech + competitor case studies + "cost of inaction" data | All-hands 30min | Phase 1 (Week 1) |
| **D** — Knows but doesn't want to learn | Mid-level managers, people with established workflows | Power User showcase (peer demos) + personalized WIIFM ROI | Department meetings + 1-on-1 | Phase 1 (Week 1-2) |
| **K** — Wants to learn but doesn't know how | Most frontline employees | Grouped hands-on workshops (by function: research / marketing / compliance) + ready-to-use prompt templates | Small class 20-30 x 2hr | Phase 2 (Week 3-6) |
| **A** — Learned but can't execute | People who completed training | Office Hours, Buddy System (pair with power user), department practice challenges | Ongoing coaching | Phase 3 (Month 2-3) |
| **R** — Doing it but not reinforced | Early adopters already using it | Monthly results showcase, "AI usage rate" added to KPIs, recognition program | Institutionalized | Phase 3 ongoing |

**Key Principles:**
1. **Don't put everyone in the same class at the same time** — People stuck at A need urgency; people stuck at K need hands-on practice. Mix them and both groups are unsatisfied.
2. **Address A/D before K** — People without motivation who are sent to training = wasted resources (this is why 90% of enterprise AI training programs fail).
3. **Pair with Value/Complexity Matrix to sequence training modules** — Quick Wins first (prompt templates, showcases), Strategic modules later (department-customized workflows).
4. **Quick Win within 30 days** — The first visible outcome (e.g., "10 ready-to-use prompt templates") should ship within one week of launch.

**Common Mistakes:**
- Only doing K (training) without A and D (everyone finishes the course, nobody uses it) → this is why most AI training fails
- Ignoring R (no sustained reinforcement, 6 months later back to old behavior)
- Treating everyone as the same stage (different people are stuck at different points)
- Desire addressed only with carrots, ignoring resistance (some people's low Desire isn't about missing benefits — it's about fear)

---

## Lewin's Change Model

**What:** Kurt Lewin's (1947) most concise change model: Unfreeze → Change → Refreeze. The theoretical foundation for all subsequent change models (Kotter's 8 Steps is essentially Lewin expanded).

**When:** Understanding the fundamental dynamics of change. As the underlying logic for other models. Best for teaching and communication.

**Structure:**

| Phase | Metaphor | Action | Core Task | Duration |
|-------|----------|--------|----------|----------|
| **Unfreeze** | Melt the ice | Break the status quo, build motivation to change | Create dissatisfaction, reduce resistance | Usually takes the longest |
| **Change** | Reshape the form | Implement new behaviors, processes, systems | Learn, experiment, adapt | Core implementation period |
| **Refreeze** | Solidify into new shape | Lock in new behavior as the norm | Institutionalize, embed in culture | At least 6-12 months |

**Lewin's Equilibrium Theory (Field Theory Foundation):**
- Organizations exist in equilibrium between "driving forces" and "restraining forces" (Quasi-Stationary Equilibrium)
- Two strategies to shift the equilibrium: (1) Strengthen driving forces (2) Weaken restraining forces
- **Lewin's core insight: Weakening restraining forces is usually more effective than strengthening driving forces** → because increasing push triggers greater pushback

**Key Insight:** Most change fails because Unfreeze was insufficient (old behavior too entrenched) or Refreeze was inadequate (new behavior never solidified).

**vs Kotter:** Kotter Steps 1-4 ≈ Unfreeze, Steps 5-7 ≈ Change, Step 8 ≈ Refreeze.

**Criticism & Modern View:**
- Traditional criticism: Too linear, assumes a "stable state" to Refreeze into → but the modern business environment is constantly changing
- Modern response: Refreeze doesn't mean returning to stasis — it means "making new behavior automatic enough that it doesn't require conscious effort" → then the next Unfreeze begins

**Common Mistakes:**
- Jumping straight to Change (without Unfreezing first, everyone resists)
- Finishing Change and stopping (without Refreeze, slow regression to old behavior)
- Unfreeze relies only on rational argument (the emotional side must also be addressed → see Bridges Transition Model)
- Treating Refreeze as "returning to stability" rather than "making new behavior the default"

---

## Force Field Analysis

**What:** Lewin's companion tool. Visually maps Driving Forces (pushing for change) against Restraining Forces (resisting change).

**When:** Before pushing any change initiative, systematically inventory favorable and unfavorable factors. Applicable to any "drive change" scenario.

**How to Use — Six Steps:**
1. **Define the change to analyze** (specific, one sentence)
2. **List all Driving Forces** (left side, push)
3. **List all Restraining Forces** (right side, resistance)
4. **Score each force** (1-5, representing intensity)
5. **Strategy design:** Prioritize weakening the strongest resistance, then strengthen drivers
6. **Action plan:** Map each strategy to specific actions and owners

**Worked Example — Deploying an AI Governance Platform at a Large Enterprise:**
```
Driving Forces → ║ ← Restraining Forces
                 ║
Exec support (5) ───→║←─── Employee fear of surveillance (4)
Regulatory req (5) ──→║←─── Budget constraints (3)
Competitor pressure (4)→║←─── Legacy system integration (4)
Efficiency gains (3) ─→║←─── Lack of AI governance knowledge (3)
Security incidents (4)─→║←─── Departmental silos (3)
                 ║
Driving total: 21     ║     Restraining total: 17
```

**Strategy Design:**
- Strongest resistance "Employee fear of surveillance (4)" → Reposition as "protecting employees" rather than "monitoring employees"
- Second strongest "Legacy system integration (4)" → Technical POC to prove feasibility
- Strengthen driver "Efficiency gains (3→5)" → Quantify ROI, build a demo

**Key Insight:**
- Strengthening drivers causes resistance to also increase (people push back harder when pushed) → **Force Amplification Effect**
- Weakening resistance lets the system move naturally → more sustainable
- **The best strategy is often converting a restraining force into a driving force** (e.g., "Employees fear monitoring" → show employees that the platform protects them from AI-generated misinformation)

**Common Mistakes:**
- Listing only drivers, not restraining forces (blind optimism)
- Treating all forces as equal weight (you must score them)
- Only trying to strengthen drivers (should weaken resistance first)
- Ignoring emotional resistance (not just rational objections — fear, habit, ego)

---

## Bridges Transition Model

**What:** William Bridges (1991) *Managing Transitions*. Distinguishes "Change" (external, event-based) from "Transition" (internal, psychological). Change is what happens to you; Transition is your internal process of coming to terms with it.

**When:** Change has already launched but people are struggling to adapt — emotional issues, low morale. Supplements the psychological gaps in Kotter/Lewin.

**When NOT to use:** Purely process/system-level change (no psychological adjustment involved).

**Three Phases:**

| Phase | Description | How People Feel | What Leaders Should Do |
|-------|------------|----------------|----------------------|
| **Ending / Letting Go** | Releasing the old | Loss, fear, anger, denial | Acknowledge the loss, allow grieving, explain why |
| **Neutral Zone** | Old is gone, new hasn't arrived | Confusion, anxiety, sudden bursts of creativity | Provide temporary structure, encourage experimentation, be patient |
| **New Beginning** | Embracing the new | Excitement, energy returns, new identity forming | Celebrate, reinforce, establish new norms |

**Key Insight — The Neutral Zone is the most important:**
- Most leaders rush to skip the Neutral Zone → but this is where creativity and new ideas emerge
- The Neutral Zone is also the most dangerous: people are most likely to quit, most likely to revert
- **Management strategy:** Set short-term milestones (give people a sense of direction), build peer support groups, allow trial and error

**vs Lewin:** Lewin looks at "events" (Unfreeze/Change/Refreeze). Bridges looks at "psychology" (Ending/Neutral Zone/Beginning). They don't synchronize: Change may happen on Day 1, but Transition might take 6 months.

**vs Kubler-Ross:** Both deal with psychological processes, but Kubler-Ross describes an individual's reaction to loss; Bridges is an organizational transition model. Bridges focuses more on "moving forward" than "processing grief."

**Example Application — AI Adoption Transition:**
- **Ending:** Employees must let go of "I don't need AI" and "AI will replace me"
- **Neutral Zone:** Insecurity during the learning period → need a safe space for mistakes and support
- **New Beginning:** "AI is my tool" → a new professional identity

---

## Kubler-Ross Change Curve

**What:** Elisabeth Kubler-Ross's (1969) *On Death and Dying* five-stage model. Originally described the psychology of facing death, later widely applied in organizational change to describe emotional reactions to change.

**When:** Predicting and managing people's emotional responses to change. An "emotional map" for designing communication strategy.

**Five Stages (adapted for organizational change):**

```
Emotion/Performance
  ↑
  │  ╲ Denial          ╱ Acceptance
  │   ╲               ╱
  │    ╲  Anger       ╱
  │     ╲            ╱
  │      ╲ Bargaining╱
  │       ╲        ╱
  │        ╲ Depression
  │         ╲    ╱
  └─────────────────────→ Time
```

| Stage | Organizational Manifestation | What Leaders Should Do |
|-------|---------------------------|----------------------|
| **Denial** | "This won't actually happen" "Here we go again" | Keep communicating, provide facts and timelines |
| **Anger** | "Why us?" "This isn't fair" | Listen, allow expression, don't suppress |
| **Bargaining** | "Can we just change part of it?" "Can we delay?" | Offer flexibility where it doesn't compromise the goal |
| **Depression** | Low output, increased absences, disengagement | Provide support, one-on-one check-ins, lower expectations |
| **Acceptance** | "Okay, how do we do this?" | Provide training, assign roles, build new norms |

**Key Insight:**
- Not everyone goes through every stage
- It's not linear — people move back and forth between stages
- **Different people enter different stages at different speeds** → multiple stages coexist in a team simultaneously
- Don't try to "skip" negative stages — suppressing emotions only extends the transition period

**Management Strategy by Stage:**

| Stage | Communication Approach | Don't |
|-------|----------------------|-------|
| Denial | Facts + timeline + repeat | Don't assume one telling is enough |
| Anger | Listen + don't get defensive + provide outlet | Don't suppress or punish emotional expression |
| Bargaining | Conditional flexibility + hold the core firm | Don't make promises you can't keep to calm people down |
| Depression | Empathy + practical support + reduce pressure | Don't say "just get over it" or "look on the bright side" |
| Acceptance | Training + roles + celebration | Don't relax — this is when to accelerate |

**Common Mistakes:**
- Assuming everyone's curve is the same (Early Adopters may skip most negative stages)
- Mistaking surface compliance for Acceptance (may actually still be in Bargaining)
- Panicking at Depression and piling on more pressure (should be giving time and support)
- Ignoring the Anger stage (suppressed anger turns into passive resistance, which is harder to handle)

---

## Adoption / Diffusion Curve

**What:** Everett Rogers's (1962) *Diffusion of Innovations* technology adoption curve. Categorizes users into five groups by adoption timing. The classic model for product rollouts and internal system deployments.

**When:** Designing rollout strategies, understanding why some people adopt early and others don't. Applies to both new product launches and internal system deployments.

**Structure:**
```
              ┌───┐
         ┌────┤   ├────┐
    ┌────┤    │   │    ├────┐
────┤    │    │   │    │    ├────
  2.5%  13.5%  34%   34%  16%
Innovators │ Early  │ Late  │ Laggards
       Early  Majority Majority
       Adopters
```

| Group | Share | Core Trait | Decision Logic | How to Win Them |
|-------|-------|-----------|----------------|----------------|
| **Innovators** | 2.5% | Love to experiment, tolerate risk, tech-oriented | "This is new" | Give them the latest thing, beta access |
| **Early Adopters** | 13.5% | Visionary, willing to invest, opinion leaders | "This can help me win" | Show vision and potential, ROI |
| **Early Majority** | 34% | Pragmatic, need proof, follow leaders | "Someone has already succeeded with this" | Case studies, data, peer recommendations |
| **Late Majority** | 34% | Conservative, herd-driven, fear of being left behind | "Everyone is using it already" | Social proof, lower the entry barrier |
| **Laggards** | 16% | Extreme resistance to change, nostalgic, autonomous | "I have no choice" | Only mandates or obsolescence work (don't over-invest here) |

### The Chasm

Geoffrey Moore's *Crossing the Chasm* (1991) identified a gap between Early Adopters and Early Majority. Many products die here.

**Why the Chasm exists:**
- Early Adopters want "potential and vision"
- Early Majority want "complete solution and proof"
- These two groups have entirely different buying logic → what works for EA doesn't work for EM

**Strategies for crossing the Chasm (Moore's Playbook):**
1. **Pick a Beachhead Segment:** Focus on one niche market and dominate it completely
2. **Whole Product:** Deliver the complete solution, not a half-finished product (includes onboarding, training, support)
3. **Compelling Reason to Buy:** Not just "we have this product" but "here's what happens if you don't use it"
4. **Social Proof:** Case studies, testimonials, peer adoption rates

**Example Application:**
- Tesla's Chasm crossing: Beachhead = affluent tech enthusiasts in Silicon Valley → Whole Product = Supercharger network + over-the-air updates → Social Proof = celebrity owners, viral videos → then broadened to Model 3 for Early Majority
- Slack's Chasm crossing: Beachhead = tech startup teams → Whole Product = integrations with every tool teams already use → Compelling Reason = "Teams using Slack send 48.6% fewer emails" → expanded to enterprise

**Common Mistakes:**
- Using Early Adopter messaging to try to persuade the Early Majority
- Ignoring the Chasm (assuming EA success means natural diffusion)
- In AI training design: seed users ≈ Early Adopters, but you need mechanisms to help them cross to Early Majority
- Targeting too many segments while in the Chasm → resources scattered → none captured

---

## Nudge Theory (Applied to Organizational Change)

**What:** Richard Thaler & Cass Sunstein (2008) *Nudge*. Guides people toward better decisions by designing "Choice Architecture" rather than through mandates or bans. Thaler won the Nobel Prize in Economics in 2017 for this work.

**When:** Need to change behavior but can't/won't mandate it, want to increase adoption rates, designing UX/process flows.

**When NOT to use:** Compliance-driven change (regulations require mandates), urgent crises (no time for gradual nudging).

**Core Principles (EAST Framework):**

| Principle | Approach | Example |
|-----------|----------|---------|
| **Easy** | Lower the action barrier, set as default | AI tools pre-installed on every machine |
| **Attractive** | Make the preferred option more visible | Put the AI assistant in the most prominent UI position |
| **Social** | Leverage social proof and peer pressure | "80% of your department is already using this" |
| **Timely** | Intervene at the optimal moment | Pop up "Want to try AI?" when an employee gets stuck on a task |

**Common Nudges for AI Adoption:**

| Nudge | Design | Expected Effect |
|-------|--------|----------------|
| **Default Opt-In** | AI tools enabled by default | Usage +50-70% (opt-in vs. opt-out gap) |
| **Social Proof** | Dashboard showing "Your department's AI usage: 73%" | Herd effect pushing Late Majority |
| **Commitment Device** | Have managers publicly commit to using AI in a meeting | Consistency principle drives follow-through |
| **Feedback Loop** | Weekly email: "You saved X hours using AI this week" | Positive reinforcement |
| **Loss Framing** | "People who don't use AI spend 2 extra hours per day" | Loss aversion (more effective than "Using AI saves 2 hours") |

**vs Mandate:** Nudge preserves freedom of choice; Mandate does not. Nudge is more effective in voluntary-adoption contexts (AI usage); Mandate suits compliance contexts (security policy). Both can be used together.

---

## Resistance Patterns (Six Modes of Change Resistance)

**What:** Synthesized from multiple change management theories — the common resistance patterns in organizations and corresponding response strategies.

| Pattern | Manifestation | Root Cause | Response |
|---------|--------------|-----------|----------|
| **Knowledge resistance** | "I don't know how to do this" | Lacks skills or information | Training, coaching, Q&A |
| **Emotional resistance** | "I'm afraid AI will replace me" | Fear, insecurity | Empathy, one-on-one conversations, show "AI + human" examples |
| **Political resistance** | "This will undermine my power" | Power redistribution | Offer new roles, include in coalition, WIIFM |
| **Habitual resistance** | "The old way works fine" | Path dependency, comfort zone | Make the new way more convenient than the old (Nudge: Easy) |
| **Values resistance** | "This doesn't fit our culture" | Core belief conflict | Reframe the culture ("not surveillance — protection") |
| **Collective resistance** | Entire department passively resisting | Group dynamics, herd behavior | Identify informal leaders, disrupt group dynamics |

**Diagnostic Techniques:**
- Surface reason ≠ real reason ("I don't have time" might mean "I don't want to learn")
- Ask "If I solved [surface reason] for you, would you use it?" → If the answer is "Hmm... maybe" → there's another reason
- **1-on-1s beat surveys** — people won't state their real resistance in public forums

---

## Change Readiness Assessment

**What:** Assess organizational preparedness before launching a change initiative. Determines the intensity and speed of your change strategy.

**Assessment Dimensions (SCORE Model):**

| Dimension | Assessment Question | Score 1-5 |
|-----------|-------------------|-----------|
| **S — Sponsorship** | Is there genuine executive support? Are resources allocated? | |
| **C — Culture** | Does the organization's culture accept change? Have past changes succeeded? | |
| **O — Organizational Capacity** | Can the org handle change and daily operations simultaneously? Are there too many concurrent initiatives already? | |
| **R — Resistance** | Expected level of resistance? Known opponents? | |
| **E — Execution History** | How well has the org executed past changes? Is there competent PM? | |

**Score Interpretation:**
- **20-25:** High readiness → move quickly
- **15-19:** Medium readiness → invest more in Unfreeze work
- **10-14:** Low readiness → resolve foundational issues before launching
- **5-9:** Very low → reconsider whether now is the right time

**Example Application — Client Assessment:**
- Use SCORE before proposal to assess client readiness
- Low-scoring clients → include more Change Management consulting → increases deal value
- High-scoring clients → rapid deployment → capture Quick Wins → build Case Studies

---

## Framework Comparison & Selection Guide

| Framework | Level | Focus | Best Scenario | Recommended Combination |
|-----------|-------|-------|--------------|------------------------|
| **Kotter 8 Steps** | Org | Process | Large-scale digital transformation | + ADKAR (individual) + Kubler-Ross (emotional) |
| **ADKAR** | Individual | Behavior | Diagnosing individual sticking points | + Kotter (organizational) |
| **Lewin** | Org | Dynamics | Teaching, conceptual understanding | + Force Field (companion analysis tool) |
| **Force Field** | Analysis tool | Push/Pull | Strategic planning | + Lewin (provides framework) |
| **Bridges** | Individual | Psychology | Emotional management | + Kubler-Ross (finer emotional stages) |
| **Kubler-Ross** | Individual | Emotion | Predicting emotional reactions | + Bridges (transition management) |
| **Adoption Curve** | Market / Org | Diffusion | Rollout strategy | + Kotter (driving mechanism) + Nudge (behavior design) |
| **Nudge** | Behavior design | Choice architecture | Increasing adoption rate | + Adoption Curve (segmentation strategy) |

**Golden Combination (Recommended for AI Adoption):**
1. **Change Readiness Assessment** → Evaluate preparedness
2. **Kotter 8 Steps** → Organizational-level driving framework
3. **ADKAR** → Individual-level diagnosis and intervention
4. **Adoption Curve + Chasm** → Rollout strategy design
5. **Nudge** → Behavior design to increase adoption rate
6. **Kubler-Ross** → Manage emotional responses throughout the process
