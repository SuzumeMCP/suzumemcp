# API — Single Source of Truth

この `api/` ディレクトリは、SuzumeMCP の API 定義の **Single Source of Truth（唯一の正）** です。ここで管理する定義を各リポジトリ（`core` / `web` / 将来のクライアント・プラグイン向け SDK など）へ同期します。

## 置くファイル

| ファイル | 内容 |
| :--- | :--- |
| `api/openapi.yaml` | HTTP API（管理 API・更新情報・その他エンドポイント）の OpenAPI 3.x 定義 |
| `api/mcp-tools.json` | MCP ツール定義（ツール名・説明・入力スキーマ・出力スキーマ）の機械可読な一覧 |

> 初版の API 定義はまだ確定前のため、この README のみを置いています。定義が固まり次第、`openapi.yaml` と `mcp-tools.json` をこのディレクトリに追加します。

## 原則

1. **ここが正** — `core` / `web` などの実装やドキュメントは、この `api/` の定義を正として生成・同期されます。実装側を先に変えてここを放置しないでください。
2. **後方互換を壊さない** — 破壊的変更はバージョンを上げ、移行手順を Pull Request と `docs/architecture.md` に記載します。
3. **同期の仕組み** — `main` の更新を起点に CI で同期（生成物の Pull Request・検証）を行います。生成物を手で編集しないでください。
4. **シークレットを書かない** — 例やスキーマのデフォルト値にトークン・実在の URL 認証情報を含めないでください。
5. **名前の一貫性** — ツール名・フィールド名・エラーコードは `mcp-tools.json` と `openapi.yaml` で揃え、変更履歴は Pull Request で確認できるようにします。

## 変更の流れ

1. このリポジトリで Issue を起票（API 変更の背景・互換性への影響）
2. `api/openapi.yaml` / `api/mcp-tools.json` を更新する Pull Request を作成
3. レビュー・CI 通過後、メンテナーがマージ
4. 同期ワークフローが各リポジトリへ反映する

## 関連リンク

- アーキテクチャ仕様: [`../docs/architecture.md`](../docs/architecture.md)
- コントリビューションガイド: <https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md>
- ライセンス: Apache License 2.0（Copyright 2026 SuzumeMCP Contributors） — [`LICENSE`](../LICENSE)・[`NOTICE`](../NOTICE)。
- SuzumeMCP は **セルフホスト専用** です。公式のクラウド版・ホスト版・SaaS 版はありません。
