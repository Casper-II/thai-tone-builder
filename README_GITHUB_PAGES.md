# Thai Tone Builder PWA v0.4.12

## 本次更新
1. 移除「查詢 โ-ะ 遇尾音省略規則」按鍵及其前端說明面板。
2. โ-ะ 遇尾音省略規則保留於後台資料：`08_特殊拼字例外` 與 `tone_spelling_exceptions.json`。
3. 保留網站拼字呈現邏輯：母音為 โ-ะ 且選擇韻尾時，拼寫省略 โ 與 ะ，發音仍保留 /o/。
4. 聲調仍依 `11_教材規則矩陣` 判定，不由拼字省略例外自行推導。
5. 保留原有母音表、前引字、聲母按鍵、IPA、聲調運圖與 GitHub Pages 工作流程。

## GitHub Pages 更新部署
1. 解壓縮本專案包。
2. 開啟 GitHub：`Casper-II/thai-tone-builder`。
3. 將解壓縮後的所有檔案與資料夾上傳至 repository 根目錄，覆蓋同名舊檔。
4. 確認 `.github/workflows/pages.yml` 位於正確路徑 `.github/workflows/pages.yml`。
5. Commit changes 至 `main`。
6. 進入 Actions，等待 `Deploy Thai Tone Builder to GitHub Pages` 執行成功（綠色勾勾）。
7. 開啟 Pages 網站，使用強制重新整理；手機若仍顯示舊版，關閉已安裝 PWA 後重新開啟，必要時清除網站資料再重新安裝。

## 注意
- 請上傳整個套件內容，不要只上傳 `index.html`。
- `Thai_Tone_Builder_Google_Sheets_Rule_Source.xlsx` 是本次提供的資料庫來源檔；Google Sheets 若另有後續修改，需同步更新此檔與 JSON。
