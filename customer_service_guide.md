# 軟體客服人員 Antigravity 高效工作指引

軟體公司的客服（Customer Service / Customer Support）人員常處於客戶與研發/產品團隊之間，需要將客戶的「痛點」轉化為「需求文件」，並常需深入資料庫（如 MSSQL）核對資料來釐對問題。

這份指引將說明如何將 **Antigravity** 融入您的日常工作流，以大幅提升效率。

---

## 核心應用場景與工作流

```mermaid
graph TD
    A[1. 接收客戶原始需求] -->|利用 Antigravity 整理與分類| B(結構化問題與核心痛點)
    B -->|委託 Antigravity 撰寫| C[2. 提出需求文件 PRD/User Story]
    C -->|分析資料結構需求| D[3. 生成 MSSQL 查詢語法]
    D -->|執行查詢並取得資料| E[4. 資料核對與驗證]
    E -->|產出核對報告與回覆建議| F[結案/轉交研發團隊]
```

---

### 1. 接收客戶需求與整理 (Requirement Intake)

客戶提出的問題通常非常口語、混亂，甚至帶有情緒，且資訊零散。您可以使用 Antigravity 快速梳理資訊。

#### 💡 實戰技巧
* **郵件與工單摘要**：直接將長篇的客服信件或對話紀錄貼給 Antigravity，要求它提取關鍵資訊。
* **分類與分級**：自動判斷是「系統 Bug」、「新需求（Feature Request）」還是「操作諮詢」，並評估嚴重程度（Severity）。

#### 📌 推薦 Prompt 範例
> **您**：「請幫我閱讀以下客戶來信，整理出：1. 客戶遇到的具體問題，2. 重現步驟（如果有），3. 客戶期望的解決方案，以及 4. 這是屬於 Bug、功能優化還是操作問題：\n\n[貼上客戶信件內容]」

---

### 2. 提出需求文件 (Requirement Documentation)

當確認是新需求或優化時，客服需要提供規格給產品經理（PM）或工程師（RD）。Antigravity 可以幫您撰寫專業的 **User Story** 或 **需求文件（PRD 簡版）**。

#### 💡 實戰技巧
* **結構化輸出**：讓 Antigravity 使用標準的敏捷開發格式（As a... I want... So that...）或條列式功能清單。
* **邊界條件思考**：要求 Antigravity 幫您想出該需求可能帶來的影響，例如：「這個功能會不會影響到既有的權限機制？」

#### 📌 推薦 Prompt 範例
> **您**：「客戶希望在後台報表新增一個『依部門篩選』的功能，目前只能依日期篩選。請幫我寫一份簡要的需求文件，包含：需求背景、User Story、驗收準則（Acceptance Criteria）以及需要注意的邊界條件（例如：若使用者沒有某部門權限時該如何處理）。」

---

### 3. MSSQL 資料庫查詢 (MSSQL Querying)

客服常需要到資料庫查詢資料以確認問題（例如：確認訂單狀態、查詢使用者權限、確認批次處理是否成功）。您不需要是 SQL 大師，Antigravity 可以當您的專屬 DBA。

#### 💡 實戰技巧
* **自然語言轉 SQL**：用中文描述您想查的資料，並附上相關的資料表結構（Schema），Antigravity 就會生成精準的 SQL。
* **SQL 語法優化與除錯**：若執行 SQL 時報錯，把錯誤訊息與 SQL 貼給 Antigravity，它能立刻找出問題（例如：漏了 JOIN 條件、資料型態不符等）。
* **複雜查詢拆解**：遇到看不懂的舊 SQL 語法，貼給 Antigravity 讓它逐行註解。

> [!IMPORTANT]
> **資料安全提醒**
> 為了保護客戶隱私與資安，在貼給 Antigravity 相關 Schema 或資料進行諮詢時，**請務必將敏感資訊（如身份證字號、密碼、真實姓名、信用卡號）進行去識別化或以虛構資料代替**。

#### 📌 推薦 Prompt 範例
* **生成查詢**：
  > **您**：「我有兩個 MSSQL 資料表：`Orders`（包含 OrderID, CustomerID, OrderDate, Status）和 `Customers`（CustomerID, CompanyName, Region）。我想查詢『2026年5月份，狀態為 "Pending" 且客戶區域在 "East" 的所有訂單數量與客戶名稱』，請幫我寫 MSSQL 語法。」
* **解釋 SQL**：
  > **您**：「請幫我解釋這段 SQL 語法在做什麼，並幫我加上註解：\n\n[貼上 SQL 語法]」

---

### 4. 資料核對與驗證 (Data Verification & Reconciliation)

當您從資料庫撈出資料，或者客戶提供了一份 Excel 報表，您需要核對兩者是否一致。

#### 💡 實戰技巧
* **撰寫自動化核對腳本**：您可以將兩份資料（如客戶提供的 CSV 與您從 SQL 撈出來的文字檔）提供給 Antigravity。它可以在沙盒中直接撰寫並運行 Python 腳本，幫您自動比對，找出「哪幾筆資料金額對不上」、「哪幾筆資料漏了」。
* **大數據對比**：不需要手動在 Excel 用 `VLOOKUP` 對到眼睛酸，交給 Antigravity 寫程式處理，幾秒鐘就能產出差異報告。

#### 📌 推薦 Prompt 範例
> **您**：「我有一份客戶提供的出貨明細 `client_report.csv`，以及我從 MSSQL 撈出來的系統紀錄 `system_db.csv`。我想找出：1. 存在於系統但不存在於客戶明細的訂單，2. 兩邊都有但金額不一致的訂單。請幫我寫 Python 程式進行比對，並輸出差異明細。」
> *(註：您可以將這兩份 CSV 上傳到工作區，Antigravity 可以直接幫您執行 Python 腳本並產出比對結果！)*

---

## 客服人員推薦使用的 Antigravity 功能與命令

1. **`/goal` 命令**：當您遇到非常複雜的資料核對任務（例如：需要跨多個資料表、比對上萬筆資料，且需要反覆修正比對邏輯），您推薦使用 `/goal` 命令。這能讓 Antigravity 在背景持續分析並驗證，直到產出完美的核對報告。
2. **Markdown Artifacts (工件庫)**：
   * 當 Antigravity 幫您寫好「需求文件」或「SQL 常用語法手冊」後，這些內容會以 Artifacts 的形式留存（就像這份指引一樣）。
   * 您可以直接點擊下載、複製，或是之後請 Antigravity 基於現有的文件做版本更新。
3. **Python 沙盒執行**：您可以請 Antigravity 寫 Python 幫您處理各種雜事（如合併 PDF、格式化 JSON 紀錄、解析系統 Log 等），全部都在沙盒中安全執行，不需在您本機安裝環境。

---

## 快速上手步驟範例 (以處理「扣款失敗問題」為例)

1. **第一步：整理問題**
   * 客戶說：「我昨天買東西扣款失敗，但信用卡扣錢了！」
   * 您把客戶的說詞與發票號碼給 Antigravity，請它整理成標準的 issue 描述。
2. **第二步：生成 SQL 查詢**
   * 您問 Antigravity：「我要去 MSSQL 查這個發票號碼 `INV-20260524` 的交易狀態，我的表是 `Transactions` (TxID, InvoiceNo, Amount, GatewayStatus, UserID)，請給我 SQL。」
   * Antigravity 給您 SQL，您複製到 MSSQL 工具（如 SSMS）執行。
3. **第三步：核對資料**
   * 您發現資料庫中 `GatewayStatus` 顯示為 `FAILED`，但金額確實有扣。
   * 您將資料庫結果貼回給 Antigravity：「資料庫顯示狀態是 FAILED，但客戶說銀行已扣款，這可能是金流聯網逾時。請幫我寫一份轉交給研發團隊（RD）的 Bug 報告，並提供一個建議給我的客服回覆範本，好讓我能用委婉專業的口吻回信給客戶。」
4. **第四步：產出回覆與轉單**
   * 複製 Antigravity 生成的 Bug 報告到 Jira / Trello。
   * 複製客服回覆範本，填入客戶資訊後寄出。**原本需要花費 30-40 分鐘的流程，現在只要 10 分鐘即可完成。**
