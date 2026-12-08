# Strategic Analysis Frameworks

---

## SWOT Analysis

**What:** Maps an organization's internal strengths and weaknesses against external opportunities and threats in a 2x2 matrix for rapid situational assessment.

**When:** Project kickoff, early-stage strategic planning, quick competitive landscape scan. Best used as a starting point, not a conclusion.

**Structure:**
```
         Positive       Negative
Internal │ Strengths  │ Weaknesses    │
External │ Opportunities │ Threats    │
```

**How:**
1. List 3-5 items per quadrant (don't overload)
2. Cross-reference to generate strategies:
   - SO Strategy: Leverage strengths to capture opportunities
   - WO Strategy: Overcome weaknesses to capture opportunities
   - ST Strategy: Use strengths to counter threats
   - WT Strategy: Defend or exit

**Common Mistakes:**
- Listing items without cross-referencing into strategies
- Confusing S with O (internal vs. external)
- Items too vague ("strong brand" → strong in what dimension? Relative to whom?)
- Treating SWOT as a final answer instead of a starting point

---

## Porter's Five Forces

**What:** Michael Porter (1979, HBR; updated 2008) framework for analyzing industry structural attractiveness. Five forces determine an industry's average profitability — the stronger the forces, the more compressed the margins.

**When:** Evaluating industry entry decisions, analyzing sources of profitability pressure, understanding competitive dynamics, designing strategic positioning.

---

### Force 1: Threat of New Entrants

**Definition:** The likelihood that new competitors will enter the industry. The lower the barriers to entry, the more potential entrants, and the more industry profits are diluted.

**Impact Factor Checklist:**
- [ ] **Capital requirements:** How much upfront investment is needed to enter?
- [ ] **Economies of scale:** Do incumbents have cost advantages from volume?
- [ ] **Brand loyalty:** How strong is customer attachment to existing brands?
- [ ] **Switching costs:** How expensive is it for customers to switch from incumbents to new entrants?
- [ ] **Channel access:** Can new entrants access distribution channels?
- [ ] **Government regulation:** Are there licensing, certification, or regulatory barriers?
- [ ] **Patents/IP:** Are key technologies patent-protected?
- [ ] **Network effects:** Do incumbents have network-effect moats?

**Scoring Criteria:**
- **High (major threat):** Low capital requirements, no IP protection, low switching costs → SaaS markets, food service
- **Medium:** Meaningful barriers but not insurmountable → e-commerce platforms, smartphone brands
- **Low (minor threat):** Extreme capital needs, strong regulation, strong network effects → semiconductor fabs, banking, telecom

**Business Example:** The enterprise AI consulting market — low capital barriers (no large capex needed), but platform partner certifications act as channel barriers and brand trust takes time to build → Medium.

---

### Force 2: Bargaining Power of Suppliers

**Definition:** Suppliers' ability to raise prices or reduce quality. The more powerful the suppliers, the higher the industry's cost base and the thinner its margins.

**Impact Factor Checklist:**
- [ ] **Supplier concentration:** How many suppliers exist in the market?
- [ ] **Availability of substitutes:** Can you switch to another supplier?
- [ ] **Switching costs:** How expensive is it to change suppliers?
- [ ] **Supplier differentiation:** How unique is the supplier's product?
- [ ] **Forward integration threat:** Could the supplier enter your business?
- [ ] **Your importance to the supplier:** What share of their revenue do you represent?

**Scoring Criteria:**
- **High:** Few dominant suppliers, high switching costs, credible forward integration threat → TSMC for chip designers, a dominant cloud AI provider for AI-native startups
- **Medium:** Alternatives exist but differentiation creates friction → Cloud services (AWS/Azure/GCP are interchangeable in theory but migration is costly)
- **Low:** Abundant alternatives, standardized products → Office supplies, commodity components

**Business Example:** An AI startup relying on a single LLM provider — sole-source supplier with forward integration capability (the provider can sell directly to end customers) → High. This is precisely why diversifying across providers (multi-model strategy, marketplace distribution) is strategic.

---

### Force 3: Bargaining Power of Buyers

**Definition:** Buyers' ability to push prices down, demand higher quality, or extract more service. The stronger the buyer, the thinner your margins.

**Impact Factor Checklist:**
- [ ] **Buyer concentration:** Few large buyers or many small ones?
- [ ] **Order volume:** What percentage of your revenue comes from a single buyer?
- [ ] **Product standardization:** Is your product differentiated or interchangeable with competitors?
- [ ] **Switching costs:** How easily can the buyer change suppliers?
- [ ] **Information transparency:** Does the buyer know your cost structure?
- [ ] **Backward integration threat:** Could the buyer build it themselves?

**Scoring Criteria:**
- **High:** Few large buyers, standardized product, low switching costs, transparent pricing → Walmart vs. CPG brands, large enterprise procurement
- **Medium:** Buyers have choices but you offer differentiation → B2B SaaS mid-market segment
- **Low:** Fragmented small buyers, strong brand lock-in, high switching costs → Consumers vs. luxury brands, enterprises vs. core ERP systems

**Business Example:** A Fortune 100 company procuring AI solutions — large buyer with information advantage and backward integration capability (could build in-house), but the vendor holds exclusive partnership access to a leading AI platform → Medium-High.

---

### Force 4: Threat of Substitutes

**Definition:** The likelihood that other products or services satisfy the same customer need. These are not direct competitors, but entirely different approaches to the same problem.

**Impact Factor Checklist:**
- [ ] **Substitute's price-performance ratio:** Is the substitute cheaper or better?
- [ ] **Switching costs:** How much does it cost the buyer to move to the substitute?
- [ ] **Buyer propensity toward substitutes:** How open are customers to alternatives?
- [ ] **Functional vs. need substitution:** Is it a feature-level replacement (same category, different brand) or a need-level replacement (entirely different solution)?

**Scoring Criteria:**
- **High:** Low switching costs + substitute is cheaper/better → Streaming vs. cable TV, email vs. fax
- **Medium:** Substitutes exist but with an experience or capability gap → Video conferencing vs. business travel
- **Low:** No real substitutes, inelastic demand → Insulin, municipal water, electricity

**Business Example:** ChatGPT Enterprise as a product — substitutes include Claude Enterprise, Gemini Enterprise, and open-source on-premise deployments. Functional substitutes are plentiful and switching costs are moderate → High. This is why a pure licensing resale model is not sustainable long-term.

---

### Force 5: Competitive Rivalry

**Definition:** The intensity of competition among existing players in the industry. Usually the most intuitive of the five forces, but also the one most prone to over-emphasis.

**Impact Factor Checklist:**
- [ ] **Number and size balance of competitors:** How many firms? Is the field balanced or is there a clear leader?
- [ ] **Industry growth rate:** Rapid growth → everyone can eat; slow growth → zero-sum fights
- [ ] **Fixed cost structure:** High fixed costs → pressure to cut prices and fill capacity
- [ ] **Product differentiation:** High commoditization → competition on price alone
- [ ] **Exit barriers:** Firms that want to leave but can't → continue competing, dragging everyone down
- [ ] **Strategic stakes:** Are competitors treating this market as core or peripheral?

**Scoring Criteria:**
- **High:** Many equal-sized competitors + low growth + high fixed costs + low differentiation → Airlines, steel
- **Medium:** Differentiated but numerous competitors → Cloud services (AWS/Azure/GCP each with distinct positioning)
- **Low:** Clear leader + high growth + high differentiation → Early-stage AI consulting (plenty of deals for everyone)

---

### Sixth Force — Extended Perspectives

Some scholars and practitioners argue Porter's five forces are incomplete. Two commonly cited sixth forces:

**Complementors (Brandenburger & Nalebuff 1996):**
- Complementary products increase the value of your product (hardware + software, coffee + pastries)
- Strong complements → your industry becomes more attractive
- Example: The App Store ecosystem is a complement to iPhone, making the iPhone more valuable

**Government / Regulation (as an independent force):**
- Government is not merely a PESTEL factor — in certain industries it is a direct structural force
- Example: Financial regulation, FDA for pharmaceuticals, spectrum allocation in telecom

---

### How to Use (Step by Step)

1. **Define the industry scope:** Clearly delineate the "industry" boundary (too broad is meaningless, too narrow misses the full picture)
2. **Assess each of the 5+1 forces:** Rate each High / Medium / Low with rationale
3. **Identify the strongest force:** That is the primary threat to industry profit and the top strategic priority
4. **Design a strategic response:**
   - Choose a **position** where forces are weaker (enter a sub-segment with less pressure)
   - **Reshape** the forces (build brand to raise entry barriers, differentiate to reduce buyer power)
   - **Exploit** industry changes (how has new technology shifted the balance of forces?)

---

### Common Mistakes
- Analyzing only existing competitors (Force 5) while ignoring the other four
- Confusing individual company competitiveness with industry structure (Five Forces analyzes the **industry**, not the company)
- Static analysis without considering how forces evolve over time (especially in fast-moving tech sectors)
- Completing the analysis without deriving strategic actions (Five Forces is a diagnostic tool, not a conclusion)
- Overlooking the influence of complements

---

## PESTEL Analysis

**What:** A systematic scan of the six macro-environmental dimensions to identify external drivers and risks.

**When:** Entering a new market, strategic planning, risk assessment. More systematic than SWOT's "external" quadrant.

**Six Factors:**

| Factor | Focus Areas | Examples |
|--------|------|------|
| **P**olitical | Policy, regulation, taxation, trade barriers | AI governance legislation, data sovereignty laws |
| **E**conomic | GDP, interest rates, exchange rates, inflation, employment | Rising interest rates suppressing SaaS procurement budgets |
| **S**ocial | Demographics, culture, consumer trends | Remote work normalization, digital-native workforce |
| **T**echnological | Innovation, automation, R&D, technology maturity | LLM proliferation, on-premise AI, edge computing |
| **E**nvironmental | Climate, ESG, carbon footprint, resource scarcity | Data center energy consumption, sustainability reporting |
| **L**egal | Labor law, intellectual property, consumer protection | GDPR, EU AI Act, California Privacy Rights Act |

**Common Mistakes:**
- Listing too many factors without prioritizing (keep only the 2-3 most impactful items per dimension)
- Duplicating SWOT's external section without integrating them
- Ignoring cross-factor interactions

---

## BCG Growth-Share Matrix

**What:** Boston Consulting Group (Bruce Henderson, 1970) portfolio analysis tool. Uses market growth rate and relative market share to classify business units into four categories.

**When:** Resource allocation across a diversified portfolio, product line management.

**Four Quadrants:**
```
              High Share      Low Share
High Growth │   ⭐ Stars    │  ❓ Question Marks │
Low Growth  │   🐄 Cash Cows │  🐕 Dogs           │
```

| Quadrant | Characteristics | Strategy |
|----------|------|------|
| **Stars** | High growth + High share | Continue investing, maintain leadership |
| **Cash Cows** | Low growth + High share | Harvest cash, fund other quadrants |
| **Question Marks** | High growth + Low share | Selectively invest or divest |
| **Dogs** | Low growth + Low share | Harvest or exit |

**Common Mistakes:**
- Assuming all Dogs should be killed (some have strategic defensive value)
- Looking at only two dimensions while ignoring synergies
- Inconsistent market share definition (relative to whom?)

---

## GE-McKinsey Nine-Box Matrix

**What:** An upgraded version of the BCG Matrix. Replaces single dimensions with two composite indices — "Industry Attractiveness" and "Business Unit Competitive Strength" — creating a 3x3 = 9-cell grid.

**When:** More granular portfolio decisions than BCG allows. Best suited for large multi-business enterprises.

**Structure:**
```
                      High Strength   Medium Strength  Low Strength
High Attractiveness │  Invest/Grow  │  Selective Invest │  Selective Invest │
Med Attractiveness  │  Selective Invest │  Harvest/Manage │  Harvest         │
Low Attractiveness  │  Selective Invest │  Harvest         │  Divest          │
```

**How:**
1. Define "Industry Attractiveness" component metrics (market size, growth rate, profitability, competitive intensity...)
2. Define "Competitive Strength" component metrics (market share, brand, technical capability, cost structure...)
3. Apply weighted scoring
4. Plot each business unit onto the nine-box grid

---

## Ansoff Matrix

**What:** Igor Ansoff (1957) growth strategy framework. Uses two dimensions — Product (existing/new) and Market (existing/new) — to generate four growth paths.

**When:** Discussing growth direction, evaluating the risk profile of growth strategies.

**Four Strategies:**
```
                Existing Product   New Product
Existing Market │ Market Penetration │ Product Development │
New Market      │ Market Development │ Diversification     │
```

| Strategy | Approach | Risk |
|----------|------|------|
| **Market Penetration** | Sell more of existing products to existing customers | Lowest |
| **Product Development** | Develop new products for existing customers | Medium |
| **Market Development** | Bring existing products to new markets | Medium |
| **Diversification** | New products into new markets | Highest |

**Common Mistakes:**
- Pursuing multiple quadrants simultaneously, spreading resources thin
- Treating "Diversification" as a growth strategy rather than the highest-risk option
- Failing to quantify expected returns and failure probability for each quadrant

---

## VRIO Framework

**What:** Jay Barney (1991) operationalization of the Resource-Based View. Four questions determine whether a resource or capability can deliver sustained competitive advantage.

**When:** Assessing the sources of competitive advantage, deciding which capabilities deserve investment.

**Four Questions:**

| Question | Meaning | If No |
|------|------|--------|
| **V**aluable? | Does it create value or neutralize threats? | Competitive disadvantage |
| **R**are? | Do competitors also possess it? | Competitive parity |
| **I**mitable? | Is it costly to replicate? | Temporary advantage |
| **O**rganized? | Is the organization structured to exploit this resource? | Unexploited advantage |

All four pass → **Sustained Competitive Advantage**

**Common Mistakes:**
- Overestimating the rarity and inimitability of your own resources
- Ignoring the O (Organized) — having a great resource but lacking the organizational capability to leverage it

---

## Blue Ocean Strategy Canvas + ERRC

**What:** W. Chan Kim & Renee Mauborgne's strategic toolkit. The Strategy Canvas maps an industry's competitive factor curves; the ERRC Four Actions Framework designs differentiation.

**When:** Seeking to escape red ocean competition and create new market space.

**Strategy Canvas:**
- X-axis: Industry's key competitive factors
- Y-axis: Investment level per factor (high/low)
- Plot value curves for yourself and competitors
- Goal: Make your curve look fundamentally different from everyone else's

**ERRC Four Actions:**

| Action | Question |
|--------|------|
| **E**liminate | Which factors the industry takes for granted can be eliminated? |
| **R**educe | Which factors can be reduced well below the industry standard? |
| **R**aise | Which factors should be raised well above the industry standard? |
| **C**reate | Which factors should be created that the industry has never offered? |

**Common Mistakes:**
- Only doing Raise and Create without Eliminate and Reduce (cost explosion)
- Raising every factor (that is not differentiation, that is higher cost)
- Drawing the Canvas based on intuition rather than real data

---

## Porter's Generic Strategies

**What:** Michael Porter's three fundamental competitive strategies. A company must choose one, or risk being "stuck in the middle."

**When:** Defining the company's core competitive positioning.

**Three Strategies:**

| Strategy | Approach | Examples |
|----------|------|------|
| **Cost Leadership** | Provide the lowest cost in a broad market | Walmart, Ryanair |
| **Differentiation** | Deliver unique value in a broad market | Apple, Tesla |
| **Focus** | Apply cost leadership or differentiation in a narrow market | Rolls-Royce (focused differentiation) |

**Common Mistakes:**
- Believing you can simultaneously pursue cost leadership and differentiation (rare exceptions exist)
- Defining the Focus strategy's niche too broadly (then it is not really a Focus)

---

## McKinsey 7S Framework

**What:** Tom Peters & Robert Waterman (McKinsey, 1980s) organizational alignment framework. Seven interrelated elements must be aligned for an organization to function effectively.

**When:** Organizational transformation, post-merger integration, diagnosing strategy execution failures.

**Seven Elements:**

| Hard S | Soft S |
|--------|--------|
| **S**trategy | **S**hared Values (center) |
| **S**tructure | **S**tyle (management style) |
| **S**ystems | **S**taff |
| | **S**kills |

**How:** Check whether each S is aligned with the others. If strategy changes but structure and staffing don't follow, execution will fail.

**Common Mistakes:**
- Focusing only on Hard S (Strategy, Structure, Systems) while neglecting Soft S
- Completing the analysis without producing concrete alignment actions

---

## Value Chain Analysis

**What:** Porter (1985) framework for analyzing how an enterprise creates (or destroys) value at each activity stage.

**When:** Identifying sources of cost advantage or differentiation, evaluating outsourcing decisions.

**Structure:**

| Primary Activities | Support Activities |
|---------------------------|---------------------------|
| Inbound Logistics | Firm Infrastructure |
| Operations | Human Resource Management |
| Outbound Logistics | Technology Development |
| Marketing & Sales | Procurement |
| Service | |

**How:**
1. Map out the cost and value contribution of each activity
2. Identify which activities create the most value (or the most waste)
3. Benchmark against competitors: Where do you lead or lag?

**Common Mistakes:**
- Defining activities too broadly ("Marketing" → should be split into brand, digital marketing, business development, etc.)
- Focusing only on cost while ignoring value (some high-cost activities are the source of differentiation)
