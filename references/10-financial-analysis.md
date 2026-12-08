# Financial Analysis Frameworks

---

## ROI — Return on Investment

**What:** 投資回報率。最簡單也最常用的投資評估指標。

**Formula:**
```
ROI = (Net Gain - Investment Cost) / Investment Cost × 100%
    = (收益 - 成本) / 成本 × 100%
```

**When:** 快速比較不同投資方案的回報、向老闆證明某個支出值得。

**Example:**
```
投入 Audit 建置費 150 萬
預期年省人力成本 60 萬 + 避免合規罰款價值 40 萬 = 年效益 100 萬
ROI = (100 - 150) / 150 = -33%（第一年）
ROI = (200 - 150) / 150 = +33%（累計兩年）
```

**Strengths:** 直覺、易溝通、跨方案可比。
**Weaknesses:** 不考慮時間價值、不考慮風險、容易被灌水。

**Common Mistakes:**
- 只算有形收益忽略無形收益（風險降低、品牌價值）
- 不算隱藏成本（人力投入、機會成本、維護費）
- 拿不同時間跨度的 ROI 直接比較

---

## NPV — Net Present Value & IRR

**What:** NPV 把未來的現金流折現到今天，計算投資的「現在值多少錢」。IRR 是讓 NPV = 0 的折現率（內部報酬率）。

**Formula:**
```
NPV = Σ [CFₜ / (1 + r)ᵗ] - Initial Investment

其中：
  CFₜ = 第 t 期的現金流
  r = 折現率（通常用 WACC 或公司要求報酬率）
  t = 期數
```

**When:** 比較長期投資方案、大型資本支出決策。比 ROI 更嚴謹因為考慮了時間價值。

**Decision Rules:**
- NPV > 0 → 值得投資
- NPV < 0 → 不值得
- 多方案比較 → 選 NPV 最高的
- IRR > 要求報酬率（hurdle rate）→ 值得投資

**折現率（Discount Rate）怎麼選：**

| 情境 | 折現率來源 | 典型範圍 |
|------|-----------|---------|
| 大公司資本支出 | WACC（加權平均資本成本） | 7-12% |
| 新創 / VC 投資 | 目標 IRR | 25-40% |
| 政府公共投資 | 社會折現率 | 3-7% |
| 內部專案評估 | 公司 hurdle rate | 10-15% |

**WACC 簡化版：**
```
WACC = (E/V × Re) + (D/V × Rd × (1-T))

E = 股權市值, D = 債務市值, V = E + D
Re = 股權要求報酬率, Rd = 債務利率, T = 稅率
```

**Worked Example（含折現率選擇）：**
```
Audit 投資 150 萬，預期三年每年淨效益 80 萬
公司 WACC = 10%，但 AI 專案風險較高 → 加 risk premium 5% → 折現率 15%

折現率 10%：
NPV = 80/1.1 + 80/1.21 + 80/1.331 - 150
    = 72.7 + 66.1 + 60.1 - 150 = +48.9 萬 ✅

折現率 15%：
NPV = 80/1.15 + 80/1.3225 + 80/1.5209 - 150
    = 69.6 + 60.5 + 52.6 - 150 = +32.7 萬 ✅

折現率 25%（新創級風險）：
NPV = 80/1.25 + 80/1.5625 + 80/1.9531 - 150
    = 64.0 + 51.2 + 41.0 - 150 = +6.2 萬（勉強）

→ IRR ≈ 27%（NPV 在此折現率下 = 0）
```

**NPV vs IRR 的衝突：**
- 互斥方案中 NPV 和 IRR 可能給出不同排名 → **永遠以 NPV 為主**
- IRR 假設中間現金流以 IRR 再投資（不實際）；NPV 假設以 WACC 再投資（合理）

**Common Mistakes:**
- 折現率選錯（太低 → 高估 NPV；太高 → 否決好專案）
- 只看 IRR 不看 NPV（IRR 在非常規現金流下可能有多個解）
- 預估未來現金流太樂觀（應做 sensitivity analysis 搭配使用）
- 把名目現金流用實質折現率折（或反過來）→ 通膨處理要一致

---

## Payback Period（回收期）

**What:** 投資多久能把本金賺回來。

**Formula:**
```
Simple Payback = Initial Investment / Annual Cash Flow

Discounted Payback: 同上但用折現後的現金流
```

**When:** 現金流壓力大、需要快速回本的情境。CFO 和財務部門最在意的指標之一。

**Benchmarks:**
- SaaS 產品：≤ 12 個月（健康），> 18 個月（現金流壓力）
- 資本支出：依行業，2-5 年為常見
- CAC Payback = CAC / (月營收 × 毛利率)

**Example:**
```
Audit 投資 150 萬，月效益 10 萬：
Payback = 150 / 10 = 15 個月

加上折現（10%）：
Payback ≈ 17 個月
```

**Common Mistakes:**
- 只看 Simple Payback 不看 Discounted（忽略時間價值）
- Payback 短但 NPV 為負（回本快但總收益低）
- 只因為 Payback 長就否決（有些投資回收期長但 NPV 高）

---

## TCO — Total Cost of Ownership（總持有成本）

**What:** 一個決策在整個生命週期的完整成本，包含顯性和隱性成本。

**When:** 比較「買 vs 租」、「自建 vs 外包」、「A 方案 vs B 方案」的真實成本。

**Structure:**
```
TCO = 取得成本 + 營運成本 + 維護成本 + 退場成本

取得成本：採購/建置/導入/培訓
營運成本：人力/授權費/基礎設施/耗材
維護成本：更新/修復/支援合約
退場成本：遷移/資料轉換/合約終止
```

**Example（ChatGPT Enterprise vs 自建）：**
```
ChatGPT Enterprise TCO（3 年 500 席）：
  授權：$35 × 500 × 36 = $630K
  導入：$50K
  治理（Audit）：$80K
  = $760K

自建 TCO（3 年）：
  基礎設施：$200K/yr × 3 = $600K
  開發團隊：$300K/yr × 3 = $900K
  維護：$100K/yr × 3 = $300K
  = $1.8M
```

**Common Mistakes:**
- 只看採購價不看營運成本（冰山一角）
- 忽略隱藏成本（人員培訓、生產力損失、機會成本）
- 比較時用不同時間跨度
- 忘了退場成本（換系統的遷移成本）

---

## Sensitivity Analysis（敏感度分析）

**What:** 改變一個輸入變數，觀察輸出（NPV、ROI、Payback）如何變化。找出哪些假設最影響結論。

**When:** 任何財務模型建好之後、向決策者呈現時展示風險。

**How:**
1. 識別所有關鍵假設（增長率、折現率、定價、客戶數等）
2. 每個假設設定 Base / Optimistic / Pessimistic 三個情境
3. 一次改一個變數，觀察結果變化
4. 找出最敏感的變數（= 風險最大的假設）

**Output Example:**

| 變數 | Pessimistic | Base | Optimistic |
|------|-------------|------|-----------|
| 客戶數 | 5 家 | 10 家 | 20 家 |
| NPV | -50 萬 | +49 萬 | +200 萬 |
| Payback | 24 月 | 15 月 | 8 月 |

→ 結論：客戶數是最敏感變數，低於 7 家就虧錢。

**Advanced:** Tornado diagram（龍捲風圖）把所有變數的敏感度排在一張圖上，最寬的 bar = 最敏感。

**Common Mistakes:**
- 只跑 Base case（沒有展示風險 → 老闆不信）
- 同時改多個變數（分不清是哪個變數造成的）
- 情境範圍太窄（±5% 通常不夠，要用真正的 worst case）

---

## Unit Economics（單位經濟學）

**What:** 以單一客戶/單位為分析對象的收入與成本結構。

**Core Formulas:**

### LTV (Customer Lifetime Value)
```
LTV = ARPU × Gross Margin × (1 / Monthly Churn Rate)

簡化版：LTV = ARPU × Gross Margin × Avg Customer Lifetime (months)
```

### CAC (Customer Acquisition Cost)
```
CAC = (行銷費 + 銷售費 + 工具費) / 新客戶數
```

### SaaS-Specific Metrics

| Metric | Formula | Benchmark | 說明 |
|--------|---------|-----------|------|
| **MRR** | 月經常性收入 | — | SaaS 命脈；New + Expansion - Contraction - Churn |
| **ARR** | MRR × 12 | — | 年化 MRR，投資人最常看 |
| **LTV:CAC** | LTV / CAC | ≥ 3:1 | 低於 1:1 虧損；> 5:1 可能投資不足 |
| **CAC Payback** | CAC / (Monthly Rev × GM) | ≤ 12 月 | 回本月數 |
| **Gross Margin** | (Revenue - COGS) / Revenue | SaaS ≥ 70% | COGS 含 hosting、support |
| **Monthly Churn** | 流失客戶/期初客戶 | < 2% | Logo churn |
| **Revenue Churn** | 流失 MRR/期初 MRR | < 1% | 比 logo churn 更重要 |
| **NRR** | (期初+擴增-流失-降級)/期初 | > 100% | 金色標準；>120% = 世界級 |
| **Rule of 40** | Revenue Growth % + Profit Margin % | ≥ 40 | SaaS 效率的平衡指標 |
| **Burn Multiple** | Net Burn / Net New ARR | < 2x | 每花 $1 產生多少 ARR |
| **Magic Number** | QoQ Net New ARR / Prior Q S&M Spend | > 0.75 | Sales 效率指標 |

### Break-Even Analysis
```
Break-Even Point = Fixed Costs / (Price per Unit - Variable Cost per Unit)
                 = Fixed Costs / Contribution Margin per Unit

以 SaaS 為例：
  Fixed Cost = 研發 + 管理費（不隨客戶數變動的）
  Price per Unit = ARPU
  Variable Cost per Unit = Hosting per user + Support per user + Payment processing
  
  例：Fixed = 500 萬/年，ARPU = 1000/月，Variable = 300/月
  Break-even = 5,000,000 / ((1000-300) × 12) = 595 客戶
```

**Common Mistakes:**
- LTV:CAC ratio 好但 Payback 長（ratio 是量，payback 是速度 → 現金流可能撐不住）
- 用整體 average 掩蓋 cohort 差異（大客戶 vs 小客戶、自來 vs 付費渠道）
- Logo churn vs Revenue churn 搞混（流失 10 個小客戶跟流失 1 個大客戶完全不同）
- CAC 只算媒體費用不算人力（大幅低估 CAC）
- Break-even 只算 unit level 不算 company level（單位賺錢但公司虧錢）
- MRR 和 ARR 的「R」是 Recurring — 一次性費用不能算進去

---

## Contribution Margin (貢獻邊際)

**What:** 每單位銷售扣除**變動成本**後剩多少錢，用來 cover 固定成本和利潤。比 Gross Margin 更精確聚焦於變動成本結構。

**Formula:**
```
Contribution Margin = Revenue - Variable Costs
Contribution Margin % = (Revenue - Variable Costs) / Revenue × 100%

每客戶 CM = ARPU - 每客戶變動成本
```

**When:** 判斷產品/客群/渠道是否值得繼續投入、短期定價決策（至少要 cover variable cost）。

**Example:**
```
Audit 每席月費 $35
變動成本：
  OpenAI API calls: $8/席/月
  Cloud hosting (per user): $3/席/月
  Customer support (allocated): $2/席/月
  = $13/席/月

Contribution Margin = $35 - $13 = $22/席/月
CM% = 22/35 = 62.9%

→ 每新增一席貢獻 $22 來 cover 固定成本（研發、管銷）
```

**vs Gross Margin:** Gross Margin 用的是 COGS（會計分類），Contribution Margin 用的是所有變動成本（經濟學分類）。CM 更適合做決策分析。

**Common Mistakes:**
- 分不清固定成本和變動成本（工程師薪水通常是固定成本，除非按案計費）
- 低 CM 卻想靠 volume 彌補（除非有強大規模經濟，否則賣越多虧越多）
- 忽略 step costs（變動成本不一定是線性的 — 客戶超過 1000 席可能需要升級 infra）

---

## Operating Leverage (營運槓桿)

**What:** 固定成本佔比越高的公司，收入每增加 1% 帶來的利潤增加幅度越大（但下降時也一樣放大）。SaaS 是典型的高營運槓桿商業模式。

**Formula:**
```
Degree of Operating Leverage (DOL) = Contribution Margin / Operating Income
                                   = (Revenue - Variable Costs) / (Revenue - Variable Costs - Fixed Costs)
```

**Example:**
```
SaaS 公司 (高 Operating Leverage):
  Revenue: $10M
  Variable Costs: $2M (20%)
  Fixed Costs: $6M
  Operating Income: $2M
  DOL = ($10M - $2M) / $2M = 4x
  → 收入增加 10% → 利潤增加 40%（但收入降 10% → 利潤降 40%）

顧問公司 (低 Operating Leverage):
  Revenue: $10M
  Variable Costs: $7M (70%，主要是人力)
  Fixed Costs: $1M
  Operating Income: $2M
  DOL = ($10M - $7M) / $2M = 1.5x
  → 收入增加 10% → 利潤只增加 15%
```

**Strategic Implication:**
- **高 OL（SaaS、平台）：** 過了 break-even 後利潤爆發式增長 → 值得前期虧損建規模
- **低 OL（顧問、外包）：** 利潤穩定但增長受限 → 適合穩健經營

---

## Working Capital Analysis (營運資金分析)

**What:** 營運資金 = 流動資產 - 流動負債。反映公司短期內的現金周轉能力。核心概念是 Cash Conversion Cycle（CCC）。

**Cash Conversion Cycle:**
```
CCC = DIO + DSO - DPO

DIO = Days Inventory Outstanding（庫存天數）— 庫存多久賣出去
DSO = Days Sales Outstanding（應收天數）— 賣出去多久收到錢
DPO = Days Payable Outstanding（應付天數）— 收到貨多久付給供應商
```

**Example:**
```
製造業：DIO=60 + DSO=45 - DPO=30 = CCC 75 天
→ 從買原料到收到錢需要 75 天 → 中間需要 75 天的營運資金

SaaS：DIO=0（無庫存）+ DSO=30（月結）- DPO=15 = CCC 15 天
→ 現金周轉壓力小得多

Amazon：DIO=25 + DSO=18 - DPO=72 = CCC -29 天
→ 負數！收到客戶錢之後才付給供應商 → 增長本身就產生現金
```

**When:** 評估公司短期財務健康、判斷是否需要融資、比較不同商業模式的現金流特性。

**Common Mistakes:**
- 只看利潤不看現金流（公司可能利潤為正但現金為負 → 在成長中倒閉）
- 忽略 CCC 的季節性波動

---

## Monte Carlo Simulation (蒙地卡羅模擬)

**What:** 用隨機取樣重複模擬數千次，產出結果的概率分佈。比 sensitivity analysis 更進階，因為可以同時改變多個變數，並得到**概率**而非單一數字。

**When:** 財務預測有多個不確定變數時、需要告訴決策者「有 X% 的機率達標」。

**How:**
1. 識別所有不確定變數（市場規模、轉換率、ARPU、churn 等）
2. 為每個變數定義概率分佈（常態分佈、三角分佈等）
3. 隨機抽樣每個變數的值，算出一次結果
4. 重複 1,000-10,000 次
5. 統計結果分佈 → 中位數、P10/P90、破產概率等

**Output Example:**
```
1 萬次模擬的 3 年 NPV 分佈：
  P10（90% 信心下限）：$20 萬
  P50（中位數）：$80 萬
  P90（10% 信心上限）：$180 萬
  破產概率（NPV < 0）：12%

→ 「我們有 88% 的機率不虧錢，中位數 NPV $80 萬」
```

**Common Mistakes:**
- 假設所有變數獨立（市場規模和轉換率可能相關）
- 垃圾進垃圾出（分佈的假設如果錯了，模擬結果也沒意義）
- 給老闆看 expected value 而非分佈（Monte Carlo 的價值是展示不確定性範圍）

---

## Decision Tree Analysis (決策樹分析)

**What:** 把決策過程視覺化成一棵樹：每個節點是一個決策（方框）或不確定事件（圓圈），每個分支有概率和結果。用 Expected Value 選最佳路徑。

**Formula:**
```
Expected Value = Σ (Probability × Outcome)
```

**Example:**
```
是否投資 AI Agent 專案？

投資（-150 萬）
├── 市場反應好（60%）→ 年收 200 萬 × 3 年 = 600 萬
│   └── EV = 0.6 × (600 - 150) = 270 萬
├── 市場反應普通（30%）→ 年收 80 萬 × 3 年 = 240 萬
│   └── EV = 0.3 × (240 - 150) = 27 萬
└── 市場反應差（10%）→ 年收 20 萬 × 3 年 = 60 萬
    └── EV = 0.1 × (60 - 150) = -9 萬

Total EV(投資) = 270 + 27 - 9 = 288 萬

不投資
└── EV = 0

→ 投資的 EV (288 萬) > 不投資 (0) → 投資
```

**When:** 有多個決策點和不確定事件的序列決策、需要量化風險和機會。

**Common Mistakes:**
- 概率是拍腦袋的（應該用數據或專家判斷校準）
- 忘記計算各路徑的風險（EV 高但方差大不一定好 — 要考慮公司的 risk appetite）
- 決策樹太深太複雜（通常 2-3 層就夠了）

---

## Real Options Thinking (實質選擇權思維)

**What:** 把金融的 options theory 應用到商業決策。核心觀點：**不確定性本身有價值** — 你可以花少量成本買一個「未來做決定的權利」。

**Three Types of Real Options:**

| Option | 定義 | 商業案例 |
|--------|------|---------|
| **Option to Wait（等待權）** | 延後投資以獲得更多資訊 | 不急著 all-in 新市場，先觀察競爭對手的結果 |
| **Option to Expand（擴張權）** | 小規模測試後有權擴大 | 先做 POC，成功再全面導入（phased rollout） |
| **Option to Abandon（放棄權）** | 中途退出的能力 | 月付 vs 年付合約；leasing vs 購買設備 |

**When:** 高度不確定的投資決策、評估「先做 pilot」vs「直接 all-in」。

**核心公式（直覺版）：**
```
專案價值 = NPV（如果現在 commit 的價值）+ Option Value（靈活性的價值）

Option Value 在以下條件更高：
  - 不確定性越大 → option value 越高
  - 決策可以等越久 → option value 越高
  - 下檔風險可以 cap → option value 越高
```

**Example:**
```
直接簽三年 Audit 合約 vs 先做三個月 POC：

直接簽：NPV = +50 萬（但 commitment 大，失敗損失 150 萬）
先 POC：NPV = +30 萬（確定性更高，失敗只損失 20 萬）
        + Option Value = 如果 POC 成功→ 全面導入 NPV +60 萬
                         如果 POC 失敗 → 不繼續，只損失 20 萬

POC 路徑的 Risk-adjusted value 更高
```

**Common Mistakes:**
- 只看 NPV 不看 option value（結果是過早 commit 或過早放棄）
- 以為「等待」不要成本（delay 也有機會成本 — 市場窗口可能關閉）
- 把所有東西都當 option 來延後（有些事延後做成本更高）

---

## 框架選擇指南

| 決策情境 | 推薦框架 |
|---------|---------|
| 要不要做這個投資？ | NPV + Sensitivity Analysis |
| 多方案比較？ | NPV（主）+ Payback（輔助） |
| 要花多少錢？ | TCO（全生命週期） |
| 能不能規模化？ | Unit Economics + Operating Leverage |
| 高度不確定？ | Monte Carlo + Real Options |
| 有多個不確定事件？ | Decision Tree |
| 向老闆證明 ROI？ | ROI（簡單版）+ NPV（嚴謹版） |
| SaaS 健康度？ | Unit Economics (SaaS metrics) + Break-Even |
