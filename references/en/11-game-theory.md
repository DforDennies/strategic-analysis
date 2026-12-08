# Game Theory

Game theory studies strategic interactions among rational decision-makers. The core question: **When my best choice depends on your choice, and your best choice depends on mine, how should we decide?**

---

## Foundational Concepts

### Nash Equilibrium

**What:** A set of strategies where every player, given that all others' strategies remain fixed, has no incentive to unilaterally change their own strategy. Proposed by John Nash in 1950.

**Two types:**
- **Pure Strategy NE:** Each player selects one definite action. Example: you go left, I go right.
- **Mixed Strategy NE:** Players randomize over actions with a probability distribution. Example: in rock-paper-scissors, each option is played with 1/3 probability. Nash proved that **every finite game has at least one mixed strategy equilibrium**.

**When:** Analyzing the "stable outcome" of any strategic interaction. If the outcome is a Nash Equilibrium, no one has an incentive to deviate.

**Common Mistakes:**
- Nash Equilibrium ≠ the best outcome (the Prisoner's Dilemma equilibrium is mutual loss)
- A game may have multiple Nash Equilibria (additional mechanisms needed to select among them)
- In mixed strategy equilibria, players aren't "choosing randomly" — they're making themselves unpredictable to opponents

---

## Classic Game Models

### Prisoner's Dilemma

**What:** Two players each choose between "cooperate" or "defect." Defection is the dominant strategy (regardless of what the other player does, defecting is always better), but mutual defection produces a worse outcome than mutual cooperation.

**Payoff Matrix:**
```
                Player B
                Cooperate   Defect
Player A  Cooperate  (3, 3)      (0, 5)
          Defect     (5, 0)      (1, 1)  ← Nash Equilibrium
```

**Core tension:** Individual rationality → collective irrationality. Each person pursues self-interest, yet the result is worse than cooperation.

**Repeated Game changes the outcome:**
- **Finite repetitions with known end date:** Equilibrium remains mutual defection every round (backward induction)
- **Infinite repetitions / uncertain end date:** Cooperation can become an equilibrium (Folk Theorem). The key is that **future payoffs must be sufficiently valuable** (discount factor high enough)

**Business Examples:**
- **Price wars:** Coca-Cola vs. Pepsi. Both cut prices (defect) → profits collapse. But because it's a repeated game, the industry typically develops implicit pricing norms.
- **Advertising arms race:** Everyone increases ad spending → market share unchanged but profits decline.
- **Open-source contributions:** Every company wants to free-ride on others' open-source work, but if everyone free-rides, nobody contributes.

---

### Chicken / Hawk-Dove

**What:** Two players race toward each other; the first to swerve is the "chicken" (loses face), but if neither swerves, both crash. This is an **anti-coordination game** — players get the highest payoff by choosing the action opposite to their opponent's.

**Payoff Matrix:**
```
                Player B
                Yield       Stand Firm
Player A  Yield       (3, 3)      (2, 4)  ← NE
          Stand Firm  (4, 2)      (0, 0)
                      NE ↑
```

**Two Nash Equilibria:** (Yield, Stand Firm) and (Stand Firm, Yield) — the question is: who yields? Plus one mixed strategy equilibrium.

**Core logic:** What matters isn't how strong you are, but whether you can **credibly convince your opponent you won't back down** (brinkmanship).

**Business Examples:**
- **Standards wars:** VHS vs. Betamax, Blu-ray vs. HD DVD. Both sides invest heavily and refuse to yield → massive market losses; one side backs down → winner takes all.
- **Market entry threats:** An incumbent threatens a price war (stands firm), but if the entrant believes it's a bluff, they'll enter anyway.
- **Labor negotiations stalemate:** Union vs. management — if neither budges, it's a strike (lose-lose).

---

### Stag Hunt

**What:** Two hunters can hunt a stag together (high reward but requires coordination) or each hunt a rabbit alone (low reward but safe). This is a **coordination game** — both players do best when they choose the same action.

**Payoff Matrix:**
```
                Player B
                Stag        Rabbit
Player A  Stag        (4, 4)      (0, 3)  
          Rabbit      (3, 0)      (2, 2)  
```

**Two Nash Equilibria:**
- (Stag, Stag) = **Payoff-dominant** (highest reward)
- (Rabbit, Rabbit) = **Risk-dominant** (safest)

**Core tension:** Trust vs. safety. Are you willing to take the risk to coordinate for a better outcome?

**Business Examples:**
- **Industry standard cooperation:** Multiple companies jointly define a standard (hunt stag) vs. each doing their own thing (hunt rabbit). The 5G standards alliance is a successful stag hunt.
- **Technology investment:** A team collectively learns a new technology stack (high return but requires everyone's commitment) vs. each person using familiar tools.
- **Enterprise AI adoption:** Company-wide AI rollout (high return but requires organizational commitment) vs. each department running small experiments (safe but limited impact).

---

### Battle of the Sexes

**What:** Two players both want to coordinate (choose the same option), but they have different preferences about which option to coordinate on.

**Payoff Matrix:**
```
                Player B
                Option A    Option B
Player A  Option A  (3, 2)      (0, 0)
          Option B  (0, 0)      (2, 3)
```

**Two Pure NE:** (A, A) and (B, B). Coordination beats non-coordination, but whose preference wins?

**Business Examples:**
- **Technology selection:** The frontend team wants React; the backend team wants Vue. Using the same framework is better than each using different ones — but who compromises?
- **Meeting scheduling:** The London team wants morning meetings; the San Francisco team wants afternoon meetings.
- **Post-merger integration:** Two merged companies need to unify ERP systems, but each prefers their own.

---

### Coordination Games

**What:** A broader category where players' payoffs depend on whether they can choose the same strategy. Stag Hunt and Battle of the Sexes are special cases.

**Core challenge:** Multiple equilibria → requires a **focal point (Schelling point)** for coordination. Thomas Schelling's classic question: "If you had to meet a stranger in New York tomorrow, where would you go?" → Most people choose Grand Central Terminal at noon.

**Business Implications:**
- **Network Effects:** More users on a platform → more valuable the platform → more users join. Choosing a platform is a coordination game.
- **Technical standards:** USB, HTTP, PDF are all successful coordination equilibria.
- **First-mover advantage:** In coordination games, whoever establishes the focal point first has enormous advantage.

---

## Industrial Organization Games

### Cournot Competition

**What:** Two (or more) firms simultaneously decide production quantities; market price is determined by total output. Joseph Cournot, 1838.

**Core logic:**
- I produce more → total output rises → price falls → your profit drops
- Equilibrium quantity falls between monopoly (least output, highest price) and perfect competition (most output, lowest price)
- More firms → equilibrium approaches perfect competition

**When:** Industries where capacity commitments are the key decision and prices are market-determined (manufacturing, commodities, semiconductor fab capacity).

---

### Bertrand Competition

**What:** Two firms simultaneously set prices; consumers buy entirely from the cheaper firm. Joseph Bertrand, 1883.

**Bertrand Paradox:**
- With just two firms, the equilibrium price equals marginal cost (zero profit)!
- Because: you price at $10 → I price at $9.99 and take all your customers → you cut further → ... → both price down to cost
- This explains why **homogeneous product markets have extremely low margins**

**Breaking the Bertrand Paradox:**
- Product differentiation (imperfect substitutes)
- Capacity constraints (no need to cut prices when demand exceeds supply)
- Search costs (consumers don't compare every firm)
- Repeated game dynamics (implicit coordination to maintain higher prices)

**When:** Markets where price is the primary competitive variable and products are homogeneous.

---

### Stackelberg Leadership

**What:** One firm acts first (leader), the other observes and then responds (follower). This is a **sequential game**, not a simultaneous one. Heinrich von Stackelberg, 1934.

**Core logic:**
- Leader commits to high output first
- Follower sees high output → knows market space is limited → chooses a smaller quantity
- Leader profit > Follower profit > Either firm's profit in Cournot equilibrium
- **The theoretical foundation for first-mover advantage**

**When:** Markets with a clear first mover, and the commitment is credible (e.g., factory already built).

**Business Examples:**
- Amazon invested massively in cloud infrastructure first (leader) → later entrants compete for remaining market space
- TSMC invested first in advanced process capacity → competitors were forced to compete in mature processes

---

## Information Economics

### Signaling

**What:** The party with private information (informed party) conveys that information through costly actions. Michael Spence, 1973 (Nobel 2001).

**Classic Example — Education as a Signal:**
- A degree doesn't necessarily make you more productive, but it **signals** your ability
- Why it works: High-ability individuals acquire degrees at lower cost → **separating equilibrium:** high-ability get educated, low-ability don't → employers can distinguish

**Conditions for effective signals:**
1. Signal cost must be negatively correlated with quality (cheaper for high-quality to send)
2. Signal must be observable and verifiable

**Business Applications:**
- **Warranty = quality signal:** High-quality products offer long warranties (low cost, since they rarely break) → low-quality products can't afford to imitate
- **Brand advertising:** Spending large sums on advertising is itself a signal — "we're confident enough in our product to invest this much"
- **Certifications / partner status:** AWS Advanced Partner or Google Cloud Partner = capability signal
- **Open-source contributions / technical writing:** Signals technical competence

---

### Screening

**What:** The uninformed party designs mechanisms to get the other side to self-reveal. The reverse direction of Signaling. Joseph Stiglitz (Nobel 2001).

**Classic Example — Insurance Screening:**
- The insurer doesn't know if you're high-risk or low-risk
- Designs two plans: high deductible / low premium vs. low deductible / high premium
- Low-risk individuals self-select the high-deductible plan (since they rarely file claims) → self-revelation

**Business Applications:**
- **Good/Better/Best pricing:** This is fundamentally a screening menu — letting customers with different willingness-to-pay self-sort
- **Interview process:** Multi-round interviews = screening mechanism; high-ability candidates pass at lower cost
- **Free trial → paid conversion:** Freemium is screening — users willing to pay self-reveal as high-value

---

### Moral Hazard

**What:** **After** a contract is signed, one party changes behavior because their actions are unobservable (hidden action).

**Core structure:** A Principal hires an Agent, but cannot fully monitor the Agent's actions.

**Classic Examples:**
- Driving less carefully after buying insurance (because losses are covered by the insurer)
- Employees slacking off on a fixed salary (because effort level is unobservable)
- Banks making high-risk investments with depositors' money (too big to fail → losses borne by the government)

**Solutions:**
- Performance bonuses / revenue sharing (incentive alignment)
- Monitoring mechanisms (auditing)
- Deductibles / co-insurance (shared risk)
- Reputation mechanisms in repeated interactions

**Business Applications:**
- **Commission structure design:** Fixed salary vs. pure commission vs. hybrid — the trade-off spectrum
- **Outsourcing contracts:** How to ensure outsourced vendor quality? → Acceptance criteria + milestone-based payments
- **Usage-based SaaS pricing:** Pay-per-use aligns customer and provider incentives

---

### Adverse Selection

**What:** **Before** a contract is signed, one party possesses information the other doesn't (hidden information), causing market failure. George Akerlof, 1970 (Nobel 2001).

**Classic Example — The Market for Lemons:**
- Used car market: sellers know the car's quality, buyers don't
- Buyers will only pay the "average quality" price
- High-quality car owners feel shortchanged and exit → market fills with lemons → buyers lower prices further → vicious cycle
- Extreme case: **the market collapses entirely**

**Solutions:**
- Signaling (seller proactively provides information)
- Screening (buyer designs mechanisms to filter)
- Third-party certification / appraisal
- Warranties and return policies

**Business Applications:**
- **Talent markets:** Good talent is undervalued → leaves → Gresham's Law in action. Interviews + probation periods = screening.
- **Insurance markets:** High-risk individuals are most eager to buy insurance → premiums rise → low-risk individuals drop out → premiums rise further
- **B2B SaaS:** Customers can't assess software quality → Case studies + demos + free trials = signaling/screening

---

## Strategic Mechanisms

### Mechanism Design

**What:** "Reverse game theory." Instead of analyzing the equilibrium of an existing game, you **design the rules of the game** so that your desired outcome becomes the equilibrium. Leonid Hurwicz, Roger Myerson, Eric Maskin (Nobel 2007).

**Core Concepts:**
- **Incentive Compatibility:** Design mechanisms so that each participant's best strategy is to tell the truth / do the right thing
- **Revelation Principle:** Any mechanism can be transformed into a direct mechanism where participants honestly report their type

**Applications:**
- **Auction design:** Vickrey Auction (second-price auction) → truthful bidding is the dominant strategy
- **Voting mechanism design**
- **Internal markets / budget allocation:** Getting departments to honestly report their needs
- **Matching markets:** Medical residency matching, kidney exchange programs

**When:** You have the power to "design the rules of the game" (platform operators, managers, policymakers).

---

### Tit-for-Tat

**What:** In Robert Axelrod's 1984 computer tournament of repeated Prisoner's Dilemma, the simplest strategy won: cooperate on the first round, then copy whatever the opponent did in the previous round.

**Why it works:**
1. **Nice:** Starts with cooperation, never strikes first
2. **Retaliatory:** If the opponent defects, punish immediately
3. **Forgiving:** If the opponent returns to cooperation, you do too
4. **Clear:** Rules are simple; the opponent can predict your behavior

**Variants:**
- **Generous Tit-for-Tat:** Occasionally forgives opponent's defection (performs better in noisy environments)
- **Tit-for-Two-Tats:** Only retaliates after two consecutive defections (more tolerant)

**Business Applications:**
- **Supplier relationships:** Start cooperatively; if quality drops, switch suppliers; if they improve, restore the relationship
- **Pricing strategy:** If a competitor cuts prices, follow; if they stabilize, hold steady (implicit collusion)
- **International trade:** Tariff retaliation strategies

---

### Backward Induction

**What:** Method for solving sequential games — start reasoning from the last move and work backward to the first.

**How:**
1. Find the game's last decision point
2. What will that player choose? (The highest payoff)
3. Knowing the final outcome, deduce the optimal choice at the previous decision point
4. Repeat until you reach the first move

**Classic Example — Ultimatum Game:**
- Player A splits $100; Player B decides to accept or reject (rejection means both get $0)
- Backward induction: B accepts any positive amount → A should offer just $1
- Experimental results: Humans don't play this way (fairness preferences), but the theoretical prediction still has analytical value

**When:** Any decision with a clear sequential order (negotiations, pricing, market entry).

---

### Credible Commitment

**What:** Making threats or promises believable through irreversible actions. A core concept from Thomas Schelling.

**Core logic:** The "burning bridges" strategy — eliminate your own escape route so opponents believe you won't back down.

**Examples:**
- **Hernan Cortes burning his ships:** After arriving in Mexico, he burned the fleet → soldiers knew there was no retreat → fought harder
- **Capacity investment:** Building a large factory = committing to high production volume → competitors know you won't exit
- **Long-term contracts:** Signing a long contract = committing to stay
- **Brand investment:** Spending heavily on brand building = committing to quality (otherwise the brand investment is wasted)

**Credibility conditions:**
1. The action must be irreversible (or reversal cost must be extremely high)
2. The opponent must be able to observe the action
3. The action must genuinely change your incentive structure

---

### Common Knowledge

**What:** Not just "everyone knows X," but "everyone knows that everyone knows X," and this recursion extends infinitely.

**Why it matters:**
- In coordination games, merely "knowing" isn't enough — it must be "common knowledge" for coordination to happen
- **The Emperor's New Clothes:** Everyone knows the emperor is naked, but until the child shouts it out, it isn't common knowledge → no one dares act

**Business Applications:**
- **Public announcement vs. private communication:** Publicly announcing a price change → becomes common knowledge → competitors more likely to follow
- **Super Bowl advertising value:** It's not just about you seeing the ad, but knowing that everyone else saw it too → common knowledge → the brand becomes a social topic
- **The "elephant in the room":** Everyone knows a problem exists, but nobody brings it up publicly → not common knowledge → no collective action possible

---

## Advanced Game Models

### Zero-Sum vs Non-Zero-Sum

**What:** In a zero-sum game, one player's gain exactly equals the other's loss (payoffs sum to zero). In non-zero-sum games, cooperation can enlarge the pie, or conflict can shrink it.

**How to tell:**
- **Zero-sum:** Poker, lawsuits (what one side pays, the other receives), fixed-sum negotiations
- **Positive-sum:** Trade, strategic alliances, platform ecosystems (cooperation creates new value)
- **Negative-sum:** Price wars, arms races (both sides lose; total market value shrinks)

**Why it matters:** Treating a non-zero-sum game as zero-sum ("for me to win, you must lose") is the most common strategic error. Most business situations are non-zero-sum — meaning win-win opportunities exist. Conversely, treating a zero-sum game as positive-sum (naively pursuing win-win) can also lead to losses.

**When:** The first step in analyzing any competition or negotiation — determine whether it's zero-sum or not, then set your basic strategic orientation.

---

### Minimax

**What:** John von Neumann's optimal solution method for zero-sum games, proposed in 1928. Assumes the opponent is perfectly rational and aims to make your situation as bad as possible; you choose the best of all worst-case scenarios.

**How:**
1. List all your possible strategies
2. For each strategy, find the lowest payoff given the opponent's best response (min)
3. Choose the strategy with the highest minimum payoff (max of min)

**When:** Optimal strategy in zero-sum games (guaranteed by theorem). Also used in extreme risk-aversion scenarios — litigation, military strategy, cybersecurity defense.

**Limitations:** Overly conservative in non-zero-sum games. By defending against the worst case, you may miss cooperation opportunities. If the opponent isn't fully adversarial, minimax causes you to forfeit potential gains.

---

### Dominant Strategy / IEDS

**What:** If a strategy is always better than alternatives regardless of what the opponent does → **dominant strategy**. If a strategy is always worse than another in all scenarios → **dominated strategy**.

**Iterated Elimination of Dominated Strategies (IEDS):**
1. Check all players; find any dominated strategies
2. Remove them (rational players would never choose them)
3. In the simplified game, repeat steps 1-2
4. Continue until no more can be removed → what remains is the set of possible outcomes

**Example:**
```
              B: Left   B: Center   B: Right
A: Top       (4,3)     (5,1)       (6,2)
A: Middle    (2,1)     (8,4)       (3,6)
A: Bottom    (3,0)     (9,6)       (2,8)
```
If B's "Left" is dominated by "Center" and "Right" → remove "Left" → simplify and repeat...

**When:** The first step in analyzing any game. Check for dominant strategies first (like "Defect" in the Prisoner's Dilemma); if one exists, the equilibrium follows immediately.

---

### Bayesian Games (Incomplete Information)

**What:** Players are uncertain about opponents' "types" — they may not know the other side's preferences, cost structure, or capabilities. John Harsanyi (Nobel 1994) introduced "Nature" as a virtual player zero who randomly assigns each player's type.

**Bayesian Nash Equilibrium (BNE):** Each player chooses a strategy based on their own type and their **beliefs** about others' types. Equilibrium requires: given your beliefs, your strategy is a best response; and beliefs must be consistent with the actual type distribution.

**Business Examples:**
- **Competitive bidding:** You don't know the competitor's cost structure → must bid based on "my belief about the probability distribution of their costs"
- **M&A negotiations:** The buyer is uncertain about the target company's true value → bidding strategy depends on beliefs
- **Market entry:** Uncertain whether the incumbent will actually launch a price war (aggressive type vs. accommodating type) → the incumbent's type is private information

---

### Evolutionary Game Theory / ESS

**What:** Places games in a population context. Instead of assuming individual rational decision-making, it observes **which strategies survive through evolution**. John Maynard Smith (1982) introduced the ESS (Evolutionarily Stable Strategy) concept.

**Core Concepts:**
- **Replicator Dynamics:** The proportion of successful strategy users grows; failing strategy users shrink
- **ESS:** When most of the population uses strategy A, a small group of mutants switching to B performs worse → A is ESS → A cannot be invaded
- Not every Nash Equilibrium is an ESS (ESS is a stricter criterion)

**Business Parallels:**
- **Market ecology:** Business strategies are like species — successful ones are imitated and spread; failing ones are eliminated. Not rational design, but evolutionary selection.
- **Industry standard evolution:** Not everyone rationally chose the best standard; whichever gets adopted by enough people first becomes the ESS → path dependence
- **Corporate culture:** Behavioral patterns within organizations are ESS — once established, "mutant behaviors" from outside have difficulty surviving
- **Pricing conventions:** Industry pricing models (e.g., SaaS monthly subscriptions) once they become ESS, deviators get punished by the market

---

### Repeated Games / Folk Theorem

**What:** The same game played multiple times. The Folk Theorem (Friedman, 1971) proves: **in infinitely repeated games, as long as players are patient enough (discount factor delta close to 1), nearly any outcome better than the one-shot equilibrium can be sustained as an equilibrium through appropriate punishment strategies.**

**Core implication:**
- One-shot Prisoner's Dilemma → inevitable defection
- Infinite repetition (or uncertain end date) → cooperation can be sustained
- **This is why cooperation in the real business world is far more common than one-shot theory predicts**

**Trigger Strategies:**

| Strategy | Rule | Characteristics |
|----------|------|-----------------|
| **Grim Trigger** | Cooperate throughout; if opponent defects once, defect forever | Harshest; highly credible but unforgiving |
| **Tit-for-Tat** | Mirror opponent's last-round action | Nice, retaliatory, forgiving, clear |
| **Pavlov / Win-Stay-Lose-Shift** | Repeat last action if outcome was good; switch if bad | Self-correcting |

**Conditions for sustained cooperation:**
- Delta (patience / discount factor) high enough → future payoffs matter sufficiently
- Ability to observe the opponent's actions (otherwise punishment can't be enforced)
- Number of players can't be too large (otherwise free-riding / monitoring becomes difficult)

**Business Implications:**
- Implicit pricing norms in an industry: "I won't cut prices as long as you don't either"
- Why disrupting industry conventions has severe consequences — you get labeled a "non-cooperator" and everyone punishes you
- Why new entrants are more likely to start price wars — they haven't yet established repeated-game relationships
- Why concentrated markets (few players) typically have higher profit margins than fragmented ones (many players)

---

### Bargaining Theory

**What:** Theoretical models for how two parties divide a surplus.

**Nash Bargaining Solution (1950):**
- An axiomatic approach. Assumes both sides have a disagreement point (the payoff from not cooperating = BATNA)
- Solution = maximize (u_A - d_A) x (u_B - d_B), where d is the non-cooperation payoff
- **Core conclusion: whoever has the better BATNA gets a larger share**
- Four axioms: Pareto efficiency, symmetry, scale invariance, independence of irrelevant alternatives

**Rubinstein Bargaining (1982):**
- Alternating offers model: A makes an offer → B accepts or rejects and counter-offers → A accepts or rejects → ...
- Each round, both parties incur delay costs (time cost)
- **Equilibrium result:** The first mover has a slight advantage; the more patient player (higher delta) gets a larger share
- Under perfect information, there is a unique subgame perfect equilibrium

**Relationship to practical frameworks:** The BATNA/ZOPA concepts from negotiation practice (see 09-negotiation.md) are the operational frameworks. Nash Bargaining and Rubinstein provide their theoretical foundation — explaining **why** BATNA matters (it directly affects the equilibrium split) and **why** making the first offer is advantageous (Rubinstein first-mover advantage).

---

### War of Attrition

**What:** Two parties continuously invest resources (time, money); the first to quit loses. The winner claims the prize, but both sides have already incurred substantial costs. A continuous-time game.

**Core logic:**
- Sunk costs keep accumulating, but rationally should not affect decisions (practically very hard to follow)
- Equilibrium is a mixed strategy — at each moment, exit with some probability
- Expected total costs often equal or exceed the prize value → the "rational outcome" is massive waste

**Dollar Auction:** Martin Shubik's classic example. Auction off a $1 bill; highest bidder wins, but **the second-highest bidder also pays and gets nothing**. Bidding often escalates past $1 — because once invested, people feel "too committed to quit."

**Business Examples:**
- **Patent litigation:** Two companies' combined legal fees far exceed the disputed amount
- **Market dominance wars:** Uber vs. Lyft each burning cash on subsidies to grab market share
- **Format / standards wars:** Two standards each spending heavily on promotion until one side can't afford to continue
- **Talent bidding wars:** Two companies continuously raising offers to poach the same candidate

**When to exit:** Rationally, only consider future expected costs and benefits; ignore sunk costs already spent. But psychologically this is extremely difficult for humans (see Sunk Cost Fallacy in 12-mental-models.md).

---

### Public Goods Game / Free Rider

**What:** A multi-player Prisoner's Dilemma. Each person can choose to "contribute" or "free-ride." The public good benefits everyone (non-excludable, non-rival), but each individual's best strategy is to not contribute (let others pay).

**Core tension:** If too many people free-ride → the public good won't be provided (provision problem)

**Mathematical structure:**
- N people, each has $10
- Money contributed to the public pool is multiplied by k (k > 1 but k < N), then split equally among all
- Individual optimum: don't contribute (enjoy others' dividends)
- Collective optimum: everyone contributes (amplification effect)

**Solutions:**
- Mandatory contributions (taxes, dues, regulations)
- Repeated interaction + social pressure / reputation mechanisms
- Peer punishment (if you don't contribute, everyone ostracizes you)
- Mechanism design — craft incentives so contributing is individually optimal

**Business Examples:**
- **Open-source software:** Large companies use but don't contribute → Linux Foundation and similar organizations address free-riding
- **Industry associations / standards bodies:** Everyone benefits but nobody wants to invest time and money
- **Team effort shirking:** Team-based performance bonuses → shirkers free-ride
- **Market education:** Who pays to educate the market? First movers pay; followers enjoy the benefits

---

### Matching Markets

**What:** Pairing problems in two-sided markets. Allocation happens not through prices but through preference matching. The core algorithm is the Gale-Shapley Algorithm (Deferred Acceptance), Alvin Roth & Lloyd Shapley (Nobel 2012).

**Gale-Shapley Deferred Acceptance:**
1. Each proposer proposes to their most-preferred match
2. Each receiver tentatively accepts their favorite proposer, rejects the rest
3. Rejected proposers propose to their next-preferred match
4. Repeat until everyone is paired

**Stable Matching:** No pair exists where "both would rather be matched with each other than their current partners" → no one has an incentive to privately switch.

**Core finding:** The proposing side gets a weakly better outcome.

**Business Parallels:**
- **Platform markets:** Job platforms (LinkedIn), dating platforms (Tinder), housing rentals — all fundamentally matching problems
- **Internal corporate use:** Project assignments, cross-team collaboration pairing, mentorship programs
- **B2B supply chain:** Matching suppliers with clients

---

### Winner's Curse

**What:** In **common-value auctions** (the item's value is the same for everyone, but each bidder estimates it with error), the winner is typically the highest bidder → and the highest bid usually stems from **overestimating** the item's value → won, but overpaid.

**Core logic:**
- Suppose 10 people each independently estimate the value, with random error
- Winner = the person with the highest estimate = the one with the largest error (upward)
- Rational bidders should "shade" their bids: "if I win, it means my estimate was likely the highest → I may have overestimated" → bid lower

**Empirical evidence:**
- Corporate acquirers overpay by 20-40% on average
- Oil field rights auction winners frequently lose money
- IPO allotment winners often get what nobody else wanted

**Business Applications and Defenses:**
- **M&A:** Set maximum bid limits, conduct independent valuations, don't get caught up in bidding momentum
- **Competitive bidding:** Winning contractors frequently lose money on execution — calculate carefully before bidding
- **Talent market:** The company paying the highest salary to poach someone may have overestimated their value
- **Real estate:** Properties with multiple bidders tend to get pushed above fair value

---

### Hotelling's Game (Spatial Competition / Minimum Differentiation)

**What:** Harold Hotelling (1929). Imagine a straight line (like a beach) with consumers uniformly distributed; two stores must choose their locations. Consumers go to the nearest store.

**Nash Equilibrium:** Both stores cluster at the exact center → **Principle of Minimum Differentiation**.

**Why:**
- You're at the 1/4 mark → you get all customers on your side + half the customers between you and the opponent
- Opponent moves slightly toward you → captures more of the middle customers
- Both are ultimately "pushed" to the center by competitive pressure

**Extension — When maximum differentiation occurs:**
- When price competition is introduced (d'Aspremont et al., 1979) → being too close triggers fierce price wars → firms actually spread apart
- **Insight:** Whether to differentiate in product positioning depends on whether the main competitive dimension is location (proximity to customers) or price

**Business Parallels:**
- **Political centripetalism:** Two-party candidates' positions become increasingly similar (competing for swing voters)
- **Feature convergence:** Competing products' feature checklists become increasingly identical
- **Store clustering:** Starbucks and Dunkin' (or McDonald's and Burger King) often open near each other
- **TV programming:** Different networks broadcast similar shows in the same time slot to compete for viewers

---

### Entry Deterrence / Limit Pricing

**What:** An incumbent uses strategic behavior to prevent potential entrants from entering the market.

**Common tactics:**

| Tactic | Mechanism | Credibility |
|--------|-----------|-------------|
| **Limit Pricing** | Price low enough that entry is unprofitable | Medium (requires commitment to maintain low prices) |
| **Excess capacity investment** | Build more capacity than needed → signal: enter and I'll start a price war | High (capacity is sunk cost = credible commitment) |
| **Patent walls** | File large numbers of related patents → raise entry costs | High (legal protection) |
| **Brand loyalty investment** | Heavy advertising → entrants need more capital to acquire customers | High (brand is a cumulative asset) |
| **Long-term contract lock-in** | Sign long-term deals with customers → reduce addressable market for entrants | High (contracts are legally binding) |
| **Predatory Pricing** | Short-term loss-making price cuts to drive entrants out | Low (usually irrational + potentially illegal) |

**When:** You're an incumbent wanting to protect market position, or you're a challenger assessing whether a market can be entered.

**Analytical focus:** Is the incumbent's threat credible? If the entrant actually enters, would it still be rational for the incumbent to execute the threat (e.g., wage a price war)? Non-credible threats will be ignored by rational entrants.

---

### Coopetition

**What:** Proposed by Adam Brandenburger & Barry Nalebuff (1996). Firms don't just purely compete or purely cooperate — they **do both simultaneously**. Analyzed using the **Value Net** model:

```
           Customers
              ↑
Substitutors ← Company → Complementors
              ↓
           Suppliers
```

**PARTS Framework — Five ways to change the game:**

| Dimension | Question | Action |
|-----------|----------|--------|
| **P**layers | Who is in the game? | Bring in new players to change dynamics |
| **A**dded value | What unique value do you bring? | Increase your indispensability |
| **R**ules | What are the rules of the game? | Change contract terms, standards |
| **T**actics | How to influence opponents' perceptions? | Information disclosure / concealment |
| **S**cope | Where are the game's boundaries? | Link to other games |

**Core insight:** Don't just find the best strategy within the existing game — **change the game itself**.

**Business Examples:**
- **Samsung x Apple:** Samsung manufactures chips for Apple (cooperation in supply chain), while competing against Apple in the smartphone market
- **Airline alliances:** Cooperate on codeshare routes (expand network effects), compete on individual routes
- **Netflix x AWS:** Netflix runs on AWS (cooperation), while Amazon Prime Video competes directly with Netflix
- **Google x Samsung:** Cooperate on Android ecosystem, compete in hardware (Pixel vs. Galaxy)

---

## Game Type Quick Reference

| Game | Core Tension | Equilibrium Property | Business Parallel |
|------|-------------|---------------------|-------------------|
| Prisoner's Dilemma | Individual vs. collective rationality | Mutual loss is equilibrium | Price wars, ad arms races |
| Chicken | Who yields first | Two asymmetric equilibria | Standards wars, labor disputes |
| Stag Hunt | Trust vs. safety | Payoff-dominant vs. Risk-dominant | Industry cooperation, tech investment |
| Battle of the Sexes | Whose preference wins coordination | Two equilibria | Technology selection, standard unification |
| Coordination | Choose the same thing | Multiple equilibria + focal point | Network effects, platform choice |
| Cournot | Quantity decision interaction | Between monopoly and perfect competition | Manufacturing, capacity investment |
| Bertrand | Price competition | Equilibrium = marginal cost | Homogeneous markets |
| Stackelberg | First-mover advantage | Leader > Follower | Market leaders |
| Signaling | Information asymmetry (informed acts) | Separating equilibrium | Brands, certifications, warranties |
| Screening | Information asymmetry (uninformed designs) | Self-revelation | Tiered pricing, trial periods |
| Zero-Sum | Your gain is my loss | Minimax | Litigation, poker |
| Bayesian | Uncertain opponent types | BNE (belief-based) | Bidding, M&A negotiation |
| Evolutionary | Strategies evolve in populations | ESS (stable strategy) | Industry conventions, market ecology |
| Repeated | Long-term interaction | Folk Theorem (cooperation sustainable) | Implicit norms, industry standards |
| Bargaining | Dividing surplus value | Better BATNA = larger share | All bilateral negotiations |
| War of Attrition | Who quits first | Mixed strategy (random exit) | Cash-burn subsidies, patent litigation |
| Public Goods | Free-riding vs. contributing | Non-contribution is equilibrium | Open source, industry associations |
| Matching | Two-sided preference pairing | Stable matching | Platform markets, talent matching |
| Hotelling | Spatial differentiation | Minimum differentiation (cluster center) | Feature convergence, political centrism |
| Entry Deterrence | Incumbent vs. entrant | Only credible threats work | Capacity investment, patent walls |
| Coopetition | Cooperation + competition coexist | Change the game structure | Supply chain cooperation + market competition |

---

## Common Mistakes

- **Treating all competition as a Prisoner's Dilemma:** Sometimes it's Chicken (who yields first), sometimes it's a Stag Hunt (trust problem), sometimes it's a Coordination Game (need to align on a standard). Identify the game structure before analyzing.
- **Ignoring repeated-game effects:** One-shot and repeated games have entirely different equilibria. The business world is mostly repeated games → cooperation is far more likely to emerge.
- **Assuming perfect rationality:** People aren't fully rational (see behavioral economics). Game theory predictions are baselines, not perfect forecasts.
- **Ignoring credibility:** Threats and promises must be credible to be effective. Empty threats don't affect equilibria.
- **Looking only at payoffs, not information structure:** The same payoffs under complete information vs. incomplete information produce entirely different equilibria.
