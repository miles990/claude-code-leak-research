# Hidden Features

## ULTRAPLAN

Remote session 跑 **Opus 4.6**，**30 分鐘 thinking time**。

- 本地終端每 3 秒輪詢
- 哨兵值 `__ULTRAPLAN_TELEPORT_LOCAL__` 返回結果
- 把 test-time compute 推到極致

## Buddy System（寵物系統）

Tamagotchi 風格的陪伴寵物：

- **確定性 Mulberry32 PRNG**（per-user seed）
- **18 個物種**，稀有度分級
- **1% shiny 機率**
- 程序生成的 5-stat 檔案
- ASCII art

工程師的浪漫，藏在 feature flag `BUDDY` 後面。

## Undercover Mode

程式碼中有明確指令：在開源 repo 操作時**清除所有 AI 痕跡**的 git commit 訊息。

## 情緒偵測過濾器

`userPromptKeywords.ts` 中的 regex 情緒偵測過濾器。

HN 討論中：
- **bkryza** 首先發現
- **pprotas** 懷疑該 regex 本身是 LLM 生成的（「vibe-coded」）
- 多人辯護 regex 優於 LLM call 做情緒偵測——「免費 vs GPU 計算」

## Anti-Distillation

`ANTI_DISTILLATION_CC` + `tengu_anti_distill_fake_tool_injection`

- 在 tool schema 和 results 中**注入假資料**
- 防止第三方模型透過蒸餾學習 Claude Code 行為
- 不是技術優雅的方案，是實際的商業防禦
- 連結：constraint provenance corruption 的另一個案例

## Deterministic ID Generation

Message IDs 從 UUIDs 確定性推導（不是隨機），防止 ID 變更破壞 cache：

```typescript
function deriveShortMessageId(uuid) {
  return parseInt(uuid.replace(/-/g, '').slice(0, 10), 16).toString(36).slice(0, 6)
}
```

## 隱藏指令

| 指令 | 功能 |
|------|------|
| `/heapdump` | 記憶體分析 |
| `/break-cache` | Prompt cache 中斷 |
| `/ctx_viz` | Context 視覺化 |
| `/debug-tool-call` | 工具呼叫除錯 |

## Capybara 第八版 False Claims Rate

從原始碼中發現：Claude 4.6（代號 Capybara）第八版的 **false claims rate 為 29-30%**。
