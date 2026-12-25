# way-for-fun

## 中文

寶寶走走（way-for-fun）：輸入寶寶年齡和出發地，推薦交通時間合計 4 小時內可以來回、適合這個年齡的出遊地點；再只用你勾選的交通方式（開車、公車、捷運、走路，可複選）排出交通方式和從出門到回家的時間表，排不出來時說明原因。這個 repo 本身不部署，用 submodule 掛著前端和後端兩個子系統，規格寫在 [`docs/SPEC_DRAFT.md`](docs/SPEC_DRAFT.md)，各子系統的細節看它們自己的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| `way-for-fun-web` | [way-for-fun/way-for-fun-web](https://github.com/way-for-fun/way-for-fun-web) | 前端，GitHub Pages |
| `router-backend` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | 後端，Render；這個專案的部分在 `apps/way_for_fun`，網址前綴 `/way-for-fun` |

### 使用方式

**第一次拿到全部程式碼：**
```bash
git clone --recurse-submodules https://github.com/beethoreven/way-for-fun.git
```

**已經 clone 過，只是要把子模組抓齊：**
```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**
```bash
cd way-for-fun-web
git pull origin main
cd ..
git add way-for-fun-web
git commit -m "Update way-for-fun-web submodule pointer"
```

最後的 `git add` 加 `git commit` 不能省：meta repo 記的是每個子模組「指到哪一個 commit」，不更新這個指標，別人 clone 下來拿到的還是舊版本。

### 上線 SOP

前端和後端互相引用對方的網址，所以照下面的順序做：前端網址要填進後端的 `WAY_FOR_FUN__ALLOWED_ORIGINS` 和 Google 瀏覽器金鑰的網站限制；後端網址要寫在前端 `index.html` 的設定和 CSP。少一條，網站就會「連不上伺服器」或地圖顯示金鑰錯誤。

#### 1. Google Cloud：專案、API 與兩把金鑰

1. 建專案 `way-for-fun`：https://console.cloud.google.com/projectcreate
2. 綁定帳單帳戶：https://console.cloud.google.com/billing 。同一個帳單帳戶下其他專案用的 Google Maps 會共用每月免費額度。
3. 啟用三個 API（每頁按「啟用」）：
   - Places API (New)：https://console.cloud.google.com/apis/library/places.googleapis.com
   - Routes API：https://console.cloud.google.com/apis/library/routes.googleapis.com
   - Maps Embed API：https://console.cloud.google.com/apis/library/maps-embed-backend.googleapis.com
4. 到 https://console.cloud.google.com/apis/credentials 按「建立憑證」→「API 金鑰」，建兩把：
   - **伺服器金鑰**：「API 限制」選「限制金鑰」，只勾 Places API (New)、Routes API。這把只放在後端的環境變數。
   - **瀏覽器金鑰**：「應用程式限制」選「網站」，加入 `https://way-for-fun.github.io/*` 和 `http://localhost:5173/*`（只寫到網域：瀏覽器送給 Google 的來源只有網域，不含 `/way-for-fun-web/` 這段路徑）；「API 限制」只勾 Maps Embed API。

#### 2. Neon：資料庫

1. 到 https://console.neon.tech/app/projects 按「New Project」：名稱 `way-for-fun`，Postgres 18，區域 AWS Asia Pacific (Singapore)。
2. 在專案的「Connect」對話框選「Pooled connection」，複製連線字串（主機名稱含 `-pooler`）。

#### 3. 後端：router-backend

1. **先部署程式，再加環境變數。** router-backend 在啟動時會檢查：前綴對不到任何 App 的環境變數會讓整台服務起不來。所以要等含 `apps/way_for_fun` 的版本在 Render 上線之後，才加 `WAY_FOR_FUN__` 開頭的變數。
2. 到 https://dashboard.render.com/ → router-backend → Environment，新增：

   | 變數 | 值 |
   |---|---|
   | `WAY_FOR_FUN__DATABASE_URL` | 第 2 步的 Neon 連線字串 |
   | `WAY_FOR_FUN__GOOGLE_MAPS_API_KEY` | 第 1 步的伺服器金鑰 |
   | `WAY_FOR_FUN__ALLOWED_ORIGINS` | `https://way-for-fun.github.io`（只寫來源，不加路徑和結尾的 `/`） |
   | `WAY_FOR_FUN__FAMILY_KEY` | 家人通行碼：至少 32 個字元的亂數（英文字母、數字、`-`、`_`），不要加引號 |

   按「Save Changes」，Render 會自動重新部署。要換掉通行碼時改這個變數，舊的連結立刻失效。
3. 確認：打開 https://router-backend-3hl2.onrender.com/way-for-fun/ready ，回應的 `missing` 是空的。

#### 4. 前端：way-for-fun-web

1. 把第 1 步的瀏覽器金鑰填進 `way-for-fun-web/index.html` 的 `__WAY_FOR_FUN_MAPS_EMBED_KEY__`。
2. 照 way-for-fun-web README 的 Part B 開啟 GitHub Pages；之後 push 到 main 就會發布。
3. 確認 `index.html` 開頭 CSP 的 `connect-src` 有後端主機 `https://router-backend-3hl2.onrender.com`。

#### 5. 上線後確認

- 用手機打開 `https://way-for-fun.github.io/way-for-fun-web/#key=<通行碼>`，輸入年齡和出發地，推薦清單出現。每台裝置都要用這個連結打開一次；加到主畫面之後，在那裡把連結再貼一次。
- 選兩三個地點排一次行程，時間表出現；存起來，關掉瀏覽器再打開，存好的行程還在，打開會重新計算。

---

## English

way-for-fun (寶寶走走): enter a baby's age and a starting point to get outing ideas suited to that age and reachable within 4 hours of total round-trip travel; then build the transport plan and a door-to-door timetable using only the transport modes you select (car, bus, metro, walking; any combination). When no plan is possible, it explains why. This repo is not deployed itself: it holds the frontend and the backend as submodules, the specification lives in [`docs/SPEC_DRAFT.md`](docs/SPEC_DRAFT.md) (Chinese), and each subsystem's README has the details.

### Subsystems

| Subsystem | Repo | Deployment/Output |
|---|---|---|
| `way-for-fun-web` | [way-for-fun/way-for-fun-web](https://github.com/way-for-fun/way-for-fun-web) | Frontend, GitHub Pages |
| `router-backend` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | Backend, Render; this project's part is `apps/way_for_fun`, URL prefix `/way-for-fun` |

### Usage

**Get all the code for the first time:**
```bash
git clone --recurse-submodules https://github.com/beethoreven/way-for-fun.git
```

**Already cloned, just fetch the submodules:**
```bash
git submodule update --init --recursive
```

**Update a submodule to the latest version of its own repo:**
```bash
cd way-for-fun-web
git pull origin main
cd ..
git add way-for-fun-web
git commit -m "Update way-for-fun-web submodule pointer"
```

The final `git add` and `git commit` are required: the meta repo records which commit each submodule points to, and without updating that pointer, anyone who clones gets the old version.

### Setup Guide

The frontend and backend reference each other's URLs, so follow this order: the frontend URL goes into the backend's `WAY_FOR_FUN__ALLOWED_ORIGINS` and the website restriction of the Google browser key; the backend URL lives in the settings and CSP of the frontend's `index.html`. Miss one and the site cannot reach the server, or the map shows a key error.

#### 1. Google Cloud: Project, APIs and Two Keys

1. Create the project `way-for-fun`: https://console.cloud.google.com/projectcreate
2. Link a billing account: https://console.cloud.google.com/billing . Google Maps usage by other projects on the same billing account shares the monthly free allowance.
3. Enable three APIs (press "Enable" on each page):
   - Places API (New): https://console.cloud.google.com/apis/library/places.googleapis.com
   - Routes API: https://console.cloud.google.com/apis/library/routes.googleapis.com
   - Maps Embed API: https://console.cloud.google.com/apis/library/maps-embed-backend.googleapis.com
4. At https://console.cloud.google.com/apis/credentials choose "Create credentials" → "API key" and create two keys:
   - **Server key**: under "API restrictions" choose "Restrict key" and tick only Places API (New) and Routes API. This key lives only in backend environment variables.
   - **Browser key**: under "Application restrictions" choose "Websites" and add `https://way-for-fun.github.io/*` and `http://localhost:5173/*` (domain only: the referrer the browser sends to Google carries only the origin, not the `/way-for-fun-web/` path); under "API restrictions" tick only Maps Embed API.

#### 2. Neon: Database

1. At https://console.neon.tech/app/projects choose "New Project": name `way-for-fun`, Postgres 18, region AWS Asia Pacific (Singapore).
2. In the project's "Connect" dialog choose "Pooled connection" and copy the connection string (the host name contains `-pooler`).

#### 3. Backend: router-backend

1. **Deploy the code first, then add the environment variables.** router-backend checks at startup that every prefixed variable matches an app; a prefix with no app stops the whole service from starting. So only add `WAY_FOR_FUN__` variables after the version containing `apps/way_for_fun` is live on Render.
2. At https://dashboard.render.com/ → router-backend → Environment, add:

   | Variable | Value |
   |---|---|
   | `WAY_FOR_FUN__DATABASE_URL` | the Neon connection string from step 2 |
   | `WAY_FOR_FUN__GOOGLE_MAPS_API_KEY` | the server key from step 1 |
   | `WAY_FOR_FUN__ALLOWED_ORIGINS` | `https://way-for-fun.github.io` (origin only, no path or trailing `/`) |
   | `WAY_FOR_FUN__FAMILY_KEY` | the family key: at least 32 random characters (letters, digits, `-`, `_`), without quotes |

   Press "Save Changes"; Render redeploys automatically. To replace the key, change this variable; old links stop working at once.
3. Verify: open https://router-backend-3hl2.onrender.com/way-for-fun/ready ; `missing` in the response is empty.

#### 4. Frontend: way-for-fun-web

1. Put the browser key from step 1 into `__WAY_FOR_FUN_MAPS_EMBED_KEY__` in `way-for-fun-web/index.html`.
2. Turn on GitHub Pages as in Part B of the way-for-fun-web README; after that, pushing to main publishes.
3. Check that `connect-src` in the CSP at the top of `index.html` contains the backend host `https://router-backend-3hl2.onrender.com`.

#### 5. Post-Launch Checks

- On a phone, open `https://way-for-fun.github.io/way-for-fun-web/#key=<key>`, enter an age and a starting point; the recommendation list appears. Open this link once on every device; after adding the site to the Home Screen, paste the link there once more.
- Pick two or three places and plan a day; the timetable appears. Save it, close the browser and reopen: the saved plan is still there and is recomputed when opened.
