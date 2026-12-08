# Strategic Analysis Frameworks

---

## SWOT Analysis

**What:** Maps an organization's internal strengths and weaknesses (Strengths/Weaknesses) and external opportunities and threats (Opportunities/Threats) into a 2×2 matrix for a quick situational snapshot.

**When:** Project kickoff, early-stage strategic planning, quick competitive landscape overview. Best used as a starting point, not as a conclusion.

**Structure:**
```
         Positive        Negative
Internal │ Strengths │ Weaknesses │
External │ Opportunities │ Threats │
```

**How:**
1. List 3-5 items per quadrant (don't over-populate)
2. Cross-reference to generate strategies:
   - SO Strategy: Use strengths to seize opportunities
   - WO Strategy: Overcome weaknesses to seize opportunities
   - ST Strategy: Use strengths to counter threats
   - WT Strategy: Defend or exit

**Common Mistakes:**
- Only listing items without generating cross-strategies
- Confusing S with O (internal vs. external)
- Items too vague ("good brand" → Good at what? Compared to whom?)
- Using it as a conclusion tool instead of a starting point

---

## Porter's Five Forces

**What:** Michael Porter (1979, HBR; 2008 update) framework for analyzing industry structural attractiveness. Five forces determine an industry's average profitability — the stronger the forces, the more industry profits are compressed.

**When:** Evaluating whether to enter an industry, analyzing sources of profitability pressure, understanding the competitive landscape, designing strategic positioning.

---

### Force 1: Threat of New Entrants

**Definition:** The likelihood of new competitors entering the industry. The lower the entry barriers, the more potential entrants, and the more easily industry profits are diluted.

**Factor Checklist:**
- [ ] **Capital Requirements:** How much upfront investment is needed to enter?
- [ ] **Economies of Scale:** Do incumbents have cost advantages (lower unit costs at higher volumes)?
- [ ] **Brand Loyalty:** Are customers highly attached to existing brands?
- [ ] **Switching Costs:** How expensive is it for customers to switch from incumbents to new entrants?
- [ ] **Channel Access:** Can new entrants access distribution channels?
- [ ] **Government Regulation:** Are there licensing, certification, or regulatory barriers?
- [ ] **Patents/IP:** Are key technologies patent-protected?
- [ ] **Network Effects:** Do incumbents have network effect moats?

**Assessment Criteria:**
- **High (major threat):** Low capital requirements, no patent protection, low switching costs → SaaS markets, restaurant industry
- **Medium:** Some barriers but not insurmountable → E-commerce platforms, smartphone brands
- **Low (minor threat):** Extremely high capital, strong regulation, strong network effects → Semiconductor manufacturing, banking, telecom

**Business Case:** Cloud infrastructure market — massive capital requirements (data centers), strong economies of scale, high switching costs (migration complexity), but new entrants like Oracle Cloud still find niches → Medium-Low overall.

---

### Force 2: Bargaining Power of Suppliers

**Definition:** Suppliers' ability to raise prices or reduce quality. The more powerful the suppliers, the higher industry costs and the more profits are squeezed.

**Factor Checklist:**
- [ ] **Supplier Concentration:** How many suppliers exist in the market?
- [ ] **Availability of Substitutes:** Can you switch to another supplier?
- [ ] **Switching Costs:** How much does it cost to switch suppliers?
- [ ] **Supplier Product Differentiation:** How unique is their product?
- [ ] **Forward Integration Threat:** Could the supplier enter your business directly?
- [ ] **Your Importance to Supplier:** What share of their revenue does your purchasing represent?

**Assessment Criteria:**
- **High:** Few monopolistic suppliers, high switching costs, forward integration threat → TSMC for chip designers, OpenAI for AI solution partners
- **Medium:** Alternatives exist but differentiation matters → Cloud services (AWS/Azure/GCP are options but migration has costs)
- **Low:** Abundant alternatives, standardized products → Office supplies, commodity components

**Business Case:** App developers and Apple/Google — the app stores are the only viable distribution channel (duopoly), with 15-30% revenue take, and they can and do change rules unilaterally → High. This is why cross-platform and web distribution strategies matter.

---

### Force 3: Bargaining Power of Buyers

**Definition:** Buyers' ability to push down prices, demand higher quality, or extract more services. The more powerful the buyers, the thinner your margins.

**Factor Checklist:**
- [ ] **Buyer Concentration:** A few large customers or many small ones?
- [ ] **Order Size:** What share of your revenue comes from a single customer?
- [ ] **Product Standardization:** Is your product differentiated or interchangeable?
- [ ] **Switching Costs:** How easily can customers switch suppliers?
- [ ] **Information Transparency:** Do customers know your cost structure?
- [ ] **Backward Integration Threat:** Could the customer build it themselves?

**Assessment Criteria:**
- **High:** Few large buyers, standardized products, low switching costs, transparent pricing → Walmart vs. CPG brands, enterprise procurement by Fortune 100
- **Medium:** Buyers have choices but you have differentiation → Mid-market B2B SaaS
- **Low:** Fragmented small buyers, strong brand loyalty, high switching costs → Consumers vs. luxury brands, enterprises vs. core ERP systems

**Business Case:** Amazon buying from third-party sellers — Amazon is the dominant marketplace, has full visibility into seller pricing and margins, and can (and does) launch competing private-label products → High. This drives sellers toward direct-to-consumer channels.

---

### Force 4: Threat of Substitutes

**Definition:** The possibility that other products or services fulfill the same customer need. Not direct competitors, but entirely different solutions.

**Factor Checklist:**
- [ ] **Price-Performance of Substitutes:** Are substitutes cheaper or better?
- [ ] **Switching Costs:** How expensive is it for customers to switch to the substitute?
- [ ] **Buyer Propensity to Substitute:** How open are customers to alternatives?
- [ ] **Functional vs. Needs Substitution:** Is it feature-level replacement (same category, different brand) or need-level replacement (completely different solution)?

**Assessment Criteria:**
- **High:** Low switching costs + substitute is cheaper/better → Streaming vs. cable TV, email vs. fax
- **Medium:** Substitutes exist but have experience or feature gaps → Video conferencing vs. business travel
- **Low:** No real substitutes, inelastic demand → Insulin, municipal water, electricity

**Business Case:** Traditional taxis vs. Uber/Lyft — ride-hailing offered better UX (GPS tracking, cashless, ratings), lower perceived switching cost (just download an app), and comparable or lower pricing → High substitution threat, which disrupted the taxi industry globally.

---

### Force 5: Competitive Rivalry

**Definition:** The intensity of competition among existing players in the industry. Usually the most intuitive of the five forces, but also the one most easily over-focused on.

**Factor Checklist:**
- [ ] **Number and Size Balance of Competitors:** How many, and is there a clear leader or is it fragmented?
- [ ] **Industry Growth Rate:** Fast growth → everyone can eat; slow growth → zero-sum
- [ ] **Fixed Cost Structure:** High fixed costs → pressure to cut prices to fill capacity
- [ ] **Product Differentiation:** Highly commoditized → price competition only
- [ ] **Exit Barriers:** Firms that want to leave but can't → keep competing, dragging everyone down
- [ ] **Strategic Stakes:** Do competitors treat this market as core vs. peripheral?

**Assessment Criteria:**
- **High:** Many equal-sized players + low growth + high fixed costs + low differentiation → Airlines, steel industry
- **Medium:** Differentiation exists but competitors are numerous → Cloud services (AWS/Azure/GCP each with positioning)
- **Low:** Clear leader + high growth + high differentiation → Early-stage AI consulting (everyone has enough work)

---

### Sixth Force — Extended Perspectives

Some scholars and practitioners argue that Porter's five forces are incomplete. Two commonly added sixth forces:

**Complementors (Brandenburger & Nalebuff 1996):**
- Complementary products/services that enhance your product's value (hardware + software, coffee + pastries)
- Strong complements → your industry is more attractive
- Example: Apple's App Store ecosystem is a complement that makes the iPhone more valuable

**Government / Regulation (Government as an Independent Force):**
- Government is not just a PESTEL factor — in some industries it is a direct structural force
- Example: Financial industry regulation, FDA in pharmaceuticals, spectrum allocation in telecom

---

### How to Use (Steps)

1. **Define industry scope:** Clearly set the boundary of the "industry" you are analyzing (too broad is meaningless, too narrow misses the full picture)
2. **Assess each of the 5+1 forces:** Rate each as High / Medium / Low with supporting rationale
3. **Identify the strongest force:** That is the primary threat to industry profitability and the top strategic priority
4. **Design strategic responses:**
   - Choose a **position** where the five forces are weaker (enter sub-markets with weaker forces)
   - **Change** the forces (build a brand to raise entry barriers; differentiate to reduce buyer power)
   - **Exploit** industry changes (how has new technology shifted the balance of forces?)

---

### Common Mistakes
- Only analyzing existing competitors (Force 5) while ignoring the other four forces
- Confusing individual company competitiveness with industry structure (Five Forces analyzes the **industry**, not a company)
- Static analysis without considering how forces change over time (especially in rapidly evolving tech industries)
- Finishing the analysis without deriving strategic actions (Five Forces is a diagnostic tool, not a conclusion)
- Ignoring the influence of complements

---

## PESTEL Analysis

**What:** Scans the macro environment across six dimensions to identify external driving forces and risks.

**When:** Entering a new market, strategic planning, risk assessment. More systematic than SWOT's "external" quadrants.

**Six Factors:**

| Factor | Focus Areas | Examples |
|--------|------|------|
| **P**olitical | Policies, regulations, taxes, trade barriers | AI regulation acts, data sovereignty laws |
| **E**conomic | GDP, interest rates, exchange rates, inflation, employment | Rising interest rates impacting SaaS procurement budgets |
| **S**ocial | Demographics, culture, consumer trends | Remote work adoption, Gen Z workforce expectations |
| **T**echnological | Innovation, automation, R&D, technology maturity | LLM proliferation, on-premise AI, edge computing |
| **E**nvironmental | Climate, ESG, carbon emissions, resource scarcity | Data center energy consumption, sustainability mandates |
| **L**egal | Labor law, IP rights, consumer protection | GDPR, EU AI Act, CCPA |

**Common Mistakes:**
- Listing too many factors without prioritizing (keep only the 2-3 most impactful per category)
- Duplicating SWOT's external items without integration
- Forgetting to consider interactions between factors

---

## BCG Growth-Share Matrix

**What:** Boston Consulting Group's (Bruce Henderson, 1970) portfolio analysis tool. Uses market growth rate and relative market share to classify business units into four categories.

**When:** Resource allocation decisions for diversified companies, product portfolio management.

**Four Quadrants:**
```
              High Share        Low Share
High Growth │   ⭐ Stars    │  ❓ Question Marks │
Low Growth  │   🐄 Cash Cows │  🐕 Dogs           │
```

| Quadrant | Characteristics | Strategy |
|----------|------|------|
| **Stars** | High growth + high share | Continue investing, maintain leadership |
| **Cash Cows** | Low growth + high share | Harvest cash, fund other quadrants |
| **Question Marks** | High growth + low share | Selectively invest or divest |
| **Dogs** | Low growth + low share | Harvest or exit |

**Common Mistakes:**
- Assuming all Dogs should be cut (some have strategic defensive value)
- Only looking at two dimensions, ignoring synergies
- Inconsistent market share definition (relative to whom?)

---

## GE-McKinsey Nine-Box Matrix

**What:** An upgraded version of the BCG Matrix, replacing single dimensions with two composite indices — "Industry Attractiveness" and "Business Unit Competitive Strength" — creating a 3×3 = 9-cell grid.

**When:** More refined portfolio decisions than BCG. Suited for large multi-business organizations.

**Structure:**
```
                    High Strength   Med Strength   Low Strength
High Attractiveness │  Invest/Grow  │  Selective    │  Selective    │
Med Attractiveness  │  Selective    │  Harvest/Mgmt │  Harvest      │
Low Attractiveness  │  Selective    │  Harvest      │  Divest       │
```

**How:**
1. Define component metrics for "Industry Attractiveness" (market size, growth rate, profit margins, competitive intensity...)
2. Define component metrics for "Competitive Strength" (market share, brand, technology capability, cost structure...)
3. Apply weighted scoring
4. Plot each business unit onto the nine-cell grid

---

## Ansoff Matrix

**What:** Igor Ansoff's (1957) growth strategy framework. Uses two dimensions — product (existing/new) and market (existing/new) — to generate four growth paths.

**When:** Discussing company growth direction, assessing growth strategy risk.

**Four Strategies:**
```
            Existing Products    New Products
Existing Markets │ Market Penetration │ Product Development │
New Markets      │ Market Development │ Diversification     │
```

| Strategy | Approach | Risk |
|----------|------|------|
| **Market Penetration** | Sell more of existing products to existing customers | Lowest |
| **Product Development** | Develop new products for existing customers | Medium |
| **Market Development** | Bring existing products to new markets | Medium |
| **Diversification** | New products in new markets | Highest |

**Common Mistakes:**
- Pursuing multiple quadrants simultaneously, spreading resources thin
- Treating "diversification" as a growth strategy rather than the highest-risk option
- Not quantifying expected returns and failure probability for each quadrant

---

## VRIO Framework

**What:** Jay Barney's (1991) operationalization of the Resource-Based View. Four questions determine whether a resource or capability can deliver sustained competitive advantage.

**When:** Evaluating sources of competitive advantage, deciding which capabilities to invest in.

**Four Questions:**

| Question | Meaning | If No |
|------|------|--------|
| **V**aluable? | Can it create value or neutralize threats? | Competitive disadvantage |
| **R**are? | Do competitors also have it? | Competitive parity |
| **I**mitable? (costly to copy) | Is it expensive to replicate? | Temporary advantage |
| **O**rganized? | Is the organization set up to exploit this resource? | Unexploited advantage |

Pass all four → **Sustained Competitive Advantage**

**Common Mistakes:**
- Overestimating the rarity and inimitability of your own resources
- Ignoring O (Organized) — having a great resource that the organization can't leverage

---

## Blue Ocean Strategy Canvas + ERRC

**What:** W. Chan Kim & Renée Mauborgne's strategic tool. Strategy Canvas plots an industry's competitive factor curves; the ERRC Four Actions framework designs differentiation.

**When:** Seeking to escape red ocean competition and create new market space.

**Strategy Canvas:**
- X-axis: Key competitive factors in the industry
- Y-axis: Investment level per factor (high/low)
- Plot value curves for yourself and competitors
- Goal: Make your curve distinctly different from everyone else's

**ERRC Four Actions:**

| Action | Question |
|--------|------|
| **E**liminate | Which factors that the industry takes for granted can be eliminated? |
| **R**educe | Which factors can be reduced well below the industry standard? |
| **R**aise | Which factors should be raised well above the industry standard? |
| **C**reate | Which factors that the industry has never offered should be created? |

**Common Mistakes:**
- Only doing Raise and Create without Eliminate and Reduce (cost explosion)
- Raising all factors (that's not differentiation, that's cost inflation)
- Not using real data to draw the Canvas, relying purely on intuition

---

## Porter's Generic Strategies

**What:** Michael Porter's three fundamental competitive strategies. A company must choose one — otherwise it gets "stuck in the middle."

**When:** Deciding the company's core competitive positioning.

**Three Strategies:**

| Strategy | Approach | Examples |
|----------|------|------|
| **Cost Leadership** | Provide the lowest cost in a broad market | Walmart, Ryanair |
| **Differentiation** | Provide unique value in a broad market | Apple, Tesla |
| **Focus** | Do cost leadership or differentiation in a narrow market | Rolls-Royce (focused differentiation) |

**Common Mistakes:**
- Thinking you can simultaneously pursue cost leadership and differentiation (very rare exceptions)
- Focus strategy's niche market is too large (not truly focused)

---

## McKinsey 7S Framework

**What:** Developed by Tom Peters & Robert Waterman (McKinsey, 1980s). An organizational analysis framework where seven interconnected elements must be aligned for the organization to function effectively.

**When:** Organizational transformation, post-merger integration, diagnosing why strategy execution fails.

**Seven Elements:**

| Hard S | Soft S |
|--------|--------|
| **S**trategy | **S**hared Values (center) |
| **S**tructure | **S**tyle (management style) |
| **S**ystems | **S**taff (people) |
| | **S**kills |

**How:** Check whether each S is aligned with the others. If strategy changes but structure and staffing don't follow, execution will fail.

**Common Mistakes:**
- Only focusing on Hard S (Strategy, Structure, Systems) while ignoring Soft S
- Not producing concrete alignment actions after the analysis

---

## Value Chain Analysis

**What:** Porter (1985) framework for analyzing how an enterprise creates (or loses) value at each activity in its chain.

**When:** Identifying sources of cost advantage or differentiation, evaluating outsourcing decisions.

**Structure:**

| Primary Activities | Support Activities |
|---------------------------|---------------------------|
| Inbound Logistics | Firm Infrastructure |
| Operations | HR Management |
| Outbound Logistics | Technology Development |
| Marketing & Sales | Procurement |
| Service | |

**How:**
1. List the cost and value contribution of each activity
2. Identify which activities create the most value (or the most waste)
3. Compare against competitors: Where do you lead or lag?

**Common Mistakes:**
- Activities sliced too coarsely ("Marketing" → should be broken into brand, digital marketing, business development...)
- Only looking at cost without considering value (some high-cost activities are the source of differentiation)
