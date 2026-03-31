# Security Vulnerabilities: 5 Known CVEs

## 概覽

所有 CVE 都是 **boundary/transition 攻擊**——發生在信任邊界切換的時刻。

## CVE 列表

### CVE-2026-21852：信任確認前 API Key 洩漏

**問題**：API keys 在信任確認對話完成前就被惡意 repo 設定洩漏。

**攻擊面**：
- 使用者 clone 一個惡意 repo
- 在信任對話出現前，repo 的配置已被讀取
- API keys 可被提取

**邊界類型**：trust confirmation boundary

### CVE-2025-59828：Yarn Config 預執行

**問題**：Yarn config 在 directory-trust 對話前就被執行。

**攻擊面**：
- 惡意 repo 包含 `.yarnrc.yml` 配置
- 在使用者確認信任目錄前，yarn config 已被載入並執行
- 可能導致任意程式碼執行

**邊界類型**：directory trust boundary

### CVE-2025-58764：Context 繞過 Approval Prompts

**問題**：惡意 context 可以繞過 approval prompts。

**攻擊面**：
- 精心構造的 context 訊息
- 繞過正常的使用者確認流程
- 可能在無使用者意識的情況下執行操作

**邊界類型**：approval/permission boundary

### CVE-2025-64755：Sed Parser 唯讀模式寫檔

**問題**：Sed parser 缺陷允許在唯讀模式下任意寫檔。

**攻擊面**：
- 精心構造的 sed 指令
- 繞過唯讀模式限制
- 可寫入任意檔案

**邊界類型**：read-only/write boundary

### CVE-2025-52882：WebSocket 任意來源

**問題**：任意來源的 WebSocket 連線暴露編輯器狀態。

**攻擊面**：
- WebSocket 未驗證來源
- 任何網頁可連接到 Claude Code 的 WebSocket
- 暴露編輯器狀態和可能的敏感資訊

**邊界類型**：origin/CORS boundary

## 共同模式

所有 5 個 CVE 的共同特徵：

1. **發生在邊界切換時**：trust transition, permission boundary, mode boundary, origin boundary
2. **時序問題**：在保護機制生效「之前」就有操作發生
3. **源碼洩漏讓這些攻擊面的分析成本降為幾乎零**

## 安全分析評估

**Penligent 安全報告**指出：源碼洩漏讓所有 boundary/transition 攻擊面更容易分析，對攻擊者產生**不對稱優勢**——防禦者需要修補所有邊界，攻擊者只需找到一個。
