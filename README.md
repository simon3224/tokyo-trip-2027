# 東京・仙台 冬日慢遊（Firebase 版）

一個檔案的網站：`index.html`。3D 地圖、行程、待辦、筆記、討論區都在裡面。
登入用 Firebase Authentication（Google），資料存在 Cloud Firestore。

## 一次性設定

1. **確認 firebaseConfig**
   打開 `index.html`，找到最上面的 `firebaseConfig`（搜尋 `Firebase 設定`）。
   我是照截圖打的，請到 Firebase 主控台「專案設定 → 一般 → 你的應用程式」按複製鍵，整段貼上覆蓋，避免看錯字。
   （這段設定會出現在網頁上是正常的，不是密碼。）

2. **開啟 Google 登入**
   Firebase 主控台 → Authentication → 開始使用 → 登入方式 → Google → 啟用 → 選支援 email → 儲存。

3. **建立 Firestore 並貼上規則**
   Firestore Database → 建立資料庫 → 地區選 `asia-east1`（台灣）→ 正式版模式。
   建好後到「規則」分頁，把 `firestore.rules` 整份貼上，**把三個 Gmail 換成你們的**，按「發布」。

4. **推到 GitHub 並開 Pages**
   ```bash
   git add index.html README.md firestore.rules
   git commit -m "Tokyo Sendai trip site"
   git push
   ```
   GitHub repo → Settings → Pages → Source 選 `Deploy from a branch` → 選 `main` / `(root)` → Save。
   約 1 分鐘後網址會是 `https://你的帳號.github.io/repo名稱/`。

5. **把網域加到授權清單（沒做會登入失敗）**
   Firebase → Authentication → 設定 → 授權網域 → 新增 `你的帳號.github.io`。

## 之後要加人 / 換人
只要改 Firestore 規則裡的 Gmail 名單並發布，不用改網頁。

## 常見狀況
- 按登入跳出 `auth/unauthorized-domain`：第 5 步沒做。
- 登入後顯示「不在旅伴名單內」：Gmail 沒寫進規則，或大小寫/拼字不同。
- 手機瀏覽器擋彈出視窗：頁面會自動改用整頁跳轉登入。
- 行程內容本身寫在 HTML 裡，拿到網址的人都看得到；筆記、討論、待辦要登入且在名單內才看得到。
