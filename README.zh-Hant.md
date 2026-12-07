# ⚡ lighthouse-performance-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![GitHub Stars](https://img.shields.io/github/stars/HenryYannis/lighthouse-performance-skills?style=flat-square&label=%E2%AD%90%20Stars)](https://github.com/HenryYannis/lighthouse-performance-skills)

> **面向 AI 編碼助手（如 Antigravity、Cursor、Claude Code）的網頁效能診斷與極致最佳化 Skill 外掛包。讓 AI 代理全自動分析你的網頁，並將 Lighthouse 跑分飆升至 95+！**

[简体中文](./README.md) | 繁體中文 | [English](./README.en.md)

---

## 📸 最佳化效果展示 (Before vs. After)

| 最佳化前 (CLS: 0.79, 跑分: 75 🟡) | 最佳化後 (CLS: 0.054, 跑分: 98 🟢) |
| :---: | :---: |
| ![Baseline](./docs/assets/baseline.webp) | ![Optimized](./docs/assets/optimized.webp) |

---

## 💡 為什麼需要這個專案？

隨著 Cursor 和 Claude Code 等 AI 編碼工具的普及，我們開始把重構、編碼任務交給 AI。但是，**網頁效能最佳化（Web Performance Optimization）** 是一個高度複雜的系統工程，直接讓 AI 最佳化，它常常會：
- 🔴 盲目壓縮圖片導致 UI 模糊、質感全無。
- 🔴 漏掉關鍵渲染路徑（Critical Path）導致白畫面時間延長。
- 🔴 因不了解 Core Web Vitals（如 LCP, INP, CLS）而改出大量版面位移抖動。

**`lighthouse-performance-skills`** 正是為解決這一痛點而生！它透過規範化的 **`SKILL.md` 指令集** 與 **配套 Node.js 腳本工具**，為您的 AI 編碼代理提供了一套可執行的效能診斷與最佳化標準工作流，讓 AI 真正懂得如何科學、安全、優雅地做前端效能最佳化。

---

## ✨ 核心特性

- 📊 **一鍵無頭稽核**：整合 `Lighthouse` 引擎，自動啟動 Headless Chrome 執行稽核，產生包含關鍵指標（LCP, CLS, TBT）的 Markdown 簡報。
- 🖼️ **智慧圖像最佳化**：利用 `sharp` 函式庫產生 WebP（可選 AVIF）格式。預設不動原圖，也不動已存在的 `.webp`/`.avif`，只有明確要求時才處理（`--out` 輸出到單獨目錄，`--in-place` 覆蓋並保留 `.orig` 備份，`--force` 覆蓋已有的 WebP/AVIF）。JPEG 使用 mozjpeg 有損壓縮，PNG 預設無損。
- 🤖 **Agent 原生友善**：內建專為 AI 設計的 `SKILL.md` 指令，適配主流 AI 編輯器的自訂規則系統。
- 📈 **閉環驗證**：指導 AI 建立「稽核基線 -> 實施最佳化 -> 二次稽核對比」的閉環，確保最佳化效果用數據說話。

---

## 📂 目錄結構

```text
lighthouse-performance-skills/
├── skills/
│   └── lighthouse-performance-skills/
│       └── SKILL.md          # Agent Skill 指令檔（唯一來源）
├── rules/
│   └── lighthouse-performance.mdc # Cursor 規則，由 SKILL.md 自動產生
├── bin/
│   └── cli.js                # `lighthouse-performance-skills audit|optimize` 命令入口
├── package.json              # 專案相依套件與執行腳本
├── README.md                 # 專案介紹 (簡體中文)
├── README.zh-Hant.md         # 專案介紹 (繁體中文)
├── README.en.md              # 專案介紹 (English)
└── scripts/
    ├── run-lighthouse.js     # 用於稽核本地/遠端網頁效能的腳本
    ├── optimize-images.js    # 產生 WebP/AVIF、壓縮圖片的腳本
    └── sync-rules.js         # 從 SKILL.md 重新產生 Cursor 規則
```

---

## 🚀 快速開始

### 1. 複製與安裝相依套件

首先複製本專案或將此 Skill 資料夾放入您的專案中，並安裝相依套件：

```bash
cd lighthouse-performance-skills
npm install
```

> **注意**：需要 **Node.js 22.19+**（Lighthouse 13 的要求）；執行稽核腳本還需要系統已安裝 **Google Chrome** 或 **Chromium** 瀏覽器。Chrome 沙箱預設開啟，只有以 root 執行（如 Docker）、在 CI 中（`CI=true`）或設定 `LH_NO_SANDBOX=1` 時才關閉。

### 🛠️ 常見問題（Sharp 函式庫安裝失敗提示）

如果看到 `npm warn allow-scripts sharp@...` 這樣的提示，這是 npm 自己的機制：較新的 npm（11.16+ / 12）預設攔截相依套件的安裝腳本，需要先核准，和 `ignore-scripts` 設定無關。

- 複製本倉庫後，在專案目錄裡核准一次 sharp，再重新安裝：
  ```bash
  npm approve-scripts sharp
  npm install
  ```
- 透過 `npx` 執行時（沒有專案 `package.json` 可以記錄核准），改用參數。`--allow-remote=all` 是給 npm 12 的：它預設拒絕從網址下載的套件，舊版 npm 會忽略這個參數：
  ```bash
  npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047 optimize --dir ./public/images
  ```

### 2. 試用 Demo (1分鐘極速上手體驗)

您可以直接使用專案中自帶的 `/example` 展示頁面來體驗稽核與最佳化工作流：

1. 啟動本地靜態伺服器託管 demo 網頁：
   ```bash
   npx http-server ./example -p 8080
   ```
2. 在另一個終端機視窗執行效能稽核腳本：
   ```bash
   npm run audit -- --url http://localhost:8080 --output reports/demo-report.json
   ```
   *這將在 `reports/` 目錄下匯出 `demo-report.json`、`demo-report.md` 簡報以及可在瀏覽器中直接開啟的互動式 `demo-report.html`。*
3. 一鍵最佳化 Demo 中未壓縮的大圖（會在旁邊產生 `large-photo.webp`，原 JPG 不動）：
   ```bash
   npm run optimize -- --dir ./example/images --quality 80
   ```

### 3. 獨立執行腳本工具

雖然這些工具是設計給 AI 呼叫的，您也可以手動執行它們：

#### 🏃‍♂️ 執行效能診斷
```bash
# 對本地開發伺服器或線上網站執行效能稽核
npm run audit -- --url http://localhost:3000 --output reports/baseline.json
```
執行後會在終端機印出漂亮的跑分摘要，並在 `reports/` 目錄下產生 `baseline.json`（詳細資料）、`baseline.html`（互動式報告）和 `baseline.md`（Markdown 版簡報）。

| 參數 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `--url` | `https://example.com` | 要稽核的網頁 |
| `--output` | `reports/performance-report.json` | 報告路徑，`.json`/`.html`/`.md` 會並列產生（副檔名可省略） |
| `--runs` | `3` | 執行次數，取中位數那一次；單次跑分常有 ±5 分波動 |
| `--preset` | `mobile` | `mobile` 或 `desktop` |

#### 🖼️ 批次最佳化圖片
```bash
# 在原圖旁邊產生 .webp（原圖不動）
npm run optimize -- --dir ./public/assets/images --quality 80

# 同時把壓縮後的原格式圖片寫到單獨目錄
npm run optimize -- --dir ./public/assets/images --out ./public/assets/images-optimized

# 直接覆蓋原圖（先備份成 .orig，下次執行會跳過已處理的檔案）
npm run optimize -- --dir ./public/assets/images --in-place
```

| 參數 | 說明 |
| :--- | :--- |
| `--dir` | 要掃描的圖片目錄（預設 `./images`），其中的符號連結會跳過 |
| `--quality` | 有損壓縮品質，1 到 100 的整數，預設 `80` |
| `--out <dir>` | 把壓縮後的原格式和 WebP/AVIF 按原目錄結構寫到這個目錄；壓不小的原圖和已有的 `.webp` 原樣複製過去 |
| `--in-place` | 覆蓋原圖，覆蓋前把每個檔案備份成 `<檔名>.orig`（中途換了新圖會另存為 `.orig.2`、`.orig.3`……，舊備份絕不覆蓋） |
| `--force` | 覆蓋已存在的 `.webp`/`.avif`（預設保留不動）；配合 `--in-place` 時重新處理 `.optimize-images-manifest.json` 裡已記錄的檔案 |
| `--avif` | 同時產生 AVIF |
| `--png-palette` | 把 PNG 量化成 256 色（有損）；PNG 預設無損 |
| `--webp-only` | 只產生現代格式，不壓縮原圖 |

#### 📦 不複製也能用
兩個工具都可以作為命令在任何目錄下執行：
命令固定到了某一個提交（`…/tar.gz/b3c1014…`），`npx` 每次執行的都是可以審查的那份程式碼，而不是 `main` 上最新的程式碼。要升級，把這串雜湊換成本倉庫更新的提交即可（維護者：程式碼推送到 `main` 後，GitHub Actions 會自動更新所有地方；手動更新可執行 `git fetch && npm run pin`）。（命令下載的是該提交的壓縮包，而不是用 `github:` 寫法，因為 npm 10 的 `npx` 無法拉取固定到某個提交的 `github:` 位址。）
```bash
npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047 audit --url http://localhost:3000 --output reports/baseline.json
npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047 optimize --dir ./public/assets/images
```

---

## 🤖 如何匯入到您的 AI 編碼助手？

### 1. 在 Antigravity 中使用
將該目錄放入您的專案根目錄中。當您對 Antigravity 提出類似「最佳化我們網站的載入速度」或「提高 Lighthouse 分數」的要求時，Antigravity 會自動讀取並執行 `skills/lighthouse-performance-skills/SKILL.md` 中定義的標準步驟。

### 2. 在 Cursor 中使用 (.cursorrules & .mdc)
將 `rules/lighthouse-performance.mdc` 複製到您專案的 `.cursor/rules/` 目錄下即可。這條規則是 `alwaysApply: false`，Cursor 的 Agent 只會在任務和規則描述相關時才載入它。您也可以在 `.cursorrules` 檔案中加入以下規則引用：
```markdown
對於任何網頁效能最佳化任務，請嚴格執行以下工作流：
1. 執行 `npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047 audit --url <網址> --output reports/baseline.json` 建立跑分基線。
2. 執行 `npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047 optimize --dir <圖片目錄>` 最佳化媒體資源。
3. 執行程式碼級最佳化（延遲載入、程式碼分割、最佳化 CLS）。
4. 重新稽核並輸出前後跑分對比表格。
```

### 3. 在 Claude Code 中使用
把 skill 資料夾安裝成 Claude Code 的 skill，可以對所有專案生效，也可以只對單個專案生效：
```bash
# 所有專案
mkdir -p ~/.claude/skills && cp -r skills/lighthouse-performance-skills ~/.claude/skills/
# 或者只對目前專案
mkdir -p .claude/skills && cp -r /path/to/lighthouse-performance-skills/skills/lighthouse-performance-skills .claude/skills/
```
之後當您讓 Claude Code 最佳化網頁速度或提高 Lighthouse 分數時，它會根據 `SKILL.md` 裡的 `description` 自動使用這個 skill，不需要每次手動讓它閱讀檔案。只安裝了 skill 資料夾時，skill 會透過 `npx -y --allow-remote=all --allow-scripts=sharp https://codeload.github.com/HenryYannis/lighthouse-performance-skills/tar.gz/b3c1014116321209b84401973f01ce0dfed8c047` 呼叫配套腳本。

> **修改指令**：`SKILL.md` 是唯一來源，改完後執行 `node scripts/sync-rules.js` 重新產生 Cursor 規則。

---

## 🛡️ 開源授權

本專案採用 [MIT License](LICENSE) 開源授權。

---

## 🌟 歡迎 Star & 提交 PR！

如果您覺得這個 Skill 幫您或您的 AI 助手節省了時間，歡迎點一個 **Star** 🌟！
如果您有更好的最佳化腳本、指令建議，非常歡迎提交 Pull Request，讓我們一起完善它！
