# CLAUDE.md

TiDB を Google Colab で体験するためのチュートリアル集（Jupyter Notebook）。
本体はすべて `tutorials/` 配下の `.ipynb`。アプリコードやビルドは無く、**ノートブックそのものが成果物**。

## リポジトリ構成

- `tutorials/pytidb/` — pytidb（TiDB 公式 Python SDK）版の 11 本（`00`〜`10`）。番号順に基礎→検索→応用→拡張
- `tutorials/llamaindex/` — LlamaIndex の `TiDBVectorStore` 版 2 本（`00_rag` / `01_hybrid_search`）
- `tests/` — 実行時の成功判定・切り分け手順（`VERIFICATION.md` が中心）。自動テストではなく **Colab 手動検証のチェックリスト**
- `ref/pytidb/` — pytidb 本体のクローン（**gitignore 対象・コミットしない**）。API の一次情報として参照する
- `README.md` — 公開向けの目次（Colab バッジ付きの表）
- `.gitignore` — Python 標準の広範な ignore（`ref/`・データDL・キャッシュ等）

## 対象環境と制約（ノートブック作成時に必ず守る）

- **Google Colab で動くこと**が第一。CPU ランタイムで完結させる（GPU 前提にしない。CLIP 等も CPU 推論可）
- **API キー不要**を原則にする:
  - DB は **TiDB Cloud Zero**（`https://zero.tidbapi.com/v1beta1/instances` に POST、サインアップ不要・30 日有効）。1 ノートブック = 1 クラスタ払い出し
  - LLM は **`google.colab.ai`**（Colab ログイン必須）。LlamaIndex 版はローカルの LM Studio へのフォールバックも実装
  - 埋め込みは組み込み Titan / HuggingFace の軽量モデル（例 `intfloat/multilingual-e5-small` ~120MB、CLIP `openai/clip-vit-base-patch32` ~150MB）
- インストールは原則 `!pip install -q pytidb` のみ。追加が要るノートブック（09/10 等）だけ最小限で足す

## TiDB / pytidb の要点

- SQL は **MySQL ではなく TiDB 構文**。ベクトルは `VECTOR(n)` 型 + `VEC_COSINE_DISTANCE` / `VEC_L2_DISTANCE`
- 接続は `TiDBClient.connect(host, port=4000, username, password, database, ensure_db=True)`
- テーブルは `TableModel` サブクラス + `db.create_table(schema=..., if_exists="overwrite")`。再実行で上書き再作成させる（PK 重複を避ける設計）
- **auto-embedding**: `embed_fn.VectorField(source_field="...", source_type="text"|"image")` を宣言すると、`bulk_insert` 時に pytidb が `embed_fn.get_source_embeddings(...)` を自動で呼ぶ。**手動ベクトル化はしない**
- 検索は `table.search(query).limit(n).to_pydantic()`。`.distance_threshold()` / メタデータフィルタが使える
- カスタム埋め込みは `pytidb.embeddings.base.BaseEmbeddingFunction` を継承（`get_source_embedding` / `get_query_embedding`）

## ノートブック執筆の慣習

- **日本語**で解説する（markdown セルに学習目標・注意・チャレンジを書く）。既存ノートブックのトーンに合わせる
- 各ノートブックの標準フロー: `install → provision(Zero) → connect/テーブル定義 → データ投入 → 検索/応用 → チャレンジ`
- 冒頭に Colab バッジ（`https://colab.research.google.com/github/tadapin/tidb-colab-tutorials/blob/main/<path>`）。
  ⚠ 既存の `10_image_search.ipynb` cell 0 のバッジ URL は `tutorials/pytidb/` が抜けて壊れている。**新規作成時はパスを正しく入れる**
- 実行結果は `print(...)` で成功判定が目視できるようにする（件数・次元・top-k 等）。`VERIFICATION.md` の期待値と対応させる
- `.ipynb` は直接編集する。プログラム的にセルを扱うときは `json.load` / `nbformat` を使う

## 新しいノートブックを追加したら

1. `README.md` の該当フレームワークの表に行を足す（番号・パス・トピック・Colab バッジ）
2. `tests/VERIFICATION.md` に成功判定チェックリストと所要時間を追記
3. Colab で 1 度通し実行し、期待出力が `VERIFICATION.md` と一致することを確認（ローカルでは `google.colab.ai` が動かない点に注意）

## 画像検索チュートリアルの3系統

同じ画像検索を「埋め込み手段 × 配線」の違いで比較する 3 本（ブランチ `feature/image-search-v2` で 11・12 を追加）:

- `10_image_search.ipynb` — **CLIP ViT-B/32**（`transformers`、ローカルモデル）× pytidb auto-embedding（`BaseEmbeddingFunction` サブクラス）。API キー不要
- `11_image_search_gemini.ipynb` — **Gemini Embedding 2**（`gemini-embedding-2`、`google-genai`）× **手動埋め込み**。
  `embed()` 1 関数でベクトル化して素の `VectorField(dimensions=3072)` に入れ、`table.search(vector)` に**生ベクトルを直接渡す**最小・透明構成
- `12_image_search_auto_embedding.ipynb` — **Gemini Embedding 2** × **auto-embedding（client-side, `use_server=False`）**。
  `GeminiEmbedding(BaseEmbeddingFunction)` を `embed_fn.VectorField(source_field="image_uri", source_type="image")` に配線し、
  `bulk_insert` / `table.search(テキスト/PIL)` に埋め込みを任せる

11・12 は **Gemini API キー（`GOOGLE_API_KEY`）が必要**（本シリーズで唯一の例外）。

要点:
- `table.search()` は Python の list を渡すと生ベクトルとして扱う（`ref/pytidb/pytidb/search.py`）ため、手動方式（11）では埋め込みラッパ不要。
- auto-embedding（10・12）では検索時に `get_query_embedding` へ **VectorField 宣言値 `source_type="image"` が固定で渡る**ので、
  テキストクエリでも `"image"` が来る → **実入力の型（str/PIL.Image）で分岐**する必要がある。
- pytidb には litellm 経由の組み込み `EmbeddingFunction(model_name="<provider>/<model>", multimodal=True)`（`ref/pytidb/pytidb/embeddings/builtin.py`）もあるが、Gemini 画像埋め込みの litellm 対応が不確実なため 12 では自作クラスを使用。
