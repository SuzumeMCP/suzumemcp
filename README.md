<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# suzumemcp

<p align="center"><b>🏠 suzumemcp — Umbrella repository: overview, release & distribution architecture, and the integrated release hub (Stable / PreRelease)</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🏠 **suzumemcp** is the umbrella repository for **SuzumeMCP**: the project overview, the release and distribution architecture, and the **integrated release hub (Stable / PreRelease)**.
>
> ✨ *MCP, from any device.*

> 🚧 **SuzumeMCP is self-hosted only.** There is NO official cloud, hosted, or SaaS edition. See the "Self-hosted only" section below and [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) for the trademark terms.

## 🧭 Quick links

- 🌐 Official site: <https://suzumemcp.dttjp.com>
- ♡ Organization: <https://github.com/SuzumeMCP>
- 📚 Architecture specifications: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs) (authoritative) · [`docs/architecture.md`](docs/architecture.md) (project structure, releases, distribution)
- 🧭 Compatibility rules: [`server/docs/suzumemcp-compatibility.md`](https://github.com/SuzumeMCP/server/blob/main/docs/suzumemcp-compatibility.md) · API definitions: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)
- 📡 Protocol: [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol)

## 🏠 Repository layout

| Repository | Role |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization profile (`profile/README.md`) and shared community health files, plus the organization conventions in `docs/` |
| 🏠 **`SuzumeMCP/suzumemcp`** (this repository) | Overview, release & distribution architecture (`docs/architecture.md`), and integrated releases (the storage location for all binaries and `.deb` / `.rpm` / `.apk` / `.exe` artifacts) |
| 💎 [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and the authoritative specifications in `docs/` |
| 📡 [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| 🧩 [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | Catalog registry of official and community Nodes (`registry.json`) |
| 🎛️ [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | Catalog of the administrative consoles — `console-web` and `console-cli` (`registry.json`) |
| 🫧 [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | Administrator WebUI / PWA (Console Profile) |
| ⌨️ [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| 🌐 [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/*.json`) |
| 🎀 [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT metadata (`Packages.gz`, `InRelease`) and public key (mounted at `/apt/`) |
| 🍬 [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM metadata (`repodata/`) and public key (mounted at `/rpm/`) |

## 🎁 Three-tier release policy

| Tier | Published where | Target | Distribution |
| :--- | :--- | :--- | :--- |
| **1. Stable** | Normal Releases of this repository (e.g. `v1.0.0`) | Official release with all components aligned | Auto-update (Stable) · APT (stable) · DNF (stable) · AUR (`suzumemcp-bin`) |
| **2. PreRelease** | Pre-releases of this repository (e.g. `v1.1.0-rc.1`) | Integrated preview builds for testing new features | Auto-update (PreRelease) · APT (prerelease) · DNF (prerelease) · AUR (`suzumemcp-beta-bin`) |
| **3. Alpha / Nightly** | Releases of each individual repository (e.g. `server` `v1.1.0-alpha.1`) | Experimental builds of a single component | Manual download only (never sent to auto-update or package repositories) |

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

The `.deb` / `.rpm` artifacts themselves are stored in this repository's Releases. APT/RPM metadata and public keys (`gpg.key`) are placed on the `gh-pages` branches of `SuzumeMCP/apt` and `SuzumeMCP/rpm`. RPM metadata is generated with `createrepo_c --location-prefix` to link directly to Releases, and `.rpm` packages must be GPG-signed (`rpm --addsign`).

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

A PreRelease channel client checks both `prerelease.json` and `stable.json` and adopts the newer one by SemVer comparison (so it can migrate automatically from an `rc` to the final release). The files are generated by CI when a Stable or PreRelease is published on this repository.

## 🗂️ Files in this repository

| Path | Contents |
| :--- | :--- |
| [`docs/architecture.md`](docs/architecture.md) | Release and distribution architecture (design & API source of truth: [`server/docs/`](https://github.com/SuzumeMCP/server/tree/main/docs)) |
| [`api/README.md`](api/README.md) | Pointer to `server/docs/` (API definitions now live in the `server` repository) |
| [`release-manifest.json`](release-manifest.json) | Manifest recording versions / channels / component SHAs for integrated releases |
| [`LICENSE`](LICENSE) | Apache License 2.0 (verbatim official English text) |
| [`NOTICE`](NOTICE) | Copyright notice and the Apache 2.0 §6 trademark / no-official-hosted-service notice |
| [`README.md`](README.md) | This file (English) |
| [`README.ja.md`](README.ja.md) | Japanese README (日本語) |
---

## 🐦 About SuzumeMCP

**SuzumeMCP** is an open-source, self-hosted MCP (Model Context Protocol) ecosystem — *MCP, from any device.* It brings together a single **Server**, the outbound-only **Suzume Node Protocol** (`v0.2.0`), the administrative **consoles**, and a catalog of **Nodes** that let any device or service join a Server safely.

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization profile and shared community health files (Issue / PR templates, security policy, contribution guide) |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and the specifications in `docs/` |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | Catalog registry of official and community Nodes (`registry.json`) |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | Catalog of the administrative consoles — `console-web` and `console-cli` |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | Administrator WebUI / PWA (Console Profile) |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repository: overview, release & distribution architecture, and integrated Stable / PreRelease releases |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/stable.json`, `/update/prerelease.json`) |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata and public key for Debian / Ubuntu (`/apt/`) |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata and public key for Fedora / RHEL (`/rpm/`) |

### 🌐 Distribution & documents

- Official site: <https://suzumemcp.dttjp.com> · Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- Auto-update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Package repositories: `https://suzumemcp.dttjp.com/apt/` (APT), `https://suzumemcp.dttjp.com/rpm/` (DNF/RPM)
- Shared conventions: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) · [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 Contributing

- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) (Apache License 2.0 + DCO sign-off)
- [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [Security policy](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) and [NOTICE](NOTICE).

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
