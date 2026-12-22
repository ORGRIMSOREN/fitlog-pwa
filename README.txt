FITLOG iOS PWA v2
==================
檔案：
- index.html：主要介面
- manifest.json：PWA 名稱、圖示與啟動設定
- service-worker.js：離線快取
- icons/：主畫面圖示

iPhone 測試方式：
1. 將整個資料夾內容部署到支援 HTTPS 的靜態網站空間（例如 GitHub Pages）。
2. 用 iPhone Safari 開啟 HTTPS 網址。
3. 點分享 -> 加入主畫面 -> 新增。
4. 從主畫面開啟 FITLOG。

注意：
- PWA/service worker 需要 HTTPS（localhost 開發例外），直接點開本機 HTML 不會啟用完整安裝與離線快取。
- 訓練紀錄存於該瀏覽器 localStorage。清除網站資料可能會清掉紀錄；請定期使用「匯出備份」。
- 不包含雲端同步或登入功能。
