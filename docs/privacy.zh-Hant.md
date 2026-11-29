# 隱私權聲明 (繁體中文)

## 總管述

本應用程式（MIT UML Markdown Viewer）高度重視使用者隱私權，不收集、不儲存也不傳送任何個人識別資訊。

## 資料收集與使用原則

- **無帳號系統**：本應用程式完全無註冊、登入或認證功能，使用者無需提供任何帳號資訊。
- **無分析/遙測/廣告**：本應用程式不包含任何第三方分析服務（如 Google Analytics）、不收集使用遙測資料，亦不顯示任何形式的廣告。
- **Mermaid 全本機渲染**：所有 Mermaid 圖表均在使用者裝置上本地渲染，不經過任何伺服器處理，確圖表內容不外洩。

## PlantUML 連線說明

- **預設連線行為**：PlantUML 功能預設會向 https://www.plantuml.com/plantuml/svg 發送 deflate 編碼的 URL GET 請求，以將圖表轉換為 SVG 格式。
- **機敏圖表切換建議**：若使用者處理機敏或機密圖表，強烈建議於設定中切換為本機 Docker 執行或自架 PlantUML 端點，以避免圖表內容經過第三方伺服器傳輸。

## 檔案處理原則

- **檔案僅在裝置端讀寫**：所有使用者上傳或產生的檔案僅儲存在本地裝置上，不上傳至雲端伺服器，不外流至任何第三方。
- **localStorage 6 個鍍值**：本應用程式於 localStorage 中儲存以下 6 個鍵值，僅用於記憶使用者偏好與狀態：
  1. `window-position` - 視窗位置座標
  2. `window-size` - 視窗尺寸
  3. `sidebar-collapse` - 側邏欄收合狀態
  4. `current-file` - 目前開啟的檔案路徑
  5. `editor-theme` - 編輯主題設定
  6. `font-size` - 字體大小
- **IndexedDB 儲存**：
  - `markdown-uml-viewer-cache` - Markdown 原始碼快取
  - `svg-cache` - 渲染後的 SVG 圖表快取

## 聯絡/控制者資訊

- **控制者**：MIT 台灣智造 AI 代工，Made In Taiwan + Make Innovation Tech.
- **網址**：https://mit.com.tw/

對於本隱私權聲明有任何疑問或問題，歡迎透過 https://mit.com.tw/ 聯絡我們。