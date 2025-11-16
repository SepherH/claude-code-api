
## MCP 使用指南

# MCP 使用指南（精簡版）
<!-- MCP Guide Version: 3.8.0 -->

## 🚨 核心原則

**一句話：能用內建工具解決的，絕不用 MCP；必須用 MCP 的，只用一個。**

- 99% 任務用內建工具（MCP 是昂貴例外，每次 2000-5000 Token）
- **🚫 禁用 WebSearch**：所有網路搜尋強制使用 Perplexity MCP（已有固定額度）
- **✅ MariaDB 記憶系統**：每個對話自動讀取與寫入記憶（使用 Bash 函數，非 MCP）

## ⚡ 快速決策流程

```mermaid
對話開始 → 自動讀取 MariaDB 記憶（cm_recent）
    ↓
內建工具能解決？ → 是 → 使用內建工具
    ↓ 否
程式碼語法/型別錯誤？ → IDE getDiagnostics
需要最新資料+AI分析？ → Perplexity（謹慎）
    ↓
對話結束 → 自動寫入重要決策/進度（cm_save）
```

## 📊 工具速查表

| 工具 | 用途 | 觸發條件 | 設定需求 |
|-----|------|---------|----------|
| **Perplexity** | **所有網路搜尋**（取代 WebSearch） | 任何需要網路資訊的查詢 | `export PERPLEXITY_API_KEY` |
| **Sequential Thinking** | 結構化深度推理 | 極度複雜分析、需要透明推理過程 | 無需設定 |
| **Semgrep** | 程式碼安全與品質掃描 | 程式碼審查、漏洞檢測、安全稽核 | 本地 CLI 服務（`semgrep mcp`） |
| **IDE** | 程式碼診斷/執行 | VS Code 語法錯誤 + Jupyter 執行 | VS Code 內建 |

## 🎯 智能選擇矩陣

| 場景 | 首選工具 | 備選 | 🚫 禁止 |
|------|---------|------|------|
| 讀取網頁內容 | WebFetch | - | Perplexity |
| 今日股價 | **Perplexity(ask)** | - | **WebSearch** |
| 新聞/即時資訊 | **Perplexity(ask)** | - | **WebSearch** |
| 技術趨勢分析 | **Perplexity(research)** | - | **WebSearch** |
| 深度研究(需引用) | **Perplexity(research)** | - | **WebSearch** |
| 複雜推理分析 | **Perplexity(reason)** | 內建分析 | **WebSearch** |
| 簡單架構決策 | 內建分析 | Perplexity(reason) | - |
| 極度複雜分析 | **Sequential Thinking** | 內建 Task Agent | - |
| Git 團隊分析 | **Sequential Thinking** | 內建 Task Agent | - |
| 多維度架構決策 | **Sequential Thinking** | 內建分析 | - |
| 程式碼錯誤 | 先看錯誤訊息 | IDE getDiagnostics | - |
| 程式碼安全檢查 | **Semgrep** | 手動審查 | - |
| 漏洞掃描 | **Semgrep** | 手動檢查 | - |
| 程式碼品質分析 | **Semgrep** | 手動檢查 | - |
| 檔案編輯 | 內建 Edit | - | - |

## 💡 實際範例（精選）

### Perplexity：三種模型（🚫 取代所有 WebSearch）
- **ask**：簡單查詢（股價、天氣、新聞、即時資訊）
- **research**：深度研究（技術趨勢、需引用來源）
- **reason**：複雜推理（多步驟分析、決策建議）

**使用原則：**
- ✅ 任何需要網路資訊的查詢都使用 Perplexity
- 🚫 **絕對禁止使用 WebSearch**（已被 Perplexity 完全取代）
- 💡 根據查詢複雜度選擇適當的模型（ask < research < reason）

### MariaDB 記憶系統：跨對話上下文管理（🤖 自動化執行）

#### 🎯 核心原則：每個對話的自動化流程

**使用 Bash 函數管理記憶，非 MCP（避免 Token 消耗）**

```
對話開始 → 🤖 自動讀取記憶 → 處理任務 → 🤖 自動寫入記憶 → 對話結束
   ↓              ↓                ↓              ↓
檢查上下文      載入歷史         執行工作      保存進度
```

**🤖 自動化規則（Claude 必須執行）**：
1. **對話開始**：收到用戶第一個訊息後，自動讀取最近記憶
2. **對話進行**：完成重要階段時，自動記錄決策/進度
3. **對話結束**：回應用戶前，自動寫入最終狀態

#### 📋 每個對話的自動化工作流程

**⚠️ 重要：所有記憶指令必須使用 `cmem` alias（透過 cm.sh 包裝腳本）**

**💡 記憶讀取規則**：
- `cm_recent` 和 `cm_search` 預設讀取 **2 週內**的記憶（基於 `updated_at`）
- 筆數上限為 **200 筆**（作為安全限制）
- 可根據需求手動指定筆數：`cmem cm_recent 50` 或 `cmem cm_search "關鍵字" 100`
- **優勢**：基於時間範圍，避免因專案迭代快速導致讀取筆數不一致

**1. 對話開始（🤖 自動執行）**
```bash
# 自動讀取最近記憶（2 週內，最多 200 筆）
cmem cm_recent

# 如需搜尋特定主題（2 週內，最多 200 筆）
cmem cm_search "關鍵字"

# 查看統計
cmem cm_stats
```

**2. 處理任務期間（持續記錄）**
```bash
# 記錄重要決策
cmem cm_save "decision-20250111-auth" \
  "決定使用 OAuth 2.0 + JWT，原因：安全性高且易於擴展" \
  "decision" "high"

# 記錄進度
cmem cm_save "progress-20250111" \
  "已完成：OAuth 整合、JWT 產生器；待辦：刷新機制、錯誤處理" \
  "progress" "normal"

# 記錄待辦事項
cmem cm_save "task-error-handling" \
  "實作 OAuth 錯誤處理：超時重試、token 刷新失敗處理" \
  "task" "high"
```

**3. 對話結束前（🤖 自動執行）**
```bash
# 保存最終狀態
cmem cm_save "session-summary-20250111" \
  "完成 OAuth 整合，下一步：實作錯誤處理與測試" \
  "progress" "high"
```

#### 🔍 記憶查詢技巧

```bash
# 讀取最近記憶（2 週內，最多 200 筆）
cmem cm_recent

# 搜尋特定主題（2 週內，最多 200 筆）
cmem cm_search "OAuth"
cmem cm_search "資料庫"

# 讀取特定記憶
cmem cm_get "decision-20250111-auth"

# 查看統計
cmem cm_stats
```

#### ⚠️ 最佳實踐與禁止事項

**✅ Claude 必須自動執行**：
- 🤖 **對話開始時自動讀取記憶**（使用 `cmem cm_recent`，2 週內最多 200 筆）
- 🤖 **對話結束前自動寫入記憶**（重要決策/進度）
- 🤖 **永遠使用 `cmem` alias**，絕不直接執行 cm_recent 等指令
- 🤖 使用日期前綴的 key（`category-YYYYMMDD-description`）
- 🤖 明確指定 category 和 priority
- 🤖 使用有意義的描述文字

**🚫 Claude 絕對禁止**：
- ❌ **直接執行 cm_recent、cm_save 等指令**（會導致 "_cm_mysql: command not found" 錯誤）
- ❌ 省略記憶讀取（每個對話都必須執行）
- ❌ 省略記憶寫入（重要工作必須記錄）
- ❌ 使用模糊的 key（如 "task1", "todo"）
- ❌ 忘記記錄重要決策與進度

#### 📊 完整工作流程範例

```bash
# === 對話開始 ===
# 1. 讀取最近記憶（2 週內，最多 200 筆）
cmem cm_recent

# 2. 檢查是否有相關歷史
cmem cm_search "MCP整合"

# === 處理任務 ===
# 3. 執行工作...

# 4. 記錄決策
cmem cm_save "decision-20250111-memory-system" \
  "改用 MariaDB 取代 Memory Keeper MCP，解決 SQLite 損壞問題" \
  "decision" "high"

# 5. 更新進度
cmem cm_save "progress-20250111" \
  "已完成：MariaDB 遷移、文件更新、自動化腳本" \
  "progress" "normal"

# === 對話結束 ===
# 6. 保存最終狀態
cmem cm_save "session-end-20250111" \
  "完成記憶系統遷移，下次：測試自動讀寫功能" \
  "progress" "high"
```

#### 🎓 Category 使用指南

| Category | 用途 | 範例 | Priority 建議 |
|----------|------|------|--------------|
| `decision` | 架構/技術決策 | "選用 Vue 3" | high |
| `progress` | 工作進度記錄 | "完成 50%" | normal |
| `task` | 待辦事項 | "實作錯誤處理" | high/normal |
| `note` | 一般筆記 | "記得更新文件" | normal |
| `error` | 錯誤記錄 | "API 限流問題" | high |
| `warning` | 警告資訊 | "此方法將棄用" | normal |

#### 💾 環境設定（必須先完成）

記憶系統需要先設定資料庫連線資訊，請在 `~/.zshrc` 或 `~/.bashrc` 中加入：

```bash
# Claude Memory 資料庫設定
export CM_DB_HOST='your-database-host'
export CM_DB_USER='your-database-user'
export CM_DB_PASS='your-database-password'
export CM_DB_NAME='claude_memory'

# 載入 Claude 啟動腳本（包含記憶函數）
source ~/Documents/Study/ai/claude_start.sh
```

**設定完成後重新載入：**
```bash
source ~/.zshrc
```

**測試連線：**
```bash
cm_test
```

### Sequential Thinking：結構化深度推理

#### 🎯 核心原則：透明、結構化的多步驟思考

**與內建思考的差異：**
- **Sequential Thinking MCP**：可見的、結構化的、逐步推理過程
- **Claude 內建思考**：隱藏的、自動的、一次性完成

#### 🔑 使用分界點（何時用 Sequential Thinking vs 內建工具）

**✅ 應該使用 Sequential Thinking MCP：**

1. **需要透明的推理過程**
   - 向團隊展示分析邏輯
   - 事後追溯「為什麼得出這個結論」
   - 需要解釋決策依據

2. **極度複雜的多維度分析**
   - 10+ 維度的技術方案比較
   - Git 團隊分析（成員貢獻、協作模式、品質趨勢、團隊定位）
   - 多步驟依賴的循環推理

3. **需要結構化拆解的任務**
   - 複雜編程任務的逐步分解
   - 數據分析的完整流程（收集→清洗→分析→驗證→結論）
   - 系統架構的深度評估

**❌ 不需要使用（內建工具足夠）：**

- 一般程式開發、Bug 修復
- 程式碼重構、文件撰寫
- 簡單架構決策（2-3 個方案比較）
- 單一維度的分析任務

#### 💡 實際應用範例

**範例 1：Git 團隊分析**
```
步驟1：收集 Git 資料（commit 歷史、PR 記錄、程式碼變更）
步驟2：分析 commit 頻率與時段分布
步驟3：分析程式碼變更規模與品質指標
步驟4：分析檔案變更模式與專長領域
步驟5：分析協作網絡與 PR 審查模式
步驟6：交叉驗證前面的發現
步驟7：綜合結論與團隊定位建議
```

**範例 2：多維度架構決策**
```
問題：選擇資料庫方案（PostgreSQL vs MySQL vs MongoDB）

步驟1：定義評估維度（效能、擴展性、成本、團隊熟悉度...）
步驟2：每個方案在各維度的評分
步驟3：考慮專案特性的權重調整
步驟4：分析長期維護成本
步驟5：考慮團隊能力與學習曲線
步驟6：風險評估與遷移成本
步驟7：最終推薦與理由
```

#### 🔄 與其他工具的配合

- **Sequential Thinking + Perplexity**：先用 Perplexity 收集資料，再用 Sequential Thinking 深度分析
- **Sequential Thinking + Task Agent**：Task Agent 收集資料，Sequential Thinking 進行結構化推理

#### ⚖️ 成本考量

- **Token 消耗**：高（每次數千 Token）
- **適用頻率**：低（每週或每月的重要決策）
- **價值回報**：高（避免重大決策失誤）

#### 📋 使用決策流程

```
遇到複雜問題
├─ 問題複雜度評估
│   ├─ 簡單/中等 → 使用內建工具或 Task Agent
│   └─ 極度複雜 → 繼續評估
├─ 是否需要透明推理？
│   ├─ 不需要 → 使用內建工具或 Task Agent
│   └─ 需要 → 繼續評估
├─ 是否值得投入高 Token 成本？
│   ├─ 不值得 → 使用內建工具或 Task Agent
│   └─ 值得 → 使用 Sequential Thinking MCP
```

### Semgrep：程式碼安全與品質掃描

#### 🎯 核心原則：在開發階段即時檢測安全問題

**與內建工具的差異：**
- **Semgrep MCP**：專業的靜態程式碼安全分析（SAST）
- **IDE getDiagnostics**：語法錯誤與型別檢查
- **手動審查**：耗時且容易遺漏安全問題

#### 🔑 使用時機（何時用 Semgrep vs 內建工具）

**✅ 應該使用 Semgrep MCP：**

1. **程式碼安全審查**
   - 檢測注入漏洞（SQL Injection、XSS、Command Injection）
   - 檢查不安全的 API 使用
   - 驗證身份驗證與授權機制

2. **程式碼品質檢查**
   - 程式碼異味（Code Smells）
   - 技術債務識別
   - 最佳實踐違規

3. **自動化安全稽核**
   - Pull Request 前的安全檢查
   - CI/CD 流程整合
   - 定期安全掃描

**❌ 不需要使用（內建工具足夠）：**

- 語法錯誤（IDE 即可）
- 型別檢查（TypeScript/Python 型別系統）
- 簡單的 Linting（ESLint、Pylint 等）
- 格式化問題（Prettier、Black 等）

#### 💡 實際應用範例

**範例 1：檢測 SQL Injection 漏洞**
```
情境：審查一段資料庫查詢程式碼

請求：「請使用 Semgrep 檢查這段程式碼是否有 SQL Injection 漏洞」

Semgrep 會：
1. 掃描程式碼中的 SQL 查詢
2. 識別未經參數化的查詢
3. 標記潛在的注入點
4. 提供修復建議（使用參數化查詢）
```

**範例 2：檢查身份驗證問題**
```
情境：API 端點安全審查

請求：「掃描所有 API 路由，檢查是否有未加身份驗證的敏感操作」

Semgrep 會：
1. 分析路由定義
2. 識別敏感操作（刪除、修改等）
3. 檢查是否有認證中介層
4. 報告未保護的端點
```

**範例 3：程式碼品質掃描**
```
情境：重構前的程式碼審查

請求：「分析整個專案的程式碼品質，找出重複程式碼和潛在問題」

Semgrep 會：
1. 掃描整個程式碼庫
2. 識別重複的程式碼片段
3. 標記違反最佳實踐的地方
4. 提供重構建議
```

#### 🔄 與其他工具的配合

- **Semgrep + IDE getDiagnostics**：先用 IDE 修正語法，再用 Semgrep 檢查安全
- **Semgrep + Sequential Thinking**：複雜的安全架構決策分析

#### ⚖️ 成本考量

- **Token 消耗**：中等（取決於掃描範圍）
- **執行時間**：快速（秒級完成）
- **適用頻率**：高（每次修改程式碼後都可使用）
- **價值回報**：高（預防安全漏洞）

#### 📋 使用決策流程

```
撰寫/修改程式碼
├─ 是否涉及敏感操作？
│   ├─ 是（資料庫、身份驗證、輸入處理）→ 使用 Semgrep
│   └─ 否 → 評估是否需要品質檢查
├─ 是否為重要功能？
│   ├─ 是 → 使用 Semgrep 進行全面掃描
│   └─ 否 → 基本 IDE 檢查即可
└─ Pull Request 前 → 強烈建議使用 Semgrep
```

#### 🚀 快速啟動

**本地啟動（推薦）：**
```bash
# 安裝 Semgrep（如果尚未安裝）
pip install semgrep

# 啟動 MCP Server
semgrep mcp --transport streamable-http --port 8000
```

**⚠️ 注意：**
- 舊版 Docker 映像檔 (`ghcr.io/semgrep/mcp`) 已被官方廢棄
- 請使用本地 `semgrep mcp` 指令啟動服務
- `claude_start.sh` 會自動檢查並啟動 Semgrep MCP Server

**使用範例：**
```
# 直接對話請求
「請使用 Semgrep 掃描目前的程式碼，檢查是否有安全漏洞」

# 特定檢查
「檢查 auth.py 檔案是否有身份驗證相關的安全問題」

# 全專案掃描
「掃描整個專案，找出所有 XSS 和 SQL Injection 風險」
```

## 🔍 快速檢查清單

### 使用 MCP 前必問
- [ ] 內建工具試過了嗎？
- [ ] 同時滿足多個條件嗎？
- [ ] 值得消耗數千 Token 嗎？

## ⚠️ 常見錯誤

| ❌ 錯誤 | ✅ 正確 |
|---------|---------|
| 🚫 使用 WebSearch | **強制使用 Perplexity** |
| 🚫 Perplexity 後用 WebSearch 確認 | Perplexity 已足夠 |
| 簡單網頁用 Perplexity | 用 WebFetch |
| 預防性使用 MCP | 內建優先 |

## 📌 記住

1. **內建是常態，MCP 是例外**（99% vs 1%）
2. **🚫 WebSearch 已禁用**：所有網路搜尋強制使用 Perplexity
3. **高門檻**：必須同時滿足多個條件
4. **成本意識**：每個 MCP = 數千 Token（Perplexity 有固定額度）

## 🚀 專案類型策略

| 專案類型 | 優先工具組 |
|---------|-----------|
| 前端開發 | IDE + **Semgrep** |
| Python 分析 | IDE executeCode + Perplexity |
| 系統架構設計 | **Sequential Thinking** + Perplexity |
| Git 團隊分析 | **Sequential Thinking** |
| 複雜演算法 | IDE + 內建工具 |
| API 開發 | IDE + **Semgrep** |
| 安全稽核 | **Semgrep** |
| 程式碼審查 | **Semgrep** + Sequential Thinking (複雜分析) |
| 重大技術決策 | **Sequential Thinking** + Perplexity |

## 📝 工具參數速記

### Perplexity
- `perplexity_ask/research/reason({messages: [{role, content}]})`

### Sequential Thinking
- 使用方式：在對話中明確要求「使用 Sequential Thinking 進行分析」
- 特點：自動拆解為多個思考步驟，每步驟可見
- 最佳實踐：用於複雜的多維度分析與決策

### Semgrep
- 本地啟動：`semgrep mcp --transport streamable-http --port 8000`
- 安裝方式：`pip install semgrep`
- ⚠️ 舊版 Docker 映像檔已廢棄，請使用本地 CLI 版本
- 使用方式：「請使用 Semgrep 掃描 [檔案/專案]」
- 常見請求：
  - 「檢查這段程式碼是否有 SQL Injection 漏洞」
  - 「掃描整個專案，找出所有安全問題」
  - 「分析 auth.py 檔案的身份驗證安全性」
- 最佳實踐：Pull Request 前掃描，確保程式碼品質

---

## 🎯 網路搜尋決策樹

```
需要網路資訊？
├─ 靜態網頁內容 → WebFetch
└─ 需要搜尋/分析 → Perplexity (🚫 禁用 WebSearch)
    ├─ 簡單查詢 → ask
    ├─ 深度研究 → research
    └─ 複雜推理 → reason
```

---

> **核心理念：MCP 是昂貴的最後手段，不是便利工具**
> **🚫 WebSearch 已被 Perplexity 完全取代（有固定額度，無需擔心成本）**