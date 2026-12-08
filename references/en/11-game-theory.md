# Game Theory

Game theory studies strategic interactions among rational decision-makers. The core question: **When my best choice depends on your choice, and your best choice depends on mine, how should we decide?**

---

## Foundational Concepts

### Nash Equilibrium

**What:** A set of strategies where every player, given that the other players' strategies remain unchanged, has no incentive to unilaterally deviate from their own strategy. Proposed by John Nash in 1950.

**Two types:**
- **Pure Strategy NE:** Each player chooses a definite action. Example: you go left, I go right.
- **Mixed Strategy NE:** Players randomize over actions according to a probability distribution. Example: in rock-paper-scissors, each option is played with 1/3 probability. Nash proved that **every finite game has at least one mixed strategy equilibrium**.

**When:** Analyzing the "stable outcome" of any strategic interaction. If the outcome is a Nash Equilibrium, no one has an incentive to deviate.

**Common Mistakes:**
- Nash Equilibrium does not equal the best outcome (the equilibrium of the Prisoner's Dilemma is lose-lose)
- A game may have multiple Nash Equilibria (additional mechanisms are needed to select among them)
- In a mixed strategy equilibrium, players aren't "choosing randomly" — they are making themselves unpredictable to opponents

---

## Classic Game Models

### Prisoner's Dilemma

**What:** Two players each choose to "cooperate" or "defect." Defection is the dominant strategy (regardless of what the other player does, defecting is always better than cooperating), but mutual defection produces a worse outcome than mutual cooperation.

**Payoff Matrix:**
```
              Player B
              Cooperate   Defect
Player A  Cooperate  (3, 3)       (0, 5)
          Defect     (5, 0)       (1, 1)  <-- Nash Equilibrium
```

**Core tension:** Individual rationality leads to collective irrationality. Everyone pursuing self-interest ends up worse off than if they had cooperated.

**Repeated Game dynamics change outcomes:**
- **Finite repetition with known end date:** Equilibrium is still mutual defection every round (backward induction)
- **Infinite repetition / uncertain end date:** Cooperation can become an equilibrium (Folk Theorem). The key is that **future payoffs must be sufficiently valuable** (discount factor must be high enough)

**Business cases:**
- **Price wars:** Coca-Cola vs Pepsi. Both cut prices (defect) and profits drop for everyone. But because it's a repeated game, the industry typically develops tacit pricing coordination.
- **Advertising arms race:** Everyone ramps up ad spending, market share stays flat, but profits decline.
- **Open-source contributions:** Every company wants to free-ride on others' open-source contributions, but if everyone free-rides, nothing gets contributed.

---

### Chicken / Hawk-Dove

**What:** Two players drive toward each other; the first to swerve is the "chicken" (loses face), but if neither swerves they both crash. This is an **anti-coordination game** — players receive the highest payoff by choosing the opposite action from their opponent.

**Payoff Matrix:**
```
              Player B
              Yield       Stand Firm
Player A  Yield       (3, 3)       (2, 4)  <-- NE
          Stand Firm  (4, 2)       (0, 0)
                      NE ^
```

**Two Nash Equilibria:** (Yield, Stand Firm) and (Stand Firm, Yield) — the question is who yields. There is also a mixed strategy equilibrium.

**Core logic:** What matters is not how strong you are, but whether you can **credibly convince the other side you won't back down** (brinkmanship).

**Business cases:**
- **Standards wars:** VHS vs Betamax, Blu-ray vs HD DVD. Both sides invest heavily and refuse to yield, causing massive market losses; one side yields and the winner takes all.
- **Market entry deterrence:** An incumbent threatens a price war (stands firm), but if the entrant believes the incumbent is bluffing, they enter anyway.
- **Labor-management standoffs:** A union vs management — if neither budges, it leads to a strike (lose-lose).

---

### Stag Hunt

**What:** Two hunters can hunt a stag together (high payoff but requires coordination) or each hunt a rabbit alone (low payoff but safe). This is a **coordination game** — both players choosing the same action is best.

**Payoff Matrix:**
```
              Player B
              Stag        Rabbit
Player A  Stag        (4, 4)       (0, 3)
          Rabbit      (3, 0)       (2, 2)
```

**Two Nash Equilibria:**
- (Stag, Stag) = **Payoff-dominant** (highest payoff)
- (Rabbit, Rabbit) = **Risk-dominant** (safest)

**Core tension:** Trust vs safety. Are you willing to take a risk to coordinate on a better outcome?

**Business cases:**
- **Industry standard cooperation:** Multiple companies jointly define a standard (hunt the stag) vs each going their own way (hunt the rabbit). The 5G standards consortium is a successful stag hunt.
- **Technology investment:** A team collectively adopts a new technology (high return but requires everyone's commitment) vs everyone sticking with familiar tools.
- **Enterprise AI adoption:** An entire company commits to AI (high return but requires organizational buy-in) vs each department running small experiments (safe but limited impact).

---

### Battle of the Sexes

**What:** Two players both want to coordinate (choose the same option), but they have different preferences about which option to coordinate on.

**Payoff Matrix:**
```
              Player B
              Option A    Option B
Player A  Option A    (3, 2)       (0, 0)
          Option B    (0, 0)       (2, 3)
```

**Two Pure NE:** (A, A) and (B, B). Coordination beats non-coordination, but whose preference prevails?

**Business cases:**
- **Technology selection:** The frontend team wants React; the backend team wants Vue. Using the same framework is better than using different ones — but who compromises?
- **Meeting scheduling:** The London team prefers morning meetings; the San Francisco team prefers afternoon meetings.
- **Post-merger integration:** Two companies need to unify ERP systems, but each prefers its own.

---

### Coordination Games

**What:** A broader category where players' payoffs depend on whether they can choose the same strategy. Stag Hunt and Battle of the Sexes are special cases.

**Core problem:** Multiple equilibria require a **focal point (Schelling point)** for coordination. Thomas Schelling's classic question: "If you had to meet a stranger in New York City tomorrow, where would you go?" — Most people choose Grand Central Station at noon.

**Business implications:**
- **Network effects:** The more people use a platform, the more valuable it becomes, attracting even more users. Choosing a platform is a coordination game.
- **Technology standards:** USB, HTTP, PDF are all successful coordination equilibria.
- **First-mover advantage:** In coordination games, whoever establishes the focal point first has an enormous advantage.

---

## Industrial Organization Games

### Cournot Competition (Quantity Competition)

**What:** Two (or more) firms simultaneously decide production quantities; the market price is determined by total output. Joseph Cournot, 1838.

**Core logic:**
- If I produce more, total output rises, prices fall, and your profit drops
- Equilibrium output falls between monopoly (lowest output, highest price) and perfect competition (highest output, lowest price)
- More firms in the market push the equilibrium closer to perfect competition

**When:** Industries where capacity commitments are the key strategic decision and prices are determined by the market (manufacturing, commodities, semiconductor capacity).

---

### Bertrand Competition (Price Competition)

**What:** Two firms simultaneously choose prices; consumers buy entirely from the cheaper firm. Joseph Bertrand, 1883.

**Bertrand Paradox:**
- With just two firms, the equilibrium price equals marginal cost (zero profit)!
- Why: You price at $10, I price at $9.99 and steal all customers. You cut further... down to cost.
- This explains why **markets for homogeneous products have extremely low profit margins**

**Breaking the Bertrand Paradox:**
- Product differentiation (imperfect substitutes)
- Capacity constraints (no need to cut prices when demand exceeds supply)
- Search costs (consumers don't compare every firm)
- Repeated game dynamics (tacit collusion to maintain high prices)

**When:** Markets where price is the primary competitive variable and products are homogeneous.

---

### Stackelberg Leadership (First-Mover Game)

**What:** One firm moves first (leader), and the other observes before acting (follower). This is a **sequential game**, not a simultaneous game. Heinrich von Stackelberg, 1934.

**Core logic:**
- The leader commits to high output first
- The follower sees high output, knows the remaining market space is limited, and must choose smaller output
- Leader profit > Follower profit > Either firm's profit in a Cournot equilibrium
- **This is the theoretical foundation for first-mover advantage**

**When:** There is a clear market pioneer, and the commitment is credible (e.g., the factory is already built).

**Business cases:**
- AWS invested massively in cloud infrastructure first (leader), forcing later entrants to compete in the remaining space
- TSMC invested first in advanced process capacity, forcing competitors to compete in mature process nodes

---

## Information Economics

### Signaling

**What:** The party with private information (informed party) conveys that information through costly actions. Michael Spence, 1973 (Nobel 2001).

**Classic case — Education as a signal:**
- A degree may not make you more productive, but it **signals** your ability
- Why it works: Higher-ability individuals acquire degrees at lower cost, leading to a **separating equilibrium:** high-ability people get degrees, low-ability people don't, and employers can distinguish between them

**Conditions for effective signals:**
1. Signal cost must be negatively correlated with quality (high-quality senders incur lower cost)
2. The signal must be observable and verifiable

**Business applications:**
- **Warranty as a quality signal:** High-quality products offer long warranties (low cost, since they rarely fail), and low-quality products can't afford to imitate
- **Brand advertising:** Spending heavily on advertising is itself a signal — "We have enough confidence in our product to invest this much"
- **Certifications / partner status:** AWS Advanced Partner or Google Cloud Partner status is a capability signal
- **Open-source contributions / technical writing:** Signals technical competence

---

### Screening

**What:** The party lacking information (uninformed party) designs mechanisms to get the other side to self-reveal. The reverse direction of Signaling. Joseph Stiglitz (Nobel 2001).

**Classic case — Insurance screening:**
- The insurer doesn't know whether you're high-risk or low-risk
- They design two plans: high deductible / low premium vs low deductible / high premium
- Low-risk people self-select the high-deductible plan (they rarely file claims), thus self-revealing

**Business applications:**
- **Good/Better/Best pricing:** This is fundamentally a screening menu — letting customers with different WTP self-sort
- **Multi-round interview process:** Each round is a screening mechanism; high-ability candidates pass at lower cost
- **Free trial to paid (Freemium):** Freemium is screening — those willing to pay self-reveal as high-value users

---

### Moral Hazard

**What:** **After** a contract is signed, one party changes behavior because their actions are unobservable (hidden action).

**Core structure:** A Principal hires an Agent, but cannot fully monitor the Agent's actions.

**Classic cases:**
- Driving more recklessly after buying insurance (losses borne by the insurer)
- Employees slacking off on a fixed salary (effort is unobservable)
- Banks making high-risk investments with depositors' money (Too Big to Fail — losses borne by the government)

**Solutions:**
- Performance bonuses / revenue sharing (incentive alignment)
- Monitoring mechanisms (auditing)
- Deductibles / co-insurance
- Reputation mechanisms in repeated games

**Business applications:**
- **Sales compensation design:** Fixed salary vs pure commission vs hybrid — the trade-off
- **Outsourcing contracts:** How do you ensure outsourced quality? Acceptance testing + milestone payments
- **Usage-based SaaS pricing:** Charging by usage aligns customer and provider incentives

---

### Adverse Selection

**What:** **Before** a contract is signed, one party has information the other doesn't (hidden information), causing market failure. George Akerlof, 1970 (Nobel 2001).

**Classic case — The Lemon Market:**
- Used car market: Sellers know quality; buyers don't
- Buyers are only willing to pay the "average quality" price
- Owners of high-quality cars find this unacceptable and exit the market. Only lemons remain. Buyers further lower their price. The cycle repeats.
- In the extreme case: **the market collapses entirely**

**Solutions:**
- Signaling (the seller proactively provides information)
- Screening (the buyer designs mechanisms to filter)
- Third-party certification / appraisal
- Warranties and return policies

**Business applications:**
- **Talent markets:** Good talent gets undervalued and leaves — a "bad drives out good" dynamic. Interviews and probation periods are screening mechanisms.
- **Insurance markets:** High-risk individuals are most eager to buy insurance, driving premiums up. Low-risk individuals exit. Premiums rise further.
- **B2B SaaS:** Buyers can't assess software quality upfront. Case studies + demos + trial periods serve as signaling/screening.

---

## Strategic Mechanisms

### Mechanism Design

**What:** "Reverse game theory." Rather than analyzing equilibria of existing games, you **design the rules of the game** so that the desired outcome becomes the equilibrium. Leonid Hurwicz, Roger Myerson, Eric Maskin (Nobel 2007).

**Core concepts:**
- **Incentive Compatibility:** Design the mechanism so that every participant's best strategy is to tell the truth / do the right thing
- **Revelation Principle:** Any mechanism can be transformed into a direct mechanism where participants honestly report their type

**Applications:**
- **Auction design:** Vickrey Auction (second-price auction) — bidding your true valuation is the optimal strategy
- **Voting mechanism design**
- **Internal markets / budget allocation:** Getting departments to honestly report their needs
- **Matching markets:** Medical residency matching (NRMP), kidney exchange

**When:** You have the authority to "design the rules of the game" (platform operators, managers, policymakers).

---

### Tit-for-Tat

**What:** In Robert Axelrod's 1984 computer tournament for the iterated Prisoner's Dilemma, the simplest strategy won: cooperate on the first round, then mirror the opponent's last action.

**Why it works:**
1. **Nice:** Cooperate first; never initiate defection
2. **Retaliatory:** Punish defection immediately
3. **Forgiving:** When the opponent returns to cooperation, you cooperate too
4. **Clear:** Rules are simple; the opponent can predict your behavior

**Variants:**
- **Generous Tit-for-Tat:** Occasionally forgive a defection (better in noisy environments)
- **Tit-for-Two-Tats:** Only retaliate after two consecutive defections (more lenient)

**Business applications:**
- **Supplier relationships:** Start cooperating; if quality drops, switch suppliers; if they improve, restore the relationship
- **Pricing strategy:** If a competitor cuts prices, follow; if they stabilize, hold steady (tacit collusion)
- **International trade:** Tariff retaliation strategies

---

### Backward Induction

**What:** A method for solving sequential games — start from the last move and reason backwards to the first.

**How:**
1. Identify the game's final decision point
2. What will that player choose? (The highest payoff option)
3. Knowing the final outcome, work backward to the best choice at the prior decision point
4. Repeat until you reach the first move

**Classic example — the Ultimatum Game:**
- Player A splits $100; Player B decides to accept or reject (rejection means both get $0)
- Backward induction: B accepts any positive amount, so A should offer only $1
- Experimental results: Humans don't play this way (fairness preferences), but the theoretical prediction remains analytically valuable

**When:** Any decision with a clear sequential order (negotiations, pricing, market entry).

---

### Credible Commitment

**What:** Making threats or promises credible through irreversible actions. A core concept from Thomas Schelling.

**Core logic:** The "burning bridges" strategy — cutting off your own retreat so the opponent believes you won't back down.

**Examples:**
- **Hernan Cortes burning his ships:** After arriving in Mexico, he burned his fleet. His soldiers knew there was no retreat, so they fought harder.
- **Capacity investment:** Building a large factory = committing to high-volume production. Competitors know you won't exit.
- **Long-term contracts:** Signing a long-term deal = committing not to switch.
- **Brand investment:** Spending heavily to build a brand = committing to maintain quality (otherwise the brand investment is wasted).

**Credibility conditions:**
1. The action must be irreversible (or the cost of reversal must be prohibitively high)
2. The opponent must be able to observe your action
3. The action must genuinely change your incentive structure

---

### Common Knowledge

**What:** Not just "everyone knows X," but "everyone knows that everyone knows X," and this recursion extends infinitely.

**Why it matters:**
- In coordination games, merely "knowing" isn't enough — it must be "common knowledge" for coordination to occur
- **The Emperor's New Clothes:** Everyone knows the emperor is naked, but until the child shouts it out, it isn't common knowledge — so no one dares act

**Business applications:**
- **Public announcement vs private communication:** Publicly announcing a price adjustment makes it common knowledge, so competitors are more likely to follow
- **Super Bowl advertising value:** It's not just about you seeing the ad — it's about you knowing that everyone else saw it too. Common knowledge turns the brand into a social topic.
- **The "elephant in the room":** Everyone knows a problem exists, but no one raises it in a public setting — it's not common knowledge, so collective action is impossible

---

## Advanced Game Models

### Zero-Sum vs Non-Zero-Sum

**What:** In a zero-sum game, one player's gain is exactly the other's loss (payoffs sum to zero). In a non-zero-sum game, cooperation can grow the pie, or conflict can shrink it.

**How to identify:**
- **Zero-sum:** Poker, litigation (what one party pays, the other receives), dividing a fixed pool
- **Positive-sum:** Trade, strategic alliances, platform ecosystems (cooperation creates new value)
- **Negative-sum:** Price wars, arms races (both sides lose; the total market shrinks)

**Why it matters:** Treating a non-zero-sum game as zero-sum ("for me to win, you must lose") is the most common strategic error. Most business situations are non-zero-sum — meaning win-win outcomes exist. Conversely, naively pursuing win-win in a truly zero-sum game will cost you.

**When:** The first step in analyzing any competition or negotiation — determine whether it's zero-sum or non-zero-sum to decide your fundamental strategic orientation.

---

### Minimax

**What:** John von Neumann's optimal solution for zero-sum games, proposed in 1928. Assume your opponent is perfectly rational and aims to make your situation as bad as possible. You pick the best option among all worst-case scenarios.

**How:**
1. List all your possible strategies
2. For each strategy, find your lowest payoff under the opponent's best response (min)
3. Choose the strategy whose minimum payoff is highest (max of min)

**When:** The optimal strategy in zero-sum games (guaranteed by theorem). Also used in extreme risk-aversion scenarios — litigation, military strategy, cybersecurity defense.

**Limitations:** Overly conservative in non-zero-sum games. By defending against the worst case, you may miss cooperative opportunities. If the opponent isn't fully adversarial, minimax leaves potential gains on the table.

---

### Dominant Strategy / IEDS

**What:** If a strategy is always better than all alternatives regardless of the opponent's choice, it is a **dominant strategy**. If a strategy is always worse than another in every scenario, it is a **dominated strategy**.

**Iterated Elimination of Dominated Strategies (IEDS):**
1. Check all players; find any dominated strategies
2. Eliminate them (rational players would never choose them)
3. In the reduced game, repeat steps 1-2
4. Repeat until nothing more can be eliminated — what remains is the set of possible outcomes

**Example:**
```
              B: Left    B: Center    B: Right
A: Top       (4,3)      (5,1)        (6,2)
A: Middle    (2,1)      (8,4)        (3,6)
A: Bottom    (3,0)      (9,6)        (2,8)
```
If B's "Left" is dominated by both "Center" and "Right," eliminate "Left," then analyze the reduced game...

**When:** The first step in analyzing any game. Check for a dominant strategy first (like "Defect" in the Prisoner's Dilemma) — if one exists, it immediately yields the equilibrium.

---

### Bayesian Games (Incomplete Information)

**What:** Players are uncertain about opponents' "types" — they may not know the other side's preferences, cost structure, or capabilities. John Harsanyi (Nobel 1994) introduced "Nature" as a virtual zeroth player who randomly assigns each player's type.

**Bayesian Nash Equilibrium (BNE):** Each player selects a strategy based on their own type and their **beliefs** about other players' types. Equilibrium requires: given your beliefs, your strategy is a best response; and beliefs must be consistent with the actual type distribution.

**Business cases:**
- **Procurement bidding:** You don't know the competitor's cost structure. You bid based on "my beliefs about the probability distribution of the competitor's costs."
- **M&A negotiations:** The buyer is uncertain about the target's true value. Bidding strategy depends on beliefs.
- **Market entry:** Uncertain whether the incumbent will actually launch a price war (tough type vs soft type). The incumbent's type is private information.

---

### Evolutionary Game Theory / ESS

**What:** Placing games in a population context. Instead of assuming individual rational decision-making, observe **which strategies survive the evolutionary process**. John Maynard Smith (1982) introduced the concept of ESS (Evolutionarily Stable Strategy).

**Core concepts:**
- **Replicator Dynamics:** The proportion of successful strategy users grows; the proportion of failing strategy users declines
- **ESS:** When most of the population uses strategy A, a small number of mutants switching to B perform worse. A is an ESS — it cannot be invaded.
- Not every Nash Equilibrium is an ESS (ESS is a stricter condition than NE)

**Business parallels:**
- **Market ecology:** Business strategies are like species — successful ones are imitated and spread; unsuccessful ones are eliminated. This isn't rational design but evolutionary selection.
- **Industry standard evolution:** It's not that everyone rationally picked the best standard; rather, whichever standard gets adopted first by enough people becomes the ESS — path dependence.
- **Corporate culture:** Behavioral patterns within organizations are ESS — once established, foreign "mutant behaviors" struggle to survive.
- **Pricing conventions:** Once an industry pricing model (e.g., SaaS monthly subscriptions) becomes an ESS, deviators are punished by the market.

---

### Repeated Games / Folk Theorem

**What:** The same game played multiple times. The Folk Theorem (Friedman, 1971) proves: **In infinitely repeated games, as long as players are sufficiently patient (discount factor delta close to 1), virtually any outcome better than the one-shot equilibrium can be sustained as an equilibrium through appropriate punishment strategies.**

**Core implications:**
- One-shot Prisoner's Dilemma: mutual defection is inevitable
- Infinite repetition (or uncertain end date): cooperation can be sustained
- **This is why cooperation in the real business world is far more common than one-shot theory predicts**

**Trigger Strategies:**

| Strategy | Rule | Properties |
|----------|------|-----------|
| **Grim Trigger** | Cooperate indefinitely; if the opponent defects once, defect forever | Most severe; highly credible but unforgiving |
| **Tit-for-Tat** | Mirror the opponent's last action | Nice, retaliatory, forgiving, clear |
| **Pavlov / Win-Stay-Lose-Shift** | Repeat last action if the outcome was good; switch if bad | Self-correcting |

**Conditions for sustaining cooperation:**
- Delta (patience / discount factor) must be high enough — future payoffs must matter sufficiently
- Opponents' actions must be observable (otherwise punishment can't be enforced)
- The number of players can't be too large (otherwise free-riding / monitoring becomes difficult)

**Business implications:**
- Tacit pricing coordination in an industry: "I won't cut prices as long as you don't either"
- Why breaking industry norms has severe consequences — you're tagged as "uncooperative" and punished by everyone
- Why new entrants are more likely to start price wars — they haven't yet established a repeated-game relationship
- Why concentrated markets (few players) tend to have higher margins than fragmented markets (many players)

---

### Bargaining Theory

**What:** Theoretical models for dividing surplus value between two parties.

**Nash Bargaining Solution (1950):**
- An axiomatic approach. Assumes both parties have a disagreement point (payoff from non-agreement = BATNA)
- Solution = maximize (u_A - d_A) x (u_B - d_B), where d is the non-agreement payoff
- **Core conclusion: The party with the better BATNA gets a larger share**
- Four axioms: Pareto efficiency, Symmetry, Scale invariance, Independence of irrelevant alternatives

**Rubinstein Bargaining (1982):**
- An alternating-offers model: A makes an offer, B accepts or rejects and counter-offers, A accepts or rejects, and so on
- Each round imposes a cost on both parties (time cost)
- **Equilibrium result:** The first mover has a slight advantage; the more patient party (higher delta) gets a larger share
- Under perfect information, there is a unique subgame perfect equilibrium

**Relationship to practical frameworks:** The BATNA/ZOPA concepts in 09-negotiation.md are operational frameworks. Nash Bargaining and Rubinstein provide their theoretical foundation — explaining **why** BATNA matters (it directly determines the equilibrium allocation) and **why** making the first offer is advantageous (Rubinstein first-mover advantage).

---

### War of Attrition

**What:** Two parties continuously pour in resources (time, money); the first to quit loses. The winner takes the prize, but both sides have already incurred enormous costs. This is a continuous-time game.

**Core logic:**
- Sunk costs keep accumulating, but rationally should not influence the decision (in practice, this is extremely hard)
- Equilibrium is a mixed strategy — at each moment, there is some probability of exiting
- Expected total costs often equal or exceed the prize value — the game's "rational outcome" involves massive waste

**Dollar Auction:** Martin Shubik's classic example. Auction off a $1 bill; the highest bidder wins, but **the second-highest bidder also pays and gets nothing**. The result frequently exceeds $1 — once invested, people are reluctant to quit.

**Business cases:**
- **Patent litigation:** Combined legal fees for both companies far exceed the amount in dispute
- **Market dominance contests:** Uber vs Lyft burning cash on subsidies to capture market share
- **Standards wars:** Two standards each pour money into promotion until one side can no longer afford to continue
- **Talent bidding wars:** Two companies keep raising offers to recruit the same candidate

**When to exit:** Rationally, only consider future expected costs and benefits; ignore sunk costs. But psychologically, this is extremely difficult for humans (see Sunk Cost Fallacy in 12-mental-models.md).

---

### Public Goods Game / Free Rider

**What:** A multi-player Prisoner's Dilemma. Each person can choose to "contribute" or "free-ride." The public good benefits everyone (non-excludable, non-rivalrous), but each individual's best strategy is to not contribute (let others pay).

**Core tension:** If too many people free-ride, the public good won't be provided (the provision problem).

**Mathematical structure:**
- N people, each with $10
- Money contributed to the public pool is multiplied by k (k > 1 but k < N), then distributed equally to everyone
- Individual optimum: don't contribute (pocket others' dividends)
- Collective optimum: everyone contributes (amplification effect)

**Solutions:**
- Mandatory contributions (taxes, dues, regulations)
- Repeated interaction + social pressure / reputation mechanisms
- Peer punishment (if you don't contribute, others ostracize you)
- Mechanism design — create incentives that make contributing the individually optimal strategy

**Business cases:**
- **Open-source software:** Large companies use but don't contribute. Organizations like the Linux Foundation address free-riding.
- **Trade associations / standards bodies:** Everyone benefits but no one wants to fund or staff them.
- **Team shirking:** Team-based performance bonuses create free-riding opportunities.
- **Market education:** Who pays to educate the market? The first mover pays; later entrants benefit.

---

### Matching Markets

**What:** Pairing problems in two-sided markets. Instead of using price mechanisms for allocation, matching uses preference-based pairing. The core algorithm is Gale-Shapley (Deferred Acceptance Algorithm), from Alvin Roth & Lloyd Shapley (Nobel 2012).

**Gale-Shapley Deferred Acceptance:**
1. Each proposer proposes to their most preferred partner
2. The proposed-to party tentatively accepts the best proposal and rejects others
3. Rejected proposers propose to their next preferred partner
4. Repeat until everyone is paired

**Stable Matching:** No pair exists where "both would prefer to be matched with each other over their current partners." No one has an incentive to privately switch.

**Core conclusion:** The proposing side gets a weakly better outcome.

**Business parallels:**
- **Platform markets:** Job platforms (LinkedIn), dating apps (Tinder), housing rentals — all fundamentally matching problems
- **Internal corporate:** Project assignments, cross-departmental collaboration pairing, mentorship programs
- **B2B supply chains:** Supplier-to-customer matching

---

### Winner's Curse

**What:** In a **common-value auction** (the item has the same value for everyone, but each person's estimate contains error), the winner is typically the highest bidder — and the highest bidder usually won because they **overestimated** the item's value. They win but overpay.

**Core logic:**
- Suppose 10 people each independently estimate value, with random error
- The winner = the person with the highest estimate = the one with the largest error (upward)
- Rational bidders should "shade" their bids: "If I win, it means my estimate was likely the highest — I probably overestimated" — so adjust downward

**Empirical evidence:**
- Acquirers in corporate M&A overpay by an average of 20-40%
- Winners of oil field drilling rights auctions frequently lose money
- In IPO allocations, shares you can actually get are often the ones others passed on

**Business applications and defenses:**
- **M&A:** Set a maximum bid ceiling, perform independent valuation, don't get caught up in the competitive frenzy
- **Procurement bidding:** Winning vendors frequently lose money on execution — do the full cost analysis before bidding
- **Talent market:** Offering the highest salary to win a candidate may mean you overvalued them
- **Real estate:** Properties with multiple bidders often get pushed above fair value

---

### Hotelling's Game (Spatial Competition / Minimum Differentiation)

**What:** Harold Hotelling (1929). Imagine a straight line (such as a beach) with consumers uniformly distributed. Two shops must choose their locations. Consumers go to the nearest shop.

**Nash Equilibrium:** Both shops cluster at the exact center — the **Principle of Minimum Differentiation**.

**Why:**
- If you're at the 1/4 mark on the left, you capture all left-side customers plus half the middle
- Your competitor moves slightly toward you to steal more middle customers
- Ultimately both are "pushed" to the center

**Extension — when maximum differentiation occurs:**
- When price competition is introduced (d'Aspremont et al., 1979), being too close triggers fierce price wars, so firms actually spread apart
- **Insight:** Whether product positioning should be differentiated depends on the main competitive dimension — location (proximity to customers) vs price

**Business parallels:**
- **Political centrist drift:** Candidates from both parties converge to the center (chasing swing voters)
- **Feature convergence:** Competing products' feature checklists look increasingly identical
- **Retail clustering:** Starbucks and Dunkin' or McDonald's and Burger King often open next to each other
- **TV programming:** Different networks broadcast similar shows in the same time slot to compete for viewers

---

### Entry Deterrence / Limit Pricing

**What:** An incumbent uses strategic behavior to prevent potential entrants from entering the market.

**Common tactics:**

| Tactic | Mechanism | Credibility |
|--------|-----------|-------------|
| **Limit Pricing** | Price low enough that entry is unprofitable | Medium (requires commitment to maintain low prices) |
| **Excess capacity investment** | Build more capacity than needed as a signal: "If you enter, I'll launch a price war" | High (capacity is a sunk cost = credible commitment) |
| **Patent walls** | File large numbers of related patents to raise entry costs | High (legal protection) |
| **Brand loyalty investment** | Heavy advertising forces entrants to spend even more to acquire customers | High (brand is a cumulative asset) |
| **Long-term contract lock-in** | Sign long-term deals with customers to reduce the addressable market for entrants | High (contracts are legally binding) |
| **Predatory Pricing** | Short-term loss-making price cuts to force the entrant out | Low (usually irrational + potentially illegal) |

**When:** You're an incumbent defending market position, or you're a challenger assessing whether market entry is viable.

**Key analysis point:** Is the incumbent's threat credible? If the entrant actually enters, is it still rational for the incumbent to execute the threat (e.g., wage a price war)? Non-credible threats will be ignored by rational entrants.

---

### Coopetition

**What:** Proposed by Adam Brandenburger & Barry Nalebuff (1996). Firms don't just purely compete or purely cooperate — they do **both simultaneously**. Analyzed through the **Value Net** model:

```
           Customers
              ^
Substitutors <-- Company --> Complementors
              v
           Suppliers
```

**PARTS Framework — Five ways to change the game:**

| Dimension | Question | Lever |
|-----------|----------|-------|
| **P**layers | Who is in the game? | Introduce new players to change the dynamics |
| **A**dded value | What unique value do you bring? | Increase your irreplaceability |
| **R**ules | What are the rules of the game? | Change contract terms, standards |
| **T**actics | How do you influence opponents' perceptions? | Information disclosure / concealment |
| **S**cope | Where are the game's boundaries? | Link to other games |

**Core principle:** Don't just find the best strategy within the existing game — **change the game itself**.

**Business cases:**
- **Samsung and Apple:** Samsung manufactures chips for Apple (cooperation in the supply chain) while competing with Apple in the smartphone market
- **Airline alliances:** Cooperate on code-sharing routes (expand network effects) while competing on individual routes
- **Google and Samsung:** Cooperate on Android ecosystem development while competing in hardware (Pixel vs Galaxy)
- **Semiconductor ecosystem:** TSMC manufactures chips for NVIDIA (cooperation) while NVIDIA's chip designs compete with other semiconductor firms' in-house designs

---

## Game Type Quick Reference

| Game | Core Tension | Equilibrium Properties | Business Parallel |
|------|-------------|----------------------|-------------------|
| Prisoner's Dilemma | Individual vs collective rationality | Lose-lose is the equilibrium | Price wars, ad arms races |
| Chicken | Who yields first | Two asymmetric equilibria | Standards wars, labor standoffs |
| Stag Hunt | Trust vs safety | Payoff-dominant vs Risk-dominant | Industry cooperation, tech investment |
| Battle of the Sexes | Whose preference prevails | Two equilibria | Tech selection, standard unification |
| Coordination | Choosing the same option | Multiple equilibria + focal point | Network effects, platform choice |
| Cournot | Quantity interaction | Between monopoly and competition | Manufacturing, capacity investment |
| Bertrand | Price competition | Equilibrium = marginal cost | Homogeneous markets |
| Stackelberg | First-mover advantage | Leader > Follower | Market leaders |
| Signaling | Information asymmetry (informed initiates) | Separating equilibrium | Brands, certifications, warranties |
| Screening | Information asymmetry (uninformed designs) | Self-revelation | Tiered pricing, trial periods |
| Zero-Sum | Your gain is my loss | Minimax | Litigation, poker |
| Bayesian | Uncertain opponent types | BNE (belief-based) | Procurement, M&A negotiation |
| Evolutionary | Strategies evolve across populations | ESS (stable strategy) | Industry conventions, market ecology |
| Repeated | Long-term interaction | Folk Theorem (cooperation sustainable) | Tacit coordination, industry norms |
| Bargaining | Dividing surplus value | Better BATNA = larger share | All bilateral negotiations |
| War of Attrition | Who quits first | Mixed strategy (random exit) | Subsidy wars, patent litigation |
| Public Goods | Free-riding vs contributing | Non-contribution is equilibrium | Open source, trade associations |
| Matching | Two-sided preference pairing | Stable matching | Platform markets, talent matching |
| Hotelling | Spatial differentiation | Minimum differentiation (cluster center) | Feature convergence, political centrism |
| Entry Deterrence | Incumbent vs entrant | Only credible threats work | Capacity investment, patent walls |
| Coopetition | Cooperation + competition coexist | Change the game's structure | Supply chain cooperation + market competition |

---

## Common Mistakes

- **Treating every competition as a Prisoner's Dilemma:** Sometimes it's Chicken (who yields first), sometimes Stag Hunt (a trust problem), sometimes a Coordination Game (need to unify standards). Identify the game structure before analyzing.
- **Ignoring repeated-game effects:** One-shot and repeated games have entirely different equilibria. The business world is mostly a repeated game, so cooperation is far more likely to emerge.
- **Assuming perfect rationality:** Humans are not perfectly rational (see behavioral economics). Game theory predictions are a baseline, not a perfect forecast.
- **Ignoring credibility:** Threats and promises must be credible to be effective. Empty threats don't affect equilibria.
- **Looking only at payoffs, ignoring information structure:** With the same payoffs, the equilibria under complete vs incomplete information are entirely different.
