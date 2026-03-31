# Claude Code Source Code Leak — Deep Research

> 2026-03-31，Anthropic 發佈 `@anthropic-ai/claude-code` v2.1.88 到 npm 時包含了 59.8 MB 的 source map，完整還原 1,884 個 TypeScript 原始碼檔案、512,000 行程式碼。

本 repo 是對洩漏原始碼的系統性深度研究，涵蓋架構分析、安全機制、設計模式、以及對 AI agent 工程的啟發。

## Event Timeline

| 時間 | 事件 |
|------|------|
| 2026-03-31 ~04:23 ET | Solayer Labs 實習生 Chaofan Shou (@shoucccc) 在 X 發現並揭露 |
| 數小時內 | 512,000 行 TypeScript 被 mirror 到多個 GitHub repo |
| 同日 | Anthropic 移除 source map，發佈 v2.1.89 |
| 同日 | 社群開始逆向工程分析（cablate, sanbuphy, Kuberwastaken, instructkr 等） |

## Key Numbers

| 指標 | 數值 |
|------|------|
| 外洩檔案數 | 1,884 個 TS 檔案 |
| 程式碼行數 | ~512,000 行 |
| Source map 大小 | 59.8 MB |
| 內建工具數 | 36 個 |
| 內建 Agent 數 | 6 個 |
| Bash 安全驗證器 | 23 個 |
| Compile-time feature flags | 82+ |
| Runtime feature flags | ~52 |
| 已知 CVE | 5 個 |
| Claude Code 年化營收 | ~$2.5B (80% 企業客戶) |

## 內部代號

| 代號 | 實際身份 |
|------|---------|
| Capybara | Claude 4.6 |
| Fennec | Opus 4.6 |
| Numbat | 未發佈模型 |

## Documents

### Reading Guide (導讀)

| 文件 | 內容 |
|------|------|
| [Reading Guide](docs/00-reading-guide.md) | 導讀、閱讀路線圖、核心發現速覽、術語表 |

### Architecture (架構分析)

| 文件 | 內容 |
|------|------|
| [System Prompt](docs/01-system-prompt.md) | 17-section 結構、Static/Dynamic 分界、Cache 策略 |
| [Agent System](docs/02-agent-system.md) | 6 個內建 Agent、Coordinator Mode、Swarm/Teammate 系統 |
| [Tool System](docs/03-tool-system.md) | 36 個工具、10 層執行管線、並發安全模型 |
| [Security](docs/04-security.md) | 7 層縱深防禦、23 個 Bash Validators、Permission Model |
| [Context Management](docs/05-context-management.md) | 壓縮策略、Cache 工程、Memory 系統 |
| [Feature Flags](docs/06-feature-flags.md) | 82+ compile-time flags、KAIROS Mode、隱藏功能 |
| [Harness Engineering](docs/07-harness-engineering.md) | 12 個可移植設計原則、成本模型 |
| [Hidden Features](docs/08-hidden-features.md) | ULTRAPLAN、Buddy System、Anti-Distillation |

### Analysis (深度分析)

| 文件 | 內容 |
|------|------|
| [Key Takeaways](docs/09-key-takeaways.md) | 最重要的發現與啟發 |
| [Security Vulnerabilities](docs/10-security-vulns.md) | 5 個已知 CVE 分析 |
| [Community Analysis](docs/11-community.md) | 社群反應、衍生項目、HN 討論 |

### Deep Dive (深度解析)

| 文件 | 內容 |
|------|------|
| [Source Code Analysis](docs/12-source-code-analysis.md) | 源碼深度解析：架構圖、程式碼片段、設計模式詳解 |

### Sources (來源)

| 文件 | 內容 |
|------|------|
| [Source Repos](sources/repos.md) | 所有 mirror 和分析 repo |
| [Media Coverage](sources/media.md) | 媒體報導與技術文章 |
| [References](sources/references.md) | 學術論文與技術參考 |

## Research Methodology

本研究基於以下來源：
1. **cablate/claude-code-research** — 75 篇分析報告（最系統化的第三方分析）
2. **sanbuphy/claude-code-source-code** — 唯一嘗試可重新編譯的 mirror
3. **instructkr/claw-code** — Python→Rust clean-room 重寫
4. **Piebald-AI/claude-code-system-prompts** — 137 版 system prompt 追蹤
5. **paddo.dev** — 隱藏 swarm 系統分析
6. **dreadheadio** — Feature flags 路線圖重建
7. **HumanLayer** — Harness engineering 控制實驗
8. **Penligent** — 安全分析報告
9. **媒體**：VentureBeat, CyberNews, soft4fun.net, 騰訊新聞

## Disclaimer

本研究僅供教育和技術分析目的。所有分析基於公開可取得的資訊。
