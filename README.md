# jiugong-tunnel

九宮坑道 解說展示（烈嶼・小金門）— 公開頁面，GitHub Pages。

- 網址：https://clairesun6767.github.io/jiugong-tunnel/
- QR Code 指向同一個網址（`qr/qr-andong-*.png` 為舊名版，已作廢）
- 分支 `main` / 根目錄直接發佈（`.nojekyll`，不走 Jekyll build）
- 單檔靜態頁 `index.html`：CSS 內嵌、無外部依賴 → 手機掃 QR 開啟快，不會因 CDN 掛掉變空白

## 之後怎麼換內容

1. 只改 `index.html` 裡 `內容區` 註解包住的那一段（含 `<head>` 的 title / description）。
2. 放圖片：建 `assets/`，用相對路徑 `assets/xxx.jpg`。
3. 推上去約 1 分鐘自動更新，**網址不變、QR 不用重印**：

```bash
cd D:/Projects/jiugong-tunnel
git add -A && git commit -m "update content" && git push
```

## QR Code

```bash
cd D:/Projects/jiugong-tunnel/qr && python gen_qr.py
```

輸出：`qr-andong-1200.png`（純 QR）、`qr-andong-card.png`（含字卡，現場張貼用）。
解碼回驗：

```bash
uv run --with zxing-cpp --with pillow python -c "import zxingcpp;from PIL import Image;print(zxingcpp.read_barcodes(Image.open('qr/qr-andong-card.png'))[0].text)"
```

## 驗證

```bash
curl -sI https://clairesun6767.github.io/jiugong-tunnel/ | head -1   # 期望 200
```

## 內容出處

烈嶼鄉公所「烈嶼旅遊網」、金門觀光旅遊網、內政部國家公園署金門國家公園管理處。改稿時請保留頁尾的資料來源註記。
