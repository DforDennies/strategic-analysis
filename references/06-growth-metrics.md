# Growth & Metrics Frameworks

---

## AARRR — Pirate Metrics

**What:** Dave McClure（2007）提出的五階段成長漏斗：Acquisition → Activation → Retention → Referral → Revenue。名稱來自首字母聽起來像海盜叫聲。

**When:** 需要系統性檢視產品成長全貌，找出漏斗中最弱的環節。適合早期到成長期的產品。

**Structure — 每階段的詳細指標範例：**

| 階段 | 問題 | 核心指標 | 進階指標 | B2B SaaS 範例 |
|------|------|---------|---------|--------------|
| **Acquisition** | 用戶從哪來？ | 訪客數、渠道 CAC、CTR | CAC by channel、blended CAC、organic % | Demo request rate、SDR→SQL conversion |
| **Activation** | 體驗到核心價值？ | 註冊完成率、Aha moment 到達率 | Time to Value、setup completion、first core action | 完成第一次 AI query、上傳第一份文件 |
| **Retention** | 用戶有沒有回來？ | D1/D7/D30 留存 | WAU/MAU ratio（stickiness）、cohort retention curves | 每週至少登入一次、每月使用核心功能 N 次 |
| **Referral** | 推薦給別人？ | NPS、邀請率 | K-factor、viral cycle time、organic signup % | 「推薦同事試用」、口碑帶來的 inbound |
| **Revenue** | 有沒有付錢？ | ARPU、Conversion rate | MRR/ARR、expansion revenue、NRR | Free→Paid 轉換、seat expansion、upsell to enterprise |

**How to Use:**
1. 為每個階段定義 1-2 個核心指標（不要超過 2 個）
2. 量測每階段的轉換率
3. 找出最大 drop-off 的環節（bottleneck）— 通常用 funnel analysis 視覺化
4. 集中資源修復那個環節（Rule of thumb：一次只修一個階段）
5. Bottleneck 修好後，重新掃描找下一個最大 drop-off

**Common Mistakes:**
- 同時優化所有五個階段（應該一次聚焦一個 bottleneck）
- Acquisition 灌量但 Activation/Retention 漏光（leaky bucket）
- 只看絕對數不看轉換率
- 忽略 Referral 階段（最便宜的 acquisition channel）

---

## North Star Metric

**What:** 整個產品團隊對齊的單一指標，代表產品交付給用戶的核心價值。不是收入指標，而是價值指標。

**When:** 團隊需要統一方向、避免各做各的。用來回答「我們到底在優化什麼？」

**Examples:**
- Spotify → 每週聆聽時間
- Airbnb → 預訂住宿夜數
- Facebook → DAU（Daily Active Users）
- Slack → 每週傳送的訊息數
- 一般 SaaS → Weekly Active Users 或 Core Action 完成次數

**Structure:**
```
North Star Metric（產品層級，唯一一個）
├── Input Metric 1（團隊 A 負責）
├── Input Metric 2（團隊 B 負責）
├── Input Metric 3（團隊 C 負責）
└── Input Metric 4（跨團隊）
```

**好的 NSM 的五個標準（Amplitude 框架）：**
1. **反映用戶獲得的核心價值**（不是公司收入）
2. **領先指標（leading）** — 收入的先行者，不是落後指標
3. **團隊有能力影響它** — 可以透過 product/growth experiments 來移動
4. **可以拆解成 input metrics** — 讓不同團隊各自負責一個 input
5. **容易理解和溝通** — 全公司都能記住和討論

**NSM 拆解範例（Amplitude）：**
```
North Star: Weekly Learning Hours (線上教育平台)
├── Input 1: 新課程完成率 (Content Team)
├── Input 2: 每週回訪用戶數 (Growth Team)
├── Input 3: 平均 session 時長 (Product Team)
└── Input 4: 推薦引擎點擊率 (Data Team)
```

**按公司類型的 NSM 範例：**
| 類型 | NSM | 為什麼 |
|------|-----|--------|
| Marketplace | GMV 或 成交訂單數 | 供需雙邊的核心價值交換 |
| SaaS | Weekly Active Users 或 核心功能使用次數 | 付費留存的先行指標 |
| Media/Content | 每週瀏覽/收聽/觀看時間 | 注意力 = 廣告收入的先行指標 |
| E-commerce | 每月購買客戶數 | 比 GMV 好因為反映寬度而非大單 |
| Fintech | Monthly Transacting Users | 活躍用戶比資產規模更能反映價值 |

**Common Mistakes:**
- 選收入當 North Star（收入是結果，不是價值 — 用收入的話 growth 團隊無法實驗）
- 選虛榮指標（vanity metrics）如總註冊數（只會上升，不反映健康度）
- 選了但沒拆解成 input metrics（沒人知道怎麼動它 → 變成牆上的海報）
- 太頻繁更換（至少一季不動 — 頻繁更換代表沒想清楚）
- NSM 只有 PM 知道，其他部門不知道或不認同

---

## OMTM — One Metric That Matters

**What:** 在特定時間點，你唯一聚焦的那個指標。跟 North Star 的差異：North Star 是長期不變的，OMTM 可以隨階段切換。

**When:** 團隊資源有限，需要極度聚焦。來自 Lean Analytics（Alistair Croll & Benjamin Yoskovitz）。

**How:**
1. 判斷產品目前在 AARRR 的哪個階段最需要突破
2. 從該階段選一個最關鍵的指標作為 OMTM
3. 所有人圍繞它做實驗和優化
4. 突破後，換下一個 OMTM

**vs North Star:** North Star 是恆定的「我們存在的意義」，OMTM 是當下「我們這季要突破的一件事」。兩者可以共存。

---

## OKR — Objectives and Key Results

**What:** 目標管理框架。Objective = 定性的方向（你想去哪），Key Results = 定量的里程碑（怎麼知道到了）。Andy Grove 在 Intel 發明，John Doerr 帶進 Google。

**When:** 設定季度/年度目標、對齊團隊方向、追蹤進度。

**Structure:**
```
Objective: [鼓舞人心的方向，定性]
  KR1: [可量測的結果] — 目前進度 X%
  KR2: [可量測的結果] — 目前進度 Y%
  KR3: [可量測的結果] — 目前進度 Z%
```

**Example:**
```
O: 成為台灣企業 AI 治理的第一品牌
  KR1: Audit 客戶從 3 家增加到 10 家
  KR2: 發表 2 篇 AI 治理白皮書
  KR3: 受邀 5 場企業 AI 治理演講
```

**Rules:**
- 每層 3-5 個 Objective，每個 Objective 2-5 個 KR
- KR 必須可量測（有數字）
- 70% 達成率 = 健康（設太容易代表不夠有野心）
- 季度 review，不是年度才看

**Common Mistakes:**
- KR 寫成 task（「完成 X 功能」不是 KR，「X 功能上線後 DAU 提升 20%」才是）
- Objective 寫成指標（「提升 NPS 到 60」是 KR 不是 O）
- 設太多 OKR（focus 的反義詞）
- 跟績效考核掛鉤（導致大家設保守目標）

---

## Flywheel（飛輪效應）

**What:** 自我增強的正向循環。初始推動費力，但一旦轉起來，動量會自己加速。Jim Collins 在 *Good to Great* 提出概念，Amazon 是最知名的商業案例。

**When:** 設計商業模式、尋找網路效應、判斷護城河強度。

**Amazon Flywheel:**
```
更低價格 → 更多顧客 → 更多賣家進駐 → 更多選擇
    ↑                                        ↓
 規模降低成本 ←──── 更大銷量 ←──── 更好體驗
```

**How to Build:**
1. 找出你的價值循環中的關鍵節點
2. 確認每個節點的輸出是下個節點的輸入
3. 找到循環中最弱的環節，強化它
4. 衡量飛輪的「轉速」（velocity metrics）

**Common Mistakes:**
- 畫出的飛輪其實不是自增強的（A → B 不代表 B → A）
- 混淆飛輪和漏斗（漏斗是線性的，飛輪是循環的）
- 忽略啟動飛輪需要的初始投入（cold start problem）
- 飛輪節點太多（3-5 個最清楚）

---

## Unit Economics（單位經濟學）

**What:** 單一客戶/單位的收入與成本結構。最核心的問題：每獲得一個客戶，你是賺錢還是虧錢？

**When:** 評估商業模式可行性、融資、定價決策、判斷規模化是否有意義。

**Core Metrics:**

### LTV — Customer Lifetime Value
```
LTV = ARPU × Gross Margin × Customer Lifetime
    = ARPU × Gross Margin / Monthly Churn Rate
```
- ARPU = Average Revenue Per User（月）
- Gross Margin = 毛利率
- Customer Lifetime = 1 / Monthly Churn Rate

### CAC — Customer Acquisition Cost
```
CAC = 總行銷+銷售費用 / 新客戶數
```
包含：廣告費、業務薪資、工具成本、內容製作等。

### Key Ratios

| 指標 | 健康基準 | 危險信號 |
|------|---------|---------|
| **LTV:CAC** | ≥ 3:1 | < 1:1 虧錢；> 5:1 可能投資不足 |
| **CAC Payback** | ≤ 12 個月 | > 18 個月 → 現金流壓力大 |
| **Gross Margin** | SaaS ≥ 70% | < 50% → 規模化不改善利潤 |
| **Monthly Churn** | < 2% | > 5% → 漏水桶 |

### CAC Payback Period
```
CAC Payback = CAC / (Monthly Revenue per Customer × Gross Margin)
```

**Common Mistakes:**
- LTV:CAC ratio 好看但 payback 超長（ratio 不等於現金流健康）
- CAC 只算廣告費不算人力（低估真實 CAC）
- 用整體 average 掩蓋 cohort 差異（不同渠道的 LTV 和 CAC 差很多）
- Churn rate 用 logo churn 不看 revenue churn（流失小客戶跟流失大客戶完全不同）

---

## Cohort Analysis (世代分析)

**What:** 把用戶按某個共同特徵（通常是加入時間）分組，追蹤每組在後續時間的行為變化。Google Analytics 的 Cohort Report 就是這個概念。

**Two Types:**

| 類型 | 定義 | 適用情境 |
|------|------|---------|
| **Time-based Cohort** | 按註冊/加入時間分組 | 最常見。Q1 新用戶 vs Q2 新用戶的留存曲線比較 |
| **Behavior-based Cohort** | 按行為特徵分組 | 有完成 onboarding 的 vs 沒完成的；使用 Feature A 的 vs 沒使用的 |

**How:**
1. 定義 cohort（通常按週或月的加入時間）
2. 定義追蹤行為（如：回訪、付費、使用核心功能）
3. 畫出 retention curve（X=時間經過，Y=該 cohort 中仍在的比例）
4. 比較不同 cohort 的曲線 → 趨勢在改善還是惡化？

**Retention Curve 解讀：**
```
100%|●
    |  ●
    |     ●
    |        ●  ●  ●  ●  ●  ← 曲線壓平 = 找到 core users（好信號）
    |
    |●
    |   ●
    |      ●
    |         ●
    |            ●
    |               ●  ← 持續下滑 = 沒有 stickiness（壞信號）
  0%+--Week 1--2--3--4--5--6--7--8
```

**Key Insight:** 曲線壓平的位置 = 你的 natural retention rate。如果壓平在 30%，代表長期來看你的產品留住 30% 的用戶。

**Common Mistakes:**
- 看整體留存率不看 cohort（整體數字會被老用戶稀釋）
- Cohort 分太細（每天一組 → 每組人數太少 → 統計不顯著）
- 只看 time-based 不看 behavior-based（後者更能找到因果關係）

---

## LTV/CAC Ratio (深度分析)

**What:** Customer Lifetime Value 和 Customer Acquisition Cost 的比值。SaaS 界最重要的健康指標之一。

**基準：**
| 比值 | 意義 | 行動 |
|------|------|------|
| **< 1:1** | 每獲一客虧一客 | 嚴重問題 — 重新檢視定價或 CAC |
| **1:1 ~ 3:1** | 勉強打平或微利 | 需要改善 — 提高 LTV（upsell/減少 churn）或降低 CAC |
| **3:1** | 健康 | VC/投資人的黃金標準 |
| **> 5:1** | 可能投資不足 | 可以更積極花錢 acquisition |

**Payback Period（回本月數）：**
```
CAC Payback = CAC / (Monthly ARPU × Gross Margin)
```
- ≤ 12 個月：健康
- 12-18 個月：注意現金流
- > 18 個月：除非有強 retention 否則很危險

**進階：Blended vs Segmented**
- **Blended LTV/CAC：** 所有客戶平均 → 掩蓋問題
- **Segmented：** 按渠道（organic vs paid）、客群（SMB vs enterprise）、地區分開算
- Enterprise 客戶可能 LTV/CAC = 10:1 但 payback 24 個月；SMB 可能 LTV/CAC = 2:1 但 payback 3 個月 → 策略完全不同

**Common Mistakes:**
- 只看 ratio 不看 payback（ratio 高但 payback 長 = 現金流殺手）
- 把 gross LTV 拿來算（要用 net LTV，扣除服務成本）
- CAC 不含全部成本（sales team 薪資、工具費、content production 都是 CAC）
- 用成熟 cohort 的 LTV 套用在新 cohort 上（新客行為可能完全不同）

---

## Viral Coefficient (K-Factor)

**What:** 衡量每個現有用戶平均帶來多少新用戶。K > 1 = 指數增長（viral growth），K < 1 = 需要持續 acquisition 投入。

**Formula:**
```
K = Invitations per User × Conversion Rate of Invitations

例：
  每個用戶平均邀請 5 人
  被邀請的人有 20% 會註冊
  K = 5 × 0.2 = 1.0 → 剛好自我維持
```

**Viral Loop 四步驟：**
1. 用戶使用產品 → 2. 用戶邀請他人（或產品自然曝光）→ 3. 被邀請者看到 → 4. 部分人註冊成為新用戶 → 回到 1

**Viral Cycle Time** 也很關鍵：
- K = 2, Cycle Time = 2 天 → 爆發式增長
- K = 2, Cycle Time = 2 個月 → 看起來像緩慢的線性增長

**Common Mistakes:**
- 以為加個「邀請朋友」按鈕就有 viral（真正的 viral 通常是產品本身就有分享的理由）
- 只追蹤 K-factor 不追蹤 cycle time
- 把 word-of-mouth 和 viral 搞混（WOM 是 K < 1 但有加速效果；viral 是 K > 1）

---

## Growth Accounting

**What:** 由 Jonathan Hsu（Social Capital）推廣的用戶增長分解方法。把 Active Users 的變化拆成四個來源。

**Formula:**
```
Active Users(t) = Active Users(t-1) + New + Resurrected - Churned

其中：
  New = 本期第一次出現的用戶
  Resurrected = 之前 churn 過但本期又回來的用戶
  Churned = 上期 active 但本期不再 active 的用戶
  Retained = 上期 active 本期仍 active（隱含在等式中）
```

**視覺化（Growth Accounting Chart）：**
```
     ┌─────────────┐
     │   New  (+)   │  ← 綠色
     ├─────────────┤
     │ Resurrected │  ← 淺綠
     │    (+)       │
  ───┼─────────────┼───  Net growth line
     │  Churned    │
     │    (-)       │  ← 紅色
     └─────────────┘
```

**Quick Ratio（成長品質）：**
```
Quick Ratio = (New + Resurrected) / Churned
```
- Quick Ratio > 4 → 非常健康的成長
- Quick Ratio 2-4 → 健康
- Quick Ratio < 2 → 漏水桶問題嚴重

**When:** 需要理解 Active Users 增長的「質量」— 是靠灌新用戶還是靠留住舊用戶。

**Common Mistakes:**
- 只看 Net growth（+500 用戶可以是 New 2000 + Resurrected 500 - Churned 2000 → 其實在大量流失）
- 不追蹤 Resurrected（回流用戶的數量反映了重新激活策略的效果）
- 「Active」的定義太寬鬆（登入 ≠ active，要用核心動作定義）

---

## Sean Ellis Test (PMF 測試)

**What:** Sean Ellis（GrowthHackers 創辦人）提出的 Product-Market Fit 量化測試。問用戶一個問題：**「如果明天這個產品消失了，你會有多失望？」**

**How:**
1. 向活躍用戶發送問卷
2. 四個選項：非常失望 / 有點失望 / 不太失望 / 不適用（沒在用）
3. 計算選「非常失望」的比例

**Benchmark：**
| 比例 | 意義 |
|------|------|
| **≥ 40%** | 有 Product-Market Fit — 可以開始 scale |
| **25-39%** | 接近 PMF — 需要迭代但方向正確 |
| **< 25%** | 還沒有 PMF — 不要花錢 acquisition，先改產品 |

**When:** 早期產品驗證 PMF、決定是否該開始投入 growth。

**搭配問題（Sean Ellis 完整問卷）：**
1. 如果這個產品消失了，你會多失望？
2. 你覺得這個產品的主要好處是什麼？
3. 你會推薦給什麼樣的人？
4. 我們怎麼改善這個產品？

**Common Mistakes:**
- 在所有用戶上跑（應該只問 active users — 至少用過兩次的）
- 樣本太小（至少 40-50 人才有統計意義）
- PMF < 40% 就放棄（要先看「非常失望」的用戶 profile — 他們是你的 ideal customer）

---

## Net Revenue Retention (NRR)

**What:** 衡量現有客戶的收入是在增長還是萎縮。SaaS 界的黃金指標 — 告訴你「即使不再獲得任何新客戶，收入會怎樣？」

**Formula:**
```
NRR = (Beginning MRR + Expansion - Contraction - Churn) / Beginning MRR × 100%

其中：
  Expansion = 升級、加購、seat expansion
  Contraction = 降級、減少 seats
  Churn = 完全流失的客戶 MRR
```

**Benchmarks：**
| NRR | 意義 | 範例公司 |
|-----|------|---------|
| **> 130%** | 世界級 — 客戶每年花更多錢 | Snowflake (~170%), Datadog (~130%) |
| **110-130%** | 優秀 — 有強 expansion | Slack, Zoom |
| **100-110%** | 健康 — expansion > churn | 大多數好的 SaaS |
| **< 100%** | 危險 — 老客戶在萎縮 | 需要靠新客維持收入 |

**為什麼 NRR > 100% 如此重要：**
- NRR = 120% 代表即使不簽任何新客戶，收入每年仍增長 20%
- 這是 SaaS 商業模式最強大的特性：**compounding from existing base**
- 投資人最看重的指標之一（比 acquisition growth 更難造假）

**Common Mistakes:**
- 把 NRR 和 Gross Revenue Retention (GRR) 搞混（GRR 不含 expansion）
- 只看公司整體 NRR 不看 segment（enterprise 和 SMB 的 NRR 差異巨大）
- 用 logo retention（客戶數）替代 revenue retention（金額）

---

## 框架組合建議

| 目標 | 推薦組合 |
|------|---------|
| 判斷是否有 PMF | Sean Ellis Test + Cohort Retention Curve |
| 診斷增長問題 | AARRR Funnel + Growth Accounting |
| SaaS 健康度 | NRR + LTV/CAC + Quick Ratio |
| 設定增長目標 | North Star + OKR (input metrics = KRs) |
| 評估 viral 潛力 | K-Factor + Viral Cycle Time |
| 季度 focus | OMTM (選 AARRR 中最弱的階段) |
