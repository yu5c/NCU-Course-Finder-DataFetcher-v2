# NCU Course Finder 資料更新器（個人副本）

這是我為個人使用而複製、修改及設定的課程資料更新器，**不是原作者官方維護或營運的服務**。

- **原始專案／出處：** [zetaraku/NCU-Course-Finder-DataFetcher-v2](https://github.com/zetaraku/NCU-Course-Finder-DataFetcher-v2)
- **原作者：** Raku Zeta
- **搭配的個人前端副本：** [yu5c/NCU-Course-Finder-v6](https://github.com/yu5c/NCU-Course-Finder-v6)
- **個人網站：** [https://yu5c.github.io/NCU-Course-Finder-v6/](https://yu5c.github.io/NCU-Course-Finder-v6/)

## 用途與個人設定

此專案從[中央大學課程查詢系統](https://cis.ncu.edu.tw/)取得課程資料，產生前端使用的 JSON：`data/dynamic/all.json`。GitHub Actions 可執行資料更新工作，前端網站則由另一個 repo 的 GitHub Actions 建置並部署到 GitHub Pages。

目前資料更新 workflow 僅提供手動執行，**定期排程目前停用**。需要更新資料時，請到本 repo 的 **Actions → Update Course Data → Run workflow** 執行；成功後，更新的 JSON 會提交回此 repo，個人網站讀取該檔案。

## 本機執行

需要 Node.js。設定資料庫路徑、安裝套件並更新資料：

```sh
cp .env.example .env
npm install
npm run update
```

更新後的資料位於 `data/dynamic/all.json`；SQLite 資料庫路徑由 `.env` 中的 `DB_PATH` 設定。

## 授權與致謝

原始專案以 MIT License 授權。此副本保留原始授權與著作權聲明；請參閱 [`LICENSE`](./LICENSE)。感謝原作者及貢獻者提供此專案。
