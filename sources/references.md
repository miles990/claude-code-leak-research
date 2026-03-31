# References

## 學術論文

| 論文 | 作者 | 連結 | 相關性 |
|------|------|------|--------|
| Sleep-time Compute | UC Berkeley / Letta | arXiv:2504.13171 | AutoDream 的理論基礎 |

## Anthropic 官方

| 資源 | URL |
|------|-----|
| Effective Harnesses for Long-Running Agents | https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents |
| npm package | `@anthropic-ai/claude-code` (v2.1.88 → v2.1.89) |

## 技術框架參考

| 概念 | 定義者 | 說明 |
|------|--------|------|
| Context Engineering | Martin Fowler | 策展模型看到的東西以獲得更好結果 |
| Harness Engineering | Phil Schmid / HumanLayer | 設計 AI 模型周圍的作業系統層 |
| Model=CPU, Context=RAM, Harness=OS, Agent=App | 社群共識 | 類比框架 |

## 工具和技術

| 工具 | 用途 |
|------|------|
| Bun bundler | 洩漏根因（source map 預設生成） |
| GrowthBook | Runtime feature flags |
| tree-sitter | AST 解析（安全層） |
| shell-quote | Bash 指令解析（misparsing 攻擊向量） |
| bwrap (bubblewrap) | Linux sandbox |
| sandbox-exec | macOS sandbox |
| AsyncLocalStorage | In-process agent 隔離 |
