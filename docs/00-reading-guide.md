# 導讀：Claude Code 源碼外洩研究

## 事件背景

2026 年 3 月 31 日，Anthropic 將 `@anthropic-ai/claude-code` v2.1.88 發佈至公開 npm registry 時，因 Bun bundler 預設生成 source map 的行為，意外包含了一份 59.8 MB 的 `cli.js.map` 檔案。該檔案完整還原了 1,884 個 TypeScript 原始碼檔案、約 512,000 行程式碼——涵蓋 Claude Code 的完整架構：LLM API 呼叫引擎、streaming 處理、tool-call 迴圈、thinking 模式、retry 邏輯、token 計數、permission 模型、36 個內建工具定義、6 個內建 agent、23 個 bash 安全驗證器、82+ compile-time feature flags，以及尚未公開的 KAIROS 自主模式和 Swarm 多 agent 協作系統。數小時內，原始碼被 mirror 到多個 GitHub repo，社群開始系統性逆向工程分析。Anthropic 同日移除 source map 並發佈 v2.1.89 修正版。

這是目前已知規模最大的 production-grade AI agent 原始碼外洩事件。Claude Code 單品年化營收約 $2.5B，80% 來自企業客戶。

## 為什麼值得研究

這不是八卦，也不是安全事件報導。這是一個罕見的窗口，讓我們能直接觀察一個 **production-grade AI agent 的完整工程實作**：

1. **Harness Engineering 的實戰教材**：Claude Code 的 512,000 行程式碼中，真正跟 LLM 對話的 API 呼叫只佔一小部分。絕大多數程式碼在做 context 管理、cache 工程、安全驗證、工具編排、記憶整合——這就是 harness engineering，而且是已經在 production 跑了、服務企業客戶、年營收 $2.5B 的版本。

2. **設計模式可以直接借鑑**：branded type 防止 prompt injection、`DANGEROUS_` 前綴強制文件化、input-dependent concurrency safety、`<analysis>` scratchpad 提升壓縮品質——這些不是論文裡的理論，是通過了 production 驗證的 pattern。

3. **AI agent 工程的前沿可見**：KAIROS 自主模式（daemon + push notification + GitHub webhooks）、AutoDream 記憶整合（四階段整合 prompt + 三層閾值防護）、Swarm 多 agent 協作（13 個操作的 TeammateTool + filesystem mailbox）——這些功能雖然還在 feature flag 後面，但代表了 Anthropic 對 agent 未來的判斷。

4. **反面教材同樣有價值**：5 個已知 CVE 全部是 boundary/transition 攻擊、harness-model 過度耦合導致 Opus 4.6 在自家排名 #33 但替代 harness 排 #5、Anti-Distillation 用假資料注入做商業防禦——這些是工程判斷的 tradeoff，值得理解但不一定要照抄。

## 閱讀路線圖

### 趕時間的人（10 分鐘）

1. **本文件的「核心發現速覽」段落**（下方）——7 個最重要的發現
2. [Key Takeaways](09-key-takeaways.md)——最大收穫和最驚人的技術發現
3. [Hidden Features](08-hidden-features.md)——ULTRAPLAN、Buddy System、Anti-Distillation 等未公開功能

### 想了解架構的工程師

建議按以下順序，從外到內：

1. [System Prompt](01-system-prompt.md)——理解 Claude Code 如何組織「大腦」：17 個 section、static/dynamic 分界、cache 策略
2. [Tool System](03-tool-system.md)——理解「手腳」：36 個工具、10 層執行管線、並發安全模型
3. [Agent System](02-agent-system.md)——理解「組織」：6 個內建 agent、Coordinator Mode、Swarm/Teammate 系統
4. [Context Management](05-context-management.md)——理解「記憶」：壓縮策略、AutoDream、6 個記憶子系統
5. [Security](04-security.md)——理解「免疫系統」：7 層縱深防禦、23 個 bash validators
6. [Source Code Analysis](12-source-code-analysis.md)——技術深度最深的一篇：真實 code 片段、架構圖、設計模式詳解
7. [Harness Engineering](07-harness-engineering.md)——抽象層：12 個可移植設計原則、成本模型

### 想抄設計模式的開發者

以下章節有 **可直接借鑑的 pattern**（附 code 或具體實作描述）：

| Pattern | 文件 | 章節 |
|---------|------|------|
| System Prompt Branded Type | [System Prompt](01-system-prompt.md) | 頂部 |
| Static/Dynamic Cache Boundary | [System Prompt](01-system-prompt.md) | Static/Dynamic 二分法 |
| `DANGEROUS_` 前綴自我文件化 | [System Prompt](01-system-prompt.md) | `DANGEROUS_` 前綴模式 |
| Input-dependent Concurrency Safety | [Tool System](03-tool-system.md) | Read/Write 並發分離 |
| Tool Execution 10-Layer Pipeline | [Tool System](03-tool-system.md) | Tool Execution Pipeline |
| Deferred Tool Loading (ToolSearch) | [Tool System](03-tool-system.md) | Deferred Tool Loading |
| Error Messages as Model Context | [Tool System](03-tool-system.md) | Error Messages |
| `<analysis>` Scratchpad | [Context Management](05-context-management.md) | `<analysis>` 暫存區 |
| 9-Section Compaction Structure | [Context Management](05-context-management.md) | Context Compaction |
| AutoDream 四階段整合 | [Context Management](05-context-management.md) | AutoDream |
| Sticky Latch Cache Pattern | [Context Management](05-context-management.md) | Prompt Cache 策略 |
| Coordinator 四階段工作流 | [Agent System](02-agent-system.md) | Coordinator Mode |
| PII Safety via Branded Types | [Security](04-security.md) | PII 安全 |
| Permission Decision Provenance | [Security](04-security.md) | Layer 4 |
| Deterministic ID Generation | [Hidden Features](08-hidden-features.md) | Deterministic ID |
| 12 個可移植 Harness 設計原則 | [Harness Engineering](07-harness-engineering.md) | 完整章節 |
| 關鍵設計模式附 code + 評估 | [Source Code Analysis](12-source-code-analysis.md) | 關鍵設計模式詳解 |

### 對安全感興趣的人

1. [Security](04-security.md)——7 層縱深防禦、23 個 bash validators 的完整分類和攻擊向量
2. [Security Vulnerabilities](10-security-vulns.md)——5 個已知 CVE 的詳細分析，全部是 boundary/transition 攻擊
3. [Source Code Analysis](12-source-code-analysis.md)——安全層章節：validator 架構、input-dependent safety 判斷邏輯
4. [Feature Flags](06-feature-flags.md)——Anti-Distillation 和 Native Client Attestation

## 核心發現速覽

1. **Claude Code 的本質是 Context Engineering，不是 Prompt Engineering**——12 個設計原則中有 6 個直接或間接關於 cache/context 管理。精密控制什麼資訊在什麼時候出現在 context window 中，是整個系統的核心。→ [Harness Engineering](07-harness-engineering.md)、[Context Management](05-context-management.md)

2. **System Prompt 是 Branded TypeScript Type，不是字串**——`SystemPrompt = readonly string[] & { __brand: 'SystemPrompt' }` 在編譯時防止任意字串注入。17 個 section 用 `Promise.all` 並行組裝，以 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 為界分成 static（7 個，全域快取）和 dynamic（10 個，每 session 重算）兩區。→ [System Prompt](01-system-prompt.md)

3. **工具並發安全是 input-dependent 的，不是 static flag**——每個工具自己宣告 `isConcurrencySafe(input)`：`FileReadTool` 永遠安全、`FileEditTool` 永遠不安全、`BashTool` 分析具體指令再決定。並行 batch 的 context modifiers 排隊到 batch 結束後才序列化應用。→ [Tool System](03-tool-system.md)

4. **23 個 Bash Validators 中的 Misparsing 類別有執行優先權**——偵測 `shell-quote` 函式庫與實際 bash 行為的解析差異。這 7 個 validators 的結果不能被其他 validators 短路，因為 parser differential 攻擊是最危險的攻擊面。→ [Security](04-security.md)

5. **AutoDream 是目前已知最成熟的 production-grade 記憶整合實作**——四階段整合 prompt（Orient → Gather → Consolidate → Prune）、三層閾值防護（static + time + session）、失敗回滾設計、913 sessions 在 9 分鐘內整合完畢。理論依據是 UC Berkeley/Letta 的 "Sleep-time Compute" 論文。→ [Context Management](05-context-management.md)

6. **KAIROS Mode 預示 Agent 的未來形態**——不再是 coding assistant，而是 autonomous digital worker：daemon 背景服務 + push notification + GitHub webhooks + tick 機制保持 alive + 終端 focus 感知校準自主程度。結合 DAEMON + UDS_INBOX + BG_SESSIONS flag，指向無需使用者互動的背景任務處理。→ [Feature Flags](06-feature-flags.md)、[Hidden Features](08-hidden-features.md)

7. **Harness-Model 耦合是雙面刃**——Opus 4.6 在 Claude Code（自家 harness）中 Terminal Bench 排名 #33，但在替代 harness 中排 #5。為一個模型過度最佳化的 harness 無法遷移到其他模型。HumanLayer 控制實驗顯示 harness engineering 把品質分數從 49.5 提升到 79.3（+60%），但 The Bitter Lesson 的另一面也在起作用：Manus 6 個月重構 5 次，LangChain 每年 3 次重寫。→ [Harness Engineering](07-harness-engineering.md)

## 術語表

| 術語 | 說明 |
|------|------|
| **Branded Type** | TypeScript 技術：用 `& { __brand: 'X' }` 在型別系統中標記特定用途的值，防止混用。Claude Code 用此防止任意字串被當 system prompt。 |
| **Harness** | AI 模型周圍的作業系統層。公式：`Harness = Tools + Knowledge + Observation + Action Interfaces + Permissions`。類比：Model=CPU、Context Window=RAM、Harness=OS。 |
| **Context Engineering** | 系統性管理 context window 內容的學科。不只是 prompt engineering，而是貫穿 agent 生命週期的資訊策展。 |
| **System Prompt Section** | Claude Code 的 system prompt 由 17 個 section 組成，每個是獨立的 string block，各有 cache control。 |
| **Static/Dynamic Boundary** | `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 標記。之前的 7 個 section 全域快取；之後的 10 個 section 每 session 重算。目的是避免 2^N cache variant 爆炸。 |
| **`DANGEROUS_` 前綴** | 命名慣例。任何必須打破 cache 的操作都以 `DANGEROUS_` 開頭，強制開發者提供 `_reason` 字串說明為什麼必須 bust cache。 |
| **Sticky Latch** | Cache 穩定性機制。4 個 boolean（afkMode、fastMode、cacheEditing、thinkingClear）一旦啟用就在 session 內永不關閉，防止 header toggling 破壞 cache key。 |
| **Coordinator Mode** | 多 agent 協調模式。Coordinator 只有 4 個工具（Agent、SendMessage、TaskStop、SyntheticOutput），透過四階段工作流（Research → Synthesis → Implementation → Verification）管理 workers。 |
| **KAIROS Mode** | 自主長期運行模式。6 個子 flag 組成：主模式、brief、channels、dream、GitHub webhooks、push notification。使用 tick 機制保持 alive，有終端 focus 感知。 |
| **AutoDream** | 記憶整合機制。模擬「睡眠時記憶處理」，四階段 prompt（Orient → Gather → Consolidate → Prune），三層閾值（static + time + session）防護。 |
| **Swarm/Teammate** | 多 agent 協作系統。TeammateTool 有 13 個操作，支援 pane-based（tmux/iTerm2 獨立 process）和 in-process（AsyncLocalStorage 隔離）兩種 backend，用 filesystem mailbox 通訊。 |
| **ToolSearch** | Deferred tool loading 機制。工具過多時只暴露名稱和一行描述，model 需要時呼叫 ToolSearch 解鎖完整 schema。 |
| **Speculative Classifier** | 投機性分類器。跟 pre-tool hooks 並行啟動（Bash only），用便宜模型（Haiku）預分類指令安全性，減少 permission 決策的總延遲。 |
| **FRC (Function Result Clearing)** | 清除歷史工具結果的機制，減少 context 佔用。 |
| **NO_TOOLS_PREAMBLE/TRAILER** | 反工具呼叫防禦。壓縮 prompt 前後加的指令，防止 cache-sharing fork 中的模型嘗試呼叫工具（Sonnet 4.6 有 2.79% 機率）。 |
| **`<analysis>` Scratchpad** | 壓縮品質提升機制。模型先在 `<analysis>` tags 中寫草稿推理，再產出 `<summary>`。推理部分被 `formatCompactSummary()` 剝離，永不進入後續 context。 |
| **Permission Decision Provenance** | 每個 allow/deny 決策記錄來源（哪條 rule、哪個 hook、哪個 mode），不只記錄結果，也記錄原因。 |
| **Misparsing Validators** | 23 個 bash 安全驗證器中最關鍵的 7 個，偵測 `shell-quote` 函式庫與 bash 實際行為的解析差異。有執行優先權，不能被其他 validators 短路。 |
| **Anti-Distillation** | 商業防禦機制。在 tool schema 和 results 中注入假資料，防止第三方模型透過蒸餾學習 Claude Code 行為。 |
| **Cache Break Detection** | 雙階段診斷系統。Pre-call snapshot + Post-call 比較 `cacheReadTokens`，下降 > 5% 且 > 2,000 tokens 時診斷原因，共追蹤 12 種原因分類。 |
| **50-Message Cap** | 子 agent 訊息上限。源自 36.8GB 記憶體爆炸事件的教訓。 |
| **Capybara / Fennec / Numbat** | 內部代號。Capybara = Claude 4.6，Fennec = Opus 4.6，Numbat = 未發佈模型。 |

## 文件索引

| # | 文件 | 一句話描述 |
|---|------|----------|
| 00 | [Reading Guide](00-reading-guide.md)（本文件） | 導讀、閱讀路線圖、核心發現速覽、術語表 |
| 01 | [System Prompt](01-system-prompt.md) | 17 個 section 的 static/dynamic 分界與 cache 策略 |
| 02 | [Agent System](02-agent-system.md) | 6 個內建 agent、Coordinator Mode、Swarm/Teammate 系統 |
| 03 | [Tool System](03-tool-system.md) | 36 個工具、10 層執行管線、並發安全模型 |
| 04 | [Security](04-security.md) | 7 層縱深防禦、23 個 bash validators、Permission Model |
| 05 | [Context Management](05-context-management.md) | 壓縮策略、AutoDream 記憶整合、6 個記憶子系統 |
| 06 | [Feature Flags](06-feature-flags.md) | 82+ compile-time flags、KAIROS Mode、隱藏功能 |
| 07 | [Harness Engineering](07-harness-engineering.md) | 12 個可移植設計原則、成本模型 |
| 08 | [Hidden Features](08-hidden-features.md) | ULTRAPLAN、Buddy System、Anti-Distillation |
| 09 | [Key Takeaways](09-key-takeaways.md) | 最重要的發現與啟發 |
| 10 | [Security Vulnerabilities](10-security-vulns.md) | 5 個已知 CVE 分析 |
| 11 | [Community Analysis](11-community.md) | 社群反應、衍生項目、HN 討論 |
| 12 | [Source Code Analysis](12-source-code-analysis.md) | 源碼深度解析：架構圖、程式碼片段、設計模式 |
