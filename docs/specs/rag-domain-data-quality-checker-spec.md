# RAG Domain Data Quality Checker 仕様書

作成日: 2026-05-14

## 1. 一言でいうと

**RAG Domain Data Quality Checker** は、RAGシステムに答えさせたい入力クエリ群をもとに、どんなドメインデータを登録しておく必要があるかを診断し、既存データの不足・弱さ・改善案を出すTool。

チェック対象は入力クエリではなく、**ドメインデータの品質** である。  
入力クエリ群は、ドメインデータの品質を測るための評価用プローブとして使う。

このToolで使うRAGパイプラインは、評価対象ではなく、ドメインデータを診断するための固定プローブである。  
検索方式やpromptの優劣を比較することではなく、**現在のドメインデータが入力クエリ群に答える材料として十分か** を判定することを目的にする。

## 2. 解決する課題

RAGやLLMチャットボットを作るとき、開発者は検索方式やpromptを調整しがちである。

しかし、そもそも登録されているドメインデータが不十分なら、RAGパイプラインを調整しても正しく答えられない。

よくある問題:

- ユーザーが聞きたい内容に対応する文書がない
- 回答に必要な条件や例外が書かれていない
- 仕様、料金、制限、手順が複数文書に分散している
- 見出しやタイトルが弱く、検索に使いにくい
- ユーザー語彙と文書語彙がズレている
- 同じ内容が複数箇所にあり、内容が微妙に違う
- FAQとして必要な単位に整理されていない
- 自動回答してはいけない個別判断が文書で区別されていない

このToolでは、RAGパイプラインの品質ではなく、**RAGで使うドメインデータが、想定クエリに答えるための材料として十分か** を診断する。

そのため、retrieval missやgeneration failureは主な診断カテゴリにはしない。  
それらは、ドメインデータ診断のための補助観測として扱う。

## 3. 目的

ユーザーが持っている入力クエリ群に対して、以下を明らかにする。

- 既存ドメインデータで回答できるトピック
- 既存ドメインデータでは回答できないトピック
- 追加すべき文書、FAQ、ヘルプ、仕様説明
- 追記すべき条件、例外、手順、注意事項
- 検索しやすくするために改善すべき見出し、タイトル、メタデータ
- RAGパイプライン調整より先に直すべきデータ品質問題

最終的な価値は、以下。

> RAGの実装を頑張る前に、どんなドメインデータを登録・修正・構造化すべきかを具体的に分かるようにする。

### 3.1 評価対象と非評価対象

評価対象:

- ドメインデータに必要なトピックが存在するか
- 回答に必要な条件、例外、制限、手順が書かれているか
- 根拠として使える粒度と明確さで文書化されているか
- ユーザー語彙と文書語彙のズレが大きすぎないか
- 同じ内容が重複、分散、矛盾していないか
- 自動回答してよい内容と有人対応すべき内容が区別されているか

評価対象ではないもの:

- RAGパイプライン構成の優劣
- BM25、vector、hybrid検索の比較
- rerankerやquery rewriteの効果比較
- prompt templateや生成モデルの比較
- RAG回答そのものの品質改善

RAGパイプラインは、あらかじめ用意した標準構成を使う。  
その標準構成でクエリを流し、取得context、生成回答、LLM judgeの判定を材料にして、ドメインデータ側の不足や弱さを分類する。

## 4. 想定ユーザー

- LLMチャットボットを作っているエンジニア
- FAQ検索、社内ナレッジ検索、カスタマーサポートAIを作っているチーム
- RAG PoCを始めたいが、まずナレッジベースが十分か判断したい人
- 本番想定クエリはあるが、どんなデータを登録すべきか分からない人
- Helpfeel、Stockmark、テックタッチのような検索/RAG/ナレッジ活用企業に刺さるポートフォリオを作りたい自分

## 5. ユーザーができるようになること

### 5.1 登録すべきドメインデータが分かる

入力クエリ群から、RAGに答えさせるために必要な文書・FAQ・仕様説明を逆算できる。

出したい診断:

- 既存データで足りているトピック
- 文書追加が必要なトピック
- FAQ化すべき問い合わせ
- 手順説明が必要な質問
- 条件分岐や例外条件を追記すべき質問
- 自動回答ではなく有人対応へ回すべき質問

### 5.2 既存ドメインデータの不足が分かる

本番想定クエリに対して、どの情報が不足しているかを特定する。

例:

- 料金の基本説明はあるが、無料トライアル中の解約条件がない
- ログイン手順はあるが、ログインできない場合のトラブルシュートがない
- 法人契約の説明はあるが、請求書払いの可否がない
- 機能説明はあるが、制限事項や例外条件がない

### 5.3 既存ドメインデータの弱さが分かる

データは存在しているが、RAGで使うには弱い箇所を見つける。

出したい診断:

- 根拠が曖昧
- 条件が不足
- 例外が不足
- 複数文書に分散
- 文書粒度が大きすぎる
- 見出しが抽象的
- ユーザー語彙と文書語彙がズレている
- 同じ内容が重複している
- 文書同士が矛盾している

### 5.4 RAGパイプライン改善の前にやるべきことが分かる

RAGの検索方式やrerankerを調整する前に、データ側の整備タスクを出す。

例:

- データ不足が多い: 文書追加、FAQ追加が先
- 条件不足が多い: 仕様、例外、注意事項の追記が先
- 表現ズレが多い: 見出し、同義語、メタデータ改善が先
- 根拠が散らばる: 文書分割、統合、関連リンク整理が先
- 重複や矛盾が多い: ナレッジ整理、canonical文書決定が先

## 6. 診断フロー

### 6.1 標準RAGパイプラインを診断用プローブとして使う

MVPでは、ユーザーがRAG構成を細かく切り替える必要はない。  
Tool側で標準的なRAGパイプラインを用意し、すべての入力クエリを同じ条件で処理する。

標準フロー:

```text
ドメインデータ読み込み
→ chunking
→ 検索インデックス作成
→ 入力クエリごとに関連chunk取得
→ 固定promptで回答生成
→ LLM judgeでデータ品質診断
→ クエリ単位の診断ログ生成
→ Markdownレポート生成
```

このRAGパイプラインの役割は、良い回答を作ること自体ではなく、次の観測材料を作ることである。

- 検索で取得された根拠候補
- 根拠候補の不足、分散、曖昧さ
- 生成回答が質問に答えられるか
- 生成回答が根拠文書だけで支えられているか
- LLM judgeによるデータ品質カテゴリ

### 6.2 LLM judgeの役割

LLM judgeは、RAG回答の採点者ではなく、ドメインデータ品質の診断者として使う。

LLM judgeに判定させること:

- この質問に答えるための情報がドメインデータ内にあるか
- 情報がある場合、条件、例外、手順、制限まで十分か
- 根拠が1つの文書で明確に説明されているか
- 複数文書に分散していて回答しづらくないか
- ユーザー語彙と文書語彙にズレがないか
- 自動回答してよい質問か、有人対応へ回すべき質問か
- 追加すべきFAQ、文書、見出し、条件、例外は何か

LLM judgeに主目的として判定させないこと:

- どの検索方式が優れているか
- どのpromptが優れているか
- どの生成モデルが優れているか
- RAG構成をどうチューニングすべきか

### 6.3 補助観測として残すRAG実行結果

retrievalやgenerationの結果は、主分類ではなく補助情報として保存する。

例:

```json
{
  "pipeline_observation": {
    "retrieval_hit": true,
    "answer_generated": true,
    "answer_grounded": false,
    "top_k": 5,
    "judge_confidence": 0.82
  }
}
```

補助観測は、診断カテゴリの根拠説明に使う。  
ただし、最終レポートでは「検索が悪い」ではなく、「検索で使いやすい見出しや語彙が不足している」「必要情報が文書にない」のように、ドメインデータ側の改善アクションへ変換する。

## 7. 入力

### 7.1 ドメインデータ

初期MVPではMarkdownを主対象にする。

```text
data/docs/
  pricing.md
  account.md
  cancellation.md
  troubleshooting.md
```

将来的に対応したい形式:

- Markdown
- HTML
- PDFから抽出したテキスト
- CSV
- Notion export
- Help Center export

### 7.2 入力クエリ群

入力クエリ群は、RAGシステムに答えさせたい本番想定質問である。  
このToolではクエリ自体を評価するのではなく、ドメインデータの不足や改善点を見つけるために使う。

```jsonl
{"id":"q001","query":"無料トライアル中に解約したら料金はかかりますか？","category":"billing"}
{"id":"q002","query":"ログインできないときはどうすればいいですか？","category":"troubleshooting"}
{"id":"q003","query":"法人契約で請求書払いはできますか？","category":"billing"}
```

### 7.3 任意の期待情報

正解文書や期待回答がある場合だけ使う。  
MVPでは必須にしない。

```jsonl
{"query_id":"q001","expected_doc_ids":["pricing.md"],"expected_answer":"無料トライアル中に解約すれば料金は発生しない。"}
```

## 8. 出力

### 8.1 クエリ起点のデータ診断ログ

1クエリごとに、ドメインデータ側の状態をJSONLで保存する。

```jsonl
{
  "query_id": "q001",
  "query": "無料トライアル中に解約したら料金はかかりますか？",
  "data_status": "sufficient",
  "evidence_strength": "strong",
  "evidence_doc_ids": ["pricing.md"],
  "data_issue_type": null,
  "pipeline_observation": {
    "retrieval_hit": true,
    "answer_generated": true,
    "answer_grounded": true,
    "judge_confidence": 0.91
  },
  "recommended_data_action": "現状維持。RAGパイプライン実験へ進める。"
}
```

データ不足がある場合:

```jsonl
{
  "query_id": "q003",
  "query": "法人契約で請求書払いはできますか？",
  "data_status": "missing_required_knowledge",
  "evidence_strength": "none",
  "evidence_doc_ids": [],
  "data_issue_type": "missing_topic",
  "pipeline_observation": {
    "retrieval_hit": false,
    "answer_generated": false,
    "answer_grounded": false,
    "judge_confidence": 0.88
  },
  "recommended_data_action": "法人契約の支払い方法に関するFAQを追加する。請求書払いの可否、条件、問い合わせ先を明記する。"
}
```

### 8.2 ドメインデータ品質レポート

Markdownで出力する。

```md
# RAG Domain Data Quality Report

## Summary

- 入力クエリ数: 100
- 既存データで十分: 58
- 条件・例外の追記が必要: 17
- 新規文書/FAQが必要: 14
- 表現ズレ・見出し改善が必要: 8
- 自動回答に向かない: 3

## Required Data Additions

1. 請求書払いに関するFAQ
2. 無料トライアル中の解約条件
3. ログイン障害時のトラブルシュート

## Existing Data Improvements

1. 解約条件の説明が複数文書に分散しているため、canonical文書を決める
2. 「退会」と「アカウント削除」の語彙を揃える
3. 料金ページに例外条件へのリンクを追加する

## Recommended Next Actions

1. missing_topicの多いカテゴリからFAQを追加する
2. missing_condition / missing_exceptionの文書に条件・例外を追記する
3. terminology_gapの語彙をメタデータまたは見出しに反映する
```

## 9. 診断カテゴリ

### 9.1 sufficient

既存ドメインデータに、入力クエリへ答えるための十分な情報がある。

### 9.2 missing_topic

入力クエリに対応するトピックが既存ドメインデータにない。

### 9.3 missing_condition

基本情報はあるが、条件、例外、制限、前提が不足している。

### 9.4 missing_exception

通常ケースの説明はあるが、例外ケースや境界条件が不足している。

### 9.5 missing_procedure

方針や結論は書かれているが、ユーザーが実行するための手順が不足している。

### 9.6 weak_evidence

関連情報はあるが、根拠として曖昧で、回答を支えるには弱い。

### 9.7 fragmented_evidence

回答に必要な情報が複数文書に散らばっている。

### 9.8 terminology_gap

文書内に情報はあるが、ユーザー語彙と文書語彙がズレている。

例:

- ユーザー: 「退会」
- 文書: 「アカウント削除」

### 9.9 weak_structure

見出し、タイトル、文書粒度、箇条書き、表などの構造が弱く、RAGで根拠として使いづらい。

### 9.10 duplicated_or_conflicting

重複または矛盾する記述がある。

### 9.11 ambiguous_policy

方針や判断基準が曖昧で、クエリに対して一貫した回答を作りづらい。

### 9.12 not_suitable_for_auto_answer

個別契約、個別状態、権限、本人確認などが必要で、文書だけで自動回答しない方がよい。

### 9.13 pipeline_observation

RAG実行時の観測結果。  
診断カテゴリではなく、データ品質判断を補助する情報として扱う。

例:

- retrieval_hit
- answer_generated
- answer_grounded
- judge_confidence

## 10. MVP仕様

### 10.1 コマンド

```sh
rag-domain-data-quality check \
  --docs ./data/docs \
  --queries ./data/queries.jsonl \
  --out ./reports/domain-data-quality-report.md
```

### 10.2 MVPで実装すること

- Markdown文書の読み込み
- 見出し単位または段落単位のchunking
- 固定RAGパイプライン
- BM25検索または軽量なembedding検索
- クエリごとの関連文書候補取得
- 固定promptによる診断用回答生成
- LLM judgeによるドメインデータ品質診断
- データ課題カテゴリ付与
- 追加すべき文書/FAQ候補の生成
- 修正すべき既存文書候補の生成
- JSONLログ出力
- Markdownレポート出力

### 10.3 MVPで実装しないこと

- Web UI
- 認証
- チーム共有
- 本番監視
- PDF高精度パース
- 複数ベクトルDB対応
- 自動FAQ本文の本番投入
- 複雑な権限制御
- RAGパイプラインのチューニングUI
- RAGパイプライン構成比較
- reranker/query rewriteの効果比較
- Agentic RAG評価

## 11. 評価指標

### 11.1 ドメインデータ品質指標

- sufficient rate
- missing topic rate
- missing condition rate
- missing exception rate
- missing procedure rate
- weak evidence rate
- fragmented evidence rate
- terminology gap rate
- weak structure rate
- duplicated/conflicting rate
- ambiguous policy rate
- auto-answer unsuitable rate

### 11.2 データ改善タスク指標

- 追加すべきFAQ数
- 追記すべき文書数
- 統合すべき重複トピック数
- 見出し改善候補数
- メタデータ追加候補数
- 例外条件の追記候補数
- 手順化すべきトピック数

### 11.3 運用指標

- 1クエリあたりjudgeコスト
- 1クエリあたり処理時間
- LLM judge失敗率

## 12. 画面イメージ（将来）

初期はCLIでよい。  
将来的にWeb UIを作る場合は以下。

- Dataset upload
- Query set upload
- Diagnosis settings
  - fixed RAG pipeline
  - top-k
  - LLM judge ON/OFF
- Run diagnosis button
- Domain data quality summary
- Required data additions
- Existing document improvement list
- Terminology gap view
- Evidence viewer
- Query-level diagnosis table
- Markdown report download

## 13. RAG Pipeline Experiment Labとの関係

このToolは、RAGパイプラインを調整する前段で使う。

流れ:

1. RAG Domain Data Quality Checkerで、入力クエリ群に答えるために必要なドメインデータを診断する
2. データ不足、条件不足、構造の弱さ、表現ズレを修正する
3. ドメインデータが一定程度整ったら、RAG Pipeline Experiment Labで検索方式やrerankerを比較する

データに必要な情報がないままRAG Pipeline Experiment Labを使うと、パイプライン改善の効果を誤解しやすい。

## 14. 面接・職務経歴書での打ち出し方

> RAGアプリケーションの精度改善において、検索・生成を調整する前に、入力クエリ群から必要なドメインデータを逆算し、既存ナレッジの不足、条件不足、表現ズレ、文書構造の弱さを診断するCLIを設計・実装した。診断結果をもとに、追加すべきFAQ、追記すべき条件、統合すべき文書、改善すべき見出しをMarkdownレポートとして出力できるようにした。

## 15. 次に決めること

1. 最初に使うサンプルドメイン
2. 入力クエリJSONLの必須フィールド
3. LLM judgeのデータ品質診断プロンプト
4. データ課題カテゴリの最小セット
5. Markdownレポートのテンプレート
