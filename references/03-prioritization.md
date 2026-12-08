# Prioritization & Decision Frameworks

---

## Value vs Complexity Matrix (價值-複雜度矩陣)

**What:** 把項目依「商業價值」和「實作複雜度/effort」放進 2×2 矩陣。最常用的優先排序起步工具。又稱 Impact vs Effort Matrix。

**When:** 快速篩選大量待做項目、團隊對齊優先順序、初步路線圖規劃。

**Four Quadrants:**
```
              低複雜度        高複雜度
高價值  │  🏆 Quick Wins  │  📋 Strategic │
低價值  │  🤷 Fill-ins    │  ❌ Avoid     │
```

| Quadrant | 行動 |
|----------|------|
| **Quick Wins** 高價值低複雜度 | 立刻做，最優先 |
| **Strategic** 高價值高複雜度 | 規劃後做，需要資源投入 |
| **Fill-ins** 低價值低複雜度 | 有空再做，或讓新人練習 |
| **Avoid** 低價值高複雜度 | 不做，或重新設計 |

**How:**
1. 團隊一起評分（不是一個人決定）
2. 分數是相對的（同一批項目互相比）
3. 先做 Quick Wins → 再規劃 Strategic → Fill-ins 看行事曆 → Avoid 丟掉

**判斷標準（H/M/L）：**
| 維度 | High | Medium | Low |
|------|------|--------|-----|
| **Value** | 直接影響收入或核心 KPI；客戶強烈要求 | 改善效率或體驗，但非直接收入驅動 | Nice-to-have，沒有也不影響核心業務 |
| **Complexity** | >1 個月、跨團隊、技術不確定性高 | 1-4 週，單一團隊可處理，已知技術 | <1 週，一個人就能做 |

**Common Mistakes:**
- 所有東西都被評為「高價值」（沒有做 forced ranking）
- 只看 Quick Wins 忽略 Strategic（短期主義）
- 複雜度估算太樂觀
- Value 只看短期收入，忽略長期策略價值（品牌、平台化、防禦性）
- 團隊成員各自打分但沒有校準（先 calibrate 1-2 個基準項目）

---

## RICE Scoring

**What:** Intercom 內部發展的量化優先排序公式。Sean McBride 於 2016 年公開分享。設計目的是讓不同團隊用同一套語言比較優先序。

**Formula:** `RICE Score = (Reach × Impact × Confidence) / Effort`

| Factor | 定義 | 量化方式 |
|--------|------|---------|
| **R**each | 一定時間內影響多少人/事件 | 每季觸及用戶數（絕對數字） |
| **I**mpact | 對每個觸及者的影響程度 | 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal |
| **C**onfidence | 對上述估算的信心 | 100%=高（有數據）, 80%=中（有判斷依據）, 50%=低（純猜測） |
| **E**ffort | 需要多少人月 | 人月數（所有人加總） |

**Worked Example:**
```
Feature A: 新 onboarding flow
  Reach = 500 (每季新用戶)
  Impact = 2 (high — 改善首次體驗)
  Confidence = 80% (有 A/B test 數據支持假設)
  Effort = 2 人月
  RICE = (500 × 2 × 0.8) / 2 = 400

Feature B: 進階報表
  Reach = 100 (只有付費用戶)
  Impact = 3 (massive — 解決核心痛點)
  Confidence = 50% (沒有驗證過需求)
  Effort = 3 人月
  RICE = (100 × 3 × 0.5) / 3 = 50

→ Feature A 優先（RICE 400 vs 50）
```

**When:** 有大量 backlog 需要量化比較、需要數據驅動的決策（vs 拍腦袋）、跨團隊爭奪資源時需要共同語言。

**When NOT to Use:** 純技術債務清償（沒有直接 Reach）、緊急 hotfix（不需要排分數直接做）。

**Common Mistakes:**
- Reach 和 Impact 重複計算（Reach 是人數，Impact 是每人程度 — 不要在 Reach 裡加權）
- Confidence 給太高（沒有數據支持的假設最多 50%）
- 不同團隊的 Effort 估算標準不一致（先 calibrate：1 人月到底是什麼？）
- 只比分數不看結構（RICE 400 可能是 Reach 超大但 Impact 微小 — 分數一樣但策略意義不同）

---

## ICE Scoring

**What:** RICE 的簡化版，三個維度相乘。

**Formula:** `ICE Score = Impact × Confidence × Ease`

| Factor | 量化方式 |
|--------|---------|
| **I**mpact | 1-10 分 |
| **C**onfidence | 1-10 分 |
| **E**ase | 1-10 分（越容易越高） |

**When:** 快速決策、experiment 多的團隊、Growth Hacking 情境。

**vs RICE:** 沒有 Reach 維度 → 適合所有項目觸及範圍差不多的情況。

---

## MoSCoW Method

**What:** 把需求分成四個優先級別。名字來自首字母（o 只是為了好念）。

**Four Categories:**

| Category | 意義 | 比例建議 |
|----------|------|---------|
| **M**ust have | 沒有就不能交付 | ~60% |
| **S**hould have | 重要但有替代方案 | ~20% |
| **C**ould have | 錦上添花 | ~20% |
| **W**on't have (this time) | 這次不做（但不是永遠不做） | 明確列出 |

**When:** 固定期限的專案、sprint planning、跟 stakeholder 對齊 scope。

**How（Stakeholder Negotiation 戰術）：**
1. **先讓 stakeholder 把所有東西丟進 Must** — 不要一開始就反駁
2. **問壓力測試問題：** 「如果這個做不出來，我們還能上線嗎？」→ 能的話就不是 Must
3. **用 Won't have 保護 Must：** 「要確保 X 做好，我們需要放棄 Y — 你比較要哪個？」
4. **60/20/20 比例作為 guardrail：** Must 超過 60% 就紅燈，代表 scope 過大
5. **Won't have 一定要寫出來並讓 stakeholder 簽字** — 防止事後追加

**Common Mistakes:**
- 所有東西都是 Must have（沒有做 trade-off — 用壓力測試問題反制）
- 忘記明確列出 Won't have（stakeholder 以為會做 → 衝突根源）
- 沒有在 Must 和 Should 之間劃清界線
- MoSCoW 做完後沒有回頭 review（新需求進來時沒重新分類）
- 把 Won't have 當成「永遠不做」（它是「這次不做」）

---

## Kano Model (狩野模型)

**What:** Noriaki Kano (1984) 的客戶滿意度分類框架。功能的存在和品質對客戶滿意度的影響不是線性的。

**When:** 不確定客戶真正在乎什麼、功能取捨時需要客戶視角。

**Five Categories:**

| Category | 有的時候 | 沒有的時候 | 範例 |
|----------|---------|-----------|------|
| **Must-be** 基本 | 不加分 | 大扣分 | 安全帶、登入功能 |
| **One-dimensional** 線性 | 越多越滿意 | 越少越不滿 | 電池續航、速度 |
| **Attractive** 魅力 | 大加分 | 不扣分 | 意外驚喜功能 |
| **Indifferent** 無差異 | 無感 | 無感 | 客戶不在乎的功能 |
| **Reverse** 反向 | 反而不滿 | 反而滿意 | 過度複雜的功能 |

**How — Kano 問卷與分類矩陣：**

每個功能問兩題（functional + dysfunctional）：
1. 「如果有這個功能，你覺得如何？」(functional question)
2. 「如果沒有這個功能，你覺得如何？」(dysfunctional question)

每題五個選項：I like it / I expect it / I'm neutral / I can tolerate it / I dislike it

**分類矩陣：** 交叉比對兩題答案：
```
Dysfunctional →    Like    Expect   Neutral  Tolerate  Dislike
Functional ↓
Like              Q        A        A        A         O
Expect            R        I        I        I         M
Neutral           R        I        I        I         M
Tolerate          R        I        I        I         M
Dislike           R        R        R        R         Q

A=Attractive  O=One-dimensional  M=Must-be
R=Reverse     I=Indifferent      Q=Questionable
```

**進階分析：**
- 每個功能計算各分類的回答百分比（不是只看最多數）
- 用 Customer Satisfaction Coefficient：
  - Better = (A + O) / (A + O + M + I) → 有這功能時的滿意度提升
  - Worse = (O + M) / (A + O + M + I) × -1 → 沒有時的不滿程度
- 散布圖：X = Better, Y = Worse → 一眼看出功能優先序

**Common Mistakes:**
- 沒做問卷，純靠猜（Kano 的價值在於從客戶端取得數據）
- 忘記分類會隨時間改變（今天的 Attractive 明天變 Must-be — 至少年度重測）
- 把 Indifferent 功能硬做出來（浪費資源）
- 問卷寫得太抽象（「更好的性能」→ 要具體到功能層級）
- 只看最終分類不看分佈（如果 40% Must-be + 35% Attractive → 功能定位模糊，需要再拆）

---

## Decision Matrix / Weighted Scoring (加權評分矩陣)

**What:** 列出選項和評估標準，每個標準給權重，每個選項按標準打分，加權總分決定排名。

**When:** 多個選項需要系統性比較（供應商選擇、技術選型、方案比較）。

**How:**
1. 列出所有選項（rows）
2. 定義評估標準（columns）
3. 每個標準分配權重（加總 = 100%）
4. 每個選項在每個標準打分（1-5 或 1-10）
5. 加權總分 = Σ (分數 × 權重)

**Example:**
```
              成本(30%)  功能(40%)  易用性(20%)  支援(10%)  加權總分
方案 A          4          3          5           4         3.7
方案 B          3          5          3           3         3.8
方案 C          5          2          4           5         3.4
```

**Common Mistakes:**
- 權重被一個人主導（應該團隊討論）
- 標準之間有相關性（導致重複計分）
- 分數差異太小（沒有區分度）

---

## Eisenhower Matrix (艾森豪矩陣)

**What:** 以美國總統 Eisenhower 命名的 2×2 時間管理矩陣。

**Structure:**
```
              緊急          不緊急
重要    │  🔥 Do First  │  📅 Schedule  │
不重要  │  👤 Delegate  │  🗑️ Eliminate │
```

| Quadrant | 行動 |
|----------|------|
| **Q1 緊急+重要** | 立刻做 |
| **Q2 不緊急+重要** | 排時間做（最有價值的象限） |
| **Q3 緊急+不重要** | 委派別人做 |
| **Q4 不緊急+不重要** | 刪除 |

**When:** 個人時間管理、團隊工作優先排序。

**Key Insight:** 高效能的人花最多時間在 Q2（不緊急但重要），因為 Q1 通常是因為 Q2 沒做好才變成的。

---

## Opportunity Scoring (機會評分)

**What:** 比較客戶對功能的「重要性」和「目前滿意度」之間的落差，落差大的就是最大機會。

**Formula:** `Opportunity = Importance + max(Importance - Satisfaction, 0)`

**When:** 有客戶調查數據，要找出最有潛力的改善方向。

**How:**
1. 調查客戶：「這個功能有多重要？(1-10)」「你目前有多滿意？(1-10)」
2. 畫散布圖：X = 重要性，Y = 滿意度
3. 右下角（高重要、低滿意）= 最大機會

**vs Kano:** Kano 分類功能的性質（Must-be vs Attractive），Opportunity Scoring 量化改善的優先順序。可以組合使用。

---

## WSJF — Weighted Shortest Job First

**What:** SAFe（Scaled Agile Framework）的核心優先排序方法。Don Reinertsen 在 *The Principles of Product Development Flow* 中提出理論基礎。核心概念：**Cost of Delay（延遲成本）除以 Duration（工期）**，產出最高的先做。

**Formula:**
```
WSJF = Cost of Delay / Job Duration (or Job Size)

Cost of Delay = User-Business Value + Time Criticality + Risk Reduction/Opportunity Enablement
```

**三個 Cost of Delay 組成：**

| 因素 | 定義 | 高分（20）範例 |
|------|------|---------------|
| **User-Business Value** | 對用戶或業務的直接價值 | 客戶強烈要求、直接影響收入 |
| **Time Criticality** | 延遲會增加多少損失 | 有法規 deadline、競爭窗口關閉 |
| **Risk Reduction / OE** | 降低風險或啟用未來機會 | 解除技術瓶頸、打通平台整合 |

**How:**
1. 團隊一起用 relative sizing（Fibonacci: 1,2,3,5,8,13,20）評估每個因素
2. 加總三個因素 = Cost of Delay
3. 估算 Job Duration（同樣用 relative sizing）
4. WSJF = CoD / Duration → 分數最高的先做

**Worked Example:**
```
Feature    User-Biz  Time-Crit  Risk/OE  CoD   Duration  WSJF
SSO整合      8         13         5       26     3        8.7  ← 先做
報表升級     13         3         2       18     8        2.3
API v2       5         5         13       23     5        4.6
```

**When:** 大規模 agile 環境（多團隊 PI Planning）、需要考慮延遲成本的情境。

**When NOT to Use:** 極早期探索（Cost of Delay 無法估算）、單人 side project。

**vs RICE:** RICE 有 Confidence 維度但沒有 Time Criticality；WSJF 考慮延遲成本但沒有觸及範圍。兩者互補。

**Common Mistakes:**
- 所有東西的 Time Criticality 都打高分（需要具體問：「晚一個 sprint 做，損失什麼？」）
- Duration 用絕對值而非相對值（應該用 relative sizing 在同一批 items 中比較）
- 忘記定期重新評分（Cost of Delay 會隨時間改變）

---

## Opportunity Cost Framework (機會成本框架)

**What:** 做一個選擇的真正成本 = 你因此放棄的**最佳替代方案**的價值。不是你花了多少，而是你錯過了什麼。經濟學基礎概念，但在產品管理中經常被忽略。

**When:** 任何資源有限的決策（時間、工程人力、預算、管理注意力）。

**How:**
1. **列出所有替代方案**（包含「不做」和「延後做」）
2. **估算每個方案的價值**（用收入、impact、strategic value 等）
3. **選擇價值最高的方案**
4. **記錄你放棄的次佳方案** — 那就是你的機會成本

**Example:**
```
你有一個 3 人工程團隊，本季只能做一個大項目：
  A: 新 AI 功能 → 預估增加 $200K ARR
  B: 效能優化 → 預估降低 15% churn（相當於 $150K ARR）
  C: API marketplace → 預估 $50K ARR 但打開平台生態

選 A → 機會成本 = $150K（放棄的 B 的價值）
選 B → 機會成本 = $200K（放棄的 A 的價值）
```

**進階應用 — 注意力機會成本：**
- CEO/CPO 的注意力是最稀缺資源
- 每多開一個專案 → 減少對每個專案的注意力
- 「做更多事」的隱性成本 = 每件事的品質下降

**Common Mistakes:**
- 只看顯性成本（金錢）忽略隱性機會成本（時間、注意力、團隊士氣）
- 不考慮「不做」的選項（有時最高 ROI 的行動是什麼都不做）
- 用沉沒成本替代機會成本思考（「已經投入了所以要繼續」是謬誤）

---

## Stack Ranking (強制排名)

**What:** 把所有項目從第 1 名排到最後一名，**不允許並列**。微軟早期（Jack Welch 式管理）大量使用於員工績效；產品管理中用於功能排序。

**When:** 團隊對優先序持續爭論不休、所有東西都被標為 P0、需要殘酷的 trade-off。

**How:**
1. 列出所有待排項目
2. 規則：**不能並列，不能分組，每個項目都有唯一排名**
3. 從最重要的和最不重要的兩端開始排（比從中間開始容易）
4. 關鍵問題：「如果只能做一個，做哪個？」→ 那就是 #1。「如果只能再做一個？」→ #2。以此類推
5. **Cut line：** 畫一條線 — 線上做，線下不做

**核心價值：** 逼出真正的 trade-off 對話。當 stakeholder 說「這些都很重要」→ 「好，但如果只能排一個在第 1 名呢？」

**When NOT to Use:** 用於員工績效評比（已被微軟、GE 等公司廢除，因為引發內部惡性競爭）。

**Common Mistakes:**
- 分太細（50 個項目一個個排沒意義 — 先用 MoSCoW 或 RICE 粗篩到 10-15 個再 stack rank）
- 排完不敢 cut（排名的目的是決定不做什麼）
- 一個人排完不跟團隊校準（個人偏見太重）

---

## Buy-a-Feature Game (購買功能遊戲)

**What:** Luke Hohmann 在 *Innovation Games* (2006) 中提出的協作式優先排序方法。給參與者固定金額的假幣，讓他們「購買」最想要的功能。

**When:** 需要客戶/stakeholder 直接參與排序、想觀察討論過程（比純投票有更多 insight）、功能數量 5-15 個的範圍。

**How:**
1. **準備功能清單**（5-15 個，附簡短說明）
2. **定價**：每個功能設一個「價格」（反映估計成本），且**有些功能一個人買不起** → 強迫協作
3. **分配假幣**：每人拿到大約可以買 1/3 到 1/2 功能的金額
4. **購買環節**：參與者自由分配預算，可以合資購買
5. **分析**：統計每個功能被多少人投資、投資金額、協作模式

**核心洞察：**
- 比單純投票好，因為有**代價**（投票不花成本所以什麼都投）
- 觀察**協作過程**比結果更有價值（誰在遊說誰？哪些功能引發最多討論？）
- 合資行為揭示了 stakeholder 聯盟結構

**Common Mistakes:**
- 功能定價太低（每個人都買得起所有東西 → 失去 trade-off 的意義）
- 只看最終結果不看過程（遊戲中的討論是最大的 insight 來源）
- 沒有混合不同角色的參與者（只有 PM 玩 vs PM + 客戶 + 工程 → 完全不同的結果）

---

## Story Mapping (用戶故事地圖)

**What:** Jeff Patton 在 *User Story Mapping* (2014) 提出。把 user stories 組織成二維地圖：橫軸是用戶活動流（narrative flow），縱軸是重要性（由上到下遞減）。

**Structure:**
```
活動 →     搜尋商品      加入購物車      結帳           售後
           --------      ----------      ----           ----
用戶任務    關鍵字搜尋    查看商品詳情    輸入地址       查看訂單狀態
           分類瀏覽      選擇規格        選擇付款方式   退貨申請
           篩選器        加入收藏        套用優惠碼     客服聯繫
           ─── MVP cut line ───────────────────────────
           推薦引擎      比較功能        分期付款       評價功能
           AI 搜尋       Wishlist 分享   虛擬貨幣支付   社群分享
```

**When:** 規劃 MVP 或 release 範圍、從用戶視角（而非技術視角）切 scope。

**How:**
1. **Walking Skeleton：** 先從左到右走一遍完整用戶旅程（activities）
2. **填入 Tasks：** 每個 activity 下面列出具體的 user tasks
3. **排列優先序：** 每一欄中由上到下排重要性
4. **水平切線：** 畫出 release cut lines — 線上是 R1，線下是 R2、R3...
5. **驗證：** 每條水平切出來的 slice 都是可用的端到端體驗（不是半成品）

**vs MoSCoW:** MoSCoW 把個別功能分類，Story Map 把功能放在用戶流程脈絡中 — 確保每個 release 是完整的用戶旅程而非功能碎片。

**Common Mistakes:**
- 縱軸按技術難度排而非用戶價值排
- 水平 slice 只切出一半流程（用戶走到結帳發現沒付款功能）
- 把 Story Map 當成一次性活動（應該持續更新）
- 一個人畫完不跟團隊走過一遍（Story Mapping 的價值在於共識建立的過程）

---

## 框架比較與選擇指南

| 情境 | 推薦框架 | 為什麼 |
|------|---------|--------|
| 大量 backlog 要量化排序 | RICE | 有數字可以比較 |
| 有延遲成本壓力 | WSJF | 考慮 Time Criticality |
| 固定 deadline 要砍 scope | MoSCoW | 四分法簡單有效 |
| 客戶視角的功能排序 | Kano + Opportunity Scoring | 數據驅動的客戶需求理解 |
| 團隊吵不出優先序 | Stack Ranking | 逼出 trade-off |
| 規劃 MVP/Release 範圍 | Story Mapping | 確保端到端體驗完整 |
| 客戶/stakeholder 共同決策 | Buy-a-Feature | 揭示真正偏好和聯盟 |
| Growth 團隊快速實驗 | ICE | 最快、三維夠用 |
| 個人時間管理 | Eisenhower | 四象限直覺好用 |
| 技術/供應商選型 | Decision Matrix | 多標準加權比較 |
