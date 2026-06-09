# Antigravity AI 助理使用指南
# Antigravity AI 助理使用指南

歡迎使用 Antigravity！這是一個強大的 AI 助理，基於 Google Gemini 模型，能像聊天機器人一樣回答問題，並能直接協助您處理本機電腦上的工作。

## ✨ 特色與優勢
- **極大免費額度**：Google 提供目前所有 AI 中最多的免費使用額度，用量每週重置。
- **靈活切換模型**：當目前模型的額度用完時，可自由切換至其他仍有額度的模型。
- **簡易登入**：只需登入 Google 帳號即可開始使用。
- **本地工作代理 (Agent)**：不僅能回答問題，還能讀寫您授權的本地檔案、執行指令，協助您自動化日常工作。

---

## 💾 安裝說明
本工具**不需管理員權限**，您可以自行選擇以下其中一種版本安裝。建議使用**命令列版**，佔用電腦資源較少。

### 1. 命令列版 (推薦)
1. 將壓縮檔解壓縮至 `D:` 槽根目錄，使其路徑呈現為 `D:\agy`。
2. 進入 `D:\agy` 資料夾，執行 [Antigravity CLI.bat](file:///d:/agy/Antigravity%20CLI.bat) 進行安裝。

### 2. 桌面版
* 檔案路徑：`\\Secure FTP\CossNAS\share\CACHEDEV1_DATA\Documents\07 工具軟體區\AI\Antigravity-x64.exe`
* 直接執行該安裝檔即可。

---

## 🚀 啟動與使用方式

### 啟動 AI 助理
您可以使用以下兩種方式之一來叫出 AI 助理：

* **方式 A：使用 Windows 命令提示字元 (cmd)**
  1. 啟動 `cmd`。
  2. 切換到工作目錄：
     ```cmd
     cd /d D:\agy
     ```
  3. 輸入 `agy` 並按 Enter 鍵啟動。

* **方式 B：使用 Total Commander**
  1. 在 Total Commander 中切換至 `D:\agy` 目錄。
  2. 在下方的命令列（`D:\agy>` 後面）直接輸入 `agy` 並按 Enter 鍵即可啟動。

> [!IMPORTANT]
> **工作目錄限制與安全機制**
> - `D:\agy` 為 AI 的預設工作目錄。
> - 請將要交給 AI 處理或修改的檔案放置於 `D:\agy` 目錄下。
> - 為了您的系統安全，AI **無法主動讀寫工作目錄以外的檔案**，除非您在對話中另外進行明確的授權。

---

## 📂 專案檔案說明

專案目錄中包含以下重要檔案與設定，可協助您自訂 AI 助理的行為：

| 檔案/路徑 | 說明 |
| :--- | :--- |
| [GEMINI.md](file:///d:/agy/GEMINI.md) | **AI 工作規則設定檔**。依據《數位時代》教學[《同事都在用AI做事？Claude Cowork完整教學，教你一步步打造AI Agent超強工作流》](https://www.bnext.com.tw/article/90369/how-to-claude-cowork-6-step)所產生的 Agent 運作規範。 |
| [_context/about-me.md](file:///d:/agy/_context/about-me.md) | **關於我範本**。請務必將此檔案內容修改為您個人的真實資訊（例如：職業、進行中的專案、工作偏好與習慣），讓 AI 在每次對話前都能先了解您的需求與偏好。 |
| [customer_service_guide.md](file:///d:/agy/customer_service_guide.md) | **客服使用範例**。由 AI 產生的客服引導說明文件，供您參考。 |
| [ms365-antigravity-setup.md](file:///d:/agy/ms365-antigravity-setup.md) | **Microsoft 365 MCP 安裝說明**。引導您設定 M365 整合，設定完成後 AI 即可協助讀寫 Outlook 信件。 |
| [mcp_config.json](file:///d:/agy/mcp_config.json) | **MCP 系統設定檔**。請將此檔案複製到 `C:\Users\<您的電腦帳號>\.gemini\config\mcp_config.json`。此設定啟用了 `coss-mcp` 功能，讓 AI 可以讀取工單、下載文件，並進行資料庫查詢（需於 `.61\c\s_coss\cossdb.ini` 指定 section）。詳細說明可參閱 `.agents` 目錄底下的 Markdown 文件。 |

---

## 🛠️ 常用指令

### 在 Windows 系統命令列 (cmd) 中
- `agy update`：更新 Antigravity 程式至最新版本。

### 在 agy 互動介面中
- `/model`：切換目前使用的 AI 模型。
- `/usage`：查看目前已使用的額度與賸餘量。
- `/mcp`：查看與管理 MCP 套件（可在此進行 Microsoft 365 的登入與認證）。

