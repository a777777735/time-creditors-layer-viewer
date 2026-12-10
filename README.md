# 《時間的債權人》2D 分層圖層與八方圖檢視器

純靜態前端網頁（零建置步驟），所有圖片直接從 Google Drive `99_全書共享素材庫` 讀取：
- 5 張核心場景圖（`02_核心場景圖_Locations`）
- 7 張透明去背圖層（`05_透明去背元件層_PNG_Layers`）
- 6 位角色八方圖 + 5 項道具八方圖（`06_2D遊戲八方圖_8Dir_Sprites`）

## 部署方式
- **Cloudflare Pages / Workers**：連結此 GitHub Repo，輸出目錄設為 `public`（已附 `wrangler.jsonc`）。
- **Firebase Hosting**：在 Firebase Console 連結此 GitHub Repo，或執行 `firebase deploy --only hosting`（已附 `firebase.json`）。
