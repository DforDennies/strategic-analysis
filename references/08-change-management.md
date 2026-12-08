# Change Management Frameworks

---

## Kotter's 8 Steps（科特八步驟）

**What:** John Kotter（Harvard Business School）提出的組織變革八步流程。從上而下、序列性的變革模型。最初發表於 1996 年 *Leading Change*，2014 年更新為 *Accelerate*。

**When:** 大型組織變革（數位轉型、AI 導入、組織重整、併購整合）。需要從高層啟動、層層推進的場合。

**When NOT to use:** 小範圍漸進改善（用 PDCA，見 `references/13-management-theory.md`）、個人層面的行為改變（用 ADKAR）。

**Structure:**

| Phase | 步驟 | 行動 | 關鍵產出 | 常見指標 |
|-------|------|------|---------|---------|
| **Create Climate** | 1. Create Urgency | 讓大家感受到「不變不行」 | 危機意識、數據佐證 | 管理層認同率 |
| | 2. Form Coalition | 組建有影響力的推動小組 | 跨部門核心團隊 | Coalition 覆蓋的部門數 |
| | 3. Create Vision | 描繪變革後的樣子 | 一句話願景 + 策略 | 電梯測試（30秒講完） |
| **Engage & Enable** | 4. Communicate Vision | 反覆溝通，各種渠道 | 全員理解方向 | 員工調查理解度 |
| | 5. Empower Action | 移除阻礙、授權行動 | 制度/流程調整 | 移除的阻礙數量 |
| | 6. Generate Quick Wins | 短期可見成果 | 證明變革有效 | 30/60/90 天成果 |
| **Implement & Sustain** | 7. Consolidate Gains | 擴大戰果、不要鬆懈 | 更多部門導入 | 擴散率 |
| | 8. Anchor in Culture | 新做法變成「就是這樣做」 | 制度化、KPI 連結 | 行為持續率 |

**Deep Dive — Step 1 Create Urgency（最關鍵的步驟）：**
- **Burning Platform 策略：** 用數據和案例讓人感受到「不變的代價」
- **方法：**
  - 展示競爭對手已經在做
  - 量化「不變」的成本（如：金管會 2027 年要查 AI 使用紀錄，現在不準備 → 罰款）
  - 客戶的聲音（「我們客戶已經在問為什麼你們還沒有...」）
  - 內部數據（「過去 6 個月 AI 相關資安事件增加 300%」）
- **注意：** 恐嚇過度會導致癱瘓，不是行動。要「急迫但有希望」。
- **Aiworks 應用：** 富邦投信 AI 培訓的 Urgency = 「同業已經在用 → 你們再不跟上會被甩開」

**Deep Dive — Step 6 Quick Wins（維持動能的關鍵）：**
- Quick Win 的三個標準：(1) 明顯可見 (2) 無可爭議 (3) 和變革目標直接相關
- **時間表：** 30 天內要有第一個 Quick Win，90 天內要有 3+ 個
- **選擇策略：** 挑最容易成功的部門先做 → 建立 showcase → 推廣到其他部門
- **Aiworks 應用：** Audit 導入的 Quick Win = 「第一週就能看到所有人的 ChatGPT 使用概覽」

**Common Mistakes:**
- 跳過第 1 步直接做（沒有急迫感，大家不動）
- 沒有 Quick Wins（Step 6）導致動能消失
- 太早宣布勝利（Step 7 → 鬆懈 → 回退 → Kotter 說至少要維持 3 年）
- Coalition 裡面沒有真正有權力的人（要有能調資源的人，不只是有熱情的人）
- 只做了 1-6 步就結束（Step 7-8 才是持久化的關鍵）

**Kotter's Accelerate（2014 更新）：**
- 原版是序列式（1→2→3→...→8）
- 新版改為「雙作業系統」：Hierarchy（日常運營）+ Network（變革推動）並行
- 八步不再是序列，而是同時運行的活動
- 核心觀點：大型組織需要「穩定運營」和「快速變革」同時存在

---

## ADKAR

**What:** Prosci 提出的個人層級變革模型。每個人必須通過五個階段才能完成行為改變。是全球最廣泛使用的 change management 認證體系（Prosci® Certified Change Practitioner）。

**When:** Kotter 管組織層面，ADKAR 管個人層面。用來診斷「這個人卡在哪裡」。

**When NOT to use:** 組織層面的策略性變革規劃（用 Kotter）、文化轉型（用 Lewin + 文化模型）。

**Structure:**

| 階段 | 問題 | 卡住時的表現 | 介入措施 | 負責人 |
|------|------|-------------|---------|--------|
| **A — Awareness** | 我知道為什麼要變嗎？ | 「不關我的事」「幹嘛要改」 | 溝通、數據、高層背書 | 高層/PM |
| **D — Desire** | 我想要參與變革嗎？ | 知道但不想動、消極抵抗 | WIIFM（What's In It For Me）、同儕影響、移除阻力 | 直屬主管 |
| **K — Knowledge** | 我知道怎麼做嗎？ | 想做但不會、缺乏技能 | 培訓、教材、hands-on workshop | 培訓/HR |
| **A — Ability** | 我能在實際工作中做到嗎？ | 受過訓但做不好、缺乏支援 | 實作練習、coaching、移除技術障礙 | 直屬主管 |
| **R — Reinforcement** | 新行為有被強化嗎？ | 做了但沒人認可、慢慢回退 | 獎勵、公開表揚、KPI 納入 | 高層/HR |

**How to Use — Barrier Point Analysis：**
1. 對每個人/群體評估五個階段（1-5 分）
2. 找到分數最低的階段（= barrier point）
3. **只處理 barrier point** — 不要跳過前面的階段去處理後面的
4. Barrier point 解決後，再評估下一個最低分的階段

**Key Insight:** 如果一個人卡在 Awareness，你送他去培訓（Knowledge）沒用。先解決「為什麼要變」再教「怎麼變」。

**WIIFM（What's In It For Me）設計：**

| 角色 | WIIFM |
|------|-------|
| 高層 | 合規風險降低、監管加分 |
| IT | 減少 shadow AI 管理負擔 |
| 一線員工 | 更好的 AI 工具、不用偷偷摸摸用 |
| 法遵 | 有稽核紀錄、有報表可以看 |

**Aiworks 應用 — 富邦投信 AI 培訓：**
- A（Awareness）：「同業已經在用 AI，我們要跟上」✓ 已有
- D（Desire）：「用了 AI 可以讓你每天省 2 小時做重複的事」→ 要做
- K（Knowledge）：培訓課程內容 → Aiworks 要提供的
- A（Ability）：培訓後的實作練習、辦公室時間 → 要設計
- R（Reinforcement）：使用率追蹤、月度表揚、KPI 納入 → 長期機制

**ADKAR for Training Design（培訓方案設計 Worked Example）：**

設計培訓方案時，不要直接排課表。先用 ADKAR 掃描受訓群體，針對不同 barrier point 設計不同介入：

| 階段 | 受訓群體的 Barrier Point | 培訓設計對策 | 格式 | 優先順序 |
|------|------------------------|-------------|------|---------|
| **A** 不知道為什麼要學 | 資深員工、後台行政 | Kick-off 高層致詞 + 同業案例 + 「不變的代價」數據 | 全員大會 30min | Phase 1 (Week 1) |
| **D** 知道但不想學 | 中階主管、已有成熟工作流的人 | Power User showcase（同儕示範）+ WIIFM 個人化 ROI | 部門會議 + 1-on-1 | Phase 1 (Week 1-2) |
| **K** 想學但不會 | 多數一線員工 | 分群 hands-on workshop（按職能：研究/行銷/合規）+ 即用 prompt 範本 | 小班 20-30 人 × 2hr | Phase 2 (Week 3-6) |
| **A** 學了但做不到 | 上過課的人 | Office Hours、Buddy System（配對 power user）、部門實作挑戰賽 | 持續 coaching | Phase 3 (Month 2-3) |
| **R** 做了但沒被強化 | 已在用的早期採用者 | 月度成果分享會、KPI 納入「AI 使用率」、表揚制度 | 制度化 | Phase 3 ongoing |

**關鍵原則：**
1. **不要全員同時上同一堂課** — 卡在 A 的人需要 urgency，卡在 K 的人需要 hands-on，混在一起兩邊都不滿意
2. **先處理 A/D 再處理 K** — 沒有動機的人送去培訓等於浪費資源（這是 90% 企業 AI 培訓失敗的原因）
3. **搭配 Value/Complexity Matrix 排序培訓模組** — Quick Win 先做（prompt 範本、showcase），Strategic 後做（部門客製化流程）
4. **30 天內要有 Quick Win** — 第一個可見成果（如「10 個即用 prompt 範本」）要在啟動後一週內發放

**Common Mistakes:**
- 只做 K（培訓）不做 A 和 D（結果大家上完課沒人用）→ 這是大部分 AI 培訓失敗的原因
- 忽略 R（沒有持續強化，6 個月後回到原樣）
- 把所有人當同一個階段處理（不同人卡在不同地方）
- Desire 只用「胡蘿蔔」不處理「阻力」（有些人的 Desire 低不是因為沒好處，而是因為有恐懼）

---

## Lewin's Change Model（盧因三階段模型）

**What:** Kurt Lewin（1947）提出的最簡潔變革模型：Unfreeze → Change → Refreeze。是所有後續變革模型的理論基礎（Kotter 八步本質上是 Lewin 的展開）。

**When:** 理解變革的基本動態。作為其他模型的底層邏輯。教學和溝通時最好用。

**Structure:**

| 階段 | 比喻 | 行動 | 核心任務 | 持續時間 |
|------|------|------|---------|---------|
| **Unfreeze** | 把冰塊融化 | 打破現狀、建立變革動機 | 製造不滿、降低阻力 | 通常最花時間 |
| **Change** | 重新塑形 | 實施新行為、新流程、新系統 | 學習、實驗、適應 | 核心實施期 |
| **Refreeze** | 凝固成新形狀 | 固化新行為成為常態 | 制度化、融入文化 | 至少 6-12 個月 |

**Lewin's Equilibrium Theory（場理論基礎）：**
- 組織處於「推力」和「阻力」的平衡中（Quasi-Stationary Equilibrium）
- 要改變平衡，有兩種策略：(1) 增強推力 (2) 減弱阻力
- **Lewin 的核心洞見：減弱阻力通常比增強推力更有效** → 因為增強推力會引發更大的阻力反彈

**Key Insight:** 大部分變革失敗是因為 Unfreeze 不充分（舊行為太穩固）或 Refreeze 不夠（新行為沒有被固化）。

**vs Kotter:** Kotter Step 1-4 ≈ Unfreeze，Step 5-7 ≈ Change，Step 8 ≈ Refreeze。

**Criticism & Modern View:**
- 傳統批評：太線性、假設有「穩定態」可以 Refreeze → 但現代商業環境是持續變化的
- 現代回應：Refreeze 不是回到靜止，而是「讓新行為自動化到不需要刻意維持」→ 然後下一個 Unfreeze 開始

**Common Mistakes:**
- 直接跳到 Change（沒有先 Unfreeze，大家抵抗）
- Change 完就結束（沒有 Refreeze，慢慢回退到舊行為）
- Unfreeze 只靠講道理（情感面也要處理 → 見 Bridges Transition Model）
- 把 Refreeze 當成「回到穩定」而不是「讓新行為成為預設」

---

## Force Field Analysis（力場分析）

**What:** Lewin 的配套工具。把推動變革的力量（Driving Forces）和阻礙變革的力量（Restraining Forces）視覺化對比。

**When:** 在推動任何變革之前，系統性盤點有利和不利因素。可用於任何需要「推動改變」的場景。

**How to Use — 六步驟：**
1. **定義要分析的變革**（具體的、一句話）
2. **列出所有 Driving Forces**（左側，推力）
3. **列出所有 Restraining Forces**（右側，阻力）
4. **為每個力量評分**（1-5，代表強度）
5. **策略設計：** 優先減弱最大的阻力，其次增強推力
6. **行動計劃：** 每個策略對應具體行動和負責人

**Worked Example — 導入 Audit 到富邦：**
```
Driving Forces → ║ ← Restraining Forces
                 ║
高層支持 (5) ───→║←─── 員工抗拒被監控 (4)
合規要求 (5) ───→║←─── 預算有限 (3)
同業壓力 (4) ───→║←─── 現有系統整合複雜 (4)
效率提升 (3) ───→║←─── 缺乏 AI 治理知識 (3)
資安事件 (4) ───→║←─── 部門本位主義 (3)
                 ║
推力合計: 21     ║     阻力合計: 17
```

**策略設計：**
- 最大阻力「員工抗拒被監控 (4)」→ 重新定位為「保護員工」而非「監控員工」
- 第二大阻力「現有系統整合複雜 (4)」→ 技術 POC 證明可行性
- 增強推力「效率提升 (3→5)」→ 量化 ROI、做 demo

**Key Insight:**
- 增強推力會讓阻力也增強（人被逼會反彈）→ **Force Amplification Effect**
- 減弱阻力讓系統自然移動 → 更持久
- **最好的策略通常是把阻力轉化為推力**（例：「員工怕被監控」→ 讓員工看到 Audit 保護他們不被 AI 誤導）

**Common Mistakes:**
- 只列推力不列阻力（盲目樂觀）
- 把所有力量等權重看待（要評分）
- 只想增強推力（應該先減弱阻力）
- 忽略情感面的阻力（不只是理性的反對，還有恐懼、習慣、面子）

---

## Bridges Transition Model（布里奇斯過渡模型）

**What:** William Bridges（1991）*Managing Transitions* 提出。區分「Change」（外在的，事件性的）和「Transition」（內在的，心理性的）。Change 是發生在你身上的事，Transition 是你心理上的轉變過程。

**When:** 變革已經啟動但人們適應不良、情緒問題多、士氣低落。補充 Kotter/Lewin 在心理面的不足。

**When NOT to use:** 純流程/系統層面的變革（不涉及人的心理調適）。

**Three Phases:**

| Phase | 描述 | 人的感受 | 領導者該做的 |
|-------|------|---------|------------|
| **Ending / Letting Go** | 放下舊的 | 失落、恐懼、憤怒、否認 | 承認損失、允許哀悼、解釋為什麼 |
| **Neutral Zone** | 舊的已去、新的未到 | 混亂、焦慮、創造力突然冒出 | 提供臨時結構、鼓勵實驗、耐心 |
| **New Beginning** | 擁抱新的 | 興奮、能量回來、新身份認同 | 慶祝、強化、建立新常態 |

**Key Insight — Neutral Zone 是最重要的：**
- 大部分領導者急著跳過 Neutral Zone → 但這裡是創造力和新想法湧現的地方
- Neutral Zone 也是最危險的：人們最容易離職、最容易退回舊行為
- **管理策略：** 設定短期里程碑（讓人有方向感）、建立 peer support group、允許嘗試和犯錯

**vs Lewin:** Lewin 看的是「事件」（Unfreeze/Change/Refreeze），Bridges 看的是「心理」（Ending/Neutral Zone/Beginning）。兩者不同步：Change 可能在 Day 1 發生，但 Transition 可能需要 6 個月。

**vs Kübler-Ross:** 兩者都處理心理過程，但 Kübler-Ross 是個人面對損失的反應，Bridges 是組織變革的過渡模型。Bridges 更聚焦在「往前走」而非「處理悲傷」。

**Aiworks 應用 — AI 培訓中的 Transition：**
- **Ending：** 員工要放下「我不需要 AI」「AI 會取代我」的想法
- **Neutral Zone：** 學習期的不安全感 → 要有容錯空間和支援
- **New Beginning：** 「AI 是我的工具」→ 新的工作身份認同

---

## Kübler-Ross Change Curve（庫伯勒—羅斯變革曲線）

**What:** Elisabeth Kübler-Ross（1969）*On Death and Dying* 提出的五階段模型，原用於描述面對死亡的心理歷程，後被廣泛應用於組織變革中描述人們面對變化的情緒反應。

**When:** 預測和管理人們對變革的情緒反應。設計溝通策略時的「情緒地圖」。

**Five Stages (adapted for organizational change):**

```
情緒/效能
  ↑
  │  ╲ Denial          ╱ Acceptance
  │   ╲               ╱
  │    ╲  Anger       ╱
  │     ╲            ╱
  │      ╲ Bargaining╱
  │       ╲        ╱
  │        ╲ Depression
  │         ╲    ╱
  └─────────────────────→ 時間
```

| Stage | 在組織中的表現 | 領導者該做的 |
|-------|--------------|------------|
| **Denial（否認）** | 「這不會真的發生吧」「又要改了啊」 | 持續溝通、提供事實和時間表 |
| **Anger（憤怒）** | 「為什麼是我們？」「這很不公平」 | 傾聽、允許表達、不要壓制 |
| **Bargaining（討價還價）** | 「可不可以只改一部分？」「能不能延後？」 | 在不影響目標的前提下給彈性 |
| **Depression（沮喪）** | 低產出、缺席增加、消極 | 提供支援、一對一關心、降低期望 |
| **Acceptance（接受）** | 「好吧，要怎麼做？」 | 提供培訓、分配角色、建立新常態 |

**Key Insight:**
- 不是每個人都會經歷所有階段
- 不是線性的 — 人們會在階段間來回
- **不同人進入不同階段的速度不同** → 團隊中同時存在多個階段的人
- 不要試圖「跳過」負面階段 — 壓制情緒只會延長過渡期

**Management Strategy by Stage:**

| Stage | 溝通方式 | 忌諱 |
|-------|---------|------|
| Denial | 事實 + 時間表 + 重複講 | 不要假設講一次就懂 |
| Anger | 傾聽 + 不防衛 + 給出口 | 不要壓制或懲罰情緒表達 |
| Bargaining | 有條件的彈性 + 不動搖核心 | 不要為了平息而承諾做不到的 |
| Depression | 同理 + 實際支援 + 降低壓力 | 不要說「振作起來」「想開點」 |
| Acceptance | 培訓 + 角色 + 慶祝 | 不要放鬆，這時候要加速推進 |

**Common Mistakes:**
- 以為每個人的曲線都一樣（Early Adopter 可能跳過大部分負面階段）
- 把「表面配合」當成 Acceptance（實際可能還在 Bargaining）
- 看到 Depression 就慌張加碼推力（應該是給時間和支援）
- 忽略 Anger 階段（憤怒如果被壓制會轉為消極抵抗，更難處理）

---

## Adoption / Diffusion Curve（擴散曲線）

**What:** Everett Rogers（1962）*Diffusion of Innovations* 提出的技術採用曲線。把使用者依採用時間分成五群。是產品推廣和內部導入的經典模型。

**When:** 設計推廣策略、了解為什麼有些人先用有些人不用。新產品上市和內部系統導入都適用。

**Structure:**
```
              ┌───┐
         ┌────┤   ├────┐
    ┌────┤    │   │    ├────┐
────┤    │    │   │    │    ├────
  2.5%  13.5%  34%   34%  16%
Innovators │ Early  │ Late  │ Laggards
       Early  Majority Majority
       Adopters
```

| 群體 | 佔比 | 核心特徵 | 決策邏輯 | 怎麼打動 |
|------|------|---------|---------|---------|
| **Innovators** | 2.5% | 愛嘗鮮、容忍風險、技術導向 | 「這個新」 | 給最新的東西、beta access |
| **Early Adopters** | 13.5% | 有遠見、願意投資、意見領袖 | 「這個能幫我贏」 | 展示願景和潛力、ROI |
| **Early Majority** | 34% | 務實、要看到證據、跟著 leader | 「這個已經有人成功了」 | 案例、數據、同儕推薦 |
| **Late Majority** | 34% | 保守、從眾壓力、怕被落下 | 「大家都在用了」 | 社會證明、降低進入門檻 |
| **Laggards** | 16% | 極度抗拒改變、懷舊、自主 | 「我非得用不可」 | 只有強制或淘汰（不用花太多資源） |

### The Chasm（鴻溝）⭐

Geoffrey Moore 在 *Crossing the Chasm*（1991）指出 Early Adopters 和 Early Majority 之間有一道鴻溝。很多產品死在這裡。

**為什麼有 Chasm：**
- Early Adopters 要的是「潛力和願景」
- Early Majority 要的是「完整解決方案和案例」
- 這兩群人的購買邏輯完全不同 → 打動 EA 的方式對 EM 無效

**跨越鴻溝的策略（Moore's Playbook）：**
1. **選一個 Beachhead Segment：** 聚焦一個 niche market 全力打透
2. **Whole Product：** 提供完整解決方案，不是半成品（含導入、培訓、支援）
3. **Compelling Reason to Buy：** 不只是「有」這個產品，而是「不用會怎樣」
4. **社會證明：** Case study、推薦信、同業使用率

**Aiworks 應用：**
- Audit 目前在 Early Adopters 階段（富邦、幾家金控先行者）
- 要跨越 Chasm 到 Early Majority：
  - Beachhead = 台灣金控（同質性高、監管壓力大）
  - Whole Product = Audit + 培訓 + 顧問（不只是軟體）
  - Compelling Reason = 金管會查核（2027 → urgency）
  - 社會證明 = 富邦案例（需要寫 case study）

**Common Mistakes:**
- 用打動 Early Adopters 的方式去說服 Early Majority
- 忽略 Chasm（以為 EA 成功就代表會自然擴散）
- 在 AI 培訓設計中：種子用戶 ≈ Early Adopters，但要設計機制幫他們跨越到 Early Majority
- 在 Chasm 裡面時做太多 segment → 資源分散 → 一個都打不透

---

## Nudge Theory（推力理論 — 組織變革應用）

**What:** Richard Thaler & Cass Sunstein（2008）*Nudge* 提出。透過設計「選擇架構」（Choice Architecture）來引導人們做出更好的決策，而不是強制或禁止。2017 年 Thaler 因此獲諾貝爾經濟學獎。

**When:** 要改變行為但不能/不想強制、想提高採用率、設計 UX/流程。

**When NOT to use:** 合規性變革（法規要求的就要強制）、緊急危機（沒時間慢慢推）。

**Core Principles（EAST 框架）：**

| Principle | 做法 | 範例 |
|-----------|------|------|
| **Easy（簡單）** | 降低行動門檻、設為預設 | AI 工具預裝在所有人電腦 |
| **Attractive（吸引）** | 讓好的選項更顯眼 | 把 AI 助手放在最顯眼的位置 |
| **Social（社會性）** | 利用社會證明、同儕壓力 | 「你的部門 80% 同事已經在用了」 |
| **Timely（及時）** | 在最佳時機介入 | 在員工卡住時彈出「要不要試試 AI？」 |

**Common Nudges for AI Adoption:**

| Nudge | 設計 | 預期效果 |
|-------|------|---------|
| **Default Opt-In** | AI 工具預設開啟 | 使用率 +50-70%（opt-in vs opt-out 的差異） |
| **Social Proof** | 儀表板顯示「本部門 AI 使用率 73%」 | 從眾效應推動 Late Majority |
| **Commitment Device** | 請主管在會議中公開承諾使用 | 一致性原則驅動後續行為 |
| **Feedback Loop** | 每週 email 顯示「你用 AI 省了 X 小時」 | 正向強化 |
| **Loss Framing** | 「不用 AI 的人平均多花 2 小時」 | 損失厭惡（比「用了省 2 小時」更有效） |

**vs Mandate（強制）：** Nudge 保留選擇自由，Mandate 不保留。Nudge 在自願性高的場景更有效（AI 使用），Mandate 在合規性場景更適合（資安政策）。兩者可以並用。

---

## Resistance Patterns（變革抵抗的六種模式）

**What:** 整合多個變革管理理論，歸納組織中常見的抵抗模式和應對策略。

| 模式 | 表現 | 根因 | 應對 |
|------|------|------|------|
| **知識性抗拒** | 「我不知道怎麼做」 | 缺乏技能或資訊 | 培訓、coaching、Q&A |
| **情緒性抗拒** | 「我害怕 AI 取代我」 | 恐懼、不安全感 | 同理、一對一對話、展示 AI + 人的案例 |
| **政治性抗拒** | 「這會削弱我的權力」 | 權力重新分配 | 給新角色、納入 coalition、WIIFM |
| **習慣性抗拒** | 「舊方法也很好啊」 | 路徑依賴、舒適區 | 讓新方法比舊方法更方便（Nudge: Easy） |
| **價值觀抗拒** | 「這不符合我們的文化」 | 核心信念衝突 | 重新定義文化（不是「監控」是「保護」） |
| **集體性抗拒** | 整個部門消極抵制 | 群體動態、從眾 | 找到 informal leader、破解群體動態 |

**診斷技巧：**
- 表面理由 ≠ 真實原因（說「沒時間」可能是「不想學」）
- 問「如果我幫你解決 [表面理由]，你會用嗎？」→ 如果答案是「嗯...可能」→ 還有其他原因
- **1-on-1 比 survey 有效** — 人們不會在公開場合說出真正的抗拒原因

---

## Change Readiness Assessment（變革準備度評估）

**What:** 在啟動變革前評估組織的準備程度，決定變革策略的力度和速度。

**評估維度（SCORE 模型）：**

| 維度 | 評估問題 | 1-5 分 |
|------|---------|--------|
| **S — Sponsorship** | 有高層真心支持嗎？有資源嗎？ | |
| **C — Culture** | 組織文化接受變革嗎？過去變革成功過嗎？ | |
| **O — Organizational Capacity** | 有能力同時做變革和日常嗎？不是已經在推太多東西了？ | |
| **R — Resistance** | 預期的抵抗程度？有已知的反對者嗎？ | |
| **E — Execution History** | 過去變革的執行力如何？有好的 PM 嗎？ | |

**評分解讀：**
- **20-25 分：** 高準備度 → 可以快速推進
- **15-19 分：** 中準備度 → 需要更多 Unfreeze 工作
- **10-14 分：** 低準備度 → 先解決基礎問題再啟動
- **5-9 分：** 極低 → 重新考慮是否現在推動

**Aiworks 應用 — 客戶評估：**
- 在提案前用 SCORE 評估客戶的準備度
- 分數低的客戶 → 加入更多 Change Management 顧問服務 → 提高客單價
- 分數高的客戶 → 快速導入 → 拿到 Quick Win → 做 Case Study

---

## Framework Comparison & Selection Guide

| Framework | 層級 | 焦點 | 最適場景 | 組合建議 |
|-----------|------|------|---------|---------|
| **Kotter 8 Steps** | 組織 | 流程 | 大型數位轉型 | + ADKAR（個人層） + Kübler-Ross（情緒面） |
| **ADKAR** | 個人 | 行為 | 診斷個人卡點 | + Kotter（組織層） |
| **Lewin** | 組織 | 動態 | 教學、概念理解 | + Force Field（配套分析工具） |
| **Force Field** | 分析工具 | 推力/阻力 | 策略規劃 | + Lewin（提供架構） |
| **Bridges** | 個人 | 心理 | 情緒管理 | + Kübler-Ross（更細的情緒階段） |
| **Kübler-Ross** | 個人 | 情緒 | 預測情緒反應 | + Bridges（過渡管理） |
| **Adoption Curve** | 市場/組織 | 擴散 | 推廣策略 | + Kotter（推動機制） + Nudge（行為設計） |
| **Nudge** | 行為設計 | 選擇架構 | 提高採用率 | + Adoption Curve（分群策略） |

**黃金組合（AI 導入推薦）：**
1. **Change Readiness Assessment** → 評估準備度
2. **Kotter 8 Steps** → 組織層面推動框架
3. **ADKAR** → 個人層面診斷和介入
4. **Adoption Curve + Chasm** → 推廣策略設計
5. **Nudge** → 行為設計，提高採用率
6. **Kübler-Ross** → 管理過程中的情緒反應
