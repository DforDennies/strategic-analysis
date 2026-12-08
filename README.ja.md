# Strategic Analysis Frameworks

> **100以上の実戦コンサルティング＆戦略フレームワーク**を14カテゴリーに体系化 — MECEからゲーム理論、Porterから価格設定、メンタルモデルから経営理論まで。フレームワーク辞典ではなく、**問題を診断し、最適なフレームワークを推奨し、厳密に適用し、複数フレームワークを組み合わせる**AIエージェントスキル。

[![Frameworks](https://img.shields.io/badge/フレームワーク-100%2B-blue)](#フレームワーク索引)
[![Categories](https://img.shields.io/badge/カテゴリー-14-green)](#カテゴリー)
[![Game Theory Models](https://img.shields.io/badge/ゲーム理論-32モデル-orange)](#11-ゲーム理論)
[![Management Theories](https://img.shields.io/badge/経営理論-30%2B-purple)](#13-経営組織理論)
[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)

**対応プラットフォーム：** Claude Code &middot; GitHub Copilot &middot; Codex &middot; Cursor &middot; Gemini CLI &middot; [agentskills.io](https://agentskills.io) 対応エージェント全般

[English](README.md) | [繁體中文](README.zh-TW.md) | [日本語](#)

---

## 課題

あなたはMECEを知っている。ファイブフォースも聞いたことがある。ミーティングでJTBDを言える。

でも夜11時、明日締切の価格提案書を作っているとき — Monetizing Innovationの9つのルールを本当に**使える**だろうか？ Leader/Filler/Killer機能分類の違いを覚えているだろうか？ Bertrand競争がCournotより重要な場面を説明できるだろうか？

**ほとんどの人はできない。** そしてAIツールは事態を悪化させる：

> *「SWOT分析：強み — チームが優秀。弱み — 競合が存在する。」*

これは分析ではない。空欄を埋めただけだ。クライアントに見せたら恥ずかしい。自分で見ても恥ずかしい。

**問題はフレームワークの名前を知らないことではない。本当に使い方を知らないことだ** — サブ要因、判断基準、よくあるミス、「このフレームワークを使うべきでないとき」— これが本物の分析と飾りの違いを分ける。

---

## このスキルの機能

AIエージェントに**コンサルタントレベルのリファレンスライブラリ**を提供する — フレームワークの要約ではなく、シニアアナリストが実務で必要とする深さ：

- **各フレームワーク**に：What / When / When NOT / サブ要因 / 判断基準 / 事例 / よくあるミス
- **能動的5ステッププロセス**で、フレームワークを推奨する前に問題を診断
- **決定木**で、前回と同じものを選ぶだけにならない
- **組合せパターン**で、複数フレームワークが必要な実際の問題に対応
- **アンチパターン**で、浅い分析が送られる前にキャッチ

### 他のスキルとの違い

| | 他のスキル | このスキル |
|--|-----------|----------|
| **深さ** | 1段落 | 完全なサブ要因・判断基準・事例・よくあるミス |
| **フレームワーク数** | 5〜50 | **100以上**、14カテゴリー |
| **ゲーム理論** | 0〜3モデル | **32モデル**（利得行列付き） |
| **プロセス** | 「リストをどうぞ」 | **診断→選択→適用→組合せ→メタ** |
| **判断力** | 構造のみ | **「so what」が必須** — フレームワークは骨格、判断が血肉 |
| **価格設定** | 基本 | **Monetizing Innovation 9ルール + L/F/K + G/B/B + WTP + 行動価格** |
| **失敗防止** | なし | **アンチパターン + 各フレームワークに「使うべきでないとき」** |
| **言語** | 英語のみ | **バイリンガル（英語＋繁體中文）** |

### 5ステッププロセス

```
Step 0: 知識のロード    — 2モード：クイック（索引のみ）またはフル（索引＋リファレンス）
Step 1: 問題の診断      — フレームワークを選ぶ前に問題タイプを把握
Step 2: フレームワーク選択 — 決定木＋複数フレームワーク競合時の判断基準
Step 3: 厳密な適用      — MECEチェック、判断力（構造だけでなく）、不確実性の明示
Step 4: 組合せと物語化   — ファネル型/診断-処方型/時間軸型/対抗型
Step 5: メタ知識       — フレームワーク比較、トレードオフ説明、「いつ何を使うか」への回答
```

---

## クイックスタート

### Skills CLI

```bash
npx skills add DforDennies/strategic-analysis --global
```

### 手動インストール（Claude Code）

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp -R strategic-analysis ~/.claude/skills/strategic-analysis
```

### 手動インストール（OpenAI Codex）

```bash
git clone https://github.com/DforDennies/strategic-analysis.git
cp strategic-analysis/AGENTS.md your-project/AGENTS.md
cp -R strategic-analysis/references your-project/.agents/references
```

### 手動インストール（クロスランタイム）

```bash
cp -R strategic-analysis ~/.agents/skills/strategic-analysis
```

### 使い方

```text
Use strategic-analysis to analyze this market entry strategy.
Use strategic-analysis to この競争状況にはFive ForcesとGame Theoryのどちらが適切か比較して。
Use strategic-analysis to SaaS製品の価格戦略を設計して。
```

---

## カテゴリー

### 14の深掘りリファレンスファイル

各リファレンスファイルには定義だけでなく、各フレームワークに以下を含みます：
- **What** — 歴史的背景を含む完全な定義
- **When** — 具体的な適用条件（および非適用条件）
- **How** — サブ要因、スコアリング基準、ステップバイステップ手順
- **Example** — 実際のビジネスケース
- **Common Mistakes** — よくある間違いと回避方法

| # | カテゴリー | フレームワーク | リファレンス |
|---|-----------|-------------|------------|
| 01 | **問題分解** | MECE、イシューツリー、仮説ツリー、5 Whys、第一原理、フィッシュボーン | [01-problem-decomposition.md](references/01-problem-decomposition.md) |
| 02 | **戦略分析** | SWOT、Porter五つの力（サブ要因付き）、PESTEL、BCG、GE-McKinsey、Ansoff、VRIO、ブルーオーシャン、7S | [02-strategic-analysis.md](references/02-strategic-analysis.md) |
| 03 | **優先順位付け** | RICE、ICE、MoSCoW、狩野モデル、Value/Complexity、Eisenhower、WSJF | [03-prioritization.md](references/03-prioritization.md) |
| 04 | **価格設定・収益化** | Monetizing Innovation（9ルール）、WTP、Good/Better/Best、Leader/Filler/Killer、Van Westendorp | [04-pricing-monetization.md](references/04-pricing-monetization.md) |
| 05 | **顧客・イノベーション** | JTBD、ODI、デザイン思考、リーンスタートアップ、カスタマージャーニー、VPC、BMC | [05-customer-innovation.md](references/05-customer-innovation.md) |
| 06 | **成長・指標** | AARRR、ノーススター、OMTM、OKR、フライホイール、ユニットエコノミクス、コホート分析、LTV/CAC | [06-growth-metrics.md](references/06-growth-metrics.md) |
| 07 | **コミュニケーション** | ピラミッド原則、SCQA、過去/現在/未来、データストーリーテリング、モンローの動機付け序列 | [07-communication.md](references/07-communication.md) |
| 08 | **変革管理** | Kotter 8ステップ、ADKAR、Lewin、フォースフィールド、Bridges、Kubler-Ross | [08-change-management.md](references/08-change-management.md) |
| 09 | **交渉** | BATNA、ZOPA、アンカリング、ハーバード原則式交渉、SPIN Selling、Challenger Sale | [09-negotiation.md](references/09-negotiation.md) |
| 10 | **財務分析** | ROI、NPV/IRR、Payback、TCO、感度分析、ユニットエコノミクス、損益分岐、リアルオプション | [10-financial-analysis.md](references/10-financial-analysis.md) |
| 11 | **ゲーム理論** | **32モデル** — 囚人のジレンマ、チキンゲーム、鹿狩りゲーム、男女の戦い、クールノー、ベルトラン、シュタッケルベルク、シグナリング、逆選択、モラルハザード、メカニズムデザイン、しっぺ返し、ベイジアンゲーム、進化ゲーム、繰り返しゲーム、交渉理論、消耗戦、勝者の呪い、コーペティション | [11-game-theory.md](references/11-game-theory.md) |
| 12 | **メンタルモデル・認知バイアス** | マンガーのラティスワーク、反転思考、能力の輪、二次効果、プロスペクト理論、損失回避、サンクコスト、ブラックスワン/アンチフラジャイル、20以上の認知バイアス | [12-mental-models.md](references/12-mental-models.md) |
| 13 | **経営・組織理論** | **30以上の理論** — エージェンシー理論、取引コスト、RBV、動的ケイパビリティ、PDCA、シックスシグマ、リーン、パレート、TOC、BSC、マズロー、ハーズバーグ、SDT、ミンツバーグ、コンウェイの法則、センゲ第五の規律、破壊的イノベーション | [13-management-theory.md](references/13-management-theory.md) |
| 14 | **2×2マトリクスカタログ** | 15以上の定番マトリクス＋DIYマトリクス構築ガイド | [14-matrices.md](references/14-matrices.md) |

---

## ゲーム理論が特別な理由

ほとんどのAIスキルは「ゲーム理論」と言えば囚人のジレンマだけ。本スキルは**32モデル**をカバー：

- **利得行列** — 全クラシックゲーム
- **ビジネス応用** — 各モデルの実務適用（学術だけでなく）
- **比較表** — 正しいモデルの選び方
- **戦略的示唆** — 均衡がビジネスに何を意味するか

```
クラシック：囚人のジレンマ、チキン、鹿狩り、男女の戦い、協調ゲーム
産業組織：クールノー、ベルトラン、シュタッケルベルク、ホテリング、参入阻止
情報の経済学：シグナリング、スクリーニング、モラルハザード、逆選択
メカニズムデザイン：メカニズムデザイン、オークション理論、マッチング市場
動的ゲーム：しっぺ返し、後方帰納法、繰り返しゲーム、フォーク定理
応用：ベイジアン、進化ゲーム、交渉、消耗戦、公共財、勝者の呪い、コーペティション
```

---

## フレームワーク選択ガイド

どのフレームワークを使うべきか分からない？内蔵の決定木が助けます：

```
あなたの問題タイプは？
│
├─ 診断型（なぜ？）
│  ├─ 表面的原因は明確、根本原因を追求 → 5 Whys → フィッシュボーン
│  ├─ 複雑で構造化が必要 → イシューツリー
│  └─ 現行アプローチが根本的に間違い？ → 第一原理
│
├─ 処方型（何をすべき？）
│  ├─ 複数の選択肢から選ぶ → 意思決定マトリクス / 2x2
│  ├─ 戦略的対応が必要 → Five Forces / ゲーム理論
│  ├─ 価格設定・パッケージング → Monetizing Innovation / G-B-B
│  └─ 交渉準備 → BATNA / ハーバード方式
│
├─ 評価型（どれほど良い？）
│  ├─ 市場・産業評価 → Five Forces / PESTEL
│  ├─ 自社ポジション → SWOT / VRIO
│  └─ 財務実行可能性 → ROI / NPV / IRR
│
├─ 予測型（何が起きる？）
│  ├─ 競争ダイナミクス → ゲーム理論
│  └─ 技術採用 → Diffusion / S-Curve
│
├─ 優先順位型（何から？）
│  ├─ 定量データあり → RICE
│  ├─ 定性的に素早く → Value/Complexity / ICE
│  └─ 期限固定でトレードオフ → MoSCoW
│
└─ コミュニケーション型（どう伝える？）
   ├─ 経営層への提案 → ピラミッド原則
   ├─ 変化を説得 → SCQA
   └─ コンセンサス構築 → 過去/現在/未来
```

---

## マルチフレームワーク組合せ

実際の問題には複数のフレームワークが必要。4つの組合せパターン：

| パターン | 経路 | 適用場面 |
|---------|------|---------|
| **ファネル型** | Five Forces → SWOT → Blue Ocean → RICE | 広から狭へ段階的に絞る |
| **診断-処方型** | 5 Whys → Decision Matrix → Kotter | 根本原因を見つけ処方する |
| **時間軸型** | 過去(ベンチマーク) → 現在(ギャップ分析) → 未来(ロードマップ) | ストーリーテリング |
| **対抗型** | 自社(VRIO) → 競合(Five Forces) → 相互作用(ゲーム理論) → 戦略 | 競争分析 |

---

## 実践例

スキルの5ステップ分析出力を直接ご覧ください。

### 例1：SaaS 価格戦略

> **入力：** "Design a pricing strategy for an enterprise compliance monitoring SaaS."

| ステップ | 内容 |
|---------|------|
| **診断** | 処方型 — 一律価格では異なる顧客セグメントの価値認識に対応できない |
| **選択** | Monetizing Innovation (Rules 1-4) + G/B/B + L/F/K + WTP + BATNA/ZOPA |
| **適用** | 9機能をLeader/Filler/Killerに分類 → 3段階価格設計 → per-seatをバリューメトリクスに |
| **組合せ** | L/F/K → G/B/B → WTP検証 → ROI計算ツール → 交渉ガードレール |

> [**完全分析 →**](examples/example-saas-pricing.md)

### 例2：日本市場参入戦略

> **入力：** "Should a Singapore B2B analytics company enter the Japanese enterprise market?"

| ステップ | 内容 |
|---------|------|
| **診断** | 処方型 + 予測型 — 参入モード + 既存企業の反応予測 |
| **選択** | PESTEL → Five Forces → ゲーム理論（参入抑止）→ VRIO → Blue Ocean |
| **適用** | 日本マクロ環境 → BI市場競争分析 → Stackelberg参入モデル → リソース自己評価 |
| **組合せ** | 対抗型：自社VRIO → 競合Five Forces → 相互作用モデル → ブルーオーシャン戦略 |

> [**完全分析 →**](examples/example-market-entry.md)

---

## 評価：ベースライン vs スキル使用

ブラインドA/Bテスト：3つのテストケースを、スキルなし（ベースライン）とスキルあり（skill-on）でそれぞれ回答。5次元×5点=各ケース最大25点。

| テストケース | ベースライン | Skill-On | 改善率 |
|-------------|:----------:|:--------:|:-----:|
| **SaaS価格戦略** — 一律$500/月のコンプライアンスSaaSの価格設計 | 14/25 | **25/25** | +79% |
| **競合対応** — DoorDashが30%安い価格でクラウドキッチン参入 | 15/25 | **25/25** | +67% |
| **フレームワーク比較** — Kotter vs ADKAR の使い分け | 14/25 | **24/25** | +71% |
| **合計** | **43/75** | **74/75** | **+72%** |

> 全評価出力：[`eval/`](eval/) ディレクトリ — 3 baseline + 3 skill-on + 採点結果

---

## リポジトリ構成

```
strategic-analysis/
├── SKILL.md                           # メインスキル（5ステップアドバイザー）
├── AGENTS.md                          # OpenAI Codex 版
├── references/
│   ├── 00-index.md                    # クイックリファレンス索引（バイリンガル）
│   ├── 01~14                          # 中国語版リファレンス（14カテゴリ）
│   └── en/                            # 英語版リファレンス（全14ファイル）
├── examples/                          # 完全分析例
├── .github/                           # Issue/PRテンプレート
├── CONTRIBUTING.md                    # 貢献ガイド
├── README.md / README.zh-TW.md / README.ja.md
└── LICENSE                            # MIT
```

---

## コントリビューション

コントリビューション歓迎！詳細は [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。各フレームワークに **What / When / How / Example / Common Mistakes** が必要です。

---

## ライセンス

MIT License — 詳細は [LICENSE](LICENSE) をご覧ください。

---

<p align="center">
  <b>半端に理解したフレームワークを使うのはやめよう。深さで分析しよう。</b><br>
  <sub>あなたの思考に役立ったなら、スターが他の人の発見を助けます。</sub>
</p>
