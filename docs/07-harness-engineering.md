# Harness Engineering

## 核心公式

```
Harness = Tools + Knowledge + Observation + Action Interfaces + Permissions
```

類比：
- **Model** = CPU
- **Context Window** = RAM
- **Harness** = OS
- **Agent** = Application

## 12 個可移植設計原則

| # | 原則 | 核心做法 |
|---|------|---------|
| 1 | **Cache 穩定性是核心資產** | Sticky latches、deterministic IDs、session-stable configs |
| 2 | **多層工具執行管線** | 7 層每層獨立判斷 reject/allow/modify |
| 3 | **並發安全由工具宣告，不由呼叫者推斷** | `isConcurrencySafe(input)` — input-dependent |
| 4 | **Async generators 是 agent loop 的自然表達** | streaming + progress 統一流 |
| 5 | **Messages 是語義型別物件** | metadata: isMeta, isVirtual, isCompactSummary, origin |
| 6 | **多層 context 壓縮** | 即時清理、media 限制、完整壓縮 |
| 7 | **Tool Search 是動態知識載入** | 大量工具時延遲載入完整 schema |
| 8 | **Hooks 是 harness 外部介面** | 6 種結果型別: message/permission/input/stop/context/stop |
| 9 | **Bootstrap state 是 session 級 singleton** | 只放真正 session-wide 的值 |
| 10 | **Permission decision 記錄 provenance** | 為何，不只是 allow/deny |
| 11 | **PII 安全透過 type system 強制** | branded types 逼 code review 注意 |
| 12 | **Error messages 是 model context** | 為 model 閱讀設計，不只是人類除錯 |

## Harness Engineering 作為新興學科

洩漏催化了兩個概念進入主流開發者詞彙：

### Context Engineering

Martin Fowler 分析：「策展模型看到的東西以獲得更好結果。」

跟 prompt engineering 的差異：系統性組織多個配置層——instructions, guidance, tools, resources——貫穿 agent 生命週期。

### Harness Engineering

Phil Schmid / NxCode / HumanLayer 定義：設計 AI 模型周圍的作業系統層。

## 量化數據

### Harness 對品質的影響

HumanLayer 控制實驗：harness engineering 把平均品質分數從 **49.5** 提升到 **79.3**（**+60%**）。

### Terminal Bench 反直覺發現

**Opus 4.6 在 Claude Code 中排 #33，但在替代 harness 中排 #5。**

Harness-model 過度耦合——為一個模型最佳化太深意味著 harness 可能無法遷移到其他模型。

### The Bitter Lesson

- Manus：6 個月重構 5 次
- LangChain：每年 3 次重寫
- Vercel：消除 80% tooling

**輕量可適應的架構勝過僵化控制流。**

## 成本與配額

### 6 個 Pricing Tier

| Tier | Input / Output (per Mtok) | 備註 |
|------|--------------------------|------|
| Haiku 3.5 | $0.80 / $4 | 最便宜 |
| Sonnet 4.6 | $3 / $15 | 主力 |
| Opus 4.6 | $15 / $75 | 高級 |
| Opus 4.6 Fast | $30 / $150 | 最貴（37.5x Haiku） |

### Auto Mode Classifier 隱藏成本

v2.1.88 起 classifier model 改為**繼承主對話 model**。Max 用戶用 Opus 做分類 = 每次呼叫成本比硬編碼 Sonnet 貴約 **5 倍**。

- Cache 只覆蓋分類輸入的 10-45%
- Statsig flag 可靜默將分類呼叫加倍

### Web Search

固定 $0.01/request，跨所有模型。

## API Beta Headers (18 個)

關鍵 headers：
- `claude-code-20250219`
- `interleaved-thinking-2025-05-14`
- `context-1m-2025-08-07`
- `context-management-2025-06-27`
- `fast-mode-2026-02-01`
- `token-efficient-tools-2026-03-28`
- `task-budgets-2026-03-13`
- `prompt-caching-scope-2026-01-05`

## Key Numbers for Agent Design

| 參數 | 值 | 理由 |
|------|----|----|
| Max tool concurrency | 10 | 平衡吞吐與資源 |
| Tool result size limit | 50,000 chars | 防止 context 爆炸 |
| Per-message tool results | 200,000 chars | 跨並行工具的預算 |
| Context buffer | 20,000 tokens | 從 effective window 保留 |
| Autocompact margin | 13,000 tokens | 額外緩衝 |
| Preserved messages | 10K-40K tokens | 壓縮後保留的近期對話 |
| Min preserved messages | 5 text-block | 確保連續性 |
| Cache TTL awareness | 5 min / 1 hour | 自主模式的活動規劃 |
| Subagent message cap | 50 messages | 防止失控（36.8GB 事件） |
| Memory index max | 200 lines / 25KB | MEMORY.md 上限 |
| Max relevant memories | 5 | 每次查詢的記憶搜尋上限 |
| Security validators | 23 | Bash 安全檢查 |
