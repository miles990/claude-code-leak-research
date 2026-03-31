# Agent System

## 三層系統架構

```
Layer 1: User Interface (CLI/UI entry point)
Layer 2: Coordinator/Main Agent (coordinatorMode.ts)
         Tools: AgentTool, SendMessageTool, TaskStopTool
Layer 3: Task Execution
         - LocalAgentTask (async background)
         - InProcessTeammateTask (same process, AsyncLocalStorage isolation)
         - RemoteAgentTask (CCR remote environment)
```

## 6 個內建 Agent

| Agent | Model | 工具限制 | 核心職責 |
|-------|-------|---------|---------|
| **general-purpose** | default subagent | 全部工具 | 萬能 catch-all，"Don't gold-plate, don't leave half-done" |
| **Explore** | haiku(外部) / inherit(ant) | Read-only，無 Edit/Write/Agent | 快速碼庫導航，三級 thoroughness，`omitClaudeMd: true` 省 token |
| **Plan** | inherit | Read-only | 軟體架構師，必須輸出 "Critical Files for Implementation" 清單 |
| **verification** | inherit | Read-only + Bash | 對抗性品質關卡，必須以 `VERDICT: PASS/FAIL/PARTIAL` 結尾 |
| **claude-code-guide** | haiku | Glob/Grep/Read/WebFetch/WebSearch | Claude Code 使用教學，`permissionMode: 'dontAsk'` |
| **statusline-setup** | sonnet | Read, Edit | Shell 配置，PS1 解析 + settings.json |

**設計哲學**：工具限制是刻意的階層——general-purpose 不限制 → Explore/Plan read-only → verification 限制寫入。Model 分配反映吞吐需求：haiku 求速度、sonnet 解析語法、inherit 做深度推理。

## 4 種執行模式

1. **Standard Mode**：預設單 agent
2. **Coordinator Mode**：`CLAUDE_CODE_COORDINATOR_MODE=1` + feature flag
3. **Fork Mode**：繼承父 context，共享 cache prefix（便宜）
4. **In-Process Mode**：同 process，AsyncLocalStorage 隔離

## 7 種 Task 類型

| Task Type | 用途 |
|-----------|------|
| `LocalAgentTask` | 本地異步子 agent |
| `RemoteAgentTask` | CCR 遠端子 agent |
| `InProcessTeammateTask` | 同 process，AsyncLocalStorage 隔離 |
| `DreamTask` | 記憶整合背景 agent |
| `LocalShellTask` | Shell 任務 |
| `LocalWorkflowTask` | 工作流任務 |
| `MonitorMcpTask` | MCP 監控任務 |

## Coordinator Mode 深入

### 四階段工作流

1. **Research** — Workers 平行探索（read-only safe）
2. **Synthesis** — Coordinator 自己消化結果、寫精確 spec
   - **關鍵：coordinator 必須理解，不能把理解工作委派**
3. **Implementation** — Workers 執行 spec
4. **Verification** — Workers 測試變更

### Continue vs Spawn Fresh 決策矩陣

| 情境 | 決策 | 理由 |
|------|------|------|
| 研究完的 worker 有你要的 file context | **Continue** (SendMessage) | 重用已有 context |
| 研究範圍廣但實作窄 | **Spawn Fresh** (新 agent) | 避免 noise |
| 修復失敗 | **Continue** | worker 有 error context |
| 驗證另一個 worker 的程式 | **Spawn Fresh** | 需要新視角 |

### 50-Message Cap

子 agent 上限 50 訊息，源自 **36.8GB 記憶體爆炸事件**。

## Swarm/Teammate 多 Agent 協作

Feature-gated off（`I9()` 和 `qFB()` 兩個閘門），但完整實作存在。

### TeammateTool — 13 個操作

`spawnTeam`, `discoverTeams`, `requestJoin`, `approveJoin`, `write`（定向訊息）, `broadcast`（團隊廣播）, `approvePlan`, `requestShutdown` 等。

### 架構

Team Lead 協調多個 Teammates，支援兩種 backend：

| Backend | 運作方式 | 通訊 |
|---------|---------|------|
| **Pane-based** (tmux/iTerm2) | 獨立 OS process | Filesystem mailbox |
| **In-process** (AsyncLocalStorage) | 同 Node.js process | 直接記憶體 mailbox |

### Mailbox 通訊系統

- 異步非阻塞寫入 + 接收方輪詢
- **7 種訊息類型**：idle notification, permission request, permission response, sandbox permission, shutdown, plan approval, general DM

### Permission 同步

1. Worker 執行敏感工具時，寫入 pending JSON
2. Leader 的 UI 顯示確認對話
3. Leader approve/deny
4. Worker 讀取 resolved JSON 繼續執行
5. Lockfile 保證並發安全

### Agent ID 格式

`{name}@{team}`（例如 `researcher@my-team`）

### 狀態存儲

`~/.claude/teams/{team-name}/`

環境變數定義 agent 身份：`CLAUDE_CODE_TEAM_NAME`, `CLAUDE_CODE_AGENT_ID`, `CLAUDE_CODE_AGENT_TYPE`
