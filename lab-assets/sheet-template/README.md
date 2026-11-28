# 範本 Google Sheet：「數據」與「報價表」分頁

範本 Sheet 用到的分頁：

| 分頁 | 誰會讀 | 用在 |
|---|---|---|
| **數據** | `Code.gs` | Stage 2–3 每日日報 |
| **報價表** | `Secretary.gs` | Stage 4 商務秘書（報價金額只從這裡算） |
| 日報紀錄 | `Code.gs` 自動建立 | 每天一列：日期、更新時間、更新方式（每日排程／手動寄送／手動更新）、各項數字與漲跌%、秘書待辦數量（新項目自動加欄）；同一天重跑會覆寫那一列 |
| 秘書紀錄 | `Secretary.gs` 自動建立 | 每處理一封信記一列：時間、客戶、意圖、主旨、報價合計、需人工確認、狀態、信件連結 |

> 學員通常不用自己建：講師提供的「建立副本」連結已經包含「數據」「報價表」與程式；兩個「紀錄」分頁第一次執行時自動產生，範本不用先建。這頁是給講師建範本、或想手動重建的人參考。

## 「數據」分頁

第 1 列是標題，之後每列一個追蹤項目。

| 欄 | 內容 | 說明 |
|----|------|------|
| A | 名稱 | 你想在報告看到的名字，例如「USD/TWD」 |
| B | 代碼 | GOOGLEFINANCE 用的代碼 |
| C | 現價 | `=IFERROR(GOOGLEFINANCE(B2,"price"),IFERROR(GOOGLEFINANCE(B2),IF(OR(F2="",LEFT(H2,14)="Google Finance"),"",F2)))`（匯率不接受 `"price"`，改用不帶屬性的寫法；兩種都抓不到、而且 F 欄是備援來的數字時，顯示 F 欄，見下方說明） |
| D | 前一收盤 | `=IFERROR(GOOGLEFINANCE(B2,"closeyest"),"")`（只放 Google 的數字，沒有備援，見下方說明） |
| E | 漲跌幅 % | `=IFERROR(GOOGLEFINANCE(B2,"changepct"),IF(OR(G2="",H2="Google Finance"),"",G2))`（Google 沒給、而且 G 欄不是 Google 的漲跌時，顯示 G 欄） |
| F–I | （程式自動填）實際使用的現價／漲跌%／資料來源／更新時間 | 淺灰底，見下方「程式自動填的欄位」；不用自己建 |
| K–O | （程式自動填）程式內建項目：黃金、美債10年、BTC | 淺灰底，同上 |

> 公式寫在第 2 列，再往下拉到最後一列（第 5 列會自動變成 `B5`、`F5`、`G5`、`H5`）。

### C、E 欄顯示的是「實際用的數字」，來源看 H 欄
- **C 欄（現價）**：Google 抓得到就是 Google 的現價；抓不到（例如日股 `TYO:3350`）時，顯示 F 欄，也就是程式上次改用 Yahoo 備援抓到的現價。**E 欄（漲跌幅）**同理：Google 沒給就顯示 G 欄（例如匯率的漲跌由 Yahoo 補）。
- **數字從哪裡來，看 H 欄**（資料來源），例如「Yahoo Finance 3350.T（Google Finance 查無資料，改用備援）」「Google Finance；漲跌由 Yahoo USDTWD=X 補」。C、E 欄本身看不出來源。
- **上次是 Google 的數字，就不顯示**：公式裡的 `LEFT(H2,14)="Google Finance"`（「Google Finance」剛好 14 個字）是看 H 欄：上次的現價本來就是 Google 給的，這次 Google 抓不到時 C 欄就留空，不會把昨天的 Google 數字當成今天的；程式看到 C 欄空白，會改向 Yahoo 抓（沒有對應的 Yahoo 代碼就寫「查無資料」）。E 欄同理：H 欄是單純的「Google Finance」（上次漲跌是 Google 給的）就留空。
- **備援數字不會卡住**：F、G 欄是程式寫的，C、E 欄只是把它顯示出來。程式每次讀表時，若 C 欄等於 F 欄、而且 H 欄寫的是備援來源，就知道 C 欄是「上次的備援數字」，不會當成 Google 的現價，而是重新向 Yahoo 抓最新的（E、G 欄也一樣，上次是 Yahoo 補的或程式算的漲跌就重新來過）。Google 恢復時 C 欄會和 F 欄不同，程式就改用 Google 的數字。
- **第一次執行前** F、G 欄還是空的，所以 Google 抓不到的列 C、E 欄會先空白；按一次「② 立即寄一封」或「↻ 只更新數字與知識庫」後就會出現數字。
- **D 欄（前一收盤）不顯示備援**：程式沒有把備援的前一收盤寫回表格，而且信裡只用到現價與漲跌幅，所以 D 欄維持只放 Google 的數字，抓不到就空白，這是正常的。
- 不會循環參照：C 欄引用 F、H 欄，E 欄引用 G、H 欄，而 F–H 欄是程式直接寫入的值（不是公式），不會回頭引用 C、E 欄。
- **F–I 是你自己的內容時**（見下方），新公式可能把你的 F、G 欄數字顯示在 C、E 欄。程式讀表時會把「C 欄等於 F 欄」「E 欄等於 G 欄」當成缺資料，不會把你的數字當成 Google 的現價；但表格上看起來會混淆，建議改用舊公式（C `=IFERROR(GOOGLEFINANCE(B2,"price"),GOOGLEFINANCE(B2))`、E `=IFERROR(GOOGLEFINANCE(B2,"changepct"),"")`），或先把 F–I 的內容搬走。

### 舊副本怎麼換成新公式
舊副本的 C 欄是 `=IFERROR(GOOGLEFINANCE(B2,"price"),GOOGLEFINANCE(B2))`（更舊的是 `=GOOGLEFINANCE(B2,"price")`）、E 欄是 `=IFERROR(GOOGLEFINANCE(B2,"changepct"),"")`。**不換也能用**：信裡、F–I 欄的數字都一樣，只是 Google 抓不到的列 C、E 欄會空白。想換的話二選一：

1. **手動**：把上表 C2、E2 的新公式貼到第 2 列，再選取 C2 往下拉到最後一列（E2 也一樣）。你自己改過公式的列請跳過。
2. **自動**：先把 `Code.gs` 換成新版，存檔；在 Apps Script 編輯器上方的函式選單選 `upgradeDataSheetFormulas` →「執行」，結果看編輯器下方的「執行紀錄」（例如「已更新 10 格公式」）。它只會換「和舊預設公式一字不差」的格子（也包含 C 欄是 `…IF(F2="","",F2)))`、E 欄是 `…IF(G2="","",G2))` 的早期版本；你改過的公式、手打的數字都不動），F–I 是你自己的內容時整個不換，重複執行也沒關係。

### 程式自動填的欄位
A–E 是你的公式，程式**只讀不寫**。每次按「② 立即寄一封」「↻ 只更新數字與知識庫」或每日排程跑完，程式把**這次實際用到的數字**寫回「數據」分頁右邊，讓你在表格上就看得到信裡的數字是從哪裡來的：

| 欄 | 標題 | 內容 |
|----|------|------|
| F | 實際使用的現價 | 信裡用的現價（Google 抓得到就是 Google 的；抓不到時是程式改用 Yahoo 備援抓到的，新公式的 C 欄也會顯示它） |
| G | 實際使用的漲跌% | 信裡用的漲跌幅，`1.23` 代表 +1.23% |
| H | 資料來源 | 例如「Google Finance」「Google Finance（漲跌由現價與前一收盤算出）」「Google Finance；漲跌由 Yahoo USDTWD=X 補」「Yahoo Finance 3350.T（Google Finance 查無資料，改用備援）」；兩邊都抓不到就寫「查無資料…」。C、E 欄的公式和程式都靠這一欄分辨 F、G 欄是不是 Google 給的，請不要手改 |
| I | 更新時間 | 這次抓數字的時間（台灣時間），和信件頁尾、「日報紀錄」的更新時間相同 |

K–O 是一塊獨立的小表，標題「程式內建項目（自動更新，請勿手改）」：黃金（`GC=F`）、美債10年（`^TNX`）、BTC 三項不在 A–E 表格裡，由程式另外抓，所以列在這裡（名稱、現價、漲跌%、來源、更新時間）。程式讀項目只看 A–E，這一塊不會被當成追蹤項目。

- **不用自己建標題**：第一次執行時程式自動建立；之後每次整塊覆寫，同一天重跑也只是換成最新的數字。
- **不要手改這兩塊**：改了下次也會被蓋掉。想換追蹤項目，改 A、B 欄（見上表）。
- **Google 抓不到的列**：例如日股 `TYO:3350`，`GOOGLEFINANCE` 抓不到，程式改用 Yahoo 備援；新公式的 C、E 欄會顯示 F、G 欄的備援數字（D 欄空白是正常的），H 欄寫「Yahoo Finance 3350.T（Google Finance 查無資料，改用備援）」。舊公式的 C、D、E 會空白，數字只在 F、G 欄。C、E 欄請保留公式，不要手動填數字。
- **F–I 或 K–O 原本就有你自己的東西**（標題不是程式的、或沒有標題但下面有字）：程式會**整塊跳過、不覆蓋**，只在執行紀錄留一行提醒。想讓程式寫，就把那幾欄的內容搬走（或整欄刪掉），下次執行會自動建立。
- 寫回失敗（例如分頁被保護）不會影響寄信，原因會記在「錯誤紀錄」分頁（在做什麼：「寫回數據分頁」）。

## 為什麼 D、E 欄不用歷史資料公式
`GOOGLEFINANCE(代碼,"close",開始日,結束日)` 這類**歷史資料**只能在試算表畫面上看，Google 規定 Apps Script 讀到的會是 `#N/A`（引用它的儲存格也一樣）。所以 D、E 欄一律用即時屬性 `closeyest`（前一收盤）與 `changepct`（今日漲跌幅 %），程式才讀得到。

- 匯率（`CURRENCY:` 開頭）不提供 `closeyest`／`changepct`，D 欄會是空白，這是正常的：C 欄有現價，漲跌幅由程式向 Yahoo Finance 補（信裡來源欄寫「Google Finance；漲跌由 Yahoo USDTWD=X 補」），新公式的 E 欄會顯示這個漲跌（來自 G 欄）。其他項目有 C、D 兩欄時程式自己算漲跌幅（來源寫「Google Finance（漲跌由現價與前一收盤算出）」）；都拿不到就在信裡寫「查無資料」，不會亂補。
- 匯率在程式裡保留 4 位小數（例如 JPY/TWD 0.2134），其他項目保留 2 位。

## 建議的起始列（代碼需在你的 Sheet 實測，改名後以能出數字為準；查證日期 2026-11-24）
| 名稱 | 代碼 |
|------|------|
| USD/TWD | `CURRENCY:USDTWD` |
| JPY/TWD | `CURRENCY:JPYTWD` |
| EUR/USD | `CURRENCY:EURUSD` |
| S&P 500 | `INDEXSP:.INX` |
| Nasdaq | `INDEXNASDAQ:.IXIC` |
| Dow Jones | `INDEXDJX:.DJI` |
| NVDA | `NVDA` |
| MSFT | `MSFT` |
| 台積電 2330 | `TPE:2330` |
| 聯發科 2454 | `TPE:2454` |
| 台股加權指數 | `TPE:IX0001` |

> ⚠️ 以上代碼為依 Google Finance 命名慣例整理，**尚未在課堂用的範本逐一實測**；課堂前請講師實測並更新此表。

### 代碼查證紀錄（2026-11-24）
- **台股加權指數**：舊代碼 `INDEXTPE:TAIEX` 在彩排時顯示 `#N/A`，Google 財經網站上也已找不到這個代碼。Google 財經的加權指數頁面是 [`IX0001:TPE`](https://www.google.com/finance/quote/IX0001:TPE)，試算表寫成 `TPE:IX0001`（多個中文教學也用這個寫法）。指數類通常沒有 `closeyest`／`changepct` 以外的財務欄位，這是正常的。
- **匯率**：`CURRENCY:USDTWD`、`CURRENCY:JPYTWD`、`CURRENCY:EURUSD` 是一般通用的寫法，Google 財經網站上也有 [USD-TWD](https://www.google.com/finance/quote/USD-TWD)、[JPY-TWD](https://www.google.com/finance/quote/JPY-TWD)、[EUR-USD](https://www.google.com/finance/quote/EUR-USD) 頁面；2026-11-26 實測確認：`GOOGLEFINANCE` 不接受 `CURRENCY:` 代碼加上 `"price"` 屬性（會出現 `#N/A`，錯誤說明是 `parameter 2 value is invalid for the symbol specified`），不帶屬性的 `=GOOGLEFINANCE("CURRENCY:USDTWD")` 才出得來現價。所以 C 欄公式先試 `GOOGLEFINANCE(B2,"price")`、再試 `GOOGLEFINANCE(B2)`：股票照樣用 `"price"`，匯率改用不帶屬性的寫法，C 欄就有數字。匯率的 `closeyest`／`changepct` 還是拿不到，D 欄空白**是正常的**；漲跌幅由程式向 Yahoo 補（見下方「程式備援」），新公式的 E 欄會顯示補到的漲跌。另外請注意代碼中間**不能有斜線**（`USD/TWD` 一定 `#N/A`），也不要多空白。
- **程式備援**：`Code.gs` 讀到匯率或加權指數**有現價、沒有漲跌**時，保留 Google 的現價，只向 Yahoo Finance（`USDTWD=X`／`JPYTWD=X`／`EURUSD=X`、`^TWII`）補前一收盤與漲跌，來源欄寫「Google Finance；漲跌由 Yahoo … 補」。C 欄是 `#N/A`（例如還沒改公式的舊副本）時，現價和漲跌都改抓 Yahoo，來源欄寫「Google Finance 查無資料，改用備援」。其他代碼可加在 `Code.gs` 的 `YAHOO_FALLBACK`。Yahoo 端點是非官方的，備援也失敗時一樣寫「查無資料」，不會亂補數字。
- **日股、港股與台股個股（2026-11-28 實測）**：日股 `TYO:3350`（Metaplanet）在 `GOOGLEFINANCE` 可能什麼都抓不到（C、D、E 欄空白），Yahoo 的 `3350.T` 則查得到。程式會自動把有交易所前綴的代碼換成 Yahoo 代碼去補：`TYO:3350` → `3350.T`、`TPE:2330`／`TPE:0050`／`TPE:00878` → `2330.TW` 等、`TWO:6488` → `6488.TWO`、`HKG:700` → `0700.HK`，不用另外設定。這時信裡、「日報紀錄」與「數據」分頁的 F、G 欄會有數字，新公式的 C、E 欄也會顯示（舊公式的 C 欄是空白，請保留公式），來源（H 欄）寫「Yahoo Finance 3350.T（Google Finance 查無資料，改用備援）」。只有 Google 缺資料時才會去 Yahoo 補，已經抓得到的代碼不受影響。
> 黃金、美債殖利率、BTC 不在 A–E 表格裡：由 `Code.gs` 另外抓取（Google Finance 沒有現貨黃金），每次執行後列在「數據」分頁的 K–O 欄（見上方「程式自動填的欄位」）。
> `GOOGLEFINANCE` 資料可能延遲約 20 分鐘，且只能在 Sheet 儲存格中使用，不能在 Apps Script 內直接呼叫。

## A 欄名稱會變成知識庫的欄位名稱
日報存進 Obsidian 知識庫時，A 欄名稱會轉成 frontmatter 欄位與 `[[連結]]`：括號內文字去掉、空白和符號換成 `_`。
例如「USD/TWD」→ `USD_TWD`、「台積電 2330」→ `台積電_2330`。範例 vault 的 `日報總覽.base` 用的就是這兩個名稱，改名後請一併修改儀表板欄位。

## 「報價表」分頁

`Secretary.gs` 依客戶來信判讀出的品項名稱，到這裡查單價並計算小計、稅與合計。**AI 不會產生任何金額**；查不到的品項會標記「需人工確認」。

| 欄 | 內容 | 說明 |
|----|------|------|
| A | 品項 | 名稱要跟 AI 判讀的結果完全一致（AI 只能從這一欄挑選） |
| B | 單價 | 數字（新台幣，未稅） |
| C | 單位 | 例如「小時」「月」「式」 |
| D | 備註 | 給自己看的，程式不會用 |

範例資料（虛構公司「小島數位工作室」，金額皆為範本）：

| 品項 | 單價 | 單位 | 備註 |
|------|------|------|------|
| 品牌顧問諮詢（小時） | 3000 | 小時 | |
| 官網改版方案 | 120000 | 式 | 含 5 頁版型 |
| 社群貼文代操（月） | 18000 | 月 | 每月 12 篇 |
| 活動攝影（半天） | 8000 | 場 | 4 小時內 |
| 年度維護合約 | 36000 | 年 | |

> 營業稅率在 `Secretary.gs` 的 `TAX_RATE`（預設 5%），請依實際情況調整。
