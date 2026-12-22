# LYCO Team (`Lyco-team`)

从deepseek R1, opus 4.6,GPT 6.3 astra!
让改变不只是代码，
让世界科技进化，
让空闲的时间回到人类手上，
让人不再为了吃饭奔波，让人不再从事艰苦，枯燥的工作。
这次拥有AI力量的，不是属于任何一个私有的个人，
我们鼓励token投入到更加富有效益和未来的地方！
**Pure-Rust · AI-Native · Zero-Trust Open Source Engineering**

> **Token 2 Anything** — Build AI-native software and bring existing apps & games into the AI era, where **one schema drives CLI, TUI, OpenAPI 3.1 / OpenUI, and MCP**.

---

## Flagship Repositories

### 1. Core Framework & Design System
| Repository | Stack | Highlights |
| :--- | :---: | :--- |
| [**`lilyco`**](https://github.com/Lyco-team/lilyco) | Rust | Universal AI-era software framework: `lilyco-core` + `rapid-server` (OpenAPI 3.1, Scalar `/docs`, OpenUI Lang, Zstd/Brotli/Gzip, WebP negotiation, HTTP/3 QUIC) + CLI / TUI / MCP. |
| [**`lilyco-ui`**](https://github.com/Lyco-team/lilyco-ui) | React 19 + Tailwind v4 / Rust | Published on npm as [`@lyco-team/lilyco-ui`](https://www.npmjs.com/package/@lyco-team/lilyco-ui) ([Live Showcase](https://lyco-team.github.io/lilyco-ui/)): `MetallicPassCard`, `ResponsiveCheckoutModal`, `EntitlementMatrix`, motion primitives & desktop UI crates. |
| [**`lilyco-relay`**](https://github.com/Lyco-team/lilyco-relay) | Rust + React 19 | **100% MIT** zero-trust Rust AI API gateway with dual-wallet ledger isolation, risk control, MCP, and OpenAI / Anthropic / Gemini / OpenRouter parity. |
| [**`lilyco-game`**](https://github.com/Lyco-team/lilyco-game) | Rust | Lilyco CLI, MCP, and Web console for authorized local RPG Maker game automation & inspection. |
| [**`lilyco-apk`**](https://github.com/Lyco-team/lilyco-apk) | Rust (`no_std`) | Zero-JDK / Zero-Gradle pure-Rust Android APK scaffold with loopback OpenAPI serve + WebView. |

### 2. AI Engineering Methodology & Skills
| Repository | Highlights |
| :--- | :--- |
| [**`lyco-skill`**](https://github.com/Lyco-team/lyco-skill) | Pre-coding feasibility & build-vs-buy scouting skill for AI coding agents — stop reinventing 80% of wheels. |
| [**`lyco_dev`**](https://github.com/Lyco-team/lyco_dev) | Production Rust & full-stack engineering standard: Rule of 4, zero-trust typed APIs, TOML config/i18n, and modular deployment. |
| [**`mpkg-registry`**](https://github.com/Lyco-team/mpkg-registry) | Content-addressed memory package registry — learn once, reuse across all AI agents. |
| [**`awesome-rust`**](https://github.com/Lyco-team/awesome-rust) | Data-driven curated Rust crate catalog audited against `crates.io` 90-day downloads, licenses, platform matrices & real-world pitfalls. |
| [**`lilyco-intel`**](https://github.com/Lyco-team/lilyco-intel) | AI-native high-value intelligence & multi-source search engine (`crates.io` / GitHub / npm / Markdown → `lilyco-search` + 6-signal value ranking + MCP stdio). |

### 3. AI-Native Apps & Bridges
| Repository | Stack | Highlights |
| :--- | :---: | :--- |
| [**`lyblive`**](https://github.com/Lyco-team/lyblive) | Rust + React | Cross-platform, AI-ready Bilibili live assistant built on `lilyco` + `shadcn/ui`. |
| [**`lycodl`**](https://github.com/Lyco-team/lycodl) | Rust + Web | Multi-platform video downloader combining `yt-dlp` core, `lilyco` CLI/MCP, and Web console. |
| [**`lyco_music`**](https://github.com/Lyco-team/lyco_music) | Vue 3 + Tailwind | NetEase-style desktop music player built via GitHub Actions. |
| [**`lycomc`**](https://github.com/Lyco-team/lycomc) | Rust + Web | Web-first Minecraft launcher with `lilyco` + `shadcn/ui`. |
| [**`ai-session-export`**](https://github.com/Lyco-team/ai-session-export) | Rust | Local read-only AI coding session exporter with Lilyco CLI/MCP & Web UI. |

---

## Engineering Principles
- **Zero-Trust Typed Boundaries**: Strong compile-time contracts across backend, frontend (`openapi-typescript`), and MCP tools.
- **Dogfooding & Speed by Default**: Built-in OpenAPI 3.1, OpenUI Lang, Zstd/Brotli/Gzip, WebP negotiation, and HTTP/3 QUIC edge readiness.
- **Commercial-Clean Licensing**: MIT / Apache-2.0 preferred across all core libraries and services.
