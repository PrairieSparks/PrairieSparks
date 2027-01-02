<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="PrairieSparks — AI Agent 工具链、MCP Apps 与本地优先系统构建者" src="./assets/banner-light.svg" width="100%" />
</picture>

<br />

<p>
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./README.en.md">English</a>
</p>

<p>
  <a href="https://github.com/PrairieSparks?tab=repositories"><img src="https://img.shields.io/github/stars/PrairieSparks?affiliations=OWNER&style=for-the-badge&logo=github&label=TOTAL%20STARS&color=F59E0B" alt="Total Stars" /></a>
  <a href="https://github.com/PrairieSparks?tab=followers"><img src="https://img.shields.io/github/followers/PrairieSparks?style=for-the-badge&logo=github&label=FOLLOWERS&color=0284C7" alt="Followers" /></a>
  <a href="https://github.com/PrairieSparks/skills"><img src="https://img.shields.io/github/actions/workflow/status/PrairieSparks/skills/ci.yml?style=for-the-badge&logo=githubactions&logoColor=white&label=SKILLS%20CI" alt="Skills CI" /></a>
</p>

</div>

---

## 关于我

专注 **AI Agent 工具链**、**MCP Apps**、**本地优先（Local-First）系统工具**与**模型微调/评测工程**的计算机方向开发者。偏爱用语言与平台原生能力解决真实工作流痛点，拒绝臃肿依赖与黑盒魔法。

---

## 代表作精选

| 项目 | 核心栈 | 工程亮点 |
| :--- | :--- | :--- |
| [**antigravity-hub**](https://github.com/PrairieSparks/antigravity-hub) | `Node.js 24` · `MCP App` · `SQLite FTS5` | 零运行时依赖（无 `node_modules`）模块化控制中心：6 维上下文监控与 TPS/缓存击穿归因、跨会话记忆与交接胶囊、本地代码审查、生态治理与无损界面汉化。 |
| [**flowlens**](https://github.com/PrairieSparks/flowlens) | `Rust` · `Tauri v2` · `React 19` · `ETW` | Windows 本地全链路流量透视与实时审计工作台：零驱动原生 ETW 采集、免 UAC 自动提权、后台常驻内存低至 ~5 MB。 |
| [**skills**](https://github.com/PrairieSparks/skills) | `Cross-Agent` · `MCP` · `PowerShell/Bash` | 面向 Antigravity / Claude Code / Codex / Cursor / Gemini CLI 的脱敏自定义技能与 MCP 套件仓：一键软链分发 + 双端零泄密 CI 门禁。 |
| [**resetforge**](https://github.com/PrairieSparks/resetforge) | `Python` · `Agent Sandbox` · `DataFlow` | 可重置工作区沙盒与长程 Agent 推理数据合成引擎（ModelScope AI Hackathon Tour 2027 Track 8）。 |

---

## 当前深耕方向

- **AI Agent 工具链与 MCP 基础设施** — 沉淀跨 Agent 可移植的技能体系、MCP 控制面、脱敏安全门禁与自动化回归评测框架。
- **本地优先系统与原生桌面应用** — 基于 Rust + Tauri v2 + SQLite 打造轻量、低占用、隐私数据不出本机的系统透视与效率工具。
- **小模型微调与推理评测闭环** — 围绕 1.5B–7B 垂类模型开展 QLoRA / RLVR 训练、端侧量化基准压测（TTFT / tok/s / 精度回归）与开源复现。

---

## 工程原则

- **零运行时依赖优先（Zero Runtime Dependencies）**：优先发掘语言和操作系统原生能力（Node.js 24 内置模块、Windows ETW、SQLite FTS5），降低供应链风险。
- **本地优先与零侵入（Local-First & Non-Intrusive）**：所有缓存与状态保留在独立外部目录，绝不静默污染业务代码仓库。
- **明文透明与可回滚（Transparent & Reversible）**：配置与规则全明文可审计，关键变更提供 `--dry-run` 演练与一键无损还原。

---

## 技术栈

| 领域 | 常用技术 |
| :--- | :--- |
| **系统与桌面端** | `Rust` · `Tauri v2` · `Windows ETW / Win32` · `SQLite (FTS5)` · `WebView2` |
| **AI 与 Agent 工程** | `MCP (Model Context Protocol)` · `Python` · `PyTorch` · `Colab GPU / QLoRA` · `Ollama / llama.cpp` |
| **前端与视觉交互** | `TypeScript` · `React 19` · `Vue 3` · `WebGL2` · `Playwright` |
| **运行时与自动化** | `Node.js 24+` · `PowerShell` · `Bash` · `GitHub Actions` |

---

<div align="center">
  欢迎通过任意仓库的 <a href="https://github.com/PrairieSparks/antigravity-hub/issues">Issues</a> 交流技术方案与合作 · <a href="./README.en.md">Switch to English</a>
</div>
