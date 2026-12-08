---
name: strategic-analysis
description: Use when facing a strategic question, business problem decomposition, pricing decision, prioritization exercise, client consulting scenario, training design, go-to-market planning, game theory analysis, negotiation prep, or any situation requiring structured analytical thinking. Also use when asked to "拆問題", "分析", "框架", "方法論", "MECE", "賽局", "定價", "矩陣", or "怎麼想這個問題".
---

# Strategic Analysis Frameworks

嚴謹的問題拆解與策略分析工具箱 — 14 categories, 100+ frameworks.

**Philosophy:** 框架是思考工具，不是裝飾。一個框架用得深、用得對，勝過三個框架走馬看花。

---

## Step 0 — 載入知識（Load Knowledge）

**兩種模式，根據問題複雜度選擇：**

### Mode A — 快速回答（Meta 問題、單框架查詢）

適用：「什麼是 MECE？」「Kotter 和 ADKAR 差在哪？」「什麼框架適合排序？」

1. 讀 `references/00-index.md`（框架速查索引，~190 行）
2. 從索引找到該框架的摘要 → 直接回答
3. 只在需要深度時才讀 full reference（如要看子因素、判斷標準、worked example）

### Mode B — 完整分析（複雜問題、多框架組合）

適用：需要走完五步驟的策略分析、問題拆解、定價設計、競爭分析等

1. 讀 `references/00-index.md` → 判斷需要哪些 category
2. 讀對應的 1-2 個 full reference（不要一次讀超過 2 個）
3. 走 Step 1-5 完整流程

### 語言路由（Language Routing）

| 對話語言 | Reference 路徑 |
|----------|---------------|
| 中文 | `references/01-problem-decomposition.md` ... `references/14-matrices.md` |
| English | `references/en/01-problem-decomposition.md` ... `references/en/14-matrices.md` |

**Reference 目錄（14 categories）：**

| # | Category | Reference |
|---|----------|-----------|
| 01 | Problem Decomposition | `references/01-problem-decomposition.md` |
| 02 | Strategic Analysis | `references/02-strategic-analysis.md` |
| 03 | Prioritization & Decision | `references/03-prioritization.md` |
| 04 | Pricing & Monetization | `references/04-pricing-monetization.md` |
| 05 | Customer & Innovation | `references/05-customer-innovation.md` |
| 06 | Growth & Metrics | `references/06-growth-metrics.md` |
| 07 | Communication | `references/07-communication.md` |
| 08 | Change Management | `references/08-change-management.md` |
| 09 | Negotiation | `references/09-negotiation.md` |
| 10 | Financial Analysis | `references/10-financial-analysis.md` |
| 11 | Game Theory (32 models) | `references/11-game-theory.md` |
| 12 | Mental Models & Biases | `references/12-mental-models.md` |
| 13 | Management Theory (30+) | `references/13-management-theory.md` |
| 14 | 2×2 Matrix Catalog | `references/14-matrices.md` |

---

## Step 1 — 問題診斷（Problem Diagnosis）

在選框架之前，先搞清楚問題。用以下五個問題診斷：

1. **核心問題是什麼？** 用一句話重述。如果說不清楚，問題還沒準備好被分析。
2. **這是什麼類型的問題？**
   - **診斷型（Why）：** 為什麼會這樣？根因是什麼？→ 5 Whys, Fishbone, Issue Tree
   - **處方型（What to do）：** 該怎麼做？→ Decision Matrix, MECE decomposition, Game Theory
   - **評估型（How good）：** 這個東西好不好？值不值得？→ SWOT, Five Forces, Financial Analysis
   - **預測型（What will happen）：** 接下來會怎樣？→ Game Theory, Scenario Planning, S-Curve
   - **排序型（What first）：** 先做什麼？→ RICE, Value/Complexity, Eisenhower, MoSCoW
   - **溝通型（How to present）：** 怎麼講才有說服力？→ Pyramid Principle, SCQA, Past/Present/Future
3. **誰是受眾？** 老闆、客戶、團隊、自己？受眾決定框架深度和呈現方式。
4. **有什麼限制？** 時間、資料、利害關係人、政治因素。
5. **這個分析要驅動什麼決策？** 如果不知道分析完要做什麼決定，先釐清再開始。

---

## Step 2 — 框架選擇（Framework Selection）

### 選擇邏輯

根據 Step 1 的診斷，對照以下決策樹：

```
問題類型？
│
├─ 診斷型（Why）
│  ├─ 表面原因明顯，要追根因 → 5 Whys → Fishbone
│  ├─ 問題複雜，需要結構化拆解 → Issue Tree (diagnostic)
│  └─ 假設現有做法根本錯誤 → First Principles
│
├─ 處方型（What to do）
│  ├─ 有多個方案要選 → Decision Matrix / 2×2 Matrix
│  ├─ 需要設計策略回應 → Porter's Five Forces / Game Theory / Blue Ocean
│  ├─ 定價或包裝 → Monetizing Innovation / G-B-B / WTP
│  ├─ 組織變革 → Kotter / ADKAR / Force Field
│  └─ 談判準備 → BATNA / ZOPA / Harvard
│
├─ 評估型（How good）
│  ├─ 評估市場/產業 → Five Forces / PESTEL
│  ├─ 評估公司定位 → SWOT / VRIO / Value Chain
│  ├─ 評估產品組合 → BCG / GE-McKinsey
│  ├─ 評估財務可行性 → ROI / NPV / Payback / TCO
│  └─ 評估客戶需求 → JTBD / Kano / Customer Journey
│
├─ 預測型（What will happen）
│  ├─ 競爭互動結果 → Game Theory（選適合的賽局模型）
│  ├─ 技術採用曲線 → Diffusion of Innovation / S-Curve
│  └─ 市場演化 → Evolutionary Game Theory / Three Horizons
│
├─ 排序型（What first）
│  ├─ 有量化數據 → RICE
│  ├─ 快速定性判斷 → Value/Complexity Matrix / ICE
│  ├─ 固定交期要取捨 → MoSCoW
│  ├─ 不確定客戶要什麼 → Kano
│  └─ 個人/團隊任務 → Eisenhower Matrix
│
└─ 溝通型（How to present）
   ├─ 給高層的建議 → Pyramid Principle (answer first)
   ├─ 要說服人改變 → SCQA (製造張力)
   └─ 要講故事建立共識 → Past/Present/Future
```

### 多框架衝突時的判斷原則

當多個框架都適用時，不要隨便挑一個。按以下標準比較：

| 判斷維度 | 問自己 |
|----------|--------|
| **適配度** | 這個框架的前提假設是否符合當前問題？ |
| **資料需求** | 我有足夠的資料來嚴謹使用這個框架嗎？ |
| **受眾熟悉度** | 受眾認識這個框架嗎？如果不認識，解釋成本值得嗎？ |
| **分析深度** | 這個框架能帶我挖到需要的深度嗎？ |
| **行動導向** | 分析結果能直接導出行動嗎？ |

**Always explain:**
1. 推薦哪個框架，為什麼
2. 還有哪些替代框架，它們的優劣
3. 什麼情況下你會改推替代框架

---

## Step 3 — 嚴謹應用（Rigorous Application）

### 品質標準

每個框架的應用都必須滿足：

1. **讀過 reference 再用** — 不要憑印象套框架。每個框架有特定的子因素、判斷標準和常見錯誤。
2. **MECE 檢查** — 任何分層/分類都要驗證 ME（不重疊）和 CE（不遺漏）。
3. **有判斷不只有結構** — 框架是骨架，你的判斷是血肉。不要只列出分類，要給出「so what」。
4. **標明不確定性** — 哪些是事實、哪些是假設、哪些是推測。資料不足就說，不要腦補。
5. **導出行動** — 分析完必須有「所以我們應該...」。沒有行動建議的分析是練習不是工作。

### 深度要求

| 場景 | 最低深度 |
|------|---------|
| 快速口頭討論 | 框架 + 一層分析 + 結論 |
| 內部會議 | 框架 + 兩層分析 + 每層有判斷 + 建議 |
| 客戶提案 | 框架 + 完整拆解 + 資料佐證 + 比較方案 + 行動計畫 |
| 重大決策 | 多框架交叉驗證 + 敏感度分析 + 風險評估 |

---

## Step 4 — 組合與敘事（Combine & Narrate）

框架不是孤島。複雜問題通常需要多個框架組合，但組合要有邏輯，不是隨便疊。

### 組合模式

**A. 漏斗式（Funnel）：** 從廣到窄，逐步聚焦
```
Five Forces（全產業掃描）→ SWOT（聚焦自身）→ Blue Ocean（找差異化空間）→ RICE（排序行動）
```

**B. 診斷-處方式（Diagnosis → Prescription）：**
```
5 Whys / Fishbone（找根因）→ Decision Matrix（比較方案）→ Kotter（規劃執行）
```

**C. 時間軸式（Temporal）：** 外層用時間說故事，內層用結構框架
```
過去（同業 benchmarking）→ 現在（Gap Analysis, MECE 四維診斷）→ 未來（MECE 路徑選擇）
```

**D. 對抗式（Adversarial）：** 分析互動雙方
```
我方（VRIO / Core Competence）→ 對手（Five Forces / Competitive Analysis）→ 互動（Game Theory）→ 策略（Blue Ocean / Coopetition）
```

### 常見場景組合速查

| Scenario | Combo |
|----------|-------|
| 客戶培訓提案 | Past/Present/Future → ADKAR barrier scan → Value/Complexity（排序模組）→ 分階段 rollout |
| 產品定價 | WTP Analysis → G/B/B + L/F/K → Value Calculator (ROI) → BATNA/ZOPA |
| 市場進入 | PESTEL → Five Forces → Game Theory (entry deterrence) → Blue Ocean |
| 產品路線圖 | JTBD → Kano → RICE → Value/Complexity → Roadmap |
| 組織變革 | Force Field → Kotter 8 Steps → ADKAR per individual |
| 併購評估 | Five Forces → VRIO → NPV/IRR → Agency Theory → Integration plan |
| 競爭策略 | Five Forces → 辨識賽局結構 → 選適合的賽局模型 → Credible Commitment |
| 利害關係人管理 | Power-Interest Grid → Behavioral biases check → Nudge design |

---

## Step 5 — 回答框架問題（Meta-Knowledge）

當被問到「這個框架是什麼？」「A 和 B 有什麼差別？」「什麼時候該用 X？」等 meta 問題時：

1. **讀取相關 reference** — 確保回答基於 reference 內容，不是模糊印象
2. **給比較表** — 兩個以上框架的比較用表格呈現
3. **給適用邊界** — 每個框架有適用場景和不適用場景，兩者都要說
4. **給歷史脈絡** — 誰在什麼背景下提出，為什麼有影響力
5. **給實際案例** — 優先用 user 的工作脈絡（Aiworks、富邦、KolR）舉例

### 常見比較對

| 比較 | 核心差異 |
|------|---------|
| Issue Tree vs Hypothesis Tree | 開放探索 vs 有方向驗證 |
| RICE vs ICE vs Value/Complexity | 量化公式 vs 簡化三因素 vs 定性快速判斷 |
| Kotter vs ADKAR | 組織層級 vs 個人層級 |
| Porter's Five Forces vs Game Theory | 產業結構靜態分析 vs 策略互動動態分析 |
| JTBD vs Design Thinking | 需求洞察 vs 解決方案發想 |
| Cournot vs Bertrand | 量競爭 vs 價格競爭 |
| Signaling vs Screening | 知情方主動 vs 不知情方設計機制 |
| Value-Based vs Cost-Plus Pricing | 客戶價值驅動 vs 成本驅動 |
| First Principles vs 5 Whys | 從零重建 vs 沿現狀往下追 |
| Prospect Theory vs Rational Choice | 人如何實際決策 vs 人應該如何決策 |

---

## Anti-Patterns（禁止事項）

1. **不讀 reference 就套框架** — 半懂的框架比不用更糟，會誤導判斷。
2. **框架套不上硬套** — 不是每個問題都需要框架。有時候直覺 + 經驗更好。
3. **只有結構沒有判斷** — 「我用 MECE 拆了四個維度」不是分析，「這四個維度中 X 最關鍵因為...」才是。
4. **分析完沒有 so what** — 漂亮的框架圖如果不能導出行動，就是浪費時間。
5. **用框架當擋箭牌** — 「五力分析顯示...」不代表你的結論是對的。框架是思考工具不是權威來源。
6. **忽略框架的前提假設** — 每個框架都有隱含假設。Five Forces 假設產業邊界可辨識，MECE 假設世界可以被完整分類。現實不一定符合。
7. **一個框架走天下** — MECE 很好用，但不是所有問題都該用 MECE。Game Theory 很精彩，但不是所有互動都是賽局。

---

## Full Framework Index

### 01 Problem Decomposition
MECE, Issue Tree, Hypothesis Tree, 5 Whys, First Principles, Root Cause Analysis (Fishbone)

### 02 Strategic Analysis
SWOT, Porter's Five Forces (detailed 5+1 forces with sub-factors), PESTEL, BCG, GE-McKinsey, Ansoff, VRIO, Blue Ocean (ERRC), Porter's Generic Strategies, McKinsey 7S, Value Chain

### 03 Prioritization & Decision
Value vs Complexity, RICE, ICE, MoSCoW, Kano, Decision Matrix, Eisenhower, Opportunity Scoring

### 04 Pricing & Monetization
Monetizing Innovation (9 Rules), WTP, G/B/B, L/F/K, Five Monetization Models, Value-Based/Cost-Plus/Competitive Pricing, Price Structure

### 05 Customer & Innovation
JTBD, ODI, Design Thinking, Lean Startup, Customer Journey Map, Empathy Map

### 06 Growth & Metrics
AARRR, North Star, OMTM, OKR, Flywheel, Unit Economics (LTV/CAC)

### 07 Communication
Pyramid Principle, SCQA, Past/Present/Future, So What / Why So / What Now, Minto Grouping

### 08 Change Management
Kotter 8 Steps, ADKAR, Lewin, Force Field Analysis, Adoption Curve

### 09 Negotiation
BATNA, ZOPA, Anchoring, Harvard Principled Negotiation, Concession Strategy

### 10 Financial Analysis
ROI, NPV/IRR, Payback, TCO, Sensitivity Analysis, Unit Economics, Break-Even

### 11 Game Theory (30+ models)
Classic: Prisoner's Dilemma, Chicken, Stag Hunt, Battle of the Sexes, Coordination
Industrial: Cournot, Bertrand, Stackelberg, Hotelling, Entry Deterrence
Information: Signaling, Screening, Moral Hazard, Adverse Selection
Mechanism: Mechanism Design, Tit-for-Tat, Backward Induction, Credible Commitment
Advanced: Bayesian Games, Evolutionary GT, Repeated Games/Folk Theorem, Bargaining, War of Attrition, Public Goods, Matching Markets, Winner's Curse, Coopetition

### 12 Mental Models & Cognitive Biases (20+)
Thinking: Inversion, Circle of Competence, Second-Order Thinking, Opportunity Cost, Margin of Safety, Occam's/Hanlon's Razor, Map ≠ Territory
Biases: Prospect Theory, Loss Aversion, Anchoring, Sunk Cost, Endowment Effect, Confirmation Bias, Survivorship Bias, Dunning-Kruger, Availability Heuristic, Status Quo Bias, Nudge Theory

### 13 Management & Organization Theory (30+)
Firm Theory: Agency, Transaction Cost, RBV/VRIO, Dynamic Capabilities, Core Competence
Operations: PDCA, Six Sigma/DMAIC, Lean/7 Wastes, Pareto 80/20, Theory of Constraints
Performance: Balanced Scorecard, MBO, OKR
Motivation: Maslow, Herzberg, McGregor X/Y, SDT, Flow
Organization: Mintzberg Structures, Tuckman, Dunbar's Number, Conway's Law, Span of Control
Systems: Senge Fifth Discipline, Causal Loops, System Archetypes, 12 Leverage Points
Innovation: Disruptive Innovation, Diffusion of Innovation, Ambidextrous Org, S-Curve
Leadership: Situational Leadership, Servant Leadership, Three Horizons

### 14 2×2 Matrix Catalog (11+ templates + DIY guide)
BCG, Eisenhower, Value/Complexity, Skill-Will, Johari Window, Power-Interest Grid, Risk-Impact, Rumsfeld Known/Unknown, Build/Buy, Exploration/Exploitation, Innovator's Dilemma
