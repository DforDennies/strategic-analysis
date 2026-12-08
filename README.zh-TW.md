# Strategic Analysis Frameworks

> **100+ 實戰商業/策略/顧問框架**，整理成 14 大類 — 從 MECE 到賽局理論，從 Porter 到定價，從心智模型到管理學。不是框架字典，而是**主動診斷問題、推薦框架、嚴謹應用、組合多框架**的 AI agent skill。

[![Frameworks](https://img.shields.io/badge/框架數量-100%2B-blue)](#框架索引)
[![Categories](https://img.shields.io/badge/分類-14大類-green)](#分類)
[![Game Theory Models](https://img.shields.io/badge/賽局理論-32模型-orange)](#11-賽局理論)
[![Management Theories](https://img.shields.io/badge/管理理論-30%2B-purple)](#13-管理與組織理論)
[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)

**相容平台：** Claude Code &middot; GitHub Copilot &middot; Codex &middot; Cursor &middot; Gemini CLI &middot; 任何 [agentskills.io](https://agentskills.io) 相容 agent

[English](README.md) | [繁體中文](#) | [日本語](README.ja.md)

---

## 問題

你知道 MECE，你聽過五力分析，你開會的時候能講出 JTBD。

但晚上 11 點要趕一份定價提案 — 你真的能**用** Monetizing Innovation 的 9 條規則嗎？你記得 Leader/Filler/Killer 功能分類的差別嗎？你能解釋什麼情況下 Bertrand 競爭比 Cournot 重要嗎？

**大部分人不行。** 而 AI 工具讓情況更糟：

> *「SWOT 分析：優勢 — 團隊能力好。劣勢 — 有競爭。」*

這不是分析，這是填空。拿去給客戶看會丟臉，拿來自己看也會丟臉。

**問題不是不知道框架名字，而是不知道怎麼真的用** — 子因素、判斷標準、常見錯誤、「什麼時候不該用這個框架」— 這些才是真分析和裝飾品的差別。

---

## 這個 Skill 做什麼

給你的 AI agent 一座**顧問等級的參考資料庫** — 不是框架摘要，而是資深分析師做真事需要的深度：

- **每個框架** 都有：What / When / When NOT / 子因素 / 判斷標準 / 案例 / 常見錯誤
- **主動五步驟流程**，先診斷你的問題再推薦框架
- **決策樹** 讓你不會每次都只用上次用的那個
- **組合模式** 處理需要多框架的真實問題
- **反模式清單** 在淺薄分析送出去之前攔住它

### 和其他 Skill 的差別

| | 其他 Skill | 這個 Skill |
|--|------------|-----------|
| **深度** | 一段話 | 完整子因素、判斷標準、案例、常見錯誤 |
| **框架數量** | 5–50 | **100+**，橫跨 14 大類 |
| **賽局理論** | 0–3 模型 | **32 模型** 附 payoff matrix |
| **流程** | 「這裡有一張清單」 | **診斷 → 選框架 → 嚴謹應用 → 組合 → Meta** |
| **判斷** | 只有結構 | **必須有 "so what"** — 框架是骨架，判斷是血肉 |
| **定價** | 基礎 | **Monetizing Innovation 9 規則 + L/F/K + G/B/B + WTP + 行為定價** |
| **防呆** | 無 | **反模式 + 每個框架都有「什麼時候不該用」** |
| **語言** | 英文 | **中英雙語** |

### 五步驟流程

```
Step 0: 載入知識     — 兩種模式：快速（只讀索引）或完整（索引 + reference）
Step 1: 問題診斷     — 先搞清楚問題類型再選框架
Step 2: 框架選擇     — 決策樹 + 多框架衝突時的判斷原則
Step 3: 嚴謹應用     — MECE 檢查、有判斷不只有結構、標明不確定性
Step 4: 組合與敘事    — 漏斗式 / 診斷-處方式 / 時間軸式 / 對抗式
Step 5: 回答框架問題   — 比較框架、解釋 trade-off、回答「什麼時候該用什麼」
```

---

## 快速開始

### Skills CLI

```bash
npx skills add DforDennies/strategic-analysis --global
```

### 手動安裝（Claude Code）

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp -R strategic-analysis ~/.claude/skills/strategic-analysis
```

### 手動安裝（OpenAI Codex）

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp strategic-analysis/AGENTS.md your-project/AGENTS.md
cp -R strategic-analysis/references your-project/.agents/references
```

### 手動安裝（跨平台）

```bash
cp -R strategic-analysis ~/.agents/skills/strategic-analysis
```

### 使用

```text
Use strategic-analysis to 分析這個市場進入策略
Use strategic-analysis to 比較五力分析和賽局理論，哪個適合分析這個競爭情境
Use strategic-analysis to 設計我們 SaaS 產品的定價策略
```

或直接說：

```text
幫我用 MECE 拆解這個問題
這個情境適合哪種賽局模型？
我該用什麼框架來分析定價？
```

---

## 分類

### 14 個深度 Reference Files

每個 reference file 不只有定義，每個框架都包含：
- **What** — 完整定義 + 歷史脈絡 + 誰提出的
- **When** — 明確的適用條件（以及不適用條件）
- **How** — 詳細子因素、評分標準、步驟
- **Example** — 真實商業案例
- **Common Mistakes** — 常見錯誤和如何避免

| # | 分類 | 框架 | Reference |
|---|------|------|-----------|
| 01 | **問題拆解** | MECE、Issue Tree、Hypothesis Tree、5 Whys、First Principles、魚骨圖、Scenario Planning、Pre-Mortem | [01-problem-decomposition.md](references/01-problem-decomposition.md) |
| 02 | **策略分析** | SWOT、Porter 五力（含每個力的子因素）、PESTEL、BCG、GE-McKinsey、Ansoff、VRIO、藍海策略（ERRC）、競爭策略、7S、Value Chain | [02-strategic-analysis.md](references/02-strategic-analysis.md) |
| 03 | **排序與決策** | RICE、ICE、MoSCoW、Kano、Value/Complexity、Eisenhower、Decision Matrix、WSJF、Stack Ranking | [03-prioritization.md](references/03-prioritization.md) |
| 04 | **定價與變現** | Monetizing Innovation（9 規則）、WTP、Good/Better/Best、Leader/Filler/Killer、五大變現模式、Van Westendorp、Conjoint Analysis、Price Elasticity | [04-pricing-monetization.md](references/04-pricing-monetization.md) |
| 05 | **客戶與創新** | JTBD、ODI、Design Thinking、Lean Startup、Customer Journey Map、Empathy Map、Value Proposition Canvas、BMC、Design Sprint | [05-customer-innovation.md](references/05-customer-innovation.md) |
| 06 | **成長與指標** | AARRR、North Star、OMTM、OKR、Flywheel、Unit Economics、Cohort Analysis、LTV/CAC、K-Factor、NRR、Sean Ellis Test | [06-growth-metrics.md](references/06-growth-metrics.md) |
| 07 | **溝通表達** | Pyramid Principle、SCQA、過去/現在/未來、So What/Why So、Minto Grouping、英雄旅程、Data Storytelling、Monroe 動機序列、SBI 回饋 | [07-communication.md](references/07-communication.md) |
| 08 | **變革管理** | Kotter 八步驟、ADKAR、Lewin、力場分析、採用曲線、Bridges 轉型模型、Kubler-Ross 變革曲線、組織 Nudge | [08-change-management.md](references/08-change-management.md) |
| 09 | **談判** | BATNA、ZOPA、Anchoring、Harvard 原則式談判、讓步策略、SPIN Selling、Challenger Sale、Thomas-Kilmann 風格 | [09-negotiation.md](references/09-negotiation.md) |
| 10 | **財務分析** | ROI、NPV/IRR、Payback、TCO、敏感度分析、Unit Economics、Break-Even、Contribution Margin、Real Options、Monte Carlo | [10-financial-analysis.md](references/10-financial-analysis.md) |
| 11 | **賽局理論** | **32 模型** — 囚徒困境、膽小鬼博弈、獵鹿賽局、性別之戰、Cournot、Bertrand、Stackelberg、信號賽局、逆選擇、道德風險、機制設計、以牙還牙、Bayesian Games、演化賽局、重複賽局、討價還價、消耗戰、贏家的詛咒、競合 | [11-game-theory.md](references/11-game-theory.md) |
| 12 | **心智模型與認知偏誤** | Munger 格柵思維、反演法、能力圈、二階思考、展望理論、損失厭惡、沉沒成本、黑天鵝/反脆弱、後悔最小化、Chesterton 圍欄、推力理論、20+ 認知偏誤 | [12-mental-models.md](references/12-mental-models.md) |
| 13 | **管理與組織理論** | **30+ 理論** — 代理理論、交易成本、RBV、動態能力、PDCA、六標準差、精實、Pareto、TOC、BSC、Maslow、Herzberg、SDT、Mintzberg、Conway 定律、Senge 第五項修練、破壞式創新、情境領導、三地平線 | [13-management-theory.md](references/13-management-theory.md) |
| 14 | **2x2 矩陣目錄** | 15+ 經典矩陣（BCG、Eisenhower、Value/Complexity、Power-Interest、Johari、Wardley、Kraljic、RACI、Skill-Will）+ DIY 矩陣建構指南 | [14-matrices.md](references/14-matrices.md) |

---

## 賽局理論為什麼值得特別介紹

大多數 AI skill 提到「賽局理論」就只有囚徒困境。我們涵蓋 **32 個模型**，每個都有：

- **Payoff Matrix** — 報酬矩陣
- **Business Application** — 商業應用場景
- **比較表** — 幫你選對模型
- **策略意涵** — 均衡代表什麼商業意義？

```
經典賽局：囚徒困境、膽小鬼、獵鹿、性別之戰、協調賽局
產業組織：Cournot、Bertrand、Stackelberg、Hotelling、Entry Deterrence
資訊經濟：信號、篩選、道德風險、逆選擇
機制設計：機制設計、拍賣理論、配對市場
動態賽局：以牙還牙、逆向歸納、重複賽局、Folk Theorem
進階：Bayesian Games、演化賽局、討價還價、消耗戰、公共財、贏家的詛咒、競合
```

---

## 框架選擇指南

不知道該用什麼框架？內建的決策樹幫你選：

```
你的問題類型？
│
├─ 診斷型（為什麼？）
│  ├─ 表面原因明顯，要追根因 → 5 Whys → Fishbone
│  ├─ 問題複雜，需要結構化拆解 → Issue Tree
│  └─ 假設現有做法根本錯誤 → First Principles
│
├─ 處方型（該怎麼做？）
│  ├─ 有多個方案要選 → Decision Matrix / 2x2 Matrix
│  ├─ 需要設計策略回應 → Five Forces / Game Theory
│  ├─ 定價或包裝 → Monetizing Innovation / G-B-B
│  └─ 談判準備 → BATNA / Harvard 方法
│
├─ 評估型（好不好？）
│  ├─ 評估市場/產業 → Five Forces / PESTEL
│  ├─ 評估公司定位 → SWOT / VRIO
│  └─ 評估財務可行性 → ROI / NPV / IRR
│
├─ 預測型（接下來會怎樣？）
│  ├─ 競爭互動 → Game Theory
│  └─ 技術採用 → Diffusion / S-Curve
│
├─ 排序型（先做什麼？）
│  ├─ 有量化數據 → RICE
│  ├─ 快速定性 → Value/Complexity / ICE
│  └─ 固定交期要取捨 → MoSCoW
│
└─ 溝通型（怎麼講？）
   ├─ 給高層的建議 → Pyramid Principle
   ├─ 要說服人改變 → SCQA
   └─ 要講故事建立共識 → Past/Present/Future
```

---

## 多框架組合

真實問題需要多個框架。四種組合模式：

| 模式 | 路徑 | 適用場景 |
|------|------|---------|
| **漏斗式** | Five Forces → SWOT → Blue Ocean → RICE | 從廣到窄逐步聚焦 |
| **診斷-處方** | 5 Whys → Decision Matrix → Kotter | 找根因然後開處方 |
| **時間軸式** | 過去(benchmarking) → 現在(gap analysis) → 未來(roadmap) | 要講故事的場合 |
| **對抗式** | 我方(VRIO) → 對手(Five Forces) → 互動(Game Theory) → 策略 | 競爭分析 |

### 常見場景速查

| 場景 | 組合 |
|------|------|
| 客戶培訓提案 | Past/Present/Future → MECE gap → ADKAR |
| 產品定價 | WTP → G/B/B + L/F/K → ROI Calculator → BATNA/ZOPA |
| 市場進入 | PESTEL → Five Forces → Game Theory (entry) → Blue Ocean |
| 產品路線圖 | JTBD → Kano → RICE → Value/Complexity |
| 組織變革 | Force Field → Kotter → ADKAR per person |
| 競爭策略 | Five Forces → 辨識賽局結構 → 選模型 → Credible Commitment |

---

## 實際分析範例

直接看 skill 的五步驟分析輸出 — 不是描述，是實際結果。

### 範例 1：SaaS 定價策略

> **輸入：** "Design a pricing strategy for an enterprise compliance monitoring SaaS."

| 步驟 | 做了什麼 |
|------|---------|
| **診斷** | 處方型 — 統一定價無法對應不同客群的價值認知 |
| **選框架** | Monetizing Innovation (Rules 1-4) + G/B/B + L/F/K + WTP + BATNA/ZOPA |
| **應用** | 分類 9 個功能為 Leader/Filler/Killer → 設計三層定價 → 選 per-seat 為 value metric |
| **組合** | L/F/K → G/B/B → WTP 驗證 → ROI Calculator → 談判護欄 |

**關鍵洞察：** SSO/SAML 是 **Killer** — 企業客戶認為應該內建。對 SSO 收費會直接流失訂單。

> [**完整分析 →**](examples/example-saas-pricing.md)

### 範例 2：日本市場進入策略

> **輸入：** "Should a Singapore B2B analytics company enter the Japanese enterprise market?"

| 步驟 | 做了什麼 |
|------|---------|
| **診斷** | 處方型 + 預測型 — 該用什麼進入方式 + 在位者如何回應？ |
| **選框架** | PESTEL → Five Forces → Game Theory (Entry Deterrence) → VRIO → Blue Ocean |
| **應用** | 日本總體環境掃描 → BI 市場競爭強度 → Stackelberg 進入模型 → 資源自評 |
| **組合** | 對抗式：我方 VRIO → 對手 Five Forces → 互動模型 → 藍海策略 |

**關鍵洞察：** 在位者不太可能對聚焦日語合規分析的利基進入者發動報復 — 市場區隔太小不值得打價格戰。

> [**完整分析 →**](examples/example-market-entry.md)

---

## 評估：有 Skill vs 沒有 Skill

我們做了 A/B 盲測：3 個測試案例，各自由 Claude 在沒載入 skill（baseline）和有載入 skill（skill-on）的情況下回答一次。5 個維度 × 5 分 = 每案例最高 25 分。

| 測試案例 | Baseline | Skill-On | 提升幅度 |
|---------|:--------:|:--------:|:--------:|
| **SaaS 定價策略** — 為統一收費 $500/月的 compliance SaaS 設計定價 | 14/25 | **25/25** | +79% |
| **競爭回應** — 回應 DoorDash 以低 30% 價格進入雲端廚房市場 | 13/25 | **25/25** | +92% |
| **框架比較題** — Kotter vs ADKAR 何時該用哪個 | 13/25 | **25/25** | +92% |
| **總計** | **40/75** | **75/75** | **+88%** |

### 差異在哪

| 維度 | Baseline | Skill-On |
|------|---------|----------|
| **深度** | 點名框架但不用子因素 | 完整子因素分析，每個因素有判斷 |
| **判斷力** | 泛泛結論（「做差異化」） | 精準洞察（「SSO 是 Killer — 對它收費會流失推動採購的那個利害關係人」） |
| **準確度** | 正確但表面 | 正確且有邊界條件、「什麼時候不該用」 |
| **可行性** | 一般性建議 | 具體行動計畫，含負責人、時程、談判護欄 |
| **嚴謹度** | 不標示不確定性 | MECE 驗證、假設標註信心水準、替代方案評估 |

> 完整評估輸出：[`eval/`](eval/) 目錄 — 3 baseline + 3 skill-on + 評分結果

---

## 資料夾結構

```
strategic-analysis/
├── SKILL.md                           # 主 skill（五步驟主動式顧問）
├── AGENTS.md                          # OpenAI Codex 版
├── references/
│   ├── 00-index.md                    # 框架速查索引（中英雙語，~190 行）
│   ├── 01~14                          # 中文深度 reference（14 個分類）
│   └── en/                            # 英文版 reference（全 14 個）
├── examples/                          # 完整分析範例
│   ├── example-saas-pricing.md
│   └── example-market-entry.md
├── .github/                           # Issue templates, PR template
├── CONTRIBUTING.md                    # 貢獻指南
├── README.md / README.zh-TW.md / README.ja.md
└── LICENSE                            # MIT
```

---

## 貢獻

歡迎貢獻！詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。每個框架都必須包含 **What / When / How / Example / Common Mistakes**。

---

## License

MIT License — 詳見 [LICENSE](LICENSE)。

---

<p align="center">
  <b>別再用你半懂的框架了。用深度來分析。</b><br>
  <sub>如果這幫助了你的思考，一顆星能幫助更多人找到它。</sub>
</p>
