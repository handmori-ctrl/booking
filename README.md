# 手作森林｜LINE 登入入口頁（LIFF）

GitHub Pages：https://handmori-ctrl.github.io/booking/ （repo **handmori-ctrl/booking**，Pages 從 main 分支根目錄）。
這一頁只有 index.html，沒有任何密碼或金鑰（LIFF ID 是公開的）。

## 為什麼需要這一頁
約課頁是 Google Apps Script 網頁，實際畫面跑在 googleusercontent 的 iframe 裡，LIFF SDK 無法在裡面初始化。
所以由這一頁負責 LINE 登入，再把身分交給約課系統。

## 流程
1. 同學從官方 LINE 選單打開 LIFF 網址 https://liff.line.me/2013121855-CMv9mPNS → LINE 開這一頁。
2. `liff.init({ liffId })`；沒登入就 `liff.login()`（在 LINE 裡是自動的）。
3. `liff.getIDToken()` 取得 ID token，用 `fetch POST`（Content-Type: text/plain，沒有 CORS 預檢）送到 Apps Script 的 `doPost`。
4. Apps Script 向 LINE 驗證 token（iss / aud / exp），回一張 **一次性入場券**（2 分鐘、只能用一次）。
5. 這一頁打開 `GAS_EXEC_URL?lt=入場券`。ID token 不會出現在網址裡。
6. 萬一瀏覽器擋了 fetch，改用一般表單 POST（token 在內文），Apps Script 回一頁「繼續到約課頁」按鈕。

不是在 LINE 裡打開（電腦、一般瀏覽器）：顯示說明，可以選「用 LINE 登入」或「直接開啟約課頁（填手機姓名）」。
`?page=admin`：直接轉到老師後台，不走 LINE。預設導向正式版（live）；`?env=demo` 切到示範版（舊的 `?target=demo` 也可用）。

## 設定（index.html 最上面）
| 常數 | 目前值 |
|---|---|
| LIFF_ID | 2013121855-CMv9mPNS |
| ENTRY_URL | https://handmori-ctrl.github.io/booking/ |
| GAS_EXEC_URLS.demo | 示範版 exec 網址 |
| GAS_EXEC_URLS.live | 正式版 exec 網址（AKfycbwiHLX1…ePQ），預設導向 |
| DEFAULT_TARGET | live |

## LINE Developers 要確認的設定
- LIFF app 的 **Endpoint URL** = `https://handmori-ctrl.github.io/booking/`
- **Scopes**：勾 `openid`（一定要，才拿得到 ID token）與 `profile`（ID token 才會有名稱）。
- Size：Full。
- 頻道目前是 **Developing**：只有頻道管理員和測試人員能登入。給同學用之前要 Publish。
- 官方帳號的圖文選單「我的預約」連到 LIFF 網址（PoC 階段先不要放上去，測完再放）。

## Apps Script 端（約課系統）
- 指令碼屬性 `LINE_LOGIN_CHANNEL_ID` = 2013121855
- 指令碼屬性 `LINE_LOGIN_MODE` = off / optional / required（老師後台「…」→「LINE 登入與綁定」也可以切）
- 部署後在編輯器執行一次 `authorizeLineLogin`，授權「連到外部服務」。
