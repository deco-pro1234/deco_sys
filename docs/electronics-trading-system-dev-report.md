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
