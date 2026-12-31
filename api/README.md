# API 定義の移転先（ポインタ）

この `api/` ディレクトリに置いていた API 定義は、`server` リポジトリの [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs) に移りました。ここには定義ファイルはありません。

- **設計・API の正本**: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)（`suzumemcp-spec-v0.1.md`・`suzumemcp-spec-oauth-and-files.md`・`suzumemcp-errors-draft.md`・`suzumemcp-profile-schema-draft.json` など）
- **Console API の定義**（`openapi-console.yaml`・SSE イベント定義）は `server` に置きます（専用リポジトリは作りません）。
- **互換性ルール**: [`server/docs/suzumemcp-compatibility.md`](https://github.com/SuzumeMCP/server/blob/main/docs/suzumemcp-compatibility.md)
- **配布・リリースアーキテクチャ**: [`../docs/architecture.md`](../docs/architecture.md)
- コントリビューションガイド: <https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md>
- ライセンス: Apache License 2.0（Copyright 2026 SuzumeMCP Contributors） — [`LICENSE`](../LICENSE)・[`NOTICE`](../NOTICE)・[`TRADEMARK.md`](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md)
- SuzumeMCP は **セルフホスト専用** です。公式のクラウド版・ホスト版・SaaS 版はありません。
