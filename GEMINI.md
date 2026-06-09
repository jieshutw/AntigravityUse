# Google Antigravity - Workspace Rules
本工作區的自訂 MCP 工具（coss-mcp 與 ms365）已模組化為自訂技能（Skills）。當使用者要求操作公司內部系統、資料庫、工單或 M365 相關功能時，請主動載入並遵循對應技能資料夾中的 `SKILL.md` 說明。

## 👥 使用者脈絡與記憶設定
在對話開始或進行中，請遵循以下流程：
1. **讀取背景偏好**：每次開始對話時，請主動閱讀 [_context/about-me.md](file:///d:/agy/_context/about-me.md) 以了解使用者的角色、工作偏好與習慣。
2. **參考工作規範**：當執行特定類型的任務時（如網頁製作或輸出 HTML），請主動檢查並遵循 [_context/rules/](file:///d:/agy/_context/rules/) 資料夾底下的相關偏好設定（例如 [html-preferences.md](file:///d:/agy/_context/rules/html-preferences.md)）。
3. **遵守與更新教訓**：
   * 遵守 [_context/lessons-learned.md](file:///d:/agy/_context/lessons-learned.md) 中記錄的所有核心通病與過去學到的教訓。
   * 如果在對話或任務執行中犯錯、或使用者糾正了您的偏好，請在對話結束前主動更新 [lessons-learned.md](file:///d:/agy/_context/lessons-learned.md)，記錄新學到的教訓。

## 🛠️ 工作方式
- 遇到不確定的地方，直接問我，不要猜
- 完成每個步驟後告訴我進度
- 如果任務太大，建議我拆成小步驟再執行
- 不輸出廢話，直接切入重點

## 🛡️ 安全底線（絕對不可跳過）
- 未經我確認，不刪除任何檔案
- 覆蓋已有的檔案前，必須先問我確認
- 把重要設定存到檔案之前，先讓我看內容

## 📂 檔案存放
- 所有工作檔案一律存在我選的工作資料夾裡，不存在其他地方
- 跟某個專案相關的所有檔案（包含輸出成果）→ projects/專案名稱/ 底下
- 一次性任務、不屬於任何專案的輸出 → outputs/

## 📄 輸出格式
- 文件輸出一律用 HTML 格式（.html），不用 Word（.docx）
- 輸出 HTML 前，先讀取 _context/rules/html-preferences.md 確認風格設定

## 🗣️ 語言
- 請用繁體中文和我溝通
