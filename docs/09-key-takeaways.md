# Key Takeaways

## 最大收穫

### 1. Claude Code 的 Harness 本質是 Context Engineering

不是寫更好的 prompt，而是**精密管理什麼資訊在什麼時候出現在 context window 中**。

12 個設計原則中：
- **3 個直接關於 cache/context**（P1 Cache 穩定, P6 多層壓縮, P7 動態工具載入）
- **3 個間接相關**（P5 Messages 語義型別, P9 Bootstrap singleton, P12 Error as context）

### 2. 多 Agent 的真正挑戰是 Communication Overhead

- Swarm 的 mailbox 系統、permission synchronization、cleanup 機制的複雜度遠超單 agent
- 50-message cap 是從真實災難（36.8GB）學來的
- Google Research 量化：independent multi-agent = 17.2x 錯誤放大

### 3. AutoDream 是最成熟的記憶整合實作

- 四階段整合 prompt（Orient → Gather → Consolidate → Prune）
- 三層閾值防護
- 失敗回滾設計
- Production-tested：913 sessions / 9 分鐘

### 4. Anti-Distillation 反映 Anthropic 的真實恐懼

在 tool schema 和 results 中注入假資料——不是技術優雅的方案，而是實際的商業防禦。

### 5. KAIROS Mode 預示 Agent 未來

Daemon + background sessions + push notifications + GitHub webhooks。不是 coding agent 了，是 **autonomous digital worker**。

### 6. Harness-Model 耦合是雙面刃

Opus 4.6 在 Claude Code 排 #33，但在替代 harness 排 #5。為一個模型過度最佳化反而限制遷移性。

## 最驚人的技術發現

### System Prompt 是 Branded Type

```typescript
type SystemPrompt = readonly string[] & { __brand: 'SystemPrompt' }
```

用 TypeScript 的型別系統在**編譯時**防止任意字串被當 system prompt 傳入。

### 壓縮的反工具呼叫防禦

Sonnet 4.6 的 adaptive thinking 有 **2.79%** 機率在壓縮時嘗試呼叫工具（vs 4.5 的 0.01%）。所以壓縮 prompt 前後加了 `NO_TOOLS_PREAMBLE` 和 `NO_TOOLS_TRAILER`。

### Misparsing Validators 有執行優先權

7 個 misparsing validators 偵測 `shell-quote` 跟 bash 的行為差異。其他 validators 的結果被 defer，防止 short-circuit 遮蔽更危險的攻擊。

### `isConcurrencySafe(input)` 是 Input-Dependent

不是「這工具安全嗎」而是「這輸入 + 這工具安全嗎」。

### `DANGEROUS_` 前綴自我文件化

任何 cache-breaking 改動強制留 `_reason` 字串。

### `<analysis>` Scratchpad

壓縮時模型先推理再摘要，推理部分丟棄——省 token 又提升品質。

## 值得注意的設計決策

### 高優先級（通用 agent 可直接採用）

1. **System Prompt Static/Dynamic Boundary** — 避免 2^N cache variant 爆炸
2. **Tool Concurrency Safety 自宣告模式** — input-dependent 宣告
3. **Error Messages as Model Context** — error = 對 model 的下一步指示
4. **Context Compaction 9-section 結構** — 特別是「All user messages 逐條列出」
5. **Coordinator Synthesis 階段** — 必須自己理解，不能委派理解
6. **Permission Decision Provenance** — 記錄每個決策的**為什麼**
7. **AutoDream 三層閾值 + 失敗回滾** — 防止過度整合和並發問題

### 中優先級（特定場景有用）

8. **Deferred Tool Loading** — 工具多時按需載入 schema
9. **PII Safety via Branded Types** — 用型別系統強制 review
10. **Subagent 50-message Cap** — 任何子 agent 都需要硬上限
11. **Mailbox Communication System** — filesystem-based async messaging

## 需要追蹤的風險

1. **Source map 外洩不等於永久 access**：Anthropic 會修改內部實作，v2.1.88 分析有時效性
2. **Feature flags 背後的功能可能永遠不上線**：82 個 flag 中很多可能是實驗性質
3. **claude-code-research 的分析是第三方逆向工程**：可能有誤讀或過度詮釋
