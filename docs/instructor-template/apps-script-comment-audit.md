# Apps Script 註解稽核

> 範圍：`lab-assets/apps-script/*.gs`（`appsscript.json` 是 JSON，不能寫註解，說明放在 `lab-assets/apps-script/README.md`）
> 稽核日期：2026-11-26；基準 main `cb420ff`；補強在 branch `docs/code-walkthrough-faq`
> 原則：**只動註解**，不改任何程式邏輯，也不改提示詞常數（`PROMPT_TEMPLATE`、`TRIAGE_PROMPT`、`REPLY_PROMPT`）。

## 目錄

- [評分方式](#評分方式)
- [總表](#總表)
- [逐檔說明](#逐檔說明)
  - [Code.gs](#codegs)
  - [Secretary.gs](#secretarygs)
  - [Templates.gs](#templatesgs)
  - [Vault.gs](#vaultgs)
- [驗證方式](#驗證方式)
- [沒有改、留給之後的建議](#沒有改留給之後的建議)

## 評分方式

每項 1～5 分：

| 項目 | 看什麼 |
|---|---|
| 檔頭說明 | 檔案最上面有沒有說清楚：這個檔案做什麼、流程、和其他檔案的關係 |
| 函式用途註解 | 每個函式上方有沒有一句「做什麼」（只有區段標題、沒有自己那一句的，算沒有） |
| 安全機制註解 | key 不外流、AI 關閉 0 次呼叫、數字來源、只建草稿、金額只從報價表、Yahoo 備援、不重複建草稿，這些地方有沒有寫明 |
| 白話程度 | 不懂程式的人讀註解能不能懂；行話（frontmatter、wikilink、scope、429）有沒有解釋 |

## 總表

| 檔案 | 檔頭說明 | 函式用途註解 | 安全機制註解 | 白話程度 | 補強前有用途註解的函式 | 補強後 |
|---|---|---|---|---|---|---|
| `Code.gs` | 5 → 5 | 3 → 5 | 4 → 5 | 4 → 4 | 約 34／52 | 52／52 |
| `Secretary.gs` | 5 → 5 | 3 → 5 | 4 → 5 | 4 → 4 | 約 14／23 | 23／23 |
| `Templates.gs` | 4 → 4 | 2 → 5 | 2 → 4 | 3 → 4 | 約 7／16 | 16／16 |
| `Vault.gs` | 5 → 5 | 4 → 5 | 3 → 4 | 4 → 4 | 5／6 | 6／6 |

（箭頭左邊是補強前，右邊是補強後）

## 逐檔說明

### Code.gs

**補強前**
- 檔頭很完整：流程、安全、第一次使用、檔案分工都有。
- 約 18 個函式沒有自己的用途註解：`onOpen`、`setupWizardSteps_`、`menuSendNow`、`menuChooseTemplate`、`menuEnableDaily`、`menuDisableDaily`、`sendDailyReport`、`getTemplateKey_`、`buildPrompt_`、`removeTriggers_`、`friendlyError_`、`logError_`、`getProp_`、`round2_`、`roundTo_`、`rawTable_`、`secretaryMarkdown_`（`onOpen`、`sendDailyReport`、`buildPrompt_` 只有區段標題）。
- `buildAiSummary_` 的註解寫「關閉 AI 或沒有 key 時…的說明」，只講到一個分支，容易誤會這個函式只在 AI 關閉時用。
- 沒有說明的數值：錯誤訊息只取 160 字、Yahoo `range=5d` 與 `User-Agent`、`muteHttpExceptions`。
- 匯率 `#N/A` 的原因沒有寫在程式裡。
- 指令碼屬性散在各處，沒有一份清單。

**補強內容**
- 檔頭加「指令碼屬性」清單（`OPENROUTER_API_KEY`、`AI_ENABLED`、`REPORT_TO`、`REPORT_TEMPLATE`、`OPENROUTER_MODEL`／`OPENROUTER_FALLBACK_MODEL`、`VAULT_SYMBOL_FOLDER`、`VAULT_ROOT_ID`）。
- 上述函式各補一句用途；`buildAiSummary_` 改寫成完整說明（AI 關閉 0 次呼叫、失敗退回原始數據、數字核對）。
- `YAHOO_FALLBACK` 上方加匯率 `#N/A` 的確認原因（2026-11-26，`GOOGLEFINANCE` 不接受 `CURRENCY:` 加 `"price"`）。
- 一鍵設定的 AI 測試前註明「AI 關閉時完全不呼叫 OpenRouter」。
- 160 字、`range=5d`、`User-Agent`、`muteHttpExceptions`、`REPORT_TIMEZONE` 各加一行說明。
- `logError_` 註明「不會記 key」。

**白話程度維持 4 分**：仍有 `frontmatter`、`HTTP 429` 等詞，但都在講師導讀（`instructor-code-walkthrough-faq.md`）裡解釋，程式註解不再展開。

### Secretary.gs

**補強前**
- 檔頭完整，含隱私提醒與七個步驟。
- 沒有用途註解：`menuProcessSecretary`、`menuEnableSecretary`、`menuDisableSecretary`、`processSecretaryMail`、`triageEmail_`、`draftReply_`、`quoteText_`、`buildQuoteMarkdown_`、`logSecretary_`、`getOrCreateLabel_`（其中幾個只有區段標題）。
- **最關鍵的一行 `msg.createDraftReply(body)` 沒有註解**說明它只建草稿、不寄出。
- `processSecretaryMail` 開頭的 AI 關閉判斷沒有註明「0 次呼叫、標籤不動」。
- 沒有說明的數值：`.slice(0, 10)`、`getThreads(0, 50)`、`getRange(…, 7)`、金額 `Math.round(… * 100) / 100` 與稅額取整。

**補強內容**
- 上述函式各補一句用途；`triageEmail_` 註明「只送品項名稱、不送單價，內文只送前 MAX_BODY_CHARS 字」。
- `createDraftReply` 上方加「安全：只建立草稿，不會寄出」。
- AI 關閉判斷加「安全：0 次 AI 呼叫、不讀信、標籤不動」。
- 10、50、7 欄、四捨五入與稅額取整各加一行說明。

### Templates.gs

**補強前（最弱的一個檔案）**
- 檔頭清楚（只排版、不產生數字、怎麼加第四種版面），但沒提頁尾免責聲明在哪。
- 一半的函式沒有用途註解：`wrapHtml_`、`briefingText_`、`h2_`、`table_`、`bigNumber_`、`secretaryOff_`、`pctHtml_`、`fmtNum_`、`esc_`。
- **`esc_` 是安全機制**（AI 摘要、信件主旨、客戶名稱放進 HTML 前的跳脫），卻完全沒有說明。
- `table_` 不會自己跳脫，呼叫端要先處理，沒寫出來。
- 顏色常數只有第一個有註解。

**補強內容**
- 上述函式各補一句用途。
- `esc_` 加「安全」說明；`table_` 註明 rows 要先經過 `esc_` 或 `fmtNum_`。
- `wrapHtml_` 註明「不構成投資建議」「AI 草稿不會自動寄出」寫在頁尾、三種版面都有。
- `DEFAULT_TEMPLATE` 說明預設值與指令碼屬性 `REPORT_TEMPLATE` 的對應；灰色、米色常數加說明。

**安全機制只到 4 分**：HTML 是用字串拼起來的，哪些地方已跳脫要靠讀者逐行確認；要更好需要改程式結構，不在這次「只改註解」的範圍。

### Vault.gs

**補強前**
- 檔頭完整，寫明「已經存在的檔案不會被覆蓋」。
- 只有 `getSubFolder_` 沒有用途註解。
- 「不覆蓋」的實際判斷那一行沒有註解；`VAULT_ROOT_ID` 是直接寫在程式裡的字串、沒說明為什麼用 ID 而不是名稱找資料夾；`STARTER_FILES` 的欄位沒說明。

**補強內容**
- `getSubFolder_` 補用途；不覆蓋的那一行加「安全」註解；`writeVaultFile_` 註明一律從 `FinLab-Vault` 往下找。
- `VAULT_ROOT_NAME` 說明「之後靠 `VAULT_ROOT_ID` 找回來，改名也找得到」；`STARTER_FILES` 說明 `path`／`content` 欄位。

## 驗證方式

1. **只動註解**：下面這行指令沒有輸出（新增或刪除的行全部是 `//`、`/*`、`*`、`*/` 或空行）：
   ```bash
   git diff -U0 lab-assets/apps-script | grep -E '^[+-][^+-]' | grep -vE '^[+-]\s*(//|/\*|\*|\*/|$)'
   ```
2. **非註解內容與 main 完全相同**：把 main 和補強後的檔案各自拿掉註解行，逐位元比對（`cmp`），四個檔案都一致；提示詞常數的每一行都是字串、不是註解，所以也證明提示詞沒動。
3. **語法檢查**：四個檔案各複製成 `.js` 後跑 `node --check`，全部通過。
4. 唯一刪除的一行是 `buildAiSummary_` 原本的單行註解，換成較完整的多行註解。

diff 統計：4 個檔案，新增 90 行、刪除 1 行（`Code.gs` +44／-1、`Secretary.gs` +22、`Templates.gs` +20、`Vault.gs` +5）。

## 沒有改、留給之後的建議

這些需要改程式或文字，不在這次「只改註解」的範圍：

- 選單文字寫死「③ 開啟每日 08:00 自動寄送」（`Code.gs` 的 `onOpen`），改了 `TRIGGER_HOUR` 選單不會跟著變。可以改成用 `TRIGGER_HOUR` 組字串。（2026-11-26 已處理：預設改成 7 點，選單、③ 的對話框與觸發器都跟著指令碼屬性 `REPORT_HOUR`，沒設或填錯就用 `TRIGGER_HOUR`。）
- `Code.gs` 一鍵設定對話框寫「分享表格也看不到」key，但有編輯權的人其實看得到指令碼屬性（README 寫得比較精確）。建議改成「只分享檢視權限的話看不到」。這是程式裡的字串，所以這次沒動。
- `AI_ENABLED_PROP` 的行尾註解寫「也接受 on／off」，實際上程式只認 false／off／0／no 為關閉，其他值（含 on）在有 key 時都算開啟。結果一樣，只是說法可以更精確；這是程式碼行的行尾註解，改了會讓「只動註解」的檢查指令誤判，所以這次沒動。
- 「完整」版信件沒有印「美股休市」字樣（只有精簡、表格版有），見講師實測紀錄。（之後已修好：三種版面都有休市行，FU#3。）
- `getVaultRoot_` 的 `'VAULT_ROOT_ID'` 可以改成像 `VAULT_SYMBOL_FOLDER_PROP` 一樣的常數。
