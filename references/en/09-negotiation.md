# Negotiation Frameworks

---

## BATNA — Best Alternative to Negotiated Agreement

**What:** Your best fallback option if the negotiation fails. The stronger your BATNA, the more leverage you have at the table. Introduced by Roger Fisher & William Ury in *Getting to Yes* (1981).

**When:** Before any negotiation begins. Your BATNA sets the floor for what you'll accept.

**How to Use:**
1. **List all alternatives** (If this deal falls through, what can you do?)
2. **Evaluate the value of each alternative**
3. **Select the best one** = your BATNA
4. **Use BATNA to set your reservation price** (walk-away point)
5. **Try to improve BATNA before negotiating** (better BATNA = more leverage)

**Example (Selling an Enterprise SaaS Platform):**
```
If Acme Corp doesn't buy:
- Alternative A: Sell to another Fortune 500 company (value $X)
- Alternative B: Use this time for other client projects (value $Y)
- Alternative C: Use the demo as marketing content to generate more leads
→ BATNA = max(A, B, C)
→ Any offer below BATNA value should be rejected
```

**Key Insight:** When your BATNA is weak, the right move is to **improve it before negotiating**, not to lower your standards.

**Common Mistakes:**
- Not assessing the other side's BATNA (understanding their alternatives = understanding their floor)
- Treating hope as BATNA ("Maybe a better client will come along" is not a BATNA)
- Revealing that your BATNA is weak during negotiation

---

## ZOPA — Zone of Possible Agreement

**What:** The overlap between both parties' acceptable ranges. If your floor > their ceiling, there's no ZOPA = no deal is possible.

**When:** Determining whether a deal can realistically happen.

**Structure:**
```
Your range:   [Your floor ————————— Your ideal]
Their range:       [Their ideal ————————— Their ceiling]
                      ↑ ZOPA ↑
```

**Example:**
```
You want to sell your platform: floor $150K, ideal $220K
Client wants to buy: ideal $100K, ceiling $180K
ZOPA = $150K–$180K (a deal can close within this range)
```

**No ZOPA:**
```
Your floor $200K > Client's ceiling $180K → No ZOPA
Options: (1) Improve your BATNA so you can accept less  (2) Add value to raise their ceiling  (3) Walk away
```

**Common Mistakes:**
- Assuming that ZOPA existence means you'll close (ZOPA existing ≠ deal done)
- Looking only at price, ignoring other terms (payment terms, scope, contract length can all create ZOPA)
- Revealing your floor up front (always start from your ideal)

---

## Anchoring

**What:** The first number put on the table becomes the reference point; all subsequent discussion adjusts around it. A powerful effect recognized by both behavioral economics and negotiation theory.

**When:** Deciding whether to make the first offer or the counter-offer, setting pricing strategy.

**How:**
- **Anchor First:** When you have better market knowledge
- **Counter-Anchor:** When you're unsure about the other side's ZOPA
- **Counter an Anchor:** Don't micro-adjust their anchor — reset the reference point entirely

**Anchoring Tactics:**
1. **Set a high anchor:** Start from your ideal price, not your floor
2. **Back it up:** The anchor needs supporting evidence (market data, cost structure, comparable deals)
3. **Counter extreme anchors:** Don't accept their frame — put forward your own number

**Example:**
```
Bad: Client: "Our budget is only $80K" → You negotiate up from $80K
Good: Client: "Our budget is only $80K" → You: "For this scope and feature set, 
     the market rate is $180K–$220K" (re-anchor)
```

**Common Mistakes:**
- Getting trapped by the other side's anchor (adjusting from their number instead of proposing your own frame)
- Anchoring so extreme it destroys trust (an absurd number gets ignored)
- Not having reasons prepared to support your anchor

---

## Harvard Principled Negotiation

**What:** Roger Fisher & William Ury's four-principle negotiation framework from *Getting to Yes* (1981). Core idea: don't haggle over positions — find consensus around interests.

**When:** Any important negotiation, especially those involving long-term relationships.

**Four Principles:**

### 1. Separate People from the Problem
- Attack the problem, not the person
- Handle emotions: let the other side feel heard first
- Don't treat their position as a personal attack

### 2. Focus on Interests, Not Positions
- Position: "I want $200K"
- Interest: "I need to cover costs + reasonable margin + room for future expansion"
- Ask "Why?" and "Why not?" to uncover interests

**Example:**
```
Client's position: "You're too expensive"
Client's interests: (1) Limited budget (2) Worried no one will use it (3) Needs to justify ROI to leadership
→ Don't cut price — solve their interests: installment payments (1), POC first (2), provide ROI calculator (3)
```

### 3. Invent Options for Mutual Gain
- Don't divide a fixed pie (zero-sum) — make the pie bigger
- Brainstorm multiple options without judging too early
- Look for low-cost/high-value trades (things cheap for you but valuable to them)

### 4. Insist on Objective Criteria
- Support your position with market rates, precedents, fairness standards
- "I'm not asking for this price because I want to — it's the market rate for comparable solutions"
- Avoid a battle of wills

**Common Mistakes:**
- Thinking win-win means compromise (win-win is expanding the pie, not splitting it in half)
- Using only one principle and ignoring the other three (all four work together)
- Pretending a distributive negotiation (fixed pie) is integrative

---

## Concession Strategy

**What:** Tactical design for how and when to make concessions during negotiation.

**When:** When negotiation enters price tug-of-war.

**Rules:**

### 1. Start from your ideal price, not your floor
- Leave room for the other side to feel they "won"
- But have rationale supporting your starting price

### 2. Diminishing concession sizes
```
First concession:  $20K
Second concession: $10K
Third concession:  $3K
→ Signal: I'm nearing my limit
```
- Equal concessions ($10K every time) signal there's still room
- Diminishing concessions signal approaching the floor

### 3. Every concession must be traded for something
- "I can drop $10K, but I need payment upfront"
- "I can include maintenance, but the contract extends to two years"
- Never give without getting

### 4. Concede slowly
- Conceding too fast = signals the original price had padding
- "Let me think about it" before each concession (even if you've already decided)

**Common Mistakes:**
- Conceding too much at once (the other side thinks there's more room)
- Making unconditional concessions (giving away value for free)
- Increasing concession sizes (bigger each time → completely wrong signal)
- Conceding under pressure too quickly (appears to have no floor)

---

## SPIN Selling

**What:** A question-based selling method developed by Neil Rackham (1988) based on 35,000+ sales call data points. Core finding: in complex sales (B2B, high-ticket), asking questions is more effective than making statements.

**When:** B2B sales meetings, client discovery, any situation where you need to guide the client to recognize they have a problem.

**Four Question Types (in sequence):**

| Type | Function | Example (Selling a Governance Platform) |
|------|----------|---------------------------------------|
| **S — Situation** | Understand current state | "How many people currently use ChatGPT Enterprise?" |
| **P — Problem** | Surface pain points | "How do you currently track who inputs what? Have you encountered compliance risks?" |
| **I — Implication** | Amplify the consequences of the pain | "If a regulator requests complete usage records today, can you produce them?" |
| **N — Need-payoff** | Let the client articulate the solution's value | "If a platform could auto-generate compliance reports, what would that mean for your team?" |

**Key Insight:**
- **Too many S and P questions annoy people** (do your homework — don't ask what Google could answer)
- **I is the gold question:** Making the client feel the severity of the problem themselves is 10x more powerful than you telling them
- **N lets the client sell your product for you:** A benefit they articulate is more persuasive than one you state

**vs Traditional Selling:** Traditional selling = "demo features → handle objections." SPIN = "guide the problem → client recognizes the need themselves."

**Common Mistakes:**
- Too many S questions (turns into an interrogation)
- Skipping I and jumping to N (client hasn't felt the pain yet — pushing a solution gets rejected)
- Making I questions closed-ended ("This is a problem, right?" → change to "If this continues, what does it impact?")
- Answering N yourself ("Wouldn't that be valuable?" → change to "What would that mean for your team?")

---

## Challenger Sale

**What:** Matthew Dixon & Brent Adamson (CEB/Gartner, 2011) based on research with 6,000+ sales professionals. Key finding: the best salespeople aren't relationship builders — they're challengers.

**Five Sales Profiles:**

| Profile | Trait | Share of Top Performers |
|---------|-------|----------------------|
| Hard Worker | Outworks everyone | 10% |
| Relationship Builder | Cultivates networks | 7% |
| Lone Wolf | Goes solo, ignores playbook | 25% |
| Reactive Problem Solver | Customer service oriented | 18% |
| **Challenger** | **Educates clients, pushes for change** | **40%** |

**Three Core Challenger Behaviors:**

### 1. Teach
- Tell clients something they don't know (not a product pitch — an insight)
- "Did you know 60% of your peers already have AI governance programs in place?"
- Reframe the client's problem

### 2. Tailor
- Speak a different language for each stakeholder
- CIO cares about risk → use compliance language
- CFO cares about cost → use ROI language
- End users care about convenience → use experience language

### 3. Take Control
- Not afraid to hold firm on price
- Push the client toward a decision (don't wait until they're "ready")
- "I understand your concern, but in our experience, delay only compounds the risk"

**Commercial Teaching Pitch Structure:**
1. **The Warmer** — Demonstrate you understand the client's world
2. **The Reframe** — Challenge their current thinking ("You think the problem is X — it's actually Y")
3. **Rational Drowning** — Overwhelm rational thinking with data (scale, impact, urgency)
4. **Emotional Impact** — Tell a case or story so they *feel* it
5. **The New Way** — Present the solution framework
6. **Your Solution** — Only now introduce your product

**vs SPIN:** SPIN guides the client to discover their own problem. Challenger proactively tells the client about a problem they didn't know they had. The two combine well: Challenger reframe first, then SPIN I/N questions to deepen.

---

## Thomas-Kilmann Conflict Modes

**What:** Kenneth Thomas & Ralph Kilmann's (1974) conflict-handling model. Plots five modes along two dimensions: "assertiveness" (pursuing your own concerns) and "cooperativeness" (satisfying the other party's concerns).

**Five Modes:**
```
 Assertive ▲
           │   Competing        Collaborating
           │
           │
           │        Compromising
           │
           │
           │   Avoiding          Accommodating
           │
           └──────────────────────────→ Cooperative
```

| Mode | When to Use | When to Avoid |
|------|------------|---------------|
| **Competing** | Urgent decisions, non-negotiable core interests | Long-term relationships, the other side has more power |
| **Collaborating** | Both parties' interests matter, there's time | Trivial issues, time pressure |
| **Compromising** | Evenly matched parties, need quick resolution | A better win-win exists |
| **Avoiding** | Issue is unimportant, need to cool down | Problem will escalate, core issues |
| **Accommodating** | Relationship matters more than the issue, you're wrong | Core interests, risk of being exploited |

**Key Insight:** No single mode is always correct. The most effective negotiators fluidly switch between all five.

**Example (SaaS Pricing Negotiation):**
- Client demands 30% discount → **Competing:** "This is value-based pricing. We don't discount."
- Client requests a custom feature → **Collaborating:** "Let's see how we can combine existing modules to deliver what you need"
- Client requests a free POC → **Compromising:** "POC at half price, credited against the contract if you sign"
- Client nitpicks the logo color → **Accommodating:** "No problem, we'll adjust"
- Client's legal team drags on the contract → **Avoiding:** Push ahead on technical onboarding, loop back to the contract later

---

## Multi-Issue Negotiation / Logrolling

**What:** Expanding the negotiation from a single issue (usually price) to multiple issues, creating win-win through trade-offs (logrolling).

**When:** Price is deadlocked, you want to expand the pie.

**Core Concept — Logrolling:**
- Each issue has different "value" to each side
- Give away things that cost you little but are highly valued by them
- Get back things you value highly but cost them little

**Example (Enterprise Software Contract Negotiation):**

| Issue | Value to Seller | Value to Buyer |
|-------|----------------|---------------|
| Price | High | High |
| Contract length | High (revenue stability) | Low (will use it anyway) |
| Logo rights | High (marketing collateral) | Low (doesn't care) |
| Custom features | Low (build once, done) | High (needs it / prestige) |
| Payment terms | Medium (cash flow) | Medium (budget allocation) |

**Logrolling Strategy:**
```
You give: Custom features (low cost to you) + a small discount
You get: Two-year contract (revenue stability) + Logo rights (marketing value)
```

**vs Single-Issue Negotiation:** Single issue = zero-sum (your gain is their loss). Multi-issue = positive-sum (trading creates mutual benefit).

---

## Negotiation Preparation Worksheet

**What:** A systematic pre-negotiation checklist. Preparation determines 80% of negotiation outcomes.

**Template:**

```
═══════════════════════════════════════════
            NEGOTIATION PREP SHEET
═══════════════════════════════════════════

1. OBJECTIVES
   - Ideal outcome: ________________
   - Acceptable outcome: ________________
   - Walk-away point: ________________

2. BATNA
   - My BATNA: ________________
   - Can I improve it? ________________
   - Their BATNA (estimated): ________________

3. ZOPA ESTIMATE
   - My range: ________________
   - Their range (estimated): ________________
   - Is there a ZOPA? ________________

4. INTEREST ANALYSIS
   - My core interests: ________________
   - Their core interests: ________________
   - Shared interests: ________________

5. ISSUE LIST (Multi-Issue Negotiation)
   - Issue 1: ________ My priority H/M/L  Theirs H/M/L
   - Issue 2: ________ My priority H/M/L  Theirs H/M/L
   - Issue 3: ________ My priority H/M/L  Theirs H/M/L
   
6. LOGROLLING PLAN
   - What I can give (low cost/value to me): ________________
   - What I want back (high value to me): ________________

7. ANCHORING STRATEGY
   - First offer or counter? ________________
   - Opening anchor: ________________
   - Supporting rationale: ________________

8. CONCESSION PLAN
   - Concession 1: ________ In exchange for: ________
   - Concession 2: ________ In exchange for: ________
   - Concession 3: ________ In exchange for: ________

9. ANTICIPATED TACTICS FROM THE OTHER SIDE
   - ________________ → My response: ________________
   - ________________ → My response: ________________

10. WALK-AWAY SIGNALS
    - Under what conditions should I leave? ________________
═══════════════════════════════════════════
```

---

## Power Dynamics in Negotiation

**What:** Power isn't fixed — it's perceived. Manipulating power perception can change negotiation outcomes.

**Six Sources of Negotiation Power:**

| Source | Definition | How to Leverage |
|--------|-----------|----------------|
| **BATNA Power** | Strength of your alternatives | Strengthen BATNA before negotiating |
| **Information Power** | Knowing more than the other side | Do more research, ask more questions |
| **Referent Power** | The other side likes/respects you | Build rapport, find common ground |
| **Expert Power** | You're the authority in this domain | Demonstrate insight and knowledge |
| **Legitimate Power** | Title, role, rules | Cite policies, precedents, market standards |
| **Time Power** | Who's more pressed for time | Don't reveal your deadlines |

**Key Insight — Strategies when power is unequal:**
- **When you're weaker:** Increase information, build relationships, slow things down so they feel urgency too
- **When you're stronger:** Don't overpower (damages long-term relationships) — use Principled Negotiation instead

---

## Cultural Dimensions in Negotiation

**What:** Erin Meyer's (*The Culture Map*, 2014) and Hofstede's cross-cultural dimensions applied to negotiation.

**Key Dimensions Affecting Negotiation:**

| Dimension | Low | High | Negotiation Impact |
|-----------|-----|------|-------------------|
| **High/Low Context** | US, Germany (explicit, direct) | Japan, Brazil (implicit, face-saving) | In high-context cultures, "yes" may only mean "I heard you" |
| **Power Distance** | Nordics (flat hierarchy) | East Asia, Middle East (hierarchical) | In high PD cultures, verify the counterpart has decision authority |
| **Individualism** | US (fast individual decisions) | Japan, South Korea (slow group consensus) | In collectivist cultures, don't push for on-the-spot decisions |
| **Uncertainty Avoidance** | US, UK (act first, adjust later) | Japan, Germany (need a complete plan) | High UA clients need more detailed specs and risk analysis |
| **Long-term vs. Short-term** | US (this quarter's numbers) | Japan, China (relationship first) | In long-term cultures, invest time building the relationship before talking business |

**Cross-Cultural Negotiation Best Practices:**
- Face (preservation > efficiency): Never embarrass the other side in front of others
- Relationship capital: In many cultures, being right matters less than being trusted
- Indirect refusal: "Let us study this further" may mean "No"
- Decision layers: The person at the table may not have final decision authority
- Informal channels: Some of the most important negotiation happens at dinners, golf courses, or side conversations

**Common Mistakes:**
- Assuming everyone negotiates like Americans (direct, transactional)
- In high-context cultures, treating the absence of "no" as a "yes"
- Pressuring collectivist counterparts for fast decisions (they need to align internally first)
- Ignoring the importance of informal settings (in many cultures, the "real conversation" happens off the record)
