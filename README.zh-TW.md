# Nihongo Levels

以 Grok Bot 與 Grok Build 維護的 JLPT 日語單字學習網站。

[English](README.md)

**線上網站：** [https://study-jlpt.lovable.app](https://study-jlpt.lovable.app)

## 這是什麼

Nihongo Levels 是依 JLPT 等級（N5–N1）分類的日語單字學習網站。2026 年 12 月對線上資料庫的調查約有 **2,760** 個單字。公開網站在 [study-jlpt.lovable.app](https://study-jlpt.lovable.app)。介面支援繁體中文、日本語與 English，預設為繁體中文。

文件已確認的功能：

- **等級。** 首頁列出 N5–N1 的單字數、搜尋（漢字、讀音或意思），以及繼續學習的入口。
- **學習模式。** 每個等級都有單字卡、測驗、間隔重複複習（SM-2），以及把單字分成批次的學習任務。
- **單字列表。** 可顯示單字、讀音、意思、音調高低圖，以及朗讀按鈕。
- **單字卡。** 可翻面、依序或隨機瀏覽、收藏（需登入），以及朗讀。許多卡片附有插圖。
- **學習工具。** 學習頁包含每日目標、複習日曆、瀏覽器提醒與學習設定。進度可先存在瀏覽器；登入後還會同步 SRS 紀錄、複習事件與提醒設定。
- **音調。** 依讀音畫出音調高低。部分資料來自公開的 Kanjium 音調表，部分由 AI 產生（見「架構」）。
- **單字圖片。** 插圖存在物件儲存，並顯示在單字卡與學習任務中。
- **語音朗讀。** 由 Google Cloud TTS 的 Edge Function 產生語音；失敗時改用瀏覽器的 Web Speech API（`ja-JP`）。
- **帳號。** 支援信箱與密碼登入，以及由 Lovable 代管的 Google 登入。

這個網站在**執行時不會呼叫 Grok**。Grok 用在專案的開發與維護，說明見下。

## 截圖

以下畫面取自線上網站，介面為繁體中文。

### 首頁

N5–N1 等級卡片、搜尋與繼續學習入口。

![Nihongo Levels 首頁，顯示 JLPT N5–N1 等級卡片](screenshots/01-home.png)

### N5 等級頁

單字卡、複習、測驗等學習模式，以及含音調與朗讀的單字列表。

![N5 等級頁，含學習模式與單字列表](screenshots/02-level-n5.png)

### 單字卡

單字插圖、讀音、音調與語音朗讀。

![冰淇淋的單字卡，含插圖與音調](screenshots/03-flashcards.png)

### 學習任務

將 N5 單字分成批次的學習任務。

![學習任務頁，列出 N5 單字批次任務](screenshots/04-study-missions.png)

## 架構

前端是 **React + Vite + TypeScript** 單頁應用（React Router、TanStack Query、Tailwind CSS、shadcn/ui）。後端是 **Lovable Cloud** 提供的 **Supabase**：Postgres、Auth、Storage、Edge Functions，以及 pg_cron。

```mermaid
flowchart TB
  Browser["瀏覽器：React + Vite + TypeScript"]
  Browser --> Auth
  Browser --> DB
  Browser --> Storage
  Browser --> TTS
  subgraph Cloud["Lovable Cloud / Supabase"]
    Auth["Auth：信箱密碼與 Google"]
    DB["Postgres：單字、收藏、SRS、學習設定"]
    Storage["Storage：單字圖片"]
    TTS["Edge Function：Google Cloud TTS"]
    Pitch["Edge Function：產生音調"]
    Imgs["Edge Function：產生單字圖片"]
    Import["Edge Function：匯入 Kanjium 音調"]
    Cron["pg_cron"]
  end
  Pitch --> Gemini["經 Lovable AI gateway 呼叫 Gemini"]
  Imgs --> Gemini
```

關於 AI 與託管，必須說清楚：

- **音調資料與單字圖片**是透過 Lovable 的 AI gateway，用 **Gemini**（`google/gemini-2.5-flash` 與 `google/gemini-2.5-flash-image`）產生。這是內容生成路徑，不是使用者操作時呼叫 Grok。
- **朗讀**使用 Google Cloud Text-to-Speech，不是 Grok。
- 單字本體存在 Postgres，依等級向後端讀取，沒有打進前端打包檔。
- 未登入時，學習進度可以留在 `localStorage`。收藏必須登入。

### 規劃中

文件已寫了脫離 Lovable 的評估（尚未執行）：前端可以改為靜態託管，後端則搬到獨立的 Supabase 專案。搬遷之後，音調與圖片生成需要改用自己的 AI 憑證——目前這兩項仍依賴 Lovable 的 Gemini gateway。之後也可以考慮改用 Grok API 來做這些 AI 功能。

## 開發方式

```mermaid
flowchart LR
  James[James] --> Boss[協調 bot Bot Boss]
  Boss --> NL[Nihongo Levels Grok Bot]
  NL --> Agents[Grok Build 雲端 agent]
  Agents --> PRs["附建置結果／截圖的 GitHub PR"]
  PRs --> Merge[James 合併]
  Merge --> Sync[Lovable 從 GitHub 同步]
```

James 透過協調 bot（Bot Boss）提出需求。網站相關工作會交給專用的 Nihongo Levels Grok Bot，由它寫清楚任務，再把實作交給 Grok Build 雲端 agent。這些 agent 在功能分支上改程式，並對 `main` 開出 pull request，附上 `npm run build` 等證據；若改到介面，還會附前後截圖。Nihongo Levels bot 會審 diff 與證據，是否合併由 James 決定。合併後，GitHub 的 `main` 會同步回 Lovable。Lovable 的視覺編輯器只留給需要它的情況（例如畫面微調，或內建後端操作），一般程式修改不走這條路。

## 原始碼

完整應用程式原始碼放在私人 repo，需要時可以再提供。這個公開 repo 只做介紹，不含應用程式碼、環境變數值或專案識別碼。

## 相關專案

[JaChat](https://github.com/sjh6537/jachat-showcase) 是用 Grok Bot 與 Grok Build 維護的日語會話練習夥伴。公開介紹在 [github.com/sjh6537/jachat-showcase](https://github.com/sjh6537/jachat-showcase)。
