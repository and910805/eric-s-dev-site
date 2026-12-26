# Eric’s Dev Portfolio

這是我的[個人網站](https://kuanlin.online/)原始碼。我把資安工作的實務筆記和自己開發的工具放在一起，讓讀者能從一篇文章找到相關作品。

## 從哪裡開始

- **想讀文章**　[第一年做資安，從哪裡開始？](doc/2025-ithome-ironman/day-01.md) 是 2025 iThome 鐵人賽系列的第一篇，談到工具導入、制度與教育訓練。
- **想看作品**　到 [GitHub 個人首頁](https://github.com/and910805) 看精選專案和已合併的開源貢獻。
- **想看網站怎麼做**　前端使用 React、Vite 與 Tailwind CSS。[src](src) 放網站程式，[doc](doc) 收錄文章，[scripts](scripts) 放維護工具。

## 在本機預覽

安裝 Node.js 和 npm，於儲存庫根目錄執行下列指令。

```sh
npm ci
npm run dev
```

開發伺服器會嘗試開啟瀏覽器，也可以使用終端機顯示的網址。要檢查正式建置結果，先結束開發伺服器，再執行下列指令。

```sh
npm run build
npm run preview
```

新增文章與 Cloudflare 本機開發的指令列在 [package.json](package.json)。
