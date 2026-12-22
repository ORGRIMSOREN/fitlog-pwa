FITLOG iOS PWA v3
1. 將此資料夾內所有檔案上傳至 GitHub Pages repository 根目錄。
2. 確認 index.html、manifest.json、service-worker.js 位於根目錄。
3. iPhone 使用 Safari 開啟 GitHub Pages 網址，再選「分享」→「加入主畫面」。
4. 舊版資料使用 localStorage 的 fitlog_records_v2 key；v3 沿用相同 key，會讀取既有紀錄。
5. 新版支援逐組輸入重量與次數，完成一個訓練日後彙整摘要。
注意：資料僅存在此裝置瀏覽器，不會自動雲端同步。更新版本前建議先從歷史紀錄匯出 JSON 備份。
