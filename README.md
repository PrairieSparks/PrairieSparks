<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="PrairieSparks — AI Agent Tooling, Local-First Systems & Native Desktop" src="./assets/banner-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://github.com/PrairieSparks?tab=repositories"><img src="https://img.shields.io/github/stars/PrairieSparks?affiliations=OWNER&style=flat-square&logo=github&label=Total%20Stars&color=f59e0b" alt="Total Stars" /></a>
  <a href="https://github.com/PrairieSparks?tab=followers"><img src="https://img.shields.io/github/followers/PrairieSparks?style=flat-square&logo=github&label=Followers&color=0284c7" alt="Followers" /></a>
  <a href="https://github.com/PrairieSparks/skills"><img src="https://img.shields.io/github/actions/workflow/status/PrairieSparks/skills/ci.yml?style=flat-square&label=Skills%20CI" alt="Skills CI" /></a>
</p>

专注 **AI Agent 工具链**、**MCP Apps**、**本地优先（Local-First）系统工具**与**模型工程实践**的计算机方向开发者。  
CS & systems builder crafting **zero-dependency developer tools**, **MCP apps**, **native desktop utilities**, and **portable AI agent workflows**.

---

## Featured Open-Source Projects / 代表作精选

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [**antigravity-hub**](https://github.com/PrairieSparks/antigravity-hub) | `Node.js 24` · `MCP App` · `SQLite FTS5` | 零运行时依赖（无 `node_modules`）模块化控制中心：6 维上下文监控与 TPS/缓存击穿归因、跨会话记忆与交接胶囊、本地代码审查、生态治理与无损界面汉化。 |
| [**flowlens**](https://github.com/PrairieSparks/flowlens) | `Rust` · `Tauri v2` · `React 19` · `ETW` | Windows 本地全链路流量透视与实时审计工作台：零驱动原生 ETW 采集、免 UAC 自动提权、后台常驻内存低至 ~5 MB。 |
| [**skills**](https://github.com/PrairieSparks/skills) | `Cross-Agent` · `MCP` · `PowerShell/Bash` | 面向 Antigravity / Claude Code / Codex / Cursor / Gemini CLI 的脱敏自定义技能与 MCP 套件仓：一键软链分发 + GitHub Actions 零泄密门禁。 |
| [**resetforge**](https://github.com/PrairieSparks/resetforge) | `Python` · `Agent Sandbox` · `DataFlow` | 可重置工作区沙盒与长程 Agent 推理数据合成引擎（ModelScope AI Hackathon Tour 2027 Track 8）。 |

---

## Focus Areas / 当前深耕方向

- **AI Agent Tooling & MCP Infrastructure** — 构建可审计、跨 Agent 可移植的技能体系、MCP 控制面与自动化回归评测工具链。
- **Local-First Systems & Native Desktop** — 基于 Rust + Tauri v2 + SQLite 打造轻量、低占用、隐私数据留在本地的系统监控与效率软件。
- **Model Fine-Tuning & Evaluation** — 围绕小参数模型做 QLoRA / RLVR 定向微调、端侧量化压测（TTFT / tok/s / 精度回归）与可复现评测基准。

---

## Engineering Principles / 工程原则

- **Zero Runtime Dependencies First** — 优先挖掘语言与操作系统原生能力（Node.js 24 内置模块、Windows ETW、SQLite FTS5），降低供应链风险与部署门槛。
- **Local-First & Non-Intrusive** — 用户数据与缓存严格留在本地外部目录，绝不静默污染业务代码仓库。
- **Transparent & Reversible** — 配置、脱敏规则与系统变更全明文可审计，关键流程自带干跑验证（`--dry-run`）与一键无损回滚。

---

## Core Tech Stack / 技术栈

| Domain | Technologies |
| :--- | :--- |
| **Systems & Desktop** | `Rust` · `Tauri v2` · `Windows ETW / Win32` · `SQLite (FTS5)` · `WebView2` |
| **AI & Agent Infra** | `MCP (Model Context Protocol)` · `Python` · `PyTorch` · `Colab GPU / QLoRA` · `Ollama / llama.cpp` |
| **Frontend & Visual** | `TypeScript` · `React 19` · `Vue 3` · `WebGL2` · `Playwright` |
| **Runtime & Automation** | `Node.js 24+` · `PowerShell` · `Bash` · `GitHub Actions` |

---

## Contact / 交流与合作

欢迎通过任意项目的 [Issues](https://github.com/PrairieSparks/antigravity-hub/issues) / Discussions 交流技术方案或反馈问题。  
Always open to discussing systems engineering, MCP tooling, and CS projects — feel free to open an Issue or reach out via GitHub.
