# Problem Decomposition Frameworks

---

## MECE (Mutually Exclusive, Collectively Exhaustive)

**What:** 每個分類不重疊（ME），所有分類加起來涵蓋全部（CE）。McKinsey 核心方法論，Barbara Minto 於 1960s-70s 在 McKinsey 發展。是所有結構化思考的基石。

**When:** 任何需要拆解問題的場合。是所有其他框架的基礎。

**When NOT to use:** 問題本質上高度相互依存、無法切割時（如生態系統、複雜適應系統）。此時用 Systems Thinking（見 `references/13-management-theory.md`）更適合。

**How:**
1. 定義要拆的整體（universe）— 明確範圍邊界
2. 選擇切割維度 — 同一層只用一個維度
3. 檢查 ME：任一元素只落在一個桶裡
4. 檢查 CE：所有桶加起來 = 整體，沒有遺漏
5. 遞迴：每個桶可以再用不同維度往下拆

**常見切割維度（MECE Dimension Toolkit）：**

| 維度類型 | 範例 | 適用場景 |
|---------|------|---------|
| **時間** | 過去/現在/未來 | 策略規劃、變革敘事 |
| **流程** | 輸入/處理/輸出 | 運營問題、效率分析 |
| **利害關係人** | 客戶/員工/股東/供應商/監管者 | 利害關係人分析 |
| **內外** | 內部/外部 | SWOT、環境分析 |
| **定量分解** | 收入 = 數量 × 單價 | 財務問題、營收分析 |
| **客群** | 新客/舊客、大/中/小 | 市場分群、客戶策略 |
| **地理** | 北/中/南、國內/海外 | 市場拓展 |
| **產品線** | 產品A/B/C | 產品組合分析 |
| **價值鏈** | 採購→生產→物流→銷售→售後 | 成本分析、競爭優勢 |
| **80/20** | 關鍵少數/其他多數 | 優先排序 |

**遞迴拆解的藝術：**
- **第一層：** 選擇最有區辨力的維度（能把問題分成差異最大的桶）
- **第二層：** 每個桶用最適合它的維度再拆（不同桶可以用不同維度）
- **停止條件：** 葉節點可以直接回答或行動 → 通常 2-3 層就夠
- **黃金法則：** 寧可 CE 不完美也不要失去 ME — 重疊比遺漏更難處理

**Worked Example — 「為什麼 Q3 營收下降？」：**
```
營收下降（-15%）
├── 客戶數下降（-8%）
│   ├── 新客獲取減少（-20%）
│   │   ├── 行銷觸及量下降（廣告預算砍 30%）
│   │   └── 轉換率下降（landing page 改版後 CVR -15%）
│   └── 舊客流失增加（churn +5pp）
│       ├── 產品滿意度下降（NPS -12）
│       └── 競品挖角（三個客戶轉去 Competitor X）
└── 客單價下降（-7%）
    ├── 產品 mix 變化（高單價產品佔比下降）
    └── 折扣力度增加（業務為了保客戶狂打折）
```

**Common Mistakes:**
- 分類有重疊（「線上客戶 vs 年輕客戶」→ 不 ME）
- 漏掉一個桶（只分「做 vs 不做」漏掉「延後做」「外包」）
- 拆太深導致分析癱瘓（2-3 層通常夠）
- 為了 MECE 硬切出沒有意義的分類（「其他」佔 60% = 切割維度選錯了）
- 同一層混用多個維度（「大客戶 / 線上客戶 / 國外客戶」→ 三個不同維度）

---

## Issue Tree (議題樹)

**What:** 把核心問題往下遞迴拆解成子問題，每一層 MECE，直到葉節點可以直接回答或行動。McKinsey/BCG 的核心問題解決工具。

**When:** 面對複雜、模糊的商業問題，需要結構化地找到根因或解法。

**When NOT to use:** 問題已經很清楚只需要執行時（不需要再拆）；需要創造性發散時（先 brainstorm 再用 Issue Tree 收斂）。

**Structure:**
```
核心問題
├── 子問題 A（MECE siblings）
│   ├── A-1（可回答）
│   ├── A-2（可回答）
│   └── A-3（再拆）
│       ├── A-3-1
│       └── A-3-2
├── 子問題 B
└── 子問題 C
```

**Two Types:**

### Diagnostic Tree（為什麼 — Why Tree）
- 用於找根因
- 每一層問「為什麼？」
- 葉節點 = 可驗證的假設

**Example:**
```
為什麼利潤下降？
├── 收入下降？
│   ├── 客數下降？（→ 查 CRM 數據）
│   ├── 客單價下降？（→ 查 POS 數據）
│   └── 購買頻率下降？（→ 查 repeat rate）
└── 成本上升？
    ├── 固定成本上升？（→ 查租金/人事）
    ├── 變動成本上升？（→ 查原料/物流）
    └── 一次性費用？（→ 查特殊支出）
```

### Solution Tree（怎麼做 — How Tree）
- 用於找解法
- 每一層問「怎麼做？」
- 葉節點 = 可執行的行動

**Example:**
```
怎麼提高 Audit 的 Q1 營收？
├── 增加新客
│   ├── 擴大 pipeline（更多 leads）
│   ├── 提高 close rate（銷售流程優化）
│   └── 開拓新市場（金控以外的產業）
├── 提高客單價
│   ├── Upsell 更高 tier
│   ├── Cross-sell Asset
│   └── 附加顧問服務
└── 減少流失
    ├── 提升使用率（讓客戶用起來）
    └── 增加 switching cost（整合更深）
```

**Building an Issue Tree — 四步驟：**
1. **定義核心問題** — 一句話，明確範圍（「為什麼台灣市場 Q3 營收下降 15%？」而非「營收不好」）
2. **第一次切割** — 用最高槓桿的維度（通常是定量分解：收入×成本、數量×單價）
3. **逐層展開** — 每個子問題再 MECE 拆解，直到葉節點
4. **標記優先級** — 不是每個分支都要追，標記「最可能」「最高影響」的分支先看

**Stopping Rule:** 葉節點必須是可以直接回答（data point）或直接行動（action item）的。如果還模糊，就要再拆。

**Common Mistakes:**
- 第一層切割不 MECE（後面全部歪掉）
- 所有分支等權重處理（應該有優先級）
- 把 Diagnostic 和 Solution 混在一起（先診斷完再找解法）

---

## Hypothesis Tree (假說樹)

**What:** Issue Tree 的變體。不是開放式探索，而是先立假說，再設計驗證路徑。McKinsey 的 Hypothesis-Driven Problem Solving。

**When:** 時間緊迫、需要快速聚焦的情境。比 Issue Tree 更有方向性。典型場景：48 小時要給答案的 due diligence。

**When NOT to use:** 對問題完全沒有直覺時（先用 Issue Tree 探索再轉 Hypothesis Tree）。

**How:**
1. **立假說：** 「我相信 X 是因為 Y」— 要具體到可以被推翻
2. **拆解假說** 成可驗證的子假說
3. 每個子假說設計**驗證方法**（data/analysis）
4. **嘗試推翻**（falsify）假說 — 不是找支持的證據，是找推翻的證據
5. 假說站得住 → 推進；被推翻 → 調整假說

**Worked Example:**
```
假說：Audit Q3 營收下降主要因為銷售流程問題，不是產品問題
├── 子假說 1：Pipeline 量沒下降（產品吸引力沒問題）
│   └── 驗證：查 CRM leads 數量 YoY
├── 子假說 2：Close rate 下降（銷售流程有問題）
│   └── 驗證：查各階段轉換率變化
├── 子假說 3：Sales cycle 拉長（決策流程卡住）
│   └── 驗證：查平均成交天數
└── 反面假說：如果產品才是問題 → 應該看到 NPS 下降
    └── 驗證：查 NPS 趨勢
```

**vs Issue Tree:** Issue Tree 是「這個問題有哪些面向？」（開放式）。Hypothesis Tree 是「我認為答案是 X，讓我證明或推翻它。」（聚焦式）

**Key Insight:** 好的假說 = 有方向性 + 可被推翻 + 如果正確就能立即行動。「市場不好」不是好假說（太籠統、不可推翻）。「Close rate 從 25% 降到 15% 是因為缺少 ROI calculator」才是好假說。

---

## Scenario Planning（情境規劃）

**What:** 不是預測未來，而是建構多個可能的未來情境，為每個情境設計應對策略。Shell 在 1970 年代首創，成功預測石油危機。

**When:** 高度不確定性的環境、長期策略規劃、需要為多種可能準備時。

**When NOT to use:** 短期執行問題（用 Issue Tree）、已知的線性問題。

**How — 六步驟：**
1. **定義核心問題：** 「未來 3-5 年 AI 治理市場會怎麼演變？」
2. **識別關鍵驅動因素：** 列出所有影響結果的因素
3. **篩選兩個最不確定 × 最高影響的軸：** 建立 2×2 矩陣
4. **建構四個情境：** 每個象限一個故事（有名字、有敘事）
5. **評估每個情境的影響：** 對我們的業務意味著什麼？
6. **設計 Robust Strategy：** 在所有情境下都可行的策略 + 每個情境的 contingency plan

**Worked Example — Aiworks 未來 3 年：**
```
        法規嚴格 ↑
    ┌────────┬────────┐
    │ 情境 C │ 情境 A │
    │「合規   │「AI 監管│
    │ 疲勞」  │ 爆發」 │
    │        │        │
AI 普及低 ←──┼──→ AI 普及高
    │        │        │
    │ 情境 D │ 情境 B │
    │「冰河   │「自由   │
    │ 期」    │ 西進」  │
    └────────┴────────┘
        法規寬鬆 ↓

情境 A（最有利）：AI 普及高 + 法規嚴格 → Audit 剛需，市場爆發
情境 B：AI 普及高 + 法規寬鬆 → AI 用很多但沒人覺得要管
情境 C：AI 普及低 + 法規嚴格 → 合規有需求但市場小
情境 D（最不利）：AI 普及低 + 法規寬鬆 → 沒市場
```

**Robust Strategy 設計：**
- **在所有情境下都做：** 建立品牌認知、累積客戶案例
- **情境 A 的加速鍵：** 快速擴大銷售團隊
- **情境 B 的 pivot：** 轉向「效率提升」而非「合規」的 value proposition
- **情境 D 的止損點：** 如果到 20XX 年仍在情境 D → 考慮轉型

**Common Mistakes:**
- 只建構自己希望的情境（Wishful Thinking）
- 情境太多（4 個就夠，2 個太少 6 個太多）
- 沒有為每個情境設計具體策略（只是畫完矩陣就結束）
- 把情境當預測（情境規劃的價值是準備，不是預測）

---

## Assumption Mapping（假設地圖）

**What:** 把商業計畫背後的所有假設攤開來，依照「確定性」和「影響力」排列，優先驗證高影響 × 低確定的假設。

**When:** 新產品 launch、新市場進入、任何重大決策前。是 Lean Startup「Build-Measure-Learn」的前置步驟。

**When NOT to use:** 純執行任務、假設已經被充分驗證過的成熟業務。

**Structure — 2×2 矩陣：**
```
        影響力高
    ┌──────────┬──────────┐
    │ ⚠️ 優先   │ ✅ 監控   │
    │ 驗證     │ 即可     │
    │          │          │
確定性低 ←────┼────→ 確定性高
    │          │          │
    │ 🔍 有空   │ ✓ 忽略   │
    │ 再驗證   │          │
    └──────────┴──────────┘
        影響力低
```

**How:**
1. **列出所有假設：** 「客戶願意付 $X」「市場規模是 Y」「技術可以在 Z 個月內完成」
2. **放到矩陣上：** 每個假設評估確定性和影響力
3. **優先驗證左上角：** 高影響 × 低確定 = 最危險的假設
4. **設計最小驗證實驗：** 用最少的資源驗證最重要的假設

**Worked Example — Audit 新產品假設：**

| 假設 | 確定性 | 影響力 | 優先級 |
|------|--------|--------|--------|
| 金控需要 AI 治理 | 高 | 高 | ✅ 已驗證 |
| 願意付 T2 級距 | 中 | 高 | ⚠️ 要驗證 |
| CIO 是決策者 | 中 | 高 | ⚠️ 要驗證 |
| 3 個月能部署 | 高 | 中 | ✅ 有案例 |
| 非金融也有需求 | 低 | 中 | 🔍 探索中 |

**vs Pre-Mortem:** Assumption Mapping 是「什麼可能是錯的假設？」Pre-Mortem 是「假設已經失敗了，為什麼？」兩者互補：先 Assumption Mapping 找出假設，再 Pre-Mortem 想像失敗情境。

---

## Pre-Mortem（事前驗屍）

**What:** Gary Klein 提出。假設專案已經失敗，回頭推理「是什麼導致了失敗」。比起問「可能會出什麼問題」，Pre-Mortem 透過假定失敗來繞過認知偏誤（尤其是 Overconfidence Bias 和 Planning Fallacy）。

**When:** 重大決策前、專案啟動時、Strategy Review。

**How — 五步驟：**
1. **設定場景：** 「假設現在是 6 個月後，這個專案完全失敗了。」
2. **靜默書寫：** 每個人獨立寫下「是什麼導致了失敗」（3-5 分鐘）
3. **輪流分享：** 每人唸一個原因，不討論，只記錄
4. **分類整理：** 把所有失敗原因分類（內部/外部、可控/不可控）
5. **設計預防措施：** 針對最高風險的原因設計具體對策

**Why it works:** 普通風險評估容易受團體思維影響（大家都樂觀）。Pre-Mortem 把立場反轉：「你的工作是解釋為什麼失敗了」→ 安全地表達擔憂。

**Worked Example — Audit 打入非金融市場：**
```
Pre-Mortem 結果（假設失敗）：
1. 非金融產業不覺得需要 AI 治理（需求假設錯誤）→ 預防：先做 10 家訪談
2. 金融版 feature 在製造業不適用 → 預防：MVP 先做通用版
3. 銷售團隊不懂非金融的語言 → 預防：招一個有該產業經驗的 AE
4. 競品先進入了 → 預防：選一個 niche 先佔（如半導體）
5. 內部資源被金控客戶吃光 → 預防：設定 dedicated 人力比例
```

**vs Assumption Mapping:** Assumption Mapping 是結構化的（列假設→評估→排序），Pre-Mortem 是發散性的（想像失敗→自由聯想）。建議：先 Pre-Mortem 發散，再用 Assumption Mapping 收斂。

---

## 5 Whys (五問法)

**What:** 連續問「為什麼」5 次，逐層深入直到觸及根因。Toyota Production System（TPS）起源，Taiichi Ohno 提出。

**When:** 問題表面看起來簡單，但你懷疑背後有更深的原因。適合單一問題的線性深追。

**When NOT to use:** 問題有多個平行原因時（用 Fishbone）、需要系統性全面盤點時（用 Issue Tree）。

**Example:**
```
問題：客戶投訴增加
Why 1：因為回覆時間變長 → 為什麼？
Why 2：因為客服人手不足 → 為什麼？
Why 3：因為兩個人離職了 → 為什麼？
Why 4：因為團隊士氣低 → 為什麼？
Why 5：因為沒有職涯發展路徑 ← 根因（可行動）
```

**Advanced 5 Whys — 分叉法：**
有時候一個 Why 有多個答案 → 分叉追蹤：
```
Why 2：因為客服人手不足
├── Why 3a：因為兩個人離職 → Why 4a：士氣低 → Why 5a：沒有職涯路徑
└── Why 3b：因為沒有補人 → Why 4b：HR 凍結招聘 → Why 5b：公司在省成本
```
→ 根因可能有兩個：職涯制度 + 預算政策

**Stopping Rule:**
- 答案已經是可以行動的了（制定職涯路徑 ← 可執行）
- 答案到了你無法控制的層面（全球經濟衰退 ← 停在上一層）
- 不一定剛好 5 次，可能 3 次就到根因，也可能要 7 次

**Common Mistakes:**
- 只問到第 1-2 層就以為找到根因
- 每層只走一條路（根因可能有多條分支）
- 答案太籠統（「管理不善」不是有用的根因 → 管理的「什麼面向」不善？）
- 變成指責工具而非分析工具（「因為小明做錯了」→ 為什麼系統允許這種錯誤？）

---

## First Principles Thinking (第一性原理)

**What:** 把問題拆到最基本的事實和公理，從那裡重新推導，而不是靠類比或慣例。源自 Aristotle，Elon Musk 在現代商業中大力推廣。

**When:** 現有做法被所有人視為理所當然，但你懷疑有根本更好的方式。適合破壞式創新。

**When NOT to use:** 問題本身不需要創新（用既有最佳實踐就好）、時間緊迫且現有方案已經夠好。

**Three Steps:**
1. **識別假設：** 「大家都這樣做，所以...」→ 列出所有被視為理所當然的假設
2. **拆到基本事實：** 什麼是我們確定知道的物理/經濟/邏輯事實？
3. **從事實重建：** 如果從零開始，根據這些事實，最好的方式是什麼？

**Worked Example — Tesla 電池：**
```
慣例假設：電池很貴（$600/kWh）→ 電動車一定很貴
第一性原理：
  事實 1：電池的原材料（鈷、鎳、鋰、碳）市場價只佔零售價的 1/3
  事實 2：加工和組裝技術是已知的
  事實 3：規模經濟能降低加工成本
重建：自建 Gigafactory → 垂直整合 → 成本降到 $100/kWh 以下
```

**Worked Example — Aiworks Audit：**
```
慣例假設：AI 治理 = 大型 GRC 平台（Sailpoint、Saviynt 等等）
第一性原理：
  事實 1：企業需要知道員工用 AI 做了什麼（可見性）
  事實 2：GenAI 的核心輸入輸出是文字（不是傳統 access log）
  事實 3：OpenAI API 已提供 audit log
重建：不需要重建整個 GRC → 專注在 GenAI 對話可見性 → 輕量級 agent
```

**vs 5 Whys:** 5 Whys 是往下挖「為什麼出問題」（問題導向）。First Principles 是「如果從零開始，最好的方式是什麼？」（創新導向）。

**vs Analogical Reasoning（類比思考）：** 類比是「Uber for X」→ 快但容易錯。First Principles 是從事實推導 → 慢但更可能正確。實務上兩者結合：先類比產生假說，再 First Principles 驗證。

---

## Root Cause Analysis / Fishbone Diagram (魚骨圖/石川圖)

**What:** Kaoru Ishikawa 於 1960s 開發。視覺化工具，把問題的可能原因分類到幾個大骨（通常 6M），每根大骨再細分。又稱 Ishikawa Diagram、Cause-and-Effect Diagram。

**When:** 問題的原因可能來自多個方面，需要系統性盤點。是「廣度優先」的分析。

**When NOT to use:** 原因已經很明確（直接解決）、需要深度追蹤單一原因鏈（用 5 Whys）。

**Structure:**
```
                    ┌── Man (人)
                    ├── Machine (機器/系統)
Problem ←──────────┤── Method (方法/流程)
                    ├── Material (材料/數據)
                    ├── Measurement (量測/指標)
                    └── Mother Nature (環境/外部)
```

**6M 可以換成適合你的分類：**

| 產業/場景 | 大骨分類 |
|----------|---------|
| 製造業 | Man, Machine, Method, Material, Measurement, Mother Nature |
| 服務業 | People, Process, Technology, Policy, Place |
| 軟體 | Code, Config, Infra, Data, User, External |
| 銷售 | People, Process, Product, Pricing, Promotion, Competition |
| AI 專案 | Model, Data, Infra, Prompt, User, Integration |

**Worked Example — Audit Demo 客戶不滿意：**
```
                 ┌── People：Demo 人員不熟悉客戶產業
                 ├── Process：Demo 流程沒有客製化
Demo 失敗 ←────┤── Product：某功能在 demo 環境 buggy
                 ├── Data：Demo 數據不像真實數據
                 ├── Pricing：報價太早曝光，嚇到客戶
                 └── External：客戶內部有反對派
```

**How to Use:**
1. 畫出魚骨結構
2. 團隊 brainstorm 每根大骨下的可能原因
3. 每個可能原因再問「為什麼？」延伸小骨
4. **投票/評估**：哪些原因最可能？哪些影響最大？
5. 針對最高優先級的原因設計驗證和對策

**vs 5 Whys:** 魚骨圖是「廣度優先」（所有可能原因），5 Whys 是「深度優先」（一條鏈往下追）。最好組合使用：先魚骨圖盤點，再 5 Whys 深追最可疑的分支。

---

## Pareto Analysis（帕累托分析 / 80/20 法則）

**What:** Vilfredo Pareto 觀察到 80% 的結果來自 20% 的原因。作為分解工具，Pareto 幫助你在拆解後快速聚焦。

**When:** 問題已經用 Issue Tree 或 Fishbone 拆解完畢，需要決定先處理哪些。資源有限時的優先排序。

**How:**
1. 列出所有原因/項目
2. 量化每個項目的影響（頻率、金額、時間等）
3. 由大到小排序
4. 計算累計百分比
5. 找到 80% 的分界線 → 那些就是你的 vital few

**Worked Example — 客戶流失原因：**

| 原因 | 流失客戶數 | 佔比 | 累計 |
|------|-----------|------|------|
| 價格太貴 | 45 | 36% | 36% |
| 功能不足 | 30 | 24% | 60% |
| 客服差 | 20 | 16% | 76% |
| 導入太慢 | 10 | 8% | 84% |
| 被併購 | 8 | 6.4% | 90.4% |
| 其他 | 12 | 9.6% | 100% |

→ 前三個原因（36%+24%+16%=76%）解決了大部分問題。

**When 80/20 Doesn't Hold:**
- 高度均勻分佈的問題（每個原因佔比差不多）
- 長尾效應強的場景（每個小原因都重要）
- 此時改用 Decision Matrix（見 `references/03-prioritization.md`）

---

## Framework Combination Patterns（框架組合模式）

問題分解很少只用一個工具。常見的組合：

| 組合 | 用途 | 步驟 |
|------|------|------|
| **Fishbone → 5 Whys** | 先廣後深 | Fishbone 找所有可能原因 → 5 Whys 深追最可疑的 |
| **MECE → Issue Tree → Pareto** | 結構化優先排序 | MECE 切割 → Issue Tree 展開 → Pareto 聚焦 |
| **Pre-Mortem → Assumption Mapping** | 風險管理 | Pre-Mortem 發散找風險 → Assumption Mapping 結構化排序 |
| **First Principles → Hypothesis Tree** | 創新驗證 | First Principles 重建 → Hypothesis Tree 設計驗證 |
| **Scenario Planning → Issue Tree** | 策略規劃 | 建構情境 → 每個情境用 Issue Tree 分析影響和策略 |
| **Issue Tree → Hypothesis Tree** | 探索到聚焦 | 先 Issue Tree 盤點 → 鎖定方向後轉 Hypothesis Tree 快速驗證 |
