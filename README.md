# 観察者の世界 （小説・オーディオブック制作）

ステージ1（`observers-record`）の執筆・ビルド・オーディオブック化パイプラインを流用した、ステージ2の小説制作ワークスペースです。

## 関連ドキュメント
- [AGENTS.md](./AGENTS.md)：世界観・文体・執筆運用規約
- [docs/worldlines.md](./docs/worldlines.md)：5つのパラレルワールド（Plan A〜S）設定整理
- [docs/characters.md](./docs/characters.md)：登場人物（観測者ゼロ／ワン、ベースライン人物等）
- [docs/episode_matrix.md](./docs/episode_matrix.md)：エピソード管理マトリクス

## 基本ワークフロー

### 1. 統合原稿のビルド
```bash
python3 novel-studio/scripts/build.py
```
`src/` 配下の原稿を `src/book_order.json` の順序で結合し、`latest/novel.md` を生成します。

### 2. オーディオブック制作環境のセットアップ（初回のみ）
- 初回クローン時はサブモジュールを取得してください：
  ```bash
  git submodule update --init --recursive
  ```
- Python 仮想環境（`.venv/`）を作成し、`novel-studio/requirements.txt` を導入してください。
- Azure TTS を利用する場合は、ルートに `.env`（`AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`）を配置（未設定時は Edge-TTS へフォールバック）

### 3. オーディオブック生成・スタジオ起動
```bash
# 一括差分生成＆配布データ出力
./.venv/bin/python novel-studio/scripts/build_audiobook.py

# ローカルWebスタジオ起動（微調整・辞書校正）
./.venv/bin/python novel-studio/run_studio.py
```
- 制作スタジオ：`http://localhost:8000`
- 読者ビュー：`http://localhost:8000/reader/`

ツールの詳細は [novel-studio/README.md](./novel-studio/README.md) を参照してください。
