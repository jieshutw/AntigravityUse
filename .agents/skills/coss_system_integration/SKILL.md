---
name: coss-system-integration
description: Use this skill when the user asks to query database, search company knowledge base, fetch/get tickets (Txxxxxxxxxx) from NAS, or list tables/customers.
---

# Coss System Integration Skill
此技能提供串接 CossCS 內部系統、資料庫查詢、知識庫搜尋與工單取得的指令與指南。

## When to use
* 使用者要求查詢工單（格式如 `T` + 10位數字，例 `T2026032064`）。
* 使用者要求下載或轉譯 NAS 中的工單附件需求。
* 使用者要求在公司知識庫中搜尋文件、規章、表格、表單文件。
* 使用者要求取得特定程式表單的功能文件（如 `MS1A10`）。
* 使用者要求查詢資料表欄位定義（如 `MS0001`）或列出特定的資料表清單。
* 使用者要求查詢資料庫（執行 SQL SELECT 指令）。

## How to use
* **工單基本查詢**：使用 `ticket_fetch` 查詢工單基本資訊（主旨、客戶、處理 PM）。
* **工單需求文件下載**：使用 `ticket_get_doc` 從 NAS 下載並轉換為 Markdown。
* **知識庫搜尋**：使用 `search_docs` 搜尋關鍵字。
* **程式/表單文件查詢**：使用 `get_form_doc` 查詢代號如 `MS1A10` 的說明。
* **資料表結構**：使用 `get_table_schema` 查詢特定 table 定義；用 `list_tables` 列出前綴開頭的 table。
* **客戶與 PM 資訊**：使用 `list_customers`。
* **資料庫查詢**：
  * 先用 `db_list_connections` 找出可用連線名稱（如 `CossMS`, `CossERP`, `CossCS`）。
  * 再用 `db_query` 執行 `SELECT` 查詢（系統自動限制 TOP 200 筆）。
