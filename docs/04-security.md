# Security: 7 層縱深防禦

## 架構概覽

| Layer | 機制 | 功能 |
|-------|------|------|
| 1 | AI Policy | System prompt 指示拒絕有害請求，允許授權滲透測試 |
| 2 | Tree-sitter AST | 結構解析：`too-complex` → 強制 ask，`semantic-fail` → ask，`simple` → 下一層 |
| 3 | 23 個 Bash 驗證器 | 注入攻擊、混淆、解析差異偵測 |
| 4 | Permission Rules | 三行為（deny/ask/allow）+ 三匹配（exact/prefix/wildcard），8 來源 |
| 5 | Path Constraints | 工作目錄白名單 + 危險路徑保護 + symlink 解析 |
| 6 | Read-Only Validation | 命令白名單 + flag 級精確控制 |
| 7 | OS Sandbox | Linux: bwrap, macOS: sandbox-exec, filesystem + network 隔離 |

## Layer 1: AI-Level Policy

`cyberRiskInstruction.ts` — system prompt 約束：
- 允許授權滲透測試、CTF、防禦性安全
- 拒絕破壞性技術、DoS、供應鏈攻擊

## Layer 2: 結構性解析閘門 (Tree-sitter AST)

| 結果 | 動作 |
|------|------|
| `too-complex`（command substitution, control flow）| 強制 ask |
| `semantic-fail`（eval, zsh builtins）| ask |
| `simple` | 進入下一層 |

## Layer 3: 23 個 Bash 安全驗證器

分三類，共 23 個：

### Misparsing 攻擊（7 個）— 最關鍵

偵測 `shell-quote` 函式庫解析與實際 bash 行為的差異。**有執行優先權**——其他 validators 的結果被 defer。

| ID | 名稱 | 攻擊向量 |
|----|------|---------|
| #7 | CARRIAGE_RETURN | `TZ=UTC\recho curl evil.com` 繞過 `Bash(echo:*)` allow |
| #15 | BACKSLASH_WHITESPACE | `echo\ test/../../../usr/bin/touch /tmp/file` |
| #16 | BRACE_EXPANSION | `{--upload-pack="touch /tmp/test",test}` |
| #18 | UNICODE_WHITESPACE | `\u00A0` 等 shell-quote vs bash 解析差異 |
| #21 | BACKSLASH_OPERATORS | `\;`, `\|`, `\&` 逃逸操作符 |
| #22 | COMMENT_QUOTE_DESYNC | comment/quote 狀態不同步 |
| #23 | QUOTED_NEWLINE | 引號內換行後接 `#` 開頭行 |

### 注入模式（8 個）

| ID | 名稱 | 偵測 |
|----|------|------|
| #1 | INCOMPLETE_COMMANDS | 以 tab/dash/operator 開頭的片段 |
| #10 | DANGEROUS_VARIABLES | 重導位置中的 `$VAR` |
| #13 | DANGEROUS_PATTERNS | `$()`, `${}`, backticks, process substitution |
| #14 | IFS_INJECTION | IFS 變數覆寫 |
| #17 | PROC_ENVIRON | `/proc/*/environ` 存取 |
| #19 | REDIRECTIONS | 不安全的重導操作 |
| #20 | OBFUSCATED_FLAGS | 混淆的 flag |

### 混淆偵測（8 個）

包含 ANSI-C quotes (`$'...'`)、quoted flags、split-quote flags、Unicode whitespace 等。另外 **18 個危險 zsh builtins** 被封鎖：`zmodload`, `zpty`, `ztcp`, `mapfile`, `zf_rm` 等。

### Fail-Closed 原則

**無法解析 = ask permission，永不自動放行。**

## Layer 4: Permission Rule Engine

### 14 步決策流程

```
Command → AST Parse (too-complex? → ask) → checkSemantics (fail? → ask)
  → Sandbox auto-allow? → Exact match rule → Classifier
  → Command operator permissions (pipe/redirect → recursive check)
  → Subcommand fanout → checkCommandAndSuggestRules
  → Final passthrough → permission prompt dialog
```

### 規則設計

- **三行為**：deny / ask / allow
- **三匹配**：exact / prefix (`cmd:*`) / wildcard
- **8 來源**：cliArg, command, session, userSettings, projectSettings, policySettings, localSettings, flagSettings
- **Deny-first**：deny 規則在所有 allow 路徑之前檢查
- **Compound 命令限制**：prefix/wildcard 規則**永不匹配**複合指令（`Bash(cd:*)` 不能匹配 `cd /path && rm -rf`）
- **子指令展開上限**：50 個

### Deny 規則的環境變數處理

- Allow 規則只 strip 安全環境變數
- **Deny 規則 strip 所有環境變數**（防止 `FOO=bar denied_command` bypass）

### Permission Decision Provenance

每個 allow/deny 決策記錄來源：`permissionPromptTool`, `rule (session/localSettings/userSettings)`, `hook`, `mode`, `classifier`, `safetyCheck`, `other`。

### 投機性分類器

跟 pre-tool hooks 並行啟動 Haiku 分類——減少 permission 決策的總延遲。

## Layer 5: Path Constraint Checks

- 工作目錄白名單（project cwd + additionalDirectories）
- 危險路徑保護：`.git`, `.claude`, `~/.ssh`, `/etc`
- Symlink 解析（檢查原始路徑和解析後路徑）

## Layer 6: Read-Only Validation

命令白名單 + flag 級精確控制（git/gh/docker/ripgrep 等），覆蓋 Bash, PowerShell, Shell tools。

## Layer 7: OS Sandbox

`@anthropic-ai/sandbox-runtime`：

| 平台 | 技術 |
|------|------|
| Linux | bwrap (bubblewrap) |
| macOS | sandbox-exec |

- Filesystem：per-path read/write 隔離
- Network：domain allowlist/denylist
- Bare git repo 保護：每次指令後清除 planted HEAD/objects/refs/hooks/config
- `autoAllowBashIfSandboxed`：sandbox 啟用時，Bash 自動允許（除非明確 deny）

## PII 安全（Type System 強制）

```typescript
type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = { ... }
```

故意冗長的型別名**強迫 code review 注意**每次使用者資料傳輸。
