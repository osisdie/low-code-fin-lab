---
類型: 標的
範例: true
名稱: "Bitcoin BTC/USD"
代碼: "BTC"
分類: 加密貨幣
資料來源: "CoinGecko 公開端點（抓不到時改用 Yahoo Finance BTC-USD）"
---
# Bitcoin BTC/USD

<!-- 自動更新開始：這兩行之間由 Apps Script 產生，請不要在中間寫字 -->
> 這篇筆記是程式在「Bitcoin BTC/USD」第一次出現在日報時自動建立的。分類由程式依代碼判斷，不對可以直接改上方的 `分類`。

## 這些欄位是什麼意思

- **數字**：最近一次抓到的價格、點數或殖利率。
- **漲跌 %**：和前一個收盤相比的百分比；📈 是漲、📉 是跌。
- 查無資料的日子留空，程式不會自己補數字。
- 加密貨幣 24 小時交易、沒有收盤：CoinGecko 的漲跌是「過去 24 小時」；改用 Yahoo 備援時是「與前一個 UTC 日收盤相比」，日報的資料來源會註明。

## 走勢圖（最近 30 天）

```mermaid
%%{init: {"xyChart": {"xAxis": {"labelFontSize": 10}}, "themeVariables": {"xyChart": {"plotColorPalette": "#2f5f9e"}}}}%%
xychart-beta
    title "Bitcoin BTC/USD"
    x-axis "日期" ["10-01", "02", "03", "04", "05", "06", "07", "08", "09", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30"]
    y-axis "數字" 65778 --> 80655
    line [74691, 76516, 78707, 78765, 78586, 78345, 78343, 76851, 78821, 79074, 77071, 75576, 75938, 74959, 73573, 73558, 73240, 74601, 73494, 72588, 72250, 70994, 72950, 71225, 69190, 68922, 68568, 67120, 68350, 69010]
```

> 圖的數字來自試算表「日報紀錄」分頁：2026-10-01～2026-10-30，畫了 30 天。第一次出現「Display Mermaid diagrams in this vault?」時按 Allow 才會顯示圖；看不到圖時，請看下面的表格。

## 近期走勢（最近 14 篇日報）

```base
filters:
  and:
    - file.inFolder("日報")
properties:
  file.name:
    displayName: 日報
  note.BTC:
    displayName: 數字
  note.BTC_漲跌:
    displayName: 漲跌 %
views:
  - type: table
    name: 近期走勢
    order:
      - file.name
      - "BTC"
      - "BTC_漲跌"
    sort:
      - property: 日期
        direction: DESC
    limit: 14
```

> 表格用 Obsidian 內建的「Bases」（1.9 以上），數字直接讀每篇日報上方的欄位；點日期就能打開那天的日報。
<!-- 自動更新結束 -->

## 我為什麼追蹤它（自己寫）

- 

## 觀察紀錄

- 日期：看到什麼、想到什麼（只寫觀察，不寫買賣決定）

> 想看它出現在哪幾天的日報：打開右側欄的「反向連結（Backlinks）」。本筆記僅供學習紀錄，不構成投資建議。
