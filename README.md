# andong

安東二營區公開頁面（GitHub Pages）。

- 網址：https://clairesun6767.github.io/andong/
- 分支：`main` / 根目錄直接發佈（`.nojekyll`，不走 Jekyll build）
- 單檔靜態頁：`index.html`（內嵌 CSS、無外部依賴 → 手機掃 QR 開啟快，不會因 CDN 掛掉變空白）

## 之後怎麼換內容

1. 只改 `index.html` 中 `內容區` 註解包住的那一段（含 `<head>` 的 `title` / `description`）。
2. 要放圖片：建 `assets/` 放檔，用相對路徑 `assets/xxx.jpg`。
3. 推上去即自動重新發佈（約 1 分鐘）：

```bash
cd D:/Projects/andong
git add -A && git commit -m "update content" && git push
```

網址不變 → QR Code 不用重印。

## 驗證

```bash
curl -sI https://clairesun6767.github.io/andong/ | head -1   # 期望 200
```
