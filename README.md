# AI 智慧車牌辨識停車場管理系統

這是一個以 HTML、CSS、JavaScript 製作的智慧停車場互動展示專案，提供車輛進出場、車牌格式驗證、車位管理、計費與歷史紀錄等操作示範。

## 功能特色

- 汽車與機車分流管理：汽車 30 格、機車 50 格。
- 車牌輸入、隨機產生及台灣車牌格式檢查。
- 防止同一車牌重複進場。
- 防止不在場車牌執行出場結算。
- 進場時分配對應車種空車位，完成出場付款後釋放車位。
- 車位即時平面圖：綠色代表空車位，紅色代表使用中。
- 汽車計次收費、機車按時計費，並支援凌晨 01:00 跨日分段計費。
- 出場時間與應繳金額明細、歷史紀錄及 CSV 匯出。
- 使用瀏覽器 LocalStorage 保存示範資料。

## 重要說明

- 本專案為課程專題展示版。車牌辨識/OCR 數值及辨識結果屬於**模擬模式**，並非已串接真正的 AI 車牌影像辨識服務。
- Webcam 功能用於展示攝影機影像預覽；不代表已完成影像辨識模型整合。
- 資料儲存在目前瀏覽器的 LocalStorage，不是中央伺服器資料庫；不同裝置或瀏覽器的資料不會自動同步。
- 系統使用 Tailwind CSS、Font Awesome 與 Google Fonts 的 CDN 資源，使用時需要網路連線。


## 線上展示（GitHub Pages）

網站首頁檔案為 `index.html`。完成 GitHub Pages 設定後，可由以下網址開啟：

https://p8181122-arch.github.io/-/

### 啟用 GitHub Pages

1. 開啟 Repository 的 **Settings → Pages**。
2. 在 **Build and deployment** 的 **Source** 選擇 **GitHub Actions**。
3. 回到 **Actions** 頁籤，確認 **Deploy static site to GitHub Pages** 工作流程成功。
4. 成功後即可透過上方網址瀏覽專題。

之後每次推送到 `main` 分支，GitHub Actions 都會自動重新部署網站。
