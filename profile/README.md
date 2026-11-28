# LYCO Team (`lyco-team`)

**Pure-Rust · AI-Native · Zero-Trust Open Source Engineering**

We build fast, verifiable, MIT/Apache-2.0 developer tools, AI infrastructure, and cross-platform applications where **one schema drives CLI, TUI, Web, and MCP** — designed for both humans and AI agents.

---

## Flagship Repositories

### 1. Core Framework & Infrastructure
| Repository | Stack | Highlights |
| :--- | :---: | :--- |
| [**`lilyco`**](https://github.com/lyco-team/lilyco) | Rust / Python | Derive **CLI / TUI / Web / MCP** from a single struct — AI-callable by default across Windows, Linux, and Android. |
| [**`lilyco-safe`**](https://github.com/lyco-team/lilyco-safe) | Rust + React 19 | **100% MIT** zero-trust Rust AI API gateway (`lilyco-relay`) with dual-wallet ledger isolation, risk control, and OpenAI / Anthropic / Gemini / OpenRouter parity. |
| [**`lilyco-crypto`**](https://github.com/lyco-team/lilyco-crypto) | Rust (`no_std`) | Zero-dependency `no_std` cryptographic primitives (SHA-256, HMAC, constant-time compare, keygen) for bare-metal & WASM. |
| [**`lilyco-dylib`**](https://github.com/lyco-team/lilyco-dylib) | Rust / Shell | Shared Rust debug `.so` + `mold` + zstd build cache for 2–5s incremental builds. |
| [**`ui-spec`**](https://github.com/lyco-team/ui-spec) | CSS / Spec | Lint-enforceable `DESIGN.md` design system specification. |

### 2. AI Engineering Methodology & Skills
| Repository | Highlights |
| :--- | :--- |
| [**`lyco-skill`**](https://github.com/lyco-team/lyco-skill) | Pre-coding feasibility & build-vs-buy scouting skill for AI coding agents — stop reinventing 80% of wheels. |
| [**`lyco_dev`**](https://github.com/lyco-team/lyco_dev) | Production Rust & full-stack engineering standard: Rule of 4, zero-trust typed APIs, TOML config/i18n, and modular deployment. |

### 3. AI-Native Developer & Media Tools
| Repository | Stack | Highlights |
| :--- | :---: | :--- |
| [**`stemscan`**](https://github.com/lyco-team/stemscan) | Rust | Detect instrumental (BGM) vs vocals with UVR stem separation + 100ms frame energy analysis (CLI / TUI / Web / MCP). |
| [**`lycodl`**](https://github.com/lyco-team/lycodl) | Rust + Web | Multi-platform video downloader combining `yt-dlp` core, `lilyco` CLI/MCP, and a `shadcn/ui` Web console. |
| [**`lyblive`**](https://github.com/lyco-team/lyblive) | Rust + Web | Cross-platform, AI-ready Bilibili live assistant. |
| [**`lyco-fingerprint-browser`**](https://github.com/lyco-team/lyco-fingerprint-browser) | TypeScript | MIT multi-profile Chromium workspace manager for developers & AI agents. |
| [**`afdian-cli`**](https://github.com/lyco-team/afdian-cli) | Rust | Typed Afdian Open API client & CLI/TUI/Web/MCP bridge. |
| [**`ai-session-export`**](https://github.com/lyco-team/ai-session-export) | Rust | Local read-only AI coding session exporter with CLI/MCP & Web UI. |

---

## Engineering Principles
- **Zero-Trust Typed Boundaries**: Strong compile-time contracts across backend, frontend, and MCP tools.
- **Commercial-Clean Licensing**: MIT / Apache-2.0 preferred across all core libraries and services.
- **Modular & Fast**: Fine-grained crates, externalized TOML config/i18n, and real E2E verification.
