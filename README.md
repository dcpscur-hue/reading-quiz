# 線上閱讀測驗｜學生作答頁

國語文學習單設計模組的學生作答頁（GitHub Pages）。

- 學生用老師提供的連結或 QR Code 開啟：`https://dcpscur-hue.github.io/reading-quiz/?quiz=測驗代碼`
- 只需輸入班級與座號，不輸入姓名。
- 題目、改分與成績都在學校的 Google Apps Script 後端；本頁不含任何答案或學生資料。
- API 網址由老師頁面產生的連結自動帶入（`&api=`），也可直接填在 `index.html` 的 `API_URL`。

## 使用說明（公開）
- 任何人都可以看：`https://dcpscur-hue.github.io/reading-quiz/guide.html`
- 系統免登入使用；學習單與測驗題目存在老師自己的瀏覽器，線上測驗只在伺服器暫存最多 6 小時，不建立試算表。
