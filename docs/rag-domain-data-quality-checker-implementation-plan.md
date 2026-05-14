# RAG Domain Data Quality Checker 実装計画

作成日: 2026-05-14

## 1. 方針

まずはCLI MVPで診断エンジンを作り、その後にWeb UIを被せる。

このプロダクトの主目的は、RAGパイプラインの性能比較ではなく、ドメインデータが入力クエリ群に答えられる品質を持っているかを診断することである。

MVPでは、RAGパイプラインは固定の診断用プローブとして扱う。検索方式、reranker、query rewrite、promptの比較は行わない。

## 2. MVPの処理範囲

```text
Markdown docs
+ queries.jsonl
→ BM25 retrieval
→ LLM judge
→ JSONL log
→ Markdown report
```

最初に作るもの:

- Markdownドキュメント読み込み
- 入力クエリJSONL読み込み
- 見出し/段落ベースのchunking
- BM25検索
- クエリごとの関連chunk取得
- LLM judgeによるドメインデータ品質診断
- クエリ単位のJSONLログ出力
- Markdownレポート出力

最初は作らないもの:

- Web UI
- embedding検索
- hybrid検索
- reranker
- query rewrite
- 複雑な評価指標
- 複数データ形式対応
- RAGパイプライン構成比較

## 3. 実装順序

### Step 1. サンプルドメインを作る

まず `examples/sample-helpdesk/` を埋める。

理由:

- サンプルがないとschema、loader、judge prompt、reportの妥当性を検証できない
- 仕様を抽象論ではなく、実データに合わせて調整できる
- 診断レポートの出力イメージを早く確認できる

作成するファイル例:

```text
examples/sample-helpdesk/
  docs/
    pricing.md
    account.md
    cancellation.md
    contract.md
    troubleshooting.md
  queries.jsonl
  golden.jsonl
```

サンプルドメインは、架空SaaSのヘルプデスクを想定する。

扱うトピック:

- 料金
- 無料トライアル
- 解約
- ログイン
- 法人契約
- 請求書払い
- トラブルシュート

### Step 2. schemasを定義する

`packages/schemas` に、最小限の型を定義する。

最初に定義する型:

- `Query`
- `GoldenAnswer`
- `Document`
- `DocumentChunk`
- `RetrievedChunk`
- `PipelineObservation`
- `DiagnosticResult`
- `ReportSummary`

この段階で、JSONLの必須フィールドも決める。

### Step 3. Markdown loaderを作る

`packages/loaders` にMarkdown loaderを作る。

責務:

- `.md` ファイルを再帰的に読み込む
- `doc_id`, `path`, `title`, `content` に正規化する
- 空ファイルや読み込み失敗を扱う

MVPではMarkdownのみ対応する。

### Step 4. chunkingを作る

`packages/chunking` にchunking処理を作る。

MVPでは以下で十分。

- 見出し単位
- 段落単位

chunkには以下を持たせる。

- `chunk_id`
- `doc_id`
- `heading_path`
- `text`
- `metadata`

### Step 5. 固定retrievalを作る

`packages/retrieval` にBM25検索を作る。

MVPではBM25を優先する。  
embedding検索は、LLM APIやベクトルDBの前提が増えるため後回しにする。

目的は検索性能比較ではなく、LLM judgeに渡す診断材料を取ることである。

### Step 6. 診断用RAG実行を作る

`packages/core` または `packages/evaluation` に、診断パイプラインを作る。

処理:

1. queryを受け取る
2. BM25でtop-k chunkを取得する
3. contextを組み立てる
4. 固定promptで診断用回答を生成する
5. LLM judgeへquery/context/answerを渡す
6. `DiagnosticResult` を返す

この回答生成は、ユーザー向けの最終回答ではなく、データ品質診断の材料である。

### Step 7. LLM judgeを作る

`packages/evaluation` にLLM judgeを作る。

LLM judgeは、RAG回答の採点者ではなく、ドメインデータ品質の診断者として使う。

出力はJSONに固定する。

例:

```json
{
  "data_status": "missing_required_knowledge",
  "data_issue_type": "missing_topic",
  "evidence_strength": "none",
  "evidence_doc_ids": [],
  "reason": "法人契約の支払い方法に関する説明が見つからない",
  "recommended_data_action": "法人契約の請求書払い可否、条件、問い合わせ先をFAQとして追加する"
}
```

主な診断カテゴリ:

- `sufficient`
- `missing_topic`
- `missing_condition`
- `missing_exception`
- `missing_procedure`
- `weak_evidence`
- `fragmented_evidence`
- `terminology_gap`
- `weak_structure`
- `duplicated_or_conflicting`
- `ambiguous_policy`
- `not_suitable_for_auto_answer`

### Step 8. Markdown reportを出す

`packages/reporting` にMarkdown report生成を作る。

レポートの構成:

- Summary
- Query-level results
- Required data additions
- Existing data improvements
- Terminology gaps
- Auto-answer unsuitable queries
- Recommended next actions

### Step 9. CLIを作る

`apps/domain-data-quality-checker` にCLIを作る。

MVPコマンド:

```sh
rag-domain-data-quality check \
  --docs ./examples/sample-helpdesk/docs \
  --queries ./examples/sample-helpdesk/queries.jsonl \
  --out ./reports/domain-data-quality-report.md
```

出力:

- Markdown report
- query-level JSONL log

## 4. 技術スタック案

TypeScript + Node.js を第一候補にする。

理由:

- CLIを作りやすい
- JSONL、Markdown、YAML処理がしやすい
- OpenAI API連携がしやすい
- 将来Next.js UIへ拡張しやすい
- `packages/` に共通処理を分けやすい

## 5. 最初の完了条件

最初のMVP完了条件:

- `examples/sample-helpdesk/docs` にサンプルMarkdownがある
- `queries.jsonl` に10件以上の入力クエリがある
- CLIで診断を実行できる
- 各クエリに診断カテゴリが付く
- JSONLログが出る
- Markdownレポートが出る
- レポートに「追加すべきドメインデータ」と「改善すべき既存文書」が出る

## 6. 次に着手する作業

最初に着手する作業は、`examples/sample-helpdesk/` のサンプルデータ作成である。

その後、`packages/schemas`、`packages/loaders`、`packages/chunking` の順に実装する。
