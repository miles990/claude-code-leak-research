# Community Analysis

## 事件發現與傳播

### 首發者

**Chaofan Shou** (@shoucccc)，Solayer Labs 實習生，2026-03-31 約 04:23 ET 在 X 首先揭露。

### 重要 X 討論

| 發文者 | 重點 |
|--------|------|
| **@shoucccc** (Chaofan Shou) | 首發者，發現 source map |
| **@YukerX** (Yuker) | 長文分析，標題「CLAUDE CODE SOURCE CODE OPEN-SOURCED」 |
| **@Hesamation** (Hesam) | AI Agent 關注者，轉發分析 |

### 媒體報導

| 媒體 | 角度 |
|------|------|
| VentureBeat | 事件報導 + 營收數字 |
| CyberNews | 安全影響分析 |
| soft4fun.net | Harness 工程角度（繁中） |
| 騰訊新聞 | 中文媒體報導 |
| RollingOut | 一般科技報導 |

## 社群逆向工程項目

### 主要 Mirror/分析 Repos

| 項目 | Stars | 特色 |
|------|-------|------|
| **[Kuberwastaken/claude-code](https://github.com/Kuberwastaken/claude-code)** | 主要存檔 | 架構分析 |
| **[cablate/claude-code-research](https://github.com/cablate/claude-code-research)** | — | 75 篇分析報告，最系統化 |
| **[sanbuphy/claude-code-source-code](https://github.com/sanbuphy/claude-code-source-code)** | 488+ | **唯一嘗試可重新編譯的 mirror** |
| **[instructkr/claw-code](https://github.com/instructkr/claw-code)** | 39.5k | Python→Rust clean-room 重寫 |
| **[instructkr/clawd-code](https://github.com/instructkr/clawd-code)** | — | 平行重寫（WSJ 報導過） |
| **[Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)** | — | 137 版 system prompt 追蹤 |

### 專題分析

| 來源 | 主題 |
|------|------|
| **[paddo.dev](https://paddo.dev/blog/claude-code-hidden-swarm/)** | 隱藏 swarm 系統 (TeammateTool 13 操作) |
| **[dreadheadio](https://dreadheadio.github.io/claude-code-roadmap/)** | Feature flags 路線圖重建 |
| **HumanLayer** | Harness engineering 學科定義 + 控制實驗 |
| **Penligent** | 安全漏洞分析報告 |
| **Martin Fowler** | Context Engineering 概念分析 |
| **Phil Schmid** | Agent Harness 2026 定義 |

### sanbuphy 的獨特價值

**sanbuphy（散步）** — 中國 AI agent 教育圈的人。repo 跟其他鏡像最大的差異：

1. **唯一嘗試讓洩漏的 TypeScript 原始碼可以重新編譯**
2. 做過 nanoAgent（488 stars，「100 行 Python 理解 AI Agent」）
3. 主力做 AI agent 教學和解析

### claw-code 的 Rust 重寫

**作者**：Sigrid Jin（曾被 WSJ 報導為消耗 250 億 Claude Code tokens 的 power user）

| 面向 | 詳情 |
|------|------|
| **路線** | Python prototype → Rust definitive version |
| **開發工具** | oh-my-codex (OmX)，基於 OpenAI Codex |
| **目標** | "Better Harness Tools"——重建 Claude Code 的 agent harness |
| **進度** | 早期 manifest/scaffold 階段 |
| **定位** | 逆向工程 + clean-room 移植，不是完全 clone |

## HN 技術討論精選

| 使用者 | 發現 |
|--------|------|
| **jakegmaths** | 確認 Bun bundler bug 為根因（source maps 預設生成） |
| **bkryza** | 發現 `userPromptKeywords.ts` 中的 regex 情緒偵測過濾器 |
| **pprotas** | 懷疑該 regex 本身是 LLM 生成的（「vibe-coded」） |

### Regex vs LLM 做情緒偵測的辯論

多人辯護 regex 方案：
- 免費 vs GPU 計算成本
- 延遲更低
- 足夠的準確度用於過濾

## 洩漏根因

**Bun bundler 的 source map 預設生成行為**。

v2.1.88 發佈到 npm 時，source map 檔案（`cli.js.map`，59.8 MB）沒有被排除。Anthropic 在發現後移除 source map，發佈 v2.1.89 修正。
