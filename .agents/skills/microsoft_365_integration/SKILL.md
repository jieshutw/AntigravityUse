---
name: microsoft-365-integration
description: Use this skill when the user asks to interact with Microsoft 365 services (Mail, OneDrive, Excel, Calendar, Todo, Planner, OneNote).
---

# Microsoft 365 Integration Skill
此技能提供串接 Microsoft 365 雲端服務的指令與最佳實踐。

## When to use
* 使用者要求讀取、搜尋、寄送郵件。
* 使用者要求列出雲端資料夾、下載雲端檔案或上傳檔案至 OneDrive。
* 使用者要求讀取、修改、新增 Excel 資料。
* 使用者要求讀寫行行事曆行程或 Todo 待辦事項。
* 使用者要求管理 Planner 任務或 OneNote 筆記。

## How to use
* **郵件 (Mail)**：
  * 查詢最新信件：使用 `list-mail-messages`。
  * 搜尋郵件：在 `list-mail-messages` 的參數中使用雙引號包覆的 KQL 字串（如 `"$search=\"關鍵字\""`）。
  * 寄送郵件：先用 `list-users` 查詢收件人 Email，再用 `send-mail` 發送。
* **雲端硬碟 (OneDrive)**：
  * 列出檔案：使用 `list-folder-files`。
  * 下載檔案：二進位檔案（或附件/頭像）一律使用 `download-bytes` 下載。
  * 上傳檔案：小於 4MB 使用 `upload-file-content`（Base64）；大於 4MB 使用 `create-upload-session`。
* **試算表 (Excel)**：
  * 讀取：使用 `get-excel-range`。
  * 寫入/新增：使用 `update-excel-range` 或 `add-excel-table-rows`。
* **行事曆與待辦 (Calendar & Todo)**：
  * 行程查詢：使用 `list-calendar-events`。
  * 新增待辦：使用 `create-todo-task`。
* **注意事項**：
  * 不可在同一次請求中混合 `$filter` 與 `$search`。
  * 查詢列表建議限制 `$top` 並使用 `$select` 以加速效能。
  * Teams 訊息傳送時 body `contentType` 優先選用 `HTML`。
