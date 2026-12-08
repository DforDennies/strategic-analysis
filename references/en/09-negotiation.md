# Negotiation Frameworks

---

## BATNA — Best Alternative to Negotiated Agreement

**What:** Your best fallback option if the negotiation falls through. The stronger your BATNA, the more leverage you carry. Coined by Roger Fisher & William Ury in *Getting to Yes* (1981).

**When:** Before entering any negotiation. Your BATNA determines your walk-away floor.

**How to Use:**
1. **List all alternatives** (If this deal falls through, what can you do?)
2. **Evaluate each alternative's value**
3. **Select the best one** = your BATNA
4. **Use your BATNA to set your reservation price** (walk-away threshold)
5. **Before the negotiation, try to improve your BATNA** (better BATNA = more leverage)

**Example (Enterprise SaaS Vendor Selling a Governance Platform):**
```
If Accenture doesn't buy:
- Alternative A: Sell to Deloitte (value $X)
- Alternative B: Use this bandwidth for other client projects (value $Y)
- Alternative C: Use the demo as marketing collateral for lead gen
-> BATNA = max(A, B, C)
-> Any offer below BATNA value should be rejected
```

**Key Insight:** When your BATNA is weak, the right move is **to improve your BATNA before negotiating**, not to lower your walk-away threshold.

**Common Mistakes:**
- Not assessing the other party's BATNA (understanding their alternatives = understanding their floor)
- Treating hope as BATNA ("Maybe a better client will come along" is not a BATNA)
- Revealing a weak BATNA during negotiation

---

## ZOPA — Zone of Possible Agreement

**What:** The overlap between both parties' acceptable ranges. If your floor > their ceiling, there is no ZOPA = no deal is possible.

**When:** Determining whether a deal can be reached at all.

**Structure:**
```
Your range:    [Your floor ------------ Your ideal price]
Their range:        [Their ideal price ------------ Their ceiling]
                          ^ ZOPA ^
```

**Example:**
```
You want to sell a platform: floor $150K, ideal $220K
Client wants to buy: ideal $100K, ceiling $180K
ZOPA = $150K-$180K (deal is possible in this range)
```

**No ZOPA:**
```
Your floor $200K > Client ceiling $180K -> No ZOPA
Options: (1) Improve your BATNA so you can accept less  (2) Add value to raise their ceiling  (3) Walk away
```

**Common Mistakes:**
- Assuming the existence of a ZOPA guarantees a deal (ZOPA existing doesn't mean a deal will close)
- Looking only at price, not other terms (payment schedule, scope, contract length can all create ZOPA)
- Revealing your floor up front (always start from your ideal)

---

## Anchoring

**What:** The first number put on the table becomes the reference point, and all subsequent discussion adjusts around it. A powerful effect recognized by both behavioral economics and negotiation science.

**When:** Deciding whether to make the first offer, designing your pricing strategy.

**How:**
- **Anchor First:** When you have better market knowledge
- **Counter-Anchor:** When you're unsure of the other party's ZOPA
- **Defeat an Anchor:** Don't adjust marginally from their number — reset the anchor entirely

**Anchoring Tactics:**
1. **Set a high anchor:** Open with your ideal price, not your floor
2. **Back it up:** The anchor must have support (market data, cost structure, comparable deals)
3. **Counter extreme anchors:** Don't accept their frame; introduce your own number

**Example:**
```
BAD: Client: "Our budget is only $80K" -> You negotiate up from $80K
GOOD: Client: "Our budget is only $80K" -> You: "For this scope and capability, the market range is $180-220K" (re-anchor)
```

**Common Mistakes:**
- Getting locked into the other party's anchor (adjusting from their number instead of proposing your own frame)
- Anchoring so aggressively that you lose credibility (outlandish numbers get ignored)
- Not having supporting evidence for your anchor

---

## Harvard Principled Negotiation

**What:** Roger Fisher & William Ury proposed a four-principle negotiation method in *Getting to Yes* (1981). Core idea: don't haggle over positions — find consensus on interests.

**When:** Any important negotiation, especially when preserving a long-term relationship.

**Four Principles:**

### 1. Separate People from the Problem
- Address the issue, not the person
- Handle emotions: let the other party feel heard first
- Don't treat their position as a personal attack

### 2. Focus on Interests, Not Positions
- Position: "I want $200K"
- Interest: "I need to cover costs + earn a reasonable margin + have room for future expansion"
- Ask "Why?" and "Why not?" to uncover interests

**Example:**
```
Client position: "You're too expensive"
Client interests: (1) Budget is tight (2) Afraid nobody will use it (3) Needs to show ROI to leadership
-> Don't cut price — solve their interests: installment payments (1), pilot first (2), provide an ROI calculator (3)
```

### 3. Invent Options for Mutual Gain
- Don't divide a fixed pie (zero-sum); make the pie bigger
- Brainstorm multiple possibilities, don't judge too early
- Look for low-cost/high-value trades (things cheap for you but valuable to them)

### 4. Insist on Objective Criteria
- Support your position with market benchmarks, precedent, fair standards
- "It's not that I want this price — it's that comparable solutions in the market are priced at this level"
- Avoid battles of will

**Common Mistakes:**
- Thinking win-win means compromise (win-win is expanding the pie, not splitting it equally)
- Using one principle but not the other three (all four work together)
- Pretending a distributive negotiation (fixed pie) is integrative

---

## Concession Strategy

**What:** Tactical design for how and when to make concessions during negotiation.

**When:** Negotiation enters a price tug-of-war.

**Rules:**

### 1. Start from Your Ideal, Not Your Floor
- Leave room for the other party to feel they "won"
- But have justification supporting the opening price

### 2. Make Concessions in Decreasing Increments
```
First concession:  $20K
Second concession: $10K
Third concession:  $3K
-> Signal: I'm approaching my limit
```
- Equal concessions ($10K each time) signal there's still room
- Decreasing concessions signal you're nearing the floor

### 3. Every Concession Must Be Traded for Something
- "I can come down $10K, but I need payment up front"
- "I can include maintenance, but the contract needs to be two years"
- Never give without getting

### 4. Concede Slowly
- Conceding too quickly signals the original price had padding
- "Think it over" before each concession (even if you've already decided)

**Common Mistakes:**
- Conceding too much at once (the other side thinks there's more)
- Making unconditional concessions (giving away value for free)
- Concessions in increasing increments (each bigger than the last -> completely wrong signal)
- Conceding under pressure too quickly (appears to have no floor)

---

## SPIN Selling

**What:** Neil Rackham (1988) developed this question-based sales methodology from 35,000+ sales call observations. Core finding: in complex sales (B2B, high-value), asking is more effective than telling.

**When:** B2B sales meetings, client discovery, any situation where you need to guide a client to recognize their own problem.

**Four Question Types (in sequence):**

| Type | Function | Example (Selling an AI Governance Platform) |
|------|----------|---------------------------------------------|
| **S — Situation** | Understand the client's current state | "How many people are currently using ChatGPT Enterprise?" |
| **P — Problem** | Discover pain points | "How do you currently track who's entering what? Have you encountered compliance risks?" |
| **I — Implication** | Amplify the consequences of the pain | "If a regulator audits you today, can you produce a complete usage log?" |
| **N — Need-Payoff** | Let the client articulate the solution's value | "If a platform could auto-generate compliance reports, what would that be worth to your team?" |

**Key Insight:**
- **Too many S and P questions annoy people** (do your homework — don't ask what a Google search would answer)
- **I is the gold question**: Getting the client to feel the severity of the problem themselves is 10x more powerful than you telling them
- **N lets the client sell your product for you**: Benefits they articulate are more convincing than benefits you pitch

**vs Traditional Selling:** Traditional selling is "demo features -> handle objections." SPIN is "guide the problem -> client recognizes the need themselves."

**Common Mistakes:**
- Too many S questions (turns into an interrogation)
- Skipping I and jumping straight to N (client hasn't felt the pain yet, so they reject your solution)
- Making I questions closed-ended ("That's a problem, right?" -> instead: "If this continues, what would the impact be?")
- Answering N yourself ("Wouldn't that be valuable?" -> instead: "What would that mean for your team?")

---

## Challenger Sale

**What:** Matthew Dixon & Brent Adamson (CEB/Gartner, 2011) based on research with 6,000+ sales professionals. Finding: the top-performing salespeople aren't relationship builders — they're challengers.

**Five Sales Profiles:**

| Profile | Traits | Share of Top Performers |
|---------|--------|------------------------|
| Hard Worker | Outworks everyone on volume | 10% |
| Relationship Builder | Invests in personal connections | 7% |
| Lone Wolf | Self-directed, doesn't follow playbooks | 25% |
| Reactive Problem Solver | Customer-service oriented | 18% |
| **Challenger** | **Teaches clients, pushes them to change** | **40%** |

**Three Core Challenger Behaviors:**

### 1. Teach
- Tell clients something they didn't know (not a product pitch — an insight)
- "Did you know 60% of your peers already have AI governance programs in place?"
- Reframe the client's understanding of their own problem

### 2. Tailor
- Use different language for different stakeholders
- CIO cares about risk -> speak in compliance terms
- CFO cares about cost -> speak in ROI terms
- End users care about convenience -> speak in experience terms

### 3. Take Control
- Not afraid to hold firm on pricing
- Push the client toward a decision (don't wait until they're ready)
- "I understand your concern, but in our experience, delay only allows risk to accumulate"

**Commercial Teaching Pitch Structure:**
1. **The Warmer** — Show you understand the client's world
2. **The Reframe** — Challenge their current assumptions ("You think the problem is X; it's actually Y")
3. **Rational Drowning** — Overwhelm rational thinking with data (scale, impact, urgency)
4. **Emotional Impact** — Tell a case study or story so they *feel* it
5. **The New Way** — Present the framework for the solution
6. **Your Solution** — Only now introduce your product

**vs SPIN:** SPIN guides the client to discover their own problem. Challenger proactively tells the client about a problem they didn't know they had. The two combine well: lead with a Challenger reframe, then deepen with SPIN I/N questions.

---

## Thomas-Kilmann Conflict Modes

**What:** Kenneth Thomas & Ralph Kilmann (1974) conflict-handling model. Categorizes five modes along two dimensions: "assertiveness" (concern for self) and "cooperativeness" (concern for others).

**Five Modes:**
```
 Assertive ^
           |   Competing        Collaborating
           |
           |
           |        Compromising
           |
           |
           |   Avoiding          Accommodating
           |
           +-------------------------------------> Cooperative
```

| Mode | When to Use | When to Avoid |
|------|------------|---------------|
| **Competing** | Urgent decisions, non-negotiable core interests | Long-term relationships, the other party has more power |
| **Collaborating** | Both parties' interests are important, there's time | Trivial issues, time pressure |
| **Compromising** | Roughly equal power, need a quick resolution | A better win-win exists |
| **Avoiding** | Issue is unimportant, need to cool down | Problem will escalate, core issues |
| **Accommodating** | Relationship matters more than the issue, you're wrong | Core interests at stake, risk of being exploited |

**Key Insight:** No single mode is always right. The most effective negotiators switch fluidly between all five modes.

**Example (Pricing Negotiation for an Enterprise Platform):**
- Client demands a 30% discount -> **Competing**: "This is value-based pricing. We don't discount."
- Client requests custom features -> **Collaborating**: "Let's see how we can combine existing modules to deliver what you need."
- Client requests a free POC -> **Compromising**: "Half-price POC, credited against the full contract."
- Client fixates on logo color -> **Accommodating**: "No problem, we'll adjust it."
- Client's legal team stalls the contract -> **Avoiding**: Advance the technical integration, circle back on contracts later.

---

## Multi-Issue Negotiation / Logrolling

**What:** Expanding the negotiation from a single issue (usually price) to multiple issues, creating mutual gains through strategic trades (logrolling).

**When:** Price is deadlocked and you want to expand the pie.

**Core Concept — Logrolling:**
- Each issue carries different "value" for each side
- Give away things that cost you little but are valuable to them
- Get back things that are valuable to you but cost them little

**Example (Enterprise Platform Contract Negotiation):**

| Issue | Value to Vendor | Value to Client |
|-------|----------------|-----------------|
| Price | High | High |
| Contract length | High (revenue stability) | Low (planning to use it anyway) |
| Logo rights | High (marketing collateral) | Low (indifferent) |
| Custom features | Low (build once, reuse) | High (prestige/functional need) |
| Payment terms | Medium (cash flow) | Medium (budget allocation) |

**Logrolling Strategy:**
```
You give: Custom features (low cost to you) + modest discount
You get: Two-year contract (revenue stability) + Logo rights (marketing value)
```

**vs Single-Issue Negotiation:** Single-issue = zero-sum (your gain is their loss). Multi-issue = positive-sum (trading creates mutual value).

---

## Negotiation Preparation Worksheet

**What:** A systematic pre-negotiation checklist. Preparation determines 80% of negotiation outcomes.

**Template:**

```
===============================================
        NEGOTIATION PREPARATION WORKSHEET
===============================================

1. Objectives
   - Ideal outcome: ________________
   - Acceptable outcome: ________________
   - Walk-away point: ________________

2. BATNA
   - My BATNA: ________________
   - Can it be improved? ________________
   - Their BATNA (estimated): ________________

3. ZOPA Estimate
   - My range: ________________
   - Their range (estimated): ________________
   - Is there a ZOPA? ________________

4. Interest Analysis
   - My core interests: ________________
   - Their core interests: ________________
   - Shared interests: ________________

5. Issue Inventory (Multi-Issue)
   - Issue 1: ________ My priority H/M/L  Theirs H/M/L
   - Issue 2: ________ My priority H/M/L  Theirs H/M/L
   - Issue 3: ________ My priority H/M/L  Theirs H/M/L
   
6. Logrolling Plan
   - What I can give (low cost/low value to me): ________________
   - What I want back (high value to me): ________________

7. Anchoring Strategy
   - First mover or second? ________________
   - Opening anchor: ________________
   - Supporting rationale: ________________

8. Concession Plan
   - First concession: ________ Condition: ________
   - Second concession: ________ Condition: ________
   - Third concession: ________ Condition: ________

9. Anticipated Tactics from the Other Side
   - ________________ -> My response: ________________
   - ________________ -> My response: ________________

10. Walk-Away Signals
    - Under what conditions do I leave? ________________
===============================================
```

---

## Power Dynamics in Negotiation

**What:** Power is not fixed — it is perceived. Manipulating the perception of power can alter negotiation outcomes.

**Six Sources of Negotiation Power:**

| Source | Definition | How to Leverage |
|--------|-----------|-----------------|
| **BATNA Power** | Strength of your alternatives | Strengthen BATNA before negotiations |
| **Information Power** | Knowing more than the other side | Do more research, ask more questions |
| **Referent Power** | The other side likes/respects you | Build rapport, find common ground |
| **Expert Power** | You're the authority in this domain | Demonstrate insight and expertise |
| **Legitimate Power** | Title, rank, rules | Cite policies, precedents, market standards |
| **Time Power** | Who is under more time pressure | Never reveal your deadlines |

**Key Insight — Strategy when power is imbalanced:**
- **When you're weaker:** Increase information, build relationships, slow the pace so they feel time pressure too
- **When you're stronger:** Don't exploit the advantage (it destroys long-term relationships) — use Principled Negotiation instead

---

## Cultural Dimensions in Negotiation

**What:** Erin Meyer (*The Culture Map*, 2014) and Hofstede's cross-cultural dimensions applied to negotiation contexts.

**Key Dimensions Affecting Negotiation:**

| Dimension | Low | High | Negotiation Impact |
|-----------|-----|------|--------------------|
| **High/Low Context** | US, Germany (direct, explicit) | Japan, Korea (implicit, face-saving) | In high-context cultures, "yes" may only mean "I heard you" |
| **Power Distance** | Nordics (flat hierarchy) | East Asia (hierarchical) | In high PD cultures, verify the counterpart has decision authority |
| **Individualism** | US (fast individual decisions) | Japan, China (slow consensus-building) | In collectivist cultures, don't pressure for a decision on the spot |
| **Uncertainty Avoidance** | US (move fast, iterate) | Japan, Germany (want a complete plan) | High UA clients need more detailed specs and risk analysis |
| **Long-term vs Short-term** | US (this quarter's numbers) | Japan, East Asia (relationship first) | In long-term cultures, invest time in the relationship before discussing business |

**East Asian Market Considerations:**
- Face (face > efficiency): Never embarrass the other party in a public setting
- Relationships (guanxi): Who you know often matters more than what you offer
- Indirect refusal: "Let us study this further" often means "No"
- Decision hierarchy: The person at the table may not have final authority
- Informal settings: Many real negotiations happen over dinner, not in the conference room

**Common Mistakes:**
- Assuming the whole world negotiates as directly as Americans
- In high-context cultures, interpreting the absence of "no" as "yes"
- Pressuring collectivist counterparts for fast decisions (they need to align internally)
- Ignoring the importance of informal settings (the real conversation often happens off-agenda)
