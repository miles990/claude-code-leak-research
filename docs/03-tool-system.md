# Tool System

## 36 個工具，分 12 類

| 類別 | 工具 |
|------|------|
| SHELL | Bash, PowerShell |
| FILE | Read, Edit, Write, NotebookEdit |
| SEARCH | Glob, Grep, LSP |
| AGENT | Agent, SendMessage, TaskStop |
| TASK | TodoWrite, TaskCreate, TaskGet, TaskList, TaskUpdate |
| PLAN | EnterPlanMode, ExitPlanMode |
| TEAM | TeamCreate, TeamDelete |
| WEB | WebFetch, WebSearch |
| MCP | MCPTool, ListMcpResources, ReadMcpResource |
| CONFIG | Config |
| SYSTEM | Skill, ToolSearch, Sleep, CronCreate/Delete/List, EnterWorktree, ExitWorktree, RemoteTrigger, AskUserQuestion |
| AGENT UI | SendUserMessage/Brief (KAIROS only) |

## Tool Execution Pipeline（10 層）

```
1.  Zod schema validation
2.  Custom validateInput()
3.  Speculative classifier start (Bash only, non-blocking parallel)
4.  Input sanitization (_simulatedSedEdit defense-in-depth removal)
5.  backfillObservableInput (expanded paths for hooks, original input for tool.call())
6.  PreToolUse hooks (7 result types: message, hookPermissionResult, hookUpdatedInput,
    preventContinuation, stopReason, additionalContext, stop)
7.  Permission resolution (hook result > canUseTool > interactive dialog)
8.  tool.call() — actual execution
9.  PostToolUse hooks (can modify MCP output, add context)
10. Result processing (>50K chars → save to file, return preview + path)
```

Per-message 預算：`MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200,000`

## Read/Write 並發分離

`partitionToolCalls()` (`toolOrchestration.ts`) 實作貪心批次策略：

- 每個工具自宣告 `isConcurrencySafe(input)` — **input-dependent**，不是靜態 flag
- 相鄰 `true` 工具合併成一個平行 batch
- `false` 的獨立成序列批次
- Max concurrency: 10 (`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`)

**Per-tool 宣告範例**：
| 工具 | 安全性 | 理由 |
|------|--------|------|
| `FileReadTool` | always `true` | 讀取並行安全 |
| `FileEditTool` | always `false` | 寫入必須序列 |
| `BashTool` | **分析具體指令** | input-dependent |

**關鍵設計**：並行工具的 **context modifiers 被排隊**，批次全部完成後才**序列化應用**，防止共享 `ToolUseContext` 的 race condition。

## Deferred Tool Loading (ToolSearch)

工具數量超過閾值時：

- **非 deferred 工具**：完整 schema 在 context 中
- **Deferred 工具**：只有 name + 一行描述

```typescript
filteredTools = tools.filter(tool =>
  !deferredToolNames.has(tool.name) ||
  tool.name === 'ToolSearch' ||
  discoveredToolNames.has(tool.name)
)
```

Model 必須呼叫 `ToolSearch` 才能解鎖完整 schema。未解鎖就呼叫 → 錯誤訊息教 model 怎麼用 ToolSearch。

## Tool 別名系統

支援廢棄工具的向後兼容：例如 `KillShell` → `TaskStop`。

## Tool Result Size 限制

| Constant | Value |
|----------|-------|
| `DEFAULT_MAX_RESULT_SIZE_CHARS` | 50,000 chars |
| `MAX_TOOL_RESULT_TOKENS` | 100,000 tokens (~400KB) |
| `MAX_TOOL_RESULTS_PER_MESSAGE_CHARS` | 200,000 chars |

## Stream Bridge Pattern

`streamedCheckPermissionsAndCallTool` 用自製 `Stream` class 橋接 callback-style API 到 async iterable，讓 progress events 和最終結果共享一個 stream。整個 agent loop 使用 async generators，從 `queryModel` 到 `runTools` 統一為單一可消費流。

## Abort 機制

`AbortController.signal` 傳遞到每個工具呼叫：
- 使用者按 Escape → `abortController.abort()`
- 運行中的工具收到 signal
- 未啟動的工具直接回傳 `CANCEL_MESSAGE`

## Error Messages as Model Instructions

```typescript
const CANCEL_MESSAGE = "The user doesn't want to take this action right now. STOP what you are doing..."
const DENY_WORKAROUND_GUIDANCE = "You *may* attempt using other tools... But you *should not* work around this denial in malicious ways..."
```

錯誤訊息是為 **model 閱讀設計**的下一步指示，不只是人類除錯工具。
