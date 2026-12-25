# 寶寶走走（way-for-fun）規格

> 依 2026-12-08 核准的規劃整理。實作跟這份不一樣時，先改這份再改程式，兩邊保持一致。
> 這份文件公開：不寫家裡位置、家人資料，也不寫任何一台機器的資訊。

## 為什麼做、要做成什麼

一個給家人用的網站，做兩件事：

1. **推薦**：輸入寶寶年齡（單位可選「月」或「歲」）和出發地，推薦交通時間合計 4 小時內可以來回、適合這個年齡的出遊地點。
2. **排行程**：從推薦裡挑幾個地點，**只用使用者勾選的交通方式**（開車、公車、捷運、走路，可複選），排出最好的交通方式，以及從出門到回家的時間表。排不出來時，清楚說「排不出來」並說明原因，不偷偷改用別的交通方式。

網站只給自己家人用。沒有帳號，用一組家人通行碼擋外人（第 7 節）。後端放進既有的 router-backend，前端照 boo-king-king 的結構（meta repo 底下掛 submodule）。

---

## 0. 已確定的決定

### 0.1 使用者決定的（2026-12-08）

| 項目 | 決定 |
|---|---|
| 名稱 | 英文全名 **way-for-fun**，中文「寶寶走走」 |
| 使用者 | 只有自己家人，所以後端放進 router-backend |
| 登入 | 不做帳號。2026-12-25 起加一組家人通行碼，會花每月額度的 API 都要帶 |
| 交通方式 | 開車、公車、捷運、走路四種，可以任意複選。不加火車 |
| 開車加其他方式 | 每一段挑最好的方式；記住車停在哪裡，排「回去開車」的那一段，最後一定把車開回家 |
| 規劃不出來 | 直接說規劃不出來，不自動換交通方式 |
| 「一天內來回」 | 交通時間來回 4 小時內可以到 |
| 地點資料 | 只要免費、可靠的來源都用；可以用 Google Places |
| 年齡適合度 | 研究公開的建議來訂規則，必要時才用 LLM。LLM 用 Claude API 的 Claude Haiku 5.5（`claude-haiku-5-5`） |
| 存行程 | 只存在這台瀏覽器（localStorage），不存後端，不做分享 |
| 天氣 | 這一版不做 |
| 檔案結構 | 照抄 boo-king-king：meta repo `way-for-fun`，底下掛 `way-for-fun-web` 和 `router-backend` 兩個 submodule |

### 0.2 設計決定（可以推翻）

- **定位不用 IP。** 免費的 IP 服務現在都不好用（ipapi.co 只剩試用，IPinfo 免費版只到國家層級，ip-api 免費版只有 HTTP 而且禁止商用），台灣的精度也不夠。出發地用三種方式：存在瀏覽器裡的「家」、按按鈕抓手機定位、輸入地址。
- **LLM 只在離線匯入時用。** 用來把政府開放資料的文字分類成地點類別和設施資訊，結果存進資料庫重複使用。使用者在網站上操作時完全不呼叫 LLM。這樣成本固定、不怕被人刷，Anthropic 金鑰也不用放到 Render。另一個原因是 Google 條款禁止把 Google 的內容送進 LLM 再把結果存起來（見 2.7）。
- **排行程時考慮寶寶的作息。** 包括起床與就寢時間、小睡、餵奶、午餐，都有預設值，也都可以改。
- **存行程只存「怎麼排」，不存時間表。** Google 條款不允許儲存路線時間、Google 的地點名稱和營業時間，所以打開存下來的行程時，用同樣的順序和交通方式重新計算一次。
- **地圖用 Maps Embed API。** 免費、不限次數，CSP 只要加一條 frame-src。不用 Maps JavaScript API，因為它需要 nonce 或 `unsafe-inline`、`unsafe-eval`，跟現有的 CSP 衝突。
- **年齡範圍是 0 個月到 6 歲 11 個月**，也就是年齡規則有研究依據的範圍。超出時顯示「超出範圍」。
- **網址是 `https://way-for-fun.github.io/way-for-fun-web/`**：前端放在 GitHub organization `way-for-fun` 底下，用 GitHub Pages 發布。放在組織底下才有自己的來源，localStorage 不和個人帳號的其他 Pages 網站共用。GitHub Pages 不能設回應標頭，CSP 改寫在 `<meta>`，`frame-ancestors` 改用程式偵測被嵌入。

### 0.3 使用者第二輪的回答（2026-12-08）

| 項目 | 決定 |
|---|---|
| 「捷運」包含哪些 | 捷運，加上輕軌（淡海、安坑、高雄環狀）、桃園機場捷運、貓空纜車 |
| 「公車」包含哪些 | 只算市區公車，公路客運、國道客運都不算 |
| 4 小時怎麼算 | 整天所有交通段加總 ≤ 240 分。公車、捷運那段裡的走路和等車都算在內；停車、上下車、搭電梯這類緩衝不算 |
| 沒勾「走路」時 | 兩點之間的步行路線在 1 公里內，可以直接走過去，時間表標示「步行即可」；其他段照樣只用勾的交通方式 |
| repo 公開或私有 | way-for-fun、way-for-fun-web 都公開（跟 router-backend 一樣） |

---

## 1. 功能規格

### 1.1 共用輸入（存在這台瀏覽器，下次自動帶入）

| 欄位 | 規格 |
|---|---|
| 寶寶年齡 | 一個數字加上單位（月／歲）。單位是月時，只能填 0–83 的整數。單位是歲時，可以填 0–6，最多一位小數，換算成 floor(歲 × 12) 個月，用 floor 是為了讓年齡門檻偏保守。輸入後回顯換算結果，例如「= 6 個月（6–11 個月這一段）」，並標示「請填足歲」 |
| 出發地 | ①**家**：存在 localStorage，存顯示名稱和座標，不存完整門牌。②**用我現在的位置**：使用者按了才要權限，參數 `enableHighAccuracy:true, timeout:15s, maximumAge:5min`。精度超過 1 公里時提示「位置不精確」；被拒絕時說明怎麼重新開啟權限，並展開地址輸入框。③**輸入地址**：由後端呼叫 Places Autocomplete，只搜台灣，選定的地址可以「存成家」。座標必須落在台灣範圍內（含離島） |
| 交通方式 | 開車、公車、捷運、走路複選，至少選一種。記住上次的選擇 |
| 出遊日期 | 預設下一個週六，最遠到今天加 99 天（Google 大眾運輸的出發時間最遠 100 天；當天的出門時間可能比現在晚，所以留一天） |
| 寶寶作息（進階設定，預設收起來） | 起床 07:00；就寢 20:30，旁邊提示「台灣 0–3 歲的調查平均約 22:09，請依實際情況修改」；最早出門（預設起床後 90 分鐘）；最晚到家（預設就寢前 30 分鐘）；小睡用自動（依月齡推算）或手動（填平常的時段）；餵食方式（母乳／配方奶／混合）；餵奶間隔（6 個月預設 3.5 小時）；推車能不能平躺 |

### 1.2 功能一：推薦

- **輸入**：1.1 的年齡、出發地、交通方式、日期。
- **輸出**：最多 20 張地點卡，依分數排序；被判定「不建議」的另外收在「顯示不建議的 N 個」裡。每張卡的內容：
  - 名稱、類別、室內／戶外。
  - 年齡適合度（0–3 分加一句理由），例如「親子館：6–11 個月可以爬、可以一起玩，室內有冷氣」。
  - 條件標籤，分成 block／warn／info 三級，例如「6 個月以下避免直接日曬」「人多的室內場所，流行期注意腸病毒」。
  - 交通估計：每種選到的交通方式一行，例如「開車 單程約 35 分，來回約 70 分」。大眾運輸會標示「估計」或「已確認只用所選的交通方式」。
  - 設施資訊，有資料才顯示，例如「依法應設哺集乳室（推定）」。
  - 資料來源（交通部觀光署、文化部、Google Maps），以及「在 Google 地圖開啟」的連結。
- **篩選**：類別、室內／戶外、最長來回時間（拉桿，上限 240 分）。
- **「4 小時內可到」的判定**：用推薦當下的估計值判斷，來回時間 ≤ 240 分。
  - 有選開車時，這個地點的來回 = 開車去加開車回。車一定要開回家，所以單一地點不會出現「開車去、搭車回」。
  - 其他交通方式：去和回各自取所選方式中最快的。大眾運輸的時間包含走路和等車。
  - 沒勾走路時，步行路線在 1 公里內的地點也可以用走的（1.4 的例外）。
  - 只要其中一種組合 ≤ 240 分，就算可以到。
- **排序**：`最終分數 = 0.55 × 適合度 + 0.30 × 交通（越近越高）+ 0.15 × 設施`。權重是初始值，之後依實際使用調整；同分時交通時間短的排前面。
- 勾選 1–6 個地點後按「排行程」，進入功能二。

### 1.3 功能二：排行程

- **輸入**：勾選的 1–6 個地點，每個地點可以設定：
  - 想停留多久：預設值依類別和年齡（見 4.3）。
  - 必去或可有可無：預設必去。
  - 已預約的場次：選填，給親子館這類場次制的地方用。

  另外加上 1.1 的日期、交通方式、寶寶作息。
- **輸出：最佳行程的時間軸**
  - 出門。
  - 每一段交通：交通方式、出發和抵達時間、花多久；大眾運輸列出每一班車（路線、上下車站、班距）、轉乘次數和步行距離。
  - 每個停留點：抵達和離開時間、當天營業時間、最後入場時間、場次。
  - 建議的餵奶、小睡、午餐時段，以及在哪裡做。
  - 「回到停車處」（如果有這一段）。
  - 到家。

  上面另外有摘要：總交通時間（會寫「上限 240，還剩 X 分」）、到家時間、總步行距離。另外附最多 2 個其他可行方案的摘要。
- **每一段的連結**：「在 Google 地圖導航」用 Google Maps URLs，免費、不用金鑰。每一段可以展開 Maps Embed 的路線地圖。
- **警語與提醒**：
  - 走路路線要附 Google 規定的 beta 警語。
  - 公車不保證遇到低地板車或推車區有空位。
  - 出遊日超過 7 天時，Google 拿不到特殊休館資訊。
  - 營業時間不知道時，標出用了哪個假設值。
  - 連續開車超過 2 小時，建議中途停下來休息。AAP 建議白天開車每 2–3 小時停一次，用來換尿布、餵奶；這是照護需求，不是汽座的安全時限。
  - 停留超過 60 分鐘的點，提醒每 60 分鐘讓寶寶離開推車或背巾活動一下（WHO 對 5 歲以下幼兒「一次不要被束縛超過 1 小時」的建議）。

### 1.4 交通方式的規則（後端強制執行）

1. **只用勾選的方式。** 每一段只能用勾選的交通方式。公車和捷運那一段裡，走到車站、轉乘時走路，本來就是搭車的一部分。
   - **例外：1 公里內可以直接走**（2026-12-08 決定）。沒勾「走路」時，如果兩點之間的步行路線（Routes API WALK 的 `distanceMeters`）≤ 1,000 m，這一段可以直接走，時間表標示「步行即可」。
   - Google 的大眾運輸路線整條都是走路時，也套用同一個 1 公里規則。
   - 有勾「走路」時，步行距離不設硬上限，只依 4.3 做軟扣分。
2. **大眾運輸每一步都要檢查。** Google 的 `allowedTravelModes` 只是偏好，回傳的路線還是可能混到別的運具。所以每條候選路線的每一個 TRANSIT step 都要檢查 `transitLine.vehicle.type` 和業者：
   - 有任何一步不在允許清單裡，就淘汰那條路線。
   - 全部候選都被淘汰，那一段就算「只用所選交通方式到不了」。
   - 允許清單見 4.5。
3. **開車加其他方式**（2026-12-08 決定）：
   - 車一開始在家。開車那一段會把車帶到下一個點。
   - 把車留在某個地點、改用其他方式離開後，之後一定要回到那裡取車。行程裡會自動插入「回到停車處」，並另外算取車的 5 分鐘緩衝。
   - 最後一段結束時，車一定要在家。
   - 沒勾開車，就完全不會用到車。
4. **每一段怎麼選。** 在上面的限制下，選讓整天總分最好的組合（見 4.4）。分數主要看交通時間，同分時看步行少、轉乘少。
5. **絕不自動換方式。** 規劃不出來時也不建議「改開車就可以」。

### 1.5 規劃不出來時

- 先列出每個地點自己的原因：當天休館、只用所選方式到不了、單點來回就超過 240 分、場次衝突。
- 再列整體的原因，挑最接近可行的那個排法，寫出差多少，例如「交通合計最少 268 分，超過 4 小時 28 分」「最早 21:10 才到家，比最晚到家時間 20:00 晚」「B 16:00 停止入場，最快 16:25 才到得了」。
- 最多給 3 個建議：
  - 拿掉 1 個或 2 個地點（先拿可有可無的）。
  - 提早出門。
  - 把停留縮短到最短停留時間。
  - 改日期：因為休館排不出來時，列出下一個有開的日子。
- 回應格式是 `{status:"infeasible", reasons:[{code, places, limit, actual, over_by, message}], suggestions:[{action, places, result}]}`。
- 原因代碼：`MODE_UNREACHABLE`、`SINGLE_ROUNDTRIP_OVER_LIMIT`、`TOTAL_TRAVEL_OVER_LIMIT`、`CLOSED_ON_DATE`、`LAST_ENTRY_MISSED`、`SESSION_CONFLICT`、`HOME_TOO_LATE`、`STAY_TOO_SHORT`。另外查 Google 逾時或失敗時回 `ROUTE_LOOKUP_FAILED`，說明是哪一段查不到，不當成「到不了」。
- 中文說明的範例：「規劃不出來（只搭公車）：① C 找不到只搭公車的路線（找到的路線都要轉捷運）；② 其他排法最少也要交通 268 分，超過 4 小時 28 分。建議：拿掉 C 就可以，交通 196 分，18:40 到家。」

### 1.6 存行程（只存在這台瀏覽器）

- `way-for-fun:settings:v1` 存年齡、家、上次的交通方式、作息。
- `way-for-fun:plans:v1` 存每個行程：id、名稱（可以改）、存檔時間、當時的輸入、地點代號（我們自己的地點 id，或 Google 的 `place_id`）、排好的順序、每一段用的交通方式、停留時間。
- **不存的東西**：Google 的地點名稱、營業時間、路線時間（Google 條款）。打開存下來的行程時，用存下來的順序和交通方式重新計算；日期已經過了就請使用者選新日期。
- 從 Google 拿到的座標（輸入地址得到的家）最多只能存 30 天，所以存 `place_id` 加上抓取日期，超過 30 天就用 Place Details Essentials 重新抓。手機定位得到的座標是使用者自己的資料，可以一直存。
- iPhone 的 Safari 7 天沒用這個網站，會清掉 localStorage。所以畫面上建議 iPhone 使用者「加到主畫面」；讀不到資料時，提供順暢的重新輸入流程。
- localStorage 的格式帶版本號，有轉換函式和測試。

### 1.7 非功能需求

- **速度**：推薦一般在 8 秒內，排行程在 15 秒內，都不含 Render 從休眠醒來的時間。
- **費用**：Google 每月預期 $0（都在免費額度內，靠每日配額做硬上限）。Claude 只在離線分類時花一次，約 US$3（先試跑 50 筆校正）。
- **隱私**：後端不存任何使用者輸入；不保存 IP（限流時只當記憶體裡計數的鍵，不寫 log、不寫資料庫，重啟就清空）；log 只記例外的型別，不印座標。家的位置只存在瀏覽器。repo 裡沒有個資。
- **手機優先**：主要在手機上用，按鈕要夠大，文字對比要夠。
- **語言**：介面用繁體中文。
- **時區**：後端一律用 `Asia/Taipei` 產生帶時區的時間；送 Routes API 時轉成 RFC 3339 的 UTC 時間，回傳前端時帶 `+08:00`。不依賴伺服器本身的時區。

### 1.8 這一版不做

天氣；帳號登入、分享、跨裝置同步；火車、高鐵、渡輪、計程車、單車；活動（例如寶寶專場）；代為預約；哺乳室、公廁圖層（v1.1）；OSM；抓官網內容；推播；多日行程；票價；使用者操作時呼叫 LLM；多標記的互動地圖；高海拔警示；腸病毒流行期加權；早產矯正年齡；身高欄位。

---

## 2. 系統架構

### 2.1 Repo 與檔案結構

```
way-for-fun/                         meta repo（github.com/beethoreven/way-for-fun）
  README.md                          專案報告＋架設 SOP
  docs/SPEC_DRAFT.md                 這份規格
  .gitignore                         .DS_Store／design/／scratch/／CLAUDE.md、CLAUDE.local.md、.claude/
  .gitmodules                        用 https 網址
  way-for-fun-web/                   submodule → way-for-fun/way-for-fun-web
  router-backend/                    submodule → beethoreven/router-backend（apps/way_for_fun）
```

### 2.2 前端 `way-for-fun-web`

- **原則**：純靜態，沒有 build step，用原生 ES module。用 GitHub Pages 發布（push 到 main 就發布）。CSP 寫在 `index.html` 的 `<meta>`，檔案路徑一律相對路徑。測試用 `node --test`，沒有 package.json。`.nvmrc` 是 Node 26（目前最新的 LTS）。
- **從 boo-king-king-web 保留的寫法**：
  - `index.html` 裡的 site-config JSON，加上傳統 script `js/site-config.js`（在 module `js/main.js` 前面載入）。
  - `js/route.js`（`?view=`）。
  - `js/api.js`：唯一呼叫 fetch 的地方，有 `ApiError`；dev 參數 `?apiBase=` 只在 localhost 有效（請求會帶家的座標，不能讓連結決定送去哪裡）。
  - `js/ui.js`：一律用 createElement + textContent 組畫面。
  - `.assetsignore`。
- **site-config 欄位**：`__WAY_FOR_FUN_SITE_NAME__`、`__WAY_FOR_FUN_API_HOST__`（只寫主機；本機預設 `http://localhost:5010/way-for-fun`）、`__WAY_FOR_FUN_MAPS_EMBED_KEY__`（瀏覽器金鑰，限定 referrer，只開 Maps Embed）。
- **模組**：
  - `js/store.js`：讀寫 localStorage，含版本轉換。
  - `js/family-key.js`、`js/family-gate.js`：從連結（`#key=`）記住家人通行碼；還沒有、或後端說不對時，在每個畫面最上面請使用者貼連結。
  - `js/age.js`：月與歲的換算和檢查。
  - `js/origin.js`：家、定位、地址三種出發地。
  - `js/views/home.js`、`recommend.js`、`plan.js`、`saved.js`、`sources.js`（資料來源與授權頁）。
  - `js/keepalive.js`：照 keep-alive skill，頁面顯示時每 10 分鐘打一次 `/health`。
- **CSP**：
  ```
  default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:;
  connect-src 'self' https://router-backend-3hl2.onrender.com; frame-src https://www.google.com;
  object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'
  ```
  `tests/site-config.test.mjs` 會比對 CSP 裡的後端主機。Referrer-Policy 維持 `strict-origin-when-cross-origin`，這樣 Embed 的 referrer 限制才會生效。
- **Google 標示**：顯示 Google 內容的卡片放「Google Maps」標示（不在 Google 地圖上顯示時，用文字「Google Maps」即可）。開放資料的卡片標示提供機關。
- **favicon**：照 favicon skill，用標準圖示。

### 2.3 後端：`router-backend/apps/way_for_fun`（網址前綴 `/way-for-fun`，環境變數前綴 `WAY_FOR_FUN__`）

```
apps/way_for_fun/
  app.py            create_app(settings)：照 fireless_war 的寫法。缺設定時照樣載入，每個請求回 503 not_configured。
                    new_app(max_content_length=16KB)、allow_cors(精確來源)、
                    Limiter(key_func=lambda:"global", storage_uri="memory://")；create_app 不連網路、不開執行緒
  config.py         WayForFunConfig（frozen dataclass）＋ from_settings(s)；秘密欄位 field(default="", repr=False)；
                    set_current()/get()；missing()
  routes.py         端點、輸入檢查、錯誤對應（{"error","code"}）
  db.py             shared.database.Database("way-for-fun", schema=_create_tables, schema_lock="way-for-fun:schema", max_connections=5)
  snapshot.py       shared.snapshot_cache.SnapshotCache 載入地點資料；記憶體內用格狀索引做半徑查詢；
                    每天第一個請求在背景重新載入（舊資料照常服務），匯入新資料後不用重啟
  google/places.py  Nearby Search、Text Search、Place Details、Autocomplete（requests，10 秒逾時，field mask，zh-TW／TW）
  google/routes_api.py  computeRouteMatrix、computeRoutes、大眾運輸車種檢查
  age.py            月齡換算、7 個年齡段
  age_rules.py      規則表（RULE_VERSION、類別 × 年齡段分數、條件標籤、設施權重），寫成資料、有測試
  categories.py     Google types／觀光署類別／名稱關鍵字 → 我們的類別
  suitability.py    算分數、標籤、理由
  recommend.py      推薦流程
  planner/          model.py、routine.py（作息）、hours.py（營業時間、假日、場次）、
                    search.py（排列 × 車子位置 DP）、verify.py（逐段驗證）、diagnose.py（不可行原因與建議）
  importers/        只給本機的 CLI 用，routes 從不 import：
                    cli.py、tourism.py、culture.py、parent_child.py、holidays.py、classify.py（LLM）、
                    seeds/parent_child_centers.csv
```

- **router-backend 的共用檔案要改的地方**（照它 README 加新 App 的方式）：
  - `router/root.py` 的 MOUNTS 加 `Mount("way-for-fun", "apps.way_for_fun.app:create_app")`。
  - `router/settings.py` 的 `PER_APP_KEYS` 加 `GOOGLE_MAPS_API_KEY`。
  - README 的 App 表格和環境變數表各加一列。
  - `shared/` 不改。
- **對外呼叫的時間限制**：router-backend 是多個 App 共用 16 條執行緒的同一個程序，一個請求不能無限期佔住執行緒。
  - 每次呼叫 Google 都設 10 秒逾時。
  - 一個請求裡的 Google 呼叫最多同時 4 個（請求內的小型執行緒池，請求結束前一定收掉），整個請求的期限 20 秒；超過期限就停止查詢，回 `ROUTE_LOOKUP_FAILED` 或 `google_unavailable`。
  - Routes API 的 TRANSIT 矩陣一次最多 100 個元素；起訖點用經緯度指定（用 placeId 時起點加終點最多 50 個）。
- **測試**放在 `tests/way_for_fun/`：照現有 App 的寫法，會碰真的 Google 或 Claude 的測試掛上自訂 marker，預設不跑。
- **套件**：
  - 執行期不加新套件，呼叫 Google 用既有的 `requests`。
  - `anthropic` 只加在 `requirements-dev.in`，所以只有本機會裝、不會部署到 Render。
  - 改完照 router-backend 的 README 用 `uv pip compile` 重產兩份鎖定檔。

### 2.4 資料庫（Neon 專案 `way-for-fun`，新加坡，Postgres 18）

只存政府開放資料整理出來的地點，不存任何使用者資料。

```sql
places(id bigserial PK, source text, source_id text, name text, address text, county text, district text,
       lat double precision NULL, lng double precision NULL,           -- 開放資料的座標，可以永久存
       category text, setting text, facts jsonb DEFAULT '{}',          -- 營業時間、休館規則、場次、服務年齡、設施…，每項都記出處
       description text, website text, phone text, license text,       -- description 只給離線分類用，不放進快取
       content_sha256 text, active boolean DEFAULT true,
       source_updated_at timestamptz, imported_at timestamptz, UNIQUE(source, source_id))
place_classifications(place_id FK, prompt_version text, model text, content_sha256 text,
       output jsonb, verified jsonb, created_at timestamptz, PRIMARY KEY(place_id, prompt_version))
holidays(date date PK, is_holiday boolean, note text)            -- 行政院人事行政總處辦公日曆表
import_runs(id, source, started_at, finished_at, rows_in, rows_upserted, rows_deactivated, status, error_type)
```

- 建表語句可以重複執行。
- 記憶體快取只載入需要的欄位（id、名稱、座標、類別、室內外、精簡過的 facts、來源），而且排除 `family_place=false` 的地點，預估不到 15 MB。
- 使用者操作時，只有「快取第一次載入」和「每天背景重新載入」會連資料庫，所以 Neon 大部分時間可以休眠。

### 2.5 API（前綴 `/way-for-fun`）

除了 `GET /ready` 和 `GET /api/meta`，都要帶 `Authorization: Bearer <家人通行碼>`；沒帶或不對回 401 `family_only`，不扣任何次數。

| 方法與路徑 | 用途 | 呼叫的 Google | 每日上限（全站共用） |
|---|---|---|---|
| `GET /ready` | 列出缺哪些設定 | 無 | — |
| `GET /api/meta` | 類別、年齡段、規則版本、資料來源與匯入日期 | 無 | — |
| `POST /api/geo/autocomplete` | `{input, session_token}` → 地址建議 | Autocomplete (New)，只搜台灣 | 300 |
| `POST /api/geo/resolve` | `{place_id, session_token?}` → `{lat, lng, label}` | Place Details Essentials（location、shortFormattedAddress） | 100 |
| `POST /api/recommend` | 見 1.2 | Nearby Search、Text Search、Route Matrix、Compute Routes | 40 |
| `POST /api/plan` | 見 1.3；`pin` 欄位用來重算存下來的行程 | Place Details Enterprise、Route Matrix、Compute Routes | 40 |

- **每分鐘上限**（自己寫的 `ip_limit.py`，不用 Flask-Limiter）：全站共用的上限是推薦和排行程各 6 次、地址建議 60 次、地址轉座標 20 次；每個 IP 的上限一定比全站低（推薦、排行程各 4 次）。今天份額已經用完的 IP 不占全站的名額。
- OPTIONS 請求直接回 204，不計入任何上限。
- **輸入檢查**：座標必須在台灣範圍內、最多 6 個地點、年齡 0–83 個月、日期在今天到今天加 99 天之間、字串有長度上限、請求內容不超過 16 KB。
- **錯誤代碼**：`bad_request`、`family_only`（沒帶或帶錯通行碼）、`not_configured`、`quota_exceeded`（今天的次數用完）、`rate_limited`、`google_unavailable`、`data_unavailable`（快取還沒載入好）、`busy`（同時在排的行程或在等 Google 的請求太多）、`monthly_limit`（這個月的免費額度用完了）。「規劃不出來」不是錯誤，回 200 加 `status:"infeasible"`。

### 2.6 外部服務、用量與費用

單價是每 1,000 次的美元價格，免費額度是每月、整個帳單帳戶合計。

| 服務與 SKU | 用在哪裡 | 每月免費 | 超過後的單價 | 家用估計 |
|---|---|---|---|---|
| Places Nearby Search（Pro） | 推薦：每次 1 次，半徑 ≤ 50 km、最多 20 筆，依年齡段挑 includedTypes | 5,000 | $32 | 約 40 |
| Places Text Search（Pro） | 推薦：「親子館」關鍵字，每次 1 次 | 5,000 | $32 | 約 40 |
| Text Search（IDs Only） | 排行程：幫開放資料的地點找 Google `place_id` | 不限 | 免費 | 約 60 |
| Place Details（Enterprise） | 排行程：營業時間（每個地點 1 次） | 1,000 | $20 | 約 120 |
| Place Details（Essentials） | 地址轉座標、30 天刷新座標 | 10,000 | $5 | 約 30 |
| Autocomplete (New) | 輸入地址 | 10,000 | $2.83 | 約 300 |
| Route Matrix（Essentials，開車用 TRAFFIC_UNAWARE） | 推薦：每次 ≤ 120 個元素；排行程：每次 ≤ 49 × 方式數 | 10,000 元素 | $5 | 約 5,000 |
| Compute Routes（Essentials） | 推薦：前 10 名大眾運輸驗證；排行程：逐段驗證 | 10,000 | $5 | 約 800 |
| Compute Routes（Pro） | 排行程：開車那幾段用 TRAFFIC_AWARE 依出發時間算路況 | 5,000 | $10 | 約 150 |
| Maps Embed API | 地圖 | 不限 | 免費 | — |
| Google Maps URLs | 導航連結 | 不用金鑰 | 免費 | — |
| Claude Haiku 5.5（Batch API 五折） | 離線分類約 6,000 筆開放資料 | 無 | $0.10 輸入／$0.50 輸出（每百萬 token） | 一次約 US$3，之後只重跑有變的 |
| 政府開放資料 | 地點、假日 | — | 免費（要標示出處） | — |

- 帳單帳戶下還有其他專案在用 Google Maps 時，免費額度會共用。
- **目標是每個月 $0**（使用者的決定）。實際用量是一個月出門 1–2 天、每天最多 20 次，全部在免費額度內。
- Google 的配額只有每天和每分鐘，沒有每個月；預算只會寄警示，支出上限也不支援 Google Maps。所以分三層：
  1. **後端的每月上限**（`google_budget.py`）：每個計費項目一個月最多用到免費額度的 90%，依 Google 的帳單月份（太平洋時間）計算，數字存在資料庫的 `google_usage`。經過本站的請求一個月不會超過免費額度；用完回 `monthly_limit`，下個月 1 日恢復。讀不到這個月用了多少時不呼叫 Google。
  2. **Google Cloud 的每日配額**：設成剛好夠一天 20 次，擋金鑰外流。
  3. **後端金鑰限定 Render 的對外 IP**：金鑰外流也不能拿到別的地方用。
- 預算設 US$1 警示，提早發現上面三層都沒擋住的情況。

### 2.7 Google 條款帶來的限制（決定了架構）

- **可以存的**：只有 `place_id` 可以永久存。Google 給的經緯度最多存 30 天。地點名稱、地址、營業時間、評論、路線時間都不能存，每次要用都重新查；也不跨請求重用路線結果。
- **不能做的**：把 Google 的內容送進 LLM 再把結果存起來。所以 LLM 只處理政府開放資料。Google 地點的年齡分數，是在請求當下用 types 套規則表算出來的，不存。
- **顯示**：不能把 Google 的資料畫在非 Google 的地圖上。只用 Google 自己的 Embed 地圖，或用清單顯示。不在 Google 地圖上顯示時，要放「Google Maps」標示，並跟其他來源的內容分開。
- **走路路線**：一律附 Google 要求的 beta 警語。
- 去重時只在請求當下比對，不把 Google 的名稱寫進資料庫。

---

## 3. 年齡適合度

### 3.1 年齡段（內部一律用整數月）

| 段 | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 月齡 | 0–3 | 4–5 | 6–11 | 12–23 | 24–35 | 36–59 | 60–83 |
| 依據 | WHO 睡眠時數；背巾窒息風險在 4 個月以下特別高 | 6 個月以下要避開日照（AAP、FDA） | 會坐、會爬的窗口；6 個月起可擦防曬 | AAP：滿 1 歲才建議上游泳課 | 台灣遊戲場設施的設計對象是 2–12 歲 | WHO 3–4 歲組；防蚊液的 3 歲門檻 | CDC 動物接觸、疾管署腸病毒都以「5 歲以下」為界 |

### 3.2 規則表（類別 × 年齡段 → 0–3 分）

分數是依下面這些來源做的**設計判斷**：AAP、CDC、WHO、FDA、CPSC、疾管署、國健署、台灣法規。介面要標示「不是醫療建議」。

| 類別 | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 親子館 | 1 | 2 | **3** | 3 | 3 | 3 | 2 |
| 圖書館（兒童區） | 2 | 2 | **3** | 3 | 3 | 3 | 3 |
| 公園 | 2 | 2 | **3** | 3 | 3 | 3 | 3 |
| 植物園、花園 | 2 | 2 | **3** | 3 | 3 | 3 | 3 |
| 水族館 | 1 | 2 | 2 | 3 | 3 | 3 | 3 |
| 室內遊戲場 | 0 | 1 | 2 | 3 | 3 | 3 | 3 |
| 購物中心親子區 | 1 | 2 | 2 | 3 | 3 | 3 | 2 |
| 動物園 | 1 | 1 | 2 | 3 | 3 | 3 | 3 |
| 農場（沒有動物接觸） | 1 | 1 | 2 | 3 | 3 | 3 | 3 |
| 平緩步道（可推車） | 1 | 2 | 2 | 2 | 3 | 3 | 3 |
| 室內溫水泳池 | 0 | 1 | 2 | 2 | 3 | 3 | 3 |
| 兒童博物館、探索館 | 1 | 1 | 1 | 2 | 3 | 3 | 3 |
| 一般博物館 | 1 | 1 | 1 | 1 | 2 | 2 | 3 |
| 遊戲場 | 1 | 1 | 1 | 2 | 3 | 3 | 3 |
| 可觸摸動物區、牧場 | 0 | 0 | 1 | 2 | 2 | 2 | 3 |
| 戶外水上樂園 | 0 | 0 | 1 | 2 | 2 | 3 | 3 |
| 海灘 | 0 | 0 | 1 | 2 | 2 | 3 | 3 |
| 遊樂園 | 0 | 0 | 1 | 1 | 2 | 3 | 3 |
| 一般展演、演唱會 | 0 | 0 | 1 | 1 | 1 | 2 | 2 |
| 夜市 | 0 | 0 | 1 | 1 | 1 | 2 | 2 |
| 一般登山步道 | 0 | 1 | 1 | 1 | 1 | 2 | 2 |
| 日間市集 | 1 | 1 | 1 | 2 | 2 | 2 | 2 |
| 觀光工廠、古蹟宗教、其他 | 實作時補上，標成 judgment | | | | | | |

### 3.3 條件標籤與計分

- **block**：只用在有權威依據，或場館明文限制的情況。
  - 6 個月以下的海灘、戶外水上樂園（SUN_U6M）。
  - 場館明文寫的最低年齡大於孩子。
  - 有 block 時分數直接是 0，放進「不建議」。
- **warn／info**：例如
  - 所有年齡的戶外行程避開 10–14 時（HEAT_MIDDAY，FDA、國健署）；6 個月以下另外提 AAP 的 10–16 時。
  - 推車、背巾連續不超過 60 分鐘（RESTRAINT_60，WHO）。
  - 室內人多（CROWD_U5，疾管署）。
  - 動物接觸要洗手（ANIMAL_CONTACT_U5，CDC）。
  - 吵雜場所戴耳罩（NOISE_EARMUFF，AAP）。
  - 6 個月起擦防曬（SUNSCREEN_6M）。
  - 防蚊提醒（REPELLENT）。

  標籤裡的 `planner_effect` 會直接變成行程規劃的軟限制或時間表上的提醒。
- **計分公式**：`分數 = clamp(基礎分 + 場館調整 + 設施加分, 0, 3.5)`。
  - 場館調整的範圍是 ±1，而且一定要有已驗證的證據，例如官網文字明寫有幼兒區。
  - 設施加分 = Σ（年齡權重 × 設施值）× 0.5。設施值：有 = 1、推定有 = 0.5、不知道 = 0。
- **設施怎麼推定**：
  - 依法應設哺集乳室：政府機關 ≥ 500 m²、百貨 ≥ 5,000 m² 等（《公共場所母乳哺育條例》§5）。
  - 依法應設親子廁所：觀光遊樂業園區、百貨 ≥ 10,000 m² 等（《兒少權法》§33-2）。
  - 這些只能推定為「可能有」，因為拿不到樓地板面積。
- **Google 地點**：請求當下用 `primaryType`／`types` 和名稱關鍵字（親子館、托育資源中心、兒童館、夜市、牧場）判斷類別。對應不到時歸成「其他」，給中性分數並標示「類別不明」。

---

## 4. 行程規劃演算法

### 4.1 流程

1. **整理每個地點的資料。**
   - Google 地點：用 Place Details（Enterprise）拿名稱、座標、`currentOpeningHours`（7 天內，含特殊營業日）、`regularOpeningHours`。
   - 開放資料的地點：先用 Text Search（IDs Only，免費）找 `place_id`，再查 Place Details。比對名稱相似度和距離；比不上時就用我們自己的資料。
   - 營業時間都不知道時，用類別的預設值（公園全天、館舍 09:00–17:00），並標示是假設。
   - 再套上休館規則：親子館週一和政府放假日休館，假日看辦公日曆表。
2. **逐點檢查**：當天有沒有開，從家出發來回是否 ≤ 240 分。
3. **建交通時間表**：點是家加上 1–6 個地點。每種方式各算一次 Route Matrix：
   - 開車：TRAFFIC_UNAWARE。
   - 大眾運輸：出發時間設成最早出門時間；允許車種是所選方式的聯集。
   - 走路：有勾走路時，所有組合都算；沒勾時，只算直線距離 1 公里內的組合，給「步行即可」的規則用。
4. **搜尋**：窮舉所有地點排列（最多 6! = 720 種）乘上出門時間（先 30 分鐘一格，再在最好的附近細到 15 分鐘）。每一種排列用「車子在哪裡」做 DP 選每一段的交通方式：
   - 開車：只有車在目前這個點時才能開。
   - 公車／捷運、走路：車子不動。
   - 取車：先用非開車的方式回到停車處，再開車到下一個點。
   - 最後一段：車在這裡就開回家；車在家就用其他方式回家；車在別處就先去取車再開回家。

   接著模擬時間軸：交通 → 抵達緩衝 → 等開門或等場次 → 停留 → 離開緩衝。同時排入小睡、餵奶、午餐，檢查硬限制、算分數，留下前 5 名。
5. **逐段驗證**：用每一段實際的出發時間呼叫 Compute Routes（最多同時 4 個、整個請求 20 秒內，見 2.3）。
   - 開車：TRAFFIC_AWARE，會變成 Pro SKU；最後回家那一段多留 10% 緩衝。
   - 大眾運輸：帶 `departureTime`、`computeAlternativeRoutes:true`、`routingPreference:LESS_WALKING`，逐步檢查車種（4.5）。
   - 走路：附 beta 警語。

   某一段驗證不過時，把那個組合標成不可用，重新搜尋，最多 3 輪、約 30 次呼叫。三輪後還是不可行，就進入診斷（1.5）。
6. **輸出**最佳方案和最多 2 個備選方案。重算存下來的行程（`pin`）時，跳過搜尋，直接驗證。

- **交通時間怎麼算**：每一段從預定出發算到抵達。大眾運輸用每一步的上下車時間自己算，所以包含第一班的候車。
- **效能**：上限 6 個地點。先用「各段最短時間加總 > 240」剪枝。計算本身目標 3 秒內，用最壞的情況寫效能測試；做不到就把上限降到 5 個地點。

### 4.2 硬限制（違反就不可行）

| 代號 | 限制 |
|---|---|
| H1 | 只用勾選的交通方式（1.4） |
| H2 | 整天交通合計 ≤ 240 分。每一段從預定出發算到抵達，所以大眾運輸的走路和等車都算在內；「回到停車處」那一段也要算。緩衝不算 |
| H3 | 地點當天有營業 |
| H4 | 抵達不早於開門（可以等），不晚於最後入場；離開不晚於關門；停留不少於最短停留（想停留時間的 50%） |
| H5 | 場次制的地點：整段停留要落在同一個場次裡；已預約的話就用那個場次 |
| H6 | 出門不早於最早出門時間；到家不晚於最晚到家時間 |

### 4.3 軟限制、預設值與作息

- **緩衝**（不算進 240 分）：
  - 抵達緩衝：開車 15 分（停車、汽座換推車）、捷運 10 分、公車 5 分、走路 5 分。
  - 每個點的離開緩衝 10 分。
  - 捷運每次進站、出站、轉乘多 3 分，因為推嬰兒車要搭電梯（北捷、中捷、高捷都規定或呼籲推車搭電梯）。
- **想停留多久的預設值**：

  | 類別 | 預設停留 |
  |---|---|
  | 親子館 | 90 分（不超過場次長度） |
  | 動物園 | 150 分 |
  | 博物館 | 90 分 |
  | 公園 | 60 分 |
  | 遊樂園 | 150 分 |
  | 室內遊戲場 | 90 分 |
  | 購物中心 | 90 分 |
  | 農場 | 120 分 |

  年齡係數：未滿 12 個月 × 0.8、1–3 歲 × 1.0、3–6 歲 × 1.15。

  最後入場時間的預設：動物園、博物館、遊樂園是關門前 60 分。有官方值就用官方值，例如北市動物園 16:00 停止入園。
- **作息預設**（來自醫院和育兒網站，不是實證研究，所以都可以改）：

  | 月齡 | 小睡 | 清醒時間 | 餵食 |
  |---|---|---|---|
  | 0–3 | 4–5 次 | 0.5–2 小時 | 2–3 小時一次 |
  | 4–8 | 3 次（60–90、60–90、30–45 分） | 2–3 小時 | 3.5 小時一次（最長 4.5 小時）；6–8 個月副食品一天 2–3 次 |
  | 9–12 | 2 次 | 3–4 小時 | 副食品一天 3 次 |
  | 12–18 | 從 2 次變成 1 次 | 3–5 小時 | 3 餐加 2 次點心 |
  | 18–36 | 1 次 | 5–6 小時 | 3 餐加 1–2 次點心 |
  | 3–5 歲 | 0–1 次（可以勾） | — | 3 餐 |

- **評分**（換算成等效分鐘，越低越好）：
  - 交通時間每分 1.0；等待每分 0.5；平日尖峰時段搭公車或捷運，每分再加 0.5。
  - 開車塞車延誤超過 20 分的部分，每分 0.3。
  - 小睡地點的適合度：家 1.0、行駛中的汽座 0.9（4 個月以上；未滿 4 個月 0.3）、推車散步 0.8、大眾運輸上 0.6、熱鬧場所 0.2。
  - 小睡被打斷一次扣 15。
  - 清醒時間超過上限、餵奶間隔超過目標，每分各扣 2.0。在有哺乳室的地點餵奶，每次加 10。
  - 午餐時段（11:30–13:30）找不到 45 分鐘的空檔，扣 60。
  - 停留比想要的短，每分扣 1.0。
  - 到家晚於就寢前 90 分，每分扣 1.5。
  - 單段步行超過 800 m，每公尺扣 0.02。每轉乘一次扣 10。
  - 連續開車超過 90 分，每分扣 1.0；超過 2 小時建議中途休息（見 1.3）。
  - 戶外地點落在 10–14 時，依 HEAT_MIDDAY 扣分。
- **兩條規則**：
  - 只在行駛中允許在汽座小睡。絕不排「停好車讓寶寶在車上繼續睡」（AAP：到了目的地要移到平坦的地方）。
  - 餵奶只排在停留點，不排在行駛中。

### 4.4 「最好的交通方式」的定義

在 H1–H6 都成立的組合裡，選 4.3 總分最低的。同分時依序比：較早到家、交通較少、步行較少。

### 4.5 大眾運輸車種允許清單（用真實路線校準後寫成測試）

| 選項 | 允許的 `vehicle.type` |
|---|---|
| 捷運 | SUBWAY、METRO_RAIL、MONORAIL、TRAM、LIGHT_RAIL（輕軌）。GONDOLA_LIFT、CABLE_CAR 只有在業者是臺北捷運時才接受（貓空纜車）。HEAVY_RAIL、COMMUTER_TRAIN、RAIL 只有在業者是捷運公司時才接受（機場捷運可能被歸在這裡） |
| 公車 | BUS、TROLLEYBUS。INTERCITY_BUS 淘汰；BUS 的路線編號開頭是四位數字（8 開頭除外）時當成公路／國道客運淘汰 |
| 一律淘汰 | 台鐵、高鐵（HIGH_SPEED_TRAIN、LONG_DISTANCE_TRAIN，以及業者不是捷運公司的 HEAVY_RAIL、COMMUTER_TRAIN、RAIL）、INTERCITY_BUS、FERRY、FUNICULAR、SHARE_TAXI、OTHER、TRANSIT_VEHICLE_TYPE_UNSPECIFIED |

- **請求時的偏好**：只勾捷運時，`allowedTravelModes` 先用 `[SUBWAY, LIGHT_RAIL]`。如果機場捷運被歸成火車類，找不到路線時再用 `[RAIL]` 查一次，回來的結果照樣用上表檢查（台鐵會被淘汰）。
- **「只算市區公車」做不到百分之百**：Google 可能把部分公路客運、國道客運標成 BUS。校準時記下它們的路線名稱和業者：
  - 分得出來，就加一條「依業者或路線」的排除規則，寫成測試。
  - 分不出來，就在時間表上標「可能包含客運路線」，v1.1 再用 TDX 的市區公車和公路客運路線清單精確判斷。

**實測結果（2026-12-11，寫成 `tests/way_for_fun/test_modes.py`）：**

- 台北、新北（環狀線）、桃園機場、台中、高雄的捷運都是 SUBWAY，機場捷運也是，不是火車類；淡海輕軌、高雄輕軌是 TRAM。
- 台鐵是 LONG_DISTANCE_TRAIN，高鐵是 HIGH_SPEED_TRAIN，都淘汰。
- 公路客運、國道客運也標成 BUS，沒有 INTERCITY_BUS，例如 1819 臺北-桃園機場、2011 台北-新竹、7500F 台北-台南、6670H 臺中-埔里、9117A 高雄-枋寮。這些路線編號都是四位數，所以用「路線編號開頭是四位數字」排除。
- 例外：高雄的市區公車有 8xxx（例如 8010 旗山北站-鳳山），8 開頭的照市區公車算；同樣 8 開頭的南部公路客運因此分不出來，列為已知限制。
- 貓空纜車、安坑輕軌在 Google 查不到搭乘路線。規則先留著。

實測用的起訖點（都是公開地標）：

- 台北車站→動物園（文湖線）
- 板橋→新北產業園區（環狀線）
- 台北車站→機場第一航廈（機場捷運）
- 紅樹林→漁人碼頭（淡海輕軌）
- 雙城→十四張（安坑輕軌）
- 高雄車站→美麗島（高捷）
- 籬仔內→哈瑪星（高雄輕軌）
- 高鐵台中站→北屯總站（中捷）
- 各城市的市區公車
- 台北→新竹（國道客運）

實測結果寫成對照表和測試。台南、花東、偏鄉的公車如果查不到，v1.1 再接 TDX 的 MaaS 旅運規劃 API 當備援；換的是資料來源，交通方式不變。

---

## 5. 資料來源與匯入

### 5.1 第一版接的來源

| 來源 | 內容 | 更新頻率 | 怎麼用 |
|---|---|---|---|
| Google Places（請求當下） | 室內遊戲場、親子館、各種地點 | — | 推薦時找附近的候選；排行程時查營業時間。只存 `place_id` |
| 觀光署「景點－觀光資訊資料庫」（data.gov.tw 7777） | 約 6,000 筆，全部有座標 | 每日 | 全國骨幹，涵蓋開車 2 小時內的遠處。濾掉停業、暫停營業的。設施和營業時間的欄位幾乎是空的，交給 LLM 分類 |
| 文化部博物館（6242）、地方文化館（6244） | 約 150 筆、200 筆，有座標 | 每年、每月 | 補文教類。下載點是 cloud.culture.tw；下載失敗時保留舊資料並告警。欄位以實際下載的檔案為準（沒有開放時間欄位） |
| 親子館（data.gov.tw 160907，加上桃園 168375、臺中 83671、新北 123449、臺北 121336） | 名稱、地址、服務時間、服務對象、預約方式 | 不定期到每年 | 整理成 repo 裡人工校對過的 seed CSV。這份是「補充資料表」：用正規化名稱加縣市、區，比對請求當下 Google 找到的親子館，補上場次、休館日、服務年齡 |
| 辦公日曆表（人事行政總處，data.gov.tw 14718） | 每天上班或放假 | 每年 | 判斷「政府公告放假日休館」、連假 |

- **v1.1 再接**：環境部全國公廁（尿布檯圖層）、國健署哺集乳室、臺北市公園與共融式遊戲場、TDX MaaS 公車備援、文化部親子活動。
- **不接**：OSM（遊戲場收錄不到四分之一，而且有 ODbL 的分享條款）、TDX 觀光 API（跟觀光署同一個來源）、IP 定位。

### 5.2 匯入方式（本機 CLI，不開放成 API）

```bash
.venv/bin/python -m apps.way_for_fun.importers.cli tourism        # 觀光署：先比對 Last-Modified，有變才下載
.venv/bin/python -m apps.way_for_fun.importers.cli culture        # 文化部
.venv/bin/python -m apps.way_for_fun.importers.cli parent-child   # 親子館 seed
.venv/bin/python -m apps.way_for_fun.importers.cli holidays       # 辦公日曆
.venv/bin/python -m apps.way_for_fun.importers.cli classify --pilot 50   # LLM 分類（先試跑）
```

- 設定用 `router.settings` 的載入器讀 `router-backend/.env`。要更新正式資料時，把 `WAY_FOR_FUN__DATABASE_URL` 指向 Neon。
- 以 `(source, source_id)` upsert。這次快照裡沒有的地點標成 inactive，不硬刪。每次執行都寫一筆 `import_runs`。
- 為什麼用本機 CLI，不用 cron 打 API：不用多一把 JOB_TOKEN；不受請求逾時與共用執行緒限制；Render 不用處理大檔；LLM 套件和金鑰都不用上 Render。代價是每月要手動跑一次，後端每天第一個請求會在背景重新載入，不用重啟。
- 網站要有「資料來源與授權」頁：政府資料照開放授權條款的格式標示（提供機關、年份、資料集名稱、條款連結）。年齡規則列出參考的機構。

---

## 6. LLM（Claude Haiku 5.5）怎麼用

- **範圍**：只在離線時，分類觀光署和文化部的紀錄。輸入只有紀錄本身的文字（名稱、類別、介紹、營業時間文字、票價文字）。不送 Google 的內容，第一版也不抓官網。
- **輸出**：用 structured outputs（`output_config.format` 的 json_schema），每個物件都設 `additionalProperties:false`。欄位：
  - `category`（我們的類別 enum）、`family_place`、`setting`。
  - `facts`：動物接觸、能不能推車、哺乳室、尿布台、室內或遮蔭、有沒有幼兒區。
  - `age_rules[]`：只抄原文的數字和單位，換算由程式做。
  - `hours`：把營業時間的文字轉成每週時段和休館日。
  - `confidence`。

  每個不是 unknown 的值都要附 `evidence:{quote}`。程式把原文和引文都做正規化（全半形、空白），檢查引文是不是原文的子字串；不是就降成 unknown 並記下來。
- **呼叫設定**：
  - `model='claude-haiku-5-5'`、`output_config.effort:'low'`、`max_tokens` 要留空間給 thinking。
  - 不傳 temperature、top_p、top_k，不用 prefill，否則會回 400。
  - 讀回應時依 content block 的 type 取，不能直接拿第一個 block。
  - 先檢查 `stop_reason`：refusal 或 max_tokens 時整筆當作 unknown。
  - 用 Message Batches API（五折）。
  - client 明確傳入 `api_key`、`timeout`、`max_retries`，不讓 SDK 自己去讀環境變數或本機登入檔（避免用錯帳號計費）。`anthropic` 套件延遲到用到時才 import。
- **快取**：以 `content_sha256` 加 `prompt_version` 判斷，原文有變才重跑。
- **成本**：先試跑 50 筆，看實際 token 數、成本和品質，確認後才跑全部（約 6,000 筆，估計 US$3 左右）。
- **金鑰**：只放在本機的 `router-backend/.env`（`WAY_FOR_FUN__ANTHROPIC_API_KEY`），或者用 `ant auth login`。不放到 Render。
- **測試**：用假的 HTTP server 測請求格式和錯誤處理；另外測引文驗證、refusal、max_tokens。

---

## 7. 防濫用、安全與隱私（沒有帳號的前提下）

| 風險 | 對策 |
|---|---|
| 外人用掉共用的額度（Google 每月免費額度、資料庫時數、整個服務共用的 CPU） | 除了 `/ready` 和 `/api/meta`，每支 API 都要帶家人通行碼（後端的 `WAY_FOR_FUN__FAMILY_KEY`，至少 32 個字元的亂數）。沒帶的在扣次數、呼叫 Google、連資料庫之前就擋下；新增的端點預設也要帶。後端沒設通行碼時整個 App 回 503，不會變成人人可用。通行碼外流時換掉它，舊的立刻失效 |
| 有人知道網址就一直打 API | CORS 只收精確的來源；每個 IP 有每分鐘上限，一直超過的封鎖 10 分鐘；每個昂貴的端點都有全站共用的每日上限和每分鐘上限（每分鐘上限只算輸入正確的請求）；Google 的每日配額是硬上限；預算 US$1 警示 |
| 伺服器端的 Google 金鑰外洩 | 金鑰只放在 Render 的環境變數，只開 Places API (New) 和 Routes API；最壞的情況是被用到每日配額上限，金額有上限 |
| 前端的 Embed 金鑰被看到 | 本來就會被看到。限定 referrer（正式網址和 localhost:5173），而且只開 Maps Embed，Embed 本身免費 |
| LLM 被濫用或被注入 | 使用者操作時不呼叫 LLM。離線分類的輸入是政府資料，輸出受 schema 和 enum 限制，只影響那一筆地點的分類 |
| 每日或每月上限用完 | 外人用不到（見第一列）。家人自己用完每日上限，隔天恢復；用完每月上限，下個月 1 日恢復，不會多花錢 |
| 個資 | 後端不存使用者輸入；IP 只在記憶體裡當限流的鍵，不保存、不寫 log；log 不印座標，只記例外的型別；家只存在瀏覽器 |
| 共用 router 的爆炸半徑 | 執行期不加新套件；所有對外連線都設逾時、請求有總期限（共用 16 條執行緒）；`create_app` 不連網路 |

---

## 8. 需要的外部帳號與設定

架設步驟（含網址）寫在 meta repo 的 README。

| 服務 | 用途 | 設定重點 |
|---|---|---|
| GitHub | 三個 repo | way-for-fun、way-for-fun-web 公開；router-backend 已存在 |
| Google Cloud | Places API (New)、Routes API、Maps Embed API | 專案 `way-for-fun`；伺服器金鑰只開 Places、Routes；瀏覽器金鑰限定網址、只開 Maps Embed；每日配額；預算 US$1 警示 |
| Neon | 資料庫 | 專案 `way-for-fun`，AWS Singapore，Postgres 18，用 -pooler 連線字串 |
| Anthropic | 離線分類 | `ant auth login`，或獨立 workspace 加花費上限再建金鑰；金鑰只放本機 |
| Render | router-backend | 先部署程式，再加 `WAY_FOR_FUN__` 開頭的環境變數，包含家人通行碼 `WAY_FOR_FUN__FAMILY_KEY` |
| GitHub Pages | 前端 | organization `way-for-fun` 的 repo `way-for-fun-web` |
| cron-job.org | 保活 | 每 10 分鐘打一次 router-backend 的 `/health` |

---

## 9. 驗證方式

- **後端單元測試**（pytest）：
  - 月齡換算的邊界：0、5、6、11.9 歲、83、84。
  - 規則表的完整性：每個類別 × 年齡段都有分數，每個 block 標籤都有來源。
  - 類別對應。
  - 大眾運輸車種檢查：用 fixture 回應，各種混搭情況。
  - 排行程：只開車、只搭大眾運輸；開車＋走路，要回去取車；車留在外面時，最後一定會開回家；隨機產生的小案例裡，絕不出現沒勾的交通方式；每一種不可行的原因代碼都有測試，含建議拿掉的地點；效能測試。
  - 每日與每分鐘上限，含 OPTIONS 不計入。
  - 家人通行碼：沒帶、帶錯的在扣次數之前就擋下；沒列為開放的端點都要帶；沒設或太短時整個 App 回 503。
  - not_configured。
  - 資料庫 schema。
  - 匯入器（用 fixture）。
  - LLM wire 測試與引文驗證。
- **前端測試**（`node --test`）：家人通行碼的讀取與保存、年齡換算、store 的版本轉換、site-config 與 CSP 的主機比對、dev 參數。
- **本機端到端**：router 開在 5010、web 開在 5173：從公開地標推薦；選 3 個地點，每種交通方式組合都排一次；刻意做一個排不出來的情況，確認原因和建議；存行程後關掉再開，重新計算；手機尺寸。
- **上線後**：`/health`、`/ready`、`/way-for-fun/ready`；正式網址的推薦和排行程；手機實測（定位、加到主畫面、關掉再開，資料還在）；檢查 Google Cloud 的用量與帳單。

---

## 10. 待確認與風險

| 項目 | 怎麼處理 |
|---|---|
| Google 在台灣的大眾運輸涵蓋範圍（尤其六都以外的公車） | 實測；不夠的話 v1.1 接 TDX MaaS |
| 台灣各捷運、輕軌在 Google 的車種 | 實測校準，寫成測試 |
| 「只算市區公車」：Google 可能把客運標成 BUS | 實測。分得出來就加排除規則，分不出來就標示，v1.1 用 TDX 路線清單 |
| 推薦時大眾運輸只是估計（Matrix 看不到車種） | 卡片標「估計」；前 10 名另外驗證；排行程時一定嚴格檢查 |
| Google 條款採保守解讀 | 已經反映在架構上；條款主文有幾段讀不到全文，有疑問時以較嚴格的解讀為準 |
| 文化部下載點可能失效 | 匯入失敗時保留舊資料，並告警 |
| 親子館資料的新舊與場次 | 每季核對社家署名冊；場次只做有資料的縣市 |
| Render 冷啟動、記憶體 | 保活；快取只放需要的欄位 |
| Safari 會清掉 localStorage | 提示加到主畫面；提供重新輸入的流程 |
| Claude 成本估計 | 試跑 50 筆後再決定 |
| 規則分數是設計判斷 | 介面標示「不是醫療建議」，並列出參考機構 |
