# md-to-slides

用 Markdown（純文字加幾個簡單符號的寫法）寫簡報，輸出成 HTML、PDF 或 PPTX。內建 20 個主題、35 個版型，另有 12 個場合排好頁面的範本，例如論文口試、課堂報告。中文字型、Mermaid 圖表（用文字畫的流程圖）都支援。

先到[樣式畫廊](https://wayhong0928.github.io/md-to-slides/)看成品：選場合和主題，按「下載起手包」，就有一份可以改的簡報。

**只想改範本的話，不用裝這個工具。** 用 [VS Code](https://code.visualstudio.com/download) 打開起手包，裝 [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) 就能預覽，也能直接匯出，步驟見[在 VS Code 預覽](#在-vs-code-預覽)。簡報裡有 Mermaid 圖、想一次輸出三種格式，或想在匯出前檢查版面，再照下面安裝。

## 快速開始

先裝好 [Node.js](https://nodejs.org/) 22 以上；轉 PDF 和 PPTX 還要有 Chrome、Edge 或 Firefox（見[安裝與環境需求](#安裝與環境需求)）。

```bash
# 1. 下載
git clone https://github.com/wayhong0928/md-to-slides.git
cd md-to-slides

# 2. 安裝
npm install

# 3. 用附的範例轉一次檔
npm run build -- content.example.md
```

完成後，`output/` 裡會有 `content.example.html`、`.pdf`、`.pptx`。

不會用 Git 的話，在 GitHub 頁面按綠色 Code、Download ZIP，解壓縮後在那個資料夾開終端機，從第 2 步做起。

## 安裝與環境需求

| 軟體 | 版本 | 怎麼檢查 |
| ---- | ---- | -------- |
| [Node.js](https://nodejs.org/) | 22 以上 | `node -v` |
| npm（裝 Node.js 就有） | 9 以上 | `npm -v` |
| Chrome、Edge 或 Firefox | 轉 PDF、PPTX 要用，只轉 HTML 不用 | |

Windows 和 macOS 通常內建中文字型，不用另外裝。Linux 要裝字型和瀏覽器需要的系統套件：

```bash
# Ubuntu 24.04 以上、Debian 13 以上
sudo apt-get update && sudo apt-get install -y \
  fonts-noto-cjk fonts-noto-cjk-extra \
  libnss3 libatk-bridge2.0-0 libcups2 \
  libxcomposite1 libxdamage1 libxrandr2 libgbm1 libasound2t64
```

Ubuntu 22.04、Debian 12 沒有 `libasound2t64`，把它換成 `libasound2`。

## 轉檔指令

自己的簡報放在 `data/`（這個資料夾不進版控，沒有的話自己建），開頭要寫什麼見下一節。

```bash
# 輸出 HTML、PDF、PPTX 三種
npm run build -- data/slides.md

# 只要其中幾種
npm run build -- data/slides.md --format pdf,pptx
npm run build:html -- data/slides.md

# 指定輸出的資料夾和檔名
npm run build -- data/report.md --out output/report --stem report

# 清掉所有輸出（整個 output/ 都會刪）
npm run clean
```

| 參數 | 說明 | 預設值 |
| ---- | ---- | ------ |
| `--out, -o <資料夾>` | 輸出到哪裡 | `output` |
| `--stem, -s <名稱>` | 輸出的檔名，不含副檔名 | 跟輸入檔同名 |
| `--format <清單>` | 要哪些格式，用逗號分隔 | `html,pdf,pptx` |
| `--theme-set <路徑>` | 額外的主題 CSS 檔或資料夾，可重複 | 無 |
| `--help, -h` | 顯示說明 | |

PPTX 每一頁是一張圖片，不能在 PowerPoint 裡改字。要改內容就改 Markdown 再轉一次。

## 主題與版型怎麼選

主題決定顏色和字型，到畫廊的[主題頁](https://wayhong0928.github.io/md-to-slides/themes.html)挑。挑好後，在簡報開頭寫：

```markdown
---
marp: true
theme: scholar
---
```

- 換主題只換外觀，同一份 Markdown 改 `theme:` 這一行就能重新輸出。沒寫 `theme:` 的話，用的是 Marp 預設外觀。
- 論文口試可以用 `scholar`，課堂報告用 `campus`，要列印或黑白輸出用 `mono`。
- `brand` 主題可以整份換色，在開頭加一行 `style: section { --theme-brand: #17603a; }`。換成很淺的顏色時字會看不清楚，先在主題頁試色，那裡會算對比。
- 自己寫的主題用 `--theme-set` 加進來，可以改哪些顏色和字型變數，見 [themes/TOKENS.md](themes/TOKENS.md)。

版型是一頁的排法，例如三張卡片、左右對照、時間軸。到畫廊的[版型頁](https://wayhong0928.github.io/md-to-slides/layouts.html)挑，按「複製語法」，貼進簡報，再把 `【填：…】` 換成自己的內容。頁與頁之間用 `---` 分開，前後各空一行。

### 填空範本起手包（starter）

起手包是一個用 VS Code 打開就能用的資料夾，從[畫廊首頁](https://wayhong0928.github.io/md-to-slides/)下載。12 個場合是論文口試、課堂報告、工作坊教學、商業提案、技術分享、讀書會導讀、專案計畫書、成果報告、新創募資、產品簡報、品牌簡介、合約與報價說明。

```text
thesis-defense-scholar/
├── slides.md              # 要填的範本
├── example.md             # 同一份範本填好虛構內容的樣子
├── prompts.md             # 可以直接貼給 AI 的 prompt：起手、換主題、加一頁、精簡文字、審查
├── AGENTS.md              # 給 AI 看的規則：可用版型、每頁字數上限、不能改的地方
├── CLAUDE.md、.github/    # 讓 Claude Code、GitHub Copilot 讀到同一份規則
├── .vscode/settings.json  # 讓 Marp for VS Code 認得主題
└── themes/                # 20 個主題
```

可以自己填，也可以在這個資料夾開 GitHub Copilot、Codex 或 Claude Code 請它填。填完在 VS Code 搜尋 `【填：`，確認都填了。

### 在 VS Code 預覽

起手包已經設定好，用 VS Code 打開整個資料夾（不要只開 `slides.md`），問要不要信任時選信任，預覽才會有主題和版型。沒信任的資料夾只有基本預覽（見 [Marp for VS Code 的說明](https://github.com/marp-team/marp-vscode#workspace-trust)）。

自己的簡報要用這裡的主題，到[主題頁](https://wayhong0928.github.io/md-to-slides/themes.html)選好，按「複製設定」，貼進專案的 `.vscode/settings.json`。貼進去的設定像這樣：

```json
{
  "markdown.marp.themes": [
    "https://cdn.jsdelivr.net/gh/wayhong0928/md-to-slides@<版本>/themes/classic.css"
  ],
  "markdown.marp.html": "all"
}
```

主題 CSS 已經放在專案裡的話，網址可以換成從專案資料夾算起的路徑，例如 `themes/classic.css`。`markdown.marp.html` 會讓簡報裡的 HTML 都顯示，只對自己信任的檔案這樣設。`<版本>` 那一段，按「複製設定」拿到的是一串固定的版本代號；想跟著最新版更新，或自己手寫這份設定，就填 `main`。

要匯出的話，按編輯器右上角的 Marp 圖示，選 Export slide deck，可以存成 HTML、PDF 或 PPTX。PDF 和 PPTX 一樣要有 Chrome、Edge 或 Firefox。這樣匯出不會處理 Mermaid 圖。

## 匯出前檢查

```bash
npm run check -- data/slides.md
```

它會列出有問題的頁碼、行號和原因：

| 規則 | 檢查什麼 | 等級 |
| ---- | -------- | ---- |
| R1 超框 | 內容超出投影片範圍 | error |
| R2 黏頁 | `</div>` 這類以 `<` 開頭的行，下一行直接接 `---`，兩頁會黏成一頁。中間空一行就好 | error |
| R3 破圖 | 圖片檔找不到 | error；CSS 裡的 `url()` 是 warning |
| R4 未定義 class | 用到主題裡沒有的 class，會附上相近的名稱 | warning；舊名是 info |
| R5 未填佔位 | 還有 `【填：…】` 沒換掉 | warning；其他 `【…】` 是 info |

- 有 error 就要修，info 只是提醒。加 `--strict` 會把沒填的 `【填：…】` 也當成 error，加 `--json` 輸出成 JSON。用了自己的主題，跟轉檔一樣加 `--theme-set <路徑>`。
- R1 要有 Chrome 或 Edge。找不到時會印出「R1 沒有檢查」，那不算通過；瀏覽器裝在特別的位置，就用環境變數 `CHROME_PATH` 指定。不想跑 R1 就加 `--no-browser`。
- 起手包裡沒有這個指令。要檢查的話，照[快速開始](#快速開始)裝好這個工具，在它的資料夾跑 `npm run check -- <起手包資料夾>/slides.md`。

## 用 Claude Code 做簡報

這個 repo 也是 Claude Code 的外掛（plugin），裝好後說「幫我做一份簡報」，它會先問場合、聽眾、時長，再排整份簡報。

```text
/plugin marketplace add wayhong0928/md-to-slides
/plugin install md-to-slides@md-to-slides
```

它能做哪兩種輸出、要另外準備什麼，見 [plugin/README.md](plugin/README.md)。

## 排錯

### 中文變成方塊

Linux 照[安裝與環境需求](#安裝與環境需求)裝 `fonts-noto-cjk`；macOS 跑 `brew install --cask font-noto-sans-cjk`。

### 轉 PDF、PPTX 或 Mermaid 圖時出現 Chromium 或 Puppeteer 錯誤

Linux 先裝好[系統套件](#安裝與環境需求)。在 Docker 或 CI 裡，轉檔前設 `export CHROME_NO_SANDBOX=1`，跑 `npm run check` 前設 `export PUPPETEER_ARGS='--no-sandbox --disable-setuid-sandbox'`。其他情況查 [Puppeteer 的排錯頁](https://pptr.dev/troubleshooting)。

### Mermaid 圖失敗

任何一張圖失敗，整次轉檔就會停下來，不會輸出檔案。看終端機的 ❌ 訊息找出是哪張圖，編號從 0 起算，`diagram-1` 是第二張。修正語法後重新執行。

### 輸入資料夾不能寫入

轉檔和檢查都會在簡報旁邊放暫存檔，結束時刪除。唯讀的資料夾要先複製到可以寫入的位置。中途被強制關掉留下的檔案，檔名以 `.md-to-slides-` 開頭，可以直接刪。

### Node.js 版本太舊

到 [nodejs.org](https://nodejs.org/) 裝新版；有用 nvm 的話，跑 `nvm install 22 && nvm use 22`。

還是不行，請到 [Issues](https://github.com/wayhong0928/md-to-slides/issues) 回報，附上作業系統和錯誤訊息。

## 授權

MIT，見 [LICENSE](LICENSE)。想改這個工具本身，目錄結構、建置流程和維護指令在 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。
