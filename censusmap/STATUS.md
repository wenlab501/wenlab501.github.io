# Taiwan Social Explorer｜修復紀錄

## 2026-12-16｜英文版地圖示範

- 範圍：修復英文版圖層，不更動中文版或任何普查資料。
- 問題：以 HTTPS 開啟英文版時，瀏覽器封鎖經 HTTP 取得的 TopoJSON，載入圖資後報 `topojson is not defined`，勾選圖層仍是空白。
- 修正：`en/index.html` 改用 repo 已有的 TopoJSON 1.6.19；`en/js/website.js` 的 Esri 衛星、灰階地圖改用 HTTPS。
- 驗證：本機 HTTPS 上以 Chromium 重現修前問題；修後實際開關六期人口密度（1956、1966、1980、1990、2000、2010）和 2010 行政區，圖層出現。密度圖例、人口變化圖及灰階切換通過；另直接確認兩組 Esri HTTPS 圖磚回應為 JPEG。未逐一驗證其他指標或正式站。
- 交接：以 Git 分支 `fix/censusmap-en-layer-demo` 保存。未合併或部署；經同意部署後，從正式英文入口重試 2010 密度、行政區、衛星／灰階及人口圖。文案和 2020 資料留待後續另議。
