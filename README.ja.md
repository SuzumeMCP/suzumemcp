<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# suzumemcp

<p align="center"><b>🏠 suzumemcp — 総合案内・リリース／配布アーキテクチャ・統合リリース窓口（Stable / PreRelease）</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🏠 **suzumemcp** は **SuzumeMCP** の umbrella リポジトリです。プロジェクトの総合案内、リリース・配布アーキテクチャ、そして **統合リリース窓口（Stable / PreRelease）** を担います。
>
> ✨ *MCP を、どの端末からでも。*

> 🚧 **SuzumeMCP はセルフホスト専用です。** 公式のクラウド版・ホスト版・SaaS 版は存在しません。下の「セルフホスト専用」の節と [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) の商標方針を見てね。

## 🧭 クイックリンク

- 🌐 公式サイト: <https://suzumemcp.dttjp.com>
- ♡ Organization: <https://github.com/SuzumeMCP>
- 📚 アーキテクチャ仕様: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)（正本）・ [`docs/architecture.md`](docs/architecture.md)（プロジェクト構成・リリース・配布）
- 🧭 互換性ルール: [`server/docs/suzumemcp-compatibility.md`](https://github.com/SuzumeMCP/server/blob/main/docs/suzumemcp-compatibility.md) ・ API 定義: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)
- 📡 プロトコル: [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol)

## 🏠 リポジトリ構成

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Org プロフィール（`profile/README.md`）、全リポジトリ共通のコミュニティファイル、`docs/` の共通規約 |
| 🏠 **`SuzumeMCP/suzumemcp`**（このリポジトリ） | 総合案内・配布／リリースアーキテクチャ（`docs/architecture.md`）・統合リリース（全バイナリ・`.deb`・`.rpm`・`.apk`・`.exe` の実体保管庫） |
| 💎 [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| 📡 [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| 🧩 [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| 🎛️ [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli`（`registry.json`） |
| 🫧 [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| ⌨️ [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| 🌐 [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/*.json`） |
| 🎀 [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT のメタデータ（`Packages.gz`, `InRelease`）と公開鍵（`/apt/` にマウント） |
| 🍬 [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM のメタデータ（`repodata/`）と公開鍵（`/rpm/` にマウント） |

## 🎁 3段階リリース階層ポリシー

| 階層 | 公開場所 | 対象 | 配布 |
| :--- | :--- | :--- | :--- |
| **1. 安定版（Stable）** | このリポジトリの通常 Release（例: `v1.0.0`） | 全コンポーネントの整合性が取れた一般向け正式版 | 自動更新（Stable）・APT（stable）・DNF（stable）・AUR（`suzumemcp-bin`） |
| **2. 準安定版（PreRelease）** | このリポジトリの Pre-release（例: `v1.1.0-rc.1`） | 新機能テスト用の先行統合ビルド | 自動更新（PreRelease）・APT（prerelease）・DNF（prerelease）・AUR（`suzumemcp-beta-bin`） |
| **3. 実験版・開発版（Alpha / Nightly）** | 各個別リポジトリの Releases（例: `server` の `v1.1.0-alpha.1`） | 単体コンポーネントの実験ビルド | 手動ダウンロードのみ（自動更新・パッケージリポジトリには流さない） |

> ⚠️ リダイレクト・直リンク先には `releases/latest/` を使わず、必ずタグ名を含む `releases/download/<tag>/` を使用します（PreRelease 対応および APT の SHA256 ハッシュ整合のため）。

## 🌐 配布エンドポイント

| パス | 配信元 |
| :--- | :--- |
| `https://suzumemcp.dttjp.com/` | GitHub Pages（`SuzumeMCP/suzumemcp.github.io`） |
| `https://suzumemcp.dttjp.com/update/stable.json` | GitHub Pages（自動更新・Stable チャンネル） |
| `https://suzumemcp.dttjp.com/update/prerelease.json` | GitHub Pages（自動更新・PreRelease チャンネル） |
| `https://suzumemcp.dttjp.com/apt/dists/*`, `/apt/gpg.key` | GitHub Pages（`SuzumeMCP/apt`） |
| `https://suzumemcp.dttjp.com/apt/pool/*` | Cloudflare Redirect Rule（302）→ `https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>/<file>` |
| `https://suzumemcp.dttjp.com/rpm/stable/repodata/*`, `/rpm/prerelease/repodata/*`, `/rpm/gpg.key` | GitHub Pages（`SuzumeMCP/rpm`） |

`.deb` / `.rpm` の実体はこのリポジトリの Releases に置きます。APT/RPM のメタデータと公開鍵（`gpg.key`）は `SuzumeMCP/apt`・`SuzumeMCP/rpm` の `gh-pages` ブランチに配置します。RPM は `createrepo_c --location-prefix` により Releases を直リンクし、`.rpm` パッケージ本体への GPG 署名（`rpm --addsign`）を必須とします。

## 📦 自動更新 JSON のスキーマ

`https://suzumemcp.dttjp.com/update/stable.json` / `prerelease.json` は次の形です（`url` はすべて GitHub Releases のアセット直リンク）:

```json
{
  "channel": "stable",
  "version": "1.0.0",
  "published_at": "2026-12-27T00:00:00Z",
  "release_notes_url": "https://github.com/SuzumeMCP/suzumemcp/releases/tag/v1.0.0",
  "assets": {
    "linux-amd64": { "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-linux-amd64", "sha256": "<SHA256_HASH>" },
    "linux-arm64": { "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-linux-arm64", "sha256": "<SHA256_HASH>" },
    "windows-amd64": { "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-windows-amd64.exe", "sha256": "<SHA256_HASH>" },
    "android": { "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-android.apk", "sha256": "<SHA256_HASH>" }
  }
}
```

PreRelease チャンネルのクライアントは `prerelease.json` と `stable.json` の両方を確認し、SemVer 比較で新しい方を採用します（`rc` から正式版へ自動移行できるようにするため）。これらのファイルは、このリポジトリで Stable / PreRelease が公開されたときに CI が生成します。

## 🗂️ このリポジトリのファイル

| パス | 内容 |
| :--- | :--- |
| [`docs/architecture.md`](docs/architecture.md) | 配布・リリースアーキテクチャ（設計・API の正本は [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)） |
| [`api/README.md`](api/README.md) | `server/docs/` へのポインタ（API 定義は `server` リポジトリへ移転） |
| [`release-manifest.json`](release-manifest.json) | 統合リリース時のバージョン／チャンネル／コンポーネント SHA を記録するマニフェスト |
| [`LICENSE`](LICENSE) | Apache License 2.0（公式の英語原文そのまま） |
| [`NOTICE`](NOTICE) | 著作権表示と、Apache License 2.0 第6条に基づく商標・無断ホスティングサービスに関する注意 |
| [`README.md`](README.md) | 英語版 README（English） |
| [`README.ja.md`](README.ja.md) | このファイル（日本語） |
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
