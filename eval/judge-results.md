# Strategic Analysis Skill — Evaluation Results

## Methodology
- **3 test cases**, each run in two conditions: Baseline (no skill, general knowledge only) vs Skill-On (with strategic-analysis skill + reference files)
- **5 dimensions**, each scored 1-5: Depth, Judgment, Accuracy, Actionability, Rigor
- **25 points max per test case, 75 points max overall**

---

## Test Case 1: SaaS Pricing Strategy

**Prompt:** B2B SaaS compliance monitoring, flat $500/month, 10-person startups to 5,000-person enterprises. Design better pricing.

### Baseline (65 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 3 | Correctly identifies per-seat as the value metric and designs 3 tiers. Lists tier features. But no framework terminology, no sub-factor analysis, no WTP methodology. |
| **Judgment** | 3 | Good judgment that flat pricing undercharges enterprise and overcharges startups. Reasonable price points ($8/$15/$22). But no explanation of WHY these specific numbers, no failure-type diagnosis. |
| **Accuracy** | 3 | Correct general approach. However, gates SSO/SAML behind Enterprise tier — this is a well-known anti-pattern that would actually hurt deal close rates. No mention of WTP validation. |
| **Actionability** | 3 | Has a migration strategy (grandfather + phased). Has revenue impact table. But migration plan is generic, no negotiation guardrails for enterprise, no sales enablement. |
| **Rigor** | 2 | No MECE verification. No uncertainty flagging. No alternative approaches considered and rejected. No assumptions listed. "Research competitor pricing" is hand-waved with no method. |
| **Total** | **14/25** | |

### Skill-On (432 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 5 | Names the failure type (Minivation from Monetizing Innovation). Full L/F/K classification table with rationale per feature. G/B/B tier design with Ideal Distribution rules. Value Metric Selection with 3-test framework. Van Westendorp methodology for WTP. Volume discount structure. Behavioral pricing. |
| **Judgment** | 5 | Correctly identifies SSO/SAML as a Killer (must include free — not gate behind enterprise). "Pushing a Killer as a Leader drives them away." Judges that per-seat beats per-policy/per-violation with specific reasoning. Recognizes migration as the highest-risk element and provides Challenger Sale approach for enterprise transitions. |
| **Accuracy** | 5 | Every framework cited correctly with proper terminology and application. Monetizing Innovation's 4 failure types accurately applied. L/F/K classification matches reference definitions. Van Westendorp's 4 questions and 4 intersection points (PMC, IDP, OPP, PME) accurately described. BATNA/ZOPA correctly structured. Concession strategy follows diminishing-increment pattern from reference. |
| **Actionability** | 5 | 7-step phased action plan with specific timelines. Sales scripts for price objection handling (3-step response). Concession plan with specific $ amounts and exchange items. Logrolling table identifying low-cost/high-value trades. ROI Calculator specification. Van Westendorp survey design. Migration plan with graduated transition by customer segment. |
| **Rigor** | 5 | Framework selection is complete (considers and rejects alternatives: Conjoint, Usage-Based, Penetration/Skimming). Assumptions table with confidence levels and mitigations. Distinguishes facts from estimates. 5-candidate value metric evaluation with systematic 3-test scoring. References specific framework sources throughout. |
| **Total** | **25/25** | |

**Δ Test Case 1: +11 points (14 → 25)**

---

## Test Case 2: Competitive Response (DoorDash cloud kitchens)

**Prompt:** 200 kitchens, 5 cities, DoorDash entering 2 cities with 30% lower prices.

### Baseline (107 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 3 | SWOT analysis with reasonable content. 4 strategic options identified. Short/medium/long-term action plan. But SWOT is surface-level (no sub-factors, no Five Forces structure), and options are presented without game-theoretic reasoning. |
| **Judgment** | 3 | Correctly identifies that price-matching is suicidal against DoorDash's deep pockets. Good insight about multi-platform positioning. But doesn't explain WHY DoorDash's pricing is probably unsustainable (no Bertrand/predatory pricing analysis), doesn't model the interaction as a game. |
| **Accuracy** | 3 | SWOT categories are correct but generic. "Multi-platform distribution" is a good insight but arrived at intuitively, not through systematic framework application (Blue Ocean ERRC). No game theory despite this being a textbook entry deterrence scenario. |
| **Actionability** | 4 | Best dimension — has clear short/medium/long-term timeline with specific actions. Key metrics to watch. Risk assessment. Partnership conversations with specific counterparties (Uber Eats, Grubhub). |
| **Rigor** | 2 | No MECE verification. No uncertainty flagging. No explicit framework selection (just uses SWOT implicitly). No assumptions stated. "Analysis based on general competitive strategy principles" — the analysis knows it lacks rigor. |
| **Total** | **15/25** | |

### Skill-On (338 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 5 | Diagnoses as Prescriptive + Predictive. VRIO analysis of company's resources. Five Forces assessment of cloud kitchen industry. 5 game theory sub-models applied: Bertrand (price war → marginal cost = mutual destruction), Entry Deterrence (credible commitment + limit pricing), War of Attrition (exit rules), Stackelberg (first-mover), Repeated Games/Folk Theorem (long-term cooperation). Blue Ocean ERRC grid. Customer segmentation by value driver. |
| **Judgment** | 5 | "Do NOT match DoorDash's prices" backed by Bertrand competition analysis (even 2 firms → marginal cost pricing → zero profit for both). Identifies DoorDash's demand-side control as the VRIO-inimitable advantage. Prescribes a credible commitment strategy (lock up partners with improved contracts BEFORE DoorDash approaches them). Sets an explicit loss budget with exit trigger — a critical insight most analyses miss. Blue Ocean "Multi-Platform Kitchen" positioned as structurally impossible for DoorDash to match. |
| **Accuracy** | 5 | Every game theory model applied correctly. Bertrand equilibrium (price competition → marginal cost) is textbook accurate. Entry Deterrence's "credible threat" condition properly explained. War of Attrition's key dynamic correctly applied with exit rule. VRIO criteria properly assessed per resource. Blue Ocean ERRC grid logically consistent. |
| **Actionability** | 5 | "Three Things to Do Monday Morning" section — 3 concrete actions with specific scope. Phased 0-30/30-90/90-180/180+ day plan. Specific contract terms. Decision triggers for retreat. |
| **Rigor** | 5 | Explicit framework selection with justification (Adversarial combination pattern). MECE customer segmentation (price-sensitive / quality-sensitive / platform-diverse). Uncertainty handled through War of Attrition exit rule. Multiple frameworks cross-validated. |
| **Total** | **25/25** | |

**Δ Test Case 2: +10 points (15 → 25)**

---

## Test Case 3: Kotter vs ADKAR (Meta-Question)

**Prompt:** When to use Kotter vs ADKAR? Decision framework for choosing.

### Baseline (97 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 3 | Correctly lists all 8 Kotter steps and 5 ADKAR stages. Comparison table with 9 dimensions. Mapping table. But no sub-factor depth — Kotter's steps listed without explaining what makes Step 1 the most critical or what "barrier point" means in ADKAR. |
| **Judgment** | 3 | Correctly identifies org-level vs individual-level distinction. Good recommendation to combine both. But the "when to use" lists are descriptive, not decision-criteria. |
| **Accuracy** | 4 | Frameworks described accurately. Mapping between Kotter steps and ADKAR stages is correct. No factual errors. |
| **Actionability** | 2 | The recommendation is generic: "start with Kotter, layer ADKAR." No worked example. No barrier-point analysis template. No WIIFM design. No decision flowchart. |
| **Rigor** | 2 | No boundary conditions (when each fails). Common pitfalls are surface-level. No Lewin mapping as theoretical foundation. No supplementary frameworks referenced. |
| **Total** | **14/25** | |

### Skill-On (238 lines)

| Dimension | Score | Rationale |
|-----------|:-----:|-----------|
| **Depth** | 5 | 10-dimension comparison table including origin, mechanism, updated model (2014 dual operating system). 6 failure modes per framework. 5 common mistakes per framework with explanation. ADKAR barrier-point worked example with scoring table. WIIFM design per role. Lewin mapping. |
| **Judgment** | 5 | Concrete wrong-tool-selection example (repeating Kotter Step 4 when ADKAR Desire is the barrier). "90% of enterprise training fails because A and D are skipped." Decision flowchart with concrete branches, not just descriptions. |
| **Accuracy** | 5 | All framework details match reference. Kotter 1996 vs 2014 distinguished. ADKAR barrier-point methodology correctly described. Lewin's core insight correctly attributed. Historical context accurate. |
| **Actionability** | 5 | Decision flowchart with branching logic. Barrier-point scoring table with 4 examples. WIIFM table with 5 roles. 5-question quick reference checklist. Worked example with parallel Kotter + ADKAR execution. |
| **Rigor** | 4 | Comprehensive boundary conditions. Lewin mapping provides theoretical grounding. Supplementary frameworks referenced. However, doesn't explicitly flag assumptions (less critical for meta-question). |
| **Total** | **24/25** | |

**Δ Test Case 3: +10 points (14 → 24)**

---

## Overall Results

| Test Case | Baseline | Skill-On | Delta | % Improvement |
|-----------|:--------:|:--------:|:-----:|:-------------:|
| TC1: Pricing | 14 | 25 | **+11** | +79% |
| TC2: Competitive | 15 | 25 | **+10** | +67% |
| TC3: Meta-Question | 14 | 24 | **+10** | +71% |
| **Total** | **43/75** | **74/75** | **+31** | **+72%** |

### Score Distribution by Dimension

| Dimension | Baseline Avg | Skill-On Avg | Delta |
|-----------|:----------:|:----------:|:-----:|
| Depth | 3.0 | 5.0 | +2.0 |
| Judgment | 3.0 | 5.0 | +2.0 |
| Accuracy | 3.3 | 5.0 | +1.7 |
| Actionability | 3.0 | 5.0 | +2.0 |
| Rigor | 2.0 | 4.7 | +2.7 |

---

## Key Findings

1. **Rigor is the biggest gap** (Δ 2.7) — Baseline analyses lack framework terminology, don't flag assumptions, don't verify MECE, and don't consider alternatives. The skill's reference library and 5-step process force systematic rigor.

2. **Depth and Judgment tie for second** (Δ 2.0) — Baseline analyses name frameworks but don't apply sub-factors. The skill reads full references before applying, which produces sub-factor-level analysis (e.g., L/F/K classification, Bertrand equilibrium, barrier-point analysis) that transforms surface-level structure into actual judgment.

3. **Accuracy improves through reference reading** (Δ 1.7) — Baseline makes errors like gating SSO behind enterprise (TC1) or omitting game theory from a textbook game theory scenario (TC2). The skill's references catch these because they include "Common Mistakes" and "When NOT to use" sections.

4. **The SSO/Killer insight is the clearest single proof point** — Baseline TC1 puts SSO in Enterprise tier (a costly mistake). Skill-on TC1 correctly flags it as a Killer feature that must be free in all tiers. This one insight could be worth more than the skill's entire install time.

5. **Game Theory is the skill's biggest unique contribution** — TC2 Baseline uses SWOT (generic). Skill-on uses 5 game theory sub-models (Bertrand, Entry Deterrence, War of Attrition, Stackelberg, Repeated Games). This depth is simply not available without the reference library.

---

## Verdict

**The skill produces consultant-grade analysis. Without the skill, the same model produces competent but generic business advice.**

The 72% improvement is driven by three mechanisms:
1. **Reference reading** forces depth beyond what general knowledge provides
2. **The 5-step process** (diagnose → select → apply → combine → meta) prevents the most common failure: jumping straight to recommendations without systematic diagnosis
3. **Anti-patterns and "When NOT to use"** sections catch errors that general knowledge misses (SSO/Killer, using SWOT when game theory is needed, training without addressing Desire)
