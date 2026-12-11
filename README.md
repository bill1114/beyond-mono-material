# Beyond Mono-Material — V13 / GitHub Pages

靜態網站，無需 npm、建置工具或伺服器。

1. 在 GitHub 建立公開 repository，名稱建議 `beyond-mono-material`。
2. 將本 ZIP 解壓縮，把 `index.html`、`assets/`、`.nojekyll`、`README.md` 上傳至 repository 根目錄（不是再包一層資料夾）。Commit 到 `main`。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save。
4. 等待部署成功，在 Settings → Pages 查看實際網址。預期格式：`https://YOUR-USERNAME.github.io/beyond-mono-material/`。
5. 確認公開內容已獲授權，使用無痕視窗及手機驗證。

本機預覽：在此目錄執行 `python -m http.server 8000`，開啟 `http://localhost:8000/`。

更新：編輯 index.html、assets/css/style.css 或 assets/js/main.js 後 commit。圖片使用相對路徑。

官方說明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
