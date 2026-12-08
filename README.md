# Strategic Analysis Frameworks

> **100+ battle-tested consulting & strategy frameworks** organized into 14 categories — from MECE to Game Theory, Porter to Pricing, Mental Models to Management Theory. An AI agent skill that doesn't just list frameworks — it **diagnoses your problem, recommends the right framework, applies it rigorously, and combines multiple frameworks** into actionable analysis.

[![Frameworks](https://img.shields.io/badge/frameworks-100%2B-blue)](#framework-index)
[![Categories](https://img.shields.io/badge/categories-14-green)](#categories)
[![Game Theory Models](https://img.shields.io/badge/game%20theory-32%20models-orange)](#11-game-theory)
[![Management Theories](https://img.shields.io/badge/management-30%2B%20theories-purple)](#13-management--organization-theory)
[![Eval Score](https://img.shields.io/badge/eval-74%2F75%20(%2B72%25%20vs%20baseline)-red)](#evaluation-baseline-vs-skill-on)
[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)

**Compatible with:** Claude Code &middot; GitHub Copilot &middot; Codex &middot; Cursor &middot; Gemini CLI &middot; Any [agentskills.io](https://agentskills.io)-compatible agent

[English](#) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

---

## The Problem

You know MECE. You've heard of Five Forces. You can name-drop JTBD in a meeting.

But when it's 11 PM and you're building a pricing proposal due tomorrow — can you actually *apply* Monetizing Innovation's 9 rules? Do you remember the difference between Leader/Filler/Killer features? Can you explain when Bertrand competition matters instead of Cournot?

**Most people can't.** And most AI tools make it worse:

> *"Here's a SWOT analysis: Strengths — you have a good team. Weaknesses — competition exists."*

That's not analysis. That's a template with blanks filled in. You'd be embarrassed to show it to a client. You'd be embarrassed to show it to yourself.

**The gap isn't knowing framework names. It's knowing how to actually use them** — the sub-factors, the judgment criteria, the common mistakes, the "when NOT to use this" that separates real analysis from decoration.

---

## What This Skill Does

It gives your AI agent a **consultant's reference library** — not framework summaries, but the depth a senior analyst would need to do real work:

- **Every framework** has: What / When / When NOT / Sub-factors / Judgment Criteria / Examples / Common Mistakes
- **Active 5-step process** that diagnoses your problem before recommending a framework
- **Decision tree** so you don't just pick whatever you used last time
- **Combination patterns** for real problems that need multiple frameworks
- **Anti-patterns** that catch shallow analysis before it ships

### How it's different

| | Others | This Skill |
|--|--------|------------|
| **Depth** | 1 paragraph per framework | Full sub-factors, criteria, examples, common mistakes |
| **Framework count** | 5–50 | **100+** across 14 categories |
| **Game theory** | 0–3 models | **32 models** with payoff matrices |
| **Process** | "Here's a list" | **Diagnose → Select → Apply → Combine → Meta** |
| **Judgment** | Structure only | **"So what" required** — framework is skeleton, judgment is flesh |
| **Pricing** | Basic | **Monetizing Innovation 9 rules + L/F/K + G/B/B + WTP + behavioral** |
| **Failure prevention** | None | **Anti-patterns + "when NOT to use" for every framework** |
| **Language** | English only | **Bilingual (English + Traditional Chinese)** |

### The 5-Step Process

```
Step 0: Load Knowledge     — Two modes: quick (index only) or full (index + reference)
Step 1: Problem Diagnosis  — Classify the problem type before choosing a framework
Step 2: Framework Selection — Decision tree + multi-framework conflict resolution
Step 3: Rigorous Application — MECE check, judgment (not just structure), flag uncertainty
Step 4: Combine & Narrate — Funnel, Diagnosis-Prescription, Temporal, or Adversarial patterns
Step 5: Meta-Knowledge    — Compare frameworks, explain trade-offs, answer "which framework when?"
```

---

## Quick Start

### Skills CLI

```bash
npx skills add DforDennies/strategic-analysis --global
```

### Manual Install (Claude Code)

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp -R strategic-analysis ~/.claude/skills/strategic-analysis
```

### Manual Install (OpenAI Codex)

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp strategic-analysis/AGENTS.md your-project/AGENTS.md
cp -R strategic-analysis/references your-project/.agents/references
```

### Manual Install (Cross-runtime)

```bash
cp -R strategic-analysis ~/.agents/skills/strategic-analysis
```

### Invoke

```text
Use strategic-analysis to analyze this market entry decision.
Use strategic-analysis to compare Porter's Five Forces vs Game Theory for this competitive situation.
Use strategic-analysis to design a pricing strategy for our SaaS product.
```

---

## Categories

### 14 Deep Reference Files

Each reference file contains **not just definitions**, but:
- **What** — Full definition with historical context and origin
- **When** — Specific conditions where the framework applies (and where it doesn't)
- **How** — Detailed sub-factors, scoring criteria, step-by-step process
- **Example** — Real business cases, not toy examples
- **Common Mistakes** — What goes wrong and how to avoid it

| # | Category | Frameworks | Reference |
|---|----------|------------|-----------|
| 01 | **Problem Decomposition** | MECE, Issue Tree, Hypothesis Tree, 5 Whys, First Principles, Fishbone/RCA, Scenario Planning, Pre-Mortem | [01-problem-decomposition.md](references/01-problem-decomposition.md) |
| 02 | **Strategic Analysis** | SWOT, Porter's Five Forces (detailed sub-factors per force), PESTEL, BCG, GE-McKinsey, Ansoff, VRIO, Blue Ocean (ERRC), Generic Strategies, 7S, Value Chain | [02-strategic-analysis.md](references/02-strategic-analysis.md) |
| 03 | **Prioritization & Decision** | RICE, ICE, MoSCoW, Kano, Value/Complexity, Eisenhower, Decision Matrix, WSJF, Opportunity Scoring, Stack Ranking | [03-prioritization.md](references/03-prioritization.md) |
| 04 | **Pricing & Monetization** | Monetizing Innovation (9 Rules), WTP, Good/Better/Best, Leader/Filler/Killer, 5 Monetization Models, Van Westendorp, Conjoint Analysis, Price Elasticity, Penetration vs Skimming | [04-pricing-monetization.md](references/04-pricing-monetization.md) |
| 05 | **Customer & Innovation** | JTBD, ODI, Design Thinking, Lean Startup, Customer Journey Map, Empathy Map, Value Proposition Canvas, Business Model Canvas, Design Sprint | [05-customer-innovation.md](references/05-customer-innovation.md) |
| 06 | **Growth & Metrics** | AARRR, North Star, OMTM, OKR, Flywheel, Unit Economics, Cohort Analysis, LTV/CAC, Viral Coefficient, NRR, Sean Ellis Test | [06-growth-metrics.md](references/06-growth-metrics.md) |
| 07 | **Communication** | Pyramid Principle, SCQA, Past/Present/Future, So What/Why So, Minto Grouping, Hero's Journey, Data Storytelling, Monroe's Motivated Sequence, SBI Feedback | [07-communication.md](references/07-communication.md) |
| 08 | **Change Management** | Kotter 8 Steps, ADKAR, Lewin, Force Field, Adoption Curve, Bridges Transition, Kubler-Ross Change Curve, Nudge for Orgs | [08-change-management.md](references/08-change-management.md) |
| 09 | **Negotiation** | BATNA, ZOPA, Anchoring, Harvard Principled Negotiation, Concession Strategy, SPIN Selling, Challenger Sale, Thomas-Kilmann Styles | [09-negotiation.md](references/09-negotiation.md) |
| 10 | **Financial Analysis** | ROI, NPV/IRR, Payback, TCO, Sensitivity Analysis, Unit Economics, Break-Even, Contribution Margin, Real Options, Monte Carlo | [10-financial-analysis.md](references/10-financial-analysis.md) |
| 11 | **Game Theory** | **32 models** — Prisoner's Dilemma, Chicken, Stag Hunt, Battle of Sexes, Cournot, Bertrand, Stackelberg, Signaling, Screening, Moral Hazard, Adverse Selection, Mechanism Design, Tit-for-Tat, Backward Induction, Bayesian Games, Evolutionary GT, Repeated Games, Bargaining, War of Attrition, Winner's Curse, Coopetition, and more | [11-game-theory.md](references/11-game-theory.md) |
| 12 | **Mental Models & Biases** | Munger's Latticework, Inversion, Circle of Competence, Second-Order Thinking, Prospect Theory, Loss Aversion, Sunk Cost, Black Swan/Antifragile, Regret Minimization, Chesterton's Fence, Nudge Theory, 20+ cognitive biases | [12-mental-models.md](references/12-mental-models.md) |
| 13 | **Management & Org Theory** | **30+ theories** — Agency, TCE, RBV, Dynamic Capabilities, PDCA, Six Sigma, Lean, Pareto, TOC, BSC, Maslow, Herzberg, SDT, Mintzberg, Conway's Law, Senge, Disruptive Innovation, Situational Leadership, Three Horizons, and more | [13-management-theory.md](references/13-management-theory.md) |
| 14 | **2x2 Matrix Catalog** | 15+ classic matrices (BCG, Eisenhower, Value/Complexity, Power-Interest, Johari, Wardley, Kraljic, RACI, Skill-Will) + DIY Matrix Builder | [14-matrices.md](references/14-matrices.md) |

---

## What Makes the Game Theory Section Special

Most AI skills mention "game theory" and stop at Prisoner's Dilemma. We cover **32 models** with:

- **Payoff matrices** for every classic game
- **Business application** for each model (not just academic)
- **Comparison table** to choose the right model
- **Strategic implications** — what does each equilibrium mean for your business?

```
Classic Games: Prisoner's Dilemma, Chicken, Stag Hunt, Battle of Sexes, Coordination
Industrial Organization: Cournot, Bertrand, Stackelberg, Hotelling, Entry Deterrence
Information Economics: Signaling, Screening, Moral Hazard, Adverse Selection
Mechanism Design: Mechanism Design, Auction Theory, Matching Markets
Dynamic Games: Tit-for-Tat, Backward Induction, Repeated Games, Folk Theorem
Advanced: Bayesian Games, Evolutionary GT, Bargaining, War of Attrition,
           Public Goods, Winner's Curse, Coopetition
```

---

## Framework Selection Guide

Don't know which framework to use? The skill's built-in decision tree helps:

```
Your problem type?
│
├─ Diagnostic (Why?)
│  ├─ Obvious symptoms, need root cause → 5 Whys → Fishbone
│  ├─ Complex, needs structured breakdown → Issue Tree
│  └─ Current approach fundamentally wrong? → First Principles
│
├─ Prescriptive (What to do?)
│  ├─ Multiple options to choose from → Decision Matrix / 2x2
│  ├─ Need strategic response → Porter's Five Forces / Game Theory
│  ├─ Pricing or packaging → Monetizing Innovation / G-B-B
│  ├─ Org change → Kotter / ADKAR
│  └─ Negotiation → BATNA / Harvard Method
│
├─ Evaluative (How good?)
│  ├─ Market/industry → Five Forces / PESTEL
│  ├─ Company position → SWOT / VRIO
│  ├─ Product portfolio → BCG / GE-McKinsey
│  ├─ Financial viability → ROI / NPV / IRR
│  └─ Customer needs → JTBD / Kano
│
├─ Predictive (What will happen?)
│  ├─ Competitive dynamics → Game Theory
│  ├─ Technology adoption → Diffusion / S-Curve
│  └─ Market evolution → Evolutionary GT / Three Horizons
│
├─ Prioritization (What first?)
│  ├─ Have quantitative data → RICE
│  ├─ Quick qualitative → Value/Complexity / ICE
│  ├─ Fixed deadline, need trade-offs → MoSCoW
│  └─ Personal/team tasks → Eisenhower
│
└─ Communication (How to present?)
   ├─ Executive recommendation → Pyramid Principle
   ├─ Persuade to change → SCQA
   └─ Build consensus → Past/Present/Future narrative
```

---

## Multi-Framework Combinations

Real problems need multiple frameworks. The skill teaches 4 combination patterns:

### Funnel (Broad → Narrow)
```
Five Forces (industry scan) → SWOT (self-assessment) → Blue Ocean (find whitespace) → RICE (prioritize actions)
```

### Diagnosis → Prescription
```
5 Whys / Fishbone (find root cause) → Decision Matrix (compare solutions) → Kotter (plan execution)
```

### Temporal (Past → Present → Future)
```
Past (benchmarking) → Present (gap analysis, MECE) → Future (roadmap with MECE paths)
```

### Adversarial (Us vs. Them)
```
Our strengths (VRIO) → Their position (Five Forces) → Interaction (Game Theory) → Strategy (Blue Ocean / Coopetition)
```

---

## Live Examples

See the full 5-step analysis in action — these are actual skill outputs, not descriptions.

### Example 1: SaaS Pricing Strategy

> **Input:** "Design a pricing strategy for an enterprise compliance monitoring SaaS."

| Step | What happened |
|------|--------------|
| **Diagnose** | Prescriptive problem — flat pricing doesn't match how different customers perceive value |
| **Select** | Monetizing Innovation (Rules 1-4) + G/B/B + L/F/K + WTP + BATNA/ZOPA |
| **Apply** | Classified 9 features as Leader/Filler/Killer → designed 3-tier structure → selected per-seat as value metric |
| **Combine** | L/F/K → G/B/B tiers → WTP validation → ROI Calculator → negotiation guardrails |

**Key insight from the analysis:**

> SSO/SAML is a **Killer** — enterprise buyers expect it included. Charging for SSO at any tier will lose deals. This single classification decision changes the entire tier design.

| Tier | Seats | Price/seat/mo | Key differentiator |
|------|-------|--------------|-------------------|
| **Starter** | 1–100 | $12 | Core dashboard + alerts |
| **Business** | 101–500 | $18 | Custom policies + multi-platform |
| **Enterprise** | 500+ | $25 | Real-time streaming + dedicated CSM + SLA |

> [**Full analysis →**](examples/example-saas-pricing.md)

### Example 2: Japan Market Entry

> **Input:** "Should a Singapore B2B analytics company enter the Japanese enterprise market?"

| Step | What happened |
|------|--------------|
| **Diagnose** | Prescriptive + Predictive — what entry mode + how will incumbents respond? |
| **Select** | PESTEL → Five Forces → Game Theory (Entry Deterrence) → VRIO → Blue Ocean |
| **Apply** | Japan macro scan → BI market competitive intensity → Stackelberg entry model → honest resource assessment |
| **Combine** | Adversarial pattern: Our VRIO → Their Five Forces → Interaction model → Blue Ocean strategy |

**Key insight from the analysis:**

> Incumbents (Tableau, Power BI) are unlikely to retaliate against a niche entrant focused on Japanese-language compliance analytics — the market segment is too small to trigger a price war. This changes the entry from "dangerous" to "viable if localized."

> [**Full analysis →**](examples/example-market-entry.md)

---

## Evaluation: Baseline vs Skill-On

We ran a blind A/B evaluation: 3 test cases, each answered once by Claude without the skill (baseline) and once with the skill loaded (skill-on). Scored on 5 dimensions (Depth, Judgment, Accuracy, Actionability, Rigor) × 5 points each = 25 max per test case.

| Test Case | Baseline | Skill-On | Improvement |
|-----------|:--------:|:--------:|:-----------:|
| **SaaS Pricing Strategy** — Design a pricing model for a compliance SaaS with flat $500/mo pricing | 14/25 | **25/25** | +79% |
| **Competitive Response** — Respond to DoorDash launching cloud kitchens at 30% lower prices | 15/25 | **25/25** | +67% |
| **Framework Meta-Question** — When to use Kotter vs ADKAR for change management | 14/25 | **24/25** | +71% |
| **Total** | **43/75** | **74/75** | **+72%** |

### What Changed

| Dimension | Baseline Pattern | Skill-On Pattern |
|-----------|-----------------|------------------|
| **Depth** | Names frameworks, doesn't apply sub-factors | Full sub-factor analysis with judgment per factor |
| **Judgment** | Generic conclusions ("differentiate on value") | Sharp, problem-specific insights ("SSO is a Killer — charging destroys the deal with the exact stakeholder who champions your product") |
| **Accuracy** | Correct but surface-level | Correct with nuance, boundary conditions, and "when NOT to use" |
| **Actionability** | General recommendations | Specific action plans with owners, timelines, and negotiation guardrails |
| **Rigor** | No uncertainty flagging | MECE verified, assumptions flagged with confidence levels, alternatives evaluated |

> Full evaluation outputs: [`eval/`](eval/) directory — 3 baseline + 3 skill-on + judge scoring

---

## Repository Layout

```
strategic-analysis/
├── SKILL.md                           # Main skill — Claude Code / agentskills.io
├── AGENTS.md                          # OpenAI Codex version
├── references/
│   ├── 00-index.md                    # Quick-reference index (bilingual, ~190 lines)
│   ├── 01-problem-decomposition.md    # MECE, Issue Tree, 5 Whys, First Principles, Fishbone
│   ├── 02-strategic-analysis.md       # SWOT, Five Forces, PESTEL, BCG, Ansoff, Blue Ocean, 7S
│   ├── 03-prioritization.md           # RICE, ICE, MoSCoW, Kano, Value/Complexity, WSJF
│   ├── 04-pricing-monetization.md     # Monetizing Innovation, WTP, G/B/B, L/F/K
│   ├── 05-customer-innovation.md      # JTBD, ODI, Design Thinking, Lean Startup, VPC, BMC
│   ├── 06-growth-metrics.md           # AARRR, North Star, Cohort, LTV/CAC, NRR
│   ├── 07-communication.md            # Pyramid Principle, SCQA, Data Storytelling
│   ├── 08-change-management.md        # Kotter, ADKAR, Lewin, Bridges, Kubler-Ross
│   ├── 09-negotiation.md              # BATNA, ZOPA, Harvard, SPIN Selling, Challenger Sale
│   ├── 10-financial-analysis.md       # ROI, NPV/IRR, TCO, Real Options, Monte Carlo
│   ├── 11-game-theory.md              # 32 models with payoff matrices
│   ├── 12-mental-models.md            # Munger's Latticework, 20+ biases, Taleb, Kahneman
│   ├── 13-management-theory.md        # 30+ theories across 8 sub-categories
│   ├── 14-matrices.md                 # 15+ 2×2 matrices + DIY guide
│   └── en/                            # English versions of all 14 references
│       ├── 01-problem-decomposition.md
│       ├── ...
│       └── 14-matrices.md
├── examples/
│   ├── example-saas-pricing.md        # Full 5-step pricing analysis
│   └── example-market-entry.md        # Full 5-step market entry analysis
├── .github/                           # Issue templates, PR template
├── CONTRIBUTING.md                    # How to add frameworks
├── README.md                          # English
├── README.zh-TW.md                    # 繁體中文
├── README.ja.md                       # 日本語
└── LICENSE                            # MIT
```

---

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Every framework entry must include **What / When / How / Example / Common Mistakes**.

---

## Acknowledgments

This skill draws on decades of management consulting, strategy, and economics literature. Key sources include:

- **McKinsey & Company** — MECE, Issue Trees, Pyramid Principle
- **Michael Porter** — Five Forces, Generic Strategies, Value Chain
- **Barbara Minto** — The Pyramid Principle
- **Clayton Christensen** — JTBD, Disruptive Innovation
- **Ramanujam & Tacke** — Monetizing Innovation
- **Daniel Kahneman** — Prospect Theory, cognitive biases
- **Charlie Munger** — Mental Models latticework
- **Nassim Taleb** — Black Swan, Antifragile
- **John Nash, John von Neumann** — Game Theory foundations
- **Peter Senge** — The Fifth Discipline, Systems Thinking
- **Henry Mintzberg** — Organization structures
- **W. Chan Kim & Renee Mauborgne** — Blue Ocean Strategy
- And many more practitioners and academics

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <b>Stop using frameworks you half-understand. Start analyzing with depth.</b><br>
  <sub>If this helped your thinking, a star helps others find it.</sub>
</p>
