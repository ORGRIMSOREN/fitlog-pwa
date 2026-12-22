FITLOG iOS PWA v4（循環式排程）

1. 將 index.html、manifest.json、service-worker.js 放在 GitHub repository 根目錄。
2. 自行準備 icons/icon-192.png、icons/icon-512.png（可沿用 v3 的圖示）。
3. iPhone 用 Safari 開啟 GitHub Pages 網址 → 分享 → 加入主畫面。
4. 歷史紀錄沿用 localStorage key「fitlog_records_v2」，v3 的資料會自動延續，不會遺失。
5. 本版新增：
   - 循環式排程（推→拉→腿→推...），不綁定星期幾
   - 草稿自動儲存：暫停或切頁不會清空未完成的輸入
   - 本地時區日期，避免跨日誤記
   - 嚴格驗證重量與次數（必須為正數）
   - 歷史與摘要改用安全 DOM 操作，不再用字串拼接 innerHTML
   - 新版本更新會提示，不會自動覆蓋草稿
6. 「跳過動作」功能尚未加入，留待下一階段處理。
7. 資料僅存在裝置瀏覽器，不會雲端同步；更新前請先在歷史紀錄頁匯出 JSON 備份。