# 電子零件交易系統 — 詳細開發報告

> **狀態：** 規劃完成，待確認後進入第 1 期實作  
> **日期：** 2026-12-04（Asia/Shanghai）  
> **定位：** 在現有 deco_sys（Next.js + Prisma + PostgreSQL）上新增「電子零件交易」插件模組  
> **文件用途：** 作為開工前的產品／技術共識文件；確認後即可拆 sprint 寫碼

---

## 0. 一句話目標

讓每位銷售員（及下游客戶 Agent）能登錄**貨源（盤源）**與**客源**，系統依**產品規格 + 交易條件**自動配對；配對成功後，貨源所屬人可向客源所屬銷售員發起**聯繫請求**，促成跨組／同組交易，同時用三層角色與組別邊界保護敏感客戶明細。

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

### 1.3 與現有 deco_sys 的關係

現有系統已具備：登入／Session、`isAdmin`、插件開關（`src/lib/plugins.ts`）、Server Actions、Prisma、多語（zh/en）。

**建議：** 以新插件 `trading`（電子交易）掛入，**不重寫**帳本／項目／薪金；共用認證與 UI 殼，獨立資料域與路由。

```text
Browser
  -> App Router (/trading/*)
    -> Server Actions (actions/trading/*)
      -> Prisma (Trading* models)
        -> PostgreSQL
```

---

## 2. 範圍界定

### 2.1 本期要做（In Scope）

1. 三角色：系統管理員、銷售經理（組長）、銷售員  
2. 銷售組（Team）組織結構：經理 → 多名銷售員  
3. 客源／貨源 CRUD，強制記錄 `ownerUserId`（輸入人）  
4. 產品規格維度與交易條件維度（可配置字典）  
5. 新增貨源後自動匹配全庫客源；新增客源後可反向匹配貨源（對稱建議）  
6. 匹配結果清單（遮罩隱私）  
7. 「要求聯繫」工作流：請求 → 對方同意／拒絕 → 必要聯絡資訊解鎖  
8. 管理員：帳號、組別、字典、插件開關、全庫稽核視圖  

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
| 聯繫請求 | `ContactRequest` | 撮合聯絡工作流 |
| 銷售組 | `SalesTeam` | 經理管轄的一組銷售員 |

> 文中「早上」依語境解讀為「銷售員」筆誤；若另有「早班／班次」意義，請於確認清單中更正。

---

## 3. 角色與權限

### 3.1 角色定義

| 角色代碼 | 顯示名 | 說明 |
|----------|--------|------|
| `SYS_ADMIN` | 系統管理員 | 全系統設定、所有組、所有資料（含稽核）；可模擬唯讀視圖 |
| `SALES_MANAGER` | 銷售經理／組長 | 僅能管理**自己組**的銷售員帳號狀態與組內業績／資料總覽；不可看他組銷售員明細 |
| `SALES_REP` | 銷售員 | 登錄／維護自己的客源與貨源；看匹配；發起／回覆聯繫請求 |

> 與現有 `User.isAdmin` 對齊：`SYS_ADMIN` ⇔ `isAdmin === true`；交易角色另存欄位 `tradingRole`（或獨立 `TradingMembership`），避免污染帳本權限。

### 3.2 組別邊界（核心規則）

1. 每位銷售員最多屬於 **一個** `SalesTeam`（MVP 簡化；後期可多組再擴）。  
2. 每位組最多 **一名** 主經理（可選副理，第 2 期）。  
3. **經理不可**讀取他組銷售員的：完整客源聯絡、完整貨源供應商聯絡、組內人事細節。  
4. **匹配清單**對所有登入交易用戶可見的是「可撮合摘要」，不是完整 PII。  
5. 完整聯絡資訊僅在：自己是 owner、或自己是該組經理且對象在組內、或 `ContactRequest` 已同意、或 `SYS_ADMIN`。

### 3.3 權限矩陣（MVP）

| 能力 | 銷售員 | 本組經理 | 他組經理 | 系統管理員 |
|------|:------:|:--------:|:--------:|:----------:|
| 新增／編輯自己的客源、貨源 | ✓ | ✓ | ✓ | ✓ |
| 查看自己資料完整明細 | ✓ | ✓ | ✓ | ✓ |
| 查看本組成員資料完整明細 | — | ✓ | — | ✓ |
| 查看他組成員資料完整明細 | — | — | — | ✓ |
| 看全系統匹配摘要（遮罩） | ✓ | ✓ | ✓ | ✓ |
| 發起聯繫請求 | ✓ | ✓ | ✓ | ✓ |
| 同意／拒絕指向自己客／貨的請求 | ✓ | ✓（可代組員） | — | ✓ |
| 建立／調整銷售組、指派成員 | — | 僅本組名稱等輕量 | — | ✓ |
| 停用／重置組內帳號 | — | 建議僅「申請」；正式停用由 Admin | — | ✓ |
| 維護規格／交易條件字典 | — | 唯讀建議 | — | ✓ |
| 插件開關、系統設定 | — | — | — | ✓ |

**建議決策（需產品確認）：**  
經理對組員帳號是「直接停用」還是「向 Admin 提申請」？報告預設：**經理可設組內狀態為暫停交易登錄；刪除帳號僅 Admin**。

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

- 雙方互見：對方角色顯示名、工作聯絡方式（系統內預留聯絡欄或 UserProfile.contactPhone/Email）  
- 客源／貨源的**商業必要欄位**（公司名可選遮罩等級見 §5.4）  
- **不**自動揭露：個人證件、私帳、他組無關資料  

### 4.4 通知（MVP）

- 站內通知表 `TradingNotification` + 頂欄紅點  
- Email（可複用 Resend）可選  
- WhatsApp 推播列後期  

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
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  owner User @relation(...)
  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([teamId])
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
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  owner User @relation(...)
  @@index([status, updatedAt])
  @@index([ownerUserId])
  @@index([teamId])
}
```

**為何 `specValues` 先用 Json：**  
電子零件屬性多變；MVP 用字典定義 + JSON 值，匹配引擎讀 `isMatchKey` 屬性比對。若查詢效能不足，第 2 期再拆 `LeadSpecValue(leadId, attrKey, valueNormalized)` 並加 GIN／B-tree 索引。

### 5.4 匹配與聯繫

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

### 5.5 可見性分層（欄位級）

| 欄位群 | 公開匹配摘要 | Owner／本組經理 | 聯繫已同意雙方 | Admin |
|--------|:------------:|:---------------:|:--------------:|:-----:|
| title、類別、關鍵規格、數量區間、幣種、交易條件交集 | ✓ | ✓ | ✓ | ✓ |
| 公司／供應商名 | 遮罩或僅首字 | ✓ | ✓（可配置） | ✓ |
| 聯絡人／電話／Email | — | ✓ | ✓ | ✓ |
| 內部備註 note | — | ✓ | —（預設） | ✓ |
| 所屬銷售員顯示名 | ✓ | ✓ | ✓ | ✓ |
| 所屬組名 | 可選 | ✓ | ✓ | ✓ |

---

## 6. 匹配引擎設計

### 6.1 設計原則

- **可解釋：** 每筆 MatchHit 帶 `scoreBreakdown`，UI 顯示「為何匹配」。  
- **可配置：** 哪些屬性必匹配、哪些加分，由字典 `isMatchKey` + 權重表控制。  
- **同步優先：** 單筆新增／更新時同步計算；全量重算用背景 job（可先 Admin 手動「重建匹配」）。  

### 6.2 建議計分（MVP 權重，可調）

| 維度 | 權重 | 規則 |
|------|------|------|
| 硬過濾：交易條件 | — | 交集為空 → **直接不進清單** |
| 硬過濾：狀態 ACTIVE | — | 非 ACTIVE 不匹配 |
| Part Number / 主鍵規格 exact | 40 | 正規化後完全相同 |
| 類別／封裝／品牌等 | 25 | 全等或同義詞表 |
| 數量區間重疊 | 15 | 區間有交集加分；無交集可降權或硬過濾（可配置） |
| 交期／價格相容 | 10 | 軟性加分 |
| 同組加成（可選） | 5 | 同組優先但不獨佔 |
| 資料新鮮度 | 5 | 最近更新略加分 |

**最低分門檻：** 例如 `score >= 40` 才寫入 MatchHit，避免噪音。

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
| `src/app/actions/trading/*.ts` | Server Actions 入口 |

---

## 7. 產品資訊架構（IA）與畫面

### 7.1 路由（建議）

| 路由 | 誰用 | 內容 |
|------|------|------|
| `/trading` | 全員 | 儀表板：我的待處理聯繫、最近匹配 |
| `/trading/supplies` | 全員 | 我的貨源列表＋新增 |
| `/trading/supplies/[id]` | 依可見性 | 詳情＋匹配客源清單 |
| `/trading/customers` | 全員 | 我的客源列表＋新增 |
| `/trading/customers/[id]` | 依可見性 | 詳情＋匹配貨源 |
| `/trading/matches` | 全員 | 跨資料的匹配收件匣（可選） |
| `/trading/contacts` | 全員 | 聯繫請求收／發件 |
| `/trading/team` | 經理 | 本組成員與組內總覽 |
| `/admin/trading` | Admin | 組、字典、重建匹配、稽核 |

### 7.2 導航整合

- 於 `src/lib/plugins.ts` 新增 `PluginId = 'trading'`  
- TopNav 增加「電子交易」；旗標 `plugin.trading`  
- i18n 鍵同步 zh／en  

### 7.3 關鍵 UI 狀態

1. **新增貨源表單：** 規格動態欄位（依 SpecCategory）＋交易條件多選  
2. **匹配結果列：** 分數 Pill、條件交集、遮罩公司名、「要求聯繫」  
3. **聯繫對話：** 留言、同意／拒絕、同意後顯示聯絡卡  
4. **經理組頁：** 成員列表、組內客／貨數量統計（**不含**他組 drill-down）  

---

## 8. 技術方案（貼合現庫）

| 項目 | 選擇 | 理由 |
|------|------|------|
| 框架 | 現有 Next.js App Router | 與帳本同倉，共享 Session |
| 寫入路徑 | Server Actions | 與現有 `actions/*` 一致 |
| DB | PostgreSQL + Prisma | 已有 |
| 認證 | 現有 JWT／cookie Session | 擴充 session 可選帶 `tradingRole`／`teamId` |
| 插件 | `trading` flag | 可獨立開關不影響帳本 |
| 測試 | 先以 matchEngine 純函式單元測試 | 業務核心可無 DB 測 |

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
- 稽核日誌：誰在何時查看了解鎖後的聯絡資訊（第 1 期末或第 2 期）  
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

**MVP 成功標準：**  
銷售員 A 登錄一筆貨源後，能在 3 秒內看到系統內匹配客源列表；對 B 的客源發請求，B 同意後雙方互見聯絡方式；C（他組經理）無法打開 B 的客源完整明細。

### 第 2 期 — 強化撮合

- 客→貨對稱 UI  
- 規格正規化表、同義詞、單位換算  
- Email／WhatsApp 通知  
- 匹配重算 job、stale 標記  
- 稽核誰看過解鎖聯絡  
- OCR／貼上規格文字半自動填表  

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

### 10.2 規格類別示例（可再調）

- 半導體：Part Number、品牌、封裝、速度等級、溫級  
- 被動元件：Part Number、容值／阻值、精度、封裝、電壓  
- 連接器：系列、Pin 數、鍍層  

MVP 可先只上「通用電子料」一類：`partNumber`（必填、主匹配鍵）、`brand`、`package`、`category`。

---

## 11. 風險與緩解

| 風險 | 影響 | 緩解 |
|------|------|------|
| 規格自由文字導致匹配差 | 撮合無用 | 主鍵必填 Part No；字典約束；顯示「低信心」 |
| 隱私爭議（匹配暴露太多） | 信任崩壞 | 預設強遮罩；同意後才揭；稽核 |
| 全表掃描效能 | 資料量大時變慢 | MatchHit 物化；後期屬性倒排索引 |
| 角色與現有 isAdmin 混亂 | 權限洞 | `requireTradingContext` 單一入口；文件化 |
| 經理越權他組 | 合規 | 整合測試覆蓋「他組 403」 |

---

## 12. 待你確認的決策清單（開工前打勾）

1. **部署形態：** 確認作為 deco_sys 插件 `trading`（推薦），或獨立新倉庫？  
2. **經理停用組員：** 直接暫停 vs 僅申請？  
3. **公司名在匹配列表：** 完全遮罩 / 顯示首尾 / 顯示全名？  
4. **匹配方向：** 第 1 期是否必須「客找貨」對稱？  
5. **數量無交集：** 硬排除還是降分仍顯示？  
6. **一人多組：** MVP 是否堅持一人一組？  
7. **語言：** 介面是否需與現有一樣 zh/en 雙語同步上線？  
8. **初始字典：** 先通用一類，還是一次上半導體＋被動？  
9. **下游 Agent：** 是否需要「外部 Agent API／服務帳」在第 1 期，或僅內部銷售帳？  
10. **成交後是否進帳本：** 第 1 期不做，是否接受？  

---

## 13. 建議立刻開工的任務拆解（第 0～1 期）

| 序 | 任務 | 產出 |
|----|------|------|
| T1 | Prisma：SalesTeam／Membership／Lead／Offer／Match／Contact + migration | schema 可 migrate |
| T2 | `plugins.ts` 加 trading；TopNav／i18n | 選單可見 |
| T3 | `permissions.ts` + `visibility.ts` + 單元測試 | 他組 403 有測 |
| T4 | Admin：組與成員、字典種子 | 可建兩個組做演示 |
| T5 | 客／貨 CRUD 頁 | 銷售員可登錄 |
| T6 | `matchEngine` + 寫入 MatchHit | 新增貨源後出清單 |
| T7 | ContactRequest 流 + 通知 | 同意後互見聯絡 |
| T8 | 經理 `/trading/team` | 本組總覽 |
| T9 | 演示腳本／種子用戶 | A/B/C 三角色走通 MVP 成功標準 |

---

## 14. 結論與下一步

本報告把「三角色組別隔離 + 客貨歸屬 + 規格／條件匹配 + 聯繫請求解鎖」收斂成可實作的插件方案，並對齊現有 deco_sys 技術棧。

**建議下一步：**  
請就 §12 決策清單回覆（可簡答 1～10）；確認後直接從 **T1 Prisma + T2 插件殼** 開第 1 期實作 PR。

---

## 附錄 A — 用戶故事速查

1. 作為銷售員，我登錄新盤源後，想立刻看到全系統可能匹配的客源摘要。  
2. 作為銷售員，我想向客源所屬同事要求聯繫，以便共同促成交易。  
3. 作為客源所屬銷售員，我可以同意或拒絕聯繫，並在同意後交換工作聯絡方式。  
4. 作為銷售經理，我只能查看本組銷售員的客／貨明細與進度，看不到他組明細。  
5. 作為系統管理員，我能配置組別、字典，並處理帳號與異常稽核。  

## 附錄 B — API／Action 清單（草案）

- `createSupplyOffer` / `updateSupplyOffer` / `listMySupplyOffers` / `getSupplyOffer`  
- `createCustomerLead` / `updateCustomerLead` / `listMyCustomerLeads` / `getCustomerLead`  
- `listMatchesForSupply` / `listMatchesForCustomer`  
- `createContactRequest` / `respondContactRequest` / `listContactRequests`  
- `adminUpsertSalesTeam` / `adminAssignMember` / `adminUpsertTradeTerm` / `adminUpsertSpec*`  
- `managerListTeamOverview`  
- `rebuildMatchesForOffer`（Admin／系統）  
