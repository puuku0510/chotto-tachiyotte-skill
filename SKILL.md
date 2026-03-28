---
name: ちょっと立ち寄ってほしいの 動画編集スキルズ
description: フリートーク実写動画の自動編集スキル（パターン9）。SileroVAD無音カット＋咳払い除去＋BudouX改行（16文字/行・厳密2行制限）＋Remotionテロップ合成＋MOGRT出力。「動画編集」「テロップ入れて」「パターン9」「ちょっと立ち寄って」等のキーワードで使用。
---

# ちょっと立ち寄ってほしいの 動画編集スキルズ

Remotion + ffmpeg によるフリートーク実写動画の自動編集スキル（パターン9）。

## 🔴🔴🔴 絶対ルール

1. **Remotion必須**: 動画の最終合成は必ずRemotionで行う。ffmpegのみでの完結は禁止。
   - ffmpegは前処理（ジャンプカット、音声抽出等）にのみ使用。
   - テロップ・効果音・トランジション・BGMはRemotionのReactコンポーネントで合成する。
2. **テロップは絶対に2行以内**: 3行以上は禁止。バリデーションで自動検出 → 分割する。
3. **テロップの文字は大きめ**: 通常100px、強調時130〜150px。
4. **テロップの改行位置に注意**: 単語の途中で改行しない。助詞・接続詞の位置で自然に区切る。
5. **効果音は必ず入れる**: テロップ出現時にポンッ音、シーン転換時にスワイプ音。
6. **ジャンプカットは超アグレッシブ（固定）**: 毎回聞かない。常に最大カット。
7. **Whisper文字起こし後は必ず誤字脱字チェック**: AIが全文確認して修正する。
8. **テロップ提出は「1行目 / 2行目」形式**: けいちゃんに必ず確認を取る。

## トリガー

「動画編集して」「テロップ入れて」「パターン9」「ちょっと立ち寄って」「フリートーク編集」等。

## 技術スタック

| 技術 | 用途 |
|------|------|
| **Remotion** | React + TypeScriptで動画をコードで定義・レンダリング |
| **ffmpeg** | 無音検出・ジャンプカット・音声処理 |
| **Whisper** | 音声→テキスト自動文字起こし |
| **SileroVAD** | ニューラルネットベースの音声活動検出 |
| **BudouX** | Google製ML文節区切り。改行位置を自然な文節に最適化 |

## 作業ディレクトリ

```
C:\KEI IWASAKI\video-edit\
```

---

# パターン⑨: フリートーク実写編集 + MOGRT出力

## 概要

フリートーク（台本なし or ゆるい台本）の実写動画を自動編集する。
Remotionでテロップ付きMP4を出力 + AE ExtendScriptでMOGRTテンプレート生成（Premiere Proで再編集可能）。

**パターン⑧からの主な変更点:**
- 🆕 咳払い自動除去（SileroVAD + スペクトル分析）
- 🆕 1行最大16文字（←18文字から変更）
- 🆕 厳密2行制限バリデーション
- 🆕 テロップ提出フォーマット改善（1行目/2行目を明示）
- 🆕 効果音レベルをdB指定に統一
- 🆕 縁取りを外側（Outside）サイズ7に変更
- 🆕 改行ルール強化（接続詞・数字+単位・固有名詞）

## 入力

| 入力 | 詳細 |
|------|------|
| フリートーク動画 | .mp4 / .mov（カメラ撮影） |
| （オプション）台本 | .txt / .md — あれば噛みカットに使用 |

## 出力

| 出力 | 詳細 |
|------|------|
| テロップ付きMP4 | Remotionでレンダリング（1920×1080, 30fps） |
| MOGRTテンプレート | AE ExtendScript生成 → Premiere Proでテロップ再編集用 |

**メンバーへの納品物:** `output.mp4` + `.mogrt` テンプレート

---

## 制作フロー（9ステップ）

### STEP 1: SileroVAD無音カット

```
python scripts/silero_vad_cut.py <input.mp4> <step1_vad.mp4> --json segments.json
```

- SileroVAD（ONNX版）で音声区間検出
- 無音部分を自動カット

### STEP 2: 咳払い自動除去

```
python scripts/cough_filter.py <step1_vad.mp4> <step2_filtered.mp4> --threshold 0.7
```

**方式: SileroVAD + スペクトル分析（ハイブリッド）**

1. SileroVADで検出された**短い音声バースト**（0.3秒未満）を候補として抽出
2. 各候補のスペクトル特徴を分析:
   - 急峻な振幅の立ち上がり（onset strength）
   - 高周波帯のエネルギー比率（咳は2kHz以上に特徴的なピーク）
   - スペクトル重心の急変
3. 閾値を超えた区間をセグメントから除外
4. ffmpegで音声区間のみを再結合

**パラメータ:**

| パラメータ | デフォルト | 説明 |
|-----------|-----------|------|
| `--threshold` | 0.7 | 咳判定の閾値（0.0〜1.0）高いほど厳しい |
| `--max-duration` | 0.3 | 咳候補の最大秒数 |
| `--min-energy-ratio` | 2.0 | 高周波エネルギー比率の最小倍率 |

### STEP 3: 台本照合 → 噛み/言い間違いカット（台本ありの場合）

```
python scripts/script_match_cut.py <step2_filtered.mp4> <script.txt> <step3_stumble.mp4> --srt subtitles.srt --json match_segments.json
```

- Whisperで文字起こし → 台本テキストと照合（SequenceMatcher）
- 台本にない発話（噛み・言い間違い）を自動検出してカット
- 「言い直し」パターン認識: 間違い→間→正しい発話 → 間違い部分のみカット

### STEP 4: Whisper文字起こし（台本なしの場合）

```
python scripts/transcribe.py <step2_filtered.mp4> --output subtitles.srt
```

- 音声から自動文字起こし → SRT生成

### STEP 5: 🔴 誤字脱字チェック + テロップ改行プレビュー

1. Whisper出力を**AIが全文確認**して修正
   - 固有名詞・数字・専門用語を重点チェック
   - つなぎ言葉（えー、あの、まあ）の除去
2. BudouX改行 + 句点分割を適用
3. **🔴 3行以上バリデーション**: 16文字×2行に収まらないテロップを自動検出
   - 収まらない場合 → SRTエントリを分割（時間を文字数比で按分）
4. **テロップ一覧を以下の形式でけいちゃんに提出**
5. けいちゃんの修正指示を反映してからSTEP 7へ進む

#### テロップ提出フォーマット

```
#001 [00:00:01 → 00:00:03]
  1行目: 投資で大事なのは
  2行目: 握力です

#002 [00:00:03 → 00:00:05]
  1行目: だから売らないでください
  2行目: （なし）

#003 [00:00:05 → 00:00:08]
  1行目: これは本当に
  2行目: 重要なポイントです
```

> 🔴 1行のみの場合は2行目を「（なし）」と明示する。
> 🔴 3行になるテロップがあった場合は⚠️マークを付けて自動分割案を提示する。

### STEP 6: BudouX改行最適化 + 句点分割

```
python scripts/budoux_srt.py subtitles.srt subtitles_budoux.srt 16
```

- 1つのテロップ内に「。」がある場合、**句点の位置でテロップを分割**して別エントリにする
- 分割時は元の表示時間を文字数比率で按分
- 分割後の各テロップに対してBudouX文節改行を適用
- **1行最大16文字**
- **厳密2行制限**: 結合後に16文字を超える行がある場合、元テロップをさらに分割
- 改行ルール（詳細は後述）に従う

### STEP 7: 音量正規化（+ オプション倍速）

```
python scripts/audio_normalize.py <step3.mp4> <step7_normalized.mp4> --target-db -9
```

- ラウドネスノーマライズ: -6dB〜-12dB（デフォルト: -9dB）
- オプション: ピッチ保持の倍速（`--speed 1.2`）

### STEP 8: Remotionテロップ合成 → MP4

```
npx remotion render src/index.ts Pattern9Freetalk out/pattern9_output.mp4
```

- テロップコンポーネントで合成（スペック後述）
- 画像挿入がある場合は `PinP` コンポーネントで配置

### STEP 9: MOGRT テンプレート生成（初回のみ）

```
After Effectsで scripts/ae/create_mogrt_template.jsx を実行
```

- AEで自動的にコンポジション・テキストレイヤー・シェイプレイヤーを生成
- 手動でレイヤースタイル（境界線・シャドウ）を適用
- Essential Graphicsパネルに登録 → MOGRTエクスポート
- **1回作れば以降はPremiereにドラッグするだけ**

---

## テロップスペック（確定・変更不可）

### 文字（Characterパネル）

| 項目 | AE設定場所 | 値 | Remotion値 |
|------|-----------|-----|------------|
| フォント | Character > Font Family | Noto Sans JP | `fontFamily: "Noto Sans JP"` |
| 通常サイズ | Character > Font Size | **100px** | `fontSize: 100` |
| 強調サイズ | Character > Font Size | **130〜150px** | `emphasisSize: 130` |
| フォントスタイル | Character > Font Style | **Black** | `fontWeight: 900` |
| トラッキング | Character > Tracking | 0〜+20 | `letterSpacing: 2px` |
| 行送り | Character > Leading | **100px**（またはAuto） | `lineHeight: 1.0` |
| 塗りの色 | Character > Fill Color | 白 (#FFFFFF) | `color: "#FFFFFF"` |

### 縁取り（レイヤースタイル > 境界線）

テキストレイヤー → レイヤースタイル（Layer Styles） → 境界線（Stroke）

| 項目 | AE設定場所 | 値 | Remotion再現 |
|------|-----------|-----|-------------|
| サイズ | Stroke > Size | **7** | textShadow 8方向7px |
| 色 | Stroke > Color | 黒 (#000000) | rgba(0,0,0,1) |
| 位置 | Stroke > Position | **外側（Outside）** | + WebkitTextStroke 2px |
| 描画モード | Stroke > Blend Mode | 通常（Normal） | — |
| 不透明度 | Stroke > Opacity | 100% | — |

> PPストローク幅14（中央配置）→ AEでは外側（Outside）サイズ7で同等の見た目

#### Remotion縁取りCSS（確定）

```typescript
textShadow: [
  "7px 0px 0px rgba(0,0,0,1)",
  "-7px 0px 0px rgba(0,0,0,1)",
  "0px 7px 0px rgba(0,0,0,1)",
  "0px -7px 0px rgba(0,0,0,1)",
  "5px 5px 0px rgba(0,0,0,1)",
  "-5px -5px 0px rgba(0,0,0,1)",
  "5px -5px 0px rgba(0,0,0,1)",
  "-5px 5px 0px rgba(0,0,0,1)",
].join(", "),
WebkitTextStroke: "2px rgba(0,0,0,1)",
```

### シャドウ（レイヤースタイル > ドロップシャドウ）

テキストレイヤー → レイヤースタイル（Layer Styles） → ドロップシャドウ（Drop Shadow）

| 項目 | AE設定場所 | 値 |
|------|-----------|-----|
| 色 | Drop Shadow > Color | 黒 (#000000) |
| 不透明度 | Drop Shadow > Opacity | **80%** |
| 角度 | Drop Shadow > Angle | **90°**（真下方向） |
| 距離 | Drop Shadow > Distance | **2px** |
| サイズ（ぼかし） | Drop Shadow > Size | **10px** |
| グローバルライトを使用 | Drop Shadow > Use Global Light | **OFF** |

### 座布団（背景帯）

**なし（OFF）**

### 強調時の左バー（シェイプレイヤー）

| 項目 | AE設定場所 | 値 |
|------|-----------|-----|
| 形状 | Rectangle Tool | 長方形（Rectangle） |
| 幅 | Rectangle > Size[0] | **10px** |
| 高さ | Rectangle > Size[1] | テキスト高さに合わせる |
| 色 | Fill > Color | 話者カラー |
| 位置 | Transform > Position | テキスト左端に配置 |
| 表示 | Opacity / Enable | 強調時のみON |

### アニメーション

| 項目 | 値 |
|------|-----|
| テロップ出現 | **なし**（カットイン/カットアウト） |

### 話者カラー

| 話者 | カラーコード |
|------|------------|
| 話者A（メイン） | **#FFFFFF**（白色） |
| 話者B（ゲスト） | **#FFE03D**（黄色） |
| 話者C（3人目） | **#FF6B6B**（サーモン） |

---

## 効果音

| 種類 | ファイル | 音量 |
|------|---------|------|
| テロップ出現 | `pop.mp3` | **-9dB** |
| 場面転換 | `swipe.mp3` | **-12dB** |
| 強調 | `impact.mp3` | 適宜 |
| BGM | ループ素材 | **-22dB** |

---

## 改行ルール（確定・変更不可）

- **1行最大16文字**（BudouXで自動最適化）
- **テロップ内に「。」がある場合、句点の位置でテロップを分割する**
- 単語の途中で改行しない
- 助詞（は・が・を）の後で区切る
- **接続詞（でも・しかし・だから・つまり）の前で区切る**
- **数字＋単位（100万、3年など）はセットで収める**
- **固有名詞を分断しない**
- 句点の位置で行を変える

### 🔴 厳密2行制限

テロップは**絶対に3行以上にしない**。以下のバリデーションを実施：

1. **BudouX処理後チェック**: 各テロップが16文字×2行に収まるか検証
2. **収まらない場合**: SRTエントリを2つに分割（時間を文字数比で按分）
3. **Remotion側でもハードリミット**: CSS `max-height` で2行分のみ表示（フォールバック）
4. **提出時バリデーション**: 3行以上のエントリは⚠️マークで自動警告

---

## テロップ量

- セリフの80%以上をテロップ化（省略しすぎない）

---

## 🔴🔴🔴 画像レイアウト・品質ルール

> **画像挿入（PinP）時に必ず守るルール。**

### 1. アスペクト比保持（歪み禁止）

```typescript
// Remotion — 必ず object-fit: contain を使用
style={{ objectFit: "contain" }}

// ❌ 禁止: object-fit: fill / cover（歪みの原因）
// ❌ 禁止: width と height を別々に指定して比率を崩す
```

- 画像の元のアスペクト比を**絶対に崩さない**
- リサイズは必ず縦横同一比率で行う
- ffmpegでのリサイズ: `scale=w:h:force_original_aspect_ratio=decrease`

### 2. テロップ・顔との重なり禁止

```
┌──────────────────────────────┐
│                              │
│    ┌────────────┐            │  ← 画像配置OK領域
│    │  画像(PinP) │            │    （上部60%）
│    └────────────┘            │
│                              │
│ ┌─── 顔領域 ───┐            │  ← 人物の顔を避ける
│ │              │            │
│━━━━━━━━━━━━━━━━━━━━━━━━━━│  ← テロップ領域
│   テロップ（下部20%）        │    ここには画像を置かない
└──────────────────────────────┘
```

- 画像を**テロップ領域（下部20%）に重ねない**
- 人物の顔が映っている場合は**顔に重ねない**
- 画像の推奨配置: 画面右上 or 左上（上部60%の範囲内）

### 3. 画像サイズの上限

- PinP表示: 最大 **画面の40%**（幅768px相当）
- 全画面表示: **1920×1080にcontainで収める**

---

## ジャンプカット設定（固定・変更不可）

```typescript
// Remotion getSilentParts() の設定
const silenceConfig = {
  noiseThresholdInDecibels: -30,   // 超アグレッシブ（通常は-40〜-50）
  minDurationInSeconds: 0.1,       // 0.1秒以上の無音を全カット
};
```

---

## Remotionプロジェクト構成

```
video-edit/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts              ← registerRoot（エントリポイント）
│   ├── Root.tsx               ← Composition定義
│   ├── compositions/
│   │   └── Pattern9Freetalk.tsx ← メイン編集コンポーネント
│   └── components/
│       ├── Telop.tsx           ← テロップ（縁取り+シャドウ）
│       ├── Transition.tsx      ← トランジション
│       └── PinP.tsx            ← ピクチャー・イン・ピクチャー
├── public/
│   ├── footage/                ← 入力動画
│   ├── bgm/                    ← BGMファイル
│   ├── se/                     ← 効果音ファイル
│   └── inserts/                ← 挿入画像・スクショ
├── out/                        ← 出力動画
└── scripts/
    ├── silero_vad_cut.py       ← SileroVAD無音カット
    ├── cough_filter.py         ← 咳払い自動除去（SileroVAD+スペクトル）
    ├── script_match_cut.py     ← 台本照合・噛みカット
    ├── transcribe.py           ← Whisper文字起こし
    ├── budoux_srt.py           ← BudouX改行最適化 + 句点分割（16文字）
    ├── audio_normalize.py      ← 音量正規化
    └── ae/
        └── create_mogrt_template.jsx ← AE MOGRT自動生成スクリプト
```

---

## パターン⑧からの変更履歴

| 項目 | パターン⑧ | パターン⑨ |
|------|-----------|-----------|
| 咳払い除去 | YAMNet（未実装） | SileroVAD + スペクトル分析 |
| 1行最大文字数 | 18文字 | **16文字** |
| 縁取り | サイズ14 中央 | **サイズ7 外側（Outside）** |
| 効果音レベル | volume比率 | **dB指定**（pop -9dB, swipe -12dB, BGM -22dB） |
| 2行制限 | ロジックあり（不完全） | **厳密バリデーション + ハードリミット** |
| テロップ提出 | 簡易形式 | **1行目/2行目を明示** |
| 改行ルール | 基本3項目 | **7項目（接続詞・数字単位・固有名詞追加）** |
