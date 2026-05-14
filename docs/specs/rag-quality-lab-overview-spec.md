# RAG Quality Lab 統合仕様書

作成日: 2026-05-14

## 1. プロダクト名

プロダクト名は **RAG Quality Lab** とする。

RAG Quality Lab は、RAGシステムの品質改善を以下の2段階で支援するTool群である。

1. **RAG Domain Data Quality Checker**
   - RAGに答えさせたい入力クエリ群をもとに、どんなドメインデータを登録・修正・構造化すべきかを診断する。

2. **RAG Pipeline Experiment Lab**
   - 整備したドメインデータセットに対して、検索方式、reranker、query rewrite、top-k、hybrid比率などを切り替え、RAGパイプラインの品質を比較実験する。

## 2. リポジトリ名

リポジトリ名は以下を第一候補にする。

```text
rag-quality-lab
```

理由:

- 2つのToolを1つのRAG品質改善プロダクトとして束ねやすい
- `data quality` と `pipeline experiment` の両方を含められる
- 将来的にCLI、Web UI、レポート機能を追加しても名前が破綻しにくい

## 3. リポジトリ構成

最初は1リポジトリで、アプリ単位にディレクトリを分ける。

```text
rag-quality-lab/
  apps/
    domain-data-quality-checker/
    pipeline-experiment-lab/

  packages/
    core/
    loaders/
    chunking/
    retrieval/
    generation/
    evaluation/
    reporting/
    schemas/

  examples/
    sample-helpdesk/
      docs/
      queries.jsonl
      golden.jsonl

  docs/
    specs/
      rag-domain-data-quality-checker-spec.md
      rag-pipeline-experiment-lab-spec.md
      rag-quality-lab-overview-spec.md

  reports/
    .gitkeep

  README.md
```

## 4. ディレクトリの責務

### apps/domain-data-quality-checker

RAG Domain Data Quality Checker のCLIまたはWeb UIを置く。

責務:

- ドメインデータの品質診断
- 入力クエリ群から必要データを逆算
- 追加すべきFAQ、追記すべき条件、構造改善候補を出力

### apps/pipeline-experiment-lab

RAG Pipeline Experiment Lab のCLIまたはWeb UIを置く。

責務:

- RAGパイプライン構成の比較実験
- BM25、vector、hybrid検索の比較
- query rewrite、reranker、top-k、hybrid比率の切り替え
- 実験ログと比較レポートの出力

### packages/core

2つのアプリで共通利用する基本処理を置く。

例:

- パス解決
- 実行設定
- 共通エラー
- 実験ID生成
- ログ保存

### packages/loaders

ドメインデータを読み込む処理を置く。

初期対応:

- Markdown

将来候補:

- HTML
- PDFから抽出したテキスト
- CSV
- Notion export
- Help Center export

### packages/chunking

文書分割処理を置く。

初期対応:

- 見出し単位
- 段落単位

### packages/retrieval

検索処理を置く。

初期対応:

- BM25
- embedding検索
- hybrid検索

### packages/generation

RAG回答生成やquery rewriteを置く。

初期対応:

- query rewrite
- RAG answer generation
- citation付き回答生成

### packages/evaluation

評価処理を置く。

初期対応:

- ドメインデータ品質診断
- retrieval metrics
- faithfulness
- answer relevance
- cost / latency集計

### packages/reporting

MarkdownやJSONLレポート出力を置く。

初期対応:

- domain data quality report
- pipeline experiment report
- query-level JSONL log
- experiment comparison table

### packages/schemas

2つのToolで共通利用する入出力スキーマを置く。

対象:

- `queries.jsonl`
- `golden.jsonl`
- document chunk schema
- experiment config schema
- evaluation result schema
- report metadata schema

## 5. 仕様書の配置場所

このキャリアログリポジトリでは、仕様書を以下に置く。

```text
docs/ai-product-ideas/
  rag-quality-lab-overview-spec-2026-05-14.md
  rag-domain-data-quality-checker-spec-2026-05-14.md
  rag-pipeline-experiment-lab-spec-2026-05-14.md
```

将来、実装用の `rag-quality-lab` リポジトリを作ったら、仕様書は以下へ移す。

```text
rag-quality-lab/
  docs/
    specs/
      rag-quality-lab-overview-spec.md
      rag-domain-data-quality-checker-spec.md
      rag-pipeline-experiment-lab-spec.md
```

## 6. 2つのToolの関係

推奨フロー:

1. `domain-data-quality-checker` で、入力クエリ群に答えるために必要なドメインデータを診断する
2. データ不足、条件不足、表現ズレ、文書構造の弱さを修正する
3. `pipeline-experiment-lab` で、整備済みデータに対するRAG構成を比較する
4. 検索方式、reranker、query rewrite、top-k、hybrid比率を調整する
5. レポートを見て、次のデータ改善またはパイプライン改善を決める

## 7. CLI設計案

最終的には1つのCLIコマンドにまとめる。

```sh
rag-quality data-check \
  --docs ./examples/sample-helpdesk/docs \
  --queries ./examples/sample-helpdesk/queries.jsonl \
  --out ./reports/domain-data-quality-report.md
```

```sh
rag-quality experiment \
  --docs ./examples/sample-helpdesk/docs \
  --queries ./examples/sample-helpdesk/queries.jsonl \
  --golden ./examples/sample-helpdesk/golden.jsonl \
  --config ./experiments/rag-lab.yaml \
  --out ./reports/pipeline-experiment-report.md
```

## 8. 実装順序

1. `packages/schemas` で `queries.jsonl` と `golden.jsonl` の形式を決める
2. `packages/loaders` でMarkdown loaderを作る
3. `packages/chunking` で見出し/段落chunkingを作る
4. `domain-data-quality-checker` のCLI MVPを作る
5. domain data quality reportをMarkdownで出す
6. `packages/retrieval` でBM25、embedding、hybrid検索を作る
7. `pipeline-experiment-lab` のCLI MVPを作る
8. pipeline experiment reportをMarkdownで出す
9. 必要になった段階で最小Web UIを作る

## 9. 当面作らないもの

- ログイン
- 課金
- チーム管理
- 本番監視
- 高機能ダッシュボード
- 複数ベクトルDB対応
- PDF高精度パース
- 自動チューニング
- Agent評価全般

## 10. ポートフォリオ上の説明

> RAG Quality Lab は、RAGシステムの品質改善を「ドメインデータ品質」と「RAGパイプライン品質」に分けて扱う実験基盤である。入力クエリ群から必要なドメインデータを診断し、データ整備後に検索方式、query rewrite、reranker、top-k、hybrid比率などを比較実験できる。診断結果と実験結果はJSONLログとMarkdownレポートとして保存し、改善判断を再現可能にする。

