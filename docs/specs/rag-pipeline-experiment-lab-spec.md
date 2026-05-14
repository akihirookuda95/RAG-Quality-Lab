# RAG Pipeline Experiment Lab 仕様書

作成日: 2026-05-14

## 1. 一言でいうと

**RAG Pipeline Experiment Lab** は、手元のドメインデータと入力クエリに対して、検索方式、reranker、query rewrite、top-k、hybrid比率などを切り替えながら、RAGパイプラインの品質を比較実験できるTool。

ユーザーはコードを書かずにRAG構成を変更し、同じクエリセットで計測し、どの構成が良いかをレポートで確認できる。

## 2. 解決する課題

RAGの品質改善では、試したい構成が多い。

- BM25
- ベクトル検索
- ハイブリッド検索
- hybrid weight
- top-k
- chunk size
- query rewrite
- reranker
- prompt
- model
- citation制御
- 根拠不足時の拒否制御

しかし、各構成をコードで切り替え、ログを保存し、指標を計算し、レポートにまとめるのは面倒である。

その結果、以下が起きやすい。

- なんとなくpromptを変えてしまう
- 検索が悪いのに生成を調整してしまう
- 比較条件が揃っていない
- 実験結果を後から再現できない
- どの変更が効いたのか説明できない
- コストやレイテンシを見落とす

このToolでは、RAG構成をUIまたは設定ファイルで切り替え、同じデータ・同じクエリで比較できる状態を作る。

## 3. 想定ユーザー

- RAGチャットボットを開発しているエンジニア
- FAQ検索や社内ナレッジ検索の精度改善をしているチーム
- RAG PoCから本番化に進めたい小規模チーム
- 検索方式やrerankerの効果を説明したいPdM/エンジニア
- Helpfeel、Stockmark、テックタッチ向けにRAG品質改善のポートフォリオを作りたい自分

## 4. ユーザーができるようになること

### 4.1 RAG構成を簡単に切り替えられる

UIまたは設定ファイルで、以下を切り替えられる。

- キーワード検索
- ベクトル検索
- ハイブリッド検索
- hybrid weight
- top-k
- query rewrite ON/OFF
- reranker ON/OFF
- prompt template
- model

### 4.2 同じクエリセットで比較できる

同じ入力クエリ群に対して複数のRAG構成を実行し、結果を比較できる。

例:

| Experiment | Search | top-k | Query Rewrite | Reranker | Recall@5 | Faithfulness | Cost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | BM25 | 5 | off | off | 0.62 | 0.70 | low |
| B | Vector | 5 | off | off | 0.68 | 0.73 | medium |
| C | Hybrid | 10 | on | on | 0.81 | 0.82 | high |

### 4.3 失敗原因を分解できる

クエリごとに、どこで失敗しているかを分類する。

- retrieval_miss
- low_context_precision
- rerank_failure
- query_rewrite_failure
- generation_not_grounded
- answer_not_relevant
- refusal_failure
- data_missing
- too_expensive
- too_slow

### 4.4 次に試すべき改善が分かる

スコアだけでなく、次に試すべき構成を提案する。

例:

- top-20には正解が入るがtop-5に入らないため、rerankerを試す
- BM25では取れるがvectorでは落ちるため、embeddingよりkeyword重視のhybridを試す
- 正解contextは取れているが回答が逸脱するため、promptとcitation制御を調整する
- query rewrite後に検索結果が悪化するため、rewriteの制約を強める

## 5. 入力

### 5.1 ドメインデータ

RAG Domain Data Quality Checkerと同じ形式を使う。

```text
data/docs/
  pricing.md
  account.md
  troubleshooting.md
```

### 5.2 入力クエリ

```jsonl
{"id":"q001","query":"無料トライアル中に解約したら料金はかかりますか？","category":"billing"}
{"id":"q002","query":"ログインできないときはどうすればいいですか？","category":"troubleshooting"}
```

### 5.3 正解ラベル

RAG Pipeline Experiment Labでは、正解文書IDがある方が望ましい。

```jsonl
{"query_id":"q001","expected_doc_ids":["pricing.md"],"expected_answer":"無料トライアル中に解約すれば料金は発生しない。"}
```

正解ラベルがない場合は、LLM judgeによる参考評価として扱い、レポートに注意書きを出す。

### 5.4 実験設定

YAMLで実験条件を定義する。

```yaml
experiments:
  - name: bm25_top5
    retrieval:
      type: bm25
      top_k: 5
    query_rewrite:
      enabled: false
    reranker:
      enabled: false

  - name: hybrid_rewrite_rerank
    retrieval:
      type: hybrid
      top_k: 10
      hybrid_weight:
        keyword: 0.4
        vector: 0.6
    query_rewrite:
      enabled: true
    reranker:
      enabled: true
```

## 6. 出力

### 6.1 実験ログ

1クエリ、1実験条件ごとにJSONLで保存する。

```jsonl
{
  "experiment": "hybrid_rewrite_rerank",
  "query_id": "q001",
  "original_query": "無料トライアル中に解約したら料金はかかりますか？",
  "rewritten_query": "無料トライアル 解約 料金 発生条件",
  "retrieved_doc_ids": ["pricing.md", "cancellation.md"],
  "reranked_doc_ids": ["pricing.md", "cancellation.md"],
  "answer": "無料トライアル中に解約すれば料金は発生しません。",
  "citations": ["pricing.md#trial"],
  "metrics": {
    "recall_at_5": 1.0,
    "faithfulness": 0.95,
    "answer_relevance": 0.92
  },
  "failure_type": null,
  "latency_ms": 2100,
  "estimated_cost_usd": 0.003
}
```

### 6.2 比較レポート

Markdownで出力する。

```md
# RAG Pipeline Experiment Report

## Summary

Best config: hybrid_rewrite_rerank

## Experiment Comparison

| Experiment | Recall@5 | Faithfulness | Answer Relevance | Cost | Latency |
| --- | --- | --- | --- | --- | --- |
| bm25_top5 | 0.62 | 0.70 | 0.68 | low | fast |
| hybrid_rewrite_rerank | 0.81 | 0.82 | 0.80 | high | slow |

## Failure Analysis

- retrieval_miss: 12件
- generation_not_grounded: 5件
- data_missing: 8件

## Recommended Next Experiments

1. hybridのkeyword比率を0.5に上げる
2. rerankerありでtop-kを5に落としてコスト削減を確認する
3. data_missingの8件はRAG構成ではなく文書追加で対応する
```

## 7. 評価指標

### 7.1 Retrieval metrics

正解文書IDがある場合に計算する。

- Recall@k
- Precision@k
- MRR
- nDCG
- 正解文書到達率

### 7.2 Generation metrics

- faithfulness
- answer relevance
- factual correctness
- citation coverage
- refusal accuracy

### 7.3 Operational metrics

- latency
- token count
- estimated cost
- judge cost
- failed runs

## 8. MVP仕様

### 8.1 コマンド

```sh
rag-lab run \
  --docs ./data/docs \
  --queries ./data/queries.jsonl \
  --golden ./data/golden.jsonl \
  --config ./experiments/rag-lab.yaml \
  --out ./reports/rag-pipeline-report.md
```

### 8.2 MVPで実装すること

- Markdown文書取り込み
- BM25検索
- embedding検索
- hybrid検索
- hybrid weight設定
- top-k設定
- query rewrite ON/OFF
- reranker ON/OFF
- RAG回答生成
- retrieval metrics計算
- LLM judgeによるfaithfulness / answer relevance評価
- cost / latency記録
- JSONL実験ログ
- Markdown比較レポート

### 8.3 MVPで実装しないこと

- 高機能ダッシュボード
- 認証
- チーム共有
- 複数ベクトルDB対応
- PDF高精度パース
- 本番監視
- オンラインA/Bテスト
- feedback loop
- 自動チューニング
- Agent評価全般

## 9. 最小Web UI仕様

CLIの後に作る。

### 9.1 Dataset画面

- docs path
- queries JSONL path
- golden JSONL path
- dataset summary

### 9.2 Experiment Builder画面

操作できる項目:

- Search type: BM25 / Vector / Hybrid
- Hybrid weight slider
- top-k input
- Query rewrite toggle
- Reranker toggle
- Model select
- Prompt template select

### 9.3 Run画面

- 実行開始ボタン
- 実行中の進捗
- 失敗したクエリ
- cost見積もり

### 9.4 Report画面

- best config
- score table
- failure type distribution
- query-level details
- recommended next experiments

## 10. RAG Domain Data Quality Checkerとの関係

RAG Pipeline Experiment Labは、データが一定程度回答可能であることを前提に使う。

推奨フロー:

1. RAG Domain Data Quality Checkerで、入力クエリ群に答えるために必要なドメインデータを診断する
2. missing_topic、weak_condition、terminology_gapなどのデータ品質問題を減らす
3. RAG Pipeline Experiment Labで検索方式やrerankerを比較する
4. 改善した構成を固定し、追加のクエリセットで再評価する

データ不足が多い状態では、RAG Pipeline Experiment Labの結果は「どの構成が良いか」ではなく「どの構成でも解けない」という結果になりやすい。

## 11. プロダクト価値

### 11.1 ユーザーへの価値

> RAG構成をコードで何度も書き換えずに、ボタンや設定ファイルで切り替え、同じデータ・同じクエリで品質、コスト、レイテンシを比較できる。

### 11.2 転職ポートフォリオとしての価値

> RAGアプリケーションの品質改善において、検索方式、query rewrite、reranker、生成prompt、評価指標を分離し、実験ログと比較レポートで改善判断できる基盤を設計・実装した。

## 12. 実装順序

1. CLIで単一実験を実行できるようにする
2. BM25とembedding検索を比較する
3. 正解文書IDありのRecall@kを計算する
4. RAG回答生成を追加する
5. LLM judgeでfaithfulnessを計算する
6. 複数実験条件のYAML実行に対応する
7. Markdown比較レポートを出す
8. query rewrite ON/OFFを追加する
9. reranker ON/OFFを追加する
10. 最小Web UIを作る

## 13. 次に決めること

1. 最初に対応するembedding model
2. 最初に使うreranker
3. hybrid searchの実装方式
4. query rewriteのプロンプト
5. 実験設定YAMLのスキーマ
6. レポートで必ず出す比較表
