<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="PrairieSparks — Zero-Dependency Systems, AI Infrastructure &amp; Local-First Tools" src="./assets/banner-light.svg" width="100%" />
</picture>

<br />

<p>
  <a href="./README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

<p>
  <a href="https://prairiesparks.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-prairiesparks.github.io-38BDF8?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio Site" /></a>
  <a href="https://github.com/PrairieSparks?tab=repositories"><img src="https://img.shields.io/github/stars/PrairieSparks?affiliations=OWNER&style=for-the-badge&logo=github&label=TOTAL%20STARS&color=F59E0B" alt="Total Stars" /></a>
  <a href="https://github.com/PrairieSparks/minilsm/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/PrairieSparks/minilsm/ci.yml?style=for-the-badge&logo=rust&logoColor=white&label=MINILSM%20CI" alt="MiniLSM CI" /></a>
  <a href="https://github.com/PrairieSparks/llm-gateway/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/PrairieSparks/llm-gateway/ci.yml?style=for-the-badge&logo=node.js&logoColor=white&label=GATEWAY%20CI" alt="LLM Gateway CI" /></a>
  <a href="https://github.com/PrairieSparks/classics-from-scratch/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/PrairieSparks/classics-from-scratch/ci.yml?style=for-the-badge&logo=githubactions&logoColor=white&label=CLASSICS%20CI" alt="Classics CI" /></a>
</p>

</div>

---

## About

CS & systems developer crafting **zero-dependency storage engines**, **AI routing & MCP infrastructure**, and **local-first native desktop utilities**. Focused on leveraging language and OS primitives directly with verifiable benchmarks, clean boundaries, and automated CI.

---

## Featured Open-Source Projects (6 Flagship Repositories)

| Project | Stack | Highlights & Measured Results |
| :--- | :--- | :--- |
| [**minilsm**](https://github.com/PrairieSparks/minilsm) | `Rust 2024` · `0 Crates` · `LSM-Tree` | Zero-dependency pure Rust embedded KV storage engine: CRC32 rotating WAL, 4KB SSTables with positional `pread` (**13 µs** P50), double-hashing Bloom Filter (**56.9×** negative lookup speedup), K-way Leveled Compaction & live MVCC snapshots. |
| [**llm-gateway**](https://github.com/PrairieSparks/llm-gateway) | `Node.js 24` · `0 npm` · `node:sqlite` | Zero-dependency OpenAI-compatible multi-provider routing gateway: 429/5xx circuit breaker with hot-failover (**100% availability** under fault injection), line-buffered SSE streaming, LRU cache (**2,754 req/s**, **5.4 ms** P50), native SQLite budget ledger & XSS-safe live dashboard. |
| [**antigravity-hub**](https://github.com/PrairieSparks/antigravity-hub) | `Node.js 24` · `MCP App` · `SQLite FTS5` | Zero-runtime-dependency (no `node_modules`) modular control center: 6D context telemetry, cache-drop attribution, cross-session memory, local code review, and ecosystem governance. |
| [**flowlens**](https://github.com/PrairieSparks/flowlens) | `Rust` · `Tauri v2` · `React 19` · `ETW` | Windows local full-path network traffic monitor & real-time audit workbench: zero-driver native ETW capture, zero-UAC elevation, ~5 MB background footprint. |
| [**skills**](https://github.com/PrairieSparks/skills) | `Cross-Agent` · `MCP` · `PowerShell/Bash` | 14 portable, sanitized cross-agent Skills & zero-dep MCP kits for Antigravity, Claude Code, Codex, Cursor, and Gemini CLI with one-command installers and dual-OS zero-leak CI. |
| [**resetforge**](https://github.com/PrairieSparks/resetforge) | `Python` · `Agent Sandbox` · `DataFlow` | Resettable workspace sandbox & DataFlow-style long-horizon agent reasoning data synthesis engine (ModelScope AI Hackathon Tour 2027 Track 8). |

---

## Live Interactive Labs & From-Scratch Series

| Project | Live Link / Stack | Highlights |
| :--- | :--- | :--- |
| [**PrairieSparks.github.io**](https://github.com/PrairieSparks/PrairieSparks.github.io) | [🌐 Open Portfolio & Resume ↗](https://prairiesparks.github.io/) | Engineering portfolio hub, architecture field notes, and `@media print` A4 print-to-PDF bilingual resume. |
| [**cs-visual-lab**](https://github.com/PrairieSparks/cs-visual-lab) | [🎮 Launch Interactive Lab ↗](https://prairiesparks.github.io/cs-visual-lab/) | Zero-backend CS 408 simulators: TCP Reno/Tahoe congestion control, B+Tree splits, OS paging/Belady's anomaly & 5-node Raft fault injection. |
| [**codecity-3d**](https://github.com/PrairieSparks/codecity-3d) | [🌆 Launch CodeCity 3D ↗](https://prairiesparks.github.io/codecity-3d/) | Three.js + Squarified Treemap 3D neon codebase skyline with live GitHub Trees API scanning and zero-dep Node 24 Git hotspot CLI. |
| [**classics-from-scratch**](https://github.com/PrairieSparks/classics-from-scratch) | `Pure Rust` + `Pure Python` | 10 foundational CS & AI algorithms from scratch: Consistent Hashing, Prime Bloom Filter, Arena SkipList, Bitcask KV, 128B Lock-Free SPSC (`281.9M/s`), Raft Figure 2 (`907k/s`), BPE, RoPE KV-Cache, Autograd+AdamW & FlashAttention+LoRA (`64×`). |

---

## Zero-Dependency CLI Toolkit

| Tool | Stack | Highlights & Measured Throughput |
| :--- | :--- | :--- |
| [**logpulse**](https://github.com/PrairieSparks/logpulse) | `Rust 2024` · `0 Crates` | Single-pass Drain3 streaming log template miner, Z-score error spike detector & P50/P95/P99 latency profiler (**392,959 lines/s** / **43.4 MB/s**, Dual-OS CI ✓). |
| [**mcp-proxy**](https://github.com/PrairieSparks/mcp-proxy) | `Node.js 24` · `0 npm` | MCP JSON-RPC 2.0 stdio inspector, cycle-safe secret redactor, regression replayer & DNS-rebinding-hardened 127.0.0.1 Trace UI (**143,222 frames/s**, Dual-OS CI ✓). |
| [**sh-explain**](https://github.com/PrairieSparks/sh-explain) | `Rust 2024` · `0 Crates` | Cross-platform Shell & PowerShell static safety auditor & bilingual explainer with 25 rules, multi-hop pipeline analysis & `-EncodedCommand` UTF-16LE decoding (**247,720 cmds/s**). |
| [**git-archaeology**](https://github.com/PrairieSparks/git-archaeology) | `Rust 2024` · `0 Crates` | Zero-shell Git forensics CLI: repo/directory Bus Factor, Knowledge Silos, cross-dir co-change coupling, unified rename history & strict-CSP HTML reports (**673,725 commits/s**, Dual-OS CI ✓). |
| [**prompt-eval-lite**](https://github.com/PrairieSparks/prompt-eval-lite) | `Node.js 24` · `0 npm` · `node:sqlite` | Local-first LLM & Prompt regression eval harness: 9 deterministic graders (JSON Schema, Tool-Call, EN+CJK Token-F1, ReDoS-guarded Regex, SLAs), native `node:sqlite` A/B diff ledger & strict-CSP HTML reports (**120,212 cases/s**, Dual-OS CI ✓). |

---

## Focus Areas

- **Storage Engines & Systems Core** — From-scratch LSM-Trees, WAL crash recovery, MVCC snapshots, Raft consensus, and interactive CS fundamentals labs.
- **AI Routing & MCP Infrastructure** — Multi-provider failover gateways, portable skill ecosystems, MCP control planes, and security/sanitization gates.
- **Local-First Systems & Native Desktop** — Lightweight, privacy-preserving system observability and productivity tools built with Rust, Tauri v2, and SQLite.

---

## Engineering Principles

- **Zero Runtime Dependencies First** — Prefer native platform & runtime primitives (Rust `std`, Node.js 24 `node:sqlite`, Windows ETW) to minimize supply-chain risk.
- **Benchmarked & Audited** — Reproducible benchmarks, edge-case regression suites, and cross-platform GitHub Actions CI on every flagship repository.
- **Local-First & Reversible** — Clean external state boundaries, transparent plain-text configs, and lossless rollback.

---

## Core Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Systems, Storage & Desktop** | `Rust` · `Tauri v2` · `LSM-Tree / WAL / MVCC` · `Windows ETW / Win32` · `SQLite (FTS5 / WAL)` |
| **AI & Agent Infra** | `MCP (Model Context Protocol)` · `OpenAI Gateway / SSE` · `Python` · `PyTorch` · `Ollama / llama.cpp` |
| **Frontend & Visual** | `TypeScript` · `React 19` · `Vue 3` · `Canvas / WebGL2` · `Playwright` |
| **Runtime & Automation** | `Node.js 24+` · `PowerShell` · `Bash` · `GitHub Actions` |

---

<div align="center">
  Open to engineering collaboration &amp; feedback via <a href="https://github.com/PrairieSparks/minilsm/issues">GitHub Issues</a> · <a href="./README.md">切换至简体中文</a>
</div>
