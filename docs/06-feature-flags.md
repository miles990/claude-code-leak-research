# Feature Flags: 82+ Compile-Time, ~52 Runtime

## 雙層架構

| 層級 | 技術 | 數量 | 特性 |
|------|------|------|------|
| **Compile-time** | `feature()` from `bun:bundle` | 82 flags | Dead code elimination |
| **Runtime** | GrowthBook `tengu_*` prefix | ~52 feature values | Color-animal 命名 |

Runtime flags 使用 color-animal 命名慣例：`amber_quartz`, `cobalt_harbor` 等。

## 重要 Flag 分類

### Agent 模式

| Flag | 用途 |
|------|------|
| `COORDINATOR_MODE` | 啟用 Coordinator 四階段工作流 |
| `PROACTIVE` | 主動行為模式 |
| `KAIROS` | 自主長期運行模式（6 sub-flags） |
| `FORK_SUBAGENT` | 子 agent 使用 fork 繼承 context |

### 記憶

| Flag | 用途 |
|------|------|
| `EXTRACT_MEMORIES` | 自動記憶萃取 |
| `TEAMMEM` | 團隊記憶 |
| `KAIROS_DREAM` | KAIROS 專用 dream 機制 |
| `AGENT_MEMORY_SNAPSHOT` | Agent 記憶快照 |

### Context 管理

| Flag | 用途 |
|------|------|
| `CONTEXT_COLLAPSE` | Context 折疊 |
| `REACTIVE_COMPACT` | 反應式壓縮 |
| `CACHED_MICROCOMPACT` | 快取微壓縮 |
| `TOKEN_BUDGET` | Token 預算管理 |

### 安全

| Flag | 用途 |
|------|------|
| `BASH_CLASSIFIER` | Bash 指令分類器 |
| `ANTI_DISTILLATION_CC` | 反蒸餾防護 |
| `NATIVE_CLIENT_ATTESTATION` | 原生客戶端認證 |

### 遠端

| Flag | 用途 |
|------|------|
| `CCR_AUTO_CONNECT` | 自動連接遠端 |
| `BRIDGE_MODE` | Bridge 模式 |
| `SSH_REMOTE` | SSH 遠端 |
| `SELF_HOSTED_RUNNER` | 自架 runner |
| `DAEMON` | 背景服務模式 |

### UI

| Flag | 用途 |
|------|------|
| `BUDDY` | Tamagotchi 寵物系統 |
| `VOICE_MODE` | 語音模式 |
| `ULTRAPLAN` | 30 分鐘深度思考 |
| `ULTRATHINK` | 深度思考模式 |
| `TERMINAL_PANEL` | 終端面板 |

### 工具

| Flag | 用途 |
|------|------|
| `MCP_SKILLS` | MCP Skills |
| `EXPERIMENTAL_SKILL_SEARCH` | 實驗性 Skill 搜尋 |
| `WEB_BROWSER_TOOL` | 網頁瀏覽器工具 |
| `CHICAGO_MCP` | Chicago MCP |

## KAIROS Mode（最值得注意）

6 個子 flag 組成自主長期運行模式：

| Sub-flag | 功能 |
|----------|------|
| `KAIROS` | 主模式 |
| `KAIROS_BRIEF` | 摘要模式 |
| `KAIROS_CHANNELS` | 溝通頻道 |
| `KAIROS_DREAM` | 自己的 dream 機制（跟 AutoDream 互斥） |
| `KAIROS_GITHUB_WEBHOOKS` | GitHub webhook 整合 |
| `KAIROS_PUSH_NOTIFICATION` | 終端背景化時推播通知 |

### KAIROS System Prompt

繞過正常 17-section 組裝，使用專用 proactive prompt：
- **Tick 機制**：`<tick>` prompts 保持 agent alive
- **Sleep tool**：平衡 API 成本 vs 5 分鐘 cache TTL 到期
- **終端 focus 感知**：校準自主程度

### 行為契約

- 第一次喚醒 → 打招呼問要做什麼
- 後續 → 偏向行動、做修改、在好的停止點 commit
- 壓縮時明確指示：「這不是第一次喚醒——繼續你的工作迴圈」

結合 DAEMON + UDS_INBOX + BG_SESSIONS，指向**背景服務接收和處理任務，無需使用者互動**。

## Anti-Distillation

`ANTI_DISTILLATION_CC` + `tengu_anti_distill_fake_tool_injection`

在 tool schema 和 results 中注入假資料，防止第三方模型透過蒸餾學習 Claude Code 行為。不是技術優雅的方案，而是實際的商業防禦。

## 隱藏指令

| 指令 | 功能 |
|------|------|
| `/heapdump` | 記憶體分析 |
| `/break-cache` | Prompt cache 中斷 |
| `/ctx_viz` | Context 視覺化 |
| `/debug-tool-call` | 工具呼叫除錯 |
