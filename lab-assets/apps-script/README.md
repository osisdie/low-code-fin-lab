# Apps Script：每日財經報告＋商務秘書

一份 Google Sheet 就是整個「AI 助理」：每天早上寄一封「今日總覽」（財經數字＋秘書待辦，版面任選）、每天記一列「日報紀錄」、把日報存進 Obsidian 知識庫，並幫你把客戶來信變成回覆草稿與報價單草稿。**全部免費，只需要一個 Google 帳號。** AI 摘要再加一把免費的 OpenRouter key（不用綁卡）；（OpenRouter 塞車時，也可以改貼免費的 Gemini key，見「[AI 服務：OpenRouter、Gemini、OpenAI](#ai-服務openroutergeminiopenai)」。）沒有 key、或把指令碼屬性 `AI_ENABLED` 設為 `false` 時，每日總覽仍會寄出原始數據，只是不會呼叫 AI。

| 檔案 | 做什麼 |
|---|---|
| `Code.gs` | 選單、一鍵設定、今日總覽（讀表 → 補抓 BTC／黃金 → AI（OpenRouter 免費模型）整理 → 加上秘書待辦 → 寄信 → 記「日報紀錄」→ 存成 Markdown，含程式算的「今日重點」與前後一天連結） |
| `Templates.gs` | 今日總覽的三種信件版面：精簡／完整／表格（只排版，不產生數字） |
| `Vault.gs` | 在你的雲端硬碟建立 `FinLab-Vault`（Obsidian 知識庫）與起始檔案；自動建立／更新 `標的/` 筆記（欄位說明、走勢圖、近期走勢表）與 `客戶/` 筆記，只換程式產生的段落，不動你寫的字 |
| `Secretary.gs` | 商務秘書：讀「AI秘書」標籤的信 → Gmail 回覆**草稿**＋每封信一篇秘書紀錄 `.md`（有報價再加報價單草稿）＋「秘書紀錄」一列；狀態（待確認草稿／需人工／已回覆／已捨棄／略過／不需回覆）每次執行自動更新（不會寄出任何信） |
| `appsscript.json` | 時區（Asia/Taipei）與權限清單 |

## 路線一（主線）：講師的「建立副本」連結，不用碰程式

1. 用**個人 Gmail 帳號**登入 Google（公司 Workspace 帳號可能被管理員擋掉 Apps Script 或 Gmail 權限）。
2. 打開講師提供的連結（網址結尾是 `/copy`）→ 按 **建立副本**。你會得到一份自己的 Sheet，裡面已經有「數據」「報價表」分頁和全部程式。
3. 重新整理頁面，等幾秒，上方會出現選單 **📰 我的 AI 助理**。
4. 點 **① 一鍵設定（第一次用）**：
   - 跳出「需要授權」→ 選你的帳號。若 Google 要你在手機上確認是本人，按「是」後再點一次 ①。
   - 出現「**Google 尚未驗證這個應用程式**」→ 點 **進階** → **前往「…」（不安全）**。這是因為程式是你自己這份副本、沒有送 Google 審查，不是病毒；權限清單見下方說明。
   - 權限清單可以逐項勾選：**請全部勾選**（或按「全選」）再按 **允許**。少勾的話，程式會在用到時再跳一次授權。
   - 授權完如果沒有跳出貼 key 的對話框，**再點一次 ① 一鍵設定**（第一次點選單常常只會跳授權）。
   - 貼上 OpenRouter API key → 確定。程式**先測試新 key，成功才存**：key 被拒絕（例如貼錯，401）就不存，原本的 key 照舊；帳戶點數不足（402）、key 被停用或外流（403）也一樣不存；只是 AI 服務這次沒回應成功（429、今天額度用完、上游忙碌、逾時等）時 key 本身沒問題，原本沒有 key 就直接存好、在「設定完成」對話框寫出原因，原本有 key 會問你「是」換新的、「否」留舊的。還沒有 key、或想先只用原始數據的話，**這裡可以留空**：程式會關閉 AI 摘要，仍會建立知識庫資料夾。之後要開啟，再點一次 ① 貼上 key 即可。取得 key 的步驟見下方「[取得 OpenRouter key](#取得-openrouter-key免費不用綁卡)」。
   - 看到「設定完成 ✅」，雲端硬碟會多一個 `FinLab-Vault` 資料夾（已經有的話對話框寫「沿用」；你在雲端硬碟改過名也沒關係，程式依資料夾 ID 找，②、↻、⑤ 的對話框會寫實際名稱）（含 `日報`、`秘書`、`筆記`、`客戶`、`標的`）。已經有 `FinLab-Vault` 的話：沒改過的舊版起始檔（首頁、每日筆記範本、秘書總覽、標的說明）會換成新版；你改過的不覆蓋，新版另存成「名稱（新版）」，對話框會列出來請你比較（`Vault.gs` 的 `STARTER_PREVIOUS` 記著舊版內容的雜湊）。
5. 點 **② 立即寄一封今日總覽** → 到信箱看信，與 Google Finance／CoinGecko 網頁核對數字；試算表會多一個「日報紀錄」分頁。
   - 只想更新數字、不想收信時，點 **↻ 只更新數字與知識庫（不寄信）**：一樣會抓數字、寫「日報紀錄」、存日報 `.md`，只是不寄信。AI 開著的話，每按一次會用掉 1～2 次免費額度（以官網為準，查證日期 2026-11-24）；AI 摘要失敗（例如額度用完）時，今天的日報 `.md` 會被改寫成只有原始數據。
6. 點 **🎨 寄三種版面樣張給我** 比較，再用 **🎨 選擇信件版面** 選一種（預設「完整」）。
7. 點 **③ 開啟每日 07:00 自動寄送**（預設早上 7 點；想換時間見下方 `REPORT_HOUR`）。
8. （Stage 4）照 [`../secretary/sample-emails.md`](../secretary/sample-emails.md) 寄練習信給自己（先寄基本 3 封，共 12 封）、貼上「AI秘書」標籤 → 點 **⑤ 秘書：處理「AI秘書」標籤的信**（一次最多 5 封，超過就再按一次）。

## 路線二（備援）：自己貼程式

講師連結失效，或想從空白開始時使用。

1. 建立新的 Google Sheet，依 [`../sheet-template/README.md`](../sheet-template/README.md) 建好 **數據** 與 **報價表** 分頁，確認「數據」C 欄出現數字，匯率也要有（C 欄公式是 `=IFERROR(GOOGLEFINANCE(B2,"price"),IFERROR(GOOGLEFINANCE(B2),IF(OR(F2="",LEFT(H2,14)="Google Finance"),"",F2)))`、E 欄是 `=IFERROR(GOOGLEFINANCE(B2,"changepct"),IF(OR(G2="",H2="Google Finance"),"",G2))`；匯率的 D 欄空白是正常的，漲跌由程式向 Yahoo 補，第一次執行後 E 欄會顯示）。舊副本換公式的方法見 sheet-template README「舊副本怎麼換成新公式」（可執行 `upgradeDataSheetFormulas`）。
2. 選單 **擴充功能 → Apps Script**。把預設 `Code.gs` 換成本資料夾的 `Code.gs`；左側 **＋ → 指令碼** 新增 `Vault`、`Secretary`、`Templates` 三個檔案，貼上對應內容。
3. 左側 **專案設定（齒輪）→ 勾選「在編輯器中顯示『appsscript.json』資訊清單檔案」**，把內容換成本資料夾的 `appsscript.json`。
4. 存檔，回到 Sheet 重新整理，之後就跟路線一的第 3 步一樣。

> 想手動設定也可以：**專案設定 → 指令碼屬性**，新增 `AI_API_KEY`（舊名稱 `OPENROUTER_API_KEY` 也認得）。（選填）`AI_ENABLED` 設為 `false`（也接受 `off`／`0`／`no`）會關閉 AI 摘要，即使已經有 key 也不會呼叫 OpenRouter；每日總覽改寫「AI 摘要已關閉，以下為原始數據。」，秘書選單 ⑤⑥ 會跳出說明而不是失敗。不設這個屬性時：有 key 就開啟，沒有就關閉。（選填）`VAULT_SYMBOL_FOLDER` 是知識庫裡追蹤項目筆記的資料夾名稱，預設「標的」（股票、匯率、加密貨幣都放這裡）；改名後再跑一次「① 一鍵設定」會建立新資料夾，請自行把舊筆記移過去。若 vault 根目錄裡已經有舊連結（例如 `[[USD_TWD]]`）建出來的標的筆記，請自行移到 `標的/`（或你設定的 `VAULT_SYMBOL_FOLDER`）。（選填）`REPORT_TO` 是收件信箱，不填就寄給自己；（選填）`AI_MODEL`／`AI_FALLBACK_MODEL` 是主要／最後備用模型（OpenRouter 另有 `OPENROUTER_SECONDARY_MODEL`；舊名稱 `OPENROUTER_MODEL`／`OPENROUTER_FALLBACK_MODEL` 也認得），不填就用 `Code.gs` 最上方的預設值；（選填）`AI_PROVIDER`、`AI_BASE_URL` 見「AI 服務」一節；`REPORT_TEMPLATE` 是版面（`compact`／`full`／`table`），用選單選比較方便。（選填）`REPORT_HOUR` 是每天幾點寄（0～23 的整數，台灣時間，例如 `6`），不填或填錯就用預設 7 點（`Code.gs` 的 `TRIGGER_HOUR`）；**改完要再點一次「③」才會換時間**，選單上的時間要重新整理試算表才會跟著變。建議設在早上 6～11 點（美股前一晚已收盤）：設在晚上 10 點到清晨 5 點，美股可能還在交易，數字會是盤中的；中午到晚上，「美股休市」的說明可能不準。

## 取得 OpenRouter key（免費，不用綁卡）

1. 打開 [openrouter.ai](https://openrouter.ai)，右上角 **Sign in** → 選 **Continue with Google**，用你的 Google 帳號登入。
2. 打開 [Keys 頁面](https://openrouter.ai/settings/keys)（右上角頭像 → **Keys**）→ 按 **Create**（或 Create API Key）。
3. 名稱隨意填（例如 `finlab`），額度上限（Credit limit）留空即可 → 建立。
4. 畫面上會出現一串 **`sk-or-` 開頭** 的 key，**只會顯示這一次**：按複製，直接貼進「① 一鍵設定」的對話框。不要貼到聊天室、表格或截圖。
5. 不用儲值、不用綁信用卡：本程式只用名稱結尾是 `:free` 的免費模型與 `openrouter/free`。
6. 隱私設定（以官網為準，查證日期 2026-12-11）：能用哪些免費模型，跟 [隱私設定](https://openrouter.ai/settings/privacy) 有關。開啟「Free model training」，比較快的主要模型 `nvidia/nemotron-3.5-super-vl:free` 才能用（沒開會回 404「Free model training violation」）；不開也可以，程式自動改用下一個模型，只是比較慢。開了之後提供者可能保留或用送出的內容訓練模型，**只送課堂的虛構練習信**，不要送真實客戶信、個人資料或公司機密。**課後要處理真實客戶信前，回 OpenRouter 隱私設定把 Free model training 關掉（或改用不會拿資料訓練的付費方案）。**

### 免費額度（以官網為準，查證日期 2026-11-24）

依 OpenRouter 官方 [Limits 文件](https://openrouter.ai/docs/api/reference/limits)，使用免費模型（ID 結尾是 `:free`）時：

| 帳號累計購買點數 | 每分鐘 | 每天 |
|---|---|---|
| 少於 10 美元（學員一般是這種） | 20 次 | 50 次 |
| 至少 10 美元 | 20 次 | 1000 次 |

- 每天的次數依 UTC 計算，也就是台灣時間每天早上 8 點重置。
- 日報預設早上 7 點寄，用的是**前一天（UTC）剩下的額度**：前一天如果把 50 次用完，7 點那封會沒有 AI 摘要，改寄原始數據；8 點過後按「② 立即寄一封」或「↻ 只更新」就會有。
- 多開帳號或多建 key 不會增加額度（官方說明額度是整體控管）。
- 本課程的用量：每天日報約 1～2 次（主要模型失敗才多 1 次；按「②」或「↻ 只更新」也一樣），一鍵設定測試 1 次，秘書每封信 2 次（每次最多 5 封）。正常練習遠低於每天 50 次；若同一天反覆按 ⑤ 或樣張，可能用完，隔天就恢復。
- 免費模型名單：[openrouter.ai/models?max_price=0](https://openrouter.ai/models?max_price=0)；`openrouter/free` 說明：[Free Models Router](https://openrouter.ai/docs/guides/routing/routers/free-router)。
- 如果出現「找不到可用的模型（404）」，可能是你在 OpenRouter [隱私設定](https://openrouter.ai/settings/privacy) 排除了會保留資料的提供者，導致沒有免費模型可用；調整設定或改用別的免費模型即可。

## AI 服務：OpenRouter、Gemini、OpenAI

「① 一鍵設定」貼什麼 key，程式就用哪一家（看 key 的開頭自動判斷），對話框會寫出「AI 服務：…」。要換回來，再點一次 ① 貼另一把 key；留空會問你要沿用舊 key，還是刪掉它、關閉 AI 摘要。

| 服務 | key 開頭 | 費用 | 預設模型（主要 → 備用） | 誰用 |
|---|---|---|---|---|
| OpenRouter | `sk-or-` | 免費模型，不用綁卡 | 見下方「已知限制」 | 課堂主線 |
| Gemini（Google AI Studio） | `AIza` | 有免費額度（以官網為準，查證日期 2026-11-26：[Pricing](https://ai.google.dev/gemini-api/docs/pricing)） | `gemini-3.5-flash-lite` → `gemini-3.5-flash` | OpenRouter 塞車時，學員自己的免費備案 |
| OpenAI | 其他 `sk-`（例如 `sk-proj-`） | **付費** | `gpt-4.1-mini` → `gpt-4o-mini` | 講師的緊急備案 |

- **取得 Gemini key**：用 Google 帳號打開 [aistudio.google.com/apikey](https://aistudio.google.com/apikey) → **Create API key** → 複製（`AIza` 開頭）→ 貼進「① 一鍵設定」。免費方案的輸入可能被 Google 用來改善產品（以官網為準），一樣只用虛構信件練習。2026-11-26 實測：秘書判讀＋回覆一封信各 1～2 秒內完成、回覆是繁體中文。
- **OpenAI key 要付費，用量記在建立 key 的帳號**：絕不分享、不貼進聊天室或文件；請在 OpenAI 後台幫這把 key 所屬的專案設定用量上限（budget），用完就撤銷（revoke）。講師現場提供的臨時 key，下課後就會失效：再點一次 ① 貼回自己的 OpenRouter／Gemini key，或留空並選「否」關閉 AI。
- 三家都用同一種「chat completions」請求，但欄位不同：OpenRouter 帶 `provider`、`reasoning`；Gemini 帶 `reasoning_effort`（Gemini 3 以後的模型不能完全關掉思考，用最低的 `minimal`）；OpenAI 兩者都不帶（OpenAI 遇到不認得的欄位會回 400），gpt-5 系列改用 `max_completion_tokens`。
- 都失敗時的處理一樣：429（額度或忙碌）先換備用模型，都失敗才寄原始數據／貼「AI秘書/需人工」；key 無效不重試。
- 進階覆寫（指令碼屬性）：`AI_PROVIDER`（`openrouter`／`gemini`／`openai`，不想依開頭判斷時）、`AI_BASE_URL`（換成相容 OpenAI 格式的其他網址，寫到 `/v1` 即可）、`AI_MODEL`、`AI_FALLBACK_MODEL`。在 ① 貼新 key 時，`AI_PROVIDER`、`AI_BASE_URL` 會被清掉，改回自動判斷。

## 出錯了怎麼辦？

選單功能出錯時會跳出中文說明，同時在試算表多一個 **錯誤紀錄** 分頁（時間、在做什麼、錯誤訊息）。需要協助時，把那一列給講師看就好，不用打開程式編輯器。

## 這些權限是做什麼的？

| 權限（授權畫面的說法） | 為什麼需要 |
|---|---|
| 查看及管理這份試算表 | 讀「數據」「報價表」 |
| 以你的名義傳送電子郵件 | 寄日報給你自己（MailApp） |
| 讀取、撰寫、傳送及永久刪除 Gmail 郵件 | 秘書讀「AI秘書」標籤的信、換標籤、建立草稿。Apps Script 的 Gmail 功能（GmailApp）需要這個權限；**本程式不會寄出或刪除任何客戶信件**，原始碼就在 `Secretary.gs` 可以檢查 |
| 查看、編輯、建立及刪除你所有的 Google 雲端硬碟檔案 | 建立 `FinLab-Vault`、寫入日報與報價單。Apps Script 的雲端硬碟功能（DriveApp）建立資料夾與檔案一定要這個權限，沒辦法只要「本程式建立的檔案」；**本程式只會讀寫 `FinLab-Vault` 裡的檔案**，原始碼就在 `Vault.gs` 可以檢查 |
| 連線到外部服務 | 呼叫 AI 服務（OpenRouter，或你貼的 Gemini／OpenAI key）、CoinGecko、Yahoo Finance |
| 在試算表中顯示提示與選單、管理觸發條件 | 一鍵設定的對話框、每天自動執行 |

不想用了：到 [Google 帳戶 → 安全性 → 第三方存取](https://myaccount.google.com/permissions) 移除這個專案的存取權，再刪掉這份 Sheet。

## 安全提醒
- 寄信與讀信都用你自己的 Google 帳號**授權**，**不需要、也不要輸入 Gmail 密碼**。
- key 只放在「指令碼屬性」（一鍵設定會幫你存）；不要貼進程式碼、表格、聊天室或截圖。key 外洩請到 [OpenRouter Keys 頁面](https://openrouter.ai/settings/keys)（Gemini：[AI Studio](https://aistudio.google.com/apikey)；OpenAI：[API keys](https://platform.openai.com/api-keys)）刪除重建。**OpenAI key 是付費的**，外洩會直接花到錢，務必設用量上限。
- 分享這份 Sheet 前要知道：拿到**編輯權**的人可以看到 Apps Script 與指令碼屬性。只分享「檢視」權限，或乾脆不分享。
- **信件與數據會經過 OpenRouter 送到免費模型的提供者，部分提供者可能保留或用輸入資料訓練模型**（依各提供者條款，以官網為準：[Provider Logging](https://openrouter.ai/docs/guides/privacy/provider-logging)）。OpenRouter 本身預設不儲存提示內容（[Data Collection](https://openrouter.ai/docs/guides/privacy/data-collection)）。秘書功能請用虛構信件練習；真實客戶信件與報價請改用付費且不訓練的方案，或保留人工處理。

## 已知限制
- 美股休市只能判斷週末，**無法自動判斷美國國定假日**；假日當天數字會是前一交易日，信中的「原始數據」可供核對。休市時三種版面的最上面、純文字信與日報 `.md` 的「今日重點」都會寫「美股今日休市（沿用 X 收盤數字）」（X 由程式算）。台灣週六早上的日報看的是美東週五的收盤，算「開盤」；台灣週六下午 1 點以後、週日、週一早上算「休市」。
- 知識庫的寫入次數：每天日報 1 次、前一篇日報補「後一天」連結 1 次、每篇標的筆記最多 1 次（走勢圖每天多一天，內容一樣就不寫）；秘書每封信 2～4 次（紀錄、客戶筆記、報價單）。追蹤項目很多（例如 50 個以上）時，每天的執行時間會多幾十秒，仍在 Apps Script 每次 6 分鐘的上限內。
- 標的筆記的走勢圖用 Obsidian 內建的 Mermaid（`xychart-beta`），第一次要在 Obsidian 按 **Allow**；近期走勢表用 Bases（Obsidian 1.9 以上）。
- 秘書的推銷／感謝判斷靠關鍵字（`Secretary.gs` 的 `NO_REPLY_RULES`），只在 AI 判成「其他」時才用；信裡有提問或請求就一律寫草稿，推銷要強關鍵字（取消訂閱、unsubscribe、退訂）或兩個以上的廣告用語，引用的舊信不算。判成「略過」「不需回覆」的信會列在隔天的今日總覽。
- 回覆草稿的承諾檢查（中文、英文都有）：退款／賠償（`REFUND_PROMISE_RE`，含「happy to refund」「Your deposit will be returned」「credit your account」「money back」）、折扣／免費／保證／交期（`PROMISE_RE`；英文的 discount 這個字只要出現在【需人工確認…】標記外面就算，寧可多抓，另有 free、no charge、waive、reduced rate、special pricing、「will be delivered on Dec 5」「launch by mid-December」「in two weeks」「within 10 business days」「Delivery is expected on…」）、金額（`flagAmounts_`，含 USD／NTD／EUR、€、5k、five thousand dollars）、說某件事「已經」做了或提出具體時段（`ACTION_CLAIM_RE`，例如「已完成審核」「可於 11/13 上午安排」；英文 `ACTION_CLAIM_EN_RE`「we have confirmed」「has been scheduled」「Your order is confirmed」，同一個子句前面有 once／after／when／until／if 的不算（中間隔了逗號就算），與 `TIME_OFFER_EN_RE`「Dec 5 at 2 pm」「Thursday morning」「2pm tomorrow」；提示詞 prompts/05 第 6、7 條也禁止這樣寫）。對到只會在草稿最上面加【需人工確認】、狀態改成「需人工」，不會改字。**這只能降低風險，不保證抓到所有寫法**，寄出前一定要人工讀過。
- 秘書紀錄的狀態更新：每次最多 20 筆還沒結案的紀錄（`REFRESH_MAX_PER_RUN`）、最多 120 秒（`REFRESH_TIME_BUDGET_MS`），輪流檢查（指令碼屬性 `SECRETARY_REFRESH_CURSOR` 記住上次停在哪，程式自動寫入）。認草稿用「草稿ID」，使用者刪掉草稿開頭的標記也認得；舊版「秘書紀錄」分頁的列沒有「信件ID」，不會被更新。
- 寫進「秘書紀錄」的文字若以 `=`、`+`、`-`、`@`（或 tab、換行）開頭，前面會加 `'`，試算表不會把它當成公式。同一封信更新同一列時，只一格一格寫程式的欄位，你自己加的欄位（公式、「00123」這種文字）不會被動到。
- 秘書每次執行最多處理 5 封（`MAX_THREADS_PER_RUN`）；實測免費模型一封約 40～75 秒（寫草稿要 2 次 AI），5 封一輪約 4 分鐘。開始下一封前會估時間：已用時間 + max(90 秒, 這一輪平均每封 × 1.3) 超過 330 秒就不開始（`secretaryNextTooLong_`），
- （以下是 OpenRouter 的情況；Gemini、OpenAI 的差異見「AI 服務」一節。）AI 呼叫都帶 `max_tokens`（`AI_MAX_TOKENS`：摘要 6000、判讀與回覆 4000，遠大於實際輸出）、`reasoning: { effort: 'none' }`（關掉思考）與 `provider: { sort: 'latency' }`（優先回應快的提供者）。推理模型的思考也算在 max_tokens 裡：實測上限 800 時，openrouter/free 挑到的推理模型把額度用在思考、回覆空白（finish_reason: length）。現在遇到「回覆空白＋length」或 400（模型不接受這些欄位），會先用同一個模型、不帶 max_tokens／reasoning 再試一次（時間允許時），才換備用模型。實測偶爾一次呼叫會卡約 5 分鐘、沒有錯誤；`UrlFetchApp` 沒有逾時設定，所以改成：這一輪過了 250 秒就不開始寫回覆草稿（信留著標籤，下次從頭處理），過了 300 秒 AI 失敗就不試備用模型。日報摘要主要模型花超過 200 秒才失敗，就直接寄原始數據。若 ⑤ 還是跳出「超過執行時間上限」，再按一次 ⑤：完成的信保留，沒完成的重試。
- 秘書每次執行另有硬上限：約 270 秒後不再開始處理新的一串信（`SECRETARY_RUN_LIMIT_MS`），回頭檢查舊紀錄最多 min(120 秒, 剩下時間 − 90 秒保留給新信)。沒處理到的信標籤不動，下次再處理。順序是「建草稿 → 寫紀錄 → 換標籤」；萬一建好草稿後中斷，下次會補寫紀錄，不會建第二封草稿。
- 繁體中文與占位字由程式再把關：回覆草稿、判讀結果的文字欄位與日報摘要經過 `toTraditional_`（只收一對一、不會誤改的常用簡體字，例如 谢→謝、们→們；后、系、干、面、里、台這類有歧義的字不換，「后续」這種詞才整個換）；對照表外的簡體字只記一行提醒、不擋下。回覆草稿再經過 `tidyPlaceholders_`：拿掉 { }、補上缺的】與」、署名欄一律由程式在信末加一行「（請填入你的署名）」（英文草稿是 `SIGNATURE_PLACEHOLDER_EN`「(Your name and company)」，AI 自己寫的 [Your Name] 這類占位字會拿掉，「Best regards, [Your Name]」也是）。判讀失敗（未判讀）的紀錄筆記重新判讀後，檔名改成新的意圖（`renameFailedNote_`，撞名加 -2），試算表的「知識庫筆記」跟著改。
- 回覆語言跟著客戶：`detectLanguage_` 看最新一封來信去掉引用舊信、署名（最後一段短行）與免責聲明後的內文；回覆或轉寄的主旨（Re:、Fwd:）不看，其他主旨只在內文太短時才看；轉寄的人只寫了「FYI」「請幫忙回覆」這種短句時，改看轉寄進來的客戶原信。漢字每字算 0.5、中文標點每個算 1，英文單字每個算 1，中文分數 ≥ 英文就是 `zh-Hant`（繁體中文），否則 `en`；日文假名、韓文明顯時先用英文並加【需人工確認】。結果寫進判讀結果的 `language`，回覆提示詞（prompts/05 第 1 條）照著寫。由程式判斷、不靠 AI 猜，同一封信每次結果都一樣。信末報價明細（`quoteText_` 與 `QUOTE_LABELS`）跟著換中文／英文標籤；品項名稱與單位是報價表的資料，原樣顯示、不翻譯。`DRAFT_MARK` 與【需人工確認…】是給寄件人看的，兩種語言都用中文。
- 有附報價明細時，AI 偶爾把「報價明細請見信末」（英文「Please see the quotation details below.」）寫兩次；程式只留第一句，之後重複的拿掉（`stripQuoteMentions_`，句子裡的【需人工確認】標記照樣保留）。
- 客戶名稱由程式把關（`resolveCustomer_`、`canonicalCustomer_`）：AI 依提示詞從內文署名找「公司 聯絡人」；程式拿掉信箱、網址、引號，最多 40 個字；如果是你自己（帳號信箱、別名、你寄出的信的顯示名稱）就改看信末署名（最後一行；倒數兩行都是短署名、上面緊貼著（或隔一個空行）「Best regards」「敬祝」這類結尾敬語時，合成「公司 聯絡人」；只有空行或問候語不算，避免把沒加標點的內文併進名字，例如「Emily Chen／Harbor Lane Studio」→「Harbor Lane Studio Emily Chen」），再找不到就是「未署名客戶」。之前處理失敗（意圖「未判讀」）的信重試成功時，客戶改用這次 AI 判讀的名稱，紀錄、客戶筆記、秘書筆記檔名與報價單檔名都用同一個名字；但這次只得到「未署名客戶」這類占位名稱時，保留原本的名字。換名後，舊名字的客戶筆記如果沒有任何紀錄在用、內容也和程式建立時一模一樣，會丟進雲端硬碟的垃圾桶（30 天內可還原）；你改過的不動。送給 AI 的寄件人只有顯示名稱，不含信箱；摘要、原因、主旨裡的信箱寫進筆記與試算表前會換成「（信箱已隱藏）」。同一位客戶的不同寫法（空白、全形半形、標點、結尾稱謂，或一個是另一個的開頭）會合併成比較長的那個名稱，之前的紀錄一起改；名稱開頭剛好一樣的不同客戶也會被合併，這是已知的取捨。
- 秘書只回「來信」：不是你（帳號、別名）寄的信，或這串信的第一封、而且是你寄給自己的（課堂練習信）。你自己寄出的其他信（例如已經寄出的回覆）絕不會被拿來寫草稿。重新貼「AI秘書」標籤時，沒有比「最後來信」與你最後一次寄出更新的來信，就直接移到「已處理」（不呼叫 AI、紀錄不動）；客戶在你回覆後又來信，就回覆最新那封、在原紀錄加「追蹤紀錄」（同一列、同一篇筆記、主旨照舊）。想從頭重寫：刪掉舊草稿與「秘書紀錄」那一列再貼標籤。
- 報價單草稿同一天、同一位客戶已經有一份：只有同一封信而且狀態還是「待確認」才覆寫；已確認的或別封信的，另存 `-2`、`-3`。
- Yahoo Finance 圖表端點為非官方公開端點，可能變動或限流；失敗時該項目顯示「查無資料」。匯率的現價來自 Google Finance，漲跌幅由 Yahoo 補（Google 不提供匯率的前一收盤與漲跌）；Yahoo 失敗時匯率只有現價、漲跌寫「查無資料」。
- 「數據」分頁的代碼缺數字時，程式會自動換成 Yahoo 代碼補抓：匯率 `CURRENCY:USDTWD` → `USDTWD=X`、日股 `TYO:3350` → `3350.T`、台股 `TPE:2330` → `2330.TW`、上櫃 `TWO:6488` → `6488.TWO`、港股 `HKG:700` → `0700.HK`；`Code.gs` 的 `YAHOO_FALLBACK` 可以另外指定（例如 `TPE:IX0001` → `^TWII`），而且優先使用。格式對不上的代碼不會換，信裡照實寫「查無資料」。
- 每次 ②、↻、每日排程跑完，程式把**實際用到的數字**寫回「數據」分頁（`writeSheetStatus_`）：F–I 是每一列的「實際使用的現價／漲跌%／資料來源／更新時間」，K–O 是程式內建的黃金、美債10年、BTC。A–E 的公式不會被改；F1、K1 的標題不是程式的（你在那裡放了自己的東西）就整塊跳過、只記一行提醒。寫回失敗不影響寄信，記在「錯誤紀錄」。欄位說明見 [`../sheet-template/README.md`](../sheet-template/README.md#程式自動填的欄位)。
- Yahoo 的漲跌只跟**緊接在前的那一個交易日**收盤比（股票週一就是跟週五比）。Yahoo 偶爾會缺前一天的收盤（2026-11-26 實測 BTC-USD 就缺了一天），這時漲跌寫「查無資料」、來源欄註明「前一日收盤缺資料」，不會拿更早一天來比。
- 比特幣先抓 CoinGecko；被限流（429）或暫時故障會等幾秒重試，還是不行就改用 Yahoo Finance `BTC-USD`（不是 24 小時漲跌，而是與前一 UTC 日收盤相比）。名稱固定是「Bitcoin BTC/USD」，漲跌的基準寫在來源欄（CoinGecko「漲跌為過去 24 小時」、Yahoo「漲跌為與前一 UTC 日收盤相比」）；舊版把基準寫在名稱裡，已建立的 `標的/BTC.md` 標題與 `名稱` 欄位會在下次 ②／↻ 時自動改成新名稱（你改過的標題不動）。錯誤碼只寫進執行紀錄，不會放進給 AI 的資料，避免摘要把「429」當成數字。
- 摘要的【匯率】段落由 AI 撰寫；若漏寫「數據」分頁裡的某組匯率，程式會依原始數據自動補上那一行。
- OpenRouter 免費模型的名單與額度常常變動，以官網為準（查證日期 2026-12-11，見下方「免費額度」）。依序試三個模型：主要 `nvidia/nemotron-3.5-super-vl:free`、第二 `meta/muse-ember-1.1:free`、最後備用 `openrouter/free`；前一個失敗（錯誤、空白回覆、每分鐘額度或上游忙碌的 429、404 找不到可用的提供者）才換下一個。主要與第二個刻意選**不同上游**：2026-12-11 原本的兩個 Gemma（`google/gemma-4-31b-it:free`、`google/gemma-4-26b-a4b-it:free`）由同一個上游服務，整個早上一起回 429。2026-12-11 實測：nemotron 約 3 秒、可以關掉思考，但需要帳號隱私設定開啟「Free model training」（沒開回 404「Free model training violation」，程式不重試同一個模型、直接換下一個，學員不會看到錯誤，只是比較慢）；muse-ember 的思考關不掉（送 `reasoning: { effort: 'none' }` 會回 400），所以列在 `AI_REASONING_MANDATORY`，一開始就送不帶 `max_tokens`／`reasoning` 的請求，不浪費一次 400；其他模型回 400 時，程式改用這種請求再試一次，同一次執行之後就直接這樣送。一次約 15～20 秒。不用 `openrouter/free` 當主要模型，因為它常挑到一定要先思考的推理模型，實測一次判讀或回覆要 1～2 分鐘。每天的免費額度是整個帳號共用，用完時換模型也沒用，就不再重試；都失敗時仍會寄出原始數據，信裡會用中文寫出原因，秘書則把該封信改貼「AI秘書/需人工」標籤。模型下架時，改 `Code.gs` 最上方的 `AI_MODEL_PRIMARY`／`AI_MODEL_SECONDARY`／`AI_MODEL_FALLBACK`，或設指令碼屬性 `OPENROUTER_MODEL`／`OPENROUTER_SECONDARY_MODEL`／`OPENROUTER_FALLBACK_MODEL`。沒有 key、或 `AI_ENABLED` 為 `false` 時不會呼叫 OpenRouter，信裡改寫「AI 摘要已關閉，以下為原始數據。」，不會出現「尚未設定 OpenRouter key」。
- 最後備用的 `openrouter/free` 每次可能挑到不同的免費模型，摘要的文筆會有差異；數字一律以信中「原始數據」為準，程式也會自動檢查摘要裡的數字。
- 時間觸發器會在指定的那個小時內執行，不一定剛好整點（預設 7 點，例如 07:00～07:59 之間）。觸發器建立時就記住了時間，改 `REPORT_HOUR` 後沒有重按「③」，還是舊的時間。
- 「日報紀錄」一天只有一列：同一天重跑（②、↻ 或排程）會覆寫那一列，「更新時間」「更新方式」（每日排程／手動寄送／手動更新）記的是最後一次。
- 雲端硬碟權限用完整的 `drive`：Apps Script 的 `DriveApp` 不接受只限本程式檔案的 `drive.file`（用了會在一鍵設定時出現權限錯誤）。
- 程式已通過語法檢查，Markdown／報價計算邏輯也已用 node 測試；**授權、寄信、Gmail 草稿、雲端硬碟寫入需講師用真實帳號課前實測**。

## 講師課前檢查清單

發出「建立副本」連結前，請用一個**全新的個人 Gmail**（沒有用過 Apps Script、沒有用過 OpenRouter）從頭走一次，這些項目沒辦法在本機測：

1. **清空範本的指令碼屬性**：範本 Sheet → 擴充功能 → Apps Script → 專案設定 → 指令碼屬性，刪掉 `AI_API_KEY`、`OPENROUTER_API_KEY`、`AI_PROVIDER`、`AI_BASE_URL`、`AI_MODEL`、`AI_FALLBACK_MODEL`、`AI_ENABLED`、`VAULT_ROOT_ID`、`VAULT_SYMBOL_FOLDER`、`REPORT_TO`、`OPENROUTER_MODEL`、`OPENROUTER_SECONDARY_MODEL`、`OPENROUTER_FALLBACK_MODEL`、`REPORT_TEMPLATE`、`REPORT_HOUR`（舊版留下的 `GEMINI_API_KEY`、`GEMINI_MODEL` 也一起刪）。副本會不會帶走這些值請以實測為準，先清空最保險，避免學員共用你的 key 和額度。
2. **刪掉範本的觸發器**（左側「觸發條件」），範本本身不要每天寄信。
3. 全新帳號打開 `/copy` 連結 → 建立副本 → 選單出現。
4. **① 一鍵設定**：授權畫面全部勾選；用新帳號建立的 key 測試成功；雲端硬碟出現 `FinLab-Vault`（確認 `drive` 權限可用）。
5. 故意在授權畫面少勾 Gmail，再點 ⑤，確認會再跳授權而不是直接失敗。
6. **② 立即寄一封**：信裡 Google Finance 項目的**漲跌幅有數字**（確認 `closeyest`／`changepct` 讀得到，不是「查無資料」）；範本「數據」分頁的 C、E 欄已換成新公式（C 欄 `=IFERROR(GOOGLEFINANCE(B2,"price"),IFERROR(GOOGLEFINANCE(B2),IF(OR(F2="",LEFT(H2,14)="Google Finance"),"",F2)))`）、3 列匯率 C 欄都有數字；信裡匯率列有漲跌幅，來源欄寫「Google Finance；漲跌由 Yahoo … 補」。信件日期的星期是中文（例如「（週四）」），頁尾有「資料更新時間」。再按一次 **↻ 只更新數字與知識庫**：沒有收到新信，「日報紀錄」同一列的「更新時間」變新、「更新方式」是「手動更新」。「數據」分頁右邊出現淺灰底的 F–I（每列的實際現價、漲跌%、來源、更新時間）與 K–O（黃金、美債10年、BTC），A–E 公式沒變；`TYO:3350` 這種 Google 抓不到的列，F 欄有數字、H 欄寫「Yahoo Finance 3350.T（Google Finance 查無資料，改用備援）」，C 欄也顯示同一個數字；再按一次 ↻，F 欄是新抓的 Yahoo 數字（更新時間變新），不會停在上次的值。匯率列的 E 欄顯示 Yahoo 補的漲跌。
7. 信裡的 AI 摘要沒有出現「⚠️ 自動檢查」提醒；有的話看是哪個數字對不上。
8. **③ 開啟每日寄送** 與 **⑥ 秘書每小時處理**，隔天確認觸發器真的有跑（左側「執行作業」），「日報紀錄」的「更新方式」是「每日排程」。
9. Stage 4：寄練習信（至少基本 3 封，最好 12 封都寄、照人的速度慢慢寄）、貼標籤、按 ⑤；對照 `sample-emails.md` 每封的「預期」（意圖、狀態、草稿）。再把其中一封重新貼「AI秘書」按一次 ⑤，確認**不會重複建立草稿、秘書紀錄也不會多一列**；寄出一封草稿、刪掉另一封草稿，再按 ⑤，確認狀態變成「已回覆」「已捨棄」。
10. 試算表沒有多出非預期的「錯誤紀錄」分頁；有的話照著錯誤訊息修正。
