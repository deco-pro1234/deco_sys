# 電子零件交易系統 — 完整開發報告（Markdown 合訂本）

> R2～R6

---
# 【第一部分】

# 電子零件交易系統 — 客戶說明（第一部分）

> **閱讀對象：** 客戶／業務決策者  
> **寫作原則：** 說明「系統做什麼、誰用、怎麼保護資料」；**盡量不用技術詞**  
> **配套文件：** 第二部分《開發技術規格》供工程團隊開碼與技術抉擇  
> **狀態：** 規格持續修訂（2026-12-04，Asia/Shanghai）— 含兩角色、缺項可存、團隊管理 PDF、**多合約倉位、回簽 AI 核對**  
> **交付方式：** 本系統將在**獨立新專案**開發，與貴司現有其他系統分開部署

---

## 1. 系統是什麼（主調）

這是一套給**整個團隊**使用的**貨源與客戶管理＋撮合**平台，主要針對 **GPU／AI 伺服器設備**。

**主調不是「對外市集」，而是方便團隊把貨、客管清楚、跟進有跡、對外／對內都能產出報告。**

日常能力包括：

1. 統一登錄與維護**貨源（盤源）**與**客戶（客源）**  
2. 任何時候為每一筆貨／客寫下**狀況更新**與**文字備註**，整段歷史以**日誌**方式檢視，並可**匯出 PDF**  
3. 系統依規格與交易條件做**自動配對**（方便內部營運；他人完整聯絡方式不開放）  
4. 就**單一盤源**產生一份給客戶看的**產品報告 PDF**（欄位由使用者勾選）  
5. 就「某一貨匹配到的客」或「某一客匹配到的貨」產生**匹配列表 PDF**，方便管理與營運  
6. 貨源可掛**多份合約／附加文件**，各自獨立修改  
7. 需要書面合約時，在**出約工作台**填入最終買賣雙方資料，由智能協助整理完整合約；簽署交回後可做 **AI 核對**  

---

## 2. 為什麼需要它

| 現況困擾 | 系統如何幫助 |
|----------|--------------|
| 貨、客資料散落，團隊難共用 | 統一登錄，誰負責、現況如何一目了然 |
| 跟進靠記憶與聊天紀錄 | 每筆貨／客有完整日誌，可隨時補狀況與備註，可匯出 PDF |
| 對外介紹產品要重做簡報 | 一鍵產「客戶產品報告」，自選要不要顯示佣金、流程、規格等 |
| 配對結果難帶去開會／跟進 | 貨↔客匹配列表可產 PDF，方便營運 |
| 聯絡資料怕過早外洩 | 匹配先看摘要；同意聯繫後才開放聯絡方式 |
| 選項與智能設定零散 | 系統管理員集中維護篩選參數、帳號與智能模型 |

---

## 3. 誰會使用（兩種身份）

| 身份 | 平常做什麼 |
|------|------------|
| **系統管理員** | **系統設定**：使用者帳號、篩選／選項參數、智能（AI）模型與開關等 |
| **使用者** | **全權業務**：貨／客管理、日誌備註、配對、各類 PDF、合約倉位、出約工作台、智能錄貨／出約／回簽核對等；**不進入系統設定** |

- 不做銷售組／組長分層；每位使用者都能建貨、建客、寫日誌、產報告。  
- 貨源可在部分欄位未齊時先存（基本規格／數量仍須有，細節容後定）；列表會標「資料不完整」。

---

## 4. 貨／客日誌（狀況＋備註＋歷史 PDF）

每一筆**貨源**與每一筆**客戶**都有專屬**歷史日誌**：

- 使用者可在不同時間點記錄**當前狀況**（例如跟進中、待確認、已聯繫…）與**自由文字備註**  
- 系統也會把重要操作（改規格、上傳附件、聯繫、合約等）寫進同一條時間軸  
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
3. 需要書面合約時，到**出約工作台**自行填入最終買賣雙方資料，智能協助整理後匯出；簽署交回可做 AI 核對  

> 本期**不做**「要求聯繫／對方同意才解鎖電話」這類複雜溝通流程（內部使用為主）。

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
- **出約：** 意向確認後生成成交合約草稿  
- **回簽核對：** 上傳簽署件 ↔ 系統出約版比對差異  

智能不自動偷偷建檔、不自動認定簽署有效。

---

## 11. 本期會做／不會做

### 會做

- 兩角色；團隊向貨／客管理；日誌與多種 PDF 報告  
- 貨源**多合約倉位**各自獨立編修  
- **出約工作台**（填買賣雙方＋AI 協助）與回簽 **AI 核對**  
- 配對與管理員設定；**無**聯繫請求溝通流  

### 不做（本期）

- 線上電子簽名平台本體、完整金流／開證  
- 倉庫／物流／報關自動化；對外免登入市集  
- 以 AI 自動判定「合約已合法成立」  

---

## 12. 如何判斷「做好了」

1. 貨／客日誌與歷史 PDF、產品報告 PDF、匹配列表 PDF  
2. 同一貨源多合約倉位各自改、各自存歷史  
3. 上傳回簽件後產出與系統出約版的差異／風險報告  
4. 使用者不能改系統設定；管理員能改參數／帳號／AI  
5. 出約工作台填買賣雙方→產約→回簽核對可走通  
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
# 【第二部分】主報告

# 電子零件交易系統 — 詳細開發報告

> **狀態：** S1～S9 已認證；**角色模型修訂 R2（兩角色）已鎖定** — 另行獨立倉庫開碼  
> **日期：** 2026-12-04（Asia/Shanghai）  
> **文件分冊：**  
> - **第一部分（給客戶）：** [electronics-trading-client-brief.md](./electronics-trading-client-brief.md) — 業務結構白話說明，少技術詞  
> - **第二部分（給開發）：** **本文件** ＋ [electronics-trading-step-workshop.md](./electronics-trading-step-workshop.md) — 技術抉擇、資料模型、權限測試、認證細節  
> **定位：** **獨立新專案**（獨立倉庫／獨立 DB／獨立 Auth），與現網 deco_sys **分開**；開碼時遷入新倉庫  
> **R2 摘要：** 僅 `SYS_ADMIN`（系統設定）與 `USER`（全權業務功能）；取消銷售組／經理／銷售員分層  
> **R2b：** 貨源允許缺項儲存（**基本規格／數量**為硬擋，欄位名單 TBD）；不完整貨源在**所有展示**標「資料不完整」  
> **R3：** 主調＝團隊貨／客管理；狀況＋備註日誌可匯出 PDF；盤源「客戶產品報告」可勾選欄位；貨↔客匹配列表可產 PDF  
> **R4：** 貨源多 `ContractSlot` 各自獨立編修；成交約回簽後 **AI 核對**（規則 diff＋OpenRouter 語意）對照系統出約版  
> **R5：** 他人主檔＝USER 僅非 PII；**取消聯繫／意向溝通**；Save Gate 名單仍待定  
> **R6：** 客戶貨源報告僅 Owner＋Admin 且每次可選欄位；**出約 AI／回簽核對必須在該貨源 ContractSlot 內**（防跨貨源混條款）
---

## 文件怎麼用（開發團隊）

| 對象 | 讀什麼 | 用途 |
|------|--------|------|
| 客戶／業務 | 第一部分客戶說明 | 對齊範圍、角色、流程、隱私、驗收 |
| 工程／架構 | 本報告 §1–§15 ＋ 工作坊 S1–S9 | 開碼依據；技術選型與不變式 |
| 測試 | 工作坊 TC-S* ＋ S9.1 七條 | MVP 驗收門檻 |

**本文件即第二部分主體。** 客戶請優先讀第一部分；以下章節含技術用語與結構鋪排，供開發抉擇。

---

## 0. 一句話目標

以**整個團隊的貨源與客戶管理**為主調：使用者登錄並持續維護**盤源／客源**，隨時寫入**狀況與文字備註**，整段歷史以**日誌**檢視並可**匯出 PDF**；系統依規格與交易條件自動撮合，必要時再走聯繫解鎖聯絡；使用者可為每一盤源自選欄位產出**給客戶看的產品報告 PDF**（含佣金、交易流程、規格等可選），並可為「貨所匹配之客／客所匹配之貨」產出**匹配列表 PDF** 以利營運。角色僅 **系統管理員（設定）** 與 **使用者（全權業務）**。

---

## 1. 背景與問題

### 1.1 業務現況（假設／待確認）

- 下游有多組銷售團隊，各自掌握貨源與客源。
- 資訊分散在個人通訊軟體／試算表，跨組撮合靠口頭與運氣。
- 需要「找得到匹配客／貨」，但**不能**讓其他組隨便看到完整客戶／聯絡明細。

### 1.2 本系統要解決的事

| 痛點 | 系統對應能力 |
|------|-------------|
| 貨客兩邊資料散落 | 統一登錄、歸屬到輸入帳號 |
| 難以發現跨人機會 | 規格＋交易條件自動匹配 |
| 跨組想合作但怕泄密 | 匹配結果先遮罩；經「聯繫請求」再揭露必要資訊 |
| 組長要管自己人、不能管別人組 | 組別邊界 + 角色權限矩陣 |
| 跟進過程無跡可查 | 每筆客／貨完整時間軸日誌＋附件；依權限瀏覽 |

### 1.3 與現有 deco_sys 的關係（**已確認：分專案**）

現網 deco_sys 繼續服務財務／項目等既有功能，**本交易系統不嵌入、不掛插件、不共用執行期**。

| 維度 | deco_sys（現網） | 電子零件交易（新專案） |
|------|------------------|------------------------|
| 倉庫 | 現有 repo | **新 repo**（名待定） |
| 資料庫 | 現有 Postgres | **獨立** DB／連線 |
| 帳號 | 現有 User／Session | **自有** User／Session（SSO 另案） |
| 發佈 | 現有管線 | **獨立**部署 |
| 耦合 | — | 第 1 期 **禁止**執行期依賴 |

**可參考、不可依賴：** 團隊可沿用 Next.js + Prisma + Server Actions 等**經驗與風格**，但程式碼從新專案從頭建立。

```text
Browser → 新專案 App Router
  → Server Actions
    → Prisma Client（交易專用 schema）
      → 獨立 PostgreSQL
```

---

## 2. 範圍界定

### 2.1 本期要做（In Scope）

1. **兩角色：** 系統管理員（`SYS_ADMIN`）、使用者（`USER`）— **R2**  
2. **不做銷售組／經理層**；業務能力不因組別再拆  
3. 客源／貨源 CRUD（**使用者皆可建貨與建客**），強制記錄 `ownerUserId`  
4. 客／貨撮合固定欄位：同事分類約 20 項；**客源寬鬆**、**貨源較具體**；AI 錄貨（文字／語音＋圖）後確認寫入  
5. 新增貨源／客源後自動匹配；匹配清單支援**可選篩選**（A＋B 已同意）  
6. 匹配結果清單（遮罩隱私）  
7. ~~「要求聯繫／意向」工作流~~ → **R5 取消**  
8. 每筆客／貨**狀況＋備註日誌**＋VIEW；**歷史日誌 PDF**（R3）  
9. **客戶貨源資料報告 PDF**：僅 Owner＋Admin；每次生成可選展示欄位（R6）  
10. **匹配列表 PDF**（貨↔客）（R3）  
11. **貨源多合約倉位**獨立編修（R4）；客源多倉位 MVP 不做  
12. **出約 AI**：在**該貨源倉位內**填買賣雙方＋依本倉位條款／附件生成（R6；不做電簽）  
13. **回簽 AI 核對**：同挂該倉位 canonical（R4＋R6）  
14. **系統管理員專責：** 帳號、篩選／字典、AI 模型等  
15. Save Gate／完整度**欄位名單仍待定**（R2b）

### 2.2 明確不做（Out of Scope · 第 1～2 期）

- 線上簽合同／電子簽名、金流／信用証開證流程本身  
- 庫存 WMS、物流追蹤、報關文件自動生成  
- 公開對外市集（無登入瀏覽）  
- 自動把交易金額寫入現有公帳／私帳（可列第 3 期選配）  
- AI 從 PDF 自動抽規格（可複用現有 OCR 能力，列第 2 期增強）  
- WhatsApp 自動推播撮合（現有 WhatsApp worker 可列第 2～3 期）  

### 2.3 用語對照

| 業務用語 | 系統實體建議英文名 | 說明 |
|----------|-------------------|------|
| 客源 | `CustomerLead` | 買家／需求方資訊 |
| 貨源／盤源 | `SupplyOffer` | 賣家／可供應資訊 |
| 產品規格 | `ProductSpec` + `SpecAttribute` | 分類與屬性（如 Part No、封裝、電壓） |
| 交易條件 | `TradeTerm` | LC／現金／預付等 |
| 匹配結果 | `MatchHit` | 某盤對某客的配對分數與快照 |
| ~~聯繫請求~~ | ~~`ContactRequest`~~ | **R5 不起用** |
| 出約工作台 | `DealWorkspace`／`DealContract`（建議） | 使用者輸入買賣雙方最終資料＋AI 協助產約 |
| 更新日誌／跟進紀錄 | `TradingTimelineEntry` | 狀況變更、文字備註、系統事件；可匯出歷史 PDF |
| 日誌附件 | `TradingAttachment` | 規格單、報價等掛在某次更新 |
| 客戶產品報告 | `SupplyClientReport`（建議） | 盤源對外 PDF；欄位勾選快照 |
| 匹配列表匯出 | （產檔／工作任務） | 貨→客或客→貨匹配清單 PDF |
| 貨源合約倉位 | `ContractSlot` | 多文件獨立編修（R4）；**客源多倉位 MVP 不做** |
| （已取消）銷售組 | ~~`SalesTeam`~~ | **R2 不起用** |

---

## 3. 角色與權限（**R2＋R5 · 已鎖定**）

### 3.1 角色定義

| 角色代碼 | 顯示名 | 說明 |
|----------|--------|------|
| `SYS_ADMIN` | 系統管理員 | **系統設定**：使用者帳號、篩選／字典參數、AI 模型與開關、重建匹配、稽核等 |
| `USER` | 使用者 | **全權業務**：客／貨 CRUD、匹配、日誌、多類 PDF、貨源合約倉位、出約工作台、AI 錄貨／出約／回簽核對；**不可**進系統設定 |

> **廢止** `SALES_MANAGER`／`SALES_REP`／`SalesTeam`／`TradingMembership`／`ContactRequest`（MVP 不建或不起用）。

### 3.2 邊界規則（R5）

1. 業務能力不因「組」再拆；凡 `USER` 能力相同。  
2. **自己的**客／貨：完整（含 PII、合約正文、日誌、VIEW）。  
3. **他人的**客／貨：僅**非 PII 詳情**（規格／數量／商務摘要等）；無電話／Email／完整聯絡／合約正文／INTERNAL 日誌。  
4. **無**「聯繫同意解鎖 PII」。Admin 可稽核看完整。  
5. 系統設定僅 `SYS_ADMIN`。

### 3.3 權限矩陣（MVP · R5）

| 能力 | USER | SYS_ADMIN |
|------|:----:|:---------:|
| 新增／編輯**自己的**客／貨 | ✓ | ✓ |
| 看自己完整明細＋時間軸＋VIEW | ✓ | ✓ |
| 看他人**非 PII**詳情／匹配摘要 | ✓ | ✓ |
| 看他人 PII／合約正文／INTERNAL | — | ✓ |
| 聯繫請求／意向確認 | —（已取消） | — |
| 在**自己貨源倉位**內出約／回簽核對 | ✓（Owner） | ✓ |
| 為**自己的貨源**產客戶貨源報告（每次可選欄位） | ✓（Owner） | ✓ |
| 為他人貨源產客戶報告 | — | ✓ |
| AI 錄貨、歷史日誌／匹配列表 PDF | ✓ | ✓ |
| 系統設定（字典／使用者／AI／重建匹配） | — | ✓ |

---

## 4. 核心業務流程

### 4.1 登錄貨源 → 自動找客

```text
銷售員 A 新增 SupplyOffer
  ├─ 填產品規格（類別、Part No、封裝、品牌、數量區間、交期…）
  ├─ 填交易條件（可接受：LC / Cash / Prepaid / TT … 多選）
  ├─ 系統寫入 ownerUserId = A
  └─ 觸發 MatchingEngine.matchCustomers(offer)
        ├─ 掃描全庫 ACTIVE CustomerLead
        ├─ 規格相容 + 交易條件交集非空 → 產生 MatchHit
        └─ 回傳排序清單給 A（客源摘要 + 所屬銷售員顯示名 + 匹配分）
              └─ A 可對某筆按「要求聯繫」→ ContactRequest(PENDING)
```

### 4.2 登錄客源 → 自動找貨（建議對稱）

對稱流程，避免只做單向導致資料半邊無回饋。MVP 可先做「貨找客」，「客找貨」同引擎複用，UI 第 1 期末或第 2 期初補齊。

### 4.3 聯繫請求狀態機

```text
PENDING ──同意──► ACCEPTED ──（可選）──► DEAL_OPEN ──► DEAL_CLOSED
   │                  │
   ├──拒絕──► REJECTED │
   ├──取消──► CANCELLED│
   └──逾時──► EXPIRED  └──撤回同意──► REVOKED（第 2 期）
```

**ACCEPTED 後揭露規則（建議）：**

- 雙方互見：對方**負責人**顯示名與聯絡方式（主檔／UserProfile）；聯繫 PENDING 預設 **40 天**逾時（S5-1.0）  
- 客源／貨源的**商業必要欄位**（公司名可選遮罩等級見 §5.4）  
- **不**自動揭露：個人證件、私帳、他組無關資料  

### 4.4 通知（MVP）

- 站內通知表 `TradingNotification` + 頂欄紅點  
- Email（可複用 Resend）可選  
- WhatsApp 推播列後期  

### 4.5 客源／貨源完整更新日誌（地產式跟進時間軸）

對齊地產 CRM「每一個盤源／客人都有更新日子」的做法：每一筆 `CustomerLead`／`SupplyOffer` 都有一條**不可刪改主軸的時間軸**（可標註作廢，但不物理抹除），記錄「誰在何時做了什麼、改了什麼、附了什麼文件、**誰曾進入瀏覽**」。

#### 4.5.1 會寫入日誌的事件類型

| eventType | 觸發時機 | 主要內容 |
|-----------|----------|----------|
| `CREATED` | 新建客／貨 | 初始欄位快照 |
| `FIELD_CHANGE` | 編輯標題、規格、價格、數量、交易條件等 | `diff`：before／after（欄位級） |
| `STATUS_CHANGE` | ACTIVE↔PAUSED／CLOSED／ARCHIVED | 舊／新狀態＋原因備註 |
| `NOTE` | 人工跟進備註（電話、會面、報價進度） | 正文＋可選附件 |
| `ATTACHMENT` | 單獨上傳文件（規格書、報價單、LC 影本等） | 檔名、類型、大小 |
| **`VIEW`** | **成功打開詳情（盤源／客源頁）** | **瀏覽者、時間、來源路徑（匹配入口／本組／Admin／聯繫後）；可含次數累計** |
| `MATCH_REFRESH` | 匹配重算產生／失效命中 | 摘要分數變化（可精簡） |
| `CONTACT_REQUEST` | 發起／同意／拒絕聯繫 | 狀態與對方顯示名（敏感欄位仍受可見性約束） |
| `OWNER_TRANSFER` | 移交歸屬（Admin／經理，第 2 期） | 舊／新 owner |
| `SYSTEM` | 逾時、自動封存等 | 系統說明 |

#### 4.5.2 寫入規則（硬性）

1. **所有寫入必須走同一 helper**（如 `appendTimelineEntry`），禁止業務 action 直接改主檔卻不寫日誌。  
2. **CRUD 與日誌同事務**：主檔更新成功 ↔ 至少一筆 timeline；失敗則整筆回滾。  
3. **欄位變更必帶 structured diff**（JSON），UI 可渲染「價格 1.2→1.0」「交易條件 +LC」。  
4. **附件綁定 entry**（亦可同時關聯主檔），下載權限與該 entry／主檔可見性一致。  
5. **禁止物理刪除** timeline（MVP）；僅 Admin 可 `voided=true` 並留 void 原因。  
6. **「最後更新」展示**：列表顯示 `lastTimelineAt`／最後一筆 NOTE 或 FIELD_CHANGE 摘要，類似地產盤源的「最後跟進日」；**VIEW 預設不刷新「最後跟進日」**（避免僅被別人點開就顯得「有跟進」）。  

#### 4.5.2b 瀏覽足跡（`VIEW`）專規

目標：Owner／本組經理／Admin 能清楚知道**誰曾經進入瀏覽過此盤或此客人**（含組內同事、經聯繫同意後的對方、管理員抽查等）。

| 規則 | 說明 |
|------|------|
| 觸發點 | `getSupplyOffer`／`getCustomerLead`（或詳情 Server Component 載入）在**權限校驗通過且回傳成功**後呼叫 `recordSubjectView` |
| 不觸發 | 僅出現在匹配摘要列表、未點進詳情；下載附件另記（可掛在既有 ATTACHMENT／另加 `ATTACHMENT_DOWNLOAD` 第 2 期） |
| 去重／防刷 | 同一 `actorUserId + subject` 在 **去重窗口**（建議 30 分鐘，可配置）內：不新增第二筆，改更新該窗口內 entry 的 `viewCount`／`lastViewedAt`（寫在 `diff` 或專用 Json meta） |
| Owner 自己打開 | **預設仍記錄**（經理可看到組員是否有回看）；若嫌噪可改「跳過 owner 自瀏覽」（見 §12） |
| 可見性 | **固定 `INTERNAL`**；聯繫已同意之對方**看不到**誰瀏覽過（避免反偵察／尷尬）；瀏覽者本人亦不必在對方日誌暴露 |
| 防遞迴 | 寫入／合併 `VIEW` 本身不再觸發新的 VIEW；同一頁面 session 內切 Tab「更新日誌」不重複記 |
| 展示 | 時間軸顯示：「張三 瀏覽了詳情（來自匹配／本組／Admin）· 本窗口共 N 次」；可篩選「僅瀏覽」 |
| 高流量備援 | 若 VIEW 量過大，第 2 期可拆 `TradingViewEvent` 明細表，時間軸只留每日彙總；**MVP 先合併進 timeline + 去重窗口** |

#### 4.5.3 依權限瀏覽歷史（可見性）

| 瀏覽者 | 可見範圍 |
|--------|----------|
| Owner | 該筆**完整**時間軸＋全部附件＋完整 diff＋**全部 VIEW 足跡** |
| 本組經理 | 同 Owner（本組成員的客／貨） |
| 系統管理員 | 全庫完整時間軸（含 VIEW） |
| 聯繫已同意之對方 | 僅 **PUBLIC／SHARED** 級事件摘要（例如狀態變為 CLOSED、公開備註）；**不含**內部 NOTE、完整聯絡 diff、未分享附件、**不含 VIEW 足跡** |
| 匹配清單訪客／他組未授權 | **不可**打開時間軸；最多見列表上的「N 日前有更新」這類非敏感 meta |
| 他組經理（無關） | 同未授權 |

> **建議決策：** 內部跟進 NOTE 預設 `visibility = INTERNAL`；owner 可將單條標為 `SHARED`，聯繫同意後對方才看得到該條。附件同理可標 INTERNAL／SHARED。`VIEW` 一律 INTERNAL。

#### 4.5.4 詳情頁 UI（建議）

詳情頁固定兩個主 Tab（或左右欄）：

1. **概要** — 當前規格、條件、匹配、聯繫  
2. **更新日誌** — 由新到舊的時間軸：日期、操作者、事件類型 Pill、diff／正文、附件縮圖／下載、**瀏覽足跡**  

支援篩選：僅備註／僅變更／僅文件／僅聯繫相關／**僅瀏覽**。  
可選次要區塊「最近瀏覽者」：去重後的最近 N 位（僅 Owner／經理／Admin）。

---

## 5. 資料模型設計（Prisma 草案）

> 實際欄位可在實作時微調；以下足夠開工建 migration。

### 5.1 組織與角色

```prisma
enum TradingRole {
  SYS_ADMIN      // 通常與 User.isAdmin 同步，可不單獨存於 membership
  SALES_MANAGER
  SALES_REP
}

model SalesTeam {
  id          String   @id @default(uuid())
  name        String
  code        String?  @unique
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  memberships TradingMembership[]
}

model TradingMembership {
  id        String      @id @default(uuid())
  userId    String
  teamId    String?
  role      TradingRole // SALES_MANAGER | SALES_REP
  isActive  Boolean     @default(true)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  user User      @relation(fields: [userId], references: [id])
  team SalesTeam? @relation(fields: [teamId], references: [id])

  @@unique([userId]) // MVP：一人一組一角色
  @@index([teamId, role])
}
```

### 5.2 字典：規格與交易條件

```prisma
model SpecCategory {
  id       String @id @default(uuid())
  nameZh   String
  nameEn   String?
  sortOrder Int   @default(0)
  attributes SpecAttribute[]
}

model SpecAttribute {
  id           String @id @default(uuid())
  categoryId   String
  key          String   // e.g. partNumber, package, voltage
  labelZh      String
  labelEn      String?
  valueType    String   // TEXT | NUMBER | ENUM | RANGE
  enumOptions  Json?    // for ENUM
  isRequired   Boolean  @default(false)
  isMatchKey   Boolean  @default(true) // 是否參與匹配
  sortOrder    Int      @default(0)
}

model TradeTermDict {
  id        String  @id @default(uuid())
  code      String  @unique // LC | CASH | PREPAID | TT | OA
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
  teamId          String?    // 冗餘快取，便於組權限查詢
  status          LeadStatus @default(ACTIVE)
  title           String     // 短標題，匹配清單顯示
  companyName     String?    // 敏感：依可見性規則
  contactName     String?
  contactPhone    String?
  contactEmail    String?
  quantityMin     Float?
  quantityMax     Float?
  targetPrice     Float?
  currency        String     @default("USD")
  note            String?
  // 規格以 JSON 存屬性 map；亦可正規化到 LeadSpecValue 表
  specValues      Json
  tradeTermCodes  String[]   // ["LC","TT"]
  /** 冗餘：最後一筆有效 timeline 時間，便於列表「最後跟進」排序 */
  lastTimelineAt  DateTime?
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  owner User @relation(...)
  timelineEntries TradingTimelineEntry[]
  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([teamId])
  @@index([lastTimelineAt])
}

model SupplyOffer {
  id              String     @id @default(uuid())
  ownerUserId     String
  teamId          String?
  status          LeadStatus @default(ACTIVE)
  title           String
  supplierName    String?
  contactName     String?
  contactPhone    String?
  contactEmail    String?
  quantityAvailable Float?
  unitPrice       Float?
  currency        String     @default("USD")
  leadTimeDays    Int?
  note            String?
  specValues      Json
  tradeTermCodes  String[]
  lastTimelineAt  DateTime?
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  owner User @relation(...)
  timelineEntries TradingTimelineEntry[]
  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([teamId])
  @@index([lastTimelineAt])
}
```

**為何 `specValues` 先用 Json：**  
電子零件屬性多變；MVP 用字典定義 + JSON 值，匹配引擎讀 `isMatchKey` 屬性比對。若查詢效能不足，第 2 期再拆 `LeadSpecValue(leadId, attrKey, valueNormalized)` 並加 GIN／B-tree 索引。

### 5.4 更新日誌與附件（地產式時間軸）

```prisma
enum TimelineEventType {
  CREATED
  FIELD_CHANGE
  STATUS_CHANGE
  NOTE
  ATTACHMENT
  VIEW            // 誰進入瀏覽過此盤／此客（INTERNAL；去重窗口內累計次數）
  MATCH_REFRESH
  CONTACT_REQUEST
  OWNER_TRANSFER
  SYSTEM
}

enum TimelineVisibility {
  INTERNAL  // 僅 owner／本組經理／Admin
  SHARED    // 聯繫已同意之對方亦可見（摘要規則仍可再裁剪）
  PUBLIC    // 預留給未來更廣分享；MVP 少用
}

model TradingTimelineEntry {
  id              String             @id @default(uuid())
  /** CUSTOMER_LEAD | SUPPLY_OFFER */
  subjectType     String
  customerLeadId  String?
  supplyOfferId   String?
  eventType       TimelineEventType
  visibility      TimelineVisibility @default(INTERNAL)
  title           String?            // 短標，如「更新單價」「電話跟進」「瀏覽詳情」
  body            String?            // NOTE／說明
  /** 欄位級 diff：[{ field, before, after }]；VIEW 可用 meta：{ viewCount, lastViewedAt, source } */
  diff            Json?
  /** 關聯聯絡請求、匹配等可選外鍵（字串 id 即可） */
  relatedEntityType String?
  relatedEntityId   String?
  voided          Boolean            @default(false)
  voidedAt        DateTime?
  voidedByUserId  String?
  voidReason      String?
  actorUserId     String
  createdAt       DateTime           @default(now())

  customerLead CustomerLead? @relation(fields: [customerLeadId], references: [id], onDelete: Cascade)
  supplyOffer  SupplyOffer?  @relation(fields: [supplyOfferId], references: [id], onDelete: Cascade)
  actor        User          @relation(...)
  attachments  TradingAttachment[]

  @@index([customerLeadId, createdAt])
  @@index([supplyOfferId, createdAt])
  @@index([actorUserId, createdAt])
  @@index([eventType, createdAt])
}

model TradingAttachment {
  id             String   @id @default(uuid())
  timelineId     String
  /** 亦可冗餘掛主檔，方便「全部文件」聚合視圖 */
  customerLeadId String?
  supplyOfferId  String?
  fileUrl        String
  fileName       String
  mimeType       String?
  sizeBytes      Int
  visibility     TimelineVisibility @default(INTERNAL)
  uploadedById   String
  createdAt      DateTime @default(now())

  timeline   TradingTimelineEntry @relation(fields: [timelineId], references: [id], onDelete: Cascade)
  uploadedBy User @relation(...)

  @@index([timelineId])
  @@index([customerLeadId])
  @@index([supplyOfferId])
}
```

> 亦可評估複用現有全域 `Attachment` 並加 `tradingTimelineId`；若欄位已過載，獨立 `TradingAttachment` 更清晰。MVP 建議**獨立表**，下載走 trading 專用 action 以強制可見性。

### 5.5 匹配與聯繫

```prisma
model MatchHit {
  id              String   @id @default(uuid())
  supplyOfferId   String
  customerLeadId  String
  score           Float    // 0~100
  scoreBreakdown  Json     // 各維度得分，便於 UI 解釋
  matchedTermCodes String[]
  createdAt       DateTime @default(now())
  // 任一方資料更新後可標記 stale，背景重算
  isStale         Boolean  @default(false)

  @@unique([supplyOfferId, customerLeadId])
  @@index([supplyOfferId, score])
  @@index([customerLeadId, score])
}

enum ContactRequestStatus {
  PENDING
  ACCEPTED
  REJECTED
  CANCELLED
  EXPIRED
}

model ContactRequest {
  id               String               @id @default(uuid())
  matchHitId       String?
  supplyOfferId    String
  customerLeadId   String
  requesterUserId  String
  recipientUserId  String               // 通常為客源 owner（貨找客情境）
  message          String?
  status           ContactRequestStatus @default(PENDING)
  respondedAt      DateTime?
  responseNote     String?
  expiresAt        DateTime?
  createdAt        DateTime             @default(now())
  updatedAt        DateTime             @updatedAt

  @@index([recipientUserId, status])
  @@index([requesterUserId, status])
}
```

### 5.6 可見性分層（欄位級）

| 欄位群 | 公開匹配摘要 | Owner／本組經理 | 聯繫已同意雙方 | Admin |
|--------|:------------:|:---------------:|:--------------:|:-----:|
| title、類別、關鍵規格、數量區間、幣種、交易條件交集 | ✓ | ✓ | ✓ | ✓ |
| 公司／供應商名 | 遮罩或僅首字 | ✓ | ✓（可配置） | ✓ |
| 聯絡人／電話／Email | — | ✓ | ✓ | ✓ |
| 內部備註 note | — | ✓ | —（預設） | ✓ |
| 所屬銷售員顯示名 | ✓ | ✓ | ✓ | ✓ |
| 所屬組名 | 可選 | ✓ | ✓ | ✓ |
| **完整更新日誌＋INTERNAL 附件** | — | ✓ | — | ✓ |
| **VIEW 瀏覽足跡** | — | ✓ | — | ✓ |
| **SHARED／公開級日誌摘要＋SHARED 附件** | — | ✓ | ✓ | ✓ |
| **列表「最後跟進日」meta** | 可選（無正文） | ✓ | ✓ | ✓ |

---

## 6. 匹配引擎設計

### 6.1 設計原則

- **可解釋：** 每筆 MatchHit 帶 `scoreBreakdown`，UI 顯示「為何匹配」。  
- **可配置：** 哪些屬性必匹配、哪些加分，由字典 `isMatchKey` + 權重表控制。  
- **可升級：** MVP＝規則 `MatchScorer`；預留欄位與插件介面，第 2 期可加 **AI 匹配可能性**（不阻塞主路徑）。  
- **同步優先：** 單筆新增／更新時同步計算；全量重算用背景 job（可先 Admin 手動「重建匹配」）。  

### 6.2 建議計分（MVP 權重，可調）

| 維度 | 權重 | 規則 |
|------|------|------|
| 硬過濾：狀態 ACTIVE | — | **MVP 唯一硬條件**；非 ACTIVE 不匹配 |
| 型號／品牌／形態等 | 高 | **軟計分**（不命中該維 0 分，不踢出清單）；多範疇興趣靠客多選＋**手動篩選**收窄 |
| 付款／幣種 | 中 | 發現階段軟；**出約階段可硬擋** |
| 數量區間 | 中 | 相交加分；不相交大降分仍可進清單 |
| 交期／價格／地區 | 低 | 軟性加分／降分 |
| 同組加成（可選） | 低 | 同組優先但不獨佔 |
| 資料新鮮度 | 低 | 依 `lastTimelineAt` 略加分 |

**最低分門檻：** `score >= 25`（偏召回；Admin 可調）。列表收窄見工作坊 S2.0b／S4-0.2。

### 6.3 規格正規化

- Part No：去空白、統一大小寫、去除常見分隔符  
- 數值：統一單位（uF／nF 等若涉及被動元件，第 2 期再加單位換算表）  
- ENUM：只允許字典值  

### 6.4 實作落點建議

| 檔案 | 職責 |
|------|------|
| `src/lib/trading/normalize.ts` | 規格正規化 |
| `src/lib/trading/matchEngine.ts` | 計分與硬過濾 |
| `src/lib/trading/visibility.ts` | 欄位級可見性 |
| `src/lib/trading/permissions.ts` | 角色／組別守衛 |
| `src/lib/trading/timeline.ts` | `appendTimelineEntry`、diff 產生、列表過濾 |
| `src/lib/trading/recordView.ts` | `recordSubjectView`（去重窗口、VIEW meta、不刷新 lastTimelineAt） |
| `src/app/actions/trading/*.ts` | Server Actions 入口 |

---

## 7. 產品資訊架構（IA）與畫面

### 7.1 路由（建議）

| 路由 | 誰用 | 內容 |
|------|------|------|
| `/` | 全員 | 儀表板：待處理聯繫、最近匹配、意向／合約 |
| `/supplies`、`/supplies/[id]` | 依可見性 | 貨源列表／詳情＋匹配＋日誌＋合約入口 |
| `/customers`、`/customers/[id]` | 依可見性 | 客源對稱 |
| `/matches` | 全員 | 匹配收件匣＋手動篩選 |
| `/contacts` | 全員 | 聯繫收／發件 |
| `/deals`、`/deals/[id]` | 相關方 | 意向／AI 合約草稿／PDF |
| `/team` | 經理 | 本組成員與組內總覽 |
| `/admin` | Admin | 組、字典、重建匹配、OpenRouter、稽核 |

> 路徑前綴**非重點**（S6-0.2）。AI：**統一 OpenRouter**，**不同功能可配不同模型**（`AI_MODEL_CONTRACT`／`AI_MODEL_MATCH`／`AI_MODEL_OCR_ASSIST`…，見 S6.5a）。

### 7.2 導航整合（新專案內）

- 新專案自有 TopNav／i18n（**MVP 簡體中文 zh-CN 為主**；en 骨架；於 S6 認證）  
- **不**修改 deco_sys `plugins.ts`  
- 路由以業務為一級選單（貨源／客源／匹配／聯繫／組／管理）  

### 7.3 關鍵 UI 狀態

1. **新增貨源表單：** 規格動態欄位（依 SpecCategory）＋交易條件多選  
2. **匹配結果列：** 分數 Pill、條件交集、遮罩公司名、「要求聯繫」  
3. **聯繫對話：** 留言、同意／拒絕、同意後顯示聯絡卡  
4. **經理組頁：** 成員列表、組內客／貨數量統計（**不含**他組 drill-down）  
5. **更新日誌時間軸：** 類似地產盤源跟進；新增備註、上傳文件、檢視 diff、**瀏覽足跡**；依權限過濾 INTERNAL／SHARED  
6. **列表「最後跟進」：** 顯示 `lastTimelineAt` 與最近一筆短摘要（權限不足時僅日期；不含純 VIEW）  

---

## 8. 技術方案（**獨立新專案**）

| 項目 | 選擇（工作預設） | 理由 |
|------|------------------|------|
| 倉庫 | 新建獨立 repo | 與現網隔離發佈與權限 |
| 框架 | Next.js App Router（新建） | 團隊熟悉；非掛入 deco_sys |
| 寫入路徑 | Server Actions | 同棧經驗，實作於新專案 |
| DB | **獨立** PostgreSQL + Prisma | 禁止共表；可選同叢集不同 database |
| 認證 | 新專案自有 JWT／cookie Session | 可帶 `tradingRole`／`teamId`；與 deco_sys Session 分離 |
| 與現網 | 無執行期依賴 | 僅文件／經驗參考 |
| 測試 | matchEngine／permissions 純函式單測 | 業務核心可無 DB 測 |

### 8.1 Session 擴充建議

登入後可把交易會員資訊寫入 session 或每次 `getTradingContext()` 查庫：

```ts
type TradingContext = {
  userId: string
  isSysAdmin: boolean
  tradingRole: 'SALES_MANAGER' | 'SALES_REP' | null
  teamId: string | null
  tradingActive: boolean
}
```

所有 trading actions 第一行：`const ctx = await requireTradingContext()`。

### 8.2 安全要點

- **服務端強制**可見性；禁止只靠前端藏欄位  
- 聯繫同意前 API 不得回傳電話／Email  
- **時間軸／附件下載**必須重跑權限（不可僅憑 attachmentId 匿名下載）  
- **詳情成功載入必記 VIEW**（去重窗口）；VIEW 清單僅 Owner／本組經理／Admin  
- 稽核日誌：誰在何時查看了解鎖後的聯絡資訊（可與 VIEW 合併呈現；第 1 期末強化來源標記）  
- 速率限制：批量刮取匹配清單（後期）  

---

## 9. 分期計劃

### 第 0 期 — 共識與骨架（本報告後）

- 確認權限決策、字典初值、遮罩規則  
- Prisma models + plugin 開關 + 空路由殼  

### 第 1 期 — MVP（可內部試用）

1. TradingMembership + SalesTeam CRUD（Admin）  
2. 客源／貨源 CRUD（owner）  
3. 交易條件／基礎規格字典（Admin 種子資料）  
4. 貨→客匹配引擎 + MatchHit 持久化  
5. 匹配清單遮罩 UI  
6. ContactRequest PENDING／ACCEPTED／REJECTED  
7. 站內通知（最小）  
8. 經理本組唯讀總覽  
9. **客／貨完整更新日誌：** 自動 `CREATED`／`FIELD_CHANGE`／`STATUS_CHANGE`／**`VIEW`（瀏覽足跡）**、手動 `NOTE`、附件上傳；詳情頁時間軸；依權限過濾  

**MVP 成功標準：**  
銷售員 A 登錄一筆貨源後，能在 3 秒內看到系統內匹配客源列表；對 B 的客源發請求，B 同意後雙方互見聯絡方式；C（他組經理）無法打開 B 的客源完整明細與**完整更新日誌**。A 每次改價或加備註／上傳文件後，時間軸可見完整歷史；本組經理可瀏覽組員盤源的全部更新與文件。**當 B 或經理打開 A 的盤源詳情後，A（及本組經理）能在日誌中看到「誰曾瀏覽」；B 看不到 A 盤源上的 VIEW 列表。**

### 第 2 期 — 強化撮合

- 客→貨對稱 UI  
- 規格正規化表、同義詞、單位換算  
- Email／WhatsApp 通知  
- 匹配重算 job、stale 標記  
- 稽核誰看過解鎖聯絡  
- OCR／貼上規格文字半自動填表  
- 時間軸：SHARED 標記細化、對方可見摘要、匯出跟進 PDF  
- **AI 匹配可能性**（OpenRouter）：插拔 `MatchScorer`，對候選給 `aiScore`／簡短理由；規則分為主、AI 可加成；見工作坊 S4.10  

### 第 3 期 — 成交閉環（可選）

- DEAL_OPEN／CLOSED 與簡易成交備註  
- 可選寫入現有合約／帳本插件  
- 報表：組業績、撮合成功率、響應時長  
- 多經理／一人多組  

---

## 10. 種子資料建議（開箱可用）

### 10.1 交易條件

| code | 中文 |
|------|------|
| LC | 信用証 |
| TT | 電匯 |
| CASH | 現金 |
| PREPAID | 預付 |
| OA | 記帳／帳期 |
| MIXED | 混合（需備註） |

### 10.2 撮合欄位（同事分類 · S2-pre-0.3）

六區固定欄同同事分類。**客源：** 設備多選（採購範圍）、數量支援以上／以下／區間；**貨源：** 實配為主。  
自動匹配後清單可再套用**可選篩選**。聯繫／地址不進公開摘要。詳見工作坊 S2。

---

## 11. 風險與緩解

| 風險 | 影響 | 緩解 |
|------|------|------|
| 規格自由文字導致匹配差 | 撮合無用 | 主鍵必填 Part No；字典約束；顯示「低信心」 |
| 隱私爭議（匹配暴露太多） | 信任崩壞 | 預設強遮罩；同意後才揭；稽核 |
| 全表掃描效能 | 資料量大時變慢 | MatchHit 物化；後期屬性倒排索引 |
| 角色與現有 isAdmin 混亂 | 權限洞 | `requireTradingContext` 單一入口；文件化 |
| 經理越權他組 | 合規 | 整合測試覆蓋「他組 403」 |
| 更新日誌漏寫／可刪改 | 審計失效 | 同事務 helper；禁止物理刪；void 需 Admin |
| 附件直鏈洩漏 | 檔案外泄 | 下載 action 重驗權限；SIGNED URL 短效 |
| VIEW 日誌刷屏 | 時間軸被淹沒 | 30 分鐘去重＋累計次數；VIEW 不刷新最後跟進日 |
| 瀏覽足跡外泄給對方 | 信任／對抗 | VIEW 固定 INTERNAL；對方 UI 永不回傳 |

---

## 12. 待你確認的決策清單（開工前打勾）

1. **部署形態：** ~~插件~~ → **已確認：獨立新專案／新倉庫**（與現網 deco_sys 分開）  
1b. **倉庫名、帳號是否 SSO、DB 實例、技術棧：** 見工作坊 S1 題 9–12  
2. **經理停用組員：** 直接暫停 vs 僅申請？  
3. **公司名在匹配列表：** 完全遮罩 / 顯示首尾 / 顯示全名？  
4. **匹配方向：** 第 1 期是否必須「客找貨」對稱？  
5. **數量無交集：** 硬排除還是降分仍顯示？  
6. **一人多組：** MVP 是否堅持一人一組？  
7. **語言：** 介面是否需與現有一樣 zh/en 雙語同步上線？  
8. **撮合欄位：** S2-pre-0.5；1–4 已同意；**MVP 篩選 A＋B／C 已同意**  
8b. **圖像辨識填表：** 第 1 期是否必做？  
9. **下游 Agent：** 是否需要「外部 Agent API／服務帳」在第 1 期，或僅內部銷售帳？  
10. **成交後是否進帳本：** 第 1 期不做，是否接受？  
11. **更新日誌對已同意對方：** 僅 SHARED 條目，還是連 STATUS_CHANGE 也自動可見？  
12. **附件預設可見性：** 一律 INTERNAL（推薦），或上傳時可選 SHARED？  
13. **經理可否代組員寫跟進 NOTE：** 是／否？  
14. **VIEW 去重窗口：** 預設 30 分鐘是否合適？  
15. **Owner 自己打開詳情：** 是否也記 VIEW（推薦：是）？  
16. **匹配摘要「預覽卡」懸停／展開：** 是否算瀏覽？（推薦：不算，唯進詳情才算）  

---

## 13. 建議立刻開工的任務拆解（第 0～1 期）

| 序 | 任務 | 產出 |
|----|------|------|
| T0 | **建立新倉庫**、環境變數、CI、README（與 deco_sys 分離） | 空專案可部署 |
| T1 | Prisma：SalesTeam／Membership／Lead／Offer／Match／Contact／**Timeline／Attachment** + migration | schema 可 migrate |
| T2 | 新專案 TopNav／i18n／登入殼 | 選單可見 |
| T3 | `permissions.ts` + `visibility.ts` + 單元測試 | 他組 403 有測（含時間軸／附件） |
| T4 | Admin：組與成員、字典種子 | 可建兩個組做演示 |
| T5 | 客／貨 CRUD 頁（寫入必帶 timeline） | 銷售員可登錄 |
| T5b | **時間軸 UI + NOTE／上傳附件 + diff + VIEW 足跡** | 地產式更新日誌可用；誰曾瀏覽可見 |
| T6 | `matchEngine` + 寫入 MatchHit | 新增貨源後出清單 |
| T7 | ContactRequest 流 + 通知 | 同意後互見聯絡 |
| T8 | 經理 `/trading/team` | 本組總覽（含組員最後跟進） |
| T9 | 演示腳本／種子用戶 | A/B/C 三角色走通 MVP 成功標準 |

---

## 14. 結論與下一步

本報告把「三角色組別隔離 + 客貨歸屬 + 規格／條件匹配 + 聯繫請求解鎖 + **每筆客／貨完整更新日誌與文件（依權限瀏覽）**」收斂成可實作方案；**部署已確認為與現網 deco_sys 分離的獨立專案**。

**建議下一步（逐步認證）：**  
走 [逐步認證工作坊](./electronics-trading-step-workshop.md)。開碼以 **R2～R6** 與 **S9.1（R6）**為準（客戶報告僅 Owner＋Admin；出約／核對綁定貨源倉位）。  

---

## 15. 開發步驟認證提綱（總表）

| 步 | 主題 | 認證狀態 | 對應主報告 | 工作坊 |
|----|------|----------|------------|--------|
| S1 | 組織／角色（**R2：Admin／USER**） | **已認證 → R2** | §1.3、§3、§8 | [R2](./electronics-trading-step-workshop.md#修訂-r2--角色模型已鎖定--覆蓋舊三角色組別) |
| S2 | 客／貨主檔、篩選、來源約、**AI 出約／AI 錄貨** | **已認證 S2-1.4** | §5、§10 | [S2](./electronics-trading-step-workshop.md#s2--客源貨源主檔與撮合欄位預記草案--待-s1-後正式認證) |
| S3 | 更新日誌／附件／VIEW／合約事件 | **已認證 S3-1.0** | §4.5 | [S3](./electronics-trading-step-workshop.md#s3--更新日誌附件瀏覽足跡-view) |
| S4 | 匹配引擎（含 AI 升級預留） | **已認證 S4-1.0** | §4.1–4.2、§6 | [S4](./electronics-trading-step-workshop.md#s4--匹配引擎規格交易條件) |
| S5 | 聯繫、意向、解鎖、出約觸發 | **已認證 S5-1.0** | §4.3 | [S5](./electronics-trading-step-workshop.md#s5--聯繫請求意向與成交合約) |
| S6 | IA／路由／新專案殼 | **已認證 S6-1.0** | §7–8 | [S6](./electronics-trading-step-workshop.md#s6--畫面-ia路由新專案殼含建倉) |
| S7 | 權限／可見性測試矩陣 | **已認證 → R2** | §3、§5.6、§8.2 | [R2](./electronics-trading-step-workshop.md#修訂-r2--角色模型已鎖定--覆蓋舊三角色組別) |
| S8 | Admin 設定／種子演示 | **已認證 → 無組頁** | §9、§10、§13 | [S8](./electronics-trading-step-workshop.md#s8--admin經理後台與種子演示) |
| S9 | MVP 驗收與第 2 期 | **已認證 S9-1.5（R6）** | §9、§11–12 | [S9](./electronics-trading-step-workshop.md#s9--mvp-驗收與第-2-期-backlog) |

**認證約定：** 一次只簽一步；工作坊細節確認後回寫主報告並標版本（如 `已認證 S1-1.0`）。

---

## 附錄 A — 用戶故事速查

1. 作為銷售員，我登錄新盤源後，想立刻看到全系統可能匹配的客源摘要。  
2. 作為銷售員，我想向客源所屬同事要求聯繫，以便共同促成交易。  
3. 作為客源所屬銷售員，我可以同意或拒絕聯繫，並在同意後交換工作聯絡方式。  
4. 作為銷售經理，我只能查看本組銷售員的客／貨明細與進度，看不到他組明細。  
5. 作為系統管理員，我能配置組別、字典，並處理帳號與異常稽核。  
6. 作為銷售員，我希望每一筆客／貨都有完整更新日誌，像地產盤源一樣記錄每次跟進、改價與上傳文件。  
7. 作為本組經理，我可以打開組員的盤源／客源，瀏覽其全部歷史更新與附件；他組經理則不行。  
8. 作為已同意聯繫的對方，我只能看到對方標為可分享的日誌摘要，看不到內部跟進細節。  
9. 作為 Owner／本組經理，我希望日誌清楚列出**誰曾經進入瀏覽過此盤或此客人**（含時間與來源）；對方看不到這些足跡。  

## 附錄 B — API／Action 清單（草案）

- `createSupplyOffer` / `updateSupplyOffer` / `listMySupplyOffers` / `getSupplyOffer`（成功載入後 `recordSubjectView`）  
- `createCustomerLead` / `updateCustomerLead` / `listMyCustomerLeads` / `getCustomerLead`（同上）  
- `listMatchesForSupply` / `listMatchesForCustomer`  
- `createContactRequest` / `respondContactRequest` / `listContactRequests`  
- `listTimelineForSubject` / `addTimelineNote` / `uploadTimelineAttachment` / `downloadTradingAttachment`  
- `recordSubjectView`（內部；去重窗口合併）／`listRecentViewers`（Owner／經理／Admin）  
- `voidTimelineEntry`（Admin）  
- `adminUpsertSalesTeam` / `adminAssignMember` / `adminUpsertTradeTerm` / `adminUpsertSpec*`  
- `managerListTeamOverview`  
- `rebuildMatchesForOffer`（Admin／系統）  


---
# 【第二部分】工作坊

# 電子零件交易系統 — 逐步認證工作坊

> **文件性質：** **第二部分（給開發）** 的逐步認證底稿與鎖定細節；與主報告同屬技術規格冊。  
> **客戶白話版：** [electronics-trading-client-brief.md](./electronics-trading-client-brief.md)（第一部分）  
> **主報告：** [electronics-trading-system-dev-report.md](./electronics-trading-system-dev-report.md)  
> **認證等級：** `草案` → `工作預設` → `已認證`（變更需改版號）  
> **狀態：** S1～S9 已認證；**R2～R6 已鎖定**（2026-12-04）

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

### R5.4 仍待定

- **Save Gate／Completeness 欄位最終名單** → **繼續待定**（開碼前另表確認；行為框架維持 R2b）。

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
① 出約定稿
   DealContract 存：canonicalBodyText、canonicalPdfHash、contentRevisionId、exportedAt
② 交雙方簽署（系統外）
③ 回簽上傳
   上傳 signed PDF／圖片 → 建 SignedContractSubmission（挂 dealId）
④ 抽取
   優先：PDF 文字層抽取；無文字層 → OCR（可重用 S2.7）
   → signedExtractedText（保留頁面／區塊座標供高亮）
⑤ 雙軌比對（建議同時做）
   A. 規則／diff 層：正規化空白後做段落／句子對齊 + 數字／金額／日期／條款編號抽取比對
   B. AI 層（OpenRouter · AI_MODEL_CONTRACT_VERIFY）：
      輸入 = canonical 分段 + signed 全文（過長則分塊 map-reduce）
      輸出嚴格 JSON：missingClauses[]、alteredClauses[]、addedClauses[]、
        numberMismatches[]、riskLevel、summary、evidenceQuotes[]
⑥ 核對報告 UI
   並排／高亮差異；風險等級；人工「確認無重大差異／有問題／需重簽」
⑦ 寫時間軸 CONTRACT_VERIFY；永不自動改 canonical、不自動標「已生效」
```

#### 為什麼要「規則 + AI」雙軌

| 層 | 擅長 | 不足 |
|----|------|------|
| Diff／規則 | 漏段、數字被改、條款編號消失——可重現、可測 | 排版重組、同義改寫、蓋章簽名區噪音 |
| AI 語意 | 改寫後仍「少了一段義務」、語意縮水 | 需 schema 約束；可能誤報 → **必須人工審** |

#### 實作要點

| 項 | 建議 |
|----|------|
| Canonical 鎖定 | 一經「送簽／匯出簽署版」即凍結該 `contentRevisionId`；之後改草稿＝新 revision，核對時選對基準版 |
| 正規化 | 去頁眉頁腳、簽名欄佔位、全形半形、空白；比對前統一 |
| 分塊 | 長約按「第 N 條」切塊分別核對再彙總，避免 context 爆掉漏檢 |
| 模型 | `AI_MODEL_CONTRACT_VERIFY`（可與出約模型不同）；`AI_CONTRACT_VERIFY_ENABLED` |
| 失敗降級 | 無 key／OCR 失敗 → 仍提供人工並排＋純文字 diff；標「AI 未跑」 |
| 安全 | 回簽檔與報告僅 Owner／相關雙方／Admin；下載重驗權限 |
| 測試 | 準備「故意刪一條」「改數量」「加不利條款」三套 fixture 做回歸 |

| ID | 案例 | 期望 |
|----|------|------|
| TC-R4-01 | 兩倉位各改正文 | 互不覆蓋 |
| TC-R4-02 | 回簽刪除一條款 | 報告列出 missing／高風險 |
| TC-R4-03 | 回簽只多簽名與日期 | 低風險或可忽略噪音 |
| TC-R4-04 | 未選 canonical revision 上傳 | 拒絕或強制選擇基準版 |

---

## ⚠ 修訂 R3 — 團隊貨客管理主調與 PDF 產出（**已鎖定**）

**產品主調：** 系統首先服務**整個團隊的貨源與客戶管理**（持續記狀況、備註、歷史可查可印），撮合／聯繫／出約為其上能力，而非唯一中心。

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
| TC-R3-03 | 貨側匹配列表 PDF | 列匹配客摘要；未解鎖無完整電話 |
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
| 隱私 | 本組／他組 | **Owner＋聯繫同意**解鎖聯絡／來源約；Admin 可稽核 |

**開碼須以 R2 為準。** 下文若仍出現「經理／組／REP」，視為歷史紀錄；實作對照本節與主報告 §3。

| 能力 | USER | SYS_ADMIN |
|------|:----:|:---------:|
| 客／貨 CRUD（含 AI 錄貨）、匹配篩選、聯繫／意向、出約、時間軸／狀況備註 | ✓ | ✓（支援） |
| 歷史日誌 PDF、客戶產品報告 PDF、匹配列表 PDF（R3） | ✓ | ✓ |
| 系統設定：字典／篩選參數、使用者、AI 模型、重建匹配 | — | ✓ |

| ID | 案例 | 期望 |
|----|------|------|
| TC-R2-01 | USER 呼叫系統設定 API | 拒絕 |
| TC-R2-02 | Admin 改字典／AI 模型／使用者 | 允許 |
| TC-R2-03 | USER 新建貨源與客源 | 允許 |
| TC-R2-04 | USER 讀他人未解鎖完整聯絡 | 拒絕／遮罩 |
| TC-R2-05 | 聯繫同意後雙方可見負責人聯絡 | 允許 |

---

## 總覽：開發步驟與認證狀態

| 步 | 代號 | 主題 | 認證狀態 | 依賴 |
|----|------|------|----------|------|
| 1 | S1 | 組織／角色（**R2：兩角色**） | **已認證 → R2 覆蓋** | — |
| 2 | S2 | 客貨／AI 出約／AI 錄貨 | **已認證 S2-1.4 → R2：USER 可建貨** | S1 |
| 3 | S3 | 更新日誌、附件、VIEW＋**R3 PDF** | **已認證 S3-1.0 → R3 擴充** | S2 |
| 4 | S4 | 匹配引擎 | **已認證 S4-1.0** | S2、S3 |
| 5 | S5 | 聯繫、意向、解鎖、出約 | **已認證 S5-1.0**（R2：無經理代回） | S1、S4、S2.8 |
| 6 | S6 | 畫面 IA／路由／專案殼 | **已認證 S6-1.0** | S1 |
| 7 | S7 | 權限／可見性 | **已認證 → R2 矩陣** | S1–S6 |
| 8 | S8 | Admin 設定與種子 | **已認證 → 無經理本組頁** | S1–S7 |
| 9 | S9 | MVP 驗收／第 2 期 | **已認證 S9-1.1（R2）** | S1–S8 |

**認證對談規則：**

1. 每則回覆只處理**當前一步**。  
2. 回覆方式：`同意 S1` ／ `同意預設，但改：…` ／逐題 `1A 2B …`。  
3. 一步標成「已認證」後，內容凍結進主報告對應章節，並展開下一步。  
4. 實作 PR 建議在 **S1–S5 已認證** 後開啟（S6 插件殼可並行）。  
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
| B4 | 聯繫 ACCEPTED 後僅解鎖**約定欄位**；日誌仍按 SHARED／INTERNAL | 欄位級過濾 |
| B5 | 本組經理可讀本組全員完整明細＋日誌＋VIEW | 200 |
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
| 9 | `contact_name` / `contact_phone` / `contact_email` | 聯繫人／聯繫方式 | 文字 | 可拆三欄 | — | **僅 Owner／本組經理／Admin；同意聯繫後對方可見** |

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

篩選已鎖定。S1 已認證。合約兩條線：**S2.7 來源合約歸檔（客／貨對稱，已鎖定）**、**S2.8 雙方意向後 OpenRouter AI 生成完整成交約（S2-1.1 已鎖定）**。

### S2.7 來源合約歸檔：OCR 存文 ＋ 產 PDF（**五題已鎖定**）

**用途：** 保存對方提供的原始合約（圖／PDF）文字，供對照與匯出；**不是** S2.8 系統合成之雙邊成交約的替代品，兩者並存。

#### 已鎖定決策（2026-12-04 你的回覆）

| # | 決策 |
|---|------|
| 1 | 匯出 PDF **須附貨源／客源規格摘要表**（與正文一併產出） |
| 2 | **`ContactRequest = ACCEPTED` 後，對方可以下載**該來源合約 PDF／正文（在該配對上下文中） |
| 3 | **一筆貨源／客源保留多版合約歷史**（`isCurrent`＋歷史版） |
| 4 | 上傳支援 **圖片或 PDF** |
| 5 | **客源 MVP 對稱**：買方來源合約歸檔與貨源賣方來源合約同等能力 |

#### 模型（對稱 · **R4 升級為多倉位**）

| 實體 | 說明 |
|------|------|
| `SupplyOffer`／`CustomerLead` 1—N **`ContractSlot`** | 多個獨立合約／文件倉位 |
| 每 `ContractSlot` 1—N **`ContractSlotVersion`** | 該倉位版本鏈（`isCurrent`） |
| 欄位 | `title`/`kind`；版本含 `sourceFiles`、`ocrRawText`、`contractBodyText`、`ocrMeta` |
| 匯出 PDF | 現行版 `contractBodyText` ＋ **規格摘要表**（可選） |
| 獨立性 | **倉位之間互不覆蓋**；改一倉位不影響其他 |

#### 下載權限（對齊題 2）

| 角色 | 未聯繫／未同意 | 聯繫已同意（該配對） |
|------|----------------|----------------------|
| Owner／本組經理／Admin | 可管理己方來源合約 | 同左 |
| 配對對方 | **不可** | **可下載**現行（及政策允許的）來源合約 PDF |
| 匹配路人 | 不可 | 不可 |

#### 流程（客／貨相同）

```text
詳情 →「合約與文件」→ 新增／選擇倉位
  → 上傳（圖或 PDF）→ OCR → 可編正文 → 存為該倉位一版
  →「匯出 PDF」＝該倉位現行正文（＋可選規格摘要）
  → 同倉位再上傳＝新版本；其他倉位不變
```

### S2.8 雙方有意向時：生成完整成交合約（**S2-1.1：加入 OpenRouter AI**）

**業務終態（R6）：** 進入**某一貨源的某一 ContractSlot**，以本倉位條款／附件為準，使用者填寫最終買賣雙方資料；AI 協助生成完整草稿；審核後產 PDF 並凍結本倉位 canonical。回簽核對同仓位完成。

#### 何時可出約（R6）

**不依賴**聯繫／意向。有權者（通常 Owner／Admin）在**該貨源倉位**內出約。禁止跨貨源／跨倉位默認混用條款。

#### 輸入給 AI 的材料（Prompt 組裝）

| 輸入 | 來源 | 必填？ |
|------|------|--------|
| 貨源來源合約正文 | S2.7 `contractBodyText`（OCR／手改後） | **優先**；無則**允許降級**（僅結構化＋範本殼），UI 警告「無來源約底稿」 |
| 貨源結構化欄位 | SupplyOffer（設備實配等） | 是 |
| 客源結構化欄位 | CustomerLead（需求範圍等） | 是 |
| 協商／附加細則 | 發起人輸入：`deal.addenda`（**純文字**；特殊付款、交期、驗收、違約補充等）；數量／單價／交割地可留空 | 附加細則可空 |
| 固定範本殼 A | 系統內建章節骨架（甲乙方、必備條款標題） | 是（約束 AI 輸出結構） |

**AI 任務：** 在保留／改寫貨源合約合理條款的前提下，代入本筆買賣雙方與交易條件，併入附加細則，輸出**完整可編輯合約正文**（非僅填空）。

#### 流程（修訂）

```text
確認意向
  → 發起人可填「本筆附加細則／條款」（純文字）
  →「AI 生成成交合約」（伺服器呼叫 OpenRouter；金鑰僅環境變數）
  → 回傳全文 → 寫入 DealContract 草稿（generatedBy=AI）
  → 發起人審核修改（可再按「AI 依補充說明重產」）
  → 確認版本 → 產 PDF（凍結 canonicalBodyText + contentRevisionId）
  → 時間軸：DEAL_CONTRACT / AI_CONTRACT_GENERATED
  → （簽署交回後）上傳回簽件 → **R4 AI 核對** → 人工確認報告
```

#### OpenRouter 技術約束

| 項 | 規定 |
|----|------|
| 金鑰 | `OPENROUTER_API_KEY` 僅伺服器；前端永不暴露（與匹配／OCR 等共用供應商） |
| 模型 | 經 OpenRouter；本功能用 `AI_MODEL_CONTRACT`（可與其他功能不同模型）；Admin 可覆寫 |
| 失敗 | 可改手動貼上／純範本填空；不阻斷 Deal |
| 稽核 | 記錄 model、prompt 雜湊／長度、耗時；**不**把完整 prompt 含 PII 無控輸出到客戶端日誌 |
| 法律 | UI 明示「AI 草稿須人工審核，不構成自動簽約」 |

#### 與先前鎖定的關係

| 原鎖定 | 1.1 後如何理解 |
|--------|----------------|
| 範本 A 固定一式 | **仍要**：作為輸出結構／必備章節約束；AI 在殼內生成與改寫全文 |
| 可留空手填 | 仍可；AI 對空白欄保留佔位或「待雙方確認」 |
| PDF 不附兩邊摘要附錄 | 仍成立；PDF＝AI／人工確定後的**單一完整正文** |
| 草稿編輯人 | **修訂（S7）：** 發起人＋相關本組經理＋Admin 可改／可觸發 AI 重產 |

#### 規則（增補／1.1 小題鎖定）

| ID | 內容 |
|----|------|
| D1–D6 | 同 S2-1.0（意向門檻、留空、無附錄、無電簽等）；草稿編輯人見 S7（發起人＋組長＋Admin） |
| D7 | 範本 A＝結構約束；**正文主力由 OpenRouter AI 生成／改寫**；**MVP 必做** |
| D8 | 優先使用**貨源**來源合約為改寫底稿；買方來源合約可作「參考條款」選用（預設不強制） |
| D9 | AI 輸出須經發起人確認才算正式版；可多版重產 |
| D10 | **無貨源來源約**時允許降級生成（結構化＋範本殼）並警告；不禁止 AI |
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

#### S2.9.3 貨源必填、可缺存檔與「資料不完整」標示（**R2b · 已鎖定方向**）

**產品決策（已定）：**

1. **允許**在部分資料缺失時仍**儲存**貨源（不必等「理想必填」全齊）。  
2. **硬擋儲存**的條件僅限：**基本設備規格**與／或**數量**這類核心欄——**具體欄位清單容後再定**（開碼前補一張「Save Gate 欄位表」即可）。  
3. 已儲存但未達「資料完整」定義的貨源，在**所有展示**（本人列表、匹配摘要、詳情頁標題區、Admin 稽核列表等）必須**列明「資料不完整」**。  
4. AI 錄貨步驟④改為：**硬擋欄**未齊 → 不可確認入庫；其餘缺項 → 可入庫但帶不完整標誌，並繼續顯示「尚缺：…」。

**暫定分層（欄位細節 TBD，實作留配置表 `supplyCompleteness`）：**

| 層 | 行為 | 欄位（**容後定案**；下表僅示意） |
|----|------|----------------------------------|
| **Save Gate（硬擋）** | 缺則**不可儲存** | 示意：數量；基本規格中至少品牌／型號／形態之一組——**以最終定案表為準** |
| **Completeness（完整度）** | 缺則仍可存，但標「資料不完整」 | 示意：標題、現貨／期貨、幣種／付款、內存、網卡、地區、單價、來源約等 |
| **提示 only** | UI 建議補填，不影響標誌亦可 | 長尾欄 |

**資料模型建議：**

- `SupplyOffer.isIncomplete: boolean`（或由規則即時計算 `completenessScore`／`missingFields[]`）  
- 列表／匹配序列化**一律**帶 `isIncomplete`＋可選 `missingFieldLabels[]`（給 UI 徽章）  
- 匹配引擎：**不完整貨源仍可進候選**（MVP）；UI 必須顯示徽章。是否降權 → 容後／第 2 期。

**與 AI 錄貨銜接：** ③④ 顯示缺項；⑤ 僅校驗 Save Gate；通過即可寫庫並寫入不完整狀態。

**觸發時機：** AI 分析後、失焦、按儲存；儲存成功後各展示面讀 `isIncomplete`。

**待決（明確掛起）：** Save Gate 與 Completeness 的**最終欄位名單**——產品／業務另表確認後回寫本節版本號。

#### S2 簽核／修訂紀錄

- **2026-12-04：** 「同意 S2」→ **已認證 S2-1.0**。  
- **2026-12-04：** 要求 OpenRouter AI 介入出約 → **已認證修訂 S2-1.1**（D7–D12）。  
- **2026-12-04：** 團隊新增：REP 不可建貨、AI 錄貨、必填／缺項 → **已認證修訂 S2-1.2**（S2.9）。  
- **2026-12-04：** 鎖定 AI 錄貨流程（語音／貼文→欄位分析→清單核對→補齊必填→確認入庫）→ **S2-1.3**。  
- **2026-12-04：** ① 加入圖像辨識：文字／語音＋規格圖一併給 AI → **S2-1.4**。

---

## S3 — 更新日誌、附件、瀏覽足跡 VIEW

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S3-1.0** |
| 版本 | S3-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1、S2 |
| 來源 | 你回覆「同意 S3」 |

### S3.0 目標

每筆客源／貨源具備地產式**完整時間軸**：欄位變更、跟進、附件、來源合約／成交合約事件、**誰曾瀏覽**；依權限過濾。Deal 相關事件掛在配對上下文（亦可雙寫兩邊主檔摘要）。

### S3.1 事件類型（MVP）

| eventType | 何時 | 可見性預設 |
|-----------|------|------------|
| `CREATED` | 新建客／貨 | INTERNAL |
| `FIELD_CHANGE` | 規格／商務欄變更（含多選／數量運算子） | INTERNAL |
| `STATUS_CHANGE` | 啟停／關閉等 | INTERNAL；可標 SHARED |
| `NOTE` | 人工跟進 | INTERNAL；可 SHARED |
| `ATTACHMENT` | 一般附件 | 同附件可見性 |
| `VIEW` | 詳情成功打開 | **固定 INTERNAL** |
| `SOURCE_CONTRACT` | 來源合約上傳／OCR／新版／匯出 PDF | INTERNAL；聯繫同意後對方可看「有合約／可下載」但不看 VIEW |
| `DEAL_INTENT` | 確認意向 | 雙方可見摘要 |
| `DEAL_CONTRACT` | 生成／更新成交合約草稿或 PDF（含 **AI／OpenRouter** 生成） | 雙方＋經理／Admin |
| `CONTACT_REQUEST` | 聯繫請求狀態變化 | 相關方 |
| `SYSTEM` | 系統自動 | INTERNAL |

### S3.2 寫入硬規則

1. 主檔變更與 timeline **同事務**；禁止只改主檔不寫日誌。  
2. 禁止物理刪除；僅 Admin 可 `voided`。  
3. **VIEW 不刷新**列表「最後跟進日」；NOTE／FIELD_CHANGE／合約事件才刷新 `lastTimelineAt`。  
4. VIEW **30 分鐘去重**窗口內累計次數；Owner 自瀏覽**仍記**（沿用既定建議）。  
5. 附件下載每次重驗權限（含來源合約 PDF、成交 PDF）。

### S3.3 可見性（對齊 S1／S2）

| 讀者 | 時間軸 |
|------|--------|
| Owner／本組經理／Admin | 完整（含 VIEW、INTERNAL 備註、來源合約正文管理） |
| 聯繫已同意之對方 | SHARED／聯繫相關＋**可下載對方來源合約 PDF**（S2.7）；**不含 VIEW**；不含對方 INTERNAL NOTE |
| 意向／成交後雙方 | 另見 DEAL_* 事件與成交草稿／PDF（發起人／相關組長／Admin 可編草稿） |
| 匹配路人／他組 | 不可開時間軸 |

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
| 4 | DEAL／來源合約事件寫入**該客與該貨兩邊**時間軸各一筆摘要（同源 dealId） |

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

產出可實作的匹配引擎規格：客寬鬆／貨具體的**相容語意**、**偏召回**的計分、極少硬過濾、MatchHit 持久化、與 S2.0b **手動可選篩選**分工；意向／出約前另做較嚴校驗。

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
| **C. 出約校驗** | 系統在意向／AI 出約時 | 較嚴：付款／幣種無交集等可**阻擋出約**並提示；但不回溯刪歷史 MatchHit |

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

### S4.7 與篩選、聯繫、出約的銜接

| 環節 | 行為 |
|------|------|
| S2.0b 手動篩選 | **主收窄手段**；多選範疇；不改 MatchHit |
| 發起聯繫 | 有有效 MatchHit 即可（允許部分相符）；UI 可警告分數低／條款無交集 |
| 確認意向／AI 出約 | **較嚴校驗**：付款／幣種無交集等 → 阻擋並提示；範疇以本筆已確認條件為準 |
| 出約材料 | 見 S2.8 |

### S4.8 已鎖定決策（同意 S4＋升級空間）

| # | 鎖定 |
|---|------|
| 1 | 引擎硬過濾**僅 ACTIVE**；品牌／型號／形態等＝**軟計分** |
| 2 | 收窄範疇＝用戶**手動篩選**（S2.0b）；客主檔多選表達多範疇興趣 |
| 3 | 付款／幣種：發現階段**軟**；**出約階段可硬擋** |
| 4 | 最低分 **25**；Admin 可調 |
| 5 | MVP **客↔貨雙向**；列表遮罩完整公司名 |
| 6 | 意向／出約前強制較嚴校驗（與發現層分離） |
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
| 產品文案 | UI 標「AI 參考，非保證」；不自動發起聯繫 |

#### S4 簽核紀錄

- **2026-12-04：** 「同意 S4，但需留給開發者升級空間（如 AI 判斷匹配可能性）」→ **已認證 S4-1.0**（含 S4.10）。

---

## S5 — 聯繫請求、意向與成交合約（**R5：聯繫／意向已取消**）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S5-1.0 → R5 覆蓋** |
| 版本 | S5-1.0（歷史）／**現行見 R5** |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | R5 |
| 來源 | 原鎖定聯繫流程；**R5 取消聯繫／意向**；出約改工作台 |

### S5.0 現行目標（R5）

- **不起用**聯繫請求、意向確認、同意後解鎖 PII。  
- **出約**改走 **R5.3 買賣雙方資料工作台**＋AI 協助；回簽核對仍走 R4。  
- 以下 S5.1–S5.4 為歷史正文，**開碼勿實作**。

### S5.1 聯繫狀態機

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

### S5.2 ACCEPTED 後解鎖

| 解鎖 | 內容 |
|------|------|
| 互見 | 對方**負責人**顯示名、聯絡電話／Email（主檔／UserProfile 之負責人聯絡欄） |
| 主檔 | 商業必要欄（公司名等級可配）；**可下載**對方來源合約 PDF（S2.7） |
| 日誌 | 僅 SHARED／聯繫相關；**不含 VIEW、不含 INTERNAL NOTE** |
| 不自動給 | 私帳、證件、他組無關資料 |

### S5.3 確認意向（DealIntent）

| 項 | 規定 |
|----|------|
| 前提 | `ContactRequest = ACCEPTED` |
| 動作 | 任一方（或經理代）按「確認意向」→ 建立／更新 `DealIntent`（狀態 CONFIRMED） |
| 效果 | 解鎖 S2.8「AI 生成成交合約」；寫 `DEAL_INTENT` 時間軸 |
| 取消 | 可標 CANCELLED（草稿作廢）；不自動 REVOKED 聯繫 |

### S5.4 觸發 AI 出約（銜接 S2.8／S4）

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

### S5.5 通知（MVP）

- 站內通知：新聯繫、同意／拒絕、意向確認、合約草稿就緒  
- Email／WhatsApp：第 2 期  

### S5.6 已鎖定決策（你的回覆）

| # | 鎖定 |
|---|------|
| 1 | 經理**可**代組員回覆聯繫／確認意向（本組） |
| 2 | PENDING 預設 **40 天**逾時 |
| 3 | 同意後解鎖**負責人聯絡**＋來源合約下載（對齊 S2.7） |
| 4 | **確認意向**後才可 AI 出約（不在 ACCEPTED 時靜默出約） |
| 5 | AI 草稿可編者：**發起人＋相關本組經理＋Admin**（S7-0.2 修訂；對方普通 REP 看已確認版／PDF） |
| 6 | MVP 無電簽、無撤回同意（REVOKED 第 2 期） |

#### S5 簽核紀錄

- **2026-12-04：** 題 1–6 如上確認 → **已認證 S5-1.0**。

---

## S6 — 畫面 IA、路由、新專案殼（含建倉）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S6-1.0** |
| 版本 | S6-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1–S5 |
| 來源 | 你回覆「同意 S6」 |
| 修訂 | 0.2→1.0：路徑非重點；OpenRouter＋分功能模型；zh-CN；deals 區；AI env 廣預留 |

### S6.0 目標

鎖定獨立新專案的**資訊架構、模組／畫面、導航、關鍵流程**，以及開工 **T0 建倉**與 **AI 相關環境變數預留**；明確**不**掛入 deco_sys。  
本報告認證完畢後，實作將在**其他倉庫／環境另行開發**——規格以本工作坊＋主報告為準，路徑字面可依新專案慣例調整。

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
| 儀表板 `/` | 全員 | 待處理聯繫、最近匹配、我的意向／合約 |
| 貨源 `…/supplies`、`…/[id]` | 依可見性 | 列表／詳情＋匹配客＋日誌＋來源約／成交入口 |
| 客源 `…/customers`、`…/[id]` | 依可見性 | 對稱 |
| 匹配 `…/matches` | 全員 | 收件匣＋手動篩選（可接 AI 匹配分） |
| 聯繫 `…/contacts` | 全員 | 聯繫收／發件 |
| 成交 `…/deals`、`…/[id]` | 相關方 | 意向／AI 合約草稿／PDF（獨立工作區） |
| 組 `…/team` | 經理 | 本組總覽 |
| 管理 `…/admin` | Admin | 組、字典、重建匹配、**AI 模型／開關**、稽核 |
| 登入等 | — | 新專案自有 Auth |

### S6.3 導航與 i18n

- 一級選單：儀表板｜貨源｜客源｜匹配｜聯繫｜成交｜（經理）組｜（Admin）管理  
- TopNav＋通知紅點  
- **產品 UI 語系（已依你意見修訂）：MVP 以簡體中文（zh-CN）為主**；英文 en 可骨架；繁中不作為 MVP 默認界面  
- 行動版：底欄精簡為貨／客／匹配／聯繫／我的  

### S6.3a 「獨立 `/deals`」是什麼

**成交工作區**：把「確認意向 → 附加細則 → AI 出約 → 草稿／PDF」集中在自己的列表與詳情頁，而不是只能從某筆貨／客詳情裡找入口。

| | 有獨立 `/deals` | 若不做獨立區 |
|--|----------------|--------------|
| 入口 | 頂欄「成交」→ `/deals` 看我相關的意向／合約 | 只能進 `/supplies/[id]` 或 `/customers/[id]` 的「合約」Tab |
| `/deals` | 列表：進行中意向、AI 草稿、已出 PDF | — |
| `/deals/[id]` | 單筆成交：意向狀態、附加細則、生成／編輯合約、下載 PDF | 同上能力塞在客／貨詳情內 |

貨／客詳情仍可保留「合約」入口（深鏈到同一 `dealId`）；**獨立區**是為了跨多筆客貨時，銷售能一處跟進所有成交進度。  

### S6.4 關鍵畫面狀態

1. 客／貨表單：字典動態欄＋多選／數量運算子  
2. 詳情：概要｜匹配｜更新日誌｜合約  
3. 匹配列：分數、「部分相符」、手動篩、要求聯繫  
4. 聯繫：留言、同意／拒絕、同意後**負責人聯絡卡**＋來源約下載  
5. 成交：確認意向 → 附加細則 → AI 生成 → 發起人／組長／Admin 編輯 → PDF  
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

### S6.6 工作預設決策（請同意或改）

| # | 預設 | 狀態 |
|---|------|------|
| 1 | **路徑前綴非重點**（根路徑或 `/trading` 皆可）；以模組地圖為準 | **已鎖定** |
| 2 | MVP UI：**簡體中文（zh-CN）為主**；en 可骨架 | **已鎖定** |
| 3 | 成交獨立 **deals 工作區**（見 S6.3a）；詳情可深鏈 | **已鎖定** |
| 4 | **OpenRouter 統一出口**＋**每功能獨立模型 id**（S6.5a） | **已鎖定** |
| 5 | 倉庫正式名**後補**；報告完成後**另行開發** | **已鎖定** |

#### S6 簽核紀錄

- **2026-12-04：** 「同意 S6」→ **已認證 S6-1.0**。

---

## S7 — 權限／可見性實作與測試矩陣（**R2／R5 覆蓋**）

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 → R5 覆蓋** |
| 版本 | S7-1.1（歷史）／**現行見 R2＋R5** |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | R5 |
| 來源 | 原 S7；**現行權限以文首 R2／R5 為準** |

### S7.0 目標

開碼時「誰能看／誰能改」必須在**伺服器**強制。  
**現行驗收以 TC-R2／TC-R3／TC-R4／R5 為準**；下文含經理／REP／聯繫的 TC 為歷史，勿當實作依據。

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

### S7.2 主檔可見性矩陣（＝守衛準則核心表）

| 資源／動作 | Owner REP | 本組經理 | 他組用戶 | 聯繫已同意對方 | Admin |
|------------|:---------:|:--------:|:--------:|:--------------:|:-----:|
| 匹配遮罩摘要 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 完整明細（含負責人聯絡） | ✓ | ✓ | — | ✓（解鎖後） | ✓ |
| **新建貨源** | **—** | **✓** | — | — | ✓ |
| 新建客源 | ✓ | ✓ | — | — | ✓ |
| 編輯主檔（已有權者） | 客：✓；貨：若非 owner 則 — | 可代本組 | — | — | ✓ |
| 來源合約管理／OCR | ✓ | 本組 | — | 下載現行 PDF | ✓ |
| 完整時間軸＋INTERNAL | ✓ | 本組 | — | — | ✓ |
| VIEW 足跡 | ✓ | 本組 | — | — | ✓ |
| SHARED／聯繫摘要日誌 | ✓ | ✓ | — | ✓ | ✓ |

### S7.3 聯繫／意向／成交

| 動作 | 允許 |
|------|------|
| 發起聯繫 | 有效會員；對遮罩可見之配對 |
| 同意／拒絕／確認意向 | 對方 Owner；**本組經理可代**（S5） |
| 觸發 AI 出約 | 須先 DealIntent；出約前較嚴校驗 |
| **編輯 AI 合約草稿** | **發起人**＋**成交相關客／貨所屬組之經理（組長）**＋**Admin**（你 2026-12-04 修訂） |
| 下載已確認成交 PDF | 相關雙方＋本組經理＋Admin |
| 看對方負責人聯絡 | 僅 ACCEPTED 後（或 Owner／本組經理／Admin） |

> 「本組」＝該成交所涉 `SupplyOffer`／`CustomerLead` 的 owner 所屬組；兩邊經理均可編該筆草稿（Admin 亦然）。對方普通 REP 若非發起人仍不可編。

### S7.4 AI 相關

| 項 | 規則 |
|----|------|
| 金鑰／模型 | 僅伺服器；按功能選 `AI_MODEL_*` |
| 無 key／關閉 | 該 AI 功能不可用或降級；**不**提升資料可見性 |
| AI 匹配分 | 屬摘要層；不因此揭露 PII |

### S7.5 最低測試清單 TC-S7-01..12（完整列出）

| ID | 要測什麼 | 期望結果 |
|----|----------|----------|
| TC-S7-01 | 他組用戶請求某客／貨**完整明細** API | **404**；UI 可彈「無權限或資源不存在」 |
| TC-S7-02 | 任一用戶看匹配摘要 JSON／畫面 | **無**電話、無完整公司名 |
| TC-S7-03 | 本組經理打開組員客／貨詳情與日誌 VIEW | **允許** |
| TC-S7-04 | 聯繫尚未 ACCEPTED 時，對方讀負責人電話／Email | **拒絕／欄位不存在** |
| TC-S7-05 | ACCEPTED 後雙方 | 可見負責人聯絡；可下載對方來源約 PDF |
| TC-S7-06 | ACCEPTED 對方看時間軸 | **無** VIEW 列表、**無** INTERNAL NOTE |
| TC-S7-07 | 無關他組普通 REP 嘗試 PATCH AI 合約草稿 | **拒絕**；發起人／相關組經理／Admin **允許** |
| TC-S7-08 | 未確認意向就呼叫「AI 生成合約」 | **拒絕** |
| TC-S7-09 | 用猜的 attachmentId／PDF URL 下載 | 每次**重驗權限**；無權 → 404 |
| TC-S7-10 | `TradingMembership.isActive=false` 的用戶 | 不可新建客貨、不可發聯繫 |
| TC-S7-11 | Admin 讀他組完整明細 | **允許** |
| TC-S7-12 | 未設置 `OPENROUTER_API_KEY` 時觸發出約 | **降級／友善錯誤**；回應與日誌**不**出現 key |
| TC-S7-13 | `SALES_REP` POST 新建貨源 | **拒絕**；經理／Admin **允許** |
| TC-S7-14 | 貨源缺 Save Gate（基本規格／數量） | **拒絕**；缺完整度欄可存但 `isIncomplete=true`，列表顯示「資料不完整」 |
| TC-S7-15 | AI 錄貨僅回草稿、未確認不落庫 | 庫無新 ACTIVE 貨 |

### S7.6 已鎖定決策（同意 S7＋1.1 修訂）

| # | 鎖定 |
|---|------|
| 1 | API 越權 **404**＋UI **提醒彈窗／Toast** |
| 2 | S7.2–S7.4＝MVP **守衛準則** |
| 3 | TC-S7-01..15＝開碼**最低測試清單**（含建貨／必填／AI 錄貨） |
| 4 | **伺服器強制**權限；前端只輔助 UX |
| 5 | AI 草稿可編：**發起人＋相關本組經理＋Admin** |
| 6 | **新建貨源僅 `SALES_MANAGER`＋`SYS_ADMIN`**（REP 不可） |

#### S7 簽核紀錄

- **2026-12-04：** 「同意 S7」→ **已認證 S7-1.0**（含 S7-0.2 修訂）。  
- **2026-12-04：** 團隊：REP 不可建貨 → **修訂 S7-1.1**（TC-13..15）。

---

## S8 — Admin／經理後台與種子演示

| 欄位 | 值 |
|------|-----|
| 認證狀態 | **已認證 S8-1.0** |
| 版本 | S8-1.0 |
| 日期 | 2026-12-04（Asia/Shanghai） |
| 依賴 | 已認證 S1–S7 |
| 來源 | 你回覆「同意 S8」 |

### S8.0 目標

鎖定 **Admin 後台**、**經理本組頁** 的 MVP 能力，以及開箱 **種子資料／演示帳號**，讓另行開碼後能立刻演示客貨→匹配→聯繫→意向→AI 出約。

### S8.1 Admin（`…/admin`）

| 區塊 | MVP 能力 |
|------|----------|
| 組與會員 | 建組、指派／更換經理、加 REP、暫停／恢復會員；刪 User 僅 Admin |
| 字典 | 品牌／型號／形態／內存／網卡／付款／幣種等選項 CRUD；標記 `isMatchKey` |
| 匹配 | 「重建匹配」按鈕；調整最低分門檻（預設 25） |
| AI／OpenRouter | 顯示各 `AI_MODEL_*` 目前值（來自 env）；可覆寫存 DB 設定表；開關 `AI_*_ENABLED`；**不展示完整 API key**（僅「已配置／未配置」） |
| 稽核 | 最近越權／出約／聯繫狀態變更摘要（可簡） |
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

### S8.4 演示最短路徑（驗收預演）

```text
Admin 種子／字典／AI 設定 → USER-A 建貨（可 AI 錄貨）、USER-B 建客
  → 匹配列表（手動篩選）→ 要求聯繫 → 同意
  → 確認意向 → AI 出約（有 key）或範本降級（無 key）
  → 發起人編草稿 → Admin 看設定與重建匹配
```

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
| 2 | 建貨：Save Gate（欄位**仍待定**）通過可存；其餘缺項標「資料不完整」 |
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
| 4 | 以 R2～R6 為準；Save Gate 欄位名單仍待定 |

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

