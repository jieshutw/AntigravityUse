---
description: "Antigravity IDE 連接公司 MS365 MCP Server 的設定流程。當同事要在 Antigravity 使用公司 Microsoft 365 工具（Outlook/Calendar 等）時套用。"
---

# MS365 MCP Server — Antigravity IDE 設定流程

**Server 位址**：`https://www.coss.com.tw:8443/mcp`

---

## Step 1 — 取得設定檔

向 **jieshu** 索取 `mcp_config.json`，將其放到以下路徑（若目錄不存在請自行建立）：

```
~/.gemini/config/mcp_config.json
```

Windows 實際路徑：
```
C:\Users\<你的帳號>\.gemini\config\mcp_config.json
```

---

## Step 2 — 開啟 Antigravity 並進行認證

1. 啟動 Antigravity IDE
2. 畫面上方出現 **MCP Error** 提示 → 點擊它
3. 選擇 **View MCP Settings**
4. 往下捲動，找到 **ms365** 項目
5. 點擊 **Authenticate**
6. 瀏覽器自動開啟 Microsoft 365 登入頁面
7. 用**公司帳號**登入（`@coss.com.tw`）
8. 登入成功後瀏覽器顯示「Authentication Successful」

---

## Step 3 — 確認連線

回到 Antigravity，ms365 工具應已可正常使用。

---

## 常見問題

### ❌ 找不到 MCP Error 提示

確認 `mcp_config.json` 路徑正確，且檔案內容完整（重新向 jieshu 索取）。

### ❌ 登入後仍顯示錯誤

重新啟動 Antigravity 再試一次。
