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
