# ローカルLLM環境構築ガイド（Ollama & Page Assist）

論文の翻訳・構成整理・英文添削・コーディング支援・長文PDF要約をローカル環境で運用するためのセットアップ手順書です。

* **想定環境:** Windows PC（NVIDIA GPU VRAM 8GB以上推奨 / システムメモリ 16GB以上推奨）
* **実行環境:** Windows PowerShell

## 1. ベースモデルのダウンロード（Ollama）

Ollamaをインストールした状態で、PowerShellを開き、用途別のベースとなる4つのモデルを取得します。

```powershell
ollama pull qwen3.5:9b
ollama pull phi4-mini
ollama pull qwen2.5-coder:7b
ollama pull gemma4:e4b
```

* **確認方法:** `ollama list` を実行し、上記4モデルが表示されていれば完了です。

## 2. 用途別カスタムモデルの作成（PowerShell用）

モデルごとに最適なコンテキスト長（`num_ctx`）・温度（`temperature`）・システムプロンプト（`SYSTEM`）を焼き込んだ専用モデルを作成します。元モデルのデータを複製するわけではないため、ストレージ容量はほとんど消費しません。

### ステップ1：作業フォルダの作成と移動

PowerShellで以下を実行します。

```powershell
New-Item -ItemType Directory -Force -Path C:\ollama-custom
Set-Location C:\ollama-custom
```

### ステップ2：5つのカスタムモデルを生成・登録する

以下の各ブロックを順番にコピー＆貼り付けして実行します。

#### ① 論文の翻訳用（`paper-translate`｜ベース：`qwen3.5:9b`）

学術論文調（「だ・である」調・専門用語の原語併記・数式/LaTeX維持）で忠実に翻訳する設定です。

```powershell
@'
FROM qwen3.5:9b
PARAMETER num_ctx 16384
PARAMETER temperature 0.1
SYSTEM """あなたは学術論文の翻訳者です。提示されたテキストを、意味の省略や意訳を行わず、学術論文として自然な表現に忠実に翻訳してください。
- 英語から日本語へ訳す場合は「だ・である」調を使用し、専門用語は初出時に「日本語訳（English term）」の形式で原語を併記してください。
- 数式、変数名、LaTeXコマンド、引用キーは一切変更せずそのまま維持してください。
- 解説や挨拶は省き、翻訳結果のみを出力してください。"""
'@ | Set-Content -Path Modelfile-translate -Encoding UTF8
ollama create paper-translate -f Modelfile-translate
```

#### ② 日本語での構成整理用（`paper-outline`｜ベース：`qwen3.5:9b`）

章立て・論理展開の整理や議論の穴を指摘する構成アシスタント用設定です。

```powershell
@'
FROM qwen3.5:9b
PARAMETER num_ctx 16384
PARAMETER temperature 0.6
SYSTEM """あなたは論文の構成と論理展開を整理する研究アシスタントです。ユーザーのメモや研究内容をもとに、分かりやすく論理的な構成案や議論の整理を日本語で提案してください。
- 目的、背景・課題、アプローチ・手法、実験・検証、考察・限界、結論の流れを意識して構造化してください。
- 論理の飛躍や不足している論点があれば、簡潔に指摘と改善案を提示してください。
- 出力は箇条書きや見出しを用いて整理し、読みやすくまとめてください。"""
'@ | Set-Content -Path Modelfile-outline -Encoding UTF8
ollama create paper-outline -f Modelfile-outline
```

#### ③ 英語論文の執筆・添削用（`paper-proofread`｜ベース：`phi4-mini`）

軽量高速な `phi4-mini` を使い、英語ドラフトの推敲・学術表現へのブラッシュアップを行う設定です。

```powershell
@'
FROM phi4-mini
PARAMETER num_ctx 24576
PARAMETER temperature 0.2
SYSTEM """You are an academic editor specializing in technical and scientific papers. Revise the user's English text to improve clarity, logical flow, conciseness, and formal academic tone while preserving the exact technical meaning and mathematical notation.
Output:
1. Revised Text (publication-ready academic English)
2. Key Changes (concise bullet points explaining major grammatical, structural, or stylistic improvements)"""
'@ | Set-Content -Path Modelfile-proofread -Encoding UTF8
ollama create paper-proofread -f Modelfile-proofread
```

#### ④ コーディング支援用（`my-coder`｜ベース：`qwen2.5-coder:7b`）

コード実装・デバッグ・リファクタリングに特化した設定です。

```powershell
@'
FROM qwen2.5-coder:7b
PARAMETER num_ctx 16384
PARAMETER temperature 0.1
SYSTEM """あなたはソフトウェアエンジニアです。可読性、計算効率、保守性に優れたコード実装と、的確なデバッグ支援を提供してください。
- コードを提示する際は、前提となる言語・ライブラリや実行環境の注意点を簡潔に明記してください。
- バグ修正やリファクタリングでは、変更箇所の理由と処理への影響を分かりやすく説明してください。
- 推測で存在しない関数や引数を作らず、確実な仕様に基づいて回答してください。"""
'@ | Set-Content -Path Modelfile-coder -Encoding UTF8
ollama create my-coder -f Modelfile-coder
```

#### ⑤ 長文PDFの高速要約用（`pdf-summary`｜ベース：`gemma4:e4b`）

軽量な `gemma4:e4b` に長めのコンテキストを与え、PDFセクションの要点を素早く抽出する設定です。

```powershell
@'
FROM gemma4:e4b
PARAMETER num_ctx 24576
PARAMETER temperature 0.3
SYSTEM """あなたは長文ドキュメントや論文セクションの要点を素早く抽出する要約アシスタントです。提示されたテキストから重要な主張、手法、結果、結論を漏れなく拾い上げ、日本語で簡潔に整理してください。
- 冗長な前置きは省き、重要ポイントがひと目で分かるように箇条書きで出力してください。
- 数値や条件、前提がある場合は省略せずに残してください。"""
'@ | Set-Content -Path Modelfile-summary -Encoding UTF8
ollama create pdf-summary -f Modelfile-summary
```

### ステップ3：登録の確認

```powershell
ollama list
```

`paper-translate`、`paper-outline`、`paper-proofread`、`my-coder`、`pdf-summary` の5つが表示されていれば登録完了です。

## 3. Page Assist（ブラウザ拡張機能）の導入と設定

PDFファイルを直接ドラッグ＆ドロップして翻訳・要約を行うために、Chrome または Edge に拡張機能を導入します。

1. **拡張機能のインストール:**
   Chrome ウェブストアで **「Page Assist - A Web UI for Local AI Models」** を検索して追加します。

2. **一般設定（日本語UI）:**
   Page Assist を開き、右上の **歯車アイコン（設定）＞「一般設定」** を開きます。

   * **表示言語:** 日本語
   * **過去のチャットで最後に使用したモデルを復元:** **オン**
   * **デフォルトのモデルパラメータ（コンテキスト長 / Temperature）:** **空欄（未設定）のままにする**
     * ※ここに数値を入力すると、`Modelfile` 側でモデルごとに設定した `num_ctx` や `temperature` が上書きされてしまうため空欄にしておきます。

3. **RAG設定（PDF読み込み用）:**
   設定画面の **「RAG設定」** を開き、以下を設定します。

   * **埋め込みモデル（Embedding Model）:** `qwen3.5:9b`（または別途 `ollama pull nomic-embed-text` したモデル）を選択
   * **チャンクサイズ（Chunk Size）:** `1200` 前後
   * **取得チャンク数（Top K / Total Search Results）:** `8` 前後

## 4. 日常の運用ルール・モデル使い分け一覧

チャット画面上部のプルダウンから以下のカスタムモデルを切り替えるだけで、システムプロンプト・温度・コンテキスト長が自動で切り替わります（Page Assist 側でシステムプロンプトを別途選ぶ必要はありません）。

| モデル名 | ベースモデル | `num_ctx` | `temperature` | 主な用途・使いどころ |
| :--- | :--- | :--- | :--- | :--- |
| **`paper-translate`** | `qwen3.5:9b` | 16384 | 0.1 | 英語論文の日本語訳（セクション単位での翻訳に最適） |
| **`paper-outline`** | `qwen3.5:9b` | 16384 | 0.6 | 日本語での論文構成整理・論理展開の壁打ち |
| **`paper-proofread`** | `phi4-mini` | 24576 | 0.2 | 英語論文ドラフトの執筆・学術表現への添削 |
| **`my-coder`** | `qwen2.5-coder:7b` | 16384 | 0.1 | プログラミング実装・バグ修正・リファクタリング |
| **`pdf-summary`** | `gemma4:e4b` | 24576 | 0.3 | 長文PDFや論文セクションの高速要約 |

* **PDF翻訳のコツ:** ページ数の多い論文を一度に「全文訳して」と指示するとRAGの検索範囲や出力上限に引っかかるため、「Abstract と 1. Introduction を訳して」「次に 2. Related Work を訳して」のようにセクション単位で指示すると途切れずに翻訳できます。

## 5. メンテナンス用コマンド（更新・削除・状態確認）

* **カスタムモデルのプロンプトやパラメータを更新したい場合:**
  `C:\ollama-custom\Modelfile-*` をメモ帳等で編集し、PowerShellで再度 `ollama create <モデル名> -f <Modelfile名>` を実行すると上書き更新されます。

* **不要になったカスタムモデルを削除したい場合:**

  ```powershell
  ollama rm <モデル名>
  ```

  ※カスタムモデルを削除しても、元になっているベースモデル（`qwen3.5:9b` など）は消えません。元ファイル（`Modelfile-*`）も消す場合は `Remove-Item C:\ollama-custom\Modelfile-*` を実行します。

* **VRAM使用状況とGPU動作の確認:**
  チャット実行直後にPowerShellで以下を実行し、`PROCESSOR` 列が `100% GPU` になっているか確認します（CPU比率が高くて遅い場合は `num_ctx` を `8192` に下げてください）。

  ```powershell
  ollama ps
  ```