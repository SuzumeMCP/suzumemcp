# SuzumeMCP 配布・リリースアーキテクチャ仕様（最終版）

（2026-12-27 確定・Workers 不要構成・2026-12-31 更新）

> この文書は SuzumeMCP の**配布・リリースアーキテクチャ**の確定仕様です。実装・配布・CI はこの仕様に従います。
> 設計・API の正本は `server/docs/`（互換性ルールは `server/docs/suzumemcp-compatibility.md`）、Org 共通規約は `.github/docs/`、Suzume Node Protocol（SNP）は `suzume-node-protocol` にあります。`suzumemcp` は総合案内と統合リリースの窓口を担います。

## 1. プロジェクト基本情報・命名規則

* **Organization名**: `SuzumeMCP`（ハイフンなし・パスカルケース統一）
* **統合リリース窓口リポジトリ**: `SuzumeMCP/suzumemcp`（小文字統一・総合案内と統合リリースの窓口）
* **公式エントリURL**: `https://suzumemcp.dttjp.com`
* **パッケージ / アプリ識別子**: `com.dttjp.suzumemcp`

## 2. リポジトリ構成（SuzumeMCP Organization配下）

* **`.github`**: Organizationトップ画面（`profile/README.md`）および全リポ共通のIssue/PRテンプレート。
* **`suzumemcp`**: 総合案内（README）・配布／リリースアーキテクチャ（この文書）・**安定版（Stable）および準安定版（PreRelease）の統合リリース窓口**（全バイナリ・`.deb`・`.rpm`・`.apk`・`.exe` の実体保管庫）。設計・API の正本は持たない。
* **`server`**: コアエンジン・共通プロトコル実装。設計・API・Profile 仕様は `server/docs/` に集約する。
* **`suzume-node-protocol`**: Suzume Node Protocol（現行 `v0.2.0`）の仕様書・機械可読スキーマの正本。
* **`console-web` / `console-cli`**: 管理コンソール（Console Profile クライアント）。WebUI / PWA と GUI 依存ゼロの `suzumectl`。将来 Android / iOS などのネイティブアプリを作る予定で、古いネイティブアプリのサポート期間は廃止告知から 6 か月以上。Console クライアントは接続時に `GET /api/v0/meta` で Server の `api_version`・`features` を確認する。
* **`nodes`**: 配布 Node の目次・レジストリ（`registry.json` / README 一覧）。
* **`node-<name>`**: 個別 Node リポジトリ。
* **`consoles`**: 管理コンソールのカタログ（`console-web` / `console-cli`・`registry.json`）。
* **`suzumemcp.github.io`**: LP兼ドキュメントサイト（素の静的 HTML を **GitHub Pages** にデプロイし、カスタムドメイン `suzumemcp.dttjp.com` のルート `/` に公開）。自動更新用JSON（`/update/*.json`）もここに配置。プロトコル概要ページは手編集で、仕様の正本は持たない。
* **`apt`**: Debian/Ubuntu系APTの**インデックス（`Packages.gz`, `InRelease`）と公開鍵のみ**を配信するリポジトリ（GitHub Pages 有効化により自動で `suzumemcp.dttjp.com/apt/` にマウント）。
* **`rpm`**: Fedora/RHEL系DNFの**インデックス（`repodata/`）と公開鍵のみ**を配信するリポジトリ（GitHub Pages 有効化により自動で `suzumemcp.dttjp.com/rpm/` にマウント）。
* **Homebrew tap / AUR**: それぞれ専用リポジトリ（`homebrew-tap` 等）および `aur.archlinux.org` にて管理。

## 3. GitHub Projects 運用設計

* **メインProject**: `suzumemcp`、`server`、`console-web`、`console-cli` のIssue/PRを1つのProjectに集約（ロードマップ／ボード／リポジトリ別テーブルのビュー分け）。
* **Node 管理**: `node-<name>` は原則「Node 専用Project」に分離。`server` の仕様変更に伴う追従タスク発生時のみ、メイン側の親Issue（Tracking Issue）から各 Node の追従Issueをサブタスクとして紐づける。
* **配布・Web系**: `suzumemcp.github.io` / `apt` / `rpm` は自動CI中心のためメイン開発ボードには混ぜず、個別Issueまたは別Projectで管理。

## 4. 3段階リリース階層ポリシー

1. **安定版（Stable）**
   * **公開場所**: `SuzumeMCP/suzumemcp` の通常 Release（例: `v1.0.0`）
   * **対象**: 全コンポーネントの整合性が取れた一般向け正式版。自動更新（Stable）・APT・DNF・AUR（安定版）の対象。
2. **準安定版（PreRelease）**
   * **公開場所**: `SuzumeMCP/suzumemcp` の Pre-release（例: `v1.1.0-rc.1`）
   * **対象**: 新機能テスト用の先行統合ビルド。自動更新（PreRelease）・APT・DNF・AUR（ベータ版）の対象。
3. **実験版・開発版（Alpha / Nightly）**
   * **公開場所**: `server` / `console-web` / `console-cli` など**各個別リポジトリの Releases**（例: `v1.1.0-alpha.1`）
   * **対象**: 単体コンポーネントの実験ビルド。自動更新やパッケージリポジトリには流さず手動ダウンロードのみ。

## 5. ホスティング＆配信ルーティング（GitHub Pages + Cloudflare プロキシ＆302・Workers不要）

`suzumemcp.dttjp.com` のDNS（CNAME）を `suzumemcp.github.io` に向けて **Cloudflare プロキシ（オレンジ雲）を有効化**（SSL/TLS モードは必ず **`Full (strict)`**）し、軽量ファイルは GitHub Pages（＋CFキャッシュ）、重いバイナリ・パッケージ実体はすべて `SuzumeMCP/suzumemcp` の Releases から配信する。

| パス構成 | 配信元・ルーティング仕様 |
| :--- | :--- |
| `suzumemcp.dttjp.com/` | **GitHub Pages**（`SuzumeMCP/suzumemcp.github.io` を `actions/deploy-pages` でデプロイ） |
| `suzumemcp.dttjp.com/update/stable.json`<br>`suzumemcp.dttjp.com/update/prerelease.json` | **GitHub Pages**（`suzumemcp.github.io` の `update/` にCIで自動生成して配置。JSON内のURLは GitHub Releases のバイナリ直リンクを指す） |
| `suzumemcp.dttjp.com/apt/dists/*`<br>`suzumemcp.dttjp.com/apt/gpg.key` | **GitHub Pages**（`SuzumeMCP/apt` の `Packages.gz` / `InRelease` と公開鍵のみ配信） |
| `suzumemcp.dttjp.com/apt/pool/*` | **Cloudflare Redirect Rule（302一時リダイレクト / 無料・無制限）** で GitHub Releases の `.deb` 実体へ転送<br>・一致条件: `suzumemcp.dttjp.com/apt/pool/*`<br>・転送先（302）: `https://github.com/SuzumeMCP/suzumemcp/releases/download/${1}` |
| `suzumemcp.dttjp.com/rpm/stable/repodata/*`<br>`suzumemcp.dttjp.com/rpm/prerelease/repodata/*`<br>`suzumemcp.dttjp.com/rpm/gpg.key` | **GitHub Pages**（`SuzumeMCP/rpm` の `repodata/` メタデータのみ配信。`createrepo_c --location-prefix` により `.rpm` 実体は GitHub Releases へ直リンクされるためリダイレクト不要） |

※重要: GitHub Releases へのリダイレクト・直リンク先には `releases/latest/` を使わず、必ずタグ名を含む `releases/download/<tag>/` を使用すること（PreRelease対応およびAPTのSHA256ハッシュ整合防止のため）。

※公開鍵 `gpg.key`（`https://suzumemcp.dttjp.com/apt/gpg.key`・`https://suzumemcp.dttjp.com/rpm/gpg.key`）とパッケージメタデータは、初回リリース公開時に `SuzumeMCP/apt`・`SuzumeMCP/rpm` の `gh-pages` ブランチへ配置する。それまでは未配置のため取得できない（2026-12-31 時点では HTTP 404）。

## 6. バイナリ内蔵自動更新の仕様

* **参照エンドポイント**:
  * 安定版チャンネル: `https://suzumemcp.dttjp.com/update/stable.json`
  * 準安定版チャンネル: `https://suzumemcp.dttjp.com/update/prerelease.json` および `stable.json` の両方を確認し、SemVer比較で新しい方を採用する（`rc` から正式版へ自動移行できるようにするため）。
* **JSONスキーマ仕様（`url` はすべて GitHub Releases のアセット直リンク）**:

```json
{
  "channel": "stable",
  "version": "1.0.0",
  "published_at": "2026-12-27T00:00:00Z",
  "release_notes_url": "https://github.com/SuzumeMCP/suzumemcp/releases/tag/v1.0.0",
  "assets": {
    "linux-amd64": {
      "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-linux-amd64",
      "sha256": "<SHA256_HASH>"
    },
    "linux-arm64": {
      "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-linux-arm64",
      "sha256": "<SHA256_HASH>"
    },
    "windows-amd64": {
      "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-windows-amd64.exe",
      "sha256": "<SHA256_HASH>"
    },
    "android": {
      "url": "https://github.com/SuzumeMCP/suzumemcp/releases/download/v1.0.0/suzumemcp-android.apk",
      "sha256": "<SHA256_HASH>"
    }
  }
}
```

## 7. パッケージマネージャ（APT / DNF / AUR）の2系統運用と実装注意点

* **APT（Debian / Ubuntu系）**:
  * `.deb` 本体は `SuzumeMCP/suzumemcp` の Releases にアップロードし、`SuzumeMCP/apt` の `gh-pages` には `Packages.gz` 等のインデックスと `gpg.key` のみ配置する。
  * ディストリビューション（スイート）を `stable` と `prerelease` に分け、`Release` / `InRelease` にGPG署名する。
  * **公開鍵の取得元**: 導入コマンドで `curl` を使う場合も `https://suzumemcp.dttjp.com/apt/gpg.key` を参照する（初回リリース後に配置）。Cloudflare の Bot Fight Mode は素の `curl` / `wget` に 403 を返すため、`/apt/gpg.key`（と `/rpm/gpg.key`）を Skip 対象にする。`apt` 本体（APT の User-Agent）は通過する。
  * `Packages` ファイル内の `Filename:` は `pool/<tag>/<debファイル名>` の相対パスで出力し、Cloudflareの302リダイレクト経由で GitHub Releases 上の `.deb` 実体を取得させる。
* **DNF / RPM（Fedora / RHEL系）**:
  * `.rpm` 本体は `SuzumeMCP/suzumemcp` の Releases にアップロードし、`SuzumeMCP/rpm` の `gh-pages` には `repodata/` メタデータと `gpg.key` のみ配置する。
  * **パッケージ本体へのGPG署名（必須）**: `gpgcheck=1` を有効にするため、Releasesにアップロードする前に必ず **`rpm --addsign <file>.rpm`（または `rpmsign --addsign`）で `.rpm` ファイル自体にGPG署名を埋め込む**こと。
  * **公開鍵の取得元**: `.repo` の `gpgkey=` は `https://suzumemcp.dttjp.com/rpm/gpg.key` を参照する（初回リリース後に配置）。Cloudflare の Bot Fight Mode は素の `curl` / `wget` に 403 を返すため、`/rpm/gpg.key`（と `/apt/gpg.key`）を Skip 対象にする。`dnf` / `librepo` の User-Agent は通過する。
  * **メタデータ生成**: `/stable/` と `/prerelease/` の2ディレクトリをそれぞれ `createrepo_c --location-prefix="https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>"` で生成し、`repodata/repomd.xml` にもGPG離脱署名（`repomd.xml.asc`）を付与する。
* **AUR（Arch Linux）**:
  * 安定版パッケージ: `suzumemcp-bin`
  * 準安定版パッケージ: `suzumemcp-beta-bin`（`provides=('suzumemcp')`, `conflicts=('suzumemcp')` を指定）
  * **バージョン表記変換ルール（重要）**: AURの `pkgver` 仕様上ハイフン（`-`）が使用できないため、Gitタグ（例: `v1.2.3-rc.4`）から先頭の `v` を除いた上で **ハイフンを除去（またはアンダースコア変換）して `pkgver=1.2.3rc.4`（または `1.2.3rc4`）** に変換する。
  * ダウンロードURL（`source`）側で元のGitタグを参照できるよう、`PKGBUILD` 内に `_tag="v1.2.3-rc.4"` のような専用変数を定義して `https://github.com/SuzumeMCP/suzumemcp/releases/download/${_tag}/...` を指すようにする。
  * リリース時の GitHub Actions から `PKGBUILD` と `.SRCINFO` の `_tag` / `pkgver` / `sha256sums` を自動更新してAURへpushする。

## 8. ライセンス・商標

* SuzumeMCP の全リポジトリ（`.github` / `suzumemcp` / `server` / `suzume-node-protocol` / `nodes` / `consoles` / `console-web` / `console-cli` / `suzumemcp.github.io` / `apt` / `rpm`）は **Apache License 2.0**（Copyright 2026 SuzumeMCP Contributors）で公開する。
* 商標および無断ホスティングサービスに関する注意（Apache License 2.0 第6条）は [`.github/TRADEMARK.md`](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) に定め、各リポジトリの [`NOTICE`](../NOTICE) から参照する。
* SuzumeMCP は **セルフホスト専用** であり、公式のクラウド版・ホスト版・SaaS 版は存在しない。
