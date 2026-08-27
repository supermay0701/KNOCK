# KNOCK — 專案記憶

## 專案本質
老闆鍵／摸魚打地鼠遊戲。**單一檔案 `index.html`**（HTML+CSS+JS 全在內，無建置工具、無依賴），直接用瀏覽器開啟即玩。介面偽裝成辦公軟體。

## 架構（index.html 內三個 screen）
1. `#setupScreen` — 偽 Word 設定頁：頭像上傳（canvas 去背+裁切）、偽裝樣式、時長、難度
2. `#gameScreen` — 遊玩頁：地鼠隨機出現，點擊得分
3. `#resultScreen` — 結算頁

## 偽裝樣式（skin）5 種
`excel`（預設）/ `vscode` / `terminal` / `outlook` / `pdf`
- 每種 skin 有獨立的遊玩區建構 `buildXxx()` + 出怪 `spawnMoleXxx()`
- 地鼠 共用 `bindHit(m, life, onHit)` 綁定命中/逃走；`reward()` 計分（combo 加成）
- **vscode/terminal/outlook/pdf 共用 `#codeHost`**，Excel 用 `#grid` 表格；地鼠一律掛在 `#moleLayer`（z-index 5）

## 三大功能（2026-08-27 已完成）
### 1. 遊玩外框跟著 skin 切換
- `GAME_CHROME` 設定表（title/icon/tab/editing 文字）＋ `applyGameChrome()`
- `#gameScreen` 上的 `gs-excel|gs-vscode|gs-terminal|gs-outlook|gs-pdf` class 驅動 CSS 外框（標題列顏色、HUD 配色、隱藏 ribbon-tabs/公式列/sheettabs）
- 遊玩 HUD 內含暫停/中斷按鈕：`#pauseBtn`、`#abortBtn`、`#hudEditing`

### 2. 遊玩中可暫停／中斷
- `pauseGame()` / `resumeGame()` / `togglePause()`：空白鍵或按鈕；清 timer + `clearLiveMoles()`（標記 dataset.state='gone' 防遲到 flee 計時器扣連擊）＋ `body.paused` 遮罩
- `abortGame()`：Esc 或按鈕，**兩段確認**（按鈕變「確定中斷？」2.5 秒）→ `endGame(true)`
- `endGame(aborted)` → `showResult(aborted)`；中斷時評語改「中途收工」

### 3. 結算畫面依 skin 呈現不同樣式
- `RES_CFG` 設定表 ＋ `#resultScreen` 上 `res-excel|res-vscode|res-terminal|res-outlook|res-pdf` class
- 各自的 `buildResultXxx()`：
  - excel：綠色表格成績單（`buildResultExcel`）
  - vscode：`report.md` 假 JS 物件語法著色（`.vscres`）
  - terminal：黑底 `$ knock --report` 指令輸出＋閃爍游標（`.termres`）
  - outlook：收到的通知信格式（`.olres`）
  - pdf：白紙成績單＋右上紅色評級印章（`.pdfres`、`.pdfres-stamp`）

## 其他要點
- 評級：S≥6000 / A≥4500 / B≥3000 / C≥1500 / D
- localStorage（key 前綴 `knock.`）：`knock.avatar`、`knock.theme`、`knock.settings`、`knock.best`
- 頭像預設為內嵌 SVG；上傳會去背（四角偵測+洪水填充）+ `squareCrop`
- 遊玩快捷鍵：Space=暫停、Esc=中斷（僅 gameScreen active 時）
- 注意：檔案中曾有重複 `endGame` 宣告的歷史問題，已清理；改動後用 node 驗證 script 語法（`new Function(js)`）

## 驗證方式
```powershell
node -e "const fs=require('fs');const m=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/);new Function(m[1]);console.log('OK')"
```