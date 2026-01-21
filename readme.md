
# SmallLM × GA（遺伝的アルゴリズム）で「人工無脳」を進化させる 🤖🧬

SmallLM（軽量LLM）と **GA（Genetic Algorithm / 遺伝的アルゴリズム）** を組み合わせて、  
「賢い」より **“それっぽい・愛嬌がある”** 人工無脳風チャットを **進化で作る** 実験プロジェクトです。

- ベースモデル候補: **TinyLlama / Phi-2**（Hugging Face）
- スタック: **Python + DEAP + Transformers**
- 方針: **人工無脳（ルール/パターン）を土台**に、GAで **応答の選び方やプロンプト**を進化させる

---

## ねらい 🎯

- 人工無脳（パターン応答）の **“ノリ”** を数値化し、GAで改善する
- SmallLMを「学習で賢くする」のではなく、  
  **応答生成の構造（プロンプト/重み付け/ルール選択）を進化**させる

---

## アイデア（進化させる対象）🧬

### 1) プロンプト進化
- システムプロンプトの言い回し
- 口調・キャラ・テンプレの組み合わせ
- 例: 「短く返す」「ボケる」「質問で返す」の割合 など

### 2) 人工無脳ルール進化
- パターン（正規表現やキーワード）と応答テンプレのセット
- ルール選択の重み
- テンプレ内の語彙・言い換え

### 3) スコアリング（評価関数）設計
- **それっぽさ / 一貫性 / 無難さ / 面白さ** を指標化
- 例: 
  - 返答が極端に長すぎない
  - 質問には質問で返しすぎない（会話が止まらない）
  - 禁止ワード回避
  - 「相手の発話を拾っている感」（キーワード再利用率） など

---

## 技術スタック 🧰

- **Python 3.10+**
- **DEAP**（GAライブラリ）
- **transformers**（TinyLlama / Phi-2 などを扱う）
- （任意）datasets / accelerate / bitsandbytes（軽量運用）

---

## リポジトリ構成（予定）📁

```

.
├─ src/
│  ├─ bot/
│  │  ├─ rules.py            # 人工無脳ルール（パターン→応答）
│  │  ├─ prompt.py           # プロンプト生成
│  │  └─ responder.py        # 返答生成（ルール + SmallLM）
│  ├─ ga/
│  │  ├─ genome.py           # 遺伝子表現（何を進化させるか）
│  │  ├─ fitness.py          # 評価関数
│  │  ├─ evolve.py           # 交叉・突然変異・選択
│  │  └─ operators.py        # GAオペレーター
│  └─ eval/
│     ├─ prompts.jsonl       # 評価用の会話プロンプト
│     └─ metrics.py          # メトリクス群
├─ scripts/
│  ├─ run_evolve.py          # 進化実行
│  └─ chat_demo.py           # デモ
├─ requirements.txt
└─ README.md

````

---

## セットアップ 🚀

### 1) インストール
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt
````

### 2) requirements.txt（例）

```txt
deap
transformers
torch
accelerate
datasets
```

---

## 使い方 🏃‍♂️

### 進化を回す

```bash
python scripts/run_evolve.py --model TinyLlama/TinyLlama-1.1B-Chat-v1.0 \
  --generations 50 --pop 64
```

### デモチャット

```bash
python scripts/chat_demo.py --best ./artifacts/best_genome.json
```

---

## 進化の流れ（ざっくり）🔁

1. 初期集団（プロンプト/ルール重み/テンプレ）をランダム生成
2. 会話プロンプト群で応答を生成
3. 評価関数でスコア化（fitness）
4. 上位を選択 → 交叉 → 突然変異
5. 世代を回して「ノリが良い人工無脳」に寄せていく

---

## モデルについて 🧠

* **TinyLlama**: 軽量で実験向き、動かしやすい
* **Phi-2**: 小さめでも性能が良く、プロンプト差分が出やすい

※モデルはHugging Faceから取得します。実行環境に合わせて選んでください。

---

## 注意事項 ⚠️

* 本プロジェクトは研究/実験目的です（成果保証なし）
* 評価関数がすべてです：
  **“面白さ”の数値化**が最大の難所で、最大の醍醐味です

---

## ロードマップ 🗺️

* [ ] まずは **プロンプト進化**から（実装が速い）
* [ ] 次に **ルール集合（人工無脳）** を遺伝子化
* [ ] 最後に **複合評価（安全性 + 面白さ + 会話継続）** を整備
* [ ] ベスト個体の「性格固定」と「突然変異での崩壊」を検証

---

## License

TBD

```
