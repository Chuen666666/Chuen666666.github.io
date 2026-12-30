# GitHub Actions 編輯指引

- `deploy.yml` 使用 Ubuntu、Bash 和 Node.js 24 建置 Hexo。推送 `main` 後發布至 GitHub Pages。`notify_dc.yml` 只在 `main` 的提交訊息以 `publish` 開頭時發送通知。
- Pages 和 OIDC 權限僅給部署工作。透過 GitHub Actions Secrets 傳入 Webhook，以資料傳遞檔名，並用 JSON 函式庫產生通知內容。維持 npm 鎖檔快取和可重現安裝。
- 修改後驗證 YAML、Actions expression 和 Bash。建置流程跑 `npm ci`、`npm run clean`、`npm run build`；通知流程測試空值、中文、空白及引號檔名。實際部署或發送通知需明確授權。
- 優先讓程式碼自明，只有需要說明不明顯的原因或限制時才寫註解。
