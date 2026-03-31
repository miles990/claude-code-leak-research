# Context Management

## Effective Capacity 公式

```
effective_capacity = raw_window - max_output_tokens - 20,000
```

| Model | Raw Window | Max Output | Effective |
|-------|-----------|------------|-----------|
| Opus 4.6 (1M) | 1,000,000 | 64,000 | ~916,000 |
| Sonnet 4.6 (200K) | 200,000 | 32,000 | ~148,000 |
| Standard 200K | 200,000 | 4,096 | ~175,904 |

## 5 個閾值常數

| 名稱 | 值 | 用途 |
|------|----|----|
| Autocompact margin | effective - 13,000 tokens | 觸發壓縮 |
| Warning threshold | autocompact + 20,000 | 黃色 UI 指示 |
| Error threshold | warning + 20,000 | 紅色 UI 指示 |
| Hard blocking limit | 距絕對牆 3,000 tokens | Session 凍結 |
| Circuit breaker | 3 次連續壓縮失敗 | 停止嘗試 |

## Context Compaction 策略

### 三種壓縮模式

| Mode | 時機 | 行為 |
|------|------|------|
| **BASE** | 完整對話壓縮 | 整段歷史 → 9-section 摘要 |
| **PARTIAL FROM** | 保留舊 context | 舊的保留 + 新的壓縮 |
| **PARTIAL UP_TO** | 壓縮舊的保留新的 | 壓縮舊的 + 近期原始保留（cache-sharing fork 用） |

### 9 個必須的摘要 Section

1. **Primary Request and Intent**
2. **Key Technical Concepts**
3. **Files and Code Sections**（含完整 code snippets）
4. **Errors and Fixes**
5. **Problem Solving**
6. **All user messages**（**每一條**非工具結果的用戶訊息都列出）
7. **Pending Tasks**
8. **Current Work**（最重要——精確描述，不模糊）
9. **Optional Next Step**（必須**逐字引用**最新對話）

### 訊息保留策略

從最後一條訊息向前保留：
- 最多 40,000 tokens，**或**
- 至少 10,000 tokens + 至少 5 個 text-block messages
- Tool call/result pairs 必須一起保留（不能有孤兒）

### 反工具呼叫防禦

壓縮 prompt 前後加 `NO_TOOLS_PREAMBLE` 和 `NO_TOOLS_TRAILER`。

**原因**：cache-sharing fork 繼承父 agent 完整工具集（cache key 匹配需要），但模型有時會嘗試呼叫工具：
- Sonnet 4.6 adaptive thinking：**2.79%** 機率
- Claude 4.5：**0.01%** 機率

`maxTurns: 1` 下，被拒絕的工具呼叫 = 無文字輸出 = fallback 到 streaming。

### `<analysis>` 暫存區

模型先在 `<analysis>` tags 中寫草稿推理，再產出 `<summary>`。`formatCompactSummary()` 會剝離 analysis block——**永不進入後續 context**。省 token 同時提升摘要品質。

### 壓縮連鎖反應

壓縮後 token 數仍超過 autocompact threshold → 下一 turn 重新觸發。每環成本：LLM 壓縮呼叫 + 125% cache rebuild + 可能的下一環。

**Mitigation**：`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=60-70` 提前觸發壓縮（context 較小時）。

## 6 個記憶子系統

| 子系統 | 觸發 | 儲存位置 | 目的 |
|--------|------|---------|------|
| **Auto Memory (memdir)** | Session 開始 / model 寫入 | `~/.claude/projects/{proj}/memory/` | 跨 session 永久記憶 |
| **ExtractMemories** | 每次 query 之後 | 同上 | 背景自動萃取 |
| **Session Memory** | Context 達閾值 | `~/.claude/session-memory/{id}.md` | 當前 session 快照 |
| **MagicDocs** | 對話閒置時 | repo 內 `.md` files，`# MAGIC DOC:` header | 自動維護文件 |
| **Team Memory** | Session 開始 / file changes | `memory/team/` 子目錄 | 跨使用者共享記憶 |
| **AutoDream** | 24h + 5 sessions | 整合至 MEMORY.md | 跨 session 記憶整合 |

## MEMORY.md 設計

- **索引檔，不是記憶本身**——每條：`- [Title](file.md) — one-line hook`
- 上限 **200 行**、**25,000 bytes**
- 截斷策略：先行級、再 byte 級（自然斷點）
- `skipIndex` mode（`tengu_moth_copse` flag）：跳過 MEMORY.md，直接寫

## 4 種記憶型別

| 型別 | 範圍 | 內容 |
|------|------|------|
| `user` | Private | 使用者角色、目標、知識背景 |
| `feedback` | Private-first | 糾正原則、成功確認 |
| `project` | Team-first | 專案目標、決策、事件 |
| `reference` | 通常 team | 外部系統參考 |

## 禁止記憶的項目

- 從程式碼可推導的架構
- Git 歷史細節
- 已在 CLAUDE.md 中的項目
- 暫時性任務狀態或當前 session context

## AutoDream 記憶整合

理論依據：UC Berkeley/Letta "Sleep-time Compute" (arXiv:2504.13171)。

### 三重閘門（由便宜到貴）

1. **Static gate**：非 KAIROS、非 remote、auto-memory 啟用、AutoDream 啟用
2. **Time gate**：距上次整合 ≥ 24h（`tengu_onyx_plover` GrowthBook flag 設定）
3. **Session gate**：距上次整合 ≥ 5 sessions（掃描節流 10 分鐘一次）

### 四階段整合 Prompt

| Phase | 動作 |
|-------|------|
| **Orient** | `ls` memory 目錄、讀 MEMORY.md、瀏覽 topic files |
| **Gather** | 檢查 daily logs、找 drifted memories、targeted transcript grep |
| **Consolidate** | 合併信號到現有 topic files、相對日期轉絕對日期、刪除被矛盾的事實 |
| **Prune** | 更新 MEMORY.md index（<200 行, <25KB）、壓縮長條目、移除陳舊指標 |

### 工具約束

Forked agent 的 Bash 限制為只讀指令：`ls`, `find`, `grep`, `cat`, `stat`, `wc`, `head`, `tail`。

### `/dream` vs AutoDream

- `/dream`：在主迴圈跑，有完整工具權限
- `AutoDream`：在受限 forked agent 跑
- 兩者共用 `buildConsolidationPrompt()`

### 觀測效能

913 sessions 在 9 分鐘內整合完畢。

## Relevance Search

`findRelevantMemories()` 掃描所有 memory frontmatter，然後用 Sonnet sideQuery 選出最多 5 個最相關的 memories。過濾已呈現的 memories 避免重複。

## 訊息正規化管線（14 步）

每次 API 呼叫前 `normalizeMessagesForAPI` 執行：

```
reorderAttachmentsForAPI → filter isVirtual → buildStripTargets
→ stripTargetedBlockTypes → stripSyntheticApiErrors → mergeUserMessages
→ sanitizeThinkingBlocks → normalizeToolInputForAPI
→ appendMessageTagToUserMessage → relocateToolReferenceSiblings
→ smooshSystemReminderSiblings → sanitizeErrorToolResultContent → send to API
```

## Prompt Cache 策略

### Sticky Latch 機制

4 個自鎖模式，一旦啟用在 session 內**永不關閉**：

1. `afkModeHeaderLatched`
2. `fastModeHeaderLatched`
3. `cacheEditingHeaderLatched`
4. `thinkingClearLatched`

防止 header toggling 造成 cache key 不穩定。

### Cache Break 偵測

Pre-call snapshot + Post-call 比較：
- `cacheReadTokens` 下降 > 5% 且 > 2,000 tokens → 診斷原因
- **12 個原因分類**：model change, system prompt change, tools change, fast mode toggle, overage state flip, effort change, TTL expiry (5min/1h) 等
- `MAX_TRACKED_SOURCES = 10`

### Daily Cache Wipe

`Today's date is 2026-03-27` 串接在 CLAUDE.md 同一 text block。午夜日期變更 = byte prefix 改變 = **所有快取失效**。新日首個 session 付 **125% cache_write** 價。

### Cache 成本模型

| Event | Cost |
|-------|------|
| Cache hit | 10% of input token price |
| Cache miss (write) | 125% of input token price |

100K token cache hit 節省約 $0.27/call（Sonnet 定價）。
