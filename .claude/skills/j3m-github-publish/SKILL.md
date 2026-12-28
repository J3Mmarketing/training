---
name: j3m-github-publish
description: 將 J3M 的課程教材、互動工具或 demo 網頁上傳到 GitHub（J3Mmarketing/training）並發布到教學資源站 https://j3mmarketing.github.io/training/ 時使用。涵蓋分支規則、資料夾結構、首頁主題與主題頁的更新方式、提交身分、推送後驗證，以及理財規劃器各版本的同步規則。只要使用者提到「上傳 GitHub」「放到教學資源站」「加到目錄頁」「更新網站」，就應使用本 skill。
---

# J3M 教學資源站發布規則

## 一、儲存庫與分支

| 項目 | 規則 |
|---|---|
| 儲存庫 | `J3Mmarketing/training` |
| 網站網址 | `https://j3mmarketing.github.io/training/` |
| 發布分支 | **`gh-pages`**：網站只從這個分支發布，所有要上線的內容都推到這裡 |
| `main` 分支 | 僅作備份，不會出現在網站上。README.md 是舊版教材，不是目錄頁 |

- 不要以為 `main` 的 README 是目錄頁。真正的目錄頁是 `gh-pages` 的 `index.html`（標題以「J3M 教學資源站」開頭，收錄 7 個教學主題與 AI 小知識）。
- 動手前先 `git fetch origin gh-pages`，確認目前收錄了哪些教材與資料夾。

## 二、資料夾結構

每一份教材或工具各自放在一個資料夾，入口固定為 `index.html`：

```
gh-pages/
├── index.html            ← 首頁：主題與教材資料寫在頁內的 TOPICS、ITEMS
├── topic/                ← 主題頁
│   ├── basic/            ← 01 AI 基礎
│   ├── workplace/        ← 02 AI 職場應用
│   ├── slides/           ← 03 AI 簡報術
│   ├── line/             ← 04 LINE AI 應用與後台系統
│   ├── marketing/        ← 05 AI 行銷術
│   ├── video/            ← 06 AI 影音
│   ├── vibe/             ← 07 Vibe Coding 與 3D 互動設計
│   ├── knowledge/        ← 08 AI 小知識（分享頁，不列入教學主題）
│   ├── course/           ← 舊網址，轉址到 workplace/
│   └── 3d/               ← 舊網址，轉址到 vibe/
├── assets/               ← 共用樣式、互動、3D 畫卡元件與 LINE@ QR code
├── aboutme/              ← 關於 J3M
├── about/                ← 舊網址，轉址到 aboutme/
├── privacy/              ← YouTube 數據工具的隱私權政策
├── sitemap.xml  robots.txt
├── _build/build_home.py  ← 舊版五大主題的產生器，已與現況不符，不要執行
├── aipmp/  ai-evolution/                                        ← AI 職場應用的教材
├── slide-craft/  slide-styles/  ai-slides-onepage/  bi-chart-atlas/  ← AI 簡報術的教材
├── line-assistant/  line-bot/                                   ← LINE AI 應用與後台系統的教材
├── shorts-subtitle/  motion-craft/                              ← AI 影音的教材
├── finance-planner/  form-craft/  3d-studio/  splitease/        ← Vibe Coding 與 3D 互動設計的教材
└── ai-knowledge/                                                ← AI 小知識的教材
```

- 資料夾名稱使用小寫英文與連字號（kebab-case），不使用中文或空格。
- 教材資料夾放在根目錄，不放進 `topic/`；連結使用相對路徑。
- 教材頁頂部的 eyebrow 放回首頁連結 `href="../"`，格式：`J3M 教學資源站 · 主題名稱 · 英文名稱`。

## 三、首頁與主題頁

網站分三層：首頁 → 主題頁 `topic/<主題>/`（該主題的完整教材卡片與收錄課程）→ 教材頁。

- 首頁的教材清單、最新上架與 3D 主題卡，由 `index.html` 內的 `TOPICS` 與 `ITEMS` 資料在瀏覽器端產生。
- 主題頁顯示該主題所有教材的完整卡片（類型、標題、副標、說明、四個標籤）。教學主題頁底部連到其他主題。
- 教學主題順序為：AI 基礎、AI 職場應用、AI 簡報術、LINE AI 應用與後台系統、AI 行銷術、AI 影音、Vibe Coding 與 3D 互動設計。AI 小知識在 `TOPICS` 中標示 `share: true`，不列入教學主題。
- **不要執行 `_build/build_home.py`**：它仍是五大主題的舊版資料，執行後會覆寫現行的 `index.html` 與部分主題頁。

### 3.1 新增教材的步驟

1. 建立教材資料夾 `資料夾名稱/index.html`。
2. 在首頁 `index.html` 的 `ITEMS` 加入一筆，`no` 接續該主題的編號：
   ```js
   { topic: 'vibe', no: '07', title: '教材標題', desc: '一句話副標', path: '資料夾名稱/', date: 'YYYY-MM-DD', fig: '12', unit: '種元件' },
   ```
   站外連結不用 `path`，改用 `ext: true` 與 `href`（完整網址）。
3. 首頁的「新」標記依 `date` 自動判斷：30 天內、最多 3 筆（`NEW_DAYS`、`NEW_MAX`），不需手動設定。
4. 在 `topic/<主題>/index.html` 加入對應的教材卡片，並更新頁面上的教材份數，以及頁尾 `mountStack` 的 3D 畫卡資料。卡片上的 `NEW` 標籤寫在 HTML 內，不會自動移除。目前使用的類型有：圖鑑、手冊、講義、工具、書櫃、範例、示範、互動教材。
5. 在 `sitemap.xml` 加入新教材的網址。
6. 以桌機與手機寬度各檢查一次首頁與主題頁，確認沒有橫向捲動。

### 3.2 新增或調整主題

- 在首頁的 `TOPICS` 新增或修改一筆主題：`id`、`slug`（資料夾名）、`no`、`en`、`name`、`color`、`cover`、`pattern`、`psize`、`intro`、`outline`。
- 主題頁不會隨首頁資料自動建立，需另外新增 `topic/<slug>/index.html`，並同步更新首頁的靜態主題索引、各主題頁內的主題連結與 `sitemap.xml`。
- 主題更名或合併而更換網址時，舊網址保留轉址頁（現有例子：`topic/course/`、`topic/3d/`）。

### 3.3 文案原則

- 文案遵循 J3M 語氣：繁體中文全形標點、英數前後留空格、不使用 emoji、理性專業。
- 首頁 `ITEMS` 的 `desc` 控制在 15 字左右；長說明只寫在主題頁的教材卡片。
- 不修改既有教材的內容與順序，除非使用者明確要求。

## 四、獨立網頁的必要處理

從 claude.ai Artifact 搬到 GitHub Pages 的 HTML，發布前必須補齊：

1. **完整文件骨架**：Artifact 原始檔沒有 `<!doctype html>`、`<html>`、`<head>`、charset 與 viewport，需包上：
   ```html
   <!doctype html>
   <html lang="zh-Hant">
   <head>
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
   <style>body{margin:0}img{max-width:100%}[hidden]{display:none!important}</style>
   </head>
   <body>
   ……原始內容……
   </body>
   </html>
   ```
2. **移除對 claude.ai 的依賴**：`window.claude.use(...)` 在 GitHub Pages 不存在。凡是匯出、下載功能，必須有原生下載的備援（`Blob` + `<a download>`）。
3. **外部資源**：字型與函式庫使用 Google Fonts 與 cdnjs，指定確切版本號。

## 五、提交與推送

1. 提交身分固定為：
   ```
   git config user.email noreply@anthropic.com
   git config user.name Claude
   ```
   否則 GitHub 會顯示 Unverified。
2. 提交訊息使用繁體中文，簡述新增或修改的內容，結尾附上當次對話規定的 Co-Authored-By 與 Claude-Session 兩行。
3. 推送前先 `git fetch origin gh-pages` 並 rebase，再 `git push -u origin gh-pages`。
4. 若推送回傳 403（Claude doesn't have GitHub access），請使用者安裝 Claude GitHub App：`https://github.com/apps/claude/installations/select_target`，或到 `https://claude.ai/connect-github` 重新連結。不要改用其他方式繞過。

## 六、推送後驗證

1. 用 `git ls-remote origin gh-pages` 確認遠端的最新提交就是剛推送的那一筆。若本機顯示「尚未推送」但 ls-remote 已是新提交，代表本機追蹤紀錄過期，執行 `git fetch origin +refs/heads/gh-pages:refs/remotes/origin/gh-pages` 更新即可，不要重複推送。
2. 用 `gh run list -R J3Mmarketing/training -L 1` 等待 `pages build and deployment` 顯示 `completed success`，並確認 headSha 與推送的提交一致。
3. 雲端環境無法連線到 `github.io`，無法親自檢查畫面。回報時要如實說明，並請使用者打開目錄頁與新頁面確認。

## 七、理財規劃器的版本規則

| 版本 | 用途 | 可否上傳 GitHub |
|---|---|---|
| personal | 使用者真實財務規劃 | **不可**。只存在 claude.ai 私人頁面與使用者桌機 |
| demo | 上課示範 | 可，發布於 `gh-pages/finance-planner/` |
| public | 提供給不同使用者 | 目前只在 claude.ai，上傳前需使用者同意 |

- 修改 demo 版時，同步更新兩處：claude.ai 的 demo 頁面，以及 `gh-pages/finance-planner/index.html`，保持內容一致。
- 共同功能（例如清除資料）先改 `main` 基礎版本，再合併到 personal、demo、public。
- 備份檔（`.json`）可能含真實財務資料，不納入版本控制。

## 八、回報格式

完成後依序回報：

1. 網站與新頁面的網址
2. 新增或修改了哪些檔案、哪張卡片
3. 部署結果（成功或失敗）
4. 尚未驗證的部分，以及需要使用者確認的事項
