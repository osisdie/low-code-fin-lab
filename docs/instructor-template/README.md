# 講師教案範本（去敏版，可重複使用）

> 想用這套課程自己開課的講師，從這裡開始。這裡是去敏範本：**沒有**日期、場地、主辦單位、講師個資、學員名單、帳密，也沒有真實的 Sheet、Slido、短網址連結。
> 文件裡的 `<…>` 是要換成你自己值的地方，見[要填的值](#要填的值)。

**目錄**：[怎麼開始](#怎麼開始) ・ [上課當天用](#上課當天用) ・ [彩排與檢查](#彩排與檢查) ・ [深入參考](#深入參考) ・ [要自己做的檔案](#要自己做的檔案) ・ [開課前檢查清單](#開課前檢查清單) ・ [要填的值](#要填的值) ・ [提交前檢查](#提交前檢查)

---

## 怎麼開始

1. 把這個資料夾複製到本機的 `docs/instructor/`（已被 `.gitignore` 忽略，填進去的真實值不會被提交）：
   `cp -r docs/instructor-template/. docs/instructor/`
2. 在 `docs/instructor/` 裡把 `<…>` 換成你這一梯的值。
3. 照下面的[開課前檢查清單](#開課前檢查清單)準備。
4. 上完課有新心得要回寫範本時，改這裡的同名檔，並且**先去敏**。

## 上課當天用

| 檔案 | 是什麼、什麼時候用 |
|---|---|
| `講師口白稿.md` | 逐段口白，照著念就不會講太深。上課全程開在講師畫面。 |
| `instructor-00-overview-and-pacing.md` | 全場時間表、節奏、備品清單。看時間、決定要不要砍段落時翻。 |
| `instructor-stage-0-1-warmup.md` | Stage 0 概念與期望管理、Stage 1 ChatGPT Tasks 的教案。 |
| `instructor-stage-2-sheets.md` | Stage 2：建立 Sheet 副本 → 寄出真數據日報的教案。 |
| `instructor-stage-3-obsidian.md` | Stage 3：知識庫＋Obsidian 的教案。 |
| `instructor-stage-4-secretary.md` | Stage 4：商務秘書（貼標籤 → Gmail 草稿＋報價單草稿）的教案。 |
| `instructor-closing.md` | 收尾：安全、免費的真相、替代方案、1 週／1 月／3 月行動清單。 |

## 彩排與檢查

| 檔案 | 是什麼、什麼時候用 |
|---|---|
| `teacher-rehearsal-checklist.md` | 講師課前彩排：建立範本 Sheet、用全新帳號走一遍、計時、要截哪些圖。開課前一週照著做。 |
| `learner-rehearsal-checklist.md` | 用學員角度預演，列出卡點與對策。準備投影片、現場救援時對照。 |
| `課後問卷-題目.md` | 課後問卷範本（11 題＋選填基本資料），2 分鐘填完。用 Google 表單照著建立。 |

## 深入參考

| 檔案 | 是什麼、什麼時候用 |
|---|---|
| `硬漢筆記.md` | 學員追問「這怎麼做到的？我想改」時翻這裡：一句話答案＋改哪裡。 |
| `instructor-code-walkthrough-faq.md` | 程式導讀與學員 FAQ（每個函式在做什麼、改了會怎樣）。備課或課後回答程式問題時用。 |
| `apps-script-comment-audit.md` | Apps Script 註解稽核（某一版的快照）：每個 `.gs` 的註解品質與沒改的建議。要改程式註解前先看。 |

> 文件裡偶爾出現的「FU#n」是原講師本機待修清單的編號，範本不附這份清單；看上下文即可，多半已經修好。

## 要自己做的檔案

這些檔案每一梯都不一樣、含真實連結或個資，**範本不提供**，請在你自己的 `docs/instructor/` 建立：

| 建議檔名 | 內容 |
|---|---|
| `qr.html` | 開場投影的 QR 頁：範本 Sheet 的 `/copy` 連結、FAQ 試算表、Slido、課程檔案（GitHub）。口白稿會叫你投影它。收尾可換成課程回饋問卷。 |
| `faq.xlsx`（或直接開 Google 試算表） | 學員 FAQ 與「問題截圖區」，分頁可參考：使用說明、常見問題 FAQ、卡關排解、課前檢查。 |
| `line-pre-class-notice.md` | 請主辦單位轉發的課前通知：用個人 Gmail（不要公司帳號）、先裝好什麼、場地 Wi-Fi 要能連哪些網站。 |
| 待修清單、彩排紀錄 | 你自己的追蹤用，名稱隨意。 |
| `學員名單.md` | 只留在本機，**不要進版控**。 |

## 開課前檢查清單

- [ ] **範本 Sheet**：依 `teacher-rehearsal-checklist.md` 用你自己的帳號重建，把網址的 `/edit…` 換成 `/copy` 得到 `<TEMPLATE_SHEET_COPY_URL>`，用全新的個人 Gmail 實際走完一次。
- [ ] **範本 Sheet 的程式是最新版**：綁定的 `Code.gs` 等檔案跟 repo 的 `lab-assets/apps-script/` 一致；「日報紀錄」先預放前兩天的資料，學員當天才看得到折線圖。
- [ ] **QR 頁**：做好你自己的 `qr.html`（範本 Sheet、FAQ、Slido、GitHub 四張卡片），用手機實際掃過每一個 QR。
- [ ] **Slido／FAQ 連結**：建立 Slido 活動（代碼填進口白稿的 `<SLIDO_CODE>`）和 FAQ 試算表，權限設成「知道連結的人可以檢視／留言」。
- [ ] **課前通知**：寫好 `line-pre-class-notice.md`，開課前 3～5 天請主辦單位轉發。
- [ ] **場地投影**：如果用 presenter 輔助工具（講師畫面＋投影畫面分開），到場先確認哪一個螢幕是投影機、解析度與縮放比例，設定檔裡的來源／目標螢幕要對上；沒用這個工具就確認延伸桌面能正常拖視窗。
- [ ] **示範帳號**：準備 `<INSTRUCTOR_DEMO_GMAIL>`（另開一個，不要用私人主帳號），事先完成一鍵設定、寄過日報、跑過秘書。
- [ ] **免費額度**：開課前再查一次各工具的免費額度，文件裡的數字都寫著「以官網為準，查證日期 …」，請更新成你查的日期。

## 要填的值

| Placeholder | 意思 |
|---|---|
| `<DATE>` / `<WEEKDAY>` | 開課日期／星期 |
| `<START>` / `<END>` | 開始／結束時間 |
| `<INSTRUCTOR>` | 講師名稱 |
| `<VENUE>` / `<CAPACITY>` | 場地／人數上限 |
| `<PRICE>` | 課程費用 |
| `<TEMPLATE_SHEET_COPY_URL>` | 範本 Sheet 的「建立副本」連結（`https://docs.google.com/spreadsheets/d/<ID>/copy`） |
| `<INSTRUCTOR_DEMO_GMAIL>` | 講師示範用的 Gmail |
| `<SLIDO_CODE>` | Slido 活動代碼（口白稿第一次投票用） |
| `<上課日>` | Stage 2 教案裡「主旨日期」的例子 |
| `<主辦單位>` / `<課程名稱>` | 主辦單位與課程名稱（總覽表頭、課後問卷說明文字） |

> 上課日如果是週末，教案裡標「週末上課時」的句子要念；平日上課就跳過。

## 提交前檢查

- `git grep -iE "app_password|api[_-]?key|sk-|AIza"` 不應有真實密鑰。
- `grep -rnE '@gmail|docs.google.com/spreadsheets/d/[A-Za-z0-9_-]{20,}|sli\.do|tinyurl' docs/instructor-template/` 不應有真實 email、Sheet ID、Slido 或短網址。
- 再掃一次開課日期、場地、主辦單位、講師與學員名字。「以官網為準，查證日期 …」是資料查證日期，可以保留。
