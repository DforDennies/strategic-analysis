# Skill-On: TC3 — Kotter vs ADKAR Decision Framework

> **Prompt:** When should I use Kotter's 8 Steps vs ADKAR for change management? Give me a decision framework for choosing between them.

---

## Step 0 — Knowledge Loading (Mode A → Mode B)

This is a meta-question ("when should I use X vs Y?"), so we start with Mode A (index lookup). But since it asks for a *decision framework*, not just a summary, we need the depth of Mode B (full reference read) to provide comparison tables, boundary conditions, and common mistakes.

**Reference consulted:** `references/en/08-change-management.md` — Kotter 8 Steps, ADKAR, Lewin, Force Field Analysis, Adoption Curve, Bridges Transition Model, Kubler-Ross, Nudge, Resistance Patterns, Change Readiness Assessment, Framework Comparison & Selection Guide.

---

## Step 5 — Meta-Knowledge Process

### The Core Distinction

**Kotter = Organizational level. ADKAR = Individual level.**

This isn't just a "scope" difference — it's a fundamentally different unit of analysis:

| Dimension | Kotter's 8 Steps | ADKAR |
|-----------|------------------|-------|
| **Creator** | John Kotter, Harvard Business School (1996, updated 2014) | Jeff Hiatt, Prosci (2003) |
| **Unit of analysis** | The organization | The individual person |
| **Core question** | "How do we drive change across the whole org?" | "Where is *this person* stuck in the change process?" |
| **Nature of model** | Sequential process (originally linear; 2014 update: parallel "dual operating system") | Diagnostic checklist — find the barrier point, address it |
| **Driving mechanism** | Top-down: leadership creates urgency → coalition → vision → cascading execution | Bottom-up diagnostic: assess each person's barrier → targeted intervention |
| **Time horizon** | 1-3+ years (Kotter says sustain for at least 3 years before declaring victory) | Weeks to months per individual (but cycles repeat) |
| **Output** | Organizational change roadmap | Individual intervention plan |

### Why This Distinction Matters (Not Just Academic)

The most common mistake in change management is **treating an individual-level problem with an organizational-level tool, or vice versa.**

**Example of wrong tool selection:**
- You have executive buy-in, a clear vision, and a solid rollout plan (Kotter Steps 1-6 ✓). But middle managers aren't adopting the new system. You respond by... repeating the vision communication (Kotter Step 4 again).
- **The actual problem:** Those managers are stuck at ADKAR's "Desire" stage — they *understand* the change but don't *want* to participate. No amount of vision communication fixes a Desire problem. What they need is WIIFM (What's In It For Me) — individually tailored to their role.

**Example of right tool selection:**
- Same situation. You diagnose with ADKAR: "Awareness = 4/5, Desire = 2/5, Knowledge = N/A yet." The barrier point is Desire. The intervention: 1-on-1 conversations with each manager about how the change benefits *them specifically* (not the company, not the customer — *them*).

---

### Decision Framework: When to Use Which

#### Primary Decision Tree

```
What level is the change challenge?
│
├─ ORGANIZATIONAL — "We need to transform the company / department / division"
│  ├─ Large-scale transformation (digital, AI adoption, restructuring) → Kotter
│  ├─ Post-merger integration → Kotter + McKinsey 7S
│  └─ Culture shift → Kotter + Lewin (the theoretical foundation)
│
├─ INDIVIDUAL — "Specific people/groups aren't changing"
│  ├─ Training program design → ADKAR (diagnose barrier points first)
│  ├─ Adoption stalled at certain teams → ADKAR barrier analysis
│  └─ Resistance from specific stakeholders → ADKAR + Resistance Patterns
│
└─ BOTH — "We need an org-level plan AND individual-level execution"
   └─ Kotter for the roadmap + ADKAR for per-person diagnostics
      (This is the most common real-world scenario)
```

#### Detailed Selection Criteria

| Criterion | Choose Kotter If... | Choose ADKAR If... |
|-----------|--------------------|--------------------|
| **Scope** | Change affects entire org / multiple departments | Change affects specific teams or individuals |
| **Phase** | You're PLANNING the change (before launch) | You're DIAGNOSING stalls (during execution) |
| **Problem** | "Nobody is moving" / "No urgency" / "No vision" | "Some people are stuck" / "Training didn't take" |
| **Authority** | You have executive sponsorship and org-level power | You're a team lead / PM / change agent working locally |
| **Desired output** | A change roadmap with phases and milestones | A diagnostic of where specific people are blocked |
| **Time** | You have 6+ months for a structured rollout | You need to unblock specific people in weeks |
| **Data available** | Org-wide survey data, change readiness assessment | 1-on-1 interview data, team-level observations |

---

### How They Work Together (Complementary Use)

**Kotter and ADKAR are not competitors — they operate at different levels of the same change effort.** The reference's "Golden Combination for AI Adoption" recommends using both:

```
Organizational Level (Kotter):
  Step 1: Create Urgency → "AI governance is mandatory by 2027"
  Step 2: Form Coalition → Cross-functional AI governance team
  Step 3: Create Vision → "Every employee has safe, audited AI access"
  Step 4: Communicate Vision → All-hands, emails, intranet
  Step 5: Empower Action → Remove policy barriers, provide tools
  Step 6: Quick Wins → "Dashboard shows usage in Week 1"
  Step 7: Consolidate → Expand to more departments
  Step 8: Anchor → Embed in KPIs, culture

Individual Level (ADKAR, running in parallel):
  For each person/group, diagnose the barrier point:
  
  Person A (CTO): A=5, D=5, K=4, A=4, R=3 → Barrier: Reinforcement
    → Intervention: Tie AI governance metrics to CTO's KPIs
    
  Person B (Mid-manager): A=4, D=2, K=1, A=1, R=1 → Barrier: Desire
    → Intervention: 1-on-1 WIIFM conversation ("AI tools save you 2hrs/day")
    
  Person C (Frontline staff): A=2, D=1, K=1, A=1, R=1 → Barrier: Awareness
    → Intervention: Executive-led session with competitor case studies
```

**Key insight from the reference:** "If someone is stuck at Awareness, sending them to training (Knowledge) is useless. First solve 'why to change' before teaching 'how to change.'" — This is why ADKAR *must* accompany Kotter. Kotter's Step 4 (Communicate Vision) addresses Awareness at the org level, but each individual may need different Awareness messages.

---

### Mapping to Lewin (Theoretical Foundation)

Both Kotter and ADKAR map onto Lewin's three-stage model, which is the theoretical ancestor of all change frameworks:

| Lewin Stage | Kotter Steps | ADKAR Stages |
|-------------|-------------|--------------|
| **Unfreeze** | Steps 1-4: Urgency → Coalition → Vision → Communicate | A (Awareness) + D (Desire) — people must understand *why* and *want* to change |
| **Change** | Steps 5-7: Empower → Quick Wins → Consolidate | K (Knowledge) + A (Ability) — people learn *how* and practice doing it |
| **Refreeze** | Step 8: Anchor in Culture | R (Reinforcement) — new behavior becomes the default |

**Why this mapping matters:** If you're stuck and not sure whether to use Kotter or ADKAR, ask yourself: "Am I in the Unfreeze, Change, or Refreeze phase?"
- Unfreeze problems → Kotter Steps 1-4 (organizational urgency/vision) + ADKAR A/D (individual awareness/desire)
- Change problems → Kotter Steps 5-7 (remove barriers, generate wins) + ADKAR K/A (knowledge/ability)
- Refreeze problems → Kotter Step 8 (institutionalize) + ADKAR R (reinforcement)

---

### Kotter's 2014 Update: The Dual Operating System

The original Kotter (1996) was strictly sequential: Steps 1→2→3→...→8. The 2014 *Accelerate* update introduced a **dual operating system**:

- **Hierarchy:** Handles day-to-day operations (the existing org structure)
- **Network:** Drives the change effort (a volunteer network of change agents)
- The 8 steps are no longer sequential but **simultaneous, ongoing activities**

**What this means for the Kotter vs ADKAR choice:**
- 1996 Kotter: "Start with Step 1, then Step 2, then Step 3..." → more distinct from ADKAR (different sequence)
- 2014 Kotter: Steps run in parallel → more naturally integrates with ADKAR's parallel per-person diagnostics
- In practice, the 2014 model makes it **easier to use Kotter + ADKAR together** because both become concurrent, not sequential.

---

### Boundary Conditions: When Each Framework Fails

| Framework | Fails When... | What to Use Instead |
|-----------|--------------|-------------------|
| **Kotter** | There's no executive sponsorship (Steps 1-2 impossible without top-down authority) | ADKAR for bottom-up change, or Force Field Analysis to build the case for executive buy-in |
| **Kotter** | The change is small-scope / incremental improvement (overkill for a process tweak) | PDCA cycle (see management theory reference) |
| **Kotter** | Individual emotional resistance is the primary barrier (Kotter is weak on psychology) | Bridges Transition Model (Ending → Neutral Zone → New Beginning) + Kubler-Ross Change Curve |
| **ADKAR** | The problem is structural, not individual (bad systems, wrong incentives, misaligned org structure) | Kotter (organizational alignment) + McKinsey 7S (structural diagnosis) |
| **ADKAR** | The organization doesn't have the capacity for 1-on-1 diagnostics at scale (10,000+ employees) | Use ADKAR as a **sampling** tool — diagnose representative groups, then design interventions for segments |
| **ADKAR** | Cultural transformation is the goal (not just behavior change) | Lewin + Schein's culture model — ADKAR handles behavior but not deep cultural norms |
| **Both** | There's no actual urgency (the change is a nice-to-have) | First create urgency (Kotter Step 1) or quantify the cost of inaction |
| **Both** | The change is purely technical with no behavioral component (e.g., server migration) | Project management frameworks (Agile, Waterfall) — change management tools are overkill |

---

### Common Mistakes for Each

#### Kotter Mistakes
1. **Skipping Step 1 (Urgency)** — Jumping straight to execution. Without urgency, nobody moves. This is the #1 failure mode.
2. **No Quick Wins (Step 6)** — The first visible win should come within 30 days. Without it, momentum dies and skeptics are validated.
3. **Declaring victory too early** — Stopping at Step 6-7 and calling it done. Kotter says sustain for at least 3 years before the change sticks (Step 8).
4. **Coalition lacks real authority** — Your change team needs people who can move budgets and reassign resources, not just enthusiastic volunteers.
5. **Only doing Steps 1-6, ignoring 7-8** — Steps 7-8 (Consolidation and Anchoring) are what make the change permanent. Without them, slow regression to old behavior.

#### ADKAR Mistakes
1. **Only doing K (Knowledge/Training)** — "Let's send everyone to a workshop" without first addressing Awareness and Desire. This is why 90% of enterprise training programs fail: people attend the class and then never use what they learned.
2. **Skipping the barrier point** — If someone is stuck at Awareness, jumping to Knowledge (training) is wasted. If stuck at Desire, Knowledge doesn't help either. Address stages in order.
3. **Treating everyone as being at the same stage** — Different people are stuck at different points. Senior staff may be at Desire (they know but don't want to). Junior staff may be at Knowledge (they want to but don't know how). Same intervention for both = neither is served.
4. **Ignoring Reinforcement** — The change happens, people use the new system for 3 months, then nobody reinforces it, and 6 months later everyone has reverted. R is the most neglected stage.
5. **Addressing Desire only with carrots** — Some people's low Desire isn't about missing benefits — it's about fear (of obsolescence, of surveillance, of lost status). Fear-based resistance needs empathy, not incentives.

---

### ADKAR Barrier Point Analysis — Practical Tool

For each person or group, score each stage 1-5:

| Person/Group | A (Awareness) | D (Desire) | K (Knowledge) | A (Ability) | R (Reinforcement) | Barrier Point |
|-------------|:---:|:---:|:---:|:---:|:---:|---|
| Executive team | 5 | 4 | 3 | 2 | 1 | Ability — they understand and want to, but can't execute yet |
| IT department | 5 | 5 | 4 | 4 | 2 | Reinforcement — they're doing it but no one recognizes it |
| Sales team | 3 | 2 | 1 | 1 | 1 | Desire — they know about the change but don't see how it helps them |
| Admin staff | 2 | 1 | 1 | 1 | 1 | Awareness — they don't even know why the change is happening |

**Rule: Address only the barrier point (the lowest-scoring stage). Don't skip ahead.** Training (K) for the sales team is wasted until you've solved their Desire problem first.

---

### WIIFM Design (What's In It For Me) — Per Role

ADKAR's Desire stage requires role-specific WIIFM messaging:

| Role | WIIFM Message | Why It Works |
|------|--------------|-------------|
| Executives | "Reduced compliance risk, regulatory goodwill, board-ready dashboards" | Speaks to their accountability and reputation |
| IT | "Less shadow AI management burden, automated policy enforcement" | Addresses their daily pain points |
| Middle managers | "Your team saves 2 hours/day on repetitive tasks — your productivity metrics improve" | Directly tied to their KPIs |
| Frontline employees | "Better AI tools, no more workaround anxiety, skill development for your career" | Addresses both immediate convenience and career fear |
| Compliance/Legal | "Complete audit trails, reportable dashboards, evidence for regulators" | Directly serves their professional mandate |

---

### Quick Reference: The Complete Decision Checklist

Before starting any change management initiative, answer these five questions:

| # | Question | If Yes → | If No → |
|---|----------|---------|---------|
| 1 | Is this org-wide transformation? | Start with Kotter | ADKAR may be sufficient |
| 2 | Do you have executive sponsorship? | Kotter is viable | Build the case first (Force Field Analysis) |
| 3 | Are specific people/groups stuck? | Add ADKAR diagnostics | Stay with Kotter roadmap |
| 4 | Is emotional resistance a factor? | Add Bridges Transition + Kubler-Ross | Rational frameworks suffice |
| 5 | Do you need to increase voluntary adoption? | Add Nudge (EAST framework) + Adoption Curve | Mandate-based approach may work |

**The recommended default for any significant change effort:**
1. **Change Readiness Assessment (SCORE)** → Evaluate if the org is ready
2. **Kotter 8 Steps** → Organizational-level driving framework
3. **ADKAR** → Individual-level diagnosis and intervention
4. **Adoption Curve + Chasm** → Rollout strategy (who first, who next)
5. **Nudge (EAST)** → Behavior design to increase voluntary adoption
6. **Kubler-Ross** → Emotional support throughout

---

### Historical Context

- **Kotter (1996):** Born from Kotter's observation that 70% of organizational change efforts fail. The 8 Steps were designed as a corrective — a checklist of what successful change efforts do that failed ones skip. Updated in 2014's *Accelerate* to address the "too sequential" criticism with the dual operating system model.
- **ADKAR (2003):** Born from Prosci's research across 1,600+ organizations. Prosci found that change fails at the individual level — the org can have the perfect plan, but if individuals don't transition, nothing changes. ADKAR became the world's most widely used change management certification (Prosci Certified Change Practitioner).
- **Lewin (1947):** The grandfather of both. Unfreeze → Change → Refreeze. Kotter is essentially "Lewin expanded into 8 operational steps." ADKAR is "Lewin applied to the individual's psychological journey."

---

*Analysis generated using Strategic Analysis Skill — Step 5 (Meta-Knowledge), with full reference depth from `08-change-management.md`. Comparison table, boundary conditions, decision tree, complementary use pattern, common mistakes, barrier point analysis, and WIIFM design all sourced from reference material.*
