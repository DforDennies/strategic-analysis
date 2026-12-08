# Example: Japan Market Entry Strategy

> This is an example output from the **strategic-analysis** skill, demonstrating the full 5-step process with multi-framework combination. The scenario is fictional.

> **Scenario:** A B2B analytics company based in Singapore wants to enter the Japanese enterprise market. They have a strong product (AI-powered business intelligence dashboards) but no local presence, no Japanese-language support, and limited understanding of Japanese enterprise sales culture.

---

## Step 1 — Problem Diagnosis

1. **Core problem:** Should we enter Japan, and if so, how? This is both a "what to do" and "what will happen" question.
2. **Problem types:**
   - **Prescriptive** — What entry mode, what localization, what go-to-market?
   - **Predictive** — How will incumbents (Tableau Japan, local players) respond?
3. **Audience:** Board of Directors (Go/No-Go), then Country Manager hire (execution plan).
4. **Constraints:** $2M budget for Year 1, 3-person initial team, no existing Japan relationships.
5. **Decision to drive:** Go/No-Go by end of month; if Go, entry mode selection + 12-month plan.

---

## Step 2 — Framework Selection

| Framework | Role | Why chosen | Why not alternatives |
|-----------|------|------------|---------------------|
| **PESTEL** | Market scan | Understand Japan's macro environment before committing | Too broad alone — need industry-level analysis |
| **Five Forces** | Industry attractiveness | Assess competitive intensity in Japan's BI market | Static — won't tell us how incumbents will react |
| **Game Theory (Entry Deterrence)** | Predict incumbent response | Model whether Tableau Japan / local players will fight or accommodate | Fills Five Forces' blind spot on dynamic response |
| **VRIO** | Self-assessment | Honestly evaluate if our resources can survive Japan market | SWOT is too shallow for resource analysis |
| **Blue Ocean (ERRC)** | Strategy design | Find the positioning that avoids head-on competition | Only useful AFTER understanding the competitive landscape |

**Combination pattern: Adversarial**
```
Our strengths (VRIO) → Their position (Five Forces) → Interaction (Game Theory) → Strategy (Blue Ocean)
```

This is the right pattern because we're entering someone else's territory. We need to understand both sides before choosing a strategy.

---

## Step 3 — Rigorous Application

### A. PESTEL — Japan Market Macro Scan

| Factor | Finding | Impact on Entry |
|--------|---------|-----------------|
| **Political** | Stable; Digital Agency pushing DX (digital transformation) since 2021; government subsidies for enterprise IT modernization | ✅ Tailwind — budget exists for new tools |
| **Economic** | Weak yen makes USD-priced SaaS expensive; enterprise IT budgets growing 5-7% YoY | ⚠️ Mixed — growing market but FX headwind |
| **Social** | Strong preference for Japanese-language products; decision by consensus (ringi system); relationships trump features | ⚠️ High localization bar — not just translation |
| **Technological** | Cloud adoption accelerating but still behind US/SG; on-premise legacy systems common in large enterprises | ⚠️ May need hybrid deployment option |
| **Environmental** | ESG reporting requirements driving demand for analytics/dashboards | ✅ Tailwind — another use case |
| **Legal** | APPI (data privacy law) requires data residency options; strict procurement processes for regulated industries | ⚠️ Need Japan-hosted infrastructure |

**PESTEL judgment:** Market is attractive (DX push + growing budgets) but entry barriers are real (language, relationships, data residency). This is not a "just turn on the website" market.

### B. Five Forces — Japan BI Market

| Force | Intensity | Key sub-factors |
|-------|-----------|-----------------|
| **Rivalry** | **High** | Tableau (Salesforce), Power BI (Microsoft), Looker (Google) + local players (DOMO Japan, Yellowfin Japan). Price competition is moderate but feature competition is intense. |
| **Buyer Power** | **High** | Large Japanese enterprises have formal procurement (RFP process), long evaluation cycles (6-12 months), and strong negotiation culture. Switching costs are moderate (data connectors are portable). |
| **Supplier Power** | **Low** | Cloud infrastructure (AWS Tokyo, Azure Japan) is commoditized. No supplier lock-in. |
| **Threat of Substitutes** | **Medium** | Excel/spreadsheet culture is deeply entrenched. Many companies "analyze" with Excel + manual processes. This is both a threat (they might not adopt BI at all) and an opportunity (massive untapped market). |
| **Threat of New Entrants** | **Medium** | Low technical barriers but high localization barriers. The real moat is Japanese enterprise relationships and local support capability. |

**Five Forces judgment:** Industry is **moderately attractive** — growing market with real demand, but dominated by global giants with local presence. Competing on features alone is suicide. Need a differentiated angle.

### C. VRIO — Our Resources Honestly Assessed

| Resource | Valuable? | Rare? | Costly to Imitate? | Organized? | Advantage |
|----------|-----------|-------|---------------------|------------|-----------|
| AI-powered insights engine | ✅ | ✅ | ⚠️ Moderate | ✅ | Temporary advantage |
| Singapore engineering team | ✅ | ❌ | ❌ | ✅ | Parity |
| No Japanese language support | ❌ | — | — | — | **Disadvantage** |
| No local sales relationships | ❌ | — | — | — | **Disadvantage** |
| $2M budget | ✅ | ❌ | ❌ | ✅ | Parity |
| Speed of product iteration | ✅ | ✅ | ✅ | ✅ | **Sustained advantage** |

**VRIO judgment:** We have one sustained advantage (iteration speed) and one temporary advantage (AI engine), but two critical disadvantages (language, relationships). The strategy must address both disadvantages or we fail regardless of product quality.

### D. Game Theory — Entry Deterrence Analysis

**Game structure:** Stackelberg — incumbents move first (they're already established), we decide whether to enter.

**Incumbent's options when we enter:**

| Incumbent response | Their cost | Our impact | Likelihood |
|--------------------|-----------|------------|------------|
| **Accommodate** (ignore us) | Zero | We grow slowly in underserved segments | High if we stay small/niche |
| **Price war** (cut prices in our target segment) | High (margin erosion across all customers) | Devastating to us (we can't absorb losses) | Low — hurts them more than us |
| **Feature race** (rapidly copy our AI features) | Medium (R&D investment) | Erodes our temporary advantage in 12-18 months | **High — most likely response** |
| **Acquisition offer** | High (cash outlay) | Positive for us (exit option) | Low in Year 1, possible in Year 2-3 |

**Nash Equilibrium prediction:** Incumbents will most likely **accommodate initially** (we're too small to notice) then **feature race** once we gain traction. Price war is irrational for them — their installed base is too large to discount.

**Strategic implication:** We have a **12-18 month window** before incumbents copy our AI advantage. We must use that window to build the thing they CAN'T easily copy: **local relationships and deep Japanese localization.**

### E. Blue Ocean — ERRC Grid

Based on the competitive analysis, design our differentiated positioning:

| | Actions |
|---|---|
| **Eliminate** | Global enterprise pricing (too expensive for Japan mid-market); English-only onboarding; generic BI dashboard approach |
| **Reduce** | Feature breadth (don't try to match Tableau's 500+ chart types); integration count (focus on top 5 Japan-popular tools) |
| **Raise** | Japanese-language UX (not just translated — culturally adapted); AI-powered insights (our core advantage); customer support quality (Japanese expect premium support) |
| **Create** | "AI analyst" that generates insights in Japanese natural language; ringi-ready report templates (formatted for Japanese consensus process); DX subsidy application assistance (help customers get government funding) |

**Blue Ocean judgment:** Our strategy canvas diverges from Tableau/Power BI on three dimensions: (1) Japanese-native AI insights, (2) cultural adaptation (ringi templates), (3) DX subsidy navigation. These are hard for US-headquartered incumbents to replicate because they require deep local knowledge, not just engineering.

---

## Step 4 — Combine & Narrate (Adversarial Pattern)

```
VRIO (we're fast but lack local presence)
  → Five Forces (market is attractive but incumbent-heavy)
    → Game Theory (we have 12-18 months before feature copying)
      → Blue Ocean (differentiate on Japanese-native AI + cultural adaptation)
```

**The strategic logic chain:**

1. **PESTEL says Go** — DX push, growing budgets, government subsidies create demand.
2. **Five Forces says Cautiously** — market is attractive but incumbents are strong; feature competition alone loses.
3. **VRIO says "fix language and relationships first"** — our product advantage is temporary; localization is the real moat.
4. **Game Theory says "move fast"** — 12-18 month window before incumbents catch up on AI features.
5. **Blue Ocean says "don't compete on BI features, compete on Japanese-native AI"** — the ERRC grid creates a position incumbents can't easily copy.

**Therefore:** Enter Japan, but NOT as "another BI tool." Enter as **"the first AI-native analytics platform built for Japanese enterprises"** — with ringi-ready reports, Japanese natural language insights, and DX subsidy guidance.

---

## Step 5 — Deliverables

### Go/No-Go Recommendation

**Go**, with conditions:
1. Must hire Japanese Country Manager before anything else (relationships are non-negotiable)
2. Must achieve Japanese localization to native-quality before launch (not "good enough" — Japanese enterprise buyers will reject non-native UX)
3. Must secure Japan-region data hosting (APPI compliance)

**Entry mode: Subsidiary + Local Partner**

| Mode | Pros | Cons | Verdict |
|------|------|------|---------|
| Direct (subsidiary only) | Full control | Slow relationship building, expensive | ❌ Too slow for 12-18 month window |
| Distributor/reseller | Fast market access | Lose customer relationship, margin erosion | ❌ Loses our differentiation |
| **Subsidiary + SI partner** | Control + relationships + credibility | Complex to manage, partner alignment risk | ✅ **Best fit** |
| Acquisition of local player | Instant presence | Too expensive for $2M budget | ❌ Budget constraint |

**Recommended partner profile:** Mid-tier Japanese systems integrator (SI) with 50-200 enterprise customers, existing DX consulting practice, willing to co-sell (not just resell).

### 12-Month Action Plan

| Month | Action | Owner | Budget |
|-------|--------|-------|--------|
| 1-2 | Hire Japan Country Manager (bilingual, enterprise sales background) | CEO | $200K/yr |
| 1-3 | Japanese localization sprint (UI, docs, AI insights engine) | Engineering | $150K |
| 2-3 | Japan data center setup (AWS Tokyo) + APPI compliance audit | Engineering | $100K |
| 3-4 | Identify and sign SI partner (target: 3 candidates, sign 1) | Country Manager | $50K (travel) |
| 4-5 | Build ringi-ready report templates + DX subsidy guide | Product + Country Manager | $30K |
| 5-6 | **Soft launch**: 3-5 pilot customers via SI partner (free/discounted) | Country Manager + SI | $100K (subsidized pricing) |
| 6-9 | Iterate based on pilot feedback; build case studies in Japanese | All | $50K |
| 9-10 | **Official launch**: Press event, website, partner co-marketing | Marketing + Country Manager | $200K |
| 10-12 | Scale: hire 2 local sales reps, expand SI partnerships | Country Manager | $300K |
| **Total Year 1** | | | **$1.18M** (under $2M budget with $820K reserve) |

### Success Metrics

| Metric | Month 6 Target | Month 12 Target |
|--------|----------------|-----------------|
| Pilot customers | 5 | — |
| Paying customers | — | 15-20 |
| ARR (Japan) | — | $300-500K |
| NPS (Japan customers) | >40 | >50 |
| SI partner pipeline | 10 qualified leads | 30 qualified leads |

### Key Risk

**If Game Theory prediction is wrong** (incumbents respond with price war instead of feature race): Retreat to niche segment (regulated industries where compliance is non-negotiable), reduce burn, and wait for price war to exhaust incumbents. Our $820K reserve covers 8+ months of reduced operations.

---

*Frameworks used: PESTEL, Porter's Five Forces (with sub-factors), VRIO, Game Theory (Stackelberg / Entry Deterrence), Blue Ocean Strategy (ERRC). Combination pattern: Adversarial.*
