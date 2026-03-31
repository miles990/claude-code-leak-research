# System Prompt Architecture

## Overview

Claude Code 的 system prompt 不是一個字串，而是一個 **branded TypeScript type**：

```typescript
type SystemPrompt = readonly string[] & { __brand: 'SystemPrompt' }
```

用 TypeScript 的型別系統在**編譯時**防止任意字串被當 system prompt 傳入。17 個 section 用 `Promise.all` 並行組裝。

## Static/Dynamic 二分法

以 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 為界，分為快取穩定的 static 區和每 session 重算的 dynamic 區。

### Static Sections（全域可快取，7 sections）

| # | Section | 內容 |
|---|---------|------|
| 1 | `getSimpleIntroSection()` | 身份 + CYBER_RISK_INSTRUCTION + URL 生成禁令 |
| 2 | `getSimpleSystemSection()` | 6 條系統行為規則（輸出格式、工具權限、system-reminder tags、prompt injection 標記、hooks、壓縮通知） |
| 3 | `getSimpleDoingTasksSection()` | 程式哲學（先讀再改、偏好 edit 而非 create、診斷後再切換策略、OWASP top 10）|
| 4 | `getActionsSection()` | 可逆性原則（完整風險分類：destructive/hard-to-reverse/shared-state） |
| 5 | `getUsingYourToolsSection()` | 工具優先級（dedicated tools > Bash）、鼓勵並行呼叫 |
| 6 | `getSimpleToneAndStyleSection()` | 預設無 emoji、`file_path:line_number` 格式、工具呼叫前不加冒號 |
| 7 | `getOutputEfficiencySection()` | 外部使用者：簡潔直接。ANT 內部：inverted pyramid + 數字長度錨點 |

### Dynamic Sections（每 session/turn 重算，10 sections）

| # | Section | 特殊處理 |
|---|---------|---------|
| 8 | `session_guidance` | 根據啟用的工具條件性注入 |
| 9 | `memory` | MEMORY.md + topic files 內容 |
| 10 | `ant_model_override` | Anthropic 內部 model override |
| 11 | `env_info_simple` | CWD、平台、shell、OS、模型名、知識截止日 |
| 12 | `language` | 使用者語言偏好 |
| 13 | `output_style` | 自訂輸出風格 |
| 14 | `mcp_instructions` | **`DANGEROUS_uncachedSystemPromptSection`**（每 turn 重算） |
| 15 | `scratchpad` | 暫存目錄指令 |
| 16 | `frc` | Function Result Clearing |
| 17 | `summarize_tool_results` | 工具結果摘要 |

## 為什麼需要 Boundary Marker

如果把 feature flag 相關的條件（`hasAgentTool`, `isForkSubagentEnabled` 等）放在 static 區：

- N 個 boolean = 2^N cache prefix 變體
- 摧毀 cache 命中率

PR #24490 和 #24171 修過這個 bug class。移到 dynamic 區後，static 區的 cache key 穩定不變。

## `DANGEROUS_` 前綴模式

```typescript
function DANGEROUS_uncachedSystemPromptSection(name, compute, _reason) {
  return { name, compute, cacheBreak: true }
}
```

- `DANGEROUS_` 前綴**強制開發者文件化原因**
- `_reason` 參數只為自我文件化（runtime 不使用）
- 只有 MCP instructions 使用此裝飾器（因為 MCP servers 會在 turn 之間連接/斷開）

## 三種 Identity Prefix

| Context | Prefix |
|---------|--------|
| Interactive CLI | `You are Claude Code, Anthropic's official CLI for Claude.` |
| Agent SDK (有 appendSystemPrompt) | `...running within the Claude Agent SDK.` |
| Agent SDK (無 append) | `You are a Claude agent, built on Anthropic's Claude Agent SDK.` |
| Vertex AI | 永遠使用 DEFAULT_PREFIX |

## ANT 內部 vs 外部使用者差異

內部（Anthropic）使用者額外獲得：
- **Proactive bug-spotting**：「If you notice a misconception, say so」
- **Honest test reporting**：「Never claim all tests pass when output shows failures」
- **更嚴格的 code style**：預設不加 comments，完成前必須驗證
- **Communicating with the user**：inverted pyramid 結構、假設使用者已離開
- **數字長度錨點**：tool calls 之間 25 詞，最終回應 100 詞

## Prompt 優先級鏈

```
overrideSystemPrompt > Coordinator Mode > Proactive+Agent (append)
  > Agent (replace) > customSystemPrompt > defaultSystemPrompt
```

所有非 override 路徑最後都會 append `appendSystemPrompt`。

## 關鍵數字

- 約 **40%** 的 prompt 每 session 重新生成
- `resolveSystemPromptSections()` 快取非 `cacheBreak` sections（每 session 計算一次，直到 `/clear` 或 `/compact`）
