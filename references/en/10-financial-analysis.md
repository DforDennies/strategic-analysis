# Financial Analysis Frameworks

---

## ROI — Return on Investment

**What:** The simplest and most commonly used metric for evaluating investment returns.

**Formula:**
```
ROI = (Net Gain - Investment Cost) / Investment Cost x 100%
```

**When:** Quick comparison of different investment options, proving to leadership that a spend is justified.

**Example:**
```
Investment in AI governance platform: $150K
Expected annual savings: labor $60K + avoided compliance penalties $40K = $100K/year
ROI = (100 - 150) / 150 = -33% (Year 1)
ROI = (200 - 150) / 150 = +33% (Cumulative Year 2)
```

**Strengths:** Intuitive, easy to communicate, comparable across options.
**Weaknesses:** Ignores time value of money, ignores risk, easily inflated.

**Common Mistakes:**
- Counting only tangible benefits while ignoring intangible ones (risk reduction, brand value)
- Not accounting for hidden costs (staff time, opportunity cost, maintenance)
- Directly comparing ROI figures across different time horizons

---

## NPV — Net Present Value & IRR

**What:** NPV discounts future cash flows to today's value, calculating what an investment is "worth right now." IRR (Internal Rate of Return) is the discount rate at which NPV = 0.

**Formula:**
```
NPV = Sum of [CF_t / (1 + r)^t] - Initial Investment

Where:
  CF_t = Cash flow in period t
  r = Discount rate (typically WACC or company hurdle rate)
  t = Period number
```

**When:** Comparing long-term investment alternatives, major capital expenditure decisions. More rigorous than ROI because it accounts for the time value of money.

**Decision Rules:**
- NPV > 0 -> Worth investing
- NPV < 0 -> Not worth it
- Comparing multiple options -> Choose the highest NPV
- IRR > hurdle rate -> Worth investing

**How to Choose the Discount Rate:**

| Context | Discount Rate Source | Typical Range |
|---------|---------------------|---------------|
| Large-cap corporate capex | WACC (Weighted Average Cost of Capital) | 7-12% |
| Startup / VC investment | Target IRR | 25-40% |
| Government public investment | Social discount rate | 3-7% |
| Internal project evaluation | Company hurdle rate | 10-15% |

**WACC Simplified:**
```
WACC = (E/V x Re) + (D/V x Rd x (1-T))

E = Market value of equity, D = Market value of debt, V = E + D
Re = Cost of equity, Rd = Cost of debt, T = Tax rate
```

**Worked Example (Including Discount Rate Selection):**
```
AI platform investment $150K, expected net benefit $80K/year for 3 years
Company WACC = 10%, but AI projects carry higher risk -> add 5% risk premium -> discount rate 15%

At 10%:
NPV = 80/1.1 + 80/1.21 + 80/1.331 - 150
    = 72.7 + 66.1 + 60.1 - 150 = +$48.9K

At 15%:
NPV = 80/1.15 + 80/1.3225 + 80/1.5209 - 150
    = 69.6 + 60.5 + 52.6 - 150 = +$32.7K

At 25% (startup-level risk):
NPV = 80/1.25 + 80/1.5625 + 80/1.9531 - 150
    = 64.0 + 51.2 + 41.0 - 150 = +$6.2K (marginal)

-> IRR ~ 27% (NPV = 0 at this discount rate)
```

**NPV vs IRR Conflict:**
- In mutually exclusive projects, NPV and IRR can produce different rankings -> **always defer to NPV**
- IRR assumes intermediate cash flows are reinvested at the IRR (unrealistic); NPV assumes reinvestment at WACC (reasonable)

**Common Mistakes:**
- Choosing the wrong discount rate (too low -> overestimates NPV; too high -> rejects good projects)
- Looking only at IRR without NPV (IRR can produce multiple solutions for non-conventional cash flows)
- Overly optimistic future cash flow projections (should pair with sensitivity analysis)
- Mixing nominal cash flows with real discount rates (or vice versa) -> inflation treatment must be consistent

---

## Payback Period

**What:** How long it takes for an investment to recoup its initial outlay.

**Formula:**
```
Simple Payback = Initial Investment / Annual Cash Flow

Discounted Payback: Same calculation but using discounted cash flows
```

**When:** Cash flow is tight and fast recoupment matters. One of the metrics CFOs and finance teams care about most.

**Benchmarks:**
- SaaS products: <= 12 months (healthy), > 18 months (cash flow strain)
- Capital expenditure: Industry-dependent, 2-5 years is typical
- CAC Payback = CAC / (Monthly Revenue x Gross Margin)

**Example:**
```
AI platform investment $150K, monthly benefit $10K:
Payback = 150 / 10 = 15 months

With discounting (10%):
Payback ~ 17 months
```

**Common Mistakes:**
- Using only Simple Payback, not Discounted (ignores time value)
- Short Payback but negative NPV (recovers fast but total return is poor)
- Rejecting a project solely because Payback is long (some investments have long paybacks but high NPV)

---

## TCO — Total Cost of Ownership

**What:** The complete cost of a decision across its entire lifecycle, including both explicit and hidden costs.

**When:** Comparing "buy vs lease," "build vs outsource," "Option A vs Option B" on their true cost basis.

**Structure:**
```
TCO = Acquisition Cost + Operating Cost + Maintenance Cost + Exit Cost

Acquisition: Procurement / build / onboarding / training
Operating: Staff / licenses / infrastructure / consumables
Maintenance: Updates / fixes / support contracts
Exit: Migration / data conversion / contract termination
```

**Example (ChatGPT Enterprise vs Self-Built — 500 Seats, 3 Years):**
```
ChatGPT Enterprise TCO (3-year, 500 seats):
  Licensing: $35 x 500 x 36 = $630K
  Onboarding: $50K
  Governance (audit platform): $80K
  = $760K

Self-Built TCO (3-year):
  Infrastructure: $200K/yr x 3 = $600K
  Development team: $300K/yr x 3 = $900K
  Maintenance: $100K/yr x 3 = $300K
  = $1.8M
```

**Common Mistakes:**
- Looking only at purchase price, not operating costs (tip of the iceberg)
- Ignoring hidden costs (staff training, productivity loss, opportunity cost)
- Comparing options over different time spans
- Forgetting exit costs (migration costs when switching systems)

---

## Sensitivity Analysis

**What:** Varies one input variable at a time and observes how the output (NPV, ROI, Payback) changes. Identifies which assumptions most affect the conclusion.

**When:** After any financial model is built; when presenting to decision-makers to illustrate risk.

**How:**
1. Identify all key assumptions (growth rate, discount rate, pricing, customer count, etc.)
2. Set Base / Optimistic / Pessimistic scenarios for each
3. Change one variable at a time, observe the result
4. Identify the most sensitive variables (= riskiest assumptions)

**Output Example:**

| Variable | Pessimistic | Base | Optimistic |
|----------|-------------|------|-----------|
| Clients | 5 | 10 | 20 |
| NPV | -$50K | +$49K | +$200K |
| Payback | 24 mo | 15 mo | 8 mo |

-> Conclusion: Client count is the most sensitive variable; below 7 clients, the project loses money.

**Advanced:** A tornado diagram ranks all variables' sensitivity on one chart; the widest bar = the most sensitive variable.

**Common Mistakes:**
- Running only the Base case (doesn't show risk -> leadership won't trust it)
- Changing multiple variables simultaneously (can't isolate which variable caused the change)
- Scenario ranges that are too narrow (+/-5% is usually insufficient — use realistic worst cases)

---

## Unit Economics

**What:** Revenue and cost structure analyzed at the level of a single customer or unit.

**Core Formulas:**

### LTV (Customer Lifetime Value)
```
LTV = ARPU x Gross Margin x (1 / Monthly Churn Rate)

Simplified: LTV = ARPU x Gross Margin x Avg Customer Lifetime (months)
```

### CAC (Customer Acquisition Cost)
```
CAC = (Marketing Spend + Sales Spend + Tool Costs) / New Customers Acquired
```

### SaaS-Specific Metrics

| Metric | Formula | Benchmark | Description |
|--------|---------|-----------|-------------|
| **MRR** | Monthly Recurring Revenue | — | SaaS lifeblood; New + Expansion - Contraction - Churn |
| **ARR** | MRR x 12 | — | Annualized MRR; the metric investors watch most |
| **LTV:CAC** | LTV / CAC | >= 3:1 | Below 1:1 means losing money; > 5:1 may signal underinvestment |
| **CAC Payback** | CAC / (Monthly Rev x GM) | <= 12 months | Months to recoup acquisition cost |
| **Gross Margin** | (Revenue - COGS) / Revenue | SaaS >= 70% | COGS includes hosting, support |
| **Monthly Churn** | Lost customers / Starting customers | < 2% | Logo churn |
| **Revenue Churn** | Lost MRR / Starting MRR | < 1% | More important than logo churn |
| **NRR** | (Starting + Expansion - Churn - Contraction) / Starting | > 100% | Gold standard; > 120% = world-class |
| **Rule of 40** | Revenue Growth % + Profit Margin % | >= 40 | SaaS efficiency balance metric |
| **Burn Multiple** | Net Burn / Net New ARR | < 2x | How much you spend to generate $1 of ARR |
| **Magic Number** | QoQ Net New ARR / Prior Q S&M Spend | > 0.75 | Sales efficiency metric |

### Break-Even Analysis
```
Break-Even Point = Fixed Costs / (Price per Unit - Variable Cost per Unit)
                 = Fixed Costs / Contribution Margin per Unit

SaaS example:
  Fixed Cost = R&D + G&A (costs that don't scale with customer count)
  Price per Unit = ARPU
  Variable Cost per Unit = Hosting per user + Support per user + Payment processing
  
  Example: Fixed = $500K/year, ARPU = $100/month, Variable = $30/month
  Break-even = 500,000 / ((100-30) x 12) = 595 customers
```

**Common Mistakes:**
- Good LTV:CAC ratio but long Payback (ratio is magnitude, payback is speed -> cash flow may not survive)
- Using company-wide averages that mask cohort differences (enterprise vs SMB, organic vs paid channels)
- Confusing logo churn with revenue churn (losing 10 small clients vs losing 1 whale are very different)
- CAC that only counts media spend and ignores headcount (drastically understates true CAC)
- Break-even calculated only at unit level, not company level (unit profitable but company unprofitable)
- Counting one-time fees in MRR or ARR (the "R" stands for Recurring)

---

## Contribution Margin

**What:** Revenue minus **variable costs** per unit, representing how much each sale contributes to covering fixed costs and generating profit. More precisely focused on variable cost structure than Gross Margin.

**Formula:**
```
Contribution Margin = Revenue - Variable Costs
Contribution Margin % = (Revenue - Variable Costs) / Revenue x 100%

Per-customer CM = ARPU - Variable cost per customer
```

**When:** Determining whether a product, customer segment, or channel is worth continued investment; short-term pricing decisions (must at minimum cover variable costs).

**Example:**
```
AI platform per-seat monthly fee: $35
Variable costs:
  API calls (OpenAI/Anthropic): $8/seat/month
  Cloud hosting (per user): $3/seat/month
  Customer support (allocated): $2/seat/month
  = $13/seat/month

Contribution Margin = $35 - $13 = $22/seat/month
CM% = 22/35 = 62.9%

-> Each additional seat contributes $22 toward covering fixed costs (R&D, G&A)
```

**vs Gross Margin:** Gross Margin uses COGS (accounting classification); Contribution Margin uses all variable costs (economic classification). CM is better suited for decision analysis.

**Common Mistakes:**
- Failing to distinguish fixed from variable costs (engineering salaries are typically fixed unless project-based)
- Low CM with a "make it up on volume" strategy (unless you have strong economies of scale, selling more just means losing more)
- Ignoring step costs (variable costs aren't always linear — exceeding 1,000 seats may require an infrastructure tier upgrade)

---

## Operating Leverage

**What:** The higher the fixed cost proportion, the more each 1% revenue increase amplifies profit growth (but declines are equally amplified on the downside). SaaS is a textbook high-operating-leverage business model.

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
  -> 10% revenue increase -> 40% profit increase (but 10% drop -> 40% profit drop)

Consulting Firm (Low Operating Leverage):
  Revenue: $10M
  Variable Costs: $7M (70%, mostly labor)
  Fixed Costs: $1M
  Operating Income: $2M
  DOL = ($10M - $7M) / $2M = 1.5x
  -> 10% revenue increase -> only 15% profit increase
```

**Strategic Implication:**
- **High OL (SaaS, platforms):** After break-even, profits grow explosively -> front-loading losses to build scale is rational
- **Low OL (consulting, outsourcing):** Profits are stable but growth is capped -> best suited for steady-state operations

---

## Working Capital Analysis

**What:** Working Capital = Current Assets - Current Liabilities. Reflects a company's short-term cash flow capacity. The core concept is the Cash Conversion Cycle (CCC).

**Cash Conversion Cycle:**
```
CCC = DIO + DSO - DPO

DIO = Days Inventory Outstanding -- how many days inventory takes to sell
DSO = Days Sales Outstanding -- how many days after a sale until cash arrives
DPO = Days Payable Outstanding -- how many days you take to pay suppliers
```

**Example:**
```
Manufacturing: DIO=60 + DSO=45 - DPO=30 = CCC 75 days
-> From buying raw materials to collecting cash takes 75 days -> need 75 days of working capital

SaaS: DIO=0 (no inventory) + DSO=30 (net-30) - DPO=15 = CCC 15 days
-> Far less cash conversion pressure

Amazon: DIO=25 + DSO=18 - DPO=72 = CCC -29 days
-> Negative! Collects from customers before paying suppliers -> growth itself generates cash
```

**When:** Assessing short-term financial health, determining financing needs, comparing the cash flow characteristics of different business models.

**Common Mistakes:**
- Looking only at profitability and ignoring cash flow (a company can be profitable on paper but cash-negative -> dies while growing)
- Ignoring seasonal fluctuations in CCC

---

## Monte Carlo Simulation

**What:** Uses random sampling across thousands of iterations to produce a probability distribution of outcomes. More advanced than sensitivity analysis because it varies multiple inputs simultaneously and yields **probabilities**, not single-point estimates.

**When:** Financial forecasts with multiple uncertain variables; when you need to tell decision-makers "there is an X% chance of meeting the target."

**How:**
1. Identify all uncertain variables (market size, conversion rate, ARPU, churn, etc.)
2. Define a probability distribution for each (normal, triangular, etc.)
3. Randomly sample values for each variable and calculate one outcome
4. Repeat 1,000-10,000 times
5. Analyze the resulting distribution -> median, P10/P90, probability of loss, etc.

**Output Example:**
```
10,000 simulations of 3-year NPV:
  P10 (90% confidence lower bound): $20K
  P50 (median): $80K
  P90 (10% confidence upper bound): $180K
  Probability of loss (NPV < 0): 12%

-> "We have an 88% chance of not losing money, with a median NPV of $80K"
```

**Common Mistakes:**
- Assuming all variables are independent (market size and conversion rate may be correlated)
- Garbage in, garbage out (if the distribution assumptions are wrong, the simulation is meaningless)
- Presenting the expected value to leadership instead of the distribution (the whole point of Monte Carlo is showing the range of uncertainty)

---

## Decision Tree Analysis

**What:** Visualizes a decision process as a tree: each node is either a decision (square) or an uncertain event (circle), each branch has a probability and an outcome. Uses Expected Value to select the optimal path.

**Formula:**
```
Expected Value = Sum of (Probability x Outcome)
```

**Example:**
```
Should we invest in an AI Agent project?

Invest (-$150K)
├── Market response: strong (60%) -> Revenue $200K/yr x 3 yrs = $600K
│   └── EV = 0.6 x (600 - 150) = $270K
├── Market response: moderate (30%) -> Revenue $80K/yr x 3 yrs = $240K
│   └── EV = 0.3 x (240 - 150) = $27K
└── Market response: weak (10%) -> Revenue $20K/yr x 3 yrs = $60K
    └── EV = 0.1 x (60 - 150) = -$9K

Total EV(Invest) = 270 + 27 - 9 = $288K

Don't invest
└── EV = $0

-> EV of investing ($288K) > not investing ($0) -> Invest
```

**When:** Sequential decisions with multiple decision points and uncertain events; when you need to quantify risk and opportunity.

**Common Mistakes:**
- Probabilities based on gut feeling (should calibrate with data or expert judgment)
- Ignoring the variance across paths (high EV but high variance isn't necessarily good — consider the organization's risk appetite)
- Decision tree gets too deep and complex (2-3 levels is usually sufficient)

---

## Real Options Thinking

**What:** Applies financial options theory to business decisions. Core insight: **uncertainty itself has value** — you can spend a small amount to buy the "right to decide later."

**Three Types of Real Options:**

| Option | Definition | Business Application |
|--------|-----------|---------------------|
| **Option to Wait** | Defer investment to gather more information | Don't rush to go all-in on a new market; observe competitors' results first |
| **Option to Expand** | Right to scale up after a small-scale test | Run a pilot; if it succeeds, do a full rollout (phased approach) |
| **Option to Abandon** | Ability to exit midway | Monthly vs annual contract; leasing vs purchasing equipment |

**When:** Highly uncertain investment decisions; evaluating "pilot first" vs "commit fully."

**Core Formula (Intuitive Version):**
```
Project Value = NPV (if you commit now) + Option Value (value of flexibility)

Option Value is higher when:
  - Uncertainty is greater -> higher option value
  - The decision can be deferred longer -> higher option value
  - Downside risk can be capped -> higher option value
```

**Example:**
```
Sign a 3-year contract immediately vs Run a 3-month pilot first:

Full commitment: NPV = +$50K (but high commitment; failure costs $150K)
Pilot first: NPV = +$30K (higher certainty; failure costs only $20K)
  + Option Value = If pilot succeeds -> full rollout NPV +$60K
                   If pilot fails -> stop, lose only $20K

The risk-adjusted value of the pilot path is higher
```

**Common Mistakes:**
- Looking only at NPV without option value (leads to premature commitment or premature abandonment)
- Assuming "waiting" is costless (delay has opportunity costs — the market window may close)
- Treating everything as an option to defer (some actions cost more the longer you wait)

---

## Framework Selection Guide

| Decision Context | Recommended Framework |
|-----------------|----------------------|
| Should we make this investment? | NPV + Sensitivity Analysis |
| Comparing multiple options? | NPV (primary) + Payback (supplementary) |
| How much will it really cost? | TCO (full lifecycle) |
| Can it scale? | Unit Economics + Operating Leverage |
| High uncertainty? | Monte Carlo + Real Options |
| Multiple uncertain events in sequence? | Decision Tree |
| Proving ROI to leadership? | ROI (simple version) + NPV (rigorous version) |
| SaaS health check? | Unit Economics (SaaS metrics) + Break-Even |
