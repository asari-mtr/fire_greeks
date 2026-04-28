# FIRE Greeks Terminal v2 — 仕様書

## 概要

FIRE（Financial Independence, Retire Early）の「成功確率」をオプション理論の Greeks に倣った感応度指標で可視化するシングルページアプリケーション。モンテカルロ法で生存確率 P を計算し、各パラメータへの偏微分（Greeks）をリアルタイムに数値微分で求める。

- ファイル構成: `fire_greeks_v2.html` 1ファイル完結（外部依存: Chart.js 4.4.1、Google Fonts）
- 言語: HTML5 / Vanilla JavaScript（ES2020+）
- 計算エンジン: Web Worker（インライン Blob URL で生成）

---

## アーキテクチャ

```
Main Thread                     Web Worker
─────────────────               ─────────────────────────────
UI ←→ scheduleUpdate()  ──→    successProb() / successProbGuardrails()
       workerCallLatest()       computeGreeks()
       Promise.any (CORS)       pathDistribution()
                                heatmap / zonemap / profile
```

### Worker 通信プロトコル

| message.type | 説明 | 戻り値 |
|---|---|---|
| `set_sims` | シミュ数変更・乱数再生成 | `{type:'sims_set', n}` |
| `compute` | Greeks フル計算 | `{type:'greeks', greeks}` |
| `zonemap` | 資産水準リストの P 一括計算 | `{type:'zonemap', results}` |
| `profile_delta` | W₀ を掃引した P プロファイル（25点） | `{type:'profile_delta', ws, pVals}` |
| `profile_vega` | σ を掃引した P プロファイル（20点） | `{type:'profile_vega', sigmas, pVals}` |
| `paths` | パーセンタイル別パス分布 | `{type:'paths', percentiles, result}` |
| `heatmap` | μ×σ グリッドの P 一括計算 | `{type:'heatmap', grid}` |

#### リクエスト競合制御
`workerCallLatest(msg, kind)` は kind（文字列）ごとに最新 requestId を追跡し、古い結果は破棄して「最後に操作したパラメータの結果だけを採用」する。デバウンス間隔は 80 ms。

---

## 確率モデル

### 基本 GBM（Geometric Brownian Motion）

離散年次シミュレーション:

```
年間支出（インフレ調整済み）:  spend_t = C · (1 + i)^t
リスク資産収益率:              r ~ N(μ, σ²)    ← 正規乱数 Z_COMMON を再利用
資産更新:
  1. 現金バケットから優先取崩し
  2. 不足分をリスク資産から取崩し
  3. W_t ≤ 0 かつ cash ≤ 0 → 破綻（dead）
  4. W_t = max(0, W_t · (1 + r))
```

フッターに明記: `dW = (μW − C·e^(it))dt + σW·dz`

### FX 調整モード

円建て資産が USD 建て指数に連動する場合の為替ボラティリティ合成:

```
σ_eff = √(σ² + σ_fx²)
```

σ と σ_fx は独立と仮定（相関ゼロ）。σ_eff を GBM の σ として使用。

### 共通乱数（CRN: Common Random Numbers）

Greeks の数値微分では同一の乱数行列 `Z_COMMON`（Float32Array, T × N_SIMS）を使い回す。これにより、パラメータ変化の差分計算時のモンテカルロ誤差をキャンセルし、偏微分の分散を大幅に削減する。

乱数生成: **Box-Muller 変換**
```javascript
r = √(−2 · ln(u₁))
Z[2k]   = r · cos(2π · u₂)
Z[2k+1] = r · sin(2π · u₂)
```

---

## パラメータ定義

| 変数 | UI 名称 | 範囲 | ステップ | デフォルト | 単位 |
|---|---|---|---|---|---|
| W₀ | 初期資産 | 0 〜 5億 | 100万 | **2.78億** | 円 |
| C | 月支出（手取り） | 0 〜 150万 | 1万 | **50万** | 円/月 |
| μ | 期待リターン | 2% 〜 15% | 0.5% | **10.0%** | 年率 |
| σ | ボラティリティ | 5% 〜 40% | 0.5% | **17.0%** | 年率 |
| i | インフレ率 | 0% 〜 6% | 0.25% | **2.0%** | 年率 |
| T | 運用期間 | 10 〜 60 年 | 1 年 | **50 年** | 年 |
| σ_fx | USDJPY ボラ | 4% 〜 20% | 0.5% | **10.0%** | 年率（FX ON 時のみ） |

### 税率処理

月支出スライダーは **手取り額** を入力とするが、内部の年間引出額 C_annual には 20.315% の税率を加味して逆算する:

```
C_annual = C_monthly × 12 / (1 − 0.20315)
```

0.20315 = 日本の株式譲渡所得税（所得税 15% + 住民税 5% + 復興特別所得税 0.315%）。

### 現金バケット（Cash Bucket）戦略

現金は名目リターン 0%（インフレで実質目減り）で保有する安全バケット。

- **% 比率モード**: スライダー 0〜100%、現金 = W₀ × (slider / 100)
- **円 固定モード**: スライダー 0〜1億円（ステップ 50万）
- 制約: `cash ≤ W₀`（リスク資産 = W₀ − cash ≥ 0）
- 取崩し優先順位: **現金バケットを先に使い切ってからリスク資産**

---

## プリセット

| 名称 | μ | σ | 想定市場 |
|---|---|---|---|
| 保守 | 6% | 12% | 国内債券・バランス型 |
| S&P500（デフォルト） | 10% | 17% | 米国株インデックス |
| 攻撃 | 12% | 25% | 小型株・新興国・グロース |

S&P500 の μ=10%, σ=17% は過去長期平均をベースにしたパラメータ（名目ドルベース）。

---

## シミュレーション精度オプション

| ラベル | N_SIMS | MAX_T バッファ |
|---|---|---|
| FAST | 2,000 | 65 年分 |
| NORMAL（デフォルト） | 10,000 | 65 年分 |
| PRECISE | 30,000 | 65 年分 |

`set_sims` メッセージ受信時に Z_COMMON を全面再生成。

---

## Guardrails モード

ウィリアム・バンゲン型の動的支出調整。**初期引出率（WR₀ = C / W₀）**を基準に毎年調整する:

```
上限ガード: WR > WR₀ × 1.2  →  支出 × 0.9  （−10% 削減）
下限ガード: WR < WR₀ × 0.8  →  支出 × 1.1  （+10% 増加）
インフレ調整: 上記後に × (1 + i)
```

- 判定はリスク資産 + 現金の **合計残高** に対して行う
- year 0 は調整なし、year 1 以降から適用

---

## 成功確率 P の定義

```
P = (T 年間生存したシミュレーション数) / N_SIMS
```

「生存」= T 年間一度も「リスク資産 ≤ 0 かつ現金 ≤ 0」にならない。

### ゾーン分類

| ゾーン | 条件 | UI 色 |
|---|---|---|
| SAFE ZONE | P ≥ 95% | 緑（#00ff9d） |
| CAUTION ZONE | 85% ≤ P < 95% | 琥珀（#ffb648） |
| DANGER ZONE | P < 85% | 赤（#ff3860） |

---

## FIRE Greeks — 定義と計算

すべて**中心差分**による数値偏微分（CRN により誤差が打ち消される）。

### 1次 Greeks（一階偏微分）

| Greek | 数式 | 有限差分ステップ | UI 表示スケール | 意味 |
|---|---|---|---|---|
| **Δ Delta** | ∂P/∂W₀ | dW = 1,000万円 | × 100万円 → %pt | 資産 +100万 あたりの成功率変化 |
| **ν Vega** | ∂P/∂σ | dσ = 1% | × 1% → %pt | ボラ +1% あたりの変化 |
| **ρ Rho** | ∂P/∂μ | dμ = 0.5% | × 1% → %pt | 期待リターン +1% あたりの変化 |
| **Θ Theta** | ∂P/∂T | dT = 1 年 | × 1 年 → %pt | 期間 +1 年あたりの変化 |
| **κ Kappa** | ∂P/∂C | dC = 10万円（年額） | × 100万/年 → %pt | 引出額 +100万/年 あたりの変化 |
| **ι Iota** | ∂P/∂i | di = 0.5% | × 1% → %pt | インフレ +1% あたりの変化 |

差分計算式（Delta の例）:
```
Δ = [P(W₀ + dW) − P(W₀ − dW)] / (2 · dW)
```

### 2次 Greeks（二階偏微分・交差偏微分）

| Greek | 数式 | 差分ステップ | 意味 |
|---|---|---|---|
| **Γ Gamma** | ∂²P/∂W₀² | dW = 1,000万円 | Δ の資産感応度（凹凸性） |
| **Ψ Vomma** | ∂²P/∂σ² | dσ = 1% | Vega のボラ感応度 |
| **χ Charm** | ∂²P/∂W₀∂T | dW × dT | Δ の時間感応度 |
| **∀ Vanna** | ∂²P/∂W₀∂σ | dW × dσ | Δ のボラ感応度 |

差分計算式（Gamma の例）:
```
Γ = [P(W₀+dW) − 2P(W₀) + P(W₀−dW)] / dW²
```

交差偏微分（Charm の例）:
```
χ = [P(W₀+dW,T+dT) − P(W₀+dW,T−dT) − P(W₀−dW,T+dT) + P(W₀−dW,T−dT)] / (4·dW·dT)
```

### Greeks 計算で行う MC シミュレーション回数

1 回の `compute` リクエストで、以下の P を評価:

| 評価点 | 用途 |
|---|---|
| P_base | 基準 |
| P(W+), P(W−) | Delta, Gamma |
| P(σ+), P(σ−) | Vega, Vomma |
| P(μ+), P(μ−) | Rho |
| P(T+), P(T−) | Theta |
| P(C+), P(C−) | Kappa |
| P(i+), P(i−) | Iota |
| P(W+,T+), P(W+,T−), P(W−,T+), P(W−,T−) | Charm |
| P(W+,σ+), P(W+,σ−), P(W−,σ+), P(W−,σ−) | Vanna |
| P(W+1000万), P(σ+3%), P(C+6万gross相当) | Practical Examples（直接計算） |

合計: **24 fn() 呼び出し**（通常時）× N_SIMS シミュレーション（CRN で同一乱数を使用）。  
注: P(W+1000万) は P(W+) と同一評価点の重複呼び出し（dW=1e7 で一致）。T が境界値（T+1 > MAX_T または T−1 < 1）の場合は対応する T 関係の評価点が p_base に代替される。

---

## ゾーンマップ

固定資産水準 8 点に対して P を計算し、現在の W₀ に最も近い行をハイライト:

| 水準 | 1億 | 1.5億 | 2億 | 2.5億 | 3億 | 4億 | 5億 | 7億 |
|---|---|---|---|---|---|---|---|---|

進捗バーは赤→琥珀→緑のグラデーション（`background: linear-gradient(90deg, red 0%, amber 50%, green 95%)`）。

---

## μ×σ ヒートマップ

固定グリッドで P を計算:

- μ 軸: {6, 7, 8, 9, 10, 11}%
- σ 軸: {10, 15, 17, 20, 25, 30}%

現在のパラメータに最も近いセルを緑枠でハイライト（許容誤差: μ ±0.005, σ ±0.01）。

セル配色:
| P | 背景 |
|---|---|
| ≥ 95% | 緑（透明度: 0.15 + P×0.4） |
| 85–95% | 琥珀（透明度: 0.15 + P×0.3） |
| 50–85% | 赤（透明度: 0.15 + (1−P)×0.3） |
| < 50% | 濃い赤（透明度: 0.5 + (1−P)×0.4） |

---

## Practical Examples（実践例）

| 表示 | 計算式 |
|---|---|
| 資産 +1000万 で？ | P(W₀+1e7) − P(W₀) 直接 MC |
| ボラ +3% で？ | P(σ+0.03) − P(σ) 直接 MC |
| 月支出 +5万（手取り）で？ | P(C + **60,000**×12/(1−0.20315)) − P(C) 直接 MC |
| ボラ+3% を Δ で補う必要資産 | −Vega × 0.03 / Delta |
| 月+5万 を Δ で補う必要資産 | −Kappa × **60,000**×12/(1−0.20315) / Delta |

> ⚠ **実装上の注意**: UI ラベルは「+5万」だが、コード（`fire_greeks_v2.html:901`, `:1485`）は 60,000 円（6万）ベースで計算している（表示ラベルと実装値の不一致）。

「補う必要資産」（Practical Examples）は線形近似（Delta ヘッジ）。Delta ≈ 0 の場合は `N/A` 表示。

---

## チャート（3 種）

### 1. Δ-Profile

- X 軸: W₀ を 0.5億〜7億 で 25 点掃引
- 左 Y 軸: P(success) %（緑、fill）
- 右 Y 軸: Δ = ΔP / 100万（シアン、破線）
- 現在地: マゼンタ × マーカー
- Delta の単位: `(P[i] − P[i−1]) / (W[i] − W[i−1]) × 1e6`（隣接差分）

### 2. Vega-Profile

- X 軸: σ を 5%〜35% で 20 点掃引
- Y 軸: P(success) %（赤、fill）
- 現在地: マゼンタ × マーカー

### 3. Path Distribution

- 最大 2,000 パスを対数スケール Y 軸で表示
- パーセンタイル: {5, 25, 50, 75, 95}%ile
- 表示値: リスク資産 + 現金の合計（億円）
- Y 軸: 対数スケール

---

## Polymarket 統合

### API

`https://gamma-api.polymarket.com`（認証不要・公開）

| エンドポイント | 用途 |
|---|---|
| `/public-search?q=...&limit_per_type=15&events_status=active` | キーワード検索 |
| `/events?active=true&closed=false&limit=15&order=volume24hr&ascending=false` | 出来高上位（空クエリ時） |

### CORS フォールバック

4 プロキシを並列発火（`Promise.any`）し最初に成功したものを採用:

| 優先度 | 名称 | URL パターン |
|---|---|---|
| 0 | Direct | そのまま |
| 1 | corsproxy.io | `https://corsproxy.io/?{url}` |
| 2 | allorigins | `https://api.allorigins.win/raw?url={url}` |
| 3 | codetabs | `https://api.codetabs.com/v1/proxy?quest={url}` |

手動選択時（セレクトボックス）は並列発火せず単一プロキシのみ使用。

### Impact 計算（Greeks との連動）

Polymarket の市場確率を「マクロシナリオのシグナル」として解釈し、FIRE の Greeks を通じて成功確率への影響を線形近似する:

```
expectedSigmaShift = surprise × σ_shock × magnitude
expectedMuShift    = surprise × μ_shock × magnitude

dP = Vega × expectedSigmaShift + Rho × expectedMuShift

hedgeYen = −dP / Delta   （Δ ≠ 0 の場合）
```

#### Surprise 5 段階

| レベル | ラベル | surprise 値 | 意味 |
|---|---|---|---|
| −2 | Way under | −0.20 | 市場が大きく過大評価と判断 |
| −1 | Under | −0.08 | やや過大評価 |
|  0 | Fair | 0.00 | 市場を信じる（impact = 0） |
| +1 | Over | +0.08 | やや過小評価 |
| +2 | Way over | +0.20 | 市場が大きく過小評価と判断 |

`impliedEstimate = clamp(marketProb + surprise, 0.01, 0.99)`

#### シナリオ方向 × ショック強度

| 方向 | σ_shock | μ_shock |
|---|---|---|
| bearish（悪材料） | +10% | −3% |
| bullish（好材料） | −5% | +2% |
| neutral（無関係） | 0% | 0% |

| 強度 | magnitude |
|---|---|
| Mild | 0.5 |
| Std（デフォルト） | 1.0 |
| Severe | 2.0 |

⚠ 線形近似の限界: surprise が大きい場合は Vomma（二次項）の効果が無視できない。`"Fair"` 選択時は impact = 0（市場効率性の仮定）。

---

## UI コンポーネント

| コンポーネント | 説明 |
|---|---|
| ヘッダ | ステータスドット（LIVE/COMPUTING）・シミュ数・Worker 状態表示 |
| 左パネル | パラメータスライダー・プリセット・モードトグル・精度選択 |
| 中央パネル | 成功確率大表示・Greeks カード 10 枚・チャート 3 種 |
| 右パネル | ゾーンマップ・実践例・ヒートマップ・Polymarket |
| フッタ | エンジン情報・数式ラベル |

レスポンシブ: `grid-template-columns: 290px 1fr 360px` → 1300px 以下で 1 カラム。

### ステータス表示

- `LIVE`（緑点滅）: 待機中
- `COMPUTING...`（琥珀点滅）: Worker 計算中
- 計算完了後: `READY | Greeks: {X}ms / Sub: {Y}ms`

### Worker フォールバック

起動後 3 秒以内に Worker `ready` シグナルを受信しない場合は `workerReady = true` を強制設定し計算を開始（WORKER: FORCED・琥珀色表示）。

---

## 制約・制限事項

| 項目 | 制約 |
|---|---|
| MAX_T | 65 年（乱数バッファ上限）。T > MAX_T の偏微分では p_base を代用 |
| 現金上限 | `cashAmount = min(cashSlider, W₀)` |
| T の偏微分 | `T + dT > MAX_T` の場合は `P_base` を代用 |
| Path Distribution | `min(N_SIMS, 2000)` パスのみサンプリング |
| 支出スライダー | 内部の年間支出は `C_monthly × 12 / (1 − 0.20315)` に変換（税込み逆算） |
| 確率の境界 | `impliedEstimate = clamp(marketProb + surprise, 0.01, 0.99)` |
| Delta ≈ 0 時（Practical Examples） | 「ボラ+3%を補う必要資産」「月+5万を補う必要資産」を `N/A` 表示（`g.delta > 1e-12` でガード） |
| Delta ≈ 0 時（Polymarket hedge） | `hedgeYen` は 0 のまま → `+0万` / `+0.00億` 表示（N/A にはならない） |
| W₀ 変動時（% モード） | 現金額 = W₀ × ratio が連動して変化 |
| W₀ 変動時（円固定モード） | `cash > W₀` になる場合は cash をクランプ |

---

## 数値精度の特性

- **CRN の効果**: 同一乱数で差分を取るため、偏微分の標準誤差は通常の比較（独立乱数）に比べて大幅に小さい。ただし、パラメータ変化が小さいほど相関が効いて分散削減が大きくなる一方で差分の絶対値も小さくなるため、ステップ幅の選択は精度に影響する。
- **N_SIMS=10,000 時の目安誤差**: 成功率 90% 付近で 95% CI ≈ ±0.6%pt 程度（二項分布より `σ = √(P(1−P)/N)`）。
- **Gamma / Vomma**: 二次差分は一次差分の差であるため、数値誤差が増幅されやすい。N_SIMS が少ない（2,000）場合は参考値として扱うことを推奨。
