# 講師備課：程式導讀與學員 FAQ

> 程式：`../../lab-assets/apps-script/`（`Code.gs`、`Secretary.gs`、`Vault.gs`、`Templates.gs`、`appsscript.json`）
> 分頁格式：`../../lab-assets/sheet-template/README.md`
> 行號依據：branch `docs/code-walkthrough-faq`（main `cb420ff` 加上純註解補強，以及「寄送時間可設定（`REPORT_HOUR`）、↻ 只更新、日報紀錄更新時間、星期改中文」的改動）。程式更新後行號會位移，請以函式名稱搜尋（編輯器 `Ctrl+F`）為準。
> 撰寫日期：2026-11-26

學員只用試算表上方的選單，**不需要看程式**。這份是給講師的：好奇的學員追問「這段程式在做什麼」「改了會怎樣」時，有東西可以對照著講。
口白原則和其他教案一樣：**先講比喻，再指給他看那一行**，不要逐行解釋語法。

## 目錄

- [一張圖看懂程式](#一張圖看懂程式)
  - [檔案地圖](#檔案地圖)
  - [呼叫關係圖（選單 → 函式）](#呼叫關係圖選單--函式)
- [逐檔導讀](#逐檔導讀)
  - [Code.gs：總店長](#codegs總店長)
  - [Secretary.gs：實習秘書](#secretarygs實習秘書)
  - [Templates.gs：印刷廠的版型](#templatesgs印刷廠的版型)
  - [Vault.gs：檔案櫃管理員](#vaultgs檔案櫃管理員)
  - [appsscript.json：員工證](#appsscriptjson員工證)
  - [七道安全機制對照表](#七道安全機制對照表)
- [怎麼示範給學員看（不用懂程式）](#怎麼示範給學員看不用懂程式)
- [FAQ](#faq)
  - [安全與隱私](#安全與隱私)
  - [費用與額度](#費用與額度)
  - [這段程式在做什麼](#這段程式在做什麼)
  - [改了會怎樣](#改了會怎樣)
  - [出錯了](#出錯了)
  - [版本與更新](#版本與更新)
- [學員追問時的界線](#學員追問時的界線)
- [尚未驗證（以官方文件為準）](#尚未驗證以官方文件為準)

---

## 一張圖看懂程式

### 檔案地圖

在 Apps Script 裡，所有 `.gs` 檔案其實是**同一個程式**：A 檔可以直接用 B 檔的函式和設定，分成幾個檔案只是為了好找。

| 檔案 | 約幾行 | 比喻 | 負責什麼 | 學員會碰到的地方 |
|---|---|---|---|---|
| `Code.gs` | 1050 | 總店長 | 選單、一鍵設定、今日總覽（抓數字 → AI 整理 → 寄信 → 記錄）、錯誤處理、所有共用小工具 | 選單 ①②↻③④🎨、「日報紀錄」「錯誤紀錄」分頁 |
| `Secretary.gs` | 560 | 實習秘書 | 讀「AI秘書」標籤的信 → 判讀 → 依報價表算錢 → 建立 Gmail **草稿** → 換標籤、記「秘書紀錄」 | 選單 ⑤⑥⑦、Gmail 草稿、「秘書紀錄」分頁 |
| `Templates.gs` | 216 | 印刷廠的版型 | 今日總覽的三種信件版面（精簡／完整／表格），只排版、不產生數字 | 🎨 選擇信件版面、樣張 |
| `Vault.gs` | 200 | 檔案櫃管理員 | 在雲端硬碟建立 `FinLab-Vault` 與起始檔，把日報、報價單寫成 Markdown | 雲端硬碟的 `FinLab-Vault`、Obsidian |
| `appsscript.json` | 16 | 員工證 | 時區（Asia/Taipei）、執行環境（V8）、需要哪些權限 | 授權畫面列出的權限 |

另外有三份「提示詞」是寫在程式裡的常數，和 repo 的文字檔同步（修改要兩邊一起改）：

| 程式裡的常數 | 對應檔案 | 用途 |
|---|---|---|
| `PROMPT_TEMPLATE`（`Code.gs:87`） | `lab-assets/prompts/03-stage2-ai-summary.txt` | 日報摘要 |
| `TRIAGE_PROMPT`（`Secretary.gs:47`） | `lab-assets/prompts/04-secretary-triage.txt` | 判讀來信 |
| `REPLY_PROMPT`（`Secretary.gs:95`） | `lab-assets/prompts/05-reply-draft.txt` | 寫回覆草稿 |

### 呼叫關係圖（選單 → 函式）

選單上每一項，背後都對應一個函式名稱（`Code.gs:119-140` 的 `onOpen`）。

```mermaid
flowchart LR
  open["onOpen<br/>📰 我的 AI 助理 選單"]

  open --> w["① setupWizard"]
  open --> now["② menuSendNow"]
  open --> ref["↻ menuRefreshNow"]
  open --> choose["🎨 menuChooseTemplate"]
  open --> samples["🎨 menuSendSamples"]
  open --> en["③ menuEnableDaily"]
  open --> dis["④ menuDisableDaily"]
  open --> sp["⑤ menuProcessSecretary"]
  open --> se["⑥ menuEnableSecretary"]
  open --> sd["⑦ menuDisableSecretary"]

  w --> ws["setupWizardSteps_<br/>收 key、存指令碼屬性"]
  ws -->|"AI 開啟才做"| test["callAi_（測試 OK）"]
  ws --> vault["setupVault_<br/>建 FinLab-Vault"]

  now -->|"寄信"| pipe["runDailyPipeline_<br/>sendMail 旗標"]
  ref -->|"不寄信"| pipe
  en --> trig["setupDailyTrigger<br/>每天 REPORT_HOUR 點<br/>（沒設＝TRIGGER_HOUR 7 點）"]
  trig -.->|"每天自動"| daily["sendDailyReport(e)"]
  daily -->|"寄信"| pipe
  dis --> rm["removeTriggers_"]
  choose --> prop["指令碼屬性 REPORT_TEMPLATE"]
  samples --> ctx

  pipe --> ctx["buildBriefingContext_"]
  pipe -->|"sendMail 才做"| render["renderBriefing_<br/>（Templates.gs）"]
  pipe -->|"sendMail 才做"| mail["MailApp.sendEmail<br/>寄給自己"]
  pipe --> log["appendDailyLog_<br/>日報紀錄（含更新時間、更新方式）"]
  pipe --> md["writeVaultFile_<br/>日報 .md（含 updated、trigger）"]

  sp --> sec["processSecretaryMail"]
  se --> htrig["每小時觸發器"]
  htrig -.->|"每小時自動"| sec
  sd --> rm
```

今日總覽和秘書兩條主流程的內部：

```mermaid
flowchart TD
  subgraph 今日總覽["runDailyPipeline_（Code.gs；②、↻、每日排程共用）"]
    c1["readSheetItems_<br/>讀「數據」分頁"] -->|"缺現價或缺漲跌<br/>（匯率 D、E 欄空白）"| c2["sheetFallback_<br/>向 Yahoo 補"]
    c3["fetchYahooItems_<br/>黃金、美債"]
    c4["fetchBitcoin_<br/>CoinGecko → Yahoo"]
    c1 & c2 & c3 & c4 --> c5["buildAiSummary_"]
    c5 -->|"AI 關閉"| c6["AI_OFF_SUMMARY<br/>0 次 AI 呼叫"]
    c5 -->|"AI 開啟"| c7["callAi_ → callOpenRouterOnce_<br/>主要模型 → 備用模型"]
    c7 --> c8["ensureFxLines_ 補匯率行<br/>checkSummaryNumbers_ 對數字"]
    c9["getSecretaryStatus_<br/>秘書待辦"]
  end

  subgraph 秘書["processSecretaryMail（Secretary.gs）"]
    s0{"isAiEnabled_?"} -->|"否"| s00["直接結束<br/>不讀信、不改標籤"]
    s0 -->|"是"| s1["readPriceList_<br/>讀「報價表」"]
    s1 --> s2{"hasAiDraft_?<br/>已有草稿"}
    s2 -->|"有"| s3["略過，移到已處理"]
    s2 -->|"沒有"| s4["triageEmail_ → normalizeTriage_<br/>AI 判讀"]
    s4 -->|"詢價"| s5["buildQuote_<br/>金額只從報價表算"]
    s4 --> s6["draftReply_ → fixEmptyChecks_<br/>→ stripQuoteMentions_ → flagAmounts_"]
    s5 & s6 --> s7["createDraftReply<br/>只建草稿"]
    s4 -.->|"出錯（429、逾時…）"| s8["貼「AI秘書/需人工」"]
  end
```

---

## 逐檔導讀

> ⚠️ 2026-11-26：分支 `feat/richer-vault`（更豐富的知識庫與秘書狀態）合併後，`Code.gs`、`Secretary.gs`、`Vault.gs`、`Templates.gs` 的行號會位移，下面各表的行號以合併前為準；新行為與新函式見「[版本與更新](#版本與更新)」的 Q42～Q54（只寫函式名稱，不寫行號）。

每個檔案先給「讀程式的順序」（從哪裡開始看最快懂），再列重點函式：**做什麼、輸入／輸出、安全機制在哪一行**。

### Code.gs：總店長

**比喻**：一家早餐店的店長。
- 最上面的設定區是「店規」：幾點開店（`TRIGGER_HOUR`，不改程式也能用指令碼屬性 `REPORT_HOUR` 換時間）、跟哪家廠商叫貨（模型名稱）。
- `onOpen` 是掛在門口的**菜單**，客人（學員）只點菜單，不進廚房。
- 數字是**進貨**：Google Finance、Yahoo、CoinGecko 都是市場，店長自己去進貨。
- AI 只是**擺盤師傅**：把進好的食材排好看，不准自己變出食材。
- `checkSummaryNumbers_` 是**出菜前對單**：盤子上出現單子沒有的東西，就貼一張「⚠️ 請核對」。

**讀程式的順序**

1. `Code.gs:1-30` 檔頭：整個流程與指令碼屬性清單，一段話看完全貌。
2. `Code.gs:32-56` 設定區：學員唯一可能想改的地方（模型、幾點寄、分頁名稱）。
3. `Code.gs:119-140` `onOpen`：選單長什麼樣、每一項叫哪個函式。
4. `Code.gs:311-349` `sendDailyReport`／`runDailyPipeline_`：今日總覽的五個步驟；② 寄送、↻ 只更新、每日排程都走這一條，只差要不要寄信。
5. `Code.gs:352-385` `buildBriefingContext_`：資料從哪裡來。
6. `Code.gs:614-639` `isAiEnabled_`／`buildAiSummary_`：AI 開關與退場機制。
7. 想深入再看 `callAi_`（`Code.gs:754`）與錯誤翻譯 `openRouterHttpError_`（`Code.gs:846`）。

**重點函式**

| 函式 | 做什麼 | 輸入 → 輸出 | 安全機制 |
|---|---|---|---|
| `onOpen`（`Code.gs:119`） | 打開試算表時自動加上選單 | 無 → 選單 | 學員只透過選單操作，不必進編輯器 |
| `setupWizard`／`setupWizardSteps_`（`Code.gs:144`、`151`） | 收 OpenRouter key、決定 AI 開或關、先測試新 key 再存（貼錯不蓋掉舊 key）、建立知識庫 | 對話框輸入的 key → 指令碼屬性 `OPENROUTER_API_KEY`、`AI_ENABLED`，雲端硬碟 `FinLab-Vault` | 先 `requireAllScopes` 一次補齊授權（`Code.gs:146`）；貼錯格式的內容**不會顯示也不會存**（`Code.gs:164-169`）；key 只存在指令碼屬性（`Code.gs:172`）；key 留空就設 `AI_ENABLED=false`（`Code.gs:177-178`），AI 關閉時不測試、不呼叫（`Code.gs:181-182`） |
| `sendDailyReport`（`Code.gs:315`） | 觸發器每天執行的就是它 | 觸發器傳入的事件 `e` → 交給 `runDailyPipeline_` 寄信 | 有 `e` 記成「每日排程」，在編輯器直接按執行（沒有 `e`）記成「手動寄送」（`Code.gs:316`） |
| `runDailyPipeline_`（`Code.gs:325`） | 今日總覽主流程，② ↻ 與排程共用 | `{ sendMail, runBy }` → 寄信（`sendMail` 為 true 才寄）、日報紀錄一列、日報 `.md` 一份 | 只用 `MailApp` 寄到 `REPORT_TO`（沒設就是自己，`Code.gs:329`、`985-987`）；記錄或存檔失敗不影響寄信，原因交給選單對話框照實顯示，也記進「錯誤紀錄」分頁（每日排程沒有對話框，要看這裡）（`Code.gs:332-347`） |
| `menuRefreshNow`（`Code.gs:223`） | 選單 ↻：只更新數字與知識庫 | 無 → 日報紀錄、日報 `.md`、對話框 | `sendMail: false`，**0 封信**；對話框第一行看結果決定：都成功「已更新 ✅」、一項失敗「⚠️ 部分完成」、兩項都失敗「⚠️ 沒有更新成功」（`savedHeadline_`，`Code.gs:235`）；AI 開著時一樣會產生摘要（1～2 次免費額度），AI 關閉就 0 次 |
| `buildBriefingContext_`（`Code.gs:352`） | 收集財經數字、AI 摘要、秘書待辦 | 更新方式 → `{ dateStr, isoDate, updatedAt, updatedIso, runBy, data, summary, secretary, sheetUrl }` | 「美股最近收盤日」由程式算（`Code.gs:358`），不讓 AI 推算日期；星期幾用 `zhWeekday_` 對照中文（`Code.gs:354`） |
| `appendDailyLog_`／`dailyLogRow_`（`Code.gs:399`、`426`） | 「日報紀錄」一天一列 | ctx → 一列（日期、更新時間、更新方式、各項數字） | 同一天重跑覆寫同一列；舊表缺的欄位自動加在最右邊；「更新時間」存成文字，不會被改格式（`Code.gs:420-422`） |
| `readSheetItems_`（`Code.gs:449`） | 讀「數據」分頁 A～E 欄 | 分頁 → 項目清單（名稱、代碼、現價、前一收盤、漲跌%） | 儲存格不是數字（`#N/A`、空白）就當「查無資料」（`numOrNull_`，`Code.gs:995-997`）；漲跌只在有現價和前一收盤時才自己算（`Code.gs:462`）；缺現價或缺漲跌才交給 `sheetFallback_`，股票 D、E 欄有值就不會多抓 Yahoo（`Code.gs:465`） |
| `yahooSymbolFor_`／`sheetFallback_`（`Code.gs:470`、`481`） | 「數據」分頁缺數字時向 Yahoo 補 | 一個項目 → 補好數字的項目，或原樣（查無資料） | **Yahoo 備援**：匯率 `CURRENCY:USDTWD` 自動換成 `USDTWD=X`、加權指數用 `YAHOO_FALLBACK`（`Code.gs:470-474`、`81-84`）；**有現價只缺漲跌**（新範本的匯率）就保留 Google 現價、只補前一收盤與漲跌，來源寫「Google Finance；漲跌由 Yahoo … 補」，Yahoo 前一日收盤缺資料就寫「漲跌查無資料」（`Code.gs:487-492`）；C 欄 `#N/A` 才整列改用 Yahoo，來源寫「改用備援」（`Code.gs:493-494`）；Yahoo 也失敗就維持查無資料、不丟錯（`Code.gs:495-500`） |
| `fetchBitcoin_`／`fetchCoinGeckoBtc_`（`Code.gs:767`、`787`） | 抓 BTC：CoinGecko，失敗重試，再不行改 Yahoo `BTC-USD` | 無 → 一個 BTC 項目 | 錯誤碼只寫執行紀錄，不放進給 AI 的資料（`Code.gs:754-758` 註解），避免摘要把「429」當成數字；名稱固定是 `BTC_NAME`「Bitcoin BTC/USD」，換來源也不變（標的筆記標題、日報連結、走勢圖才不會混用）；漲跌的基準寫在「資料來源」欄：CoinGecko 是「漲跌為過去 24 小時」，Yahoo 備援是「漲跌為與前一 UTC 日收盤相比」，因為 Yahoo 的日 K 在 UTC 00:00 切日（`Code.gs:759-763`）；舊版寫在名稱裡的基準（`BTC_LEGACY_NAMES`），下次 ② 或 ↻ 時由 `Vault.gs` 改回固定名稱，你改過的標題不動 |
| `fetchYahooItems_`／`fetchYahooQuote_`（`Code.gs:556`、`581`） | 黃金期貨、美債殖利率，以及匯率、BTC 的 Yahoo 備援；Yahoo 日 K | 代碼 → `{ price, prevClose, changePct }` | **只跟緊接在前的那一根日 K 比**：前一天收盤是 null（2026-11-26 實測 BTC-USD）或隔太久（超過 `YAHOO_MAX_GAP_DAYS` 4 天）就回傳漲跌 null，不拿更早一天來比（`Code.gs:595-606`）；股票週一的前一根就是週五；完全沒有數字才丟「資料不足」，由呼叫端寫「查無資料」（`Code.gs:592`） |
| `isAiEnabled_`（`Code.gs:614`） | AI 開關 | 指令碼屬性 → true／false | `AI_ENABLED` 是 false／off／0／no 就關；沒設時「有 key 才開」（`Code.gs:615-617`） |
| `buildAiSummary_`（`Code.gs:625`） | 產生摘要文字 | 日期、數據 → 摘要字串 | **AI 關閉 = 0 次呼叫**：第一行就 `return AI_OFF_SUMMARY`（`Code.gs:626`）；AI 失敗退回原始數據、信照寄（`Code.gs:635-638`）；**數字核對**：摘要裡出現原始數據沒有的數字就加 ⚠️（`Code.gs:629-633`） |
| `ensureFxLines_`（`Code.gs:704`） | AI 漏寫的匯率由程式補一行 | 摘要、數據 → 補好的摘要 | 補上的那一行數字直接取自原始數據（`fxLine_`，`Code.gs:667`），不再問 AI |
| `checkSummaryNumbers_`（`Code.gs:724`） | 找出摘要裡「原始數據沒有」的數字 | 摘要、數據 → 可疑數字清單 | 允許的數字只有：現價、前一收盤、漲跌幅（含四捨五入）、名稱代碼裡的數字、日期（`Code.gs:725-738`） |
| `callAi_`（`Code.gs:754`） | 呼叫 AI：主要模型失敗換備用模型 | 提示詞 → AI 回覆文字 | 再檢查一次 AI 開關（`Code.gs:757-760`）；key 無效或每日額度用完就不換模型白試（`stopRetry`，`Code.gs:768`） |
| `callOpenRouterOnce_`（`Code.gs:787`） | 對 OpenRouter 發一次請求 | key、模型、提示詞 → 文字 | **key 不外流**：只放在 `Authorization` 標頭（`Code.gs:797`），所有錯誤訊息和紀錄都不含 key；推理模型的 `<think>` 內容會被剝掉（`Code.gs:829-830`） |
| `openRouterHttpError_`（`Code.gs:846`） | 把 401／402／404／429／5xx 翻成中文 | HTTP 狀態碼、回應內容 → 中文錯誤 | 只取 OpenRouter 回傳的錯誤說明前 160 字（`Code.gs:847-855`），不含 key；每日額度用完判斷在 `isFreeDailyLimit_`（`Code.gs:841`） |
| `setupDailyTrigger`（`Code.gs:900`） | 建立每天自動寄送 | 無 → 一個時間觸發器，回傳小時 | 先刪舊的再建，不會一天寄兩封（`Code.gs:904-905`）；時間在建立時就固定，改 `REPORT_HOUR` 要重按 ③ |
| `reportHour_`（`Code.gs:910`） | 每天幾點寄 | 指令碼屬性 `REPORT_HOUR` → 0～23 | 沒設或填錯（`abc`、`25`、`7.5`）就用 `TRIGGER_HOUR`（7），填錯會 `console.warn`，③ 的對話框也會提醒（`Code.gs:910-926`） |
| `zhWeekday_`（`Code.gs:1012`） | 日期後面的「（週四）」 | 日期 → 週一～週日 | 不用格式字 `E`：真正的 Apps Script 會印成英文 `Thu`（2026-11-26 實測），改用 `u`（1～7）對照 `WEEKDAYS_ZH` |
| `runMenu_`／`logError_`（`Code.gs:943`、`963`） | 選單出錯時跳中文說明、記「錯誤紀錄」 | 錯誤 → 對話框＋一列紀錄 | 只記「在做什麼」和錯誤訊息（`Code.gs:977`），不記 key；記錄本身失敗也不會往外丟，不會讓主流程中斷（`Code.gs:963-981`） |
| `buildReportMarkdown_`（`Code.gs:1072`） | 日報 → Markdown（存進知識庫） | 日期、數據、摘要、秘書待辦、更新時間與方式 → `.md` 文字（frontmatter 多了 `updated:`、`trigger:`） | frontmatter 數字全部直接取自資料，查無資料留空（`Code.gs:1067-1081` 註解與程式） |

### Secretary.gs：實習秘書

**比喻**：一位剛來的實習秘書。
- 只處理放在「AI秘書」**待辦籃**裡的信（Gmail 標籤），其他信不碰。
- 回信只寫在**便條紙**上（Gmail 草稿），一定要主管（你）看過、自己按寄出。
- 報價只能照**價目表**（「報價表」分頁）算，不准自己喊價、打折、承諾交期。
- 看不懂或有風險的事，就貼一張「需人工確認」便利貼。
- 同一封信已經寫過便條，就不會再寫第二張。

**讀程式的順序**

1. `Secretary.gs:1-16` 檔頭：七個步驟與隱私提醒。
2. `Secretary.gs:18-44` 設定區：標籤名稱、`TAX_RATE`、一次最多處理幾封。
3. `Secretary.gs:152-228` `processSecretaryMail`：整條流程都在這一個函式裡，照順序看下去。
4. `Secretary.gs:400-422` `buildQuote_`：錢怎麼算。
5. 想看「防 AI 亂寫」的細節，再看 `normalizeTriage_`、`fixEmptyChecks_`、`stripQuoteMentions_`、`flagAmounts_`（`Secretary.gs:266-364`）。

**重點函式**

| 函式 | 做什麼 | 輸入 → 輸出 | 安全機制 |
|---|---|---|---|
| `menuProcessSecretary`／`menuEnableSecretary`（`Secretary.gs:112`、`128`） | 選單 ⑤ 手動處理、⑥ 開啟每小時處理 | 無 → 對話框結果 | AI 關閉時只跳說明，不讀信、不建觸發器（`Secretary.gs:113`、`129`） |
| `processSecretaryMail`（`Secretary.gs:152`） | 秘書主流程 | 「AI秘書」標籤的信（每次最多 5 串）→ 草稿、標籤、紀錄 | **AI 關閉 = 0 次呼叫**，排程觸發也一樣（`Secretary.gs:153-157`）；**不重複建草稿**（`Secretary.gs:167-173`）；**只建草稿**（`Secretary.gs:204-205`）；任何錯誤（含 429、逾時）都改貼「AI秘書/需人工」（`Secretary.gs:220-224`）；客訴另外貼需人工（`Secretary.gs:212-216`） |
| `hasAiDraft_`（`Secretary.gs:231`） | 這串信是否已有 AI 草稿 | 一串信 → true／false | 認的是草稿裡的標記 `DRAFT_MARK`（`Secretary.gs:24`、`233`） |
| `triageEmail_`（`Secretary.gs:242`） | 請 AI 判讀一封信 | 一封信、報價表 → 意圖、客戶、品項、數量、需人工事項 | 只把**品項名稱**給 AI，不給單價（`Secretary.gs:243`）；內文只送前 4000 字（`Secretary.gs:246`、`27`） |
| `normalizeTriage_`（`Secretary.gs:266`） | 判讀結果的保險 | AI 的判讀 → 修正後的判讀 | 意圖不在清單就用關鍵字補判並寫進需人工；不是詢價就清空品項（不會替客訴算報價）；客訴一定有需人工事項（`Secretary.gs:270-286`） |
| `draftReply_`（`Secretary.gs:291`） | 請 AI 寫回覆內文 | 判讀結果 → 草稿文字 | `REPLY_PROMPT` 禁止金額、折扣、交期、退款承諾（`Secretary.gs:103-104`） |
| `fixEmptyChecks_`／`stripQuoteMentions_`／`flagAmounts_`（`Secretary.gs:300`、`319`、`357`） | 修補 AI 草稿 | 草稿文字 → 修補後文字 | 空白的【需人工確認】補上具體事項；沒附明細卻寫「報價請見信末」就換成提醒；**內文出現金額就在最上面加【需人工確認】**（`Secretary.gs:358-362`） |
| `readPriceList_`（`Secretary.gs:380`） | 讀「報價表」 | 分頁 → 品項對照表、看不懂的列 | 單價看不懂就略過並告訴你是哪一列（`Secretary.gs:388-392`），不猜 |
| `buildQuote_`（`Secretary.gs:400`） | 計算報價 | 判讀出的品項與數量、報價表 → 明細、小計、稅、合計 | **金額只來自報價表**：查不到的品項、沒寫數量的，標記需人工、不估算（`Secretary.gs:405-406`）；有缺就「合計（未完成）」（`Secretary.gs:420`） |
| `quoteText_`（`Secretary.gs:430`） | 附在草稿信末的報價明細 | 報價 → 文字 | 標題寫「系統依報價表計算，寄出前請核對」，並附「報價有效期限：（請填入）」 |
| `getSecretaryStatus_`（`Secretary.gs:507`） | 給今日總覽的秘書待辦 | 無 → 待確認草稿、需人工數、過去 24 小時處理 | 只看草稿**第一行**是 `DRAFT_MARK` 的才算 AI 草稿（`Secretary.gs:510`） |

### Templates.gs：印刷廠的版型

**比喻**：同一份稿子，送去印刷廠選三種版型：口袋版（精簡）、完整版、報表版（表格）。**版型不會改稿子裡的數字**。

**讀程式的順序**

1. `Templates.gs:1-17` 檔頭與 `REPORT_TEMPLATES`：三種版面的名稱與說明。
2. `Templates.gs:26-31` `renderBriefing_`：依選擇呼叫哪一個版面。
3. `Templates.gs:113-125` `wrapHtml_`：頁尾免責聲明在這裡。
4. `Templates.gs:213-218` `esc_`：外來文字一律跳脫。

| 函式 | 做什麼 | 輸入 → 輸出 | 安全機制 |
|---|---|---|---|
| `renderBriefing_`（`Templates.gs:26`） | 產生主旨、HTML、純文字版 | 版面代號、ctx → `{ subject, html, text }` | 只排版，數字全取自 `ctx.data`（檔頭 `Templates.gs:7`） |
| `compactHtml_`／`fullHtml_`／`tableHtml_`（`Templates.gs:36`、`60`、`78`） | 三種版面 | ctx → HTML 片段 | 查無資料就寫「查無資料」，不補數字 |
| `wrapHtml_`（`Templates.gs:113`） | 信件外框與頁尾 | ctx、內容 → 整封 HTML | 頁尾固定寫「僅供參考，不構成投資建議」「AI 草稿一律不會自動寄出」（`Templates.gs:121-122`），三種版面都有「資料更新時間」（`Templates.gs:123`） |
| `esc_`（`Templates.gs:213`） | HTML 跳脫 | 任意文字 → 安全文字 | AI 摘要、信件主旨、客戶名稱放進 HTML 前都經過這裡 |

### Vault.gs：檔案櫃管理員

**比喻**：幫你在雲端硬碟買一個檔案櫃（`FinLab-Vault`），貼好抽屜標籤（日報、秘書、筆記、標的），放幾張說明卡。**你放進去的東西他不會丟，也不會去動櫃子以外的東西。**

**讀程式的順序**

1. `Vault.gs:1-15` 檔頭：資料夾結構與「不覆蓋」承諾。
2. `Vault.gs:147-170` `setupVault_`：一鍵設定時做什麼。
3. `Vault.gs:173-179` `writeVaultFile_`：每天寫日報。
4. `Vault.gs:182-196` `getVaultRoot_`：怎麼記住是哪一個資料夾。

| 函式 | 做什麼 | 輸入 → 輸出 | 安全機制 |
|---|---|---|---|
| `setupVault_`（`Vault.gs:147`） | 建資料夾與起始檔 | 無 → 根資料夾 | 同名檔案已存在就跳過，**不覆蓋你改過的內容**（`Vault.gs:155-156`） |
| `writeVaultFile_`（`Vault.gs:173`） | 寫一個 `.md` | 子資料夾、檔名、內容 → 檔案 | 一律從 `FinLab-Vault` 往下找（`Vault.gs:174-175`）；同名檔覆寫，同一天重跑不會多一份（`Vault.gs:177`） |
| `getVaultRoot_`（`Vault.gs:182`） | 找回知識庫資料夾 | 指令碼屬性 `VAULT_ROOT_ID` → 資料夾 | 資料夾被刪或丟進垃圾桶就重建（`Vault.gs:185-195`） |
| `vaultSymbolFolder_`（`Vault.gs:22`） | 標的筆記資料夾名稱 | `VAULT_SYMBOL_FOLDER` → 名稱 | 含 `/ \ : | [ ] # ^` 或是 `.`、`..` 就退回「標的」（`Vault.gs:24`），避免弄壞路徑或 wikilink |

### appsscript.json：員工證

**比喻**：員工證上寫著「在哪個時區上班」和「可以進哪些房間」。授權畫面上那一長串權限，就是照這張證列出來的。

- `timeZone: Asia/Taipei`：觸發器「每天 7 點」（或 `REPORT_HOUR` 設的時間）是台灣時間。
- `oauthScopes`：試算表、寄信、連外部網站、觸發器、雲端硬碟、Gmail、讀取自己的 email。每一項的用途見 `lab-assets/apps-script/README.md` 的「這些權限是做什麼的？」。
- JSON 檔不能寫註解，所以說明都放在 README。

### 七道安全機制對照表

學員問「怎麼確定它不會亂來」時，可以直接指這張表。

| 安全機制 | 在哪裡 | 一句話說法 |
|---|---|---|
| key 不會被印出來 | `Code.gs:164-169`（貼錯不顯示）、`Code.gs:797`（只放標頭）、`Code.gs:846-855`（錯誤只取 OpenRouter 的說明）、`Code.gs:963-978`（紀錄只記錯誤訊息） | key 只住在指令碼屬性，程式只在送出請求的那一刻拿出來用 |
| AI 關閉 = 0 次呼叫 | `Code.gs:626`（日報）、`Code.gs:181-182`（一鍵設定）、`Secretary.gs:113`、`129`、`153-157`（秘書） | 開關關掉，連門都不敲 |
| 數字只來自表格或抓取 | `Code.gs:449-467`、`481-501`、`513-611`；AI 端由 `Code.gs:629-633` 核對 | AI 只拿到數字去寫字，寫錯會被抓出來加 ⚠️ |
| 只建草稿 | `Secretary.gs:204-205` | 整份程式唯一寄信的地方是寄今日總覽給你自己（`Code.gs:265`、`329`） |
| 金額只從報價表 | `Secretary.gs:243`（AI 拿不到單價）、`400-422`（計算）、`357-364`（內文出現金額就提醒） | 秘書只會照價目表算，算不出來就寫「未完成」 |
| Yahoo 備援 | `Code.gs:481-501`、`513-530` | Google 缺的數字（匯率漲跌、查不到的現價）向 Yahoo 補，再查不到就寫「查無資料」，不會亂補 |
| 重跑不重複建草稿 | `Secretary.gs:167-173`、`231-235` | 已經有 AI 草稿的信，再按一次只會略過 |

---

## 怎麼示範給學員看（不用懂程式）

**原則**：用講師自己的示範副本，不要在學員面前改程式；字體放大（`Ctrl` + `+`），用 `Ctrl+F` 搜尋函式名稱跳過去，每段只停 30 秒。

打開方式：試算表 → **擴充功能 → Apps Script** → 左側點 `Code.gs`。

| 順序 | 投影哪裡 | 要講的一句話 |
|---|---|---|
| 1 | `Code.gs:119-140` `onOpen` | 「你們剛剛點的選單就寫在這裡：左邊是你看到的字，右邊是按下去要做的事。」 |
| 2 | `Code.gs:32-56` 設定區（特別指 `TRIGGER_HOUR = 7` 與兩個模型名稱） | 「這是整個程式的設定區，就像冷氣遙控器。要改幾點寄、換哪個免費 AI，都在這幾行。」 |
| 3 | `Code.gs:626` `if (!isAiEnabled_()) return AI_OFF_SUMMARY;` | 「這一行就是 AI 開關。關掉時程式到這裡就回頭，一次都不會呼叫 AI。」 |
| 4 | `Secretary.gs:204-205` `msg.createDraftReply(body);` | 「Draft 就是草稿。整個秘書程式沒有任何一行會幫你按寄出。」 |
| 5 | `Templates.gs:121` 頁尾「不構成投資建議」 | 「每一封信最下面都會有這句，這是寫死在程式裡的。」 |

時間不夠就只示範 1、2、4。學員想自己看程式時，提醒：**看可以，改之前先把整段複製到記事本備份**（見 FAQ「我改壞了怎麼救？」）。

---

## FAQ

> 問題用學員的口吻寫，回答可以直接念。行號可在投影時用。

### 安全與隱私

**Q1. 程式會不會偷看我的信？**
不會把你的信拿去別的地方。實際會碰到的信只有這些：
- 秘書只讀貼著「AI秘書」標籤的信，每次最多 5 串（`Secretary.gs:165`）。其中**最新的一封**（前 4000 字）會送去 OpenRouter 給 AI 判讀，這是唯一會離開 Google 的信件內容。
- 今日總覽要列「待確認草稿」，所以會在 Google 裡面翻一下你的草稿匣，只挑第一行是【AI 草稿，寄出前請人工確認】的（`Secretary.gs:508-510`），不會送給 AI。
- 「AI秘書/需人工」標籤只數數量，不讀內容。
- 每日財經摘要送給 AI 的只有財經數字，沒有任何信件。
權限畫面寫「讀取、撰寫、傳送及永久刪除 Gmail 郵件」，是因為 Apps Script 的 Gmail 功能只有這一種權限可以選；程式本身沒有寄信給客戶或刪信的動作，`Secretary.gs` 都看得到。

**Q2. 為什麼 Google 說「這個應用程式未經驗證」？**
因為這支程式在**你自己這份副本裡**，沒有送 Google 審查。Google 對「要讀 Gmail、改雲端硬碟」這類權限特別嚴格，沒審查過的都會跳這個警告。這不代表有病毒。按左下「進階」→「前往（不安全）」即可。不想用時，到 [Google 帳戶 → 第三方存取](https://myaccount.google.com/permissions) 移除，再刪掉這份 Sheet。

**Q3. 我的 OpenRouter key 放在哪？分享試算表別人看得到嗎？**
存在這份檔案的「指令碼屬性」，不在表格裡。只給別人**檢視**權限的話，他看不到；給**編輯**權限的人可以打開 Apps Script，就看得到指令碼屬性。所以這份 Sheet 最好不要分享編輯權。程式本身不會把 key 印到紀錄、對話框或信件（`Code.gs:13-14`、`797`）。

**Q4. 我不小心把 key 貼到群組了怎麼辦？**
馬上到 [OpenRouter Keys 頁面](https://openrouter.ai/settings/keys) 把那把 key 刪掉，建一把新的，再點「① 一鍵設定」貼上新的。刪掉之後，舊 key 就算被別人拿到也不能用。

**Q5. 信件內容會被拿去訓練 AI 嗎？**
有可能。OpenRouter 本身預設不存提示內容，但**部分免費模型的提供者可能保留或用輸入資料訓練**（依各提供者條款，以官網為準）。所以課堂一律用 `lab-assets/secretary/sample-emails.md` 的虛構信件。真實客戶信件請改用付費且不訓練的方案，或保留人工處理。

**Q6. 程式會不會用我的名義寄信給客戶？**
不會。整份程式只有兩個地方寄信，都是寄今日總覽給你自己（或 `REPORT_TO` 設定的信箱）：`Code.gs:265`（樣張）與 `Code.gs:329`（② 與每日；↻ 只更新會跳過這一行）。秘書只用 `createDraftReply` 建草稿（`Secretary.gs:205`）。

**Q7. 需要輸入我的 Gmail 密碼嗎？**
完全不用，也**絕對不要**輸入。寄信、讀標籤都靠剛剛的「授權」畫面，用的是你自己的 Google 帳號身分。

### 費用與額度

**Q8. 真的完全免費嗎？**
本課程設計成全部用免費資源：Google 試算表與 Apps Script、`GOOGLEFINANCE`、CoinGecko 公開端點、Yahoo 公開圖表端點、OpenRouter 免費模型（不用綁卡）。各家的免費額度會變動，以官網為準（查證日期 2026-11-24，見 `lab-assets/apps-script/README.md`）。

**Q9. 一天會用掉幾次 AI？**
- 今日總覽：1 次（主要模型失敗才多 1 次）。
- 一鍵設定：測試 1 次。
- 寄三種樣張：AI 摘要只產生 1 次，三封共用（`Code.gs:261`）。
- ↻ 只更新：跟今日總覽一樣 1 次（主要模型失敗才多 1 次），只是不寄信；AI 關閉時 0 次。AI 失敗時，今天的日報 `.md` 會被改寫成只有原始數據。
- 秘書：每封信 2 次（判讀＋寫回覆），每次最多 5 封。
OpenRouter 免費模型每天約 50 次、每分鐘約 20 次（以官網為準），正常練習用不完。

**Q10. 額度用完會怎樣？會被扣錢嗎？**
不會扣錢：程式只用免費模型（`openrouter/free` 與名稱結尾 `:free` 的模型），也沒有綁信用卡。額度用完時：
- 今日總覽照樣寄出，摘要那段改寫「這次沒有 AI 摘要…原因：今天的免費額度用完了（429）…」，原始數據一樣在。
- 秘書那封信改貼「AI秘書/需人工」。
每天台灣時間早上 8 點（UTC 00:00）重置（`Code.gs:862-869`）。日報預設 7 點寄，用的是前一天（UTC）剩下的額度（以官網為準，查證日期 2026-11-24）：前一天用完的話，7 點那封只有原始數據，8 點過後按 ② 或 ↻ 就有摘要。

**Q11. 不用 OpenRouter 可以嗎？**
可以。「① 一鍵設定」時 key 留空，程式會把 `AI_ENABLED` 設成 false：
- 每日總覽照常寄出，摘要那段只寫「AI 摘要已關閉，以下為原始數據。」，**一次都不會呼叫 AI**（`Code.gs:626`）。
- 秘書 ⑤⑥ 會跳說明框，不會動你的信。
想用 AI 整理，可以把信裡的原始數據貼到你自己訂閱的 AI 聊天服務，請它照課程的提示詞整理。注意這樣是在瀏覽器裡手動做，不是程式自動做。

**Q12. 我有付費的 AI 聊天訂閱，可以接到這支程式嗎？**
不行，訂閱和 API 是兩回事：訂閱是在網頁上聊天用的，程式要的是 API key（要另外付費）。本課程主線用 OpenRouter 免費 API；有訂閱的人可以用上一題的「手動貼上」方式。

### 這段程式在做什麼

**Q13. AI 會不會亂編數字？**
程式用三層保護：
1. **數字不是 AI 查的**：全部來自「數據」分頁的 `GOOGLEFINANCE` 公式、Yahoo、CoinGecko（`Code.gs:358-359`）。AI 只拿到這份資料。
2. **提示詞規定**：只能用給它的數字，沒有就寫「查無資料」，禁止投資建議（`Code.gs:92-99`）。
3. **程式自動對數字**：摘要裡出現原始數據沒有的數字，信件最上面會加「⚠️ 自動檢查」提醒（`Code.gs:629-633`）。
而且信件下半部永遠附「原始數據」，以那裡為準。

**Q14. 摘要最上面出現「⚠️ 自動檢查：摘要裡有數字在原始數據找不到」，是壞掉了嗎？**
沒壞，是保護機制在工作。通常是免費 AI 自己換算了數字（例如把 0.03 寫成 3%），或抄錯一位。請以下方「原始數據」為準。

**Q15. 匯率那一列的來源為什麼寫「Google Finance；漲跌由 Yahoo … 補」？**
這是正常的。2026-11-26 實測確認：`GOOGLEFINANCE` 對 `CURRENCY:` 開頭的匯率代碼**不接受 `"price"` 屬性**（會出現 `#N/A`，錯誤說明是 `parameter 2 value is invalid for the symbol specified`），不帶屬性的 `=GOOGLEFINANCE("CURRENCY:USDTWD")` 才出得來現價；前一收盤、漲跌幅則怎麼寫都拿不到。所以：
- 範本 C 欄公式是 `=IFERROR(GOOGLEFINANCE(B2,"price"),GOOGLEFINANCE(B2))`：股票照樣用 `"price"`，匯率自動改用不帶屬性的寫法，C 欄有數字。
- 匯率 D、E 欄空白，程式保留 Google 的現價，只向 Yahoo 的 `USDTWD=X` 補前一收盤與漲跌（`Code.gs:481-501`）。
- 還沒改公式的舊副本，C 欄是 `#N/A`，程式就整列改抓 Yahoo，來源寫「Google Finance 查無資料，改用備援」。

**Q16. 秘書的報價是 AI 算的嗎？會不會自己給折扣？**
不是。AI 只負責看懂「客戶要什麼、要幾個」，而且只拿得到品項名稱，拿不到單價（`Secretary.gs:243`）。錢是程式照「報價表」分頁算的（`Secretary.gs:400-422`）。查不到的品項、客戶沒寫數量，都會標【需人工確認】，合計寫「（未完成）」。如果 AI 在回覆內文寫了金額或折扣，草稿最上面會多一行【需人工確認：回覆內文出現金額或折扣…】（`Secretary.gs:357-364`）。

**Q17. 為什麼同一封信按兩次 ⑤，不會有兩封草稿？**
程式先看這串信裡有沒有一封草稿帶著【AI 草稿，寄出前請人工確認】，有就略過、移到「已處理」（`Secretary.gs:167-173`）。
例外：如果你把草稿開頭那行刪掉，或已經把草稿寄出了，再貼一次「AI秘書」標籤，程式會當成新信再寫一次。

**Q18. 草稿第一行那個【AI 草稿…】可以刪嗎？**
寄出前**一定要刪**，那是給你看的提醒。但在你確認完之前先別刪：今日總覽靠它數「還有幾封草稿沒確認」（`Secretary.gs:510`），重跑時也靠它避免重複建草稿。

**Q19. 美股休市程式怎麼知道？**
程式用美東時間判斷是不是週末（`Code.gs:1023-1026`），並自己算「最近一個收盤日」交給 AI（`Code.gs:1032`）。**美國國定假日判斷不出來**，那天的數字會是前一個交易日的，信裡的原始數據可以核對。
台灣早上 7 點＝美東前一天傍晚 6 點（冬令）或 7 點（夏令），美股已收盤：週二～週六早上寫「有開盤」、週日和週一早上寫「休市（沿用週五收盤）」。`REPORT_HOUR` 設在 6～11 點結果都一樣；設在晚上 10 點到清晨 5 點，美股可能還在交易，數字是盤中的。

**Q20. 「onOpen」「觸發器」是什麼？**
- `onOpen`：Google 規定的名字，打開試算表就會自動執行，本程式用它加上選單。
- 觸發器：像鬧鐘。按「③」會設一個「每天 7 點（或 `REPORT_HOUR` 設的時間）叫 `sendDailyReport` 起床」的鬧鐘；按「④」就把鬧鐘拿掉。可以在 Apps Script 左側「觸發條件」看到。

### 改了會怎樣

**Q21. 可以改成每天 6 點（或別的時間）寄嗎？**
可以，不用改程式。預設已經是早上 7 點（`TRIGGER_HOUR = 7`，`Code.gs:45`）。想換時間：
1. 擴充功能 → Apps Script → 左側齒輪「專案設定」→ 最下面「指令碼屬性」→ 新增屬性 `REPORT_HOUR`，值填 0～23 的整數（例如 `6`）→ 儲存。
2. 回到試算表，**再按一次「③ 開啟每日 … 自動寄送」**。這一步會把舊鬧鐘刪掉、換成新時間（`Code.gs:904-905`）。不重按的話，舊鬧鐘還是原來的時間。
要知道的事：
- 選單上的時間跟著 `REPORT_HOUR`，但要重新整理試算表才會變（`Code.gs:121-134`）。
- 填錯（`abc`、`25`、`7.5`）會用預設 7 點，③ 的對話框會提醒，執行紀錄也有一行警告（`Code.gs:910-926`）。
- Google 會在那個小時內的某個時間執行，例如 6 點就是 06:00～06:59，不一定剛好整點。
- 建議 6～11 點：美股前一晚已收盤（見 Q19）。
- OpenRouter 免費額度是台灣時間 8 點重置（以官網為準，查證日期 2026-11-24），8 點以前寄用的是前一天剩下的額度。前一天用完的話，那封會沒有 AI 摘要（原始數據照寄）。
- 想先看今天最新的數字又不想多收一封信：按「↻ 只更新數字與知識庫（不寄信）」，「日報紀錄」同一列會更新，「更新時間」「更新方式」會變。

**Q22. 想多追蹤一檔股票，要改程式嗎？**
不用。在「數據」分頁加一列：A 欄名稱、B 欄代碼，C～E 欄複製上一列的公式往下拉。確認 C 欄出現數字，明天的信就會有。A 欄名稱會變成知識庫的欄位名稱（例如「台積電 2330」→ `台積電_2330`），儀表板要顯示的話記得一起改（見 `lab-assets/sheet-template/README.md`）。

**Q23. 想換一個免費 AI 模型？**
不用改程式：Apps Script → 專案設定 → 指令碼屬性，新增 `OPENROUTER_MODEL`（主要）或 `OPENROUTER_FALLBACK_MODEL`（備用），值填免費模型的名稱（結尾要是 `:free`）。免費模型名單以 [openrouter.ai/models?max_price=0](https://openrouter.ai/models?max_price=0) 為準。

**Q24. 指令碼屬性是什麼？有哪些可以設？**
把它想成這份檔案的「私人小抄」：放 key 和個人設定，不會出現在表格裡。位置在 擴充功能 → Apps Script → 左側齒輪「專案設定」→ 最下面「指令碼屬性」。

| 屬性 | 誰設 | 作用 | 不設會怎樣 |
|---|---|---|---|
| `OPENROUTER_API_KEY` | 一鍵設定 | OpenRouter key | 沒有 AI 摘要 |
| `AI_ENABLED` | 一鍵設定／自己 | `false`（或 `off`／`0`／`no`）＝不呼叫 AI | 有 key 就開，沒有就關（`Code.gs:614-618`） |
| `REPORT_TO` | 自己 | 今日總覽寄到哪個信箱 | 寄給自己（`Code.gs:985-987`） |
| `REPORT_TEMPLATE` | 選單 🎨 | 版面 `compact`／`full`／`table` | 完整版 |
| `REPORT_HOUR` | 自己 | 每天幾點寄（0～23，台灣時間）；改完要重按 ③ | 早上 7 點（`TRIGGER_HOUR`）；填錯也是 7 點 |
| `OPENROUTER_MODEL`／`OPENROUTER_FALLBACK_MODEL` | 自己 | 換主要／備用模型 | 用 `Code.gs:37-38` 的預設 |
| `VAULT_SYMBOL_FOLDER` | 自己 | 標的筆記資料夾名稱 | 「標的」；名稱含 `/`、`|`、`#` 等字元也會退回「標的」 |
| `VAULT_ROOT_ID` | 程式自動 | 記住 `FinLab-Vault` 是哪個資料夾 | 第一次執行時自動建立 |

**Q25. 想改營業稅率、一次處理更多封信？**
`Secretary.gs` 最上面：`TAX_RATE = 0.05`（`Secretary.gs:25`）、`MAX_THREADS_PER_RUN = 5`（`Secretary.gs:26`）。處理越多封，用掉的免費額度越多（每封 2 次）。

**Q26. 可以改提示詞，讓摘要寫得更口語嗎？**
可以改語氣，但**請保留「只能用給你的數字」和「禁止投資建議」兩條規則**。提示詞是 `Code.gs` 的 `PROMPT_TEMPLATE`（`Code.gs:87`）。講師若要改課程版本，`lab-assets/prompts/03–05` 與程式裡的常數要兩邊一起改。

**Q27. 改了程式要按什麼才會生效？**
按存檔（`Ctrl+S`）。選單文字要重新整理試算表才會更新；改了 `REPORT_HOUR`（或程式裡的 `TRIGGER_HOUR`）要重按 ③。實務上存檔後下一次執行就會用新的程式；觸發器跑的是哪一版程式，請以官方文件為準。

### 出錯了

**Q28. 選單「📰 我的 AI 助理」沒有出現？**
1. 重新整理頁面，等 5～10 秒。
2. 還是沒有：看下一題（多帳號問題很常見）。
3. 確認你是在「建立副本」得到的那份，不是講師的原始範本（範本可能只有檢視權限）。

**Q29. 按「擴充功能 → Apps Script」打不開、出現錯誤頁，或開到別的帳號？**
彩排時遇到：Chrome 同時登入好幾個 Google 帳號時，Apps Script 常常用「預設帳號」（第一個登入的帳號）開，而不是這份 Sheet 的擁有者，就會打不開或沒有權限。解法任選一個：
- 開**無痕視窗**或**訪客視窗**，只登入上課用的帳號再打開 Sheet。
- 或在這個 Chrome 設定檔只登入上課帳號。
同樣的問題也可能讓選單或授權畫面卡住，處理方式一樣。

**Q30. 「數據」分頁的匯率 D、E 欄是空白（或 C 欄是 `#N/A`）？**
D、E 欄空白是正常的，不用修：Google 不提供匯率的前一收盤與漲跌，程式寄信時會向 Yahoo 補（見 Q15）。
C 欄是 `#N/A` 的話，多半是還沒改公式的舊副本：程式一樣會整列改抓 Yahoo，信裡照樣有數字和漲跌；想讓 C 欄出現數字，把 C2 改成 `=IFERROR(GOOGLEFINANCE(B2,"price"),GOOGLEFINANCE(B2))` 再往下拉。如果代碼寫成 `USD/TWD`（有斜線）或多了空白，那就是真的寫錯了。

**Q31. 秘書處理後，有一封信跑到「AI秘書/需人工」，錯誤紀錄寫 429 或「連不上 OpenRouter」？**
免費模型很忙：主要模型等太久逾時或回 429，第二個與最後備用又剛好遇到每分鐘額度（429），全部都失敗，程式就把那封信改貼「需人工」，不會亂寫草稿（`Secretary.gs:220-224`）。彩排就遇過一次。處理方式：
- 等一兩分鐘，把那封信的「AI秘書/需人工」標籤換回「AI秘書」，再按一次 ⑤。
- 錯誤寫「今天的免費額度用完了」：明天早上 8 點後再試。

**Q32. 跳出「OpenRouter key 無效（401）」？**
key 沒貼完整或已經刪掉。到 OpenRouter Keys 頁面重建一把，再點「① 一鍵設定」貼上。這種錯誤換模型也沒用，所以程式不會再試備用模型（`Code.gs:858-861`）。

**Q33. 跳出「權限不足」？**
授權畫面當初沒有全部勾選。再點一次「① 一鍵設定」，授權畫面全部勾選後按「允許」（`Code.gs:954-960`）。

**Q34. 找不到分頁「數據」或「報價表」？**
分頁被改名了。程式是用名稱找分頁的（`Code.gs:33`、`Secretary.gs:22`），改回原名就好。

**Q35. 按了 ② 說已寄出，但信箱沒看到？**
看「垃圾郵件」和「所有郵件」；確認指令碼屬性 `REPORT_TO` 沒有填錯信箱。也可以在 Apps Script 左側「執行作業」看那次執行有沒有錯誤。

**Q36. 錯誤訊息看不懂，要給講師看什麼？**
打開試算表的「錯誤紀錄」分頁，截那一列給講師就好（`Code.gs:943-951`）。**截圖前確認畫面上沒有 key**。

### 版本與更新

**Q37. Apps Script 有版本控制嗎？**
分兩邊講：
- **正式版本放在這個課程的 git repo**（`lab-assets/apps-script/`）。每次修改都有紀錄，那裡才是「標準答案」。
- **你的副本裡沒有 git**。Apps Script 編輯器提供的是：
  - 編輯時的復原（`Ctrl+Z`），只在還沒關掉編輯器時有用。
  - 「版本」：建立部署作業時存下的快照，存了就不能改。左側「專案記錄」（Project History）可以看過去的版本、和目前的程式比較差異，但**不能一鍵還原**，要把舊版程式複製貼回去再存檔（[官方說明](https://developers.google.com/apps-script/guides/versions)）。學員副本通常沒有建立過部署作業，所以裡面多半沒有版本可看。
- 講師可以用 Google 官方的命令列工具 `clasp`，把 git repo 的程式推到範本的 Apps Script（`clasp push`），或把線上的程式拉回來比對（`clasp pull`）。需要先在 Apps Script 使用者設定開啟 Apps Script API。`.clasp.json` 內含專案 ID，repo 已設為不進版控。clasp 的安裝與指令細節以官方文件為準。

**Q38. 我改壞了怎麼救？**
由輕到重：
1. **還沒關編輯器**：`Ctrl+Z` 一直按回去，再存檔。
2. **只壞了一個檔案**：到課程 repo 的 `lab-assets/apps-script/` 打開同名檔案（例如 `Code.gs`），全選複製，回到 Apps Script 把那個檔案的內容整個換掉，存檔。指令碼屬性、觸發器、雲端硬碟資料都不受影響。
3. **專案記錄裡有舊版本**（見 Q37）：打開舊版本，複製程式貼回去。
4. **整份重來**：用講師的「建立副本」連結重新複製一份。要注意：
   - 先在**舊的那份**按「④ 停止每日自動寄送」和「⑦ 秘書：停止自動處理」，否則兩份都會寄信。
   - 新副本的指令碼屬性是空的：要重跑「① 一鍵設定」貼 key。
   - 新副本不知道舊的 `FinLab-Vault` 在哪，會在雲端硬碟**再建一個同名資料夾**。想沿用舊的：先到舊副本的指令碼屬性複製 `VAULT_ROOT_ID` 的值，貼到新副本的指令碼屬性，再跑 ①。
   - 舊的「日報紀錄」「秘書紀錄」留在舊試算表，需要的話自己複製過去。

**Q39. 講師更新了程式，我的副本會自動更新嗎？**
不會。副本建立後就是你自己的，和範本沒有連動。要更新就用 Q38 第 2 招（貼上新檔案），或重新建立副本（第 4 招的注意事項都適用）。

**Q40. 我怎麼知道我的程式是哪一版？**
程式裡沒有版本號。比較簡單的方法：對照 repo 裡同名檔案的最近修改紀錄，或直接用 Q38 第 2 招換成最新版。

**Q41. 免費模型下架了，程式會壞掉嗎？**
不會整個壞掉：主要模型失敗會自動換備用模型；兩個都失敗時，信照寄、只是沒有 AI 摘要，原因會寫在信裡（例如「找不到可用的模型（404）」）。換模型見 Q23。


**Q42.（feat/richer-vault）標的筆記會自己建立？會不會蓋掉學員寫的字？**
會自己建立，不會蓋掉。追蹤項目第一次出現在日報時，`ensureSymbolNotes_`在 `標的/` 建一篇：欄位白話說明、走勢圖、近期走勢表，以及「我為什麼追蹤它」「觀察紀錄」兩段留給學員。程式產生的段落夾在 `<!-- 自動更新開始… -->`／`<!-- 自動更新結束 -->` 中間，`upsertGeneratedNote_`只換這一段；沒有這兩行的自寫筆記一律不碰；0 位元組的空白筆記（點連結建出來的）會補上完整內容。分類由 `symbolCategory_`依代碼格式判斷，認不出來寫「其他」。

**Q43.（feat/richer-vault）走勢圖的數字哪裡來？要裝外掛嗎？**
`symbolChartMarkdown_`用試算表「日報紀錄」分頁的數字（`readDailyLogHistory_`）畫 Mermaid `xychart-beta` 折線圖，最近 30 個日曆天（`SYMBOL_CHART_DAYS`）；查無資料的日子不畫，休市沿用前一天（數字和漲跌 % 都一樣）的日子不重複畫，說明文字會寫略過幾天。**不用裝外掛**，是 Obsidian 內建功能，但第一次要按「Display Mermaid diagrams in this vault?」的 **Allow**（存在該台電腦的 Obsidian 設定，不在 vault 檔案裡；2026-11-26 以 Obsidian 1.14.4 實機確認）。圖下面的 Bases 表格是看不到圖時的備案。

**Q44.（feat/richer-vault）日報多了什麼？「今日重點」是 AI 寫的嗎？**
不是。`highlightsMarkdown_`用程式依漲跌幅絕對值挑前 3 項（一樣大時照「數據」分頁順序，查無資料不算），美股休市時寫「🇺🇸 美股休市（沿用 X 收盤數字）」（X 由程式算）。另外有導覽列（`reportNavMarkdown_`）：前一天連結（往前 7 天內最近的一篇）、今天的每日筆記、後一天；「後一天」等明天的日報產生時由 `linkPrevReport_`補上，避免出現點了會建空白檔的連結。frontmatter 欄位名稱沒有改。

**Q45.（feat/richer-vault）信裡什麼時候會出現「美股休市」？**
三種版面都在日期下面顯示同一行（`usClosedHtml_`／`usClosedLine_`），純文字信與日報 `.md` 也有，AI 關閉時一樣。判斷看美東日期（`isUsWeekday_`）：台灣週六早上（美東週五晚上）算開盤、看的是週五收盤；台灣週六下午 1 點以後、週日、週一早上算休市。美國國定假日仍無法自動判斷。

**Q46.（feat/richer-vault）秘書的「狀態」有哪些？會自己變嗎？**
六種，定義在一個地方 `SECRETARY_STATUS`（`Secretary.gs`）：待確認草稿、需人工、已回覆、已捨棄、略過、不需回覆。每次 ⑤／⑥ 先跑 `refreshSecretaryStatuses_`：只看「待確認草稿」「需人工」而且有信件ID 的列，輪流檢查（游標存在指令碼屬性 `SECRETARY_REFRESH_CURSOR`），每次最多 20 筆（找不到的信不算）、最多 120 秒。順序：先看知識庫筆記的 `狀態`（學員在 Obsidian 改過就以學員的為準）；再看 Gmail（每串信只讀一次）：記下的「草稿ID」還在、或這串信裡還有任何草稿 → 不變（學員刪掉草稿開頭標記、改寫內文都認得）；草稿不在、有自己（含 `GmailApp.getAliases()` 別名）在處理之後寄出的信 → 已回覆；都沒有 → 已捨棄。處理時間讀不懂的列不改。筆記只改 frontmatter 的 `狀態` 與「下一步」段落；自動更新標記壞掉的筆記一字不改。

**Q47.（feat/richer-vault）推銷、感謝信為什麼沒有草稿？承諾怎麼防？**
AI 判成「其他」時，`normalizeTriage_` 先看 `NO_REPLY_RULES`：只看去掉引用舊信後的文字（`quietText_`）；有提問或請求一律寫草稿；推銷要強關鍵字（取消訂閱、unsubscribe、退訂）或兩個以上不同的廣告用語 → 略過；單純感謝 → 不需回覆。兩種都列在隔天今日總覽的「略過／不需回覆 N 封，請掃一眼」。提示詞（prompts/04、05）沒有改。草稿內文的承諾檢查有兩條：`REFUND_PROMISE_RE`（退款／賠償，含「退款將於…入帳」「已為您辦理退費」、英文 refund）與 `PROMISE_RE`（折扣、免費、保證、交期）；對到就在最上面加【需人工確認】、狀態「需人工」、貼「AI秘書/需人工」，不會改字。比對前會先拿掉【需人工確認…】標記。**只能降低風險，不是保證**，跟學員講清楚寄出前要自己讀。

**Q48.（feat/richer-vault）「秘書紀錄」分頁的欄位變了，舊表怎麼辦？**
新欄位是 `SECRETARY_LOG_COLUMNS`：時間、客戶、主旨、意圖、狀態、草稿、報價單、報價合計、需人工原因、下一步、更新時間、Gmail 連結、信件ID、草稿ID、知識庫筆記。`secretaryLogSheet_` 依標題名稱對欄位，舊表缺的加在最右邊，舊的列不動；舊名稱「處理時間」「信件連結」直接沿用。同一封信再處理一次（就算隔天）會更新同一列、只改程式的欄位（學員自己加的欄位保留），知識庫也沿用同一篇紀錄（先用試算表的「知識庫筆記」找），只換程式產生的段落與 frontmatter 裡程式負責的欄位，標題與「我的備註」保留；標記壞掉就改寫新的一篇，不覆寫。寫進試算表的 `=`、`+`、`-`、`@` 開頭文字前面加 `'`。紀錄筆記只存摘要，不存信件全文，外來文字會先整理（換行、`<!-- -->`、`[[ ]]`、表格的 `|`）。客戶筆記用 Bases 的 `客戶 == this.客戶` 列出往來紀錄。

**Q49.（feat/richer-vault）秘書一次跑太久會怎樣？中斷了會不會重複建草稿？**
`processSecretaryMail` 一開始記下時間：約 270 秒後（`SECRETARY_RUN_LIMIT_MS`）就不再開始處理新的一串信，剩下的信「AI秘書」標籤不動、下次再處理，選單 ⑤ 的對話框會寫「留到下次處理」。回頭檢查舊紀錄最多 min(120 秒, 剩下時間 − 90 秒)，每一筆各自 try/catch，游標在 finally 存起來、前進「看過的筆數 − 這次結案的筆數」，不會跳過還沒看過的紀錄。每串信的順序是「建草稿 → 寫紀錄 → 換標籤」：建好草稿後中斷，下次看到草稿在、紀錄不在，會補寫一筆（原因寫「中斷」），不建第二封草稿（`recoverSecretaryRecord_`）。報價單草稿同一天同一位客戶已經有一份時，只有同一封信而且還是「待確認」才覆寫，已確認的另存 `-2`（`quoteNoteName_`）。

**Q50.（feat/richer-vault）客戶名稱怎麼決定？會不會把學員的信箱寫進檔名？**
不會。真實 Gmail 實測時，模型把練習信（自己寄給自己）的寄件人「admin <信箱>」當成客戶，信箱就跑進了檔名；現在改成：提示詞（prompts/04，與 `TRIAGE_PROMPT` 同步）要求從內文署名找「公司 聯絡人」、不用寄件人欄位；送給 AI 的 `{from}` 只填顯示名稱。程式再把關（`resolveCustomer_`）：`sanitizeCustomer_` 拿掉 <…>、含 @ 的字、網址、引號、反斜線，最多 40 字；結果是空的、或等於自己的信箱／別名／信箱前綴／自己寄出的信的顯示名稱（`myIdentityNames_`），就改用最後一行署名（`signatureCustomer_`；倒數兩行緊貼著、上面緊貼或隔一個空行是結尾敬語時才合成「公司 聯絡人」，只有空行不算），再沒有就是「未署名客戶」。重試「未判讀」的信時改用這次判讀的客戶，但只拿到占位名稱（未署名客戶、未具名寄件人）就保留原本的名字（`recordCustomer_`）。`customerNoteKey_` 也先經過 `sanitizeCustomer_`，檔名絕不含信箱。合併（`canonicalCustomer_`）：比對時不看空白、全形半形、標點、結尾稱謂；一樣或一個是另一個的開頭就算同一位，用比較長的名稱；新的比較長時 `upgradeCustomer_` 會把舊紀錄的試算表客戶欄、紀錄筆記與報價單的 frontmatter 客戶、紀錄筆記裡的客戶連結、舊客戶筆記的 客戶 一起改（檔名不改）。取捨：開頭剛好一樣的不同客戶也會被合併。

**Q51.（feat/richer-vault）已經回覆的信再貼一次「AI秘書」，會不會替我自己的回覆寫草稿？**
不會。真實 Gmail 實測時，⑦ 已回覆後重新貼標籤，舊版拿「最後一封非草稿」（也就是學員自己寄出的回覆）去判讀，替自己的回覆寫了草稿、把紀錄改回待確認草稿。現在 `processSecretaryThread_` 只看「來信」（`inboundMessages_`：不是自己（帳號、別名）寄的信；或第一封、而且是寄給自己的課堂練習信）。這串信已經有紀錄時：最新來信沒有比「最後來信」欄（舊列用處理時間）與自己最後一次寄出更新 → 移到已處理、0 次 AI、紀錄不動（log「已結案，略過」或「沒有新的來信，略過」）；有新的來信 → 追蹤：回覆客戶最新那封，同一列、同一篇筆記，主旨與第一次處理時間照舊，筆記加「## 追蹤紀錄」一行，狀態回到待確認草稿、草稿ID 換新、「最後來信」更新。選「更新同一筆」而不是另開一筆，是因為客戶筆記、秘書總覽一看就是同一件事的來回。狀態更新算回覆的起點是 max(處理時間, 最後來信)，追蹤之後先前的舊回覆不算。想從頭重寫：刪舊草稿與「秘書紀錄」那一列再貼標籤。

**Q52.（feat/richer-vault）之前就做過 Stage 3 的學員，知識庫的起始檔會更新嗎？回覆草稿說「已完成」「可於某天安排」怎麼辦？**
會，按一次「① 一鍵設定」。`setupVault_` 對每個起始檔：內容跟新版一樣不動；跟 `STARTER_PREVIOUS` 裡某個舊版的 SHA-256 一樣（學員沒改過；換行統一成 \n 再算）就換成新版；學員改過、而且這個檔有新版，就不覆蓋，新版另存成「名稱（新版）」；改過但沒出新版的（日報總覽.base、.obsidian 設定）不動。標的/說明.md 用 `SYMBOL_README_PREVIOUS` 的文字比對（標題跟著資料夾名稱）。① 的對話框會列出換成新版的檔、與另存的（新版）檔。舊版雜湊是從 git 歷史的 Vault.gs（cd6ae33～8466152）用程式取出的；以後改 STARTER_FILES 要把改之前的雜湊加進來。回覆草稿：prompts/05（與 `REPLY_PROMPT` 同步）新增第 6、7 條，不准說事情已經確認／完成／啟動、不准提出或答應具體時段，改寫【需人工確認：…】；程式再用 `ACTION_CLAIM_RE` 檢查（已完成、已確認、已啟動、已安排、可於…安排、日期＋上午／下午／幾點），對到就跟退款、折扣一樣在最上面加【需人工確認】、狀態「需人工」，不改字（讓學員自己決定怎麼改，也跟其他檢查一致）。

**Q53.（feat/richer-vault）按 ⑤ 跳出「超過執行時間上限」怎麼辦？**
直接再按一次 ⑤：已經完成的信（有紀錄、移到已處理）會保留，還沒完成的信「AI秘書」標籤還在，會重新處理；建好草稿但紀錄沒寫完的，下次會補寫紀錄，不會建第二封草稿。原因：免費模型偶爾一次呼叫會卡好幾分鐘、沒有錯誤（實測回覆草稿卡了約 5 分鐘），`UrlFetchApp` 沒有逾時設定。程式的對策：每次 AI 呼叫帶 `max_tokens`（`AI_MAX_TOKENS`：摘要 6000、判讀與回覆 4000；推理模型的思考也算在內，實測 800 太小會回覆空白，所以放寬，並帶 `reasoning: { effort: 'none' }`；回覆空白＋length 或 400 時，同一個模型不帶這些欄位再試一次）與 `provider: { sort: 'latency' }`；這一輪過了 250 秒就不開始寫回覆草稿（那封信留著標籤，下次從頭處理，不寫任何紀錄——選這個而不是「需人工」，是因為什麼都還沒寫，下次重來最乾淨）；過了 300 秒 AI 失敗就不試備用模型（`callAi_` 的 deadline，錯誤帶 outOfTime，一樣留到下次）；日報摘要主要模型花超過 200 秒才失敗就直接寄原始數據。這些只能降低機率，一次呼叫卡住還是可能撞到 6 分鐘上限。

**Q54.（feat/richer-vault）舊版寫進「秘書紀錄」的「admin <信箱>」還會出現在信裡嗎？判讀失敗的信怎麼重試？**
不會。讀出來也把關：`getSecretaryStatus_` 讀客戶時經過 `readCustomer_`（`sanitizeCustomer_`，是自己或空的就寫「未署名客戶」）、主旨經過 `redactEmails_`；日報 md 與三種信件版面的秘書段落（待確認草稿、過去 24 小時、略過／不需回覆、紀錄連結）也都再過一次。每次 ⑤ 先跑 `cleanLegacyCustomers_`：客戶欄含 @ 的舊資料一格一格改成整理過的名稱，只動這一欄。（舊版已經建在雲端硬碟、檔名含信箱的筆記不會自動改名，請手動刪除或改名。）判讀失敗的信（意圖「未判讀」）：重新貼「AI秘書」就重試，沒有新的來信也會處理；追蹤或重試時，意圖用這次的判讀、客戶原本是「未署名客戶」才換成這次讀到的；其他紀錄的意圖與客戶維持原本的。

**Q55.（fix/draft-polish）草稿出現簡體字、「（請填入你的署名}」這種括號錯，怎麼處理的？未判讀的筆記檔名會改嗎？**
實測 ⑨ 草稿有「感谢」、⑤ 的署名占位字寫成「（請填入你的署名}」。原因：提示詞第 5 條要 AI 自己寫署名占位字，而提示詞前面剛好是 JSON（{triage_json}），AI 把 } 抄了進去。現在 prompts/05（與 `REPLY_PROMPT` 同步）改成「不要寫署名，系統會在信末加上署名欄」「只用繁體中文（台灣用語）」「不要大括號」；prompts/04 也加了「文字欄位只用繁體中文」。程式再把關：`toTraditional_` 只換一對一的常用簡體字（有歧義的后、系、干、面、里、台不換，「后续」「之后」這種詞才整個換），對照表外的簡體字只記一行提醒；`tidyPlaceholders_` 拿掉 { }、補上缺的】」、署名占位字一律由程式在信末加一行。判讀失敗（未判讀）的紀錄筆記重新判讀後，`renameFailedNote_` 用 file.setName 把檔名改成新的意圖（日期沿用、撞名加 -2），只改試算表記著、檔裡有這封信信件ID 的那一篇；試算表「知識庫筆記」跟著改，下一篇日報的連結就是新名稱（以前的日報連結不會自動改）。

**Q56.（fix/fast-free-model）OpenRouter 塞車時怎麼緊急切換？**
2026-11-26 實測，免費模型整批回 429（`limit_source: upstream_provider_shared_pool`，上游共用的量滿了），多建 OpenRouter key 沒用。程式現在看 key 的開頭自動換服務（`aiProvider_`）：`sk-or-` → OpenRouter；`AIza` → Gemini；其他 `sk-` → OpenAI。學員只要點 ① 貼另一把 key，不用改程式。當天順序：
1. 先等一兩分鐘、重按一次（上游塞車常常一下就好）；日報沒 AI 也會寄原始數據，秘書失敗的信貼「需人工」，不會遺失。
2. 已經有 Gemini key 的學員（[aistudio.google.com/apikey](https://aistudio.google.com/apikey)，免費額度以官網為準，查證日期 2026-11-26）：點 ① 貼上。對話框寫「AI 服務：Gemini」就成功。
3. 還是不行：講師發臨時 OpenAI key（付費，見下面的準備步驟），學員點 ① 貼上，對話框寫「AI 服務：OpenAI」。
4. 下課前提醒：臨時 key 下課就撤銷。回家點 ① 貼回自己的 OpenRouter／Gemini key；或留空，在「要沿用現在的 key 嗎？」選「否」，就會刪掉 key、關閉 AI。

講師臨時 OpenAI key 的準備（課前做好，課後收回）：
- 在 OpenAI 後台為這堂課**另建一個 project**，不要用你平常的 project。
- 幫這個 project 設 **USD 5 的用量上限（budget／limit）**；後台允許的話，模型只開 `gpt-4.1-mini`、`gpt-4o-mini`。
- 在這個 project 建一把 project key；**下課後立刻撤銷（revoke）**。
- 只當面給：寫在白板上，或投影幾秒就關掉。**不要**貼到 LINE 群組、任何聊天室、文件或 repo。
- 費用估計（以官網為準，查證日期 2026-11-26）：`gpt-4.1-mini` 每百萬 token 輸入 0.40 美元、輸出 1.60 美元（[Pricing](https://developers.openai.com/api/docs/pricing)）。秘書一封信（判讀＋回覆）約 2～3 千 token，約 0.0015 美元；日報摘要一次約 0.003 美元。30 人每人 10 封信再加幾次日報，約 0.5～1 美元，遠低於 5 美元上限。

**Q57.（fix/fast-free-model）三家 AI 服務的請求有什麼不一樣？為什麼選這些模型？**
key 存在指令碼屬性 `AI_API_KEY`（舊名稱 `OPENROUTER_API_KEY` 也認得；① 貼新 key 時改存新名稱、刪掉舊的，並清掉 `AI_PROVIDER`／`AI_BASE_URL`）。請求在 `aiPayload_`：OpenRouter 帶 `provider: { sort: 'latency' }`、`reasoning: { effort: 'none' }`、`max_tokens`，以及來源標示標頭；OpenAI 只帶 `model`、`messages`、`max_tokens`（gpt-5／o 系列改 `max_completion_tokens`），不帶 OpenRouter 的欄位（OpenAI 遇到不認得的參數回 400），標頭只有 Authorization；Gemini 走官方的 OpenAI 相容網址 `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`，帶最上層的 `reasoning_effort`（Gemini 3 以後不能完全關掉思考，用最低的 `minimal`；2.x 用 `none`）。判讀都帶 `response_format: json_object`。任何一家回 400（模型不收某個選項），同一個模型改送最單純的請求再試一次（Gemini 連 JSON 模式都拿掉，改靠 `parseJson_` 從文字取出）。Gemini 的 key 錯誤回 400 `API_KEY_INVALID`，程式當成「key 無效」，不重試。429 一律先換備用模型（OpenRouter 的「每天免費額度用完」例外，直接停），都失敗才需人工。
模型：Gemini 主要 `gemini-3.5-flash-lite`、備用 `gemini-3.5-flash`。2026-11-26 用真的 key 實測（信件①的判讀＋回覆）：3.5 Flash-Lite 判讀不到 1 秒、回覆約 1.5 秒，JSON 正確、回覆是繁體中文；3.5 Flash 判讀約 2 秒；`gemini-2.5-flash-lite` 對新帳號回 404（已不提供）；`gemini-2.5-flash` 官方標示已淘汰（2026-12-01 起轉到 3.5 Flash-Lite）；`*-latest` 別名會變動，不用。OpenAI 主要 `gpt-4.1-mini`、備用 `gpt-4o-mini`（沒有思考、便宜）。都可以用指令碼屬性 `AI_MODEL`／`AI_FALLBACK_MODEL` 換。

---

## 學員追問時的界線

- **不給投資建議**：學員問「那現在該買嗎」「這支會漲嗎」，一律回「這堂課只教怎麼把數字整理好，不做買賣判斷」。程式和提示詞也都禁止投資建議（`Code.gs:97`、`Templates.gs:121`）。
- **key 和密碼不進聊天室**：請學員截圖給你看錯誤時，先確認畫面上沒有 key、指令碼屬性的值、Gmail 密碼。看到就請他刪訊息、到 OpenRouter 重建 key。
- **範例信一律虛構**：課堂練習只用 `lab-assets/secretary/sample-emails.md`。學員想拿真的客戶信試，請他先改成虛構的公司、人名、金額，或改天用付費且不訓練的方案。
- **不保證外部服務**：Yahoo 端點是非官方的、免費模型與額度會變。被問「會不會一直免費」時，回「目前是，以官網為準」。
- **不現場改學員的程式**：學員想客製化，引導到 Q21～Q27 的「不改程式」做法；真的要改程式，請他課後自己備份再改。

---

## 尚未驗證（以官方文件為準）

| 項目 | 狀態 |
|---|---|
| 觸發器執行的是「最新存檔的程式」還是某個版本 | 官方版本說明頁沒寫，以官方文件為準 |
| 專案記錄（Project History）在沒有建立過部署作業的副本裡是否完全是空的 | 依官方說明推論（版本是建立部署作業時產生），未在學員副本實測 |
| Google 試算表的「版本記錄」是否包含附屬的 Apps Script 程式 | 未驗證，不要對學員承諾可用它還原程式 |
| 多帳號 Chrome 打開 Apps Script 時的確切錯誤畫面文字 | 彩排時遇到問題、無痕／訪客視窗可解，但錯誤頁面文字未記錄 |
| 範本的指令碼屬性會不會跟著「建立副本」帶走 | 未驗證；發連結前先清空範本的屬性 |
| clasp 目前的安裝方式與指令 | 以官方文件為準 |
| Apps Script 每日寄信上限等配額 | 以官方文件為準 |
