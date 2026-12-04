# 電子零件交易系統 — 客戶說明（第一部分）

> **閱讀對象：** 客戶／業務決策者  
> **寫作原則：** 說明「系統做什麼、誰用、怎麼保護資料」；**盡量不用技術詞**  
> **配套文件：** 第二部分《開發技術規格》供工程團隊開碼與技術抉擇  
> **狀態：** 規格已 scrub 對齊最終定案（2026-12-04，Asia/Shanghai）— 兩角色、缺項可存、團隊管理 PDF、多合約倉位、倉位內出約與回簽 AI 核對  
> **交付方式：** 本系統將在**獨立新專案**開發，與貴司現有其他系統分開部署

---

## 1. 系統是什麼（主調）

這是一套給**整個團隊**使用的**貨源與客戶管理＋撮合**平台，主要針對 **GPU／AI 伺服器設備**。

**主調不是「對外市集」，而是方便團隊把貨、客管清楚、跟進有跡、對外／對內都能產出報告。**

日常能力包括：

1. 統一登錄與維護**貨源（盤源）**與**客戶（客源）**  
2. 任何時候為每一筆貨／客寫下**狀況更新**與**文字備註**，整段歷史以**日誌**方式檢視，並可**匯出 PDF**  
3. 系統依規格與交易條件做**自動配對**（方便內部營運；他人完整聯絡方式不開放）  
4. 就**單一盤源**，由**該筆發起人**或**系統管理員**產生給客戶看的**貨源資料報告 PDF**（欄位每次勾選）  
5. 就「某一貨匹配到的客」或「某一客匹配到的貨」產生**匹配列表 PDF**，方便管理與營運  
6. 貨源可掛**多份合約／附加文件**，各自獨立修改  
7. 需要書面合約時，進入**該貨源的某一個合約倉位**，填入最終買賣雙方資料，由智能協助整理完整合約；簽署交回後可做 **AI 核對**（也只在同一倉位內進行）  

---

## 2. 為什麼需要它

| 現況困擾 | 系統如何幫助 |
|----------|--------------|
| 貨、客資料散落，團隊難共用 | 統一登錄，誰負責、現況如何一目了然 |
| 跟進靠記憶與聊天紀錄 | 每筆貨／客有完整日誌，可隨時補狀況與備註，可匯出 PDF |
| 對外介紹產品要重做簡報 | 發起人／管理員一鍵產「客戶貨源資料報告」，自選要不要顯示佣金、流程、規格等 |
| 配對結果難帶去開會／跟進 | 貨↔客匹配列表可產 PDF，方便營運 |
| 聯絡資料怕過早外洩 | 匹配與他人詳情只看規格／摘要；完整聯絡僅負責人與系統管理員可見 |
| 選項與智能設定零散 | 系統管理員集中維護篩選參數、帳號與智能模型 |

---

## 3. 誰會使用（兩種身份）

| 身份 | 平常做什麼 |
|------|------------|
| **系統管理員** | **系統設定**：使用者帳號、篩選／選項參數、智能（AI）模型與開關等 |
| **使用者** | **全權業務**：貨／客管理、日誌備註、配對、各類 PDF、合約倉位、倉位內出約、智能錄貨／出約／回簽核對等；**不進入系統設定** |

- 不做銷售組／組長分層；每位使用者都能建貨、建客、寫日誌、產報告。  
- 貨源可在部分欄位未齊時先存；**儲存硬條件**為：貨品形態、品牌或型號、以及可售量或起訂量（套餐）。其餘可後補；列表會標「資料不完整」。  
- 同一盤源可設**多組商務套餐**（不同交期／付款／單價），方便期貨與現貨盤口。

---

## 4. 貨／客日誌（狀況＋備註＋歷史 PDF）

每一筆**貨源**與每一筆**客戶**都有專屬**歷史日誌**：

- 使用者可在不同時間點記錄**當前狀況**（例如跟進中、待確認、已聯繫…）與**自由文字備註**  
- 系統也會把重要操作（改規格、上傳附件、合約倉位異動等）寫進同一條時間軸  
- 詳情頁以**日誌方式**從頭到尾檢視  
- 可一鍵**生成整份歷史日誌 PDF**（內部管理／存檔用）

---

## 5. 給客戶看的「貨源資料報告」PDF（按盤源）

針對**每一個貨源**，可由**該筆發起人**或**系統管理員**產生給客戶看的貨源資料報告：

- 每一次生成時，發起人／Admin **自行勾選本次要展示的資料**（規格、交易流程、佣金、商務條款、數量等）  
- 未勾選的不會出現在該份報告  
- 其他使用者**不能**替別人的貨源產這份報告  

---

## 6. 匹配列表 PDF（營運用）

使用者可產出：

| 場景 | PDF 內容 |
|------|----------|
| 從某一**貨源**出發 | 該貨目前匹配到的**客戶列表**（摘要／分數／關鍵條件等，依權限遮罩） |
| 從某一**客戶**出發 | 該客目前匹配到的**貨源列表** |

用途：開會、跟進清單、營運存檔。列表會標出「資料不完整」的貨（若有）。

---

## 7. 撮合與隱私（簡述）

1. 登錄貨／客 → 自動配對 → 可再手動篩選（內部營運用）  
2. **自己的**貨／客可看完整資料；**別人的**只能看不含聯絡隱私的規格／摘要  
3. 需要書面合約時，進入**該貨源的合約倉位**，自行填入最終買賣雙方資料，智能協助整理後匯出；簽署交回可做 AI 核對  

> 本期**不做**「要求聯繫／對方同意才解鎖電話」這類複雜溝通流程（內部使用為主）。完整聯絡方式不會因配對或「同意」而自動對其他使用者開放。

---

## 8. 貨源多份合約／附加文件（各自獨立）

每一貨源可開**多個合約／文件倉位**，各自獨立修改。  
因每筆貨源的條款與附件都不同：**AI 協助出約**與**回簽核對**都必須在**該貨源的某一個倉位裡**完成，不會拿別筆貨源的合約來混用。

在倉位內可補上最終買賣雙方資料，由智能依**本倉位**條款協助整理合約；簽署交回後，也只跟**本倉位**存檔版核對。

---

## 9. 簽署回傳後的「合約核對」（重要）

1. 在**該貨源倉位**產出合約 → 交雙方簽署  
2. 交回已簽署檔並上傳到**同一倉位**  
3. 智能對照**該倉位**出約正文，標出刪減／改寫等嫌疑  
4. 人最終判定（不自動認定有效）

---

## 10. 智能協助（白話）

- **錄貨：** 語音／文字＋規格圖 → 欄位清單 → 人確認入庫  
- **出約：** 在貨源倉位內，依本倉位條款＋使用者填入的買賣雙方資料，協助生成完整合約草稿  
- **回簽核對：** 上傳簽署件 ↔ 同一倉位系統出約版比對差異  

智能不自動偷偷建檔、不自動認定簽署有效。

---

## 11. 本期會做／不會做

### 會做

- 兩角色；團隊向貨／客管理；日誌與多種 PDF 報告  
- 貨源**多合約倉位**各自獨立編修  
- **倉位內出約工作台**（填買賣雙方＋AI 協助）與回簽 **AI 核對**  
- 配對與管理員設定；**無**聯繫請求溝通流  

### 不做（本期）

- 線上電子簽名平台本體、完整金流／開證  
- 倉庫／物流／報關自動化；對外免登入市集  
- 以 AI 自動判定「合約已合法成立」  
- 要求聯繫／意向確認／同意後解鎖電話  

---

## 12. 如何判斷「做好了」

1. 貨／客日誌與歷史 PDF、客戶貨源報告 PDF、匹配列表 PDF  
2. 同一貨源多合約倉位各自改、各自存歷史  
3. 上傳回簽件後產出與系統出約版的差異／風險報告  
4. 使用者不能改系統設定；管理員能改參數／帳號／AI  
5. 在貨源倉位內填買賣雙方→產約→回簽核對可走通  
6. 他人主檔僅見非隱私欄；不完整貨源有標示  

---

## 13. 與現有系統的關係

獨立系統：獨立帳號、資料與上線。

---

## 14. 一句話總結

> 團隊貨客管理工具：日誌與 PDF 報告、貨源多份合約各自獨立維護；簽署交回後可用智能與系統存檔版**核對是否被偷偷改刪**，最終由人確認。系統管理員只負責設定。

---

*以下「第二部分」為開發團隊專用技術規格，客戶可略過。*


---

# 〔分隔〕第二部分 — 開發技術規格

> 以下為開發人員專用。客戶可略過。

---

# 電子零件（GPU／AI 伺服器）交易系統 — R6 實作規格（開碼權威）

> **狀態：** S1～S9 已認證；**R2～R6 已鎖定**（本文件為現行唯一開碼權威）  
> **日期：** 2026-12-04（Asia/Shanghai）  
> **部署：** **獨立新倉庫／獨立 DB／獨立 Auth**；與現網 deco_sys **分專案**，無執行期依賴  
> **分冊：**  
> - 客戶白話：[electronics-trading-client-brief.md](./electronics-trading-client-brief.md)  
> - 逐步認證細節：[electronics-trading-step-workshop.md](./electronics-trading-step-workshop.md)（文首 R2～R6、S2.9、S9.1 為準）  
> **領域：** GPU／AI 伺服器設備盤源與客源管理、撮合、多類 PDF、貨源多合約倉位、倉位內 AI 出約與回簽核對

---

## ⚠ 開碼權威（必讀）

**開碼權威 = 本文件 §2～§13 ＋ 工作坊文首 R2～R6 ＋ S2.9 ＋ S9.1。**

| 鎖定 | 內容 |
|------|------|
| **R2** | 僅 `SYS_ADMIN`（系統設定）＋ `USER`（全權業務）。**無**銷售組／經理／銷售員分層 |
| **R2b** | 貨源允許缺項儲存；硬擋 Save Gate＝**§5.2b 已鎖定**；不完整貨源在**所有展示**標「**資料不完整**」 |
| **R2b-1.0** | **貨源輸入資料規格模版已鎖定**（依真實盤口樣例定稿；含主檔＋`SupplyPricePackage` 套餐子表） |
| **R3** | 主調＝團隊貨／客管理；狀況＋備註時間軸；歷史日誌 PDF；匹配列表 PDF；客戶貨源報告（由 **R6** 再收斂權限） |
| **R4** | 每筆貨源多個 `ContractSlot`，各自獨立版本鏈；回簽後 **規則 diff ＋ OpenRouter AI** 對照該倉位凍結 canonical |
| **R5** | 他人主檔＝其他 `USER` 僅**非 PII**；~~`ContactRequest`~~／~~`DealIntent`~~ **CANCELLED／不起用**；客源多倉位 **MVP 不做** |
| **R6** | 客戶貨源報告 **僅 Owner＋Admin**，每次生成可勾選欄位；AI 出約與回簽核對 **必須**在該貨源之 `ContractSlot` 內（`slotId`＋`contentRevisionId`）；**禁止跨貨源混條款** |

> **工作坊 S5～S8 正文若仍寫「組／經理／聯繫請求／意向後才出約」＝歷史敘述，勿實作。**  
> 本文件內凡 ~~刪除線~~ 或標「**廢止／不起用**」者，僅作對照，**不是**現行規則。

---

## 0. 一句話目標

以**整個團隊的貨源與客源管理**為主調：登錄並維護盤源／客源、持續寫入**狀況與備註**、整段歷史可檢視並匯出 **PDF**；依規格與交易條件自動**撮合**並可產匹配列表 PDF；貨源支援**多合約倉位**獨立編修；在**指定倉位內**完成 AI 出約與回簽核對；客戶貨源報告僅 Owner／Admin 且每次可選欄位。角色僅 **系統管理員** 與 **使用者**。**不做**聯繫解鎖／意向確認溝通流。

---

## 1. 背景與問題

### 1.1 業務現況（假設）

- 團隊多人各自掌握 GPU／AI 伺服器貨源與客源，資訊散落通訊軟體／試算表。  
- 需要「找得到匹配客／貨」，但**不能**讓同事隨便看到完整聯絡／PII。  
- 跟進過程需可追溯；對外介紹產品、對內開會需可產 PDF；書面合約需防回簽被偷偷改條款。

### 1.2 系統要解決的事

| 痛點 | 系統對應 |
|------|----------|
| 貨客資料散落 | 統一登錄，強制 `ownerUserId` |
| 難以發現機會 | 規格＋交易條件自動匹配（軟計分） |
| 聯絡隱私 | Owner／Admin 完整；其他 USER **僅非 PII**（R5） |
| 跟進無跡 | 時間軸狀況＋備註＋附件＋VIEW；可匯出歷史 PDF |
| 對外／營運文件 | 客戶貨源報告（R6）、匹配列表 PDF（R3） |
| 多份合約混用風險 | 每貨源多 `ContractSlot`；出約／核對綁定 `slotId`（R4＋R6） |
| 回簽被改 | 規則 diff＋OpenRouter 語意核對，對照凍結 canonical |

### 1.3 與現有 deco_sys 的關係（**分專案 · 已確認**）

| 維度 | deco_sys（現網） | 本交易系統（新專案） |
|------|------------------|----------------------|
| 倉庫 | 現有 repo | **新 repo**（名待定） |
| 資料庫 | 現有 Postgres | **獨立** DB／連線 |
| 帳號 | 現有 User／Session | **自有** User／Session（SSO 另案） |
| 發佈 | 現有管線 | **獨立**部署 |
| 耦合 | — | 第 1 期 **禁止**執行期依賴 |

**可參考、不可依賴：** Next.js App Router、Prisma、Server Actions 等經驗與風格；程式碼於新專案從頭建立。

```text
Browser → 新專案 App Router
  → Server Actions
    → Prisma Client（交易專用 schema）
      → 獨立 PostgreSQL
```

---

## 2. 範圍界定

### 2.1 本期要做（In Scope）

1. **兩角色：** `SYS_ADMIN`、`USER`（R2）  
2. **不做**銷售組／經理層；業務能力不因組別再拆  
3. 客源／貨源 CRUD（`USER` 皆可建），強制 `ownerUserId`  
4. 貨源 **Save Gate＋輸入模版**（**§5.2b 已鎖定**）＋允許其餘缺項儲存；全站標「資料不完整」（R2b／R2b-1.0）  
5. 撮合欄＋貨源套餐子表 `SupplyPricePackage`；客源寬鬆、貨源較具體；AI 錄貨（文字／語音＋圖）後確認寫入  
6. 新增／更新後自動匹配；清單可再套用手動篩選  
7. 匹配結果：他人僅非 PII 摘要（R5）  
8. ~~聯繫請求／意向確認／聯繫解鎖~~ → **R5 廢止，不起用**  
9. 狀況＋備註時間軸＋VIEW；**歷史日誌 PDF**（R3）  
10. **客戶貨源資料報告 PDF**：僅 Owner＋Admin；每次可選欄位（R6）  
11. **匹配列表 PDF**（貨↔客）（R3）  
12. 貨源多 `ContractSlot` 獨立編修（R4）；客源多倉位 **MVP 不做**（R5）  
13. **出約 AI**：嵌在該貨源倉位內；填買賣雙方＋依本倉位條款／附件生成（R6；不做電簽）  
14. **回簽 AI 核對**：綁定同倉位 `slotId`＋`contentRevisionId`（R4＋R6）  
15. Admin：帳號、字典／篩選、AI 模型開關、重建匹配、稽核  

### 2.2 明確不做（Out of Scope · 第 1～2 期）

- 線上簽合同／電子簽名、金流／信用証開證流程本身  
- 庫存 WMS、物流追蹤、報關文件自動生成  
- 公開對外市集（無登入瀏覽）  
- 自動寫入現有公帳／私帳  
- ~~`SalesTeam`／組別隔離／本組經理~~  
- ~~`ContactRequest`／`DealIntent`／「意向後才出約」~~  
- WhatsApp 自動推播撮合（可列後期）  
- AI 匹配可能性正式開啟（預留插件；第 2 期）  

### 2.3 用語對照

| 業務用語 | 系統實體 | 說明 |
|----------|----------|------|
| 客源 | `CustomerLead` | 買家／需求方 |
| 貨源／盤源 | `SupplyOffer` | 賣家／可供應；含 `isIncomplete` |
| 產品規格 | `ProductSpec`／`SpecAttribute`＋`specValues` Json | 分類與屬性 |
| 交易條件 | `TradeTerm`／`TradeTermDict` | LC／現金／預付等 |
| 匹配結果 | `MatchHit` | 分數、breakdown、快照 |
| 出約工作台 | `DealWorkspace`／`DealContract` | **必須**挂在某 `ContractSlot` |
| 回簽提交 | `SignedContractSubmission` | 挂 `slotId`＋對照 `contentRevisionId` |
| 更新日誌 | `TradingTimelineEntry` | 狀況、備註、系統事件、VIEW |
| 日誌附件 | `TradingAttachment` | 挂 timeline／主檔 |
| 客戶貨源報告 | `SupplyClientReport` | 對外 PDF；`fieldSelectionJson` 快照 |
| 貨源合約倉位 | `ContractSlot`＋`ContractSlotVersion` | 多倉位×每倉位多版（R4） |
| ~~聯繫請求~~ | ~~`ContactRequest`~~ | **R5 廢止／不起用** |
| ~~意向確認~~ | ~~`DealIntent`~~ | **R5 廢止／不起用** |
| ~~銷售組~~ | ~~`SalesTeam`~~ | **R2 廢止／不起用** |

---

## 3. 角色與權限（R2＋R5 · 已鎖定）

### 3.1 角色定義

| 角色代碼 | 顯示名 | 說明 |
|----------|--------|------|
| `SYS_ADMIN` | 系統管理員 | **系統設定**：使用者帳號、篩選／字典、AI 模型與開關、重建匹配、稽核；可看全庫完整資料 |
| `USER` | 使用者 | **全權業務**：客／貨 CRUD、匹配、日誌、多類 PDF、貨源倉位、倉位內出約／回簽核對、AI 錄貨；**不可**進系統設定 |

> **廢止：** ~~`SALES_MANAGER`~~、~~`SALES_REP`~~、~~`SalesTeam`~~、~~`TradingMembership`~~、~~`ContactRequest`~~、~~`DealIntent`~~（MVP 不建或 schema 不起用）。

### 3.2 邊界規則（R5）

1. 凡 `USER` 業務能力相同；**不以組拆權限**。  
2. **自己的**客／貨：完整（含 PII、合約正文、日誌、VIEW、倉位）。  
3. **他人的**客／貨：僅**非 PII**（見 §5.7 白名單）；無電話／Email／完整聯絡／合約正文／INTERNAL 日誌。  
4. **無**「聯繫同意解鎖 PII」路徑。  
5. 系統設定僅 `SYS_ADMIN`。  
6. **客戶貨源報告：** 僅該貨 Owner 與 Admin（R6）。  
7. **出約／回簽核對：** 僅在自己有權的貨源倉位內進行（通常 Owner；Admin 可稽核／支援）。

### 3.3 權限矩陣（MVP）

| 能力 | USER | SYS_ADMIN |
|------|:----:|:---------:|
| 新增／編輯**自己的**客／貨 | ✓ | ✓ |
| 看自己完整明細＋時間軸＋VIEW | ✓ | ✓ |
| 看他人**非 PII**詳情／匹配摘要 | ✓ | ✓ |
| 看他人 PII／合約正文／INTERNAL | — | ✓ |
| ~~聯繫請求／意向確認~~ | —（廢止） | — |
| 在**自己貨源倉位**內出約／回簽核對 | ✓（Owner） | ✓ |
| 為**自己的貨源**產客戶貨源報告（每次可選欄位） | ✓（Owner） | ✓ |
| 為他人貨源產客戶報告 | — | ✓ |
| AI 錄貨、歷史日誌／匹配列表 PDF | ✓ | ✓ |
| 系統設定（字典／使用者／AI／重建匹配） | — | ✓ |

---

## 4. 核心業務流程

### 4.1 登錄貨源 → 匹配（無聯繫）

```text
USER-A 新增／更新 SupplyOffer
  ├─ Save Gate（§5.2b）：goodsForm＋(brand|model)＋(可售量|套餐moq) → 未過則不可存
  ├─ 其餘欄位可缺 → isIncomplete=true → 全站標「資料不完整」
  ├─ 可選：AI 錄貨（文字／語音＋規格圖 → 結構化欄位 → 人確認）
  ├─ ownerUserId = A；寫 CREATED／FIELD_CHANGE 時間軸
  └─ MatchingEngine.matchCustomers(offer)
        ├─ 掃描 ACTIVE CustomerLead
        ├─ 軟計分 → MatchHit（score + scoreBreakdown）
        └─ A 見匹配清單（他人客源＝非 PII 摘要）
              ※ 無「要求聯繫」；無 ContactRequest
```

### 4.2 登錄客源 → 匹配

對稱流程：`matchSupplies(lead)`。MVP 貨→客與客→貨共用引擎；兩邊 UI 皆應提供。不完整貨源在客側匹配列表仍出現時，必須顯示「資料不完整」徽章（是否額外降分見 §12）。

### 4.3 出約工作台（嵌在 ContractSlot · R6）

```text
SupplyOffer（本筆貨源）
  └─ ContractSlot（本倉位 · 唯一條款來源）
       ├─ ContractSlotVersion（isCurrent 正文／附件／OCR）
       ├─ 使用者填寫最終買方／賣方資料與交易條件
       ├─ AI 出約協助（OpenRouter · AI_MODEL_CONTRACT）
       │     ※ 僅讀本 slot 正文＋附件；禁止拉其他貨源／其他 slot
       ├─ 人工審核草稿 → 匯出簽署版 PDF
       └─ 凍結 DealContract：canonicalBodyText、canonicalPdfHash、
            contentRevisionId、exportedAt、slotId、supplyOfferId
```

| 規則 | 說明 |
|------|------|
| 入口 | `/supplies/[id]/slots/[slotId]`（工作台嵌於此） |
| 隔離鍵 | `supplyOfferId`＋`slotId`；出約／核對 API 必須帶兩者 |
| 禁止 | 全域跨貨源出約台；跨 slot 默認合併條款；~~「意向確認後才可出約」~~ |
| 電簽 | **不做**；簽署在系統外完成 |

### 4.4 回簽 AI 核對流程（綁定 slotId）

```text
① 出約定稿 → 凍結本倉位 contentRevisionId
② 系統外簽署
③ 上傳回簽檔 → SignedContractSubmission(slotId, contentRevisionId, …)
④ 抽取文字（PDF 文字層優先；否則 OCR）
⑤ 雙軌比對：
     A. 規則／diff：正規化後段落對齊＋金額／日期／條款編號
     B. OpenRouter（AI_MODEL_CONTRACT_VERIFY）→ 嚴格 JSON
        missingClauses[] / alteredClauses[] / addedClauses[] /
        numberMismatches[] / riskLevel / summary / evidenceQuotes[]
⑥ UI：並排高亮；人工「確認無重大差異／有問題／需重簽」
⑦ 寫時間軸 CONTRACT_VERIFY；永不自動改 canonical、不自動標「已生效」
```

| 項 | 規格 |
|----|------|
| Canonical | 「送簽／匯出簽署版」即凍結；之後改草稿＝新 revision |
| 對照鍵 | **必須** `slotId`＋`contentRevisionId`；未指定則拒絕 |
| 失敗降級 | 無 key／OCR 失敗 → 人工並排＋純文字 diff；標「AI 未跑」 |
| 權限 | 回簽檔與報告：Owner／Admin（相關方可讀時仍走伺服器投影） |

### 4.5 時間軸日誌

對齊地產 CRM：每筆 `CustomerLead`／`SupplyOffer` 一條**不可物理刪除**的時間軸。

#### 4.5.1 事件類型（現行）

| eventType | 觸發 | 內容 |
|-----------|------|------|
| `CREATED` | 新建 | 初始快照 |
| `FIELD_CHANGE` | 編輯 | 欄位級 before／after |
| `STATUS_CHANGE` | ACTIVE↔PAUSED／CLOSED／ARCHIVED | 舊／新＋原因 |
| `NOTE` | 人工狀況／備註 | 正文＋可選附件 |
| `ATTACHMENT` | 上傳文件 | 檔名、類型、大小 |
| `VIEW` | 詳情成功載入 | 瀏覽者、來源、去重窗口內次數 |
| `MATCH_REFRESH` | 匹配重算 | 分數摘要 |
| `CONTRACT_SLOT` | 倉位新建／換版／匯出 | slotId、revision |
| `CONTRACT_VERIFY` | 回簽核對完成／人工裁定 | 風險等級摘要 |
| `OWNER_TRANSFER` | 移交（可第 2 期） | 舊／新 owner |
| `SYSTEM` | 自動封存等 | 系統說明 |
| ~~`CONTACT_REQUEST`~~ | — | **廢止**；若歷史種子殘留僅作只讀／忽略 |

#### 4.5.2 寫入硬性規則

1. 一律經 `appendTimelineEntry`；主檔更新與 timeline **同事務**。  
2. 欄位變更必帶 structured `diff` JSON。  
3. 附件綁 entry；下載重跑權限。  
4. MVP **禁止物理刪除**；僅 Admin 可 `voided=true`。  
5. 列表「最後跟進」用 `lastTimelineAt`（NOTE／FIELD_CHANGE／STATUS_CHANGE）；**VIEW 不刷新**最後跟進日。

#### 4.5.3 VIEW 專規（R5）

| 規則 | 說明 |
|------|------|
| 觸發 | `getSupplyOffer`／`getCustomerLead` 權限通過且回傳成功後 `recordSubjectView` |
| 不觸發 | 僅匹配列表摘要、未進詳情 |
| 去重 | 同 `actorUserId + subject` **30 分鐘**窗口內合併 `viewCount`／`lastViewedAt` |
| 可見性 | **固定 `INTERNAL`**；**僅 Owner＋Admin** 可見 VIEW 列表 |
| 廢止 | ~~本組經理看 VIEW~~、~~聯繫對方看足跡~~ — 不起用 |
| 防遞迴 | 寫 VIEW 不再觸發 VIEW |

#### 4.5.4 時間軸可見性

| 瀏覽者 | 可見範圍 |
|--------|----------|
| Owner | 完整時間軸＋附件＋diff＋VIEW |
| SYS_ADMIN | 全庫完整（稽核） |
| 其他 USER | **不可**開他人完整時間軸；最多見列表「N 日前有更新」非敏感 meta |
| ~~聯繫已同意對方／本組經理~~ | **不起用** |

> 內部 NOTE 預設 `visibility = INTERNAL`。MVP 無「解鎖後 SHARED 給對方」路徑；`SHARED` 枚舉可留 schema，UI 不起用跨人分享。

#### 4.5.5 詳情頁 UI

1. **概要** — 規格、條件、匹配、倉位列表、「資料不完整」徽章  
2. **更新日誌** — 時間軸；篩選：備註／變更／文件／合約／瀏覽  
3. **合約與文件** — `ContractSlot` 列表 → 進單一倉位  

### 4.6 通知（站內可選）

- MVP：可選 `TradingNotification`＋頂欄紅點（匹配刷新、回簽核對完成、Admin 系統公告）  
- **不做**聯繫請求通知  
- Email／WhatsApp 列後期  

---

## 5. 資料模型設計（Prisma 草案）

> 欄位可微調；以下足夠開工 migration。**禁止**引入 `SalesTeam`／`ContactRequest`／`DealIntent` 為現行路徑。

### 5.1 使用者角色

```prisma
enum AppRole {
  SYS_ADMIN
  USER
}

model User {
  id           String   @id @default(uuid())
  email        String   @unique
  name         String?
  role         AppRole  @default(USER)
  isActive     Boolean  @default(true)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  ownedLeads   CustomerLead[]
  ownedOffers  SupplyOffer[]
  timelineActs TradingTimelineEntry[] @relation("TimelineActor")
  // …其他關係依實作補齊
}
```

> `User.role` 僅 `SYS_ADMIN | USER`。不建 ~~`SalesTeam`~~、~~`TradingMembership`~~、~~`TradingRole`~~。

### 5.2 字典：規格與交易條件

```prisma
model SpecCategory {
  id        String @id @default(uuid())
  nameZh    String
  nameEn    String?
  sortOrder Int    @default(0)
  attributes SpecAttribute[]
}

model SpecAttribute {
  id          String  @id @default(uuid())
  categoryId  String
  key         String  // e.g. brand, model, formFactor, gpuModel
  labelZh     String
  labelEn     String?
  valueType   String  // TEXT | NUMBER | ENUM | RANGE
  enumOptions Json?
  isRequired  Boolean @default(false) // 字典提示；Save Gate 見 §5.2b
  isMatchKey  Boolean @default(true)
  sortOrder   Int     @default(0)
  category    SpecCategory @relation(fields: [categoryId], references: [id])
}

model TradeTermDict {
  id        String  @id @default(uuid())
  code      String  @unique // LC | CASH | PREPAID | TT | OA | MIXED
  labelZh   String
  labelEn   String?
  isActive  Boolean @default(true)
  sortOrder Int     @default(0)
}
```

### 5.3 客源與貨源

```prisma
enum LeadStatus {
  ACTIVE
  PAUSED
  CLOSED
  ARCHIVED
}

model CustomerLead {
  id              String     @id @default(uuid())
  ownerUserId     String
  status          LeadStatus @default(ACTIVE)
  title           String
  companyName     String?    // PII／敏感：依可見性
  contactName     String?
  contactPhone    String?
  contactEmail    String?
  quantityMin     Float?
  quantityMax     Float?
  targetPrice     Float?
  currency        String     @default("USD")
  note            String?    // 內部
  specValues      Json
  tradeTermCodes  String[]
  lastTimelineAt  DateTime?
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  owner           User @relation(fields: [ownerUserId], references: [id])
  timelineEntries TradingTimelineEntry[]
  matchHits       MatchHit[]

  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([lastTimelineAt])
}

model SupplyOffer {
  id                 String     @id @default(uuid())
  ownerUserId        String
  status             LeadStatus @default(ACTIVE)
  title              String?
  listingCode        String?    // 內部盤號，如 1/12-HF01-B300
  channelName        String?    // 盤口／渠道名，如 誠淵
  // —— 設備（亦可部分落入 specValues；下列為常用強欄）——
  goodsForm          String?    // 整機 / GPU模組 / HGX基板
  brand              String?
  model              String?    // 如 B300
  chassisModel       String?    // 如 G894-SD3-AAX7 / XE9780
  memoryLabel        String?    // 3T / 4T …
  nicLabel           String?
  gpuCount           Int?
  gpuModule          String?    // 如 HGX B300 NVL8
  cpuSpec            String?
  storageSpec        String?
  goodsCondition     String?    // 成品 / 半成品 …
  burnInStatus       String?    // 未測 / 已壓測 …
  // —— 庫存（現貨向）——
  qtyTotal           Float?
  qtySold            Float?
  quantityAvailable  Float?
  // —— 產地／交割（可拆）——
  originRegion       String?
  originCity         String?
  deliveryRegion     String?
  deliveryCity       String?
  deliveryStatus     String?    // 已運抵交割地 …
  // —— 主體／流程／核驗（主檔層；細則亦可在套餐）——
  spotOrForward      String?    // 現貨 / 期貨
  sellerEntityTier   String?    // 國資一級強主體 …
  buyerEntityReq     String?    // 僅國企 …
  verificationModes  String[]   @default([])
  buyerVerifyReqs    String?
  pickupFlow         String?
  tradeProcessNotes  String?
  trackRecordNote    String?
  urgencyNote        String?
  offerValidUntil    DateTime?
  intermediaryFeePayer String?  // BUYER / SELLER / SPLIT
  intermediaryFeePctMin Float?
  intermediaryFeePctMax Float?
  supplierName       String?
  contactName        String?
  contactPhone       String?
  contactEmail       String?
  note               String?
  specValues         Json?      // 長尾／字典擴充
  tradeTermCodes     String[]   @default([])
  /** R2b：Save Gate 已過但完整度未達 → true；全站徽章「資料不完整」 */
  isIncomplete       Boolean    @default(false)
  missingFields      String[]   @default([])
  lastTimelineAt     DateTime?
  createdAt          DateTime   @default(now())
  updatedAt          DateTime   @updatedAt

  owner              User @relation(fields: [ownerUserId], references: [id])
  packages           SupplyPricePackage[]
  timelineEntries    TradingTimelineEntry[]
  matchHits          MatchHit[]
  contractSlots      ContractSlot[]
  clientReports      SupplyClientReport[]

  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([isIncomplete])
  @@index([lastTimelineAt])
}

/** 同一貨源多套餐（交期／付款／單價）；期貨盤常見 */
model SupplyPricePackage {
  id                    String   @id @default(uuid())
  supplyOfferId         String
  label                 String?  // 如「8-12週預付」「4-6週信用證」
  leadTimeText          String?  // 8-12週 / 7-10天
  leadTimeDaysMin       Int?
  leadTimeDaysMax       Int?
  moq                   Float?   // 每份合同起訂
  maxContracts          Int?     // 最多可簽 N 份
  qtyAvailableOverride  Float?   // 若套餐自帶可售量
  currency              String   // USD / CNY / USDT … 必填於套餐層建議
  priceUnit             String   @default("ONE") // ONE=元；WAN=萬（入庫換算為實際金額）
  unitPriceAmount       Float?   // 正規化後實際金額／台
  unitPriceQuote        Float?   // 報價（正規化）
  commissionAdd         Float?   // 「加點」如 +1（正規化）
  unitPriceAllIn        Float?   // 到手價
  paymentMethod         String?  // 預付 / 全額LC / …
  prepayPercent         Float?
  counterGuaranteePct   Float?   // 反保％
  performanceBondPct    Float?   // 履約保函％
  performanceBondType   String?  // 見索即付銀行保函 …
  deliveryPenaltyPct    Float?
  resalePenaltyPct      Float?
  allowedLcBanks        String[] @default([])
  priceEffectiveFrom    DateTime?
  quoteInvalidBefore    DateTime?
  notes                 String?
  sortOrder             Int      @default(0)
  createdAt             DateTime @default(now())
  updatedAt             DateTime @updatedAt

  supply SupplyOffer @relation(fields: [supplyOfferId], references: [id])

  @@index([supplyOfferId])
}
```

**價格入庫規則：** UI 可顯示「240」「1250w」「270萬」；**庫存一律換算為實際金額**（`unitPriceAmount`）並強制選 `currency`。`priceUnit=WAN` 時 ×10,000。

**`specValues` 用 Json：** 長尾／字典擴充；常用強欄優先用上表具名欄，便於 Save Gate／匹配。

### 5.2b 貨源輸入資料規格模版（**R2b-1.0 · 已鎖定**）

> 依據四類真實盤口樣例定稿：① 技嘉 4T 曼谷現貨（含 BOM 圖）② 戴爾 B300 3T 台灣現貨／香港交割 ③ 超微 B300 期貨多套餐（無圖）④ 技嘉 B300 4T 短交期＋國資賣方／保函罰則。

#### Save Gate（硬擋 · 缺一不可存）

| # | 條件 | 說明 |
|---|------|------|
| G1 | `goodsForm` 已填 | 整機／GPU模組／HGX基板 等 |
| G2 | `brand` **或** `model` 至少一個非空 | 如 技嘉／Dell／超微；B300 |
| G3 | **數量門檻**：`quantityAvailable` > 0，**或** 至少一條 `SupplyPricePackage.moq` > 0 | 現貨用可售量；期貨常用起訂量 |

無規格圖／無 BOM **不擋存**。

#### Completeness（缺則 `isIncomplete=true`，全站徽章「資料不完整」）

下列任缺即不完整（可配置；MVP 按下表）：

| 區 | 欄位 |
|----|------|
| 設備 | `model`、`memoryLabel`；建議再有 `chassisModel` 或 BOM 附件之一 |
| 現貨庫存 | 若 `spotOrForward=現貨`：`quantityAvailable`；建議 `qtyTotal`／`qtySold` |
| 地點 | `originRegion` 或 `originCity`，**以及** `deliveryRegion` 或 `deliveryCity`（產地≠交割地時必須拆欄） |
| 套餐 | 至少一條 package 含：`currency`＋（`unitPriceAmount` 或 quote/all_in）＋付款方式或交期之一 |
| 現貨／期貨 | `spotOrForward` |
| 核驗／流程 | 現貨建議有 `verificationModes`；期貨建議有付款／反保或保函之一 |

#### 表單分區（新建／編輯貨源 UI）

1. **設備摘要** — 形態、品牌、型號、內存、網卡、機箱、GPU／CPU／存儲、成色、壓測  
2. **庫存** — 總量／已售／可售（現貨）  
3. **產地與交割** — 必須可拆開填  
4. **商務套餐（可多行）** — 交期、MOQ、最多合同份數、幣種、單價（報價／加點／到手）、付款、預付％、反保％、保函、罰則、開證行、報價生效日  
5. **主體與核驗** — 賣方主體等級、買方限制、核驗方式、买方證明要求、提貨說明  
6. **居間與流程** — 居間％或誰出、過會／蓋章／簽字人流程、履歷備註、急單效期  
7. **附件** — 規格圖／BOM／來源說明（AI 錄貨主輸入）  
8. **聯絡（僅 Owner／Admin）** — 供應商名、電話、Email、內部備註  

#### AI 錄貨對應

文字／語音／圖 → 填主檔＋**自動拆多條 package**（同一訊息多組交期／價格時）→ 跑 Save Gate／完整度 → 確認入庫。  
禁止臆造數量與價格；「240+1」「1250w」「270萬美金」必須經單位／幣種正規化。

### 5.4 時間軸與附件

```prisma
enum TimelineEventType {
  CREATED
  FIELD_CHANGE
  STATUS_CHANGE
  NOTE
  ATTACHMENT
  VIEW
  MATCH_REFRESH
  CONTRACT_SLOT
  CONTRACT_VERIFY
  OWNER_TRANSFER
  SYSTEM
  // CONTACT_REQUEST — 廢止，勿加入現行 enum 或永不寫入
}

enum TimelineVisibility {
  INTERNAL
  SHARED   // schema 預留；MVP 跨人分享不起用
  PUBLIC
}

model TradingTimelineEntry {
  id                String             @id @default(uuid())
  subjectType       String             // CUSTOMER_LEAD | SUPPLY_OFFER
  customerLeadId    String?
  supplyOfferId     String?
  eventType         TimelineEventType
  visibility        TimelineVisibility @default(INTERNAL)
  title             String?
  body              String?
  diff              Json?              // VIEW meta: { viewCount, lastViewedAt, source }
  relatedEntityType String?
  relatedEntityId   String?
  voided            Boolean            @default(false)
  voidedAt          DateTime?
  voidedByUserId    String?
  voidReason        String?
  actorUserId       String
  createdAt         DateTime           @default(now())

  customerLead CustomerLead? @relation(fields: [customerLeadId], references: [id], onDelete: Cascade)
  supplyOffer  SupplyOffer?  @relation(fields: [supplyOfferId], references: [id], onDelete: Cascade)
  actor        User          @relation("TimelineActor", fields: [actorUserId], references: [id])
  attachments  TradingAttachment[]

  @@index([customerLeadId, createdAt])
  @@index([supplyOfferId, createdAt])
  @@index([actorUserId, createdAt])
  @@index([eventType, createdAt])
}

model TradingAttachment {
  id             String   @id @default(uuid())
  timelineId     String
  customerLeadId String?
  supplyOfferId  String?
  contractSlotId String?
  fileUrl        String
  fileName       String
  mimeType       String?
  sizeBytes      Int
  visibility     TimelineVisibility @default(INTERNAL)
  uploadedById   String
  createdAt      DateTime @default(now())

  timeline TradingTimelineEntry @relation(fields: [timelineId], references: [id], onDelete: Cascade)

  @@index([timelineId])
  @@index([customerLeadId])
  @@index([supplyOfferId])
  @@index([contractSlotId])
}
```

### 5.5 匹配

```prisma
model MatchHit {
  id               String   @id @default(uuid())
  supplyOfferId    String
  customerLeadId   String
  score            Float    // 0~100 combined
  scoreBreakdown   Json
  aiScore          Float?   // 第 2 期
  aiRationale      String?
  scorerVersion    String?
  matchedTermCodes String[]
  isStale          Boolean  @default(false)
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt

  supplyOffer  SupplyOffer  @relation(fields: [supplyOfferId], references: [id], onDelete: Cascade)
  customerLead CustomerLead @relation(fields: [customerLeadId], references: [id], onDelete: Cascade)

  @@unique([supplyOfferId, customerLeadId])
  @@index([supplyOfferId, score])
  @@index([customerLeadId, score])
}
```

> **不起用：** ~~`ContactRequest`~~、~~`DealIntent`~~。若 DB 誤建，遷移中刪除或永不掛路由／action。

### 5.6 合約倉位、出約、回簽、客戶報告

```prisma
enum ContractSlotKind {
  PRIMARY_CONTRACT
  SUPPLEMENT
  WARRANTY
  QUOTE_ATTACHMENT
  ATTACHMENT
  OTHER
}

model ContractSlot {
  id             String          @id @default(uuid())
  supplyOfferId  String
  title          String
  kind           ContractSlotKind @default(PRIMARY_CONTRACT)
  sortOrder      Int             @default(0)
  createdAt      DateTime        @default(now())
  updatedAt      DateTime        @updatedAt

  supplyOffer SupplyOffer @relation(fields: [supplyOfferId], references: [id], onDelete: Cascade)
  versions    ContractSlotVersion[]
  deals       DealContract[]
  signedSubs  SignedContractSubmission[]

  @@index([supplyOfferId, sortOrder])
}

model ContractSlotVersion {
  id           String   @id @default(uuid())
  slotId       String
  revision     Int
  isCurrent    Boolean  @default(true)
  bodyText     String?
  ocrRaw       String?
  fileUrl      String?
  fileName     String?
  createdById  String
  createdAt    DateTime @default(now())

  slot ContractSlot @relation(fields: [slotId], references: [id], onDelete: Cascade)

  @@unique([slotId, revision])
  @@index([slotId, isCurrent])
}

model DealContract {
  id                 String   @id @default(uuid())
  supplyOfferId      String
  slotId             String
  contentRevisionId  String   // 對應凍結時之版本／內容指紋 id
  buyerPartyJson     Json     // 使用者填寫之買方最終資料
  sellerPartyJson    Json
  termsJson          Json?
  draftBodyText      String?
  canonicalBodyText  String?  // 送簽凍結
  canonicalPdfHash   String?
  canonicalPdfUrl    String?
  exportedAt         DateTime?
  createdById        String
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt

  slot ContractSlot @relation(fields: [slotId], references: [id], onDelete: Cascade)

  @@index([supplyOfferId, slotId])
  @@index([slotId, contentRevisionId])
}

model SignedContractSubmission {
  id                 String   @id @default(uuid())
  supplyOfferId      String
  slotId             String
  contentRevisionId  String   // 必須對照凍結版
  dealContractId     String?
  fileUrl            String
  fileName           String
  extractedText      String?
  ruleDiffJson       Json?
  aiReportJson       Json?
  riskLevel          String?  // LOW | MEDIUM | HIGH
  humanDecision      String?  // OK | ISSUE | RESIGN | PENDING
  aiRan              Boolean  @default(false)
  uploadedById       String
  createdAt          DateTime @default(now())

  slot ContractSlot @relation(fields: [slotId], references: [id], onDelete: Cascade)

  @@index([slotId, contentRevisionId])
  @@index([supplyOfferId])
}

model SupplyClientReport {
  id                 String   @id @default(uuid())
  supplyOfferId      String
  createdById        String
  fieldSelectionJson Json     // 本次勾選欄位快照
  pdfUrl             String?
  createdAt          DateTime @default(now())

  supplyOffer SupplyOffer @relation(fields: [supplyOfferId], references: [id], onDelete: Cascade)

  @@index([supplyOfferId, createdAt])
}
```

**客戶報告可勾選欄位組（建議）：** `product_specs`、`trade_flow`、`commission`、`payment_terms`、`qty_spot_future`、`delivery_region`、`price`、`custom_blurb`。Admin 可維護「可對外欄位」定義。

### 5.7 可見性助手（欄位級 · R5）

**規則：** Owner 或 `SYS_ADMIN` → 完整物件；其他 `USER` → 僅非 PII 白名單投影。匹配列表／匹配 PDF／非 Owner 詳情共用同一 helper（如 `projectLeadForViewer`／`projectOfferForViewer`）。

#### 建議非 PII 白名單（其他 USER 可見）

| 實體 | 建議可見欄位 |
|------|----------------|
| 共用 | `id`、`title`、`status`、`currency`、`tradeTermCodes`、關鍵 `specValues`（品牌／型號／形態／GPU／數量相關公開規格）、數量區間摘要、`unitPrice`／`targetPrice`（若產品定為商務摘要）、`leadTimeDays`、`score`／`scoreBreakdown`（匹配場景）、`isIncomplete`／「資料不完整」、`ownerDisplayName`（顯示名，非電話）、`updatedAt`／`lastTimelineAt`（僅日期 meta） |
| 貨源額外 | `quantityAvailable`（可）、公開規格摘要 |
| 客源額外 | `quantityMin`／`quantityMax`（可） |

#### 明確禁止回傳（其他 USER）

`contactName`、`contactPhone`、`contactEmail`、完整地址、內部 `note`、合約正文／`canonicalBodyText`、倉位全文、INTERNAL 時間軸與附件、VIEW 足跡、未遮罩之完整 `companyName`／`supplierName`（遮罩等級見 §12）、任何可還原 PII 的原始上傳。

| 欄位群 | 匹配摘要／其他 USER | Owner | Admin |
|--------|:------------------:|:-----:|:-----:|
| 標題、關鍵規格、數量摘要、幣種、條件交集、分數、資料不完整 | ✓ | ✓ | ✓ |
| 公司／供應商名 | 依 §12 遮罩 | ✓ | ✓ |
| 聯絡人／電話／Email | — | ✓ | ✓ |
| 內部備註、合約正文、INTERNAL 日誌、VIEW | — | ✓ | ✓ |

---

## 6. 匹配引擎

### 6.1 設計原則

- **可解釋：** 每筆 `MatchHit` 帶 `scoreBreakdown`。  
- **可配置：** `isMatchKey`＋權重表由 Admin 字典控制。  
- **可升級：** MVP＝規則 `RuleScorer`；介面 `MatchScorer`；第 2 期可掛 AI（不阻塞主路徑）。  
- **同步優先：** 單筆寫入同步計算；全量重算＝Admin「重建匹配」。  
- **無同組加成：** 已廢止銷售組；**不**實作 ~~同組加成~~。

### 6.2 MVP 計分（可調）

| 維度 | 權重 | 規則 |
|------|------|------|
| 硬過濾：狀態 ACTIVE | — | **唯一硬條件**；非 ACTIVE 不匹配 |
| 型號／品牌／形態／GPU 等 | 高 | **軟計分**（該維 0 分不踢出）；收窄靠手動篩選 |
| 付款／幣種 | 中 | 發現階段軟；出約階段可另做校驗 |
| 數量區間 | 中 | 相交加分；不相交降分仍可進清單 |
| 交期／價格／地區 | 低 | 軟性加減分 |
| 資料新鮮度 | 低 | 依 `lastTimelineAt` 略加分 |
| ~~同組加成~~ | — | **廢止** |

**最低分門檻：** `score >= 25`（偏召回；Admin 可調）。

### 6.3 正規化

- 型號／Part：去空白、統一大小寫、去常見分隔符  
- 數值：MVP 同單位直比；單位換算表列第 2 期  
- ENUM：只允許字典值  

### 6.4 AI 升級鉤子（第 2 期）

```ts
interface MatchScorer {
  score(pair: MatchPair): Promise<{
    ruleScore: number
    aiScore?: number
    combinedScore: number
    rationale?: string
    breakdown: Record<string, number>
  }>
}
```

- MVP 只實作 `RuleScorer`。  
- `AI_MATCH_ENABLED=false` 時永不呼叫 `AI_MODEL_MATCH`。  
- `MatchHit.aiScore`／`aiRationale`／`scorerVersion` 可 null。

### 6.5 實作落點

| 檔案 | 職責 |
|------|------|
| `src/lib/trading/normalize.ts` | 規格正規化 |
| `src/lib/trading/matchEngine.ts` | 硬過濾＋計分 |
| `src/lib/trading/visibility.ts` | 非 PII 投影 |
| `src/lib/trading/permissions.ts` | `requireTradingContext`、Owner／Admin 守衛 |
| `src/lib/trading/timeline.ts` | `appendTimelineEntry`、diff |
| `src/lib/trading/recordView.ts` | VIEW 去重 |
| `src/lib/trading/contractSlot.ts` | 倉位隔離、凍結 revision、核對入口守衛 |
| `src/app/actions/trading/*.ts` | Server Actions |

---

## 7. 產品資訊架構（IA）與路由

### 7.1 路由（R6）

| 路由 | 誰用 | 內容 |
|------|------|------|
| `/` | 全員 | 儀表板：最近匹配、我的貨／客、待核對回簽（若有） |
| `/supplies`、`/supplies/[id]` | 依可見性 | 貨源列表／詳情＋匹配＋日誌＋倉位列表＋報告入口 |
| `/supplies/[id]/slots/[slotId]` | Owner／Admin | **倉位工作台**：編修／AI 出約／回簽核對 |
| `/customers`、`/customers/[id]` | 依可見性 | 客源對稱（無多倉位 MVP） |
| `/matches` | 全員 | 匹配收件匣＋手動篩選；可產匹配列表 PDF |
| `/admin` | Admin | 字典、使用者、OpenRouter／AI 開關、重建匹配、稽核 |
| `/deals/...` | 可選 | **僅**深鏈進入某 slot 工作台之別名；**禁止**脫離 slot 的全局出約台 |
| ~~`/contacts`~~ | — | **不起用** |
| ~~`/team`~~ | — | **不起用** |

> 路徑前綴非重點（根或 `/trading` 皆可）；以模組地圖為準。UI：**簡體中文 zh-CN 為主**；en 可骨架。

### 7.2 導航

- 一級：貨源／客源／匹配／（Admin）管理  
- **不**出現：聯繫、銷售組、本組總覽  
- **不**修改 deco_sys `plugins.ts`

### 7.3 關鍵 UI 狀態

1. 新增貨源：動態規格＋交易條件；Save Gate 未過禁用儲存；缺完整度→「資料不完整」  
2. AI 錄貨：貼文／語音＋圖 → 欄位核對 → 確認入庫  
3. 匹配列：分數 Pill、條件交集、非 PII、不完整徽章；**無**「要求聯繫」  
4. 時間軸：備註、diff、附件、VIEW（僅 Owner／Admin）  
5. 倉位列表→倉位工作台：出約／凍結／回簽核對  
6. 客戶貨源報告：勾選欄位→產 PDF（權限失敗則拒絕）  

---

## 8. 技術方案（獨立專案）

| 項目 | 選擇 | 理由 |
|------|------|------|
| 倉庫 | 新建獨立 repo | 與現網隔離 |
| 框架 | Next.js App Router | 團隊熟悉 |
| 寫入 | Server Actions | 同棧經驗 |
| DB | 獨立 PostgreSQL＋Prisma | 禁止共表 |
| 認證 | 自有 Session／JWT | 與 deco_sys 分離 |
| AI | **統一 OpenRouter**；每功能獨立模型 id | 金鑰僅伺服器 |
| 測試 | match／permissions／visibility／slot 隔離純函式單測 | 核心可無 DB 測 |

### 8.1 TradingContext（僅兩角色）

```ts
type TradingContext = {
  userId: string
  role: 'SYS_ADMIN' | 'USER'
  isSysAdmin: boolean
  tradingActive: boolean
}
```

所有 trading actions 第一行：`const ctx = await requireTradingContext()`。  
**禁止** context 再帶 `teamId`／`SALES_MANAGER`／`SALES_REP`。

### 8.2 OpenRouter 環境變數

| 變數 | 用途 | MVP |
|------|------|-----|
| `DATABASE_URL` | Postgres | 必填 |
| `AUTH_SECRET` 等 | 登入 | 必填 |
| `OPENROUTER_API_KEY` | 唯一 AI 金鑰 | 必預留 |
| `OPENROUTER_BASE_URL` | 可選 endpoint | 預留 |
| `AI_MODEL_CONTRACT` | 倉位內出約生成 | MVP（有 key） |
| `AI_MODEL_CONTRACT_VERIFY` | 回簽核對 | MVP（R4） |
| `AI_CONTRACT_ENABLED` | 出約開關 | 預設 true（有 key） |
| `AI_CONTRACT_VERIFY_ENABLED` | 核對開關 | 預設 true（有 key） |
| `AI_MODEL_SUPPLY_INTAKE` | AI 錄貨（建議 vision） | MVP |
| `AI_SUPPLY_INTAKE_ENABLED` | 錄貨開關 | 預設 true（有 key） |
| `AI_MODEL_MATCH` | AI 匹配 | 第 2 期；預設關 |
| `AI_MATCH_ENABLED` | AI 匹配開關 | 預設 false |
| `AI_MODEL_OCR_ASSIST` | OCR／規格輔助 | 預留 |
| `AI_OCR_ASSIST_ENABLED` | OCR 開關 | 預設 false |
| `AI_MODEL_DEFAULT` | 後備模型 | 預留 |
| `AI_REQUEST_TIMEOUT_MS` | 逾時 | 預留 |
| `AI_MAX_TOKENS_CONTRACT` 等 | token 上限 | 預留 |

金鑰**永不**進前端。無 key／功能關閉 → 該 AI 能力降級，**不阻塞** CRUD／匹配／手動 PDF。

### 8.3 安全要點

1. **服務端強制**可見性；禁止只靠前端藏欄位。  
2. 其他 USER 的 API 回應必須先經非 PII 投影；測試覆蓋「不得出現電話／Email」。  
3. 時間軸／附件／回簽檔／報告 PDF 下載一律重驗權限。  
4. 出約／核對 action **校驗** `slot.supplyOfferId === body.supplyOfferId`，拒絕跨貨源 `slotId`。  
5. VIEW 僅 Owner／Admin；寫入防遞迴。  
6. 無權讀完整資源 → API **404**（防枚舉）＋ UI Toast。  
7. Admin 後台可顯示「AI key 已配置／未配置」，**不**顯示完整 key。  

---

## 9. 分期計劃

### 第 0 期 — 骨架

- 新倉庫、CI、README、環境變數殼  
- Prisma models（**無** SalesTeam／ContactRequest）＋空路由  

### 第 1 期 — MVP（對齊 R6）

1. Auth＋`User.role`（SYS_ADMIN｜USER）  
2. 客／貨 CRUD＋Save Gate 框架＋「資料不完整」徽章  
3. 字典種子＋手動篩選  
4. 匹配引擎＋MatchHit；非 PII 遮罩  
5. 時間軸（含 VIEW）＋歷史日誌 PDF  
6. 匹配列表 PDF  
7. 客戶貨源報告（Owner＋Admin；每次欄位勾選）  
8. 貨源多 `ContractSlot`＋版本  
9. 倉位內 AI 出約＋凍結 canonical  
10. 回簽上傳＋規則 diff＋AI 核對  
11. AI 錄貨（文字／語音＋圖）  
12. Admin：使用者／字典／AI／重建匹配  
13. **不做：** 聯繫、組、意向解鎖  

**MVP 成功標準（＝工作坊 S9.1 · R6）：**

1. USER 不可改系統設定；Admin 可改字典／使用者／AI  
2. 建貨：Save Gate（§5.2b／R2b-1.0）通過可存；其餘缺項標「資料不完整」；支援多套餐  
3. 他人主檔僅非 PII；Owner／Admin 看完整  
4. 客戶貨源報告：僅 Owner＋Admin，每次可選欄位；匹配列表 PDF 可用  
5. **無**聯繫請求／意向解鎖  
6. 在**貨源倉位內**出約＋回簽核對（不跨貨源混條款）→ 人工確認  
7. Admin：參數／帳號／AI；**無**銷售組頁  

### 第 2 期（不阻塞 MVP）

- AI 匹配可能性（`MatchScorer`＋`AI_MODEL_MATCH`）  
- 規格同義詞／單位換算、客源側 AI 錄入對稱  
- Email／WhatsApp 通知、SSO、倉庫正式名  
- 產品報告品牌化／多語、完整稽核報表  

---

## 10. 種子資料

### 10.1 帳號（演示）

| 帳號 | role | 用途 |
|------|------|------|
| admin@demo | SYS_ADMIN | 字典／AI／稽核 |
| user-a@demo | USER | 建貨、倉位出約、客戶報告 |
| user-b@demo | USER | 建客；僅見 A 貨非 PII |
| user-c@demo | USER | 第二貨主；驗證跨人遮罩與報告拒絕 |

**不要**種子 ~~經理／組／聯繫請求~~。

### 10.2 交易條件

| code | 中文 |
|------|------|
| LC | 信用証 |
| TT | 電匯 |
| CASH | 現金 |
| PREPAID | 預付 |
| OA | 記帳／帳期 |
| MIXED | 混合（需備註） |

### 10.3 撮合欄位

六區固定欄對齊同事約 20 項分類（詳見工作坊 S2）。  
**客源：** 設備多選、數量支援以上／以下／區間。  
**貨源：** 實配為主。  
聯繫／地址**不**進公開摘要。

### 10.4 演示最短路徑

```text
Admin 種子／字典／AI
  → USER-A 建貨（可 AI 錄貨；可缺項→資料不完整）
  → USER-B 建客 → 雙方見匹配（非 PII）
  → A 開倉位 → AI 出約 → 凍結 → 上傳回簽 → 核對報告
  → A 勾選欄位產客戶貨源報告；B 嘗試代產 → 拒絕
  → 匯出歷史日誌 PDF／匹配列表 PDF
```

---

## 11. 風險與緩解

| 風險 | 影響 | 緩解 |
|------|------|------|
| 規格自由文字導致匹配差 | 撮合無用 | 字典約束；軟計分＋手動篩選；顯示低分 |
| 非 PII 投影漏欄 | 隱私事故 | 單一 `visibility.ts`；單測禁止電話／Email 出現 |
| 跨貨源混條款 | 錯約／法律風險 | 出約／核對強制 `slotId`；TC 覆蓋跨 supply 拒絕 |
| 回簽 AI 誤報 | 誤判 | 規則＋AI 雙軌；強制人工裁定；永不自動生效 |
| 多套餐／價格單位誤解析 | 錯價入庫 | §5.2b 正規化規則；AI 禁止臆造；人工確認 |
| 全表掃描效能 | 變慢 | MatchHit 物化；後期倒排索引 |
| 附件直鏈洩漏 | 外泄 | 下載 action 重驗；短效 URL |
| VIEW 刷屏 | 時間軸淹沒 | 30 分鐘去重；不刷新最後跟進日 |
| 誤實作歷史 S5 聯繫流 | 範圍膨脹／矛盾 | 本文件為權威；S5 正文標歷史勿做 |

---

## 12. 待確認決策（僅剩這些）

> 下列為**唯一**仍待產品拍板項。經理／組／聯繫／意向相關問題 **已關閉，勿再列入**。

| # | 決策 | 狀態 |
|---|------|------|
| 1 | ~~Save Gate 硬擋欄位最終名單~~ | **已鎖定 → §5.2b／R2b-1.0** |
| 2 | **公司／供應商名**在匹配與他人詳情：完全遮罩／首尾／全名？ | 待定 |
| 3 | **不完整貨源**是否在匹配中額外降分或可篩除？（徽章必做） | 待定 |
| 4 | **倉庫正式名**、是否 SSO、DB 實例命名 | 待定（不阻 MVP 骨架） |
| 5 | **AI 匹配**是否第 2 期正式開啟（插件已預留） | 預設第 2 期 |
| 6 | 盤口「w／萬」預設幣種（CNY vs USD）當訊息未寫明時 | 待定（UI 必選；不可默認猜） |

**已鎖定、勿再問：** 兩角色、無銷售組、無聯繫解鎖、無「意向後才出約」、客戶報告僅 Owner＋Admin、出約／核對綁定貨源倉位、客源多倉位 MVP 不做、與 deco_sys 分專案、**貨源 Save Gate／輸入模版（§5.2b）**。

---

## 13. 開工任務（T0～T9 · R6）

| 序 | 任務 | 產出 |
|----|------|------|
| **T0** | 建立**新倉庫**、環境變數（含 OpenRouter 殼）、CI、README | 空專案可部署 |
| **T1** | Prisma：User(role)、CustomerLead、SupplyOffer（§5.2b 欄＋`isIncomplete`）、**SupplyPricePackage**、Spec／TradeTerm、MatchHit、Timeline／Attachment、**ContractSlot／Version**、DealContract、SignedContractSubmission、SupplyClientReport；**無** SalesTeam／ContactRequest | migration 可跑 |
| **T2** | 登入殼＋TopNav（貨源／客源／匹配／Admin）；i18n zh-CN | 選單可見；無 `/contacts`／`/team` |
| **T3** | `permissions.ts`＋`visibility.ts`＋單元測試（他人無 PII；報告權限；slot 隔離） | TC 綠 |
| **T4** | Admin：使用者、字典種子、AI 模型覆寫／開關、重建匹配 | 可演示設定 |
| **T5** | 客／貨 CRUD＋**§5.2b Save Gate／套餐子表**＋「資料不完整」＋AI 錄貨（可先手填後接 AI） | USER 可登錄 |
| **T5b** | 時間軸 UI：NOTE／STATUS／diff／附件／VIEW（僅 Owner＋Admin）＋歷史日誌 PDF | 日誌可用 |
| **T6** | `matchEngine`＋MatchHit＋匹配 UI／匹配列表 PDF | 新增後出清單 |
| **T7** | 貨源多倉位 CRUD＋版本；倉位頁路由 | 兩倉位互不覆蓋 |
| **T8** | 倉位內 AI 出約→凍結 canonical；回簽上傳→規則 diff＋AI 核對 UI | S9.1 #6 |
| **T9** | 客戶貨源報告（欄位勾選）＋種子用戶演示腳本走通 S9.1 七條 | MVP 可驗收 |

---

## 14. 結論

本文件是 **GPU／AI 伺服器電子交易系統** 的 **R6 開碼權威**：兩角色團隊 CRM、自動撮合、多類 PDF、貨源多合約倉位、**倉位綁定**的 AI 出約與回簽核對、他人僅非 PII。與 deco_sys **分專案**實作。

**下一步：** 依 §13 T0 起在新倉庫開碼；驗收以 **S9.1（R6）** 七條為門檻；貨源輸入依 **§5.2b（R2b-1.0）**。工作坊 S5～S8 若與本文件衝突，**以本文件與文首 R2～R6 為準**。

---

## 15. 步驟認證總表

| 步 | 主題 | 認證狀態 | 對應本報告 | 工作坊 |
|----|------|----------|------------|--------|
| S1 | 組織／角色（**R2：Admin／USER**） | **已認證 → R2** | §1.3、§3、§8 | 文首 R2 |
| S2 | 客／貨、篩選、AI 錄貨、出約能力 | **已認證 S2-1.4 → R6 倉位綁定** | §4.1–4.4、§5、§10 | S2.9、文首 R6 |
| S3 | 更新日誌／附件／VIEW | **已認證 S3-1.0 → R5 可見性** | §4.5 | S3 |
| S4 | 匹配引擎（軟計分；AI 預留） | **已認證 S4-1.0** | §4.1–4.2、§6 | S4 |
| S5 | ~~聯繫、意向、解鎖、意向後出約~~ | **已認證 S5-1.0＝歷史；R5／R6 不起用** | —（勿實作） | 文首 R5；S5 正文＝歷史 |
| S6 | IA／路由／新專案殼／OpenRouter | **已認證 S6-1.0 → 路由去聯繫／組** | §7–8 | S6 |
| S7 | 權限／可見性 | **已認證 → R2＋R5** | §3、§5.7、§8.3 | 文首 R5 |
| S8 | Admin 設定／種子 | **已認證 → 無組頁** | §9、§10、§13 | S8 |
| S9 | MVP 驗收／第 2 期 | **已認證 S9-1.5（R6）** | §9、§11–12 | S9.1 |

**認證約定：** 開碼與 PR 審查以本表「現行」欄為準；標「歷史不起用」之步驟正文不得作為實作依據。

---

## 附錄 A — 用戶故事（R6）

1. 作為 **USER**，我登錄新盤源後，想立刻看到全系統可能匹配的客源**非 PII**摘要。  
2. 作為 **USER**，我希望每一筆客／貨都有狀況＋備註時間軸，並可匯出**歷史日誌 PDF**。  
3. 作為貨源 **Owner**，我可為**自己的**貨源勾選欄位，產生給客戶看的**貨源資料報告 PDF**；其他 USER 不能代我產。  
4. 作為 **USER**，我可為自己的貨／客匯出**匹配列表 PDF**（含「資料不完整」標示）。  
5. 作為貨源 **Owner**，我可在同一貨源開多個**合約倉位**，改 A 不影響 B。  
6. 作為貨源 **Owner**，我在**某一倉位內**填買賣雙方資料，用 AI 協助出約並凍結該倉位 canonical。  
7. 作為貨源 **Owner**，我上傳回簽檔後，系統對照**同一倉位**凍結版做規則＋AI 核對，由我人工裁定。  
8. 作為其他 **USER**，我看他人貨／客時只能見非 PII；看不到電話、Email、合約正文與 VIEW。  
9. 作為 **SYS_ADMIN**，我配置字典、使用者與 AI 模型，並可稽核完整資料；**無**銷售組管理頁。  
10. 作為 **USER**，我可用 AI 錄貨（文字／語音＋圖）整理欄位後確認入庫；Save Gate 未過則不能存。  

> ~~要求聯繫／同意後互見電話／本組經理看組員明細~~ — **非現行故事。**

---

## 附錄 B — Action 清單（R6）

### 主檔與匹配

- `createSupplyOffer`／`updateSupplyOffer`／`listSupplyOffers`／`getSupplyOffer`（成功後 `recordSubjectView`）  
- `createCustomerLead`／`updateCustomerLead`／`listCustomerLeads`／`getCustomerLead`（同上）  
- `listMatchesForSupply`／`listMatchesForCustomer`／`exportMatchListPdf`  
- `rebuildMatchesForOffer`（Admin／系統）  

### 時間軸與 PDF

- `listTimelineForSubject`／`addTimelineNote`／`addTimelineStatus`  
- `uploadTimelineAttachment`／`downloadTradingAttachment`  
- `recordSubjectView`／`listRecentViewers`（**僅 Owner／Admin**）  
- `voidTimelineEntry`（Admin）  
- `exportTimelinePdf`  

### 客戶貨源報告（R6）

- `createSupplyClientReport`（校驗 Owner｜Admin；寫入 `fieldSelectionJson`）  
- `listSupplyClientReports`／`downloadSupplyClientReport`  

### 合約倉位／出約／核對（必須帶 supplyId＋slotId）

- `createContractSlot`／`updateContractSlot`／`listContractSlots`／`getContractSlot`  
- `createContractSlotVersion`／`setCurrentSlotVersion`  
- `generateDealContractDraft`（AI；僅本 slot 上下文）  
- `exportDealContractCanonical`（凍結 `contentRevisionId`）  
- `submitSignedContract`（校驗 `slotId`＋`contentRevisionId`）  
- `runContractVerify`／`decideContractVerify`  

### Admin

- `adminUpsertUser`／`adminUpsertTradeTerm`／`adminUpsertSpec*`  
- `adminGetAiSettings`／`adminUpdateAiSettings`  
- `adminRebuildAllMatches`／`adminAuditQuery`  

### 明確不實作（廢止）

- ~~`createContactRequest`／`respondContactRequest`／`listContactRequests`~~  
- ~~`confirmDealIntent`~~  
- ~~`adminUpsertSalesTeam`／`adminAssignMember`／`managerListTeamOverview`~~  

---

*文件結束 — R6 開碼權威 · 2026-12-04 Asia/Shanghai*


---

# 〔分隔〕逐步認證工作坊

---

# 電子零件交易系統 — 逐步認證工作坊

> **文件性質：** **第二部分（給開發）** 的逐步認證底稿與鎖定細節；與主報告同屬技術規格冊。  
> **客戶白話版：** [electronics-trading-client-brief.md](./electronics-trading-client-brief.md)（第一部分）  
> **主報告：** [electronics-trading-system-dev-report.md](./electronics-trading-system-dev-report.md)  
> **認證等級：** `草案` → `工作預設` → `已認證`（變更需改版號）  
> **狀態：** S1～S9 已認證；**R2～R6 已鎖定**（2026-12-04）

---

> ## ⛔ 開碼權威／歷史勿實作
>
> **實作依據（僅此）：** 文首 **R2～R6** 橫幅 ＋ **S2.9**（AI 錄貨）＋ **S9.1**（MVP 驗收）＋ 主報告 **§2–§13**（含 **§5.2b 貨源輸入模版**）。  
> **一律勿實作：** `ContactRequest`、`DealIntent`、`SalesTeam`、經理／組頁、**REP 不可建貨**、聯繫解鎖 PII、全域 `/deals` 當預設出約台、跨貨源混用條款／附件。  
> **歷史段落：** **S5 全文**，以及任何與 **R5／R6** 矛盾的「已鎖定決策」——僅留作討論紀錄，**不作開碼契約**。  
> 下文若仍出現「聯繫／意向／組長／本組經理／解鎖電話」，預設視為**已廢止**，除非該句已標「現行／R2～R6」。

---

## ⚠ 修訂 R6 — 客戶貨源報告權限 ＋ 出約／核對綁定貨源倉位（**已鎖定**）

### R6.1 給客戶看的「貨源資料報告」

| 項 | 鎖定 |
|----|------|
| 誰可生成 | **該貨源發起人（Owner）** 與 **Admin** |
| 範圍 | **每一筆貨源**各自可生成 |
| 欄位 | 每一次生成時，發起人／Admin **勾選本次要展示的資料**（規格、流程、佣金等可選） |
| 其他 USER | **不可**為他人貨源產此報告 |

（對齊並強化原 R3「客戶產品報告」。）

### R6.2 出約 AI 與合約核對＝在「該貨源的合約倉位」內完成

| 項 | 鎖定 |
|----|------|
| 原因 | 每貨源合約條款／附件不同；必須避免與**其他貨源**的合約、附件混淆 |
| 入口 | 進入**某一貨源** → **某一 `ContractSlot` 倉位** → 在該倉位內做「AI 出約協助」與「回簽核對」 |
| 出約 AI | 以**本倉位**正文＋本倉位附件為主要依據；使用者仍可在同畫面補最終買賣雙方資料；AI **不得**自動拉取其他貨源／其他倉位條款 |
| 回簽核對 | 對照基準＝**本倉位送簽時凍結的 canonical**（`slotId`＋`contentRevisionId`）；上傳回簽件也挂在本倉位 |
| 禁止 | 全域「跨貨源混用底稿」的出約台；跨 slot 默認合併條款 |

```text
SupplyOffer（本筆貨源）
  └─ ContractSlot（本倉位）
       ├─ 正文／附件（僅本倉位）
       ├─ AI 出約協助（可填買賣雙方最終資料）→ 產 PDF → 凍結 canonical
       └─ 上傳回簽 → AI 核對（只對本倉位 canonical）
```

> R5.3「買賣雙方資料由使用者輸入、AI 協助」仍然成立，但**工作台必須嵌在貨源倉位內**，不是脫離貨源的全局頁。

---

## ⚠ 修訂 R5 — 可見性／取消聯繫流程／出約改為雙方資料工作台（**已鎖定**）

> 依據產品回覆（2026-12-04）：他人主檔可見性、取消聯繫／意向溝通、出約 UX 重做。

### R5.1 他人主檔可見性

| 讀者 | 自己的客／貨 | 他人的客／貨 |
|------|--------------|--------------|
| `USER`（Owner） | **完整**（含 PII、合約正文、日誌、VIEW） | **僅非 PII 詳情**（規格／數量／商務摘要等）；**無**電話／Email／完整公司聯絡／合約正文／INTERNAL 日誌 |
| `SYS_ADMIN` | 完整（稽核） | 完整（稽核） |

- **廢止**「聯繫同意後解鎖 PII」路徑（見 R5.2）。  
- 匹配列表／匹配 PDF／非 Owner 詳情頁共用同一套非 PII 遮罩。

### R5.2 取消「聯繫請求／意向確認／聯繫解鎖」溝通功能（MVP）

| 舊能力 | R5 |
|--------|-----|
| `ContactRequest` 發起／同意／拒絕／40 天逾時 | **不起用** |
| `DealIntent` 確認意向 | **不起用** |
| 同意後互見負責人聯絡 | **不起用**（改 R5.1） |
| 「聯繫後才可出約」門檻 | **不起用** |

**理由：** 現階段以**公司內部人員**管理貨客為主，不需要複雜的跨人溝通工作流。  
下文 S5／S7 若仍寫聯繫狀態機＝**歷史規格，不作實作依據**。

### R5.3 出約＝買賣雙方資料＋AI（**R6 修正：必須在貨源倉位內**）

```text
貨源詳情 → 合約倉位 ContractSlot
  ├─ 本倉位正文／附件（唯一條款來源，不混其他貨源）
  ├─ 使用者填寫最終買方／賣方資料與交易條件
  └─ AI 協助補齊並生成草稿 → 審核 → PDF（凍結本倉位 canonical）
       → 回簽核對挂本倉位（R4＋R6）
```

| 項 | 鎖定 |
|----|------|
| 主輸入 | 買賣雙方最終資料（使用者填）＋**本倉位**條款／附件 |
| 隔離 | 嚴格按 `supplyId`＋`slotId`；禁止跨貨源／跨倉位默認混稿 |
| 詳見 | **R6.2** |

### R5.4 Save Gate／完整度

- **已鎖定 → R2b-1.0／主報告 §5.2b**（不再待定）。

### R5.5 「客源多倉位」說明（非新需求，是先前預留）

先前 R4 曾寫「客源 MVP 對稱預留」＝客源是否也像貨源一樣，可掛**多個獨立合約／文件倉位**（例如買方來約、信用文件）。  
**不是**「給客戶看的產品報告」。  
**R5 建議 MVP：** **僅貨源做多倉位 UI**；客源多倉位**不做**（或只留 schema 註記），除非日後要歸檔買方多份來約。

### R5.6 「 scrub 哪份報告」說明

先前問是否授權改的，是指倉庫裡的**開發規格文件**（`electronics-trading-system-dev-report.md`＋`electronics-trading-step-workshop.md`），把舊「組／經理／聯繫」段落改成 R2／R5 權威版。  
**不是**「貨源給客戶看的產品報告 PDF」功能。本輪已依 R5 同步改寫開發規格。

---

## ⚠ 修訂 R4 — 多合約倉位 ＋ 回簽 AI 核對（**已鎖定方向**）

### R4.1 貨源多合約／附加文件倉位（各自獨立）

| 項目 | 規格 |
|------|------|
| 模型 | `SupplyOffer` 1—N **`ContractSlot`（倉位）**；每倉位 1—N **`ContractSlotVersion`** |
| 倉位 | 使用者可新增多個：標題／類型（主約、補充協議、保固、報價附件、其他）＋排序 |
| 獨立修改 | **改 A 倉位不影響 B**；每倉位自有 `isCurrent` 版本鏈、OCR／正文、附件檔 |
| 附加文件 | 非「合約正文」類亦可入倉位（類型=`ATTACHMENT`），同樣可換版 |
| 客源 | **R5：MVP 不做多倉位 UI**（僅貨源）；客源多倉位＝「買方也可掛多份獨立文件」之意，非產品報告 |
| UI | 貨源詳情「合約與文件」列表 → 進單一倉位編輯／換版／匯出 |
| 與舊 S2.7 | 原「單一來源合約多版」升級為「**多倉位 × 每倉位多版**」 |

```text
SupplyOffer
  └─ ContractSlot[]          // 獨立倉位
       ├─ title, kind, sortOrder
       └─ ContractSlotVersion[]  // 該倉位歷史；僅一版 isCurrent
            ├─ files / ocrRaw / bodyText
            └─ exportedAt …
```

### R4.2 回簽合約 AI 核對 — 具體實作建議（**重要**）

**目標：** 系統出約給雙方簽署後，上傳「簽回來的檔」，自動對照**系統內出約正文（canonical）**，偵測是否被偷偷刪減／改寫；產出報告供人確認。

#### 建議流程

```text
① 出約定稿（挂在 ContractSlot）
   DealContract／倉位送簽快照存：slotId、contentRevisionId、
   canonicalBodyText、canonicalPdfHash、exportedAt
   （canonical ＝該倉位該 revision；禁止只挂裸 dealId）
② 交雙方簽署（系統外）
③ 回簽上傳
   上傳 signed PDF／圖片 → 建 SignedContractSubmission
   （必須挂 slotId ＋ contentRevisionId；可選附帶 dealId 僅作業務關聯）
④ 抽取
   優先：PDF 文字層抽取；無文字層 → OCR（可重用 S2.7）
   → signedExtractedText（保留頁面／區塊座標供高亮）
⑤ 雙軌比對（建議同時做）
   A. 規則／diff 層：正規化空白後做段落／句子對齊 + 數字／金額／日期／條款編號抽取比對
   B. AI 層（OpenRouter · AI_MODEL_CONTRACT_VERIFY）：
      輸入 = 本倉位 canonical 分段 + signed 全文（過長則分塊 map-reduce）
      輸出嚴格 JSON：missingClauses[]、alteredClauses[]、addedClauses[]、
        numberMismatches[]、riskLevel、summary、evidenceQuotes[]
⑥ 核對報告 UI
   並排／高亮差異；風險等級；人工「確認無重大差異／有問題／需重簽」
⑦ 寫時間軸 CONTRACT_VERIFY（挂本 slot）；永不自動改 canonical、不自動標「已生效」
```

#### 為什麼要「規則 + AI」雙軌

| 層 | 擅長 | 不足 |
|----|------|------|
| Diff／規則 | 漏段、數字被改、條款編號消失——可重現、可測 | 排版重組、同義改寫、蓋章簽名區噪音 |
| AI 語意 | 改寫後仍「少了一段義務」、語意縮水 | 需 schema 約束；可能誤報 → **必須人工審** |

#### 實作要點

| 項 | 建議 |
|----|------|
| Canonical 鎖定 | 一經「送簽／匯出簽署版」即凍結該倉位之 `slotId`＋`contentRevisionId`；之後改草稿＝新 revision；`DealContract` canonical 與 `SignedContractSubmission` 皆對齊 `ContractSlot`，**不可**只挂裸 `dealId` |
| 正規化 | 去頁眉頁腳、簽名欄佔位、全形半形、空白；比對前統一 |
| 分塊 | 長約按「第 N 條」切塊分別核對再彙總，避免 context 爆掉漏檢 |
| 模型 | `AI_MODEL_CONTRACT_VERIFY`（可與出約模型不同）；`AI_CONTRACT_VERIFY_ENABLED` |
| 失敗降級 | 無 key／OCR 失敗 → 仍提供人工並排＋純文字 diff；標「AI 未跑」 |
| 安全 | 回簽檔與報告僅 **Owner／Admin**（無聯繫解鎖路徑）；下載重驗權限 |
| 測試 | 準備「故意刪一條」「改數量」「加不利條款」三套 fixture 做回歸 |

| ID | 案例 | 期望 |
|----|------|------|
| TC-R4-01 | 兩倉位各改正文 | 互不覆蓋 |
| TC-R4-02 | 回簽刪除一條款 | 報告列出 missing／高風險 |
| TC-R4-03 | 回簽只多簽名與日期 | 低風險或可忽略噪音 |
| TC-R4-04 | 未選 canonical revision 上傳 | 拒絕或強制選擇基準版 |

---

## ⚠ 修訂 R3 — 團隊貨客管理主調與 PDF 產出（**已鎖定**）

**產品主調：** 系統首先服務**整個團隊的貨源與客戶管理**（持續記狀況、備註、歷史可查可印），撮合／出約為其上能力，而非唯一中心。（**R5：** 「聯繫」非現行能力。）

| 能力 | MVP 規格 |
|------|----------|
| 狀況＋備註 | 每筆 `SupplyOffer`／`CustomerLead` 可隨時新增：`status`（字典或自由標籤）＋`note` 正文；寫入時間軸 `NOTE`／`STATUS_CHANGE` |
| 歷史日誌檢視 | 詳情頁時間軸；可篩類型；含系統事件與人工備註 |
| **歷史日誌 PDF** | Owner／Admin：`exportTimelinePdf(...)`（內部用） |
| **客戶貨源資料報告（R6）** | **僅該貨 Owner＋Admin**；每次勾選展示欄位後產 PDF；他人不可代產 |
| **匹配列表 PDF** | 對自己的貨／客；遮罩同 UI |
| **出約／回簽核對** | **必須在該貨源 ContractSlot 內**（R6.2）；不跨貨源混條款 |

**建議可勾選欄位組：** `product_specs`、`trade_flow`、`commission`、`payment_terms`、`qty_spot_future`、`delivery_region`、`price`、`custom_blurb` 等；Admin 可維護「可對外欄位」定義。

**開發要點：** 伺服端渲染 PDF（與來源約／成交約同一管道）；勾選結果存 `fieldSelectionJson` 快照以便重印同版；匹配 PDF 用當下 MatchHit 快照。

| ID | 案例 | 期望 |
|----|------|------|
| TC-R3-01 | Owner 匯出貨／客歷史日誌 PDF | 含狀況與備註時間序 |
| TC-R3-02 | 產品報告不勾佣金 | PDF 無佣金段落 |
| TC-R3-03 | 貨側匹配列表 PDF | 列匹配客摘要；非 Owner／非 Admin 無完整電話（R5 非 PII） |
| TC-R3-04 | 客側匹配列表 PDF | 列匹配貨；不完整貨有標示 |

---

## ⚠ 修訂 R2 — 角色模型（**已鎖定 · 覆蓋舊三角色／組別**）

| 項目 | 舊（已廢止） | **新（R2）** |
|------|--------------|--------------|
| 角色 | `SYS_ADMIN` / `SALES_MANAGER` / `SALES_REP` | **`SYS_ADMIN` / `USER`** |
| 組織 | `SalesTeam`＋組別隔離 | **無銷售組**；不以組拆權限 |
| 建貨 | 僅經理＋ | **`USER` 可建貨與建客** |
| 系統設定 | Admin（含組務） | **僅 Admin**：篩選／字典參數、使用者、AI 模型等 |
| 業務功能 | 依組／職級拆 | **`USER` 全權使用全部業務功能**（不可進系統設定） |
| 隱私 | 本組／他組 | **Owner＋Admin** 完整；**其他 USER** 僅非 PII；**無**聯繫解鎖 |

**開碼須以 R2 為準（並以 R5／R6 修正可見性／出約）。** 下文若仍出現「經理／組／REP／聯繫解鎖」，視為歷史紀錄；實作對照本節與主報告 §3。

| 能力 | USER | SYS_ADMIN |
|------|:----:|:---------:|
| 客／貨 CRUD（含 AI 錄貨）、匹配篩選、時間軸／狀況備註 | ✓ | ✓（支援） |
| 倉位出約／回簽核對、客戶貨源報告 | **僅該貨 Owner** | ✓ |
| 歷史日誌 PDF、匹配列表 PDF（R3；遮罩同 UI） | ✓（自己的） | ✓ |
| 系統設定：字典／篩選參數、使用者、AI 模型、重建匹配 | — | ✓ |

| ID | 案例 | 期望 |
|----|------|------|
| TC-R2-01 | USER 呼叫系統設定 API | 拒絕 |
| TC-R2-02 | Admin 改字典／AI 模型／使用者 | 允許 |
| TC-R2-03 | USER 新建貨源與客源 | 允許 |
| TC-R2-04 | USER 讀他人完整聯絡／PII | 拒絕／遮罩（僅非 PII） |
| TC-R2-05 | 聯繫流程／「同意」解鎖他人 PII | **不起用**；他人 PII **永不**因「同意」解鎖 |

---

## 總覽：開發步驟與認證狀態

| 步 | 代號 | 主題 | 認證狀態 | 依賴 |
|----|------|------|----------|------|
| 1 | S1 | 組織／角色（**R2：兩角色**） | **已認證 → R2 覆蓋** | — |
| 2 | S2 | 客貨／AI 出約／AI 錄貨 | **已認證 S2-1.4 → R2：USER 可建貨** | S1 |
| 3 | S3 | 更新日誌、附件、VIEW＋**R3 PDF** | **已認證 S3-1.0 → R3 擴充** | S2 |
| 4 | S4 | 匹配引擎 | **已認證 S4-1.0** | S2、S3 |
| 5 | S5 | 聯繫、意向、解鎖、出約 | **歷史** — 聯繫／意向 **R5 不起用** | — |
| 6 | S6 | 畫面 IA／路由／專案殼 | **已認證 S6-1.0**；路由以主報告 R6 為準（無 `/contacts` `/team`；出約在 slot） | S1 |
| 7 | S7 | 權限／可見性 | **已認證 → R2＋R5＋R6 矩陣** | S1–S6 |
| 8 | S8 | Admin 設定與種子 | **已認證 → 無經理本組頁** | S1–S7 |
| 9 | S9 | MVP 驗收／第 2 期 | **已認證 S9-1.5（R6）** | S1–S8 |

**認證對談規則：**

1. 每則回覆只處理**當前一步**。  
2. 回覆方式：`同意 S1` ／ `同意預設，但改：…` ／逐題 `1A 2B …`。  
3. 一步標成「已認證」後，內容凍結進主報告對應章節，並展開下一步。  
4. 開碼以 **R2～R6＋主報告 §2–§13＋S9.1** 為準（S5 聯繫流已廢止）。  
5. 任何已認證條款事後修改：必須在「變更紀錄」登記理由與版本。

---

## S1 — 組織、三角色、組別邊界（**R2／R5：本節舊三角色／組別已廢止**）

> **開碼權威：** 僅 `SYS_ADMIN`／`USER`（R2）；可見性與取消聯繫見 **R5**。下文三角色／SalesTeam 為歷史。

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 → R2／R5 覆蓋** |
| 版本 | S1-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 決策快照 | **1B**＋2A 3A 4A 5B 6A 7A 8A 10A 11A 12A；題 9 倉庫名仍可稍後定（不阻 S2） |

### S1.0 本章認證目標

產出一份可給實作／測試／審核共用的**組織與權限地基規格**：角色定義無歧義、組別基數約束可落庫、跨組拒絕規則可寫成自動化測試標題；並鎖定與現網 **deco_sys 分倉分部署** 的專案邊界。

### S1.1 術語（本章凍結）

| 術語 | 定義 |
|------|------|
| 現網系統 | 已運行的 deco_sys（財務／項目等），**本交易系統不嵌入其進程** |
| 交易專案 | 本電子零件交易系統之獨立程式庫／獨立部署單元（暫稱 *Electronics Trading*／倉庫名待定） |
| 交易用戶 | 已登入交易專案且（`isAdmin` 或存在有效 `TradingMembership`）的用戶 |
| 有效會員 | `TradingMembership.isActive = true`，且所屬 `SalesTeam.isActive = true`（若有組） |
| 本組 | 與當前用戶 `teamId` 相同的 `SalesTeam` |
| 他組 | `teamId` 不同的組 |
| 完整明細 | 客／貨主檔含聯絡、公司／供應商全名、內部備註等非遮罩欄位 |
| 遮罩摘要 | 匹配場景下允許露出的非 PII／弱識別欄位集合（細節在 S4／S2 認證） |
| 主經理 | 一組內 `role = SALES_MANAGER` 且 `isActive` 的會員；MVP 每組至多 1 人 |

### S1.2 部署與專案邊界（**1B 已確認：獨立專案**）

| 項 | 已確認／工作預設 | 說明 |
|----|------------------|------|
| 形態 | **已確認：獨立專案（新倉庫 + 獨立部署）** | 與現網 deco_sys **程式碼、進程、發佈管道分離** |
| 資料庫 | **工作預設：獨立 PostgreSQL**（獨立 `DATABASE_URL`） | 不共用 deco_sys 業務表；避免帳本與交易耦合、權限誤用 |
| 帳號體系 | **工作預設：交易專案自有 User／Session** | 不直接讀寫 deco_sys `User` 表；帳號清單可人工對照，非執行期依賴 |
| 與 deco_sys 耦合 | **禁止執行期依賴** | 不可 import deco_sys 套件、不可呼叫其內網 API（第 1 期）；文件／經驗可參考 |
| 技術棧（建議） | Next.js App Router + Prisma + PostgreSQL + Server Actions | 與團隊既有技能對齊，但是**新 repo 從零建置** |
| 產品名／倉庫名 | **待定**（見 §S1.8 題 9） | 例：`deco-electronics-trading` |
| 規劃文件暫存 | 目前草稿在 deco_sys `docs/` | 新倉庫建立後應**搬遷／複製**為該專案正式規格源 |
| 外部 Agent API | **第 1 期不做** | 先內部銷售帳跑通 |
| 寫回 deco_sys 帳本 | **第 1 期不做** | 分專案後更不應隱式寫入現網 |

```text
【現網】deco_sys          【新專案】electronics-trading（名待定）
  獨立 repo / 獨立 DB        獨立 repo / 獨立 DB / 獨立 Auth
  財務·項目·薪金…            客貨·匹配·聯繫·日誌·組別
         └──── 無執行期依賴（第 1 期）────┘
```

**分專案後的明確不做（邊界）：**

- 不在 deco_sys 加 `plugin.trading`、不加 `/trading` 路由  
- 不共用 Session Cookie 網域（除非日後單獨做 SSO 專案，見題 10）  
- 不把交易表建進 deco_sys 同一個 schema（除非你改題 11 為「同叢集不同 DB」以外的方案）

### S1.3 角色模型（工作預設）

| 代碼 | 顯示名（zh） | 顯示名（en） | 綁定方式 | 基數 |
|------|--------------|--------------|----------|------|
| `SYS_ADMIN` | 系統管理員 | System Admin | `User.isAdmin = true` | 可多人 |
| `SALES_MANAGER` | 銷售經理／組長 | Sales Manager | `TradingMembership.role` | 每組 MVP ≤1 名有效主經理 |
| `SALES_REP` | 銷售員 | Sales Rep | `TradingMembership.role` | 每組 0..N |

**不變式 R-INV：**

1. `SYS_ADMIN` **不要求** `TradingMembership`；有會員列亦不限制其跨組管理權。  
2. `SALES_MANAGER`／`SALES_REP` **必須**有 `teamId`（非 null）。  
3. MVP：`TradingMembership.userId` **全局唯一**（一人一組一角色）。  
4. `isAdmin` 與 `SALES_*` 可並存；權限取**聯集**（Admin 能力永遠生效）。  
5. 「銷售經理」與「組長」**同一角色**，不拆權限。  

**能力總表（S1 範圍，細節能力在後續步驟展開）：**

| 能力域 | REP | 本組 MANAGER | 他組任何人 | ADMIN |
|--------|:---:|:------------:|:----------:|:-----:|
| 見交易選單 | ✓（有效會員） | ✓ | ✓（若自身有效） | ✓ |
| 管組／指派會員 | — | 僅輕量（組名申請級，見下） | — | ✓ |
| 暫停本組會員交易權 | — | ✓ | — | ✓ |
| 刪除 User 帳號 | — | — | — | ✓ |
| 看本組完整客／貨 | 自己的（貨源僅若被授權可見之本組貨） | 本組全部 | — | 全部 |
| 看他組完整客／貨 | — | — | — | ✓ |
| 看匹配遮罩摘要 | ✓ | ✓ | ✓ | ✓ |
| **新建貨源** | **—（S2-1.2）** | **✓** | — | ✓ |
| 新建客源 | ✓ | ✓ | — | ✓ |

**經理「輕量」組務（MVP）：** 可查看本組名單與狀態；可暫停／恢復組內 REP 的 `TradingMembership.isActive`；**不可**自行把他人改成 MANAGER、不可改他組、不可刪 User。建立組、指派經理、改角色：**僅 Admin**。

### S1.4 組別模型（工作預設）

**SalesTeam 建議欄位（凍結草案）：**

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | uuid | PK | |
| name | string | 必填，trim 後長度 1–80 | 顯示名 |
| code | string? | 唯一；大寫字母數字＿ | 可選短碼 |
| isActive | boolean | 預設 true | false 時組內會員視為交易停用 |
| createdAt / updatedAt | datetime | | |

**TradingMembership 建議欄位：**

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | uuid | PK | |
| userId | uuid | **unique**；FK User | 一人一列（MVP） |
| teamId | uuid | FK SalesTeam；MANAGER/REP 必填 | |
| role | enum | `SALES_MANAGER` \| `SALES_REP` | |
| isActive | boolean | 預設 true | 暫停交易權 |
| createdAt / updatedAt | datetime | | |

**組級不變式 T-INV：**

1. 同一 `teamId` 下，`role=SALES_MANAGER AND isActive` 的列數 **≤ 1**（以 DB 部分唯一索引或應用層事務保證；實作選型在開碼時定，規格要求「不得出現兩名有效主經理」）。  
2. `SalesTeam.isActive=false` ⇒ 該組所有會員交易 API 回「組已停用」（Admin 除外）。  
3. 會員 `isActive=false` ⇒ 不可新建／編輯客貨、不可發聯繫；**仍可登入交易專案**但寫入類操作拒絕並提示。  

### S1.5 跨組邊界硬規則（認證核心）

| ID | 規則 | 違反時 HTTP／Action 結果（建議） |
|----|------|----------------------------------|
| B1 | 他組不可讀本組客／貨**完整明細** | 404 或 403（建議 **404** 防枚舉） |
| B2 | 他組不可讀本組**完整日誌／附件／VIEW** | 同上 |
| B3 | 任何有效交易用戶可讀匹配**遮罩摘要** | 200 + 遮罩 DTO |
| B4 | ~~聯繫 ACCEPTED 解鎖~~ → **R5 廢止**；他人僅非 PII | 欄位級過濾 |
| B5 | ~~本組經理可讀本組全員~~ → **R2 廢止**；改 Owner／Admin | 200 |
| B6 | 經理可暫停本組會員；刪 User 僅 Admin | 403 if 越權 |
| B7 | 非交易用戶（無會員且非 Admin）不可使用業務頁（僅可登出／看未授權提示） | 導向登入或 403 |
| B8 | 匹配摘要**永不**含電話、Email、完整內部備註、VIEW 列表 | 契約測試 |

### S1.6 生命週期（誰何時做什麼）

```text
Admin 建立 SalesTeam
  -> Admin 指定 User 為該組 SALES_MANAGER
  -> Admin 將 Users 指派為該組 SALES_REP
  -> REP/MANAGER 使用交易功能
  -> MANAGER 可 pause 組內 REP
  -> Admin 可停用整組、改派經理、刪除帳號
```

**移交（第 1 期最小）：** 客／貨 `ownerUserId` 變更僅 Admin（或後續 S2 認證「經理可在本組內移交」）。S1 暫定：**僅 Admin 可改 owner**。

### S1.7 邊緣情況（必須有行為定義）

| 情境 | 預期行為 |
|------|----------|
| 用戶有會員但 team 被停用 | 交易寫入拒絕；Admin 仍可管 |
| 組內唯一經理被 pause | 組暫時無有效經理；REP 仍可用自身資料；Admin 需改派 |
| Admin 同時是某組 REP | Admin 全域權照常；個人 owner 資料歸其 userId |
| 嘗試把同一人加入第二組 | MVP 拒絕（unique userId） |
| 枚舉他組 lead id | 回 404，不回「存在但無權」明文（可選統一文案） |
| 交易專案維護視窗 | 獨立於 deco_sys 上下線；互不影響對方可用性 |

### S1.8 決策登記（工作預設 = 待你簽核）

| # | 議題 | 狀態 | 選擇 |
|---|------|------|------|
| 1 | 部署形態 | **已確認×2** | **B 獨立另一系統**（另倉另開發另部署；非 deco_sys 插件／子模組） |
| 2 | 一人多組 | 工作預設 | **A** 一人一組／B 可多組 |
| 3 | 經理停用組員 | 工作預設 | **A** 可暫停會員／B 僅申請 |
| 4 | 未指派組員工 | 工作預設 | **A** 不可進業務頁／B 可登錄不匹配 |
| 5 | Admin 扮組除錯 | 工作預設 | **B** 第 2 期／A 第 1 期 |
| 6 | 經理與組長 | 工作預設 | **A** 同一角色／B 拆角色 |
| 7 | 改 owner | 工作預設 | **A** 僅 Admin／B 經理可本組移交 |
| 8 | 越權回應 | 工作預設 | **A** 404 防枚舉／B 403 |
| 9 | 新倉庫／產品顯示名 | **待你定** | 例：`deco-electronics-trading`／自訂 |
| 10 | 與 deco_sys 帳號關係 | 工作預設 | **A** 完全獨立帳號／B 日後 SSO／C 第 1 期就要打通登入 |
| 11 | 資料庫佈署 | 工作預設 | **A** 獨立 Postgres 實例或獨立 DB／B 與 deco_sys 同實例不同 database（仍禁止共表） |
| 12 | 技術棧 | 工作預設 | **A** Next.js + Prisma + Postgres（推薦）／B 你指定其他棧 |

### S1.9 認證測試用例（標題級，S7 再補步驟）

| 用例 ID | 標題 | 期望 |
|---------|------|------|
| TC-S1-01 | 無會員非 Admin 打開業務首頁 | 拒絕 |
| TC-S1-02 | REP 讀自己客源完整明細 | 允許 |
| TC-S1-03 | REP 讀他組客源完整明細 | 404/拒絕 |
| TC-S1-04 | MANAGER 讀本組 REP 客源完整明細 | 允許 |
| TC-S1-05 | MANAGER 讀他組客源完整明細 | 拒絕 |
| TC-S1-06 | 任一有效用戶讀匹配遮罩 | 允許且無電話 |
| TC-S1-07 | MANAGER pause 本組 REP 後 REP 無法新建貨源 | 拒絕 |
| TC-S1-08 | MANAGER 嘗試刪 User | 拒絕 |
| TC-S1-09 | 同組第二名有效 MANAGER 指派 | 拒絕 |
| TC-S1-10 | Admin 跨組讀明細 | 允許 |

### S1.10 簽核紀錄

- **2026-12-04：** 你回覆「S1 原則上同意」→ 升為 **已認證 S1-1.0**（工作預設 2–8、10–12 一併採納；倉庫名題 9 可後補）。  
- 變更本認證內容須改版號並記入文末變更表。

### S1 認證產出

- 主報告 §1.3／§3／§8 標「已認證 S1-1.0 · 獨立專案」  
- Prisma `SalesTeam`／`TradingMembership` 欄位凍結（於**新專案** schema）  
- S2 進入正式討論（含貨源賣方合約 OCR→PDF 需求）  

---

## S2 — 客源／貨源主檔與撮合欄位（預記草案 · 待 S1 後正式認證）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S2-1.4**（修訂：AI 錄貨輸入＝文字／語音＋規格圖片一併分析） |
| 版本 | S2-1.4 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 來源 | …；S2-1.3＝錄貨五步；S2-1.4＝① 加圖像辨識與文字並送 |

### S2 產品方向（已對齊你方說明）

1. **品類聚焦：** 以 **GPU／AI 伺服器設備**為主，固定分類要素撮合。  
2. **同一套分類要素，但客／貨輸入寬嚴不同：** 分類維度相同（1–20）；**客源偏「可接受範圍／集合」**，**貨源偏「實際可供應值」**。  
3. **匹配結果支援可選篩選：** 系統先出候選清單，用戶可再套用篩選條件收窄（篩選為可選，非強制）。  
4. **圖像辨識：** 預填後由用戶確認；客源側 OCR 結果可一鍵變成「多選／區間」再微調。  

> 屬 **S2**（匹配細則正式認證在 **S4**）。消費級 PC 草案已作廢。

### S2.0 客寬／貨具體（核心輸入原則）

| 維度 | 客源（CustomerLead） | 貨源（SupplyOffer） |
|------|----------------------|---------------------|
| 設備品牌／型號／形態／內存／網卡 | **多選集合**或「不指定」＝採購範圍內多種皆可 | **單選為主**（實貨一筆一配置）；若一批含多配置可開多筆貨源或標記「可拆」 |
| 數量 | **範圍運算子**：≥N／≤N／N–M／精確 N／不指定 | **可供數量**：精確 N，或可供應區間 N–M（選用） |
| 商務條款／幣種 | **多選**「可接受」 | **多選**「可接受」或單筆實單條款 |
| 單價 | 目標區間或上限（選填） | 報價／底價（選填） |
| 匹配列表 | 看「有哪些貨落在我的範圍」 | 看「有哪些客的範圍蓋住我的貨」 |

**數量運算子（客源必備控件）：**

| 模式 | 存檔 | 例 |
|------|------|-----|
| `EQ` | `qty = N` | 正好 64 台 |
| `GTE` | `qtyMin = N` | 64 台以上 |
| `LTE` | `qtyMax = N` | 128 台以下 |
| `BETWEEN` | `qtyMin` + `qtyMax` | 64–128 台 |
| `ANY` | 皆空 | 數量不限 |

**設備寬鬆（客源）：** `brand[]`、`model[]`、`goods_form[]`、`memory[]`、`nic[]` 皆為**陣列**；空陣列或含 `UNSPECIFIED`＝該維不限。  
**匹配語意：** 貨源單值 ∈ 客源集合（或客為不限）⇒ 該維相容。

### S2.0b 匹配結果的「可選篩選」— MVP（**已同意**）

**原則：** 自動匹配先給「相容候選」；篩選只做**當次列表收窄**，不改主檔。MVP 篩選要**短、常用、好點**——不要把 20 個欄全摆上 Filter（手機會爆、也與「已寫在主檔的寬鬆條件」重複）。

#### 建議分層

| 層 | 何時出現 | 維度 | 理由 |
|----|----------|------|------|
| **A · 常駐（MVP 必做）** | 匹配列表頂欄一排／換行 chips | ①型號 ②品牌 ③貨品形態 ④數量（快捷：≥／≤／區間）⑤現貨／期貨 ⑥付款條款 ⑦幣種 | 同事分類裡最常拿來「再收一刀」的維度；型號優先於品牌 |
| **B · 更多（MVP 收合）** | 「更多篩選」展開 | ⑧內存 ⑨網卡 ⑩交割地區 ⑪主體地區 ⑫目標／報價單價區間 ⑬匹配分 ≥ | 有用但使用頻率較低；預設收合避免干擾 |
| **C · 不做（第 2 期+）** | — | 落貨地址／公司名搜尋、壓測驗收、特殊要求全文、代付路徑、儲存常用篩選視圖、分享篩選連結 | 敏感、長尾或工程量大 |

#### A 層控件建議（實作形狀）

| 篩選 | 控件 | 行為 |
|------|------|------|
| 型號／品牌／形態 | 多選 chip | 勾選後列表須命中**任一**（OR）；清空＝不限 |
| 數量 | 迷你運算子 + 數字 | 只過濾「對方摘要上的數量」是否落入你設的瀏覽條件 |
| 現貨／期貨 | 單選：全部／現貨／期貨 | |
| 付款條款 | 多選 | 與對方條款**有交集**才留 |
| 幣種 | 多選 | 命中其一 |

#### 與「主檔寬鬆條件」的關係（避免混亂）

| | 主檔（客／貨已存條件） | 列表可選篩選 |
|--|------------------------|--------------|
| 作用 | 決定**誰能進候選**（引擎） | 決定**你此刻想看哪些候選** |
| 持久 | 寫入 DB | 預設僅 session／URL query；不清空主檔 |
| 例 | 客已接受 H100+H200 | 你暫時只想看清單裡的 H200 |

#### UX 小規則（MVP）

1. 預設**無篩選**＝引擎完整候選（按分數排序）。  
2. 有作用中的篩選時顯示「已篩 N 項 · 清除」。  
3. 篩到 0 筆：提示放寬，不要空白死頁。  
4. 篩選**不**觸發重新全庫重算 MatchHit（只 filter 當頁已載入／已查詢結果集）。  

> **已鎖定（2026-12-04）：** 採納 A＋B；C 留給第 2 期。你已回覆「同意篩選建議」。

### S2.1 六大區塊 × 20 項（權威欄位表 · 請增刪）

**匹配權重註記：** `硬`＝不相容則不進清單；`主`＝高權重；`軟`＝加分／降分；`—`＝不參與匹配。

#### 一、設備

| # | key | 顯示名 | 客源控件 | 貨源控件 | 選項（同事稿） | 匹配 |
|---|-----|--------|----------|----------|----------------|:----:|
| 1 | `brand` | 品牌 | **多選**+其他 | 單選+其他 | NVIDIA / Dell / Supermicro / HPE / 其他 | 主：貨∈客集合 |
| 2 | `model` | 型號 | **多選**+其他 | 單選+其他 | H200 / B300 / H100 / GB200 / 其他 | 主：貨∈客集合 |
| 3 | `goods_form` | 貨品形態 | **多選** | 單選 | 整機 / GPU模組 / HGX基板 | 硬或主：貨∈客集合 |
| 4 | `memory` | 內存 | **多選**含不指定 | 單選+不指定 | 3TB / 4TB / 8TB / 不指定 / 其他 | 主；不指定＝通配 |
| 5 | `nic` | 網卡 | **多選**含不指定 | 單選+不指定 | CX7 200G / CX8 400G / 混合 / 不指定 / 其他 | 主；不指定＝通配 |

#### 二、數量

| # | key | 顯示名 | 客源控件 | 貨源控件 | 匹配 |
|---|-----|--------|----------|----------|:----:|
| 6 | `quantity` | 數量（台） | **運算子** EQ／GTE／LTE／BETWEEN／ANY + 數字（快捷：32/64/128/512） | 精確台數，或可選可供區間 | 軟：貨量與客範圍是否相交／滿足 |
#### 三、交易主體

| # | key | 顯示名 | 建議控件 | 選項／填法 | 匹配 | 可見性 |
|---|-----|--------|----------|------------|:----:|--------|
| 7 | `entity_region` | 主體地區 | 單選 | 國內 / 香港 / 海外 | 軟或硬（可配置） | 摘要可顯示 |
| 8 | `entity_company` | 主體公司全名 | 文字 | 自由填 | — | **完整明細／同意後**（匹配遮罩） |
| 9 | `contact_name` / `contact_phone` / `contact_email` | 聯繫人／聯繫方式 | 文字 | 可拆三欄 | — | **僅 Owner／Admin 完整；其他 USER 不可見（R5；無聯繫解鎖）** |

#### 四、交易地點

| # | key | 顯示名 | 建議控件 | 選項／填法 | 匹配 | 可見性 |
|---|-----|--------|----------|------------|:----:|--------|
| 10 | `location_region` | 地點（區域） | 單選 | 國內 / 香港 / 海外 | 軟或硬 | 摘要可顯示 |
| 11 | `location_city` | 城市或機場 | 文字 | 自由填 | 軟 | 摘要可顯示（或半遮罩） |
| 12 | `delivery_address` | 落貨地址 | 長文 | 如有 | — | **內部／同意後** |

#### 五、付款方式

| # | key | 顯示名 | 建議控件 | 選項／填法 | 匹配 | 可見性 |
|---|-----|--------|----------|------------|:----:|--------|
| 13 | `currency` | 幣種 | 單選 | USD / CNY / HKD / USDT | 硬或主 | 摘要可顯示 |
| 14 | `pay_path_note` | 付款主體與收款路徑（是否需第三方代付） | 長文／是否+說明 | 自由填 | 軟 | 內部為主；摘要僅「是否需代付」布林可選 |

#### 六、交易類型與商務條款

| # | key | 顯示名 | 建議控件 | 選項／填法 | 匹配 | 可見性 |
|---|-----|--------|----------|------------|:----:|--------|
| 15 | `spot_or_forward` | 現貨／期貨 | 單選+交期 | 現貨；期貨→交期（例：簽約後 60 天） | 主 | 摘要可顯示 |
| 15b | `lead_time_note` | 期貨交期說明 | 文字 | 隨 15 顯示 | 軟 | 摘要可顯示 |
| 16 | `payment_terms` | 商務條款 | 多選或單選 | TT 全額預付 / TT 部分預付 / 信用證 LC(DLC) / SBLC / 銀行本票 / 其他 | **硬（交集）** | 摘要可顯示交集 |
| 17 | `prepay_percent` | 預付比例（%） | 數字 0–100 | 部分預付時必填 | 軟 | 摘要可顯示 |
| 18 | `target_unit_price_usd` | 目標單價（USD／台） | 數字 | 選填 | 軟 | 摘要可顯示或區間 |
| 19 | `acceptance_needs` | 壓測／驗收／駐場 | 單選 | 需要 / 不需要 / 待定 | 軟 | 摘要可顯示 |
| 20 | `special_requirements` | 其他特殊要求 | 長文 | 稅務、報關、原廠保固、配件、包裝等 | — | 內部；可標 SHARED |

### S2.2 表單分區（UI）

六區順序同同事分類；**客源／貨源分兩套控件密度**（同一 key schema）：

1. 設備（客：多選採購範圍；貨：實配單選）  
2. 數量（客：≥／≤／區間；貨：台數）  
3–6. 主體／地點／付款／商務（條款類預設多選「可接受」）  
7. 上傳圖／OCR · 備註 · 附件  

客源表單文案示例：「可接受型號（可多選）」「數量條件：至少／至多／介於」。

### S2.3 圖像辨識（對齊本欄位）

- 優先抽取設備 1–5；客源側若圖含多型號，OCR 應回傳**陣列**填入多選。  
- 數量若圖寫「64+」「約 100–200」→ 映射為 GTE／BETWEEN，並標「請確認」。  
- 聯繫／地址預填須人工核對；O1–O6 仍適用。

### S2.4 匹配引擎預告（S4 將細化）

**相容（集合／範圍）：**

- 設備：`supply.value ∈ customer.set`（客含 UNSPECIFIED／空＝通配）  
- 數量：客 GTE／LTE／BETWEEN／EQ／ANY 與貨台數（或貨區間）做**區間相交**  
- 付款條款：兩邊多選 → **交集非空**（建議硬過濾，可改軟）  

**可選篩選：** 僅作用於結果列表，不改寫 MatchHit 主檔（或另存 filter preset）。  

**永不進匹配摘要：** 聯繫方式、公司全名（或遮罩）、落貨地址、VIEW。

### S2.5 相對舊稿的變更

| 舊 | 新 |
|----|-----|
| 客貨都當單值精確匹配 | **客寬鬆集合／區間，貨具體；結果可再篩選** |
| 消費級 PC 欄位 | 同事 GPU／伺服器 20 項分類 |
| 僅精確數量 | ≥／≤／BETWEEN／不限 |

### S2.6 決策狀態

| # | 議題 | 狀態 |
|---|------|------|
| 1 | 客設備多選／貨單選 | **已同意** |
| 2 | 數量 EQ／GTE／LTE／BETWEEN／ANY | **已同意** |
| 3 | MVP 篩選維度 | **已同意：A 常駐＋B 更多；C 後期** |
| 4 | 一筆貨源一配置 | **已同意** |
| 5 | 多型號摘要顯示「H100／H200／…」 | 工作預設，可改 |
| 6 | 付款條款多選、地區衝突、OCR 期程 | 仍待確認 |

篩選已鎖定。S1 已認證。合約兩條線：**S2.7 來源合約歸檔（OCR／多版；R5.5 客源多倉位 MVP 省略）**、**S2.8 貨源 ContractSlot 內 OpenRouter AI 出約（S2-1.1 → R6）**。

### S2.7 來源合約歸檔：OCR 存文 ＋ 產 PDF（**五題已鎖定**）

> **R5／R5.5 覆蓋（開碼必讀）：**  
> - 決策 **#2**（聯繫同意後對方可下載）已被 **R5** 廢止——**無聯繫解鎖**；來源約下載僅 **Owner／Admin**（他人不可因「同意」取得）。  
> - 決策 **#5**（客源 MVP 對稱多倉位／來源約）已被 **R5.5** 取代——**MVP 客源多倉位 UI 不做**（可留 schema 註記）。  
> OCR／多版歸檔技術仍**有用**，主要用於**貨源 ContractSlot**（R4）。

**用途：** 保存對方提供的原始合約（圖／PDF）文字，供對照與匯出；**不是** S2.8 系統合成之雙邊成交約的替代品，兩者並存。

#### （歷史）已鎖定決策（2026-12-04 你的回覆）

| # | 決策 | 現行 |
|---|------|------|
| 1 | 匯出 PDF **須附貨源／客源規格摘要表**（與正文一併產出） | 仍可參考（貨源倉位） |
| 2 | **`ContactRequest = ACCEPTED` 後，對方可以下載**該來源合約 PDF／正文 | **R5 廢止** |
| 3 | **一筆貨源／客源保留多版合約歷史**（`isCurrent`＋歷史版） | 貨源→升級為 R4 多倉位×多版 |
| 4 | 上傳支援 **圖片或 PDF** | 仍成立 |
| 5 | **客源 MVP 對稱**：買方來源合約歸檔與貨源賣方來源合約同等能力 | **R5.5：MVP 省略** |

#### 模型（對稱 · **R4 升級為多倉位**）

| 實體 | 說明 |
|------|------|
| `SupplyOffer`／`CustomerLead` 1—N **`ContractSlot`** | 多個獨立合約／文件倉位 |
| 每 `ContractSlot` 1—N **`ContractSlotVersion`** | 該倉位版本鏈（`isCurrent`） |
| 欄位 | `title`/`kind`；版本含 `sourceFiles`、`ocrRawText`、`contractBodyText`、`ocrMeta` |
| 匯出 PDF | 現行版 `contractBodyText` ＋ **規格摘要表**（可選） |
| 獨立性 | **倉位之間互不覆蓋**；改一倉位不影響其他 |

#### 下載權限（**R5 現行**；下表舊「聯繫同意」列已廢止）

| 角色 | 現行權限 |
|------|----------|
| Owner／Admin | 可管理／下載己方貨源各倉位來源約 |
| 其他 USER | **不可**下載他人來源約正文／PDF（僅非 PII 主檔） |
| （歷史）聯繫同意對方 | **不起用** — 見 R5 |

#### 流程（客／貨相同）

```text
詳情 →「合約與文件」→ 新增／選擇倉位
  → 上傳（圖或 PDF）→ OCR → 可編正文 → 存為該倉位一版
  →「匯出 PDF」＝該倉位現行正文（＋可選規格摘要）
  → 同倉位再上傳＝新版本；其他倉位不變
```

### S2.8 貨源倉位內：OpenRouter AI 生成完整成交合約（**S2-1.1 → R5／R6 修訂**）

> **開碼權威：** 出約工作台＝**貨源 → ContractSlot**（R6）。**`DealIntent`／「確認意向」已取消（R5）**。標題殘留「雙方有意向」僅歷史命名。

**業務終態（R6）：** 進入**某一貨源的某一 ContractSlot**，以本倉位條款／附件為準，使用者填寫最終買賣雙方資料；AI 協助生成完整草稿；審核後產 PDF 並凍結本倉位 canonical。回簽核對同倉位完成。

#### 何時可出約（R6）

**不依賴**聯繫／意向。有權者（**Owner／Admin**）在**該貨源倉位**內出約。禁止跨貨源／跨倉位默認混用條款。無全域「出約台」默認混稿。

#### 輸入給 AI 的材料（Prompt 組裝 · 作用域＝本 ContractSlot）

| 輸入 | 來源 | 必填？ |
|------|------|--------|
| 本倉位來源合約正文 | 本 `ContractSlot` 現行版 `contractBodyText`（OCR／手改；S2.7 技術） | **優先**；無則**允許降級**（僅結構化＋範本殼），UI 警告「無來源約底稿」 |
| 貨源結構化欄位 | SupplyOffer（設備實配等） | 是 |
| 客源結構化欄位（可選引用） | CustomerLead（需求範圍等）；使用者亦可手填買方 | 可選 |
| 買賣雙方最終資料＋附加細則 | 使用者在本倉位工作台輸入（**純文字**可留空欄） | 雙方資料建議填；細則可空 |
| 固定範本殼 A | 系統內建章節骨架（甲乙方、必備條款標題） | 是（約束 AI 輸出結構） |

**AI 任務：** 在保留／改寫**本倉位**合約合理條款的前提下，代入本筆買賣雙方與交易條件，併入附加細則，輸出**完整可編輯合約正文**（非僅填空）。**不得**自動拉取其他貨源／其他倉位條款。

#### 流程（R6 現行）

```text
貨源詳情 → 選擇／新增 ContractSlot
  → 使用者填寫最終買方／賣方資料與交易條件（可填附加細則）
  →「AI 生成成交合約」（伺服器呼叫 OpenRouter；金鑰僅環境變數）
  → 回傳全文 → 寫入本倉位 DealContract 草稿（generatedBy=AI；挂 slotId）
  → Owner／Admin 審核修改（可再按「AI 依補充說明重產」）
  → 確認版本 → 產 PDF（凍結 canonicalBodyText + slotId + contentRevisionId）
  → 時間軸：DEAL_CONTRACT / AI_CONTRACT_GENERATED（挂本 slot）
  → （簽署交回後）上傳回簽件 → SignedContractSubmission（挂 slotId＋contentRevisionId）
  → **R4 AI 核對** → 人工確認報告
```

#### OpenRouter 技術約束

| 項 | 規定 |
|----|------|
| 金鑰 | `OPENROUTER_API_KEY` 僅伺服器；前端永不暴露（與匹配／OCR 等共用供應商） |
| 模型 | 經 OpenRouter；本功能用 `AI_MODEL_CONTRACT`（可與其他功能不同模型）；Admin 可覆寫 |
| 失敗 | 可改手動貼上／純範本填空；不阻斷倉位作業 |
| 稽核 | 記錄 model、prompt 雜湊／長度、耗時；**不**把完整 prompt 含 PII 無控輸出到客戶端日誌 |
| 法律 | UI 明示「AI 草稿須人工審核，不構成自動簽約」 |

#### 與先前鎖定的關係

| 原鎖定 | 現行理解（R5／R6） |
|--------|-------------------|
| 範本 A 固定一式 | **仍要**：作為輸出結構／必備章節約束；AI 在殼內生成與改寫全文 |
| 可留空手填 | 仍可；AI 對空白欄保留佔位或「待雙方確認」 |
| PDF 不附兩邊摘要附錄 | 仍成立；PDF＝AI／人工確定後的**單一完整正文** |
| 草稿編輯人 | **Owner＋Admin**（廢止「本組經理／組長」） |
| 意向門檻／DealIntent | **R5 取消** |

#### 規則（增補／1.1 → R6）

| ID | 內容 |
|----|------|
| D1–D6 | 歷史意向門檻**廢止**；留空／無附錄／無電簽等其餘仍可參考；草稿編輯人＝**Owner＋Admin** |
| D7 | 範本 A＝結構約束；**正文主力由 OpenRouter AI 生成／改寫**；**MVP 必做**；作用域＝本 `ContractSlot` |
| D8 | 優先使用**本倉位**來源合約為改寫底稿；禁止默認混用其他倉位／貨源 |
| D9 | AI 輸出須經 Owner／Admin 確認才算正式版；可多版重產 |
| D10 | **無來源約**時允許降級生成（結構化＋範本殼）並警告；不禁止 AI |
| D11 | 附加細則 MVP＝**單一純文字框**；後期若需要再升級條列多段 |
| D12 | 統一 OpenRouter；出約模型＝`AI_MODEL_CONTRACT`（可與匹配等不同）；Admin 可配；具體 id 上線前再定 |

### S2.9 貨源錄入增補（**S2-1.4 · 已納入規格**）

> 與「匹配」強相關的前置：**誰能建貨、貨怎麼錄進規範欄位、缺什麼要提醒**——否則匹配引擎吃進的資料品質不穩。

#### S2.9.1 誰可以新增貨源（**R2 修訂**）

| 角色 | 新增 `SupplyOffer` | 新增 `CustomerLead` |
|------|:------------------:|:-------------------:|
| `USER` | **是** | **是** |
| `SYS_ADMIN` | **是**（支援） | **是** |

- **廢止**「僅組長可建貨」。貨源／客源 `owner`＝實際建立的使用者。  
- 系統設定（字典、帳號、AI 模型）仍僅 Admin。

#### S2.9.2 AI 錄貨操作流程（**已鎖定 · S2-1.4**）

**產品目標：** 使用者不必逐欄手填；用**語音轉文字**、**整段文字**，並可**附上規格圖片**，一併交給 AI；AI **對照貨源表單每一欄位與必填規則**綜合分析文字＋圖像，產出**符合貨源輸入格式的規格資料清單**供核對；系統持續提醒補齊必填，**全部滿足條件後**才由使用者確認並寫入系統。

**鎖定操作流程：**

```text
① 輸入（文字／語音 ＋ 可選規格圖片）
   新增貨源頁 →「AI 協助錄入」區
   ├─ 大輸入框：語音轉文字，或貼上／鍵入整段文字
   └─ 附加規格圖：上傳／貼上 1～N 張（截圖、規格表、實物標籤等）
      （可「僅文字」「僅圖片」或「文字＋圖片」；至少一種有內容才可分析）
② 分析（按「讓 AI 整理」）
   後端帶上：欄位定義 + 必填清單 + 字典 ENUM
            + 使用者原文 + 圖片（多模態或 OCR 文字）
   → OpenRouter（AI_MODEL_SUPPLY_INTAKE；建議支援 vision 的模型 id）
   → 依「每個欄位」從文字＋圖像抽取／對應；皆未見則標「未提供」
   → 回傳時標註來源：text / image / both（方便核對）
③ 規格資料清單（核對頁）
   顯示對齊貨源格式的結構化清單（欄位名 ↔ 建議值 ↔ 來源）
   使用者可逐欄改、選字典項、清掉誤判；圖片可保留作附件預覽
④ 缺項提醒（與 S2.9.3 同一套規則 · R2b）
   清單頂部：「尚缺（儲存硬擋）：…」／「尚缺（完整度）：…」
   **僅硬擋未齊** →「確認入庫」禁用；完整度缺項**不擋存**，存後標「資料不完整」
⑤ 確認入庫
   Save Gate 通過且使用者按確認 → POST 建立 SupplyOffer（可帶 isIncomplete）
   （AI 永不自動落庫；確認時可一併把規格圖存為貨源附件）
```

**開發建議（實作要點）：**

| 項 | 建議 |
|----|------|
| 輸入組合 | MVP 支援 **文字＋多圖**；語音只負責把字寫進文字框 |
| 圖像路徑 | **優先**：OpenRouter **vision／多模態**一次吃文字+圖；**降級**：圖先 OCR（可重用 S2.7）再與文字併入同一結構化 Prompt |
| 欄位對應 | 逐欄輸出：`{ field, value, source: text\|image\|both\|empty, note }`；禁止臆造數量／價格 |
| 衝突處理 | 文字與圖不一致 → 該欄 `needsReview=true`，UI 標黃並顯示兩邊摘要，**不自動選邊** |
| 必填聯動 | AI 回傳後立即跑同一套校驗；`missingRequired[]` 驅動提醒 |
| 迴圈補齊 | 清單上手改，或改文字／加圖後「再分析」合併草稿 |
| 確認門檻 | 前端禁用＋後端再校驗；缺必填 → **400 + 缺項清單** |
| 模型／開關 | `AI_MODEL_SUPPLY_INTAKE`（選支援圖文的模型）、`AI_SUPPLY_INTAKE_ENABLED`；無 key → 僅手填 |
| 體積限制 | 單圖大小／張數上限（建議 ≤5 張、單張壓縮）；超限友善錯誤 |
| 稽核 | 記 model、是否含圖、耗時、是否確認入庫；不把圖永久堆在暫存 |

#### S2.9.3 貨源必填、可缺存檔與「資料不完整」標示（**R2b-1.0 · 已鎖定**）

> **權威細表：** 主報告 **§5.2b**。本節為摘要；衝突以 §5.2b 為準。

**產品決策（已定）：**

1. **允許**在部分資料缺失時仍**儲存**貨源。  
2. **Save Gate（硬擋）已定：** `goodsForm` ＋（`brand` **或** `model`）＋（`quantityAvailable`>0 **或** 至少一條套餐 `moq`>0）。  
3. 未達完整度 → 全站標「資料不完整」。無 BOM／規格圖 **不擋存**。  
4. 同一盤口多組交期／付款／單價 → **`SupplyPricePackage` 多行套餐**，勿只塞一個字串價。  
5. 價格一律正規化為實際金額＋強制幣種；「w／萬／+1 加點」在入庫前換算。

| 層 | 行為 | 欄位 |
|----|------|------|
| **Save Gate** | 缺則不可存 | 見上 G1–G3 |
| **Completeness** | 可存但徽章 | 型號／內存、產地與交割（可拆）、現貨可售或套餐幣種＋價＋付款／交期、`spotOrForward`；詳見 §5.2b |
| **提示 only** | 建議補 | CPU／存儲明細、開證行、罰則、居間、流程備註等 |

**資料模型：** `SupplyOffer`＋`SupplyPricePackage`＋`isIncomplete`／`missingFields[]`（§5.2b Prisma）。  
**匹配：** 不完整貨源仍可進候選（MVP）；徽章必顯。是否降權 → §12 待定。

**與 AI 錄貨：** ③④ 顯示缺項；⑤ 僅校驗 Save Gate；多套餐自動拆行。

#### S2 簽核／修訂紀錄

- **2026-12-04：** 「同意 S2」→ **已認證 S2-1.0**。  
- **2026-12-04：** 要求 OpenRouter AI 介入出約 → **已認證修訂 S2-1.1**（D7–D12）。  
- **2026-12-04：** 團隊新增：REP 不可建貨、AI 錄貨、必填／缺項 → **已認證修訂 S2-1.2**（S2.9）。  
- **2026-12-04：** 鎖定 AI 錄貨流程（語音／貼文→欄位分析→清單核對→補齊必填→確認入庫）→ **S2-1.3**。  
- **2026-12-04：** ① 加入圖像辨識：文字／語音＋規格圖一併給 AI → **S2-1.4**。  
- **2026-12-04：** 依四則真實盤口樣例鎖定貨源輸入模版與 Save Gate → **R2b-1.0／主報告 §5.2b**。

---

## S3 — 更新日誌、附件、瀏覽足跡 VIEW

> **R2／R5 覆蓋：** 「本組經理」→ **Owner／Admin**；`CONTACT_REQUEST`／`DEAL_INTENT`／聯繫同意解鎖＝**不起用**。時間軸／VIEW／NOTE／倉位合約事件技術仍適用。

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S3-1.0 → R2／R5 覆蓋可見性** |
| 版本 | S3-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1、S2 |
| 來源 | 你回覆「同意 S3」 |

### S3.0 目標

每筆客源／貨源具備地產式**完整時間軸**：欄位變更、跟進、附件、來源合約／成交合約事件、**誰曾瀏覽**；依權限過濾。倉位出約相關事件挂在貨源／slot 上下文。

### S3.1 事件類型（MVP）

| eventType | 何時 | 可見性預設 |
|-----------|------|------------|
| `CREATED` | 新建客／貨 | INTERNAL |
| `FIELD_CHANGE` | 規格／商務欄變更（含多選／數量運算子） | INTERNAL |
| `STATUS_CHANGE` | 啟停／關閉等 | INTERNAL；可標 SHARED |
| `NOTE` | 人工跟進 | INTERNAL；可 SHARED |
| `ATTACHMENT` | 一般附件 | 同附件可見性 |
| `VIEW` | 詳情成功打開 | **固定 INTERNAL** |
| `SOURCE_CONTRACT` | 來源合約上傳／OCR／新版／匯出 PDF | INTERNAL；**僅 Owner／Admin**（~~聯繫同意對方下載~~ **R5 廢止**） |
| `DEAL_INTENT` | （歷史）確認意向 | **不起用（R5）** |
| `DEAL_CONTRACT` | 生成／更新成交合約草稿或 PDF（含 **AI／OpenRouter**；挂 slot） | Owner＋Admin |
| `CONTACT_REQUEST` | （歷史）聯繫請求 | **不起用（R5）** |
| `CONTRACT_VERIFY` | 回簽核對報告 | Owner＋Admin |
| `SYSTEM` | 系統自動 | INTERNAL |

### S3.2 寫入硬規則

1. 主檔變更與 timeline **同事務**；禁止只改主檔不寫日誌。  
2. 禁止物理刪除；僅 Admin 可 `voided`。  
3. **VIEW 不刷新**列表「最後跟進日」；NOTE／FIELD_CHANGE／合約事件才刷新 `lastTimelineAt`。  
4. VIEW **30 分鐘去重**窗口內累計次數；Owner 自瀏覽**仍記**（沿用既定建議）。  
5. 附件下載每次重驗權限（含來源合約 PDF、成交 PDF）。

### S3.3 可見性（**R5 現行**；舊「本組經理／聯繫同意」已廢止）

| 讀者 | 時間軸 |
|------|--------|
| Owner／Admin | 完整（含 VIEW、INTERNAL 備註、來源合約／倉位管理） |
| 其他 USER | **不可**開他人完整時間軸；匹配僅非 PII 摘要 |
| ~~聯繫已同意之對方~~ | **不起用（R5）** — 無 PII／來源約解鎖 |
| ~~意向後雙方／組長編草稿~~ | **不起用**；出約草稿＝Owner＋Admin（R6 slot） |

### S3.4 UI

- 詳情 Tab：**概要**｜**更新日誌**（可篩：狀況／備註／變更／文件／合約／瀏覽／報告）  
- 醒目入口：**新增狀況／備註**、**匯出歷史日誌 PDF**  
- 盤源另有：**產生客戶產品報告**（欄位勾選）  
- 匹配頁：**匯出匹配列表 PDF**  
- 列表顯示最後跟進（不含純 VIEW）；不完整貨徽章照常  

### S3.5 已鎖定決策（同意 S3）

| # | 鎖定 |
|---|------|
| 1 | VIEW 去重 **30 分鐘**；Owner 自瀏覽也記 |
| 2 | **R2：** 無經理代寫；Owner／Admin 寫 NOTE／STATUS |
| 3 | NOTE 預設 INTERNAL；手動可標 SHARED |
| 4 | 來源合約／倉位出約事件寫入相關主檔時間軸摘要（挂 `supplyId`／`slotId`；~~聯繫／意向雙寫~~ **不起用**） |

### S3.6 R3 擴充（狀況日誌 PDF／產品報告／匹配列表）

見文首 **修訂 R3**；事件類型增補建議：`STATUS_CHANGE`、`CLIENT_PRODUCT_REPORT`、`MATCH_LIST_EXPORT`、`TIMELINE_PDF_EXPORT`。

#### S3 簽核紀錄

- **2026-12-04：** 「同意 S3」→ **已認證 S3-1.0**。  
- **2026-12-04：** **R3** 擴充歷史 PDF、客戶產品報告、匹配列表 PDF。

---

## S4 — 匹配引擎（規格＋交易條件）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S4-1.0** |
| 版本 | S4-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1、S2-1.1、S3-1.0 |
| 來源 | 「同意 S4，但需留給開發者升級空間（如 AI 判斷匹配可能性）」 |
| 修訂 | 0.2 偏召回＋手動篩；1.0 鎖定並預留 **AI 匹配插件點** |

### S4.0 目標

產出可實作的匹配引擎規格：客寬鬆／貨具體的**相容語意**、**偏召回**的計分、極少硬過濾、MatchHit 持久化、與 S2.0b **手動可選篩選**分工；出約前另做較嚴校驗（**無意向門檻**，R5）。

### S4.1 設計原則

| # | 原則 |
|---|------|
| 1 | **可解釋：** 每筆 `MatchHit` 帶 `scoreBreakdown` |
| 2 | **對齊主檔：** 貨單值 ∈ 客多選集合（客可同時對多個範疇感興趣）；空／不指定＝通配 |
| 3 | **引擎偏召回：** 設備範疇（品牌／型號／形態／內存／網卡）**不做硬殺**；不相容只降分，仍可出現在候選 |
| 4 | **收窄交給用戶：** 真正「只要某幾類貨」用 S2.0b **手動篩選**（多選 chip），非引擎偷偷硬過濾 |
| 5 | **硬過濾極少：** MVP 引擎硬條件僅 **雙方 ACTIVE**（其餘可在列表篩選或出約校驗） |
| 6 | **列表篩選不重算 MatchHit**；**出約前**再跑較嚴校驗（付款等） |

### S4.2 兩層分工

| 層 | 誰決定 | 作用 |
|----|--------|------|
| **A. 引擎候選** | 系統自動 | 盡量多出合理候選；範疇／條款用分數排序；客主檔多選＝多範疇興趣已表達 |
| **B. 手動篩選** | 用戶當次勾選 | 型號／品牌／形態／數量／付款等（S2.0b A＋B）收窄**當次列表**；清空＝回到完整候選 |
| **C. 出約校驗** | 系統在倉位 AI 出約時（R6） | 較嚴：付款／幣種無交集等可**阻擋出約**並提示；但不回溯刪歷史 MatchHit |

> 場景：客戶對整機＋GPU 模組都感興趣 → 客源主檔多選兩種形態；匹配清單預設兩類貨都可能出現。銷售若此刻只想看「整機」，在篩選列手動勾「整機」即可。

### S4.3 相容語意與級別（0.2）

| 維度 | 規則 | 引擎級別 | 手動篩選 |
|------|------|----------|----------|
| 品牌／型號／形態／內存／網卡 | 貨 ∈ 客集合；通配給滿分該維；不命中＝**0 分該維**仍可進清單 | **軟** | A／B 層可多選收窄 |
| 數量 | 運算子／區間；不相交大降分 | **軟** | A 層可設 |
| 付款條款／幣種 | 有交集加分；無交集＝0 分該維，**仍可進候選** | **軟（發現）** | A 層可篩；**出約時可硬擋** |
| 地區／價格／交期 | 重疊加分／衝突降分 | **軟** | B 層部分可篩 |
| 狀態 ACTIVE | 非 ACTIVE 不參與 | **硬（唯一）** | — |
| 同組 | 可選加成 | 軟 | — |

**正規化：** 型號去空白、統一大小寫；ENUM 僅字典值；數量／價格數字＋幣種碼。

### S4.4 計分（MVP 權重）

| 維度 | 權重 | 說明 |
|------|------|------|
| 型號命中 | 30 | ∈ 客集合；不命中 0 |
| 品牌命中 | 15 | 同上 |
| 形態命中 | 15 | 同上（多範疇興趣靠客多選＋手動篩，不硬殺） |
| 內存／網卡 | 10 | 各 5；通配滿分 |
| 數量相容 | 10 | 滿足＞擦邊＞不相交 |
| 付款／幣種 | 10 | 有交集滿分；無則 0（發現階段不踢出） |
| 價格／交期／地區 | 5 | 軟 |
| 同組加成 | 3 | 可選 |
| 新鮮度 | 2 | `lastTimelineAt` |

**門檻：** `score >= 25` 才持久化（偏召回；Admin 可調）。僅 ACTIVE 硬失敗＝不寫入。

### S4.5 MatchHit 模型行為

| 項 | 規定 |
|----|------|
| 鍵 | `(supplyOfferId, customerLeadId)` 唯一 |
| stale／失效 | 關鍵欄變更重算；非 ACTIVE → 軟失效 |
| 方向 | MVP **客↔貨雙向**同一引擎 |
| 遮罩 | 標題、型號／形態摘要、數量摘要、分數、銷售顯示名、組名；**無**完整公司名／電話／地址／合約正文 |
| UI 提示 | 低分／範疇未命中可顯示「部分相符」；引導使用手動篩選 |

### S4.6 重算時機

```text
客／貨 CREATE 或 UPDATE（匹配關鍵欄）
  → matchEngine.recomputeFor(subject)
  → 寫／更新／失效 MatchHit

Admin「重建匹配」→ 全量或按組掃描 ACTIVE
```

### S4.7 與篩選、出約的銜接（**R5：無聯繫／意向**）

| 環節 | 行為 |
|------|------|
| S2.0b 手動篩選 | **主收窄手段**；多選範疇；不改 MatchHit |
| ~~發起聯繫／確認意向~~ | **不起用（R5）** |
| 倉位 AI 出約 | 有權者進 slot 即可；**較嚴校驗**：付款／幣種無交集等 → 阻擋並提示 |
| 出約材料 | 見 S2.8（作用域＝ContractSlot） |

### S4.8 已鎖定決策（同意 S4＋升級空間）

| # | 鎖定 |
|---|------|
| 1 | 引擎硬過濾**僅 ACTIVE**；品牌／型號／形態等＝**軟計分** |
| 2 | 收窄範疇＝用戶**手動篩選**（S2.0b）；客主檔多選表達多範疇興趣 |
| 3 | 付款／幣種：發現階段**軟**；**出約階段可硬擋** |
| 4 | 最低分 **25**；Admin 可調 |
| 5 | MVP **客↔貨雙向**；列表遮罩完整公司名 |
| 6 | 出約前強制較嚴校驗（與發現層分離；**無**意向門檻） |
| 7 | **預留升級空間：** 規則引擎為 MVP 默認；架構須可插拔後續 **AI 匹配可能性** 評分（見 S4.10） |

### S4.9 建議測試標題（節選）

| ID | 斷言 |
|----|------|
| TC-S4-01 | 客多選含貨型號 → 高分命中 |
| TC-S4-02 | 客型號不含貨 → **仍可有** MatchHit，但型號維 0 分、總分較低 |
| TC-S4-03 | 付款無交集 → 發現階段仍可命中；出約校驗可擋 |
| TC-S4-04 | 手動篩「整機」後列表不含 GPU 模組貨（不刪 DB 命中） |
| TC-S4-05 | 客多選整機＋模組 → 兩類貨均可出現在未篩選清單 |
| TC-S4-06 | 非 ACTIVE → 不命中／失效 |
| TC-S4-07 | 篩選只減少列表列數，不刪 MatchHit |
| TC-S4-08 | 出約前付款衝突 → 阻擋 AI 出約 |
| TC-S4-09 | 匹配列無對方電話／完整公司名 |
| TC-S4-10 | 清空篩選 → 回到完整候選排序 |
| TC-S4-11 | MatchHit 可存 `scorerVersion`／可選 `aiAssist` 欄位而不破壞規則分 |

### S4.10 升級空間：AI 匹配可能性（**非 MVP 必做；架構預留**）

**動機：** 規則分無法覆蓋自由文字備註、來源合約措辭、跨型號替代意願等；日後可用 AI（建議仍走 **OpenRouter**，與 S2.8 共用金鑰治理）判斷「這筆貨與這位客成交／跟進可能性」。

| 預留項 | 規定 |
|--------|------|
| 介面 | `MatchScorer` 插件：`score(pair) → { ruleScore, aiScore?, combinedScore, rationale? }`；MVP 只實作 `RuleScorer` |
| MatchHit 欄位 | 已有 `score`＋`scoreBreakdown`；預留 `aiScore`／`aiRationale`／`scorerVersion`（可 null） |
| 觸發 | 第 2 期可選：對 Top-N 候選或用戶點「AI 評估」非同步呼叫；**不得**阻塞主檔儲存 |
| 合成策略 | 預設規則分為主；AI 為加權加成或獨立排序鍵（Admin 可配）；AI 失敗則退回純規則 |
| 隱私 | Prompt 僅結構化＋必要摘要；金鑰伺服器端；稽核同 S2.8 |
| 產品文案 | UI 標「AI 參考，非保證」；不自動改寫權限／PII |

#### S4 簽核紀錄

- **2026-12-04：** 「同意 S4，但需留給開發者升級空間（如 AI 判斷匹配可能性）」→ **已認證 S4-1.0**（含 S4.10）。

---

## S5 — 聯繫請求、意向與成交合約（**⛔ 整章歷史 · R5／R6 不起用**）

> ## ⛔ 整章 S5 為歷史規格 — 開碼勿實作
>
> **勿實作** `ContactRequest`、`DealIntent`、聯繫解鎖 PII、意向後才可出約、經理代回。  
> **現行出約／核對／可見性：** 文首 **R5**、**R6**（倉位工作台）＋主報告 §3／§相關章。  
> 下文 S5.1–S5.6（含狀態機與「已鎖定決策」）**僅留檔**；與 R5／R6 衝突者以 R 為準。

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **歷史 S5-1.0**（**R5／R6 覆蓋 · 不起用**） |
| 版本 | S5-1.0（歷史）／**現行見 R5＋R6** |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | —（實作改依 R5／R6） |
| 來源 | 原鎖定聯繫流程；**R5 取消聯繫／意向**；出約改倉位工作台（R6） |

### S5.0 現行目標（R5／R6 · 取代本章）

- **不起用**聯繫請求、意向確認、同意後解鎖 PII。  
- **出約**改走 **R5.3＋R6.2**：在**貨源 ContractSlot** 內填買賣雙方資料＋AI；回簽核對挂 `slotId`＋`contentRevisionId`。  
- 以下 S5.1–S5.6 為歷史正文，**開碼勿實作**。

### S5.1 （歷史）聯繫狀態機

```text
PENDING ──同意──► ACCEPTED
   │                  │
   ├──拒絕──► REJECTED │
   ├──取消──► CANCELLED│
   └──逾時──► EXPIRED  └──（第 2 期）撤回──► REVOKED
```

| 規則 | 內容 |
|------|------|
| 誰可發起 | 匹配清單上對「對方主檔」有權看摘要的銷售員（通常貨找客或客找貨） |
| 誰可回覆 | 對方主檔 Owner；本組經理可代回（**已鎖定：可**） |
| 重複 | 同 `(supply, customer)` 僅一筆非終態 PENDING；ACCEPTED 後可再開意向 |
| 逾時 | MVP：`expiresAt` 可配（**預設 40 天**）→ EXPIRED |
| 時間軸 | 寫 `CONTACT_REQUEST`（雙邊摘要，見 S3） |

### S5.2 （歷史）ACCEPTED 後解鎖

| 解鎖 | 內容 |
|------|------|
| 互見 | 對方**負責人**顯示名、聯絡電話／Email（主檔／UserProfile 之負責人聯絡欄） |
| 主檔 | 商業必要欄（公司名等級可配）；**可下載**對方來源合約 PDF（S2.7） |
| 日誌 | 僅 SHARED／聯繫相關；**不含 VIEW、不含 INTERNAL NOTE** |
| 不自動給 | 私帳、證件、他組無關資料 |

### S5.3 （歷史）確認意向（DealIntent）

| 項 | 規定 |
|----|------|
| 前提 | `ContactRequest = ACCEPTED` |
| 動作 | 任一方（或經理代）按「確認意向」→ 建立／更新 `DealIntent`（狀態 CONFIRMED） |
| 效果 | 解鎖 S2.8「AI 生成成交合約」；寫 `DEAL_INTENT` 時間軸 |
| 取消 | 可標 CANCELLED（草稿作廢）；不自動 REVOKED 聯繫 |

### S5.4 （歷史）觸發 AI 出約（銜接 S2.8／S4）

```text
DealIntent CONFIRMED
  → 發起人填附加細則（可空）
  → 出約前較嚴校驗（付款／幣種等；失敗則擋）
  → OpenRouter AI 生成完整約 → 發起人審核 → PDF
  → DEAL_CONTRACT／AI_CONTRACT_GENERATED
```

| 項 | 規定 |
|----|------|
| 誰可觸發 AI／改草稿 | **發起人＋相關本組經理＋Admin**（S7）；對方可下載已確認 PDF |
| 草稿多版 | 可重產；正式版需發起人確認 |
| 無電簽 | MVP 不做線上簽 |

### S5.5 （歷史）通知（MVP）

- ~~站內通知：新聯繫、同意／拒絕、意向確認~~ → **不起用**  
- 可保留：倉位合約草稿就緒（Owner／Admin）  
- Email／WhatsApp：第 2 期  

### S5.6 （歷史）已鎖定決策（你的回覆 · **R5 全部覆蓋**）

| # | 鎖定（歷史） | 現行 |
|---|--------------|------|
| 1 | 經理**可**代組員回覆聯繫／確認意向（本組） | **不起用**（無組／無聯繫） |
| 2 | PENDING 預設 **40 天**逾時 | **不起用** |
| 3 | 同意後解鎖**負責人聯絡**＋來源合約下載 | **R5 廢止** |
| 4 | **確認意向**後才可 AI 出約 | **R5／R6：無意向門檻；出約在 slot** |
| 5 | AI 草稿可編者：發起人＋相關本組經理＋Admin | **Owner＋Admin** |
| 6 | MVP 無電簽、無撤回同意（REVOKED 第 2 期） | 無電簽仍可；撤回同意無關（無聯繫） |

#### S5 簽核紀錄

- **2026-12-04：** 題 1–6 如上確認 → **已認證 S5-1.0**。

---

## S6 — 畫面 IA、路由、新專案殼（含建倉）

> **R2／R5／R6 路由覆蓋：** `/contacts`、`/team` **取消**。出約入口＝`/supplies/[id]/slots/[slotId]`（或等價）。若保留 `/deals`，**僅**作深鏈／索引到倉位工作台，**不得**當跨貨源預設出約台。  
> UI 鎖定 zh-CN 可保留；**對外客戶文件以繁中為準**（見 client-brief）。

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S6-1.0 → R6 路由覆蓋** |
| 版本 | S6-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1–S4；S5 歷史不起用 |
| 來源 | 你回覆「同意 S6」 |
| 修訂 | 0.2→1.0：路徑非重點；OpenRouter＋分功能模型；zh-CN；**R6：出約在 slot**；AI env 廣預留 |

### S6.0 目標

鎖定獨立新專案的**資訊架構、模組／畫面、導航、關鍵流程**，以及開工 **T0 建倉**與 **AI 相關環境變數預留**；明確**不**掛入 deco_sys。  
本報告認證完畢後，實作將在**其他倉庫／環境另行開發**——規格以本工作坊＋主報告為準（**路由以 R6 為準**），路徑字面可依新專案慣例調整。

### S6.1 專案邊界（重申 S1）

| 項 | 鎖定 |
|----|------|
| 倉庫 | **新建獨立 repo**（正式名**後補**；報告完成後另行開發） |
| 執行期 | 無 deco_sys Session／表／插件依賴 |
| 文件 | 規劃暫存於 deco_sys `docs/`；開碼遷入新倉 |
| 技術棧 | Next.js App Router＋Prisma＋獨立 Postgres（S1） |

### S6.2 路由／模組地圖（路徑前綴**非認證重點**）

> **說明：** 下列以「模組名」為準。實作可用根路徑（`/supplies`）或任意前綴（含 `/trading/...`）——**不影響業務規格**；開碼團隊自選即可。

| 模組（邏輯路由） | 誰用 | 內容 |
|------------------|------|------|
| 儀表板 `/` | 全員 | 最近匹配、我的貨／客、進行中倉位出約 |
| 貨源 `…/supplies`、`…/[id]` | 依可見性 | 列表／詳情＋匹配客＋日誌＋**合約倉位** |
| 貨源倉位 `…/supplies/[id]/slots/[slotId]` | Owner／Admin | **出約／回簽核對工作台**（R6 權威入口） |
| 客源 `…/customers`、`…/[id]` | 依可見性 | 對稱（MVP **無**多倉位 UI，R5.5） |
| 匹配 `…/matches` | 全員 | 收件匣＋手動篩選（可接 AI 匹配分） |
| ~~聯繫 `…/contacts`~~ | — | **R5 取消** |
| 成交 `…/deals`（可選） | 相關方 | **僅深鏈／索引**到 `/supplies/.../slots/...`；**非**預設出約台 |
| ~~組 `…/team`~~ | — | **R2 取消** |
| 管理 `…/admin` | Admin | 使用者、字典、重建匹配、**AI 模型／開關**、稽核（**無建組**） |
| 登入等 | — | 新專案自有 Auth |

### S6.3 導航與 i18n

- 一級選單：儀表板｜貨源｜客源｜匹配｜（可選）成交索引｜（Admin）管理 — **無聯繫／無組**  
- TopNav＋通知紅點  
- **產品 UI 語系：** MVP 以簡體中文（zh-CN）為主可保留；英文 en 可骨架；**對外客戶說明文件以繁中為準**  
- 行動版：底欄精簡為貨／客／匹配／我的  

### S6.3a 「`/deals`」現行定位（R6）

**預設出約台＝貨源 ContractSlot。** 若產品仍要頂層「成交」列表，僅作**索引／深鏈**到 `…/supplies/[id]/slots/[slotId]`，禁止在此頁跨貨源混用條款。

| | 可選 `/deals` 索引 | 權威工作台 |
|--|-------------------|------------|
| 入口 | 列表列深鏈到對應 slot | `/supplies/[id]/slots/[slotId]` |
| 出約／回簽 | **不可**在此獨立完成混稿 | 在 slot 內完成（R6.2） |
| 歷史「意向→出約」流程 | **不起用**（R5） | — |

### S6.4 關鍵畫面狀態

1. 客／貨表單：字典動態欄＋多選／數量運算子  
2. 詳情：概要｜匹配｜更新日誌｜**合約倉位列表**  
3. 匹配列：分數、「部分相符」、手動篩（**無**「要求聯繫」）  
4. ~~聯繫工作流~~ **不起用**（R5）  
5. 倉位出約：填買賣雙方 → AI 生成 → Owner／Admin 編輯 → PDF → 回簽核對  
6. 日誌：篩備註／變更／文件／合約／瀏覽（權限過濾）  

### S6.5 T0 建倉清單（開碼第一步；可在他處執行）

| # | 動作 |
|---|------|
| 1 | 建獨立 GitHub repo＋部署環境（正式名後補可用暫名） |
| 2 | Next＋Prisma＋Auth 骨架；`TradingContext` |
| 3 | 遷移本報告 docs／種子字典 |
| 4 | CI：lint／typecheck／單測（match／permissions） |
| 5 | **預留完整 AI／基礎設施環境變數**（見 S6.5a；值可後補，鍵名進 `.env.example`） |

### S6.5a AI 接入原則與環境變數（伺服器端）

**已鎖定方向（依你回覆）：**

1. **統一經 OpenRouter** 呼叫（同一 `OPENROUTER_API_KEY`／可選 `OPENROUTER_BASE_URL`）。  
2. **按功能使用不同模型 id**（成交約、匹配評分、OCR 輔助等各自配置，可不同）。  
3. Admin 後台可覆寫模型 id；環境變數為預設值。  
4. 金鑰**僅伺服器**；前端永不暴露。  
5. 某功能無模型／無金鑰 → 該功能降級或關閉，**不阻塞**非 AI 主流程。

| 變數（建議名） | 用途 | MVP |
|----------------|------|-----|
| `DATABASE_URL` | Postgres | 必填才能跑 |
| `AUTH_SECRET`／Session 相關 | 登入 | 必填 |
| `OPENROUTER_API_KEY` | **唯一** AI 供應商金鑰（OpenRouter） | **鍵必預留** |
| `OPENROUTER_BASE_URL` | 可選自訂 endpoint | 預留 |
| `AI_MODEL_CONTRACT` | S2.8 成交約生成用模型 | 預留；可與其他功能不同 |
| `AI_MODEL_CONTRACT_VERIFY` | **回簽合約核對**（對照系統出約版） | **MVP（R4）** |
| `AI_CONTRACT_VERIFY_ENABLED` | 開關回簽 AI 核對 | 預設 true（有 key 時） |
| `AI_MODEL_MATCH` | S4.10 匹配可能性用模型 | 預留（第 2 期） |
| `AI_MODEL_OCR_ASSIST` | OCR／規格整理輔助用模型 | 預留 |
| `AI_MODEL_SUPPLY_INTAKE` | **貨源 AI 錄入**（文字／語音＋規格圖→逐欄結構化；建議 vision） | **MVP（S2-1.4）** |
| `AI_MODEL_DEFAULT` | 未單獨配置之功能的後備模型 | 預留 |
| `AI_MATCH_ENABLED` | 開關 AI 匹配 | 預設 false |
| `AI_CONTRACT_ENABLED` | 開關 AI 出約 | 預設 true（有 key 時） |
| `AI_OCR_ASSIST_ENABLED` | 開關 OCR 輔助 | 預設 false |
| `AI_SUPPLY_INTAKE_ENABLED` | 開關 AI 錄貨 | 預設 true（有 key 時） |
| `AI_REQUEST_TIMEOUT_MS` | 逾時 | 預留 |
| `AI_MAX_TOKENS_CONTRACT` 等 | 各功能 token 上限（可選） | 預留 |

後續若再加 AI 能力：仍走 OpenRouter，**新增對應 `AI_MODEL_<FEATURE>`**，不必換供應商。

### S6.6 工作預設決策（請同意或改 · **R6 覆蓋 #3**）

| # | 預設 | 狀態 |
|---|------|------|
| 1 | **路徑前綴非重點**（根路徑或 `/trading` 皆可）；以模組地圖為準 | **已鎖定** |
| 2 | MVP UI：**簡體中文（zh-CN）為主**；en 可骨架；對外客戶文件繁中 | **已鎖定**（文件語系另見 client-brief） |
| 3 | ~~成交獨立 deals 工作區為預設出約台~~ → **R6：** 出約在 **ContractSlot**；`/deals` 若保留僅深鏈 | **R6 覆蓋** |
| 4 | **OpenRouter 統一出口**＋**每功能獨立模型 id**（S6.5a） | **已鎖定** |
| 5 | 倉庫正式名**後補**；報告完成後**另行開發** | **已鎖定** |
| 6 | **無** `/contacts`、`/team` | **R2／R5** |

#### S6 簽核紀錄

- **2026-12-04：** 「同意 S6」→ **已認證 S6-1.0**。

---

## S7 — 權限／可見性實作與測試矩陣（**⛔ 矩陣歷史 · 以 R2＋R5＋R6 為準**）

> ## ⛔ 下列矩陣／TC 多已廢止 — 勿照表實作
>
> **現行權威：** 文首 **R2＋R5＋R6**、主報告 **§3**、以及 **TC-R2／TC-R3／TC-R4／R5／R6／S9.1**。  
> 明確為 **FALSE（勿實作）** 的舊斷言：  
> - 「REP 不可建貨」→ **FALSE**（R2：USER 可建貨）  
> - 「須 DealIntent／意向門檻才可出約」→ **FALSE**（R5）  
> - 「本組經理可代編草稿／代回聯繫」→ **FALSE**（無組；Owner＋Admin）  
> - 「聯繫同意解鎖 PII」→ **FALSE**（R5）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **歷史 S7-1.1 → R2＋R5＋R6 覆蓋** |
| 版本 | S7-1.1（歷史）／**現行見 R2＋R5＋R6** |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | R2～R6 |
| 來源 | 原 S7；**現行權限以文首 R2／R5／R6 為準** |

### S7.0 目標

開碼時「誰能看／誰能改」必須在**伺服器**強制。  
**現行驗收以 TC-R2／TC-R3／TC-R4 與 R5／R6／S9.1 為準**；下文含經理／REP／聯繫／DealIntent 的矩陣與 TC 為歷史，勿當實作依據。

### S7.0a 名詞說明（回覆你的提問）

#### 「MVP 守衛準則」是什麼？

就是下面 **S7.2～S7.4 那些表格**：每一格「✓／—」代表某個角色對某個動作**允許或禁止**。  
開碼時 `permissions.ts`／`visibility.ts` 必須照表實作；測詨照表寫。不是另一套產品功能，而是**權限規格本身**。

#### 「權限只在伺服器強制」是什麼意思？

- **對：** API／Server Action 在讀寫資料前檢查角色；不合格就不回敏感欄位、不寫入。  
- **不對／不夠：** 只靠前端藏按鈕、藏選單——懂的人仍可直接打 API 偷資料。  
- 前端仍可做：藏按鈕、**提醒彈窗**（體驗）；但**不能**當作唯一防線。

#### 「越權 404」與「提醒彈窗」如何並存？

| 層 | 行為 |
|----|------|
| **伺服器／API** | 無權讀他組完整資源 → 回應 **404**（防枚舉；沿用 S1） |
| **前端 UI** | 使用者點進無權連結或操作失敗時 → **友善提醒彈窗／Toast**（例如「無權限或資源不存在」），不展示敏感資料 |

兩者一起做：安全用 404；體驗用彈窗。

### S7.1 實作落點（建議）

| 模組 | 職責 |
|------|------|
| `permissions.ts` | `requireTradingContext`、角色／組判斷 |
| `visibility.ts` | 欄位級投影（遮罩摘要 vs 完整明細） |
| `timeline.ts` | 事件可見性過濾（INTERNAL／SHARED／VIEW） |
| Server Actions／API | 第一行取 context；禁止只靠前端藏欄 |
| UI | 無權操作 → 彈窗／Toast；不渲染敏感欄 |

### S7.2 主檔可見性矩陣（**歷史表** · 開碼改用 R2／R5）

> **現行摘要：** Owner／Admin＝完整；其他 USER＝僅非 PII；USER 可建貨／建客；無組、無聯繫解鎖。下表保留對照，**勿照格實作**。

| 資源／動作 | Owner USER | 其他 USER | Admin | （歷史）經理／聯繫對方 |
|------------|:----------:|:---------:|:-----:|:---------------------:|
| 匹配遮罩摘要 | ✓ | ✓ | ✓ | （歷史） |
| 完整明細（含 PII／合約正文） | ✓ | **—（僅非 PII）** | ✓ | **不起用解鎖** |
| **新建貨源** | **✓（R2）** | ✓ | ✓ | 舊「REP—／經理✓」**FALSE** |
| 新建客源 | ✓ | ✓ | ✓ | — |
| 編輯主檔 | 自己的 ✓ | — | ✓ | 無「經理代編」 |
| 來源合約／倉位 OCR | 自己的 ✓ | — | ✓ | 無聯繫下載 |
| 完整時間軸＋INTERNAL／VIEW | 自己的 ✓ | — | ✓ | — |

### S7.3 出約／成交（**R5／R6 現行**；聯繫／意向歷史）

| 動作 | 允許（現行） |
|------|--------------|
| ~~發起聯繫／意向~~ | **不起用（R5）** |
| 觸發 AI 出約 | **貨源 ContractSlot 內**；Owner／Admin；**無** DealIntent 門檻 |
| **編輯 AI 合約草稿** | **Owner＋Admin**（廢止組長／經理） |
| 回簽上傳／核對 | 挂 `slotId`＋`contentRevisionId`；Owner／Admin |
| 下載已確認成交 PDF | Owner／Admin（及產品另定之相關方；**非**聯繫解鎖） |
| 看他人負責人聯絡 | **僅 Owner 看自己的；Admin 稽核；永不因「同意」解鎖** |

### S7.4 AI 相關

| 項 | 規則 |
|----|------|
| 金鑰／模型 | 僅伺服器；按功能選 `AI_MODEL_*` |
| 無 key／關閉 | 該 AI 功能不可用或降級；**不**提升資料可見性 |
| AI 匹配分 | 屬摘要層；不因此揭露 PII |

### S7.5 最低測試清單（**歷史 TC-S7 · 開碼改用 TC-R\*／S9.1**）

> 下列多條與 R2／R5 衝突（如 TC-03／05／08／13）。**現行請跑文首 TC-R2～R4 與 S9.1**；本表僅留檔。

| ID | 要測什麼 | 期望結果 | 現行 |
|----|----------|----------|------|
| TC-S7-01 | 非 Owner 請求他人客／貨**完整明細** API | **404**／遮罩 | 仍近似（R5：僅非 PII） |
| TC-S7-02 | 任一用戶看匹配摘要 JSON／畫面 | **無**電話、無完整公司名 | **仍成立** |
| TC-S7-03 | （歷史）本組經理打開組員詳情 | 允許 | **廢止**（無組） |
| TC-S7-04～06 | （歷史）聯繫 ACCEPTED 解鎖 | … | **廢止（R5）** |
| TC-S7-07 | 非 Owner 嘗試 PATCH AI 合約草稿 | **拒絕**；Owner／Admin **允許** | **改此理解** |
| TC-S7-08 | （歷史）未確認意向就 AI 出約 | 拒絕 | **FALSE** — 無意向門檻 |
| TC-S7-09 | 用猜的 attachmentId／PDF URL 下載 | 每次**重驗權限**；無權 → 404 | **仍成立** |
| TC-S7-10 | （歷史）Membership 停用 | … | 改 Admin 停用 USER |
| TC-S7-11 | Admin 讀他人完整明細 | **允許** | **仍成立** |
| TC-S7-12 | 未設置 `OPENROUTER_API_KEY` 時觸發出約 | **降級／友善錯誤**；不洩 key | **仍成立** |
| TC-S7-13 | （歷史）REP 不可建貨 | 拒絕 | **FALSE（R2：USER 可建）** |
| TC-S7-14 | 貨源缺 Save Gate | 拒絕儲存（§5.2b G1–G3） | 現行 |
| TC-S7-15 | AI 錄貨僅回草稿、未確認不落庫 | 庫無新 ACTIVE 貨 | **仍成立（S2.9）** |

### S7.6 已鎖定決策（同意 S7＋1.1 修訂）

> **（歷史表 · 下列 #5／#6 已被 R2／R5／R6 覆蓋，勿實作）**  
> **現行守衛：** 主報告 §3；文首 R2／R5／R6；S9.1。  
> **現行能力：** `USER` **可建貨**；出約／核對在 **ContractSlot**；**無** DealIntent 門檻；草稿編輯＝該貨 Owner＋Admin。

| # | 鎖定 |
|---|------|
| 1 | API 越權 **404**＋UI **提醒彈窗／Toast**（仍適用） |
| 2 | 伺服器強制權限；前端只輔助 UX（仍適用） |
| 3 | ~~S7.2–S7.4 舊三角色準則~~ → 改對照主報告 §3 |
| 4 | ~~TC-S7 含聯繫／意向／REP 禁建貨~~ → 改測 TC-R2／R3／R4＋S9.1 |
| 5 | ~~AI 草稿＝發起人＋組長＋Admin~~ → **Owner＋Admin**（R2／R6） |
| 6 | ~~新建貨源僅經理＋Admin~~ → **`USER` 可建貨**（R2） |

#### S7 簽核紀錄

- **2026-12-04：** 「同意 S7」→ **已認證 S7-1.0**（含 S7-0.2 修訂）。  
- **2026-12-04：** 團隊：REP 不可建貨 → **修訂 S7-1.1**（其後 **R2 覆蓋**：USER 可建貨）。

---

## S8 — Admin 後台與種子演示（**R2：無經理本組頁**）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S8-1.0 → R2／R5／R6** |
| 版本 | S8-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1–S4、S6–S7；S5 歷史不起用 |
| 來源 | 你回覆「同意 S8」 |

### S8.0 目標

鎖定 **Admin 後台**與開箱 **種子資料／演示帳號**，讓另行開碼後能立刻演示：客貨→匹配→**倉位內**出約→回簽核對→各類 PDF。  
~~經理本組頁／聯繫／意向~~ → **R2／R5 不起用**。

### S8.1 Admin（`…/admin`）

| 區塊 | MVP 能力 |
|------|----------|
| ~~組與會員~~ | **不起用**（R2 無銷售組／經理／REP） |
| 使用者帳號 | 建立／停用／恢復 USER 與 Admin；刪 User 僅 Admin |
| 字典 | 品牌／型號／形態／內存／網卡／付款／幣種等選項 CRUD；標記 `isMatchKey` |
| 匹配 | 「重建匹配」按鈕；調整最低分門檻（預設 25） |
| AI／OpenRouter | 顯示各 `AI_MODEL_*` 目前值（來自 env）；可覆寫存 DB 設定表；開關 `AI_*_ENABLED`；**不展示完整 API key**（僅「已配置／未配置」） |
| 稽核 | 最近越權／出約／回簽核對摘要（可簡） |
| 系統 | 唯讀環境資訊（節點、DB 通否）；無 key 時 AI 功能狀態提示 |

### S8.2 經理本組頁（**R2：不起用**）

> 舊規格之 `…/team` **取消**。無銷售組、無經理代管。

### S8.3 種子資料（演示包 · **R2**）

| 種子 | 內容 |
|------|------|
| 角色 | 1× Admin＋至少 2× USER（無組） |
| 字典 | S2 GPU 分類常用選項（品牌、型號、形態、付款、幣種…） |
| 客／貨 | 各 USER 名下數筆 ACTIVE；刻意做「多選多範疇客」＋「單配置貨」 |
| 配對 | 啟動後可跑一次 match 種子或 Admin 重建 |
| 演示帳號 | `admin@demo`、`user-a@demo`、`user-b@demo`（密碼僅本地／預覽環境） |

**不進種子：** 真實 OpenRouter key、真實客戶 PII。

### S8.4 演示最短路徑（驗收預演 · **R6**）

```text
Admin 種子／字典／AI 設定
  → USER-A 建貨（可 AI 錄貨；可缺項標「資料不完整」）、USER-B 建客
  → 匹配列表（手動篩選；他人僅非 PII）
  → USER-A 開貨源 ContractSlot → 填買賣雙方 → AI 出約（有 key）或範本降級（無 key）
  → 匯出送簽 → 上傳回簽 → AI 核對 → 人工確認
  → Owner／Admin 勾選欄位產客戶貨源報告；可產匹配列表／歷史日誌 PDF
  → Admin 看設定與重建匹配
```

> **不起用：** 要求聯繫／同意／確認意向（R5）。

### S8.5 已鎖定決策（同意 S8 → **R2 覆蓋組務**）

| # | 鎖定 |
|---|------|
| 1 | Admin AI 設定可覆寫模型 id；env 為預設；UI **永不顯示**完整 key |
| 2 | **R2：** 無經理暫停組員；帳號停用僅 Admin |
| 3 | **R2：** 種子＝Admin＋≥2 USER＋字典＋客貨；無銷售組 |
| 4 | 無 OpenRouter key 時演示路徑改「手動／範本降級出約」，劇本仍可走完 |
| 5 | 稽核 MVP 精簡即可；完整報表第 2 期 |

#### S8 簽核紀錄

- **2026-12-04：** 「同意 S8」→ **已認證 S8-1.0**。  
- **2026-12-04：** **R2** 取消經理本組頁與組種子。

---

## S9 — MVP 驗收與第 2 期 backlog

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 → S9-1.5（R6）** |
| 版本 | S9-1.5（R6） |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | **R2～R6** |
| 來源 | 同意 S9；其後 R2～R6 修訂 |

### S9.0 目標

收斂 **MVP 可上線驗收劇本**與 **第 2 期 backlog**；實作在獨立倉庫進行。

### S9.1 MVP 必過劇本（摘要 · **R3**）

| # | 劇本 |
|---|------|
| 1 | USER 不可改系統設定；Admin 可改字典／使用者／AI |
| 2 | 建貨：Save Gate（**§5.2b／R2b-1.0**）通過可存；其餘缺項標「資料不完整」；支援多套餐 |
| 3 | 他人主檔僅非 PII；Owner／Admin 看完整 |
| 4 | 客戶貨源報告：僅 Owner＋Admin，每次可選欄位；匹配列表 PDF |
| 5 | **無**聯繫請求／意向解鎖 |
| 6 | 在**貨源倉位內**出約＋回簽核對（不跨貨源混條款）→ 人工確認 |
| 7 | Admin：參數／帳號／AI；無銷售組頁 |

### S9.2 第 2 期（節選）

- AI 匹配可能性（S4.10）正式開啟  
- 語音 STT 雲端強化、客源側對稱 AI 錄入  
- Email／WhatsApp 通知、撤回同意、完整稽核報表  
- SSO、倉庫正式名與品牌化  
- 產品報告範本品牌化／多語  

### S9.3 已鎖定決策

| # | 鎖定 |
|---|------|
| 1 | S9.1 七條（R3）＝MVP 驗收門檻 |
| 2 | 本工作坊＋主報告＝另行開碼規格源 |
| 3 | 第 2 期不阻塞 MVP |
| 4 | 以 R2～R6 為準；貨源輸入／Save Gate 以 **§5.2b（R2b-1.0）** 為準 |

#### S9 簽核紀錄

- **2026-12-04：** 「同意 S9」→ **已認證 S9-1.0**；其後 R2～R5 → S9-1.1～1.4。  
- **2026-12-04：** **R6**（客戶報告權限；出約／核對綁定倉位）→ **S9-1.5**。

---

## 變更與簽核紀錄

| 日期（Asia/Shanghai） | 步驟 | 動作 | 摘要 |
|----------------------|------|------|------|
| 2026-12-04 | — | 建立工作坊 | S1–S9 順序 |
| 2026-12-04 | S1 | 升為工作預設待簽 S1-0.2 | 完整不變式、B1–B8、TC-S1-01..10、決策 1–8 |
| 2026-12-04 | S1 | **決策 1B 已確認** → S1-0.3 | 與現網分專案；重寫部署邊界；新增題 9–12 |
| 2026-12-04 | S1 | **1B 再確認** → S1-0.3.1 | 明確「另外獨立開發的另一系統」 |
| 2026-12-04 | S2 | 預記草案 S2-pre-0.1 | （已由 0.2 取代）消費級 PC 欄位方向 |
| 2026-12-04 | S2 | 預記草案 S2-pre-0.2 | 納入同事 20 項分類 |
| 2026-12-04 | S2 | 預記草案 S2-pre-0.3 | 客源寬鬆；貨源具體；可選篩選 |
| 2026-12-04 | S2 | 預記草案 S2-pre-0.4 | 鎖定 1–4；MVP 篩選分層建議 |
| 2026-12-04 | S2 | 預記草案 S2-pre-0.5 | **同意篩選建議** → A＋B／C 鎖定 |
| 2026-12-04 | S1 | **已認證 S1-1.0** | 「原則上同意」；倉庫名可後補 |
| 2026-12-04 | S2 | 討論中 0.6-draft | 新增 S2.7 賣方來源合約 OCR |
| 2026-12-04 | S2 | 討論中 0.7-draft | **S2.8 雙方意向後依貨＋客自動生成完整成交合約** |
| 2026-12-04 | S2 | 討論中 0.8-draft | **S2.7 五題鎖定** |
| 2026-12-04 | S2 | 討論中 0.9-draft | S2.8 大部鎖定；範本待選 |
| 2026-12-04 | S2 | **1.0-candidate** | 範本選 A；待同意 S2 |
| 2026-12-04 | S2 | **已認證 S2-1.0** | 你回覆「同意 S2」 |
| 2026-12-04 | S3 | 工作預設 S3-0.1 | 時間軸／VIEW／合約事件；待同意 S3 |
| 2026-12-04 | S2 | **修訂／鎖定 S2-1.1** | 成交約 **OpenRouter AI**（貨源底稿＋純文字附加細則→完整修改版；D7–D12） |
| 2026-12-04 | S3 | **已認證 S3-1.0** | 你回覆「同意 S3」 |
| 2026-12-04 | S4 | 工作預設 S4-0.1 | 相容語意／計分／MatchHit／出約前校驗 |
| 2026-12-04 | S4 | 修訂 S4-0.2 | **範疇改軟計分**；收窄改用戶手動篩選；硬過濾僅 ACTIVE；出約層較嚴 |
| 2026-12-04 | S4 | **已認證 S4-1.0** | 同意 S4＋預留 **AI 匹配可能性** 插件點（S4.10） |
| 2026-12-04 | S5 | 工作預設 S5-0.1 | 聯繫／意向／解鎖／觸發 AI 出約 |
| 2026-12-04 | S5 | **已認證 S5-1.0** | 40 天逾時；解鎖負責人聯絡；意向後 AI 出約 |
| 2026-12-04 | S6 | 工作預設 S6-0.1 | IA／根路徑路由／T0 建倉；待同意 S6 |
| 2026-12-04 | S6 | 題 5 確認 | 倉庫正式名**後補**；不阻 S6／S7 |
| 2026-12-04 | S6 | 修訂 0.1 | UI **簡體中文為主**；補充「獨立 /deals」說明 |
| 2026-12-04 | S6 | 修訂 **0.2** | 路徑前綴非重點；**廣預留 AI env**；報告後另行開碼 |
| 2026-12-04 | S6 | 修訂 0.2+ | **OpenRouter 統一**；不同功能不同模型 id |
| 2026-12-04 | S6 | **已認證 S6-1.0** | 你回覆「同意 S6」 |
| 2026-12-04 | S7 | 工作預設 S7-0.1 | 權限矩陣＋TC-S7-01..12 |
| 2026-12-04 | S7 | 修訂 S7-0.2 | 404＋UI 彈窗；詳解守衛／伺服器強制；**AI 草稿＝發起人＋組長＋Admin** |
| 2026-12-04 | S7 | **已認證 S7-1.0** | 你回覆「同意 S7」 |
| 2026-12-04 | S8 | 工作預設 S8-0.1 | Admin／經理後台＋種子演示 |
| 2026-12-04 | S8 | **已認證 S8-1.0** | 你回覆「同意 S8」 |
| 2026-12-04 | S2 | **修訂 S2-1.2** | REP 不可建貨；AI 錄貨；必填與缺項提醒 |
| 2026-12-04 | S2 | **修訂 S2-1.3** | 鎖定 AI 錄貨：語音／貼文→欄位對應→核對補齊→確認入庫 |
| 2026-12-04 | S2 | **修訂 S2-1.4** | AI 錄貨①加圖像：文字／語音＋規格圖一併分析 |
| 2026-12-04 | S7 | **修訂 S7-1.1** | 對齊建貨權限；TC-13..15 |
| 2026-12-04 | S9 | 工作預設 S9-0.1 | MVP 驗收七條＋第 2 期 |
| 2026-12-04 | S9 | **已認證 S9-1.0** | 你回覆「同意 S9」；**S1～S9 工作坊收束** |
| 2026-12-04 | R2 | **角色修訂鎖定** | 僅 SYS_ADMIN／USER；廢止組／經理／REP；USER 全權業務、Admin 專責系統設定 |
| 2026-12-04 | S9 | **S9-1.1（R2）** | 驗收七條改寫對齊兩角色 |
| 2026-12-04 | R2b | **貨源完整度** | 允許缺項儲存；硬擋＝基本規格／數量（欄位 TBD）；所有展示標「資料不完整」 |
| 2026-12-04 | R3 | **管理主調＋PDF** | 狀況備註日誌 PDF；盤源客戶產品報告（欄位可選）；貨↔客匹配列表 PDF |
| 2026-12-04 | S9 | **S9-1.2（R3）** | 驗收七條對齊 R3 |
| 2026-12-04 | R4 | **多倉位＋回簽核對** | ContractSlot 獨立編修；規則+AI 對照 canonical 出約版 |
| 2026-12-04 | S9 | **S9-1.3（R4）** | 驗收納入多倉位與回簽核對 |
| 2026-12-04 | R5 | **可見性／取消聯繫／出約台** | 他人僅非 PII；取消 ContactRequest；出約填買賣雙方＋AI；Save Gate 仍待定 |
| 2026-12-04 | S9 | **S9-1.4（R5）** | 驗收對齊 R5 |
| 2026-12-04 | — | **開發規格 scrub** | 主報告 §3 與 S5／S9 改 R5 權威；舊組／聯繫正文標歷史 |
| 2026-12-04 | R6 | **報告權限＋倉位出約** | 客戶貨源報告僅 Owner＋Admin；出約／核對必須在貨源 ContractSlot 內 |
| 2026-12-04 | S9 | **S9-1.5（R6）** | 驗收對齊 R6 |
| 2026-12-04 | — | **全規格 scrub（可安全開碼）** | 主報告重寫為 R6 權威；清掉組／聯繫／全域出約殘句；工作坊標歷史勿實作；重出 PDF |
| 2026-12-04 | R2b-1.0 | **貨源輸入模版鎖定** | Save Gate G1–G3；主檔＋SupplyPricePackage；完整度表；依四則真實盤口樣例 |
| 2026-12-04 | 工作坊 | **開碼安全 scrub** | 文首權威 callout；R2／R3／R4.2／總覽／S2.7–S2.8／S3–S8 對齊 R5／R6；S5 整章標歷史；SignedContractSubmission 挂 slotId＋contentRevisionId |
