# Financial Analysis Frameworks

---

## ROI — Return on Investment

**What:** The simplest and most widely used metric for evaluating investment returns.

**Formula:**
```
ROI = (Net Gain - Investment Cost) / Investment Cost × 100%
```

**When:** Quickly comparing returns across different investment options, or justifying a specific expenditure to leadership.

**Example:**
```
Invest $150K in a compliance automation platform
Expected annual savings: $60K labor + $40K avoided regulatory fines = $100K/year

ROI = (100 - 150) / 150 = -33% (Year 1)
ROI = (200 - 150) / 150 = +33% (Cumulative Year 2)
```

**Strengths:** Intuitive, easy to communicate, comparable across projects.
**Weaknesses:** Ignores time value of money, ignores risk, easily inflated.

**Common Mistakes:**
- Counting only tangible benefits while ignoring intangible ones (risk reduction, brand value)
- Not accounting for hidden costs (staff time, opportunity costs, maintenance)
- Comparing ROI figures across different time horizons without adjustment

---

## NPV — Net Present Value & IRR

**What:** NPV discounts future cash flows to present value, calculating what an investment is "worth today." IRR (Internal Rate of Return) is the discount rate that makes NPV = 0.

**Formula:**
```
NPV = Σ [CFₜ / (1 + r)ᵗ] - Initial Investment

Where:
  CFₜ = Cash flow in period t
  r = Discount rate (typically WACC or company-required rate of return)
  t = Period number
```

**When:** Comparing long-term investment options, major capital expenditure decisions. More rigorous than ROI because it accounts for time value of money.

**Decision Rules:**
- NPV > 0 → Worth investing
- NPV < 0 → Not worth it
- Multiple options → Choose the highest NPV
- IRR > hurdle rate → Worth investing

**How to Choose the Discount Rate:**

| Scenario | Discount Rate Source | Typical Range |
|----------|---------------------|---------------|
| Large-company capex | WACC (Weighted Average Cost of Capital) | 7-12% |
| Startup / VC investment | Target IRR | 25-40% |
| Government public investment | Social discount rate | 3-7% |
| Internal project evaluation | Company hurdle rate | 10-15% |

**WACC (Simplified):**
```
WACC = (E/V × Re) + (D/V × Rd × (1-T))

E = Market value of equity, D = Market value of debt, V = E + D
Re = Cost of equity, Rd = Cost of debt, T = Tax rate
```

**Worked Example (with discount rate selection):**
```
Invest $150K in an AI compliance platform, expected annual net benefit of $80K for 3 years
Company WACC = 10%, but AI projects carry higher risk → add 5% risk premium → discount rate 15%

At 10%:
NPV = 80/1.1 + 80/1.21 + 80/1.331 - 150
    = 72.7 + 66.1 + 60.1 - 150 = +$48.9K ✅

At 15%:
NPV = 80/1.15 + 80/1.3225 + 80/1.5209 - 150
    = 69.6 + 60.5 + 52.6 - 150 = +$32.7K ✅

At 25% (startup-level risk):
NPV = 80/1.25 + 80/1.5625 + 80/1.9531 - 150
    = 64.0 + 51.2 + 41.0 - 150 = +$6.2K (marginal)

→ IRR ≈ 27% (NPV = 0 at this discount rate)
```

**NPV vs IRR Conflicts:**
- In mutually exclusive projects, NPV and IRR may rank options differently → **always defer to NPV**
- IRR assumes intermediate cash flows are reinvested at the IRR (unrealistic); NPV assumes reinvestment at WACC (reasonable)

**Common Mistakes:**
- Wrong discount rate (too low → overestimate NPV; too high → reject good projects)
- Looking only at IRR without NPV (IRR can have multiple solutions with non-conventional cash flows)
- Over-optimistic future cash flow projections (should pair with sensitivity analysis)
- Mixing nominal cash flows with real discount rates (or vice versa) → inflation treatment must be consistent

---

## Payback Period

**What:** How long it takes to recoup the initial investment.

**Formula:**
```
Simple Payback = Initial Investment / Annual Cash Flow

Discounted Payback: Same approach but using discounted cash flows
```

**When:** Cash-flow-constrained situations requiring fast payback. One of the metrics CFOs and finance teams care about most.

**Benchmarks:**
- SaaS products: ≤ 12 months (healthy), > 18 months (cash flow pressure)
- Capital expenditure: 2-5 years typical, varies by industry
- CAC Payback = CAC / (Monthly Revenue × Gross Margin)

**Example:**
```
Invest $150K in a compliance platform, monthly benefit $10K:
Payback = 150 / 10 = 15 months

With discounting (10%):
Payback ≈ 17 months
```

**Common Mistakes:**
- Using only Simple Payback, ignoring Discounted (misses time value)
- Short Payback but negative NPV (fast payback but low total return)
- Rejecting projects solely for long Payback (some investments have long payback but high NPV)

---

## TCO — Total Cost of Ownership

**What:** The complete cost of a decision across its entire lifecycle, including both explicit and hidden costs.

**When:** Comparing "buy vs. lease," "build vs. outsource," or "Option A vs. Option B" on true cost.

**Structure:**
```
TCO = Acquisition Cost + Operating Cost + Maintenance Cost + Exit Cost

Acquisition: Purchase/build/implementation/training
Operating: Staff/licensing/infrastructure/consumables
Maintenance: Updates/fixes/support contracts
Exit: Migration/data conversion/contract termination
```

**Example (ChatGPT Enterprise vs. Build In-House):**
```
ChatGPT Enterprise TCO (3 years, 500 seats):
  Licensing: $35 × 500 × 36 = $630K
  Implementation: $50K
  Governance & compliance: $80K
  = $760K

Build In-House TCO (3 years):
  Infrastructure: $200K/yr × 3 = $600K
  Development team: $300K/yr × 3 = $900K
  Maintenance: $100K/yr × 3 = $300K
  = $1.8M
```

**Common Mistakes:**
- Looking only at purchase price, not operating costs (tip of the iceberg)
- Ignoring hidden costs (staff training, productivity loss, opportunity cost)
- Comparing options across different time spans
- Forgetting exit costs (migration costs when switching systems)

---

## Sensitivity Analysis

**What:** Changing one input variable at a time to observe how outputs (NPV, ROI, Payback) shift. Identifies which assumptions have the greatest impact on conclusions.

**When:** After any financial model is built, and when presenting risk to decision-makers.

**How:**
1. Identify all key assumptions (growth rate, discount rate, pricing, customer count, etc.)
2. Set Base / Optimistic / Pessimistic scenarios for each assumption
3. Change one variable at a time, observe the result
4. Find the most sensitive variables (= riskiest assumptions)

**Output Example:**

| Variable | Pessimistic | Base | Optimistic |
|----------|-------------|------|-----------|
| Customer count | 5 | 10 | 20 |
| NPV | -$50K | +$49K | +$200K |
| Payback | 24 months | 15 months | 8 months |

→ Conclusion: Customer count is the most sensitive variable — below 7 customers, the project loses money.

**Advanced:** Tornado diagrams rank all variables' sensitivity on a single chart; the widest bar = most sensitive variable.

**Common Mistakes:**
- Running only the Base case (not showing risk → leadership won't buy in)
- Changing multiple variables simultaneously (can't isolate which variable caused the change)
- Setting scenario ranges too narrow (±5% is usually insufficient — use realistic worst cases)

---

## Unit Economics

**What:** Revenue and cost structure analyzed at the level of a single customer or unit.

**Core Formulas:**

### LTV (Customer Lifetime Value)
```
LTV = ARPU × Gross Margin × (1 / Monthly Churn Rate)

Simplified: LTV = ARPU × Gross Margin × Avg Customer Lifetime (months)
```

### CAC (Customer Acquisition Cost)
```
CAC = (Marketing Spend + Sales Spend + Tool Costs) / New Customers Acquired
```

### SaaS-Specific Metrics

| Metric | Formula | Benchmark | Description |
|--------|---------|-----------|-------------|
| **MRR** | Monthly Recurring Revenue | — | SaaS lifeblood; New + Expansion - Contraction - Churn |
| **ARR** | MRR × 12 | — | Annualized MRR; the metric investors look at most |
| **LTV:CAC** | LTV / CAC | ≥ 3:1 | Below 1:1 means losses; > 5:1 may signal underinvestment |
| **CAC Payback** | CAC / (Monthly Rev × GM) | ≤ 12 months | Months to recoup acquisition cost |
| **Gross Margin** | (Revenue - COGS) / Revenue | SaaS ≥ 70% | COGS includes hosting, support |
| **Monthly Churn** | Lost customers / Starting customers | < 2% | Logo churn |
| **Revenue Churn** | Lost MRR / Starting MRR | < 1% | More important than logo churn |
| **NRR** | (Starting + Expansion - Churn - Downgrades) / Starting | > 100% | Gold standard; > 120% = world-class |
| **Rule of 40** | Revenue Growth % + Profit Margin % | ≥ 40 | SaaS efficiency balance metric |
| **Burn Multiple** | Net Burn / Net New ARR | < 2x | How much ARR each $1 burned generates |
| **Magic Number** | QoQ Net New ARR / Prior Q S&M Spend | > 0.75 | Sales efficiency indicator |

### Break-Even Analysis
```
Break-Even Point = Fixed Costs / (Price per Unit - Variable Cost per Unit)
                 = Fixed Costs / Contribution Margin per Unit

SaaS example:
  Fixed Cost = R&D + G&A (costs that don't scale with customer count)
  Price per Unit = ARPU
  Variable Cost per Unit = Hosting per user + Support per user + Payment processing
  
  Example: Fixed = $500K/year, ARPU = $100/month, Variable = $30/month
  Break-even = 500,000 / ((100-30) × 12) = 595 customers
```

**Common Mistakes:**
- Good LTV:CAC ratio but long Payback (ratio is magnitude, payback is speed → cash flow may not survive)
- Using overall averages that mask cohort differences (enterprise vs. SMB, organic vs. paid channels)
- Confusing logo churn with revenue churn (losing 10 small customers ≠ losing 1 enterprise customer)
- CAC that only counts media spend, not headcount (significantly underestimates true CAC)
- Break-even calculated only at unit level, not company level (unit profitable but company losing money)
- MRR and ARR — the "R" stands for Recurring: one-time fees must not be included

---

## Contribution Margin

**What:** How much revenue remains per unit after deducting **variable costs**, available to cover fixed costs and profit. More precisely focused on variable cost structure than Gross Margin.

**Formula:**
```
Contribution Margin = Revenue - Variable Costs
Contribution Margin % = (Revenue - Variable Costs) / Revenue × 100%

Per-customer CM = ARPU - Per-customer variable cost
```

**When:** Determining whether a product, customer segment, or channel is worth continued investment; short-term pricing decisions (must at minimum cover variable cost).

**Example:**
```
SaaS platform monthly fee per seat: $35
Variable costs:
  API calls (OpenAI, etc.): $8/seat/month
  Cloud hosting (per user): $3/seat/month
  Customer support (allocated): $2/seat/month
  = $13/seat/month

Contribution Margin = $35 - $13 = $22/seat/month
CM% = 22/35 = 62.9%

→ Each new seat contributes $22 toward fixed costs (R&D, G&A)
```

**vs Gross Margin:** Gross Margin uses COGS (accounting classification); Contribution Margin uses all variable costs (economic classification). CM is better suited for decision analysis.

**Common Mistakes:**
- Confusing fixed and variable costs (engineering salaries are typically fixed costs, unless project-based)
- Low CM with a plan to "make it up on volume" (unless you have strong economies of scale, more volume means more losses)
- Ignoring step costs (variable costs aren't always linear — exceeding 1,000 seats may require infrastructure upgrades)

---

## Operating Leverage

**What:** Companies with higher fixed-cost ratios see profit increase (or decrease) by a larger multiple for every 1% change in revenue. SaaS is a textbook high-operating-leverage business model.

**Formula:**
```
Degree of Operating Leverage (DOL) = Contribution Margin / Operating Income
                                   = (Revenue - Variable Costs) / (Revenue - Variable Costs - Fixed Costs)
```

**Example:**
```
SaaS Company (High Operating Leverage):
  Revenue: $10M
  Variable Costs: $2M (20%)
  Fixed Costs: $6M
  Operating Income: $2M
  DOL = ($10M - $2M) / $2M = 4x
  → 10% revenue increase → 40% profit increase (but 10% revenue drop → 40% profit drop)

Consulting Firm (Low Operating Leverage):
  Revenue: $10M
  Variable Costs: $7M (70%, mostly labor)
  Fixed Costs: $1M
  Operating Income: $2M
  DOL = ($10M - $7M) / $2M = 1.5x
  → 10% revenue increase → only 15% profit increase
```

**Strategic Implication:**
- **High OL (SaaS, platforms):** After break-even, profits grow explosively → worth running losses early to build scale
- **Low OL (consulting, outsourcing):** Stable profits but limited growth → suited for steady-state operations

---

## Working Capital Analysis

**What:** Working Capital = Current Assets - Current Liabilities. Reflects a company's short-term cash cycle capacity. The core concept is the Cash Conversion Cycle (CCC).

**Cash Conversion Cycle:**
```
CCC = DIO + DSO - DPO

DIO = Days Inventory Outstanding — how long inventory takes to sell
DSO = Days Sales Outstanding — how long after sale until cash is collected
DPO = Days Payable Outstanding — how long after receiving goods until supplier is paid
```

**Example:**
```
Manufacturing: DIO=60 + DSO=45 - DPO=30 = CCC 75 days
→ 75 days from buying materials to receiving payment → needs 75 days of working capital

SaaS: DIO=0 (no inventory) + DSO=30 (net-30 terms) - DPO=15 = CCC 15 days
→ Far less cash cycle pressure

Amazon: DIO=25 + DSO=18 - DPO=72 = CCC -29 days
→ Negative! Collects from customers before paying suppliers → growth itself generates cash
```

**When:** Evaluating short-term financial health, assessing financing needs, comparing cash flow characteristics of different business models.

**Common Mistakes:**
- Focusing only on profit while ignoring cash flow (a company can be profitable yet cash-negative → growing into bankruptcy)
- Ignoring seasonal fluctuations in CCC

---

## Monte Carlo Simulation

**What:** Uses random sampling across thousands of iterations to produce a probability distribution of outcomes. More advanced than sensitivity analysis because it varies multiple inputs simultaneously and yields **probabilities**, not single-point estimates.

**When:** Financial forecasts with multiple uncertain variables; when decision-makers need to hear "there's an X% probability of hitting the target."

**How:**
1. Identify all uncertain variables (market size, conversion rate, ARPU, churn, etc.)
2. Define a probability distribution for each variable (normal, triangular, etc.)
3. Randomly sample a value for each variable, compute one result
4. Repeat 1,000-10,000 times
5. Analyze the result distribution → median, P10/P90, probability of loss, etc.

**Output Example:**
```
3-year NPV distribution from 10,000 simulations:
  P10 (90% confidence lower bound): $20K
  P50 (median): $80K
  P90 (10% confidence upper bound): $180K
  Probability of loss (NPV < 0): 12%

→ "We have an 88% chance of not losing money, with a median NPV of $80K"
```

**Common Mistakes:**
- Assuming all variables are independent (market size and conversion rate may be correlated)
- Garbage in, garbage out (if the distribution assumptions are wrong, simulation results are meaningless)
- Presenting expected value to leadership instead of the distribution (Monte Carlo's value lies in showing the range of uncertainty)

---

## Decision Tree Analysis

**What:** Visualizes the decision process as a tree: each node is a decision (square) or chance event (circle), each branch has a probability and outcome. Uses Expected Value to select the optimal path.

**Formula:**
```
Expected Value = Σ (Probability × Outcome)
```

**Example:**
```
Should we invest in an AI Agent project?

Invest (-$150K)
├── Strong market response (60%) → $200K annual revenue × 3 years = $600K
│   └── EV = 0.6 × (600 - 150) = $270K
├── Moderate market response (30%) → $80K annual revenue × 3 years = $240K
│   └── EV = 0.3 × (240 - 150) = $27K
└── Weak market response (10%) → $20K annual revenue × 3 years = $60K
    └── EV = 0.1 × (60 - 150) = -$9K

Total EV (Invest) = 270 + 27 - 9 = $288K

Don't Invest
└── EV = $0

→ EV of investing ($288K) > EV of not investing ($0) → Invest
```

**When:** Sequential decisions with multiple decision points and chance events; when risk and opportunity need to be quantified.

**Common Mistakes:**
- Probabilities are gut-feel guesses (should be calibrated with data or expert judgment)
- Forgetting to account for variance across paths (high EV but high variance isn't necessarily good — consider the company's risk appetite)
- Decision tree too deep and complex (2-3 levels is usually sufficient)

---

## Real Options Thinking

**What:** Applies financial options theory to business decisions. Core insight: **uncertainty itself has value** — you can spend a small amount to buy the "right to decide later."

**Three Types of Real Options:**

| Option | Definition | Business Example |
|--------|-----------|-----------------|
| **Option to Wait** | Defer investment to gather more information | Don't rush to go all-in on a new market; observe competitors' results first |
| **Option to Expand** | Right to scale up after a small-scale test | Run a POC first; if successful, full rollout (phased approach) |
| **Option to Abandon** | Ability to exit midway | Monthly vs. annual contracts; leasing vs. purchasing equipment |

**When:** Highly uncertain investment decisions; evaluating "pilot first" vs. "go all-in."

**Core Formula (Intuitive Version):**
```
Project Value = NPV (if committing now) + Option Value (value of flexibility)

Option Value is higher when:
  - Greater uncertainty → higher option value
  - Longer decision window → higher option value
  - Downside risk can be capped → higher option value
```

**Example:**
```
Sign a 3-year contract immediately vs. run a 3-month pilot first:

Sign immediately: NPV = +$50K (but high commitment; $150K loss if it fails)
Pilot first: NPV = +$30K (higher certainty; only $20K loss if it fails)
  + Option Value = If pilot succeeds → full rollout NPV +$60K
                   If pilot fails → don't proceed, only $20K lost

The pilot path has higher risk-adjusted value
```

**Common Mistakes:**
- Looking only at NPV without option value (leads to premature commitment or premature abandonment)
- Assuming "waiting" is free (delay has opportunity cost — the market window may close)
- Treating everything as an option to defer (some actions cost more when delayed)

---

## Framework Selection Guide

| Decision Context | Recommended Framework |
|-----------------|----------------------|
| Should we make this investment? | NPV + Sensitivity Analysis |
| Comparing multiple options? | NPV (primary) + Payback (secondary) |
| How much will it really cost? | TCO (full lifecycle) |
| Can it scale? | Unit Economics + Operating Leverage |
| High uncertainty? | Monte Carlo + Real Options |
| Multiple chance events? | Decision Tree |
| Proving ROI to leadership? | ROI (simple version) + NPV (rigorous version) |
| SaaS health check? | Unit Economics (SaaS metrics) + Break-Even |
