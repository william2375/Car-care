Car Care Manager｜正式部署套件

套件檔案
- index.html：Car Care Manager v2 主程式
- service-worker.js：離線快取與更新管理
- manifest.webmanifest：PWA 安裝資訊
- icon-1024.png：1024 × 1024 主圖示
- icon-512.png：512 × 512 PWA 圖示
- icon-192.png：192 × 192 PWA 圖示
- apple-touch-icon.png：180 × 180 iOS 主畫面圖示

GitHub Pages 部署
1. 解壓縮 ZIP。
2. 將全部檔案放在 GitHub Pages 發布根目錄（Repository 根目錄或設定的 /docs 目錄）。
3. 到 Repository → Settings → Pages，確認 Branch 與發布資料夾。
4. 使用 GitHub Pages 的 HTTPS 網址開啟一次，等待資源與 Service Worker 完成快取。
5. iPhone Safari 開啟網址，點選「分享」→「加入主畫面」。

資料安全
- 保留原資料庫名稱 CarCareManagerDB 與既有資料表版本，不主動清除本機資料。
- IndexedDB 依來源網址隔離。若舊版使用不同網址或直接以檔案開啟，請先在舊版匯出 JSON，再到新版匯入。
- 若既有版本已部署在同一個 GitHub Pages 網址，請保留相同網址與 Repository 路徑。
- 離線功能需先在線上成功開啟一次；首次載入時，外部 CDN 資源仍可能需要網路。
- 請整包部署，不要只上傳 index.html。
