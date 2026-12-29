<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🏠 suzumemcp — Overview, architecture spec, API definitions, and the integrated release hub (Stable / PreRelease)</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🏠 This is the umbrella repository for **SuzumeMCP**: the project overview, specifications, and the **integrated release hub (Stable / PreRelease)**.
>
> ✨ *MCP, from any device.* — First release coming soon ♪

> 🚧 **SuzumeMCP is self-hosted only.** There is NO official cloud, hosted, or SaaS edition. See the "Self-hosted only" section below and [NOTICE](NOTICE) for the trademark terms.

## 🧭 Quick links

- 🌐 Official site: <https://suzumemcp.dttjp.com>
- ♡ Organization: <https://github.com/SuzumeMCP>
- 📚 Architecture spec: [`docs/architecture.md`](docs/architecture.md)
- 🗂️ API Single Source of Truth: [`api/README.md`](api/README.md)

## 🏠 Repository layout

| Repository | Role |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization profile (`profile/README.md`) and shared Issue / PR templates |
| 🏠 **`SuzumeMCP/suzumemcp`** (this repository) | Overview, specs, and integrated releases (the storage location for all binaries and `.deb` / `.rpm` / `.apk` / `.exe` artifacts) |
| 💎 [`SuzumeMCP/core`](https://github.com/SuzumeMCP/core) | Core engine and shared protocol implementation (Go planned) |
| 🫧 [`SuzumeMCP/web`](https://github.com/SuzumeMCP/web) | WebUI client |
| 🧸 [`SuzumeMCP/plugins`](https://github.com/SuzumeMCP/plugins) | Registry of official and community plugins (`registry.json`) |
| 🌐 [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/*.json`) |
| 🎀 [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT metadata (`Packages.gz`, `InRelease`) and public key (mounted at `/apt/`) |
| 🍬 [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM metadata (`repodata/`) and public key (mounted at `/rpm/`) |

> 📝 The `android` / `apple` / `browser` / `plugin-*` repositories will be added when development starts. Homebrew tap and AUR are managed in their own repositories / `aur.archlinux.org`.

## 🎁 Three-tier release policy

| Tier | Published where | Target | Distribution |
| :--- | :--- | :--- | :--- |
| **1. Stable** | Normal Releases of this repository (e.g. `v1.0.0`) | Official release with all components aligned | Auto-update (Stable) · APT (stable) · DNF (stable) · AUR (`suzumemcp-bin`) |
| **2. PreRelease** | Pre-releases of this repository (e.g. `v1.1.0-rc.1`) | Integrated preview builds for testing new features | Auto-update (PreRelease) · APT (prerelease) · DNF (prerelease) · AUR (`suzumemcp-beta-bin`) |
| **3. Alpha / Nightly** | Releases of each individual repository (e.g. `core` `v1.1.0-alpha.1`) | Experimental builds of a single component | Manual download only (never sent to auto-update or package repositories) |

> ⚠️ Redirects and direct links must never use `releases/latest/`; always use `releases/download/<tag>/` including the tag name (for PreRelease support and APT SHA256 hash consistency).

## 🌐 Distribution endpoints

| Path | Served by |
| :--- | :--- |
| `https://suzumemcp.dttjp.com/` | GitHub Pages (`SuzumeMCP/suzumemcp.github.io`) |
| `https://suzumemcp.dttjp.com/update/stable.json` | GitHub Pages (auto-update, Stable channel) |
| `https://suzumemcp.dttjp.com/update/prerelease.json` | GitHub Pages (auto-update, PreRelease channel) |
| `https://suzumemcp.dttjp.com/apt/dists/*`, `/apt/gpg.key` | GitHub Pages (`SuzumeMCP/apt`) |
| `https://suzumemcp.dttjp.com/apt/pool/*` | Cloudflare Redirect Rule (302) → `https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>/<file>` |
| `https://suzumemcp.dttjp.com/rpm/stable/repodata/*`, `/rpm/prerelease/repodata/*`, `/rpm/gpg.key` | GitHub Pages (`SuzumeMCP/rpm`) |

> 📌 **Current status (as of 2026-12-29):** the APT/RPM metadata and public keys (`gpg.key`) are placed on the `gh-pages` branches of `SuzumeMCP/apt` and `SuzumeMCP/rpm` when the first release is published. Nothing has been published yet, so `/apt/gpg.key`, `/rpm/gpg.key`, and their GitHub raw links do not resolve yet.

The `.deb` / `.rpm` artifacts themselves are stored in this repository's Releases. RPM metadata is generated with `createrepo_c --location-prefix` to link directly to Releases, and `.rpm` packages must be GPG-signed (`rpm --addsign`).

## 📦 Auto-update JSON schema

`https://suzumemcp.dttjp.com/update/stable.json` / `prerelease.json` have the following shape (every `url` is a direct GitHub Releases asset link):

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

A PreRelease channel client checks both `prerelease.json` and `stable.json` and adopts the newer one by SemVer comparison (so it can migrate automatically from an `rc` to the final release).

## 🗂️ Files in this repository

| Path | Contents |
| :--- | :--- |
| [`docs/architecture.md`](docs/architecture.md) | Confirmed specification of the project structure, releases, and distribution architecture |
| [`api/README.md`](api/README.md) | About `api/openapi.yaml` and `api/mcp-tools.json` (the API Single Source of Truth) |
| [`release-manifest.json`](release-manifest.json) | Template recording versions / channels / component SHAs for integrated releases |
| [`LICENSE`](LICENSE) | Apache License 2.0 (verbatim official English text) |
| [`NOTICE`](NOTICE) | Copyright notice and the Apache 2.0 §6 trademark / no-official-hosted-service notice |
| [`README.md`](README.md) | This file (English) |
| [`README.ja.md`](README.ja.md) | Japanese README (日本語) |

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [NOTICE](NOTICE).

## 🤝 Contributing

- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)
- [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md)
- [Security policy](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) (report vulnerabilities privately, not in Issues)
- [Code of Conduct](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
