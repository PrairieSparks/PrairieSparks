<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="PrairieSparks — 零依赖系统引擎、AI 基础设施与本地优先工具构建者" src="./assets/banner-light.svg" width="100%" />
</picture>

<br />

<p>
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./README.en.md">English</a>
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

## 关于我

专注 **系统内核与存储引擎**、**AI Agent 基础设施 / MCP Apps** 与 **本地优先（Local-First）系统工具** 的计算机方向开发者。偏爱用语言和操作系统原生能力解决真实工程痛点，坚持可验证基准、零冗余依赖与明文可审计架构。

---

## 代表作精选（6 大主力开源仓库）

| 项目 | 核心栈 | 工程亮点与实测指标 |
| :--- | :--- | :--- |
| [**minilsm**](https://github.com/PrairieSparks/minilsm) | `Rust 2024` · `0 Crates` · `LSM-Tree` | 零外部依赖纯 Rust 嵌入式 KV 存储引擎：CRC32 编号 WAL、4KB 分块 SSTable + 共享句柄定位 `pread`（P50 **13 µs**）、双哈希布隆过滤器（缺失键加速 **56.9×**）、K 路归并 Leveled Compaction 与活 MVCC 快照隔离。 |
| [**llm-gateway**](https://github.com/PrairieSparks/llm-gateway) | `Node.js 24` · `0 npm` · `node:sqlite` | 零依赖 OpenAI 兼容多模型智能路由网关：429/5xx 熔断与同请求无感热切（故障注入 **100% 可用率**）、真正流式 SSE 透传与客户端断开 `499` 中止、LRU 缓存（**2,754 req/s**，P50 **5.4 ms**）、原生 SQLite 预算账本与 XSS 安全实时监控台。 |
| [**antigravity-hub**](https://github.com/PrairieSparks/antigravity-hub) | `Node.js 24` · `MCP App` · `SQLite FTS5` | 零运行时依赖（无 `node_modules`）模块化控制中心：6 维上下文监控与 TPS/缓存击穿归因、跨会话记忆与交接胶囊、本地代码审查、生态治理与无损界面汉化。 |
| [**flowlens**](https://github.com/PrairieSparks/flowlens) | `Rust` · `Tauri v2` · `React 19` · `ETW` | Windows 本地全链路流量透视与实时审计工作台：零驱动原生 ETW 采集、免 UAC 自动提权、后台常驻内存低至 ~5 MB。 |
| [**skills**](https://github.com/PrairieSparks/skills) | `Cross-Agent` · `MCP` · `PowerShell/Bash` | 面向 Antigravity / Claude Code / Codex / Cursor / Gemini CLI 的 14 项脱敏跨 Agent 技能与零依赖 MCP 套件：一键软链安装 + Linux/Windows 双端零泄密 CI 门禁。 |
| [**resetforge**](https://github.com/PrairieSparks/resetforge) | `Python` · `Agent Sandbox` · `DataFlow` | 可重置工作区沙盒与长程 Agent 推理数据合成引擎（ModelScope AI Hackathon Tour 2027 Track 8）。 |

---

## 在线交互实验站与长期连载内功仓

| 项目 | 在线直达 / 定位 | 核心内容 |
| :--- | :--- | :--- |
| [**PrairieSparks.github.io**](https://github.com/PrairieSparks/PrairieSparks.github.io) | [🌐 访问官网与在线简历 ↗](https://prairiesparks.github.io/) | 个人技术作品集总站 + 硬核架构复盘专栏 + `@media print` 一键导出纯净白底黑字 A4 PDF 双语简历。 |
| [**cs-visual-lab**](https://github.com/PrairieSparks/cs-visual-lab) | [🎮 在线运行实验站 ↗](https://prairiesparks.github.io/cs-visual-lab/) | 零后端 CS 408 交互式原理仿真：TCP Reno/Tahoe 拥塞控制、B+Tree 分裂、OS 页面置换与 Belady 异常、5 节点 Raft 分区容错。 |
| [**codecity-3d**](https://github.com/PrairieSparks/codecity-3d) | [🌆 在线生成 3D 代码城 ↗](https://prairiesparks.github.io/codecity-3d/) | Three.js + Squarified Treemap 3D 霓虹代码城市生成器，支持浏览器直扫 GitHub 仓库与本地零依赖 Node 24 CLI 提取 Git 热点。 |
| [**classics-from-scratch**](https://github.com/PrairieSparks/classics-from-scratch) | `Pure Rust` + `Pure Python` | 10 大经典 CS/AI 算法零依赖单文件复现（一致性哈希、质数布隆、无 `unsafe` 跳表、Bitcask KV、128B 无锁 SPSC `281.9M msgs/s`、Raft Figure 2 `907k/s`、字节级 BPE、RoPE KV-Cache、Autograd+AdamW、FlashAttention+LoRA `64×`）。 |

---

## 极客零依赖 CLI 工具矩阵（Zero-Dep CLI Suite）

| 工具 | 核心栈 | 实测能力与定位 |
| :--- | :--- | :--- |
| [**logpulse**](https://github.com/PrairieSparks/logpulse) | `Rust 2024` · `0 Crates` | 单遍流式 Drain3 日志模板聚类、Z-score 错误突刺检测与 P50/P95/P99 延迟剖析（实测 **392,959 lines/s** / **43.4 MB/s**，Linux+Windows CI ✓）。 |
| [**mcp-proxy**](https://github.com/PrairieSparks/mcp-proxy) | `Node.js 24` · `0 npm` | MCP JSON-RPC 2.0 stdio 透明抓包、循环安全密钥脱敏、回归重放与防 DNS 重绑定 127.0.0.1 实时 Trace UI（实测 **143,222 frames/s**，Linux+Windows CI ✓）。 |
| [**sh-explain**](https://github.com/PrairieSparks/sh-explain) | `Rust 2024` · `0 Crates` | 跨平台 Shell / PowerShell 防手滑静态安全审计与中英双语命令解释器：25 类规则（含多跳管道、`-EncodedCommand` 静态解码与截断告警），实测 **247,720 cmds/s**。 |
| [**git-archaeology**](https://github.com/PrairieSparks/git-archaeology) | `Rust 2024` · `0 Crates` | 零壳流式 Git 仓库法医剖析器：Bus Factor 巴士因子、知识孤岛、跨目录隐式共变耦合矩阵、重命名历史贯通与严格 CSP 静态 HTML 报告（实测 **673,725 commits/s**，Linux+Windows CI ✓）。 |
| [**prompt-eval-lite**](https://github.com/PrairieSparks/prompt-eval-lite) | `Node.js 24` · `0 npm` · `node:sqlite` | 本地优先 LLM / Prompt 回归评测与 A/B Diff 套件：9 种确定性断言（JSON Schema / Tool-Call / EN+CJK Token-F1 / ReDoS 防护正则 / SLA）、SQLite 历史账本与严格 CSP 静态 HTML 报告（实测 **120,212 cases/s**，Linux+Windows CI ✓）。 |

---

## 当前深耕方向

- **底层存储与分布式系统** — 从零手写 LSM-Tree、MVCC、WAL 崩溃恢复、Raft 共识与网络拥塞控制等经典 CS 内核与可视化实验室。
- **AI Agent 路由与 MCP 基础设施** — 多模型容灾路由网关、跨 Agent 可移植技能体系、MCP 控制面与脱敏安全门禁。
- **本地优先系统与原生桌面应用** — 基于 Rust + Tauri v2 + SQLite 打造轻量、低占用、隐私数据不出本机的系统透视与效率工具。

---

## 工程原则

- **零运行时依赖优先（Zero Runtime Dependencies）**：优先发掘语言和操作系统原生能力（Rust `std`、Node.js 24 内置 `node:sqlite`、Windows ETW），降低供应链风险。
- **实测驱动与双审把关（Benchmarked & Audited）**：每个核心项目均附真实复现压测、自动化集成测试与双端 GitHub Actions CI。
- **本地优先与可回滚（Local-First & Reversible）**：状态持久化清晰边界、不污染业务仓库，关键变更支持安全回退。

---

## 技术栈

| 领域 | 常用技术 |
| :--- | :--- |
| **系统、存储与桌面** | `Rust` · `Tauri v2` · `LSM-Tree / WAL / MVCC` · `Windows ETW / Win32` · `SQLite (FTS5 / WAL)` |
| **AI 与 Agent 工程** | `MCP (Model Context Protocol)` · `OpenAI Gateway / SSE` · `Python` · `PyTorch` · `Ollama / llama.cpp` |
| **前端与交互可视化** | `TypeScript` · `React 19` · `Vue 3` · `Canvas / WebGL2` · `Playwright` |
| **运行时与自动化** | `Node.js 24+` · `PowerShell` · `Bash` · `GitHub Actions` |

---

<div align="center">
  欢迎通过任意仓库的 <a href="https://github.com/PrairieSparks/minilsm/issues">Issues</a> 交流技术方案与合作 · <a href="./README.en.md">Switch to English</a>
</div>
