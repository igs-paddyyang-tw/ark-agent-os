# Changelog — ark-agent-os

## 2.2.31 (2027-01-01) —— 問要不要產計畫之前，先比對現有計畫

**升級注意**

1. 升級前已送出的拍板卡不改寫，仍是原本兩個選項；「專案進度」頁會替它們列出可能的現有計畫，僅供參考
2. 有新版卡片（含「加入追蹤」選項）待決定時**不要降版**：舊版不認得 `track_plan`，按了會失敗，選項意思也可能判錯

- **有現有計畫就改問加入追蹤**：依據是異動改到計畫檔、主題含計畫名稱、或 AI 指出；最多 3 份，只有一份且依據是改到計畫檔時才標建議。選了直接加入，不派工、不叫醒 agent；加入失敗（檔案移走等）下次分析會重新比對並補發一次卡。沒有候選時問法與之前相同
- **同一批工作換名稱不重複發卡**：異動重疊（至少 2 筆且過半）或 AI 判斷延續就併入原主題；頁面列出併入紀錄，`progress gaps list`／`gaps unmerge <key>` 可拆開
- **拆開後改名歸到較接近的主題**：`gaps unmerge` 拆開的兩邊，新名稱歸異動重疊較多的那一邊，一樣多時不併回原主題（原本原主題改名會併進剛拆出去的那個）
- **追蹤清單讀不懂時不再覆寫**：`state/progress/tracked.yaml` 語法或結構壞掉時，加入追蹤回失敗、CLI 非 0、網站回 409，原檔不動，修好後照常可寫
- **拍板中心新動作 `track_plan`**：只有專案進度分析能登記，agent 經 MCP／API 登記會被拒
- 分析提詞另附未追蹤計畫（上限 5,000 字）與既有主題（上限 2,000 字），都算在 `progress.ai.max_chars` 內；呼叫次數不變
- `/api/health` 的 `progress.gaps` 只數未結的主題

## 2.2.30 (2026-12-29) —— 拍板卡片可結案、進度分析容錯、用量顯示

**升級注意**

1. 沒設全隊上限的部署，日報與後台首頁**不再有用量進度條**
2. `POST /api/v1/chat/decisions/<id>` 改收 `{token}`（先呼叫 `…/plan`），**僅 owner**
3. TG 拍板的理由**必須用冒號**（`#D1 2：理由`）。卡片範例裡的「理由」兩字要換成真的理由 —— 照抄會結案，紀錄的理由就是「理由」兩字

- **TG 私訊可結案**：owner 回「#D5 1」（也可多行；選其他項寫「#D5 2：理由」），或引用卡片回「1」即送出，走與網站相同的 `plan()`→`submit()`。編號後只接受空白、「結案」、句尾標點或「：理由」（理由以問號、「嗎」「呢」結尾也不結案），其他一律交給 agent；沒用冒號寫理由會另回一則可照抄的格式。轉傳的訊息不當拍板指令。注意：冒號後寫什麼就是理由，「#D5 2：要多久」沒打問號會結案。同一則對同一題寫了不同答案時該題不結案。只通報的 TG 部署卡片不列 TG 回覆方式
- **網站任務頁可結案**：owner 先看「送出後會做的動作」再確認；失敗照原因顯示、不寫對話。不再轉一句話給 agent 代寫紀錄。`POST /api/v1/chat/decisions/<id>` 改收 `{token}`（先呼叫 `…/plan`），僅 owner
- **舊式寫入修正**：`insert_request`／`insert_record` 寫明欄位名，資料表擴充後舊路徑不再寫壞
- **進度分析容錯**：`## 24:50` 這種時間歸在檔名日期 23:59；不存在的日期只略過該筆並記 warning，不再整個分析失敗
- **用量顯示**：`/api/health`、`GET /api/costs` 另加 `limit_scope`、`highest`、`over_limit`（`cost` 另加 `team_total_limit_usd`），既有欄位不變；後台首頁、成本頁、日報、團隊狀態的全隊總額只配全隊上限；恢復通知用成員的有效上限。**沒設全隊上限時，日報與後台首頁不再顯示用量進度條**

## 2.2.29 (2026-12-28) —— wiki_query 跨知識櫃改依相關度排序

- **`wiki_query` 搜多個知識櫃時依相關度排序**（game-team 回報）：原本每櫃各查各的、再用櫃內名次融合，每櫃第一名同分，前三筆等於照櫃序各拿一筆，正解常排第 3 或掉出前三。改為所有櫃子同一批文件計分；`knowledge_search_order` 只決定同分時的先後
- 對照（前三命中）：game-team H5 題 17→20／20、其他櫃 2→8／12、agent `scope=all` 8→28／32；6 個部署摘句找原頁 86→112／119，沒有任何一題變成找不到。只搜單一櫃的結果不變
- 內建技能同步至上游列車 `skills-2026.12-r80`（ark-wiki-engine 3.4.0、ark-superpowers 1.5.0、ark-skills-sync 的列車資料）

## 2.2.28 (2026-12-28) —— 「專案進度」頁：可信的 %、主題、收合、開關、暫停

- **完成度不再失真**：任務表與打勾清單並存時，帶任務代號的打勾項算完成；沒帶代號卻打勾、而該階段任務表零完成 → 標「資料不一致」不顯示 0%。狀態欄寫「未完成」不再被判成完成
- **主題與逐層收合**：主題 → 計畫 → 階段 → 任務，四段進度條＋階段 %；主題可開關、狀態可篩選，條件寫在網址，四個分頁／KPI／里程碑／燃起圖一起變
- **暫停／取消／封存**：不計入 %、不報停滯；在追蹤清單改完立即生效（不必重新分析）
- **待收尾**：已發版（frontmatter `released` 或大標題版號，且有 tag）但任務沒勾完 → 「待收尾 n 項」，不報停滯
- **缺口對帳**：追蹤中計畫的 `gap_key` 或 `decision` 代號對得上的「找不到計畫的工作」不再列為待決定
- `tracked.yaml` 新增可省略的 `topics`、`meta`，`plans` 仍是純路徑清單（舊版可讀）；`POST /api/progress/tracked` 接受這兩個欄位，省略時保留原值

## 2.2.27 (2026-12-26) —— status 看得到實際模型與後端版本

- **實際模型**：ACP session 建立時，從後端回的 `configOptions` 的 model 選項取得實名（例：`opus` → 「Opus 5.5」；沒設 model 時取後端預設的 description）。Paddy 12-26：team.yaml 寫 `opus`，終端機的 claude 解析成 5.6，但 bot 用的 claude-agent-acp 0.90.0 內建的是 5.5 —— 原本 status 只顯示設定值，看不出來
- **後端程式版本**：記下 ACP `initialize` 回的 `agentInfo.version`（例：`claude-agent-acp 0.90.0`）
- 出口：`/api/status`、`/api/instances` 多 `model_actual`、`backend_version`；`ark-agent-os backend status` 多「實際模型」「後端版本」兩欄（設定 opus、實際還在跑舊模型時一眼看得出要重啟）；TG `/status` 顯示 `claude·opus（Opus 5.5）`
- 守門 5 項（反證 4 處皆紅）

## 2.2.26 (2026-12-26) —— 長回合看得見、通知不漏送（需求單 12-26 R2～R5）

- **長回合標「忙碌中」**（R3）：ACP 記下這一輪送出的時間；超過 `communication.turn_soft_limit_s`（預設 600 秒，0＝關）→ health `degraded` 出現 `long_turn:<instance>:<分鐘>`，一輪結束即清 —— 看得出是「在忙」不是「當機」（12-25 nana-bot manager 一輪做 2 小時 15 分）
- **英文內部輸出不原文補送**（R5）：agent 沒呼叫 `reply()`、而本輪輸出完全沒有中日韓字（英文字母 ≥ 20）→ 改送「⏳ 處理中，這一輪的內部輸出不轉送；完成後會再回覆你」，原文只進 log
- **私訊通知可從背景執行緒呼叫**：`notify_paddy` 原用 `get_event_loop()`，在 `asyncio.to_thread` 裡直接失敗 → 專案進度分析登記拍板時的提問沒有私訊提醒（12-25 kiro-bot 兩則）；改為送回主事件迴圈
- **manager 範本加長任務規則**（R4）：TEAM.md 的 manager 段多一句「預估超過 10 分鐘的工作改開背景（ark-agent-cli sub-agent）或交辦 leader，本輪先回覆」
- R2（排隊訊息跨重啟照送）2.2.25 已做到，補測試；R1（排隊即時告知）延到下一版 —— 走 `reply()` 會清掉進行中那輪的欠答覆，要另開通知路徑
- 守門 15 項（反證 5 處皆紅）

## 2.2.25 (2026-12-25) —— 排隊中的使用者訊息不再誤判過期

- **上一輪還在忙而排隊的訊息不判過期**（2026-12-25 kiro-bot 實測）：ACP 一輪跑太久時，新訊息等 900 秒後轉存 overflow；重播時原本和「服務重啟遺留」走同一個過期判斷（30 分鐘），被丟掉並發「⚠️ 服務重啟前你的訊息沒有處理完…請重傳」—— 但服務根本沒重啟（12/23 起誤發 9 次）。overflow 加 `reason` 欄（冪等遷移），排隊的標 `busy`，上一輪結束後照送、等多久都一樣
- 過期通知文字改中性（「沒有及時處理（服務重啟或用量上限）」），不再寫死「服務重啟前」
- 不另發「已排隊」即時通知：走 `/api/reply` 會 `mark_reply`，清掉進行中那輪的欠答覆，長任務收尾沒呼叫 `reply()` 時補送會失效
- 守門 4 項（反證：daemon 改回 → 3 紅）

## 2.2.24 (2026-12-21) —— reply_file 可送 zip（內容逐項檢查）

- **`.zip` 改為逐項檢查後放行**（Paddy 12-21，aidev 報告 md＋圖要打包傳）：裡面每個檔都在送檔白名單內（.md .png .pdf …）才送；有一個不是（.json .py .env、巢狀 zip、.tar…）就整包拒絕，訊息列出是哪幾項、要移除後重新打包。加密項目、路徑跳出（`../`、絕對路徑、磁碟代號）、符號連結、空包、超過 500 個檔或解開後超過 200 MB 也擋
- 白名單收斂成單一出口 `ark_agent_os.file_guard.check_sendable` —— TG 私訊、TG topic、報告管線送檔三條路徑共用；報告管線的 `allowed_types` 覆寫同樣套用到 zip 內容（不會因打包變寬）
- `reply_file` 工具說明補上 zip 規則；.tar／.gz／.json 等照舊不可送
- 守門 17 項（反證 8 處皆紅：拿掉副檔名、加密、路徑、符號連結、zip 檢查、自訂白名單、TG 接線、報告管線接線任一項都會紅）

## 2.2.23 (2026-12-18) —— 使用者對照表＋網站「專案進度」頁簽

### 使用者對照表（Paddy 12-06 需求；規格 docs/specs/user-directory-spec.md）

- **一個人一個代號**：新增 `config/users.yaml`（可選 `state/users.local.yaml` 放個資），每位使用者底下掛 TG id、網站帳號信箱、Gateway key、dispatch client；載入時驗證（同一識別碼不能掛兩人、恰好一位 `default`），不合法拒絕啟動並說改成什麼；執行中改壞會沿用上一份有效表並標 `degraded: users_yaml_invalid`
- **四個通道都先查人**：TG（私訊／群組／選單重送）、網站（帳號模式用信箱；共用 token 登入記成 `web:token` 待認領）、Gateway（`key_id`）、dispatch（未經 API token 驗證的 `client` 不能借用 owner／operator 身分）；來源標頭加代號 `[來源：TG 私訊 · Paddy｜paddy]`、查不到 `｜?`；**沒有 `users.yaml` 時標頭與行為與 2.2.22 完全相同**
- **對話者摘要**：每個 (instance, 使用者) 只在首輪與摘要變更時注入一行「〔對話者〕…」（≤300 字），session 重建後重給
- **陌生人主動詢問**：私訊的陌生人第一次出現，系統（不經 LLM）問稱呼並建議代號，按「✅ 用這個／✏️ 我自己取／略過」；自我登記一律 viewer、通知 owner；自稱已存在的代號送 owner 核准；24 小時內不重問
- **管理**：TG `/users`（owner 限定，列待認領＋按鈕登記／忽略、`/users link 代號 編號`）；CLI `ark-agent-os users list｜show｜link｜unlink｜observed｜check｜init｜promote`；套件只寫 `state/users-managed.yaml`，不回寫人手寫的 `config/users.yaml`
- **USER.md 索引段**：範本加 `<!-- users:begin/end -->`，啟動時只同步標記之間（代號／稱呼／角色／通道種類，不含識別碼）；舊 USER.md 沒標記不動
- TG 白名單：`allowed_users` 有名單時與對照表取聯集（owner／operator＝admin、viewer＝user），`role: blocked` 優先；`allowed_users` 為空（不限制）時不併入，避免開功能後別人突然被擋
- `/api/health` 加 `users: {defined, observed_pending}`；守門 56 項（反證 20 處皆紅）
### 網站「專案進度」頁簽（Paddy 12-18 需求；規格 docs/specs/github-plan-progress-spec.md）

- **主選單「專案進度」**（`/progress`，知識中心與後台之間、要登入）：總覽（KPI、里程碑、燃起圖、計畫健康度）｜甘特圖（週／月、左欄固定）｜任務看板｜每日異動（12 週熱度格＋當日明細）；分頁記在網址（`?tab=gantt`）。手機版可用
- **四種異動來源**：`origin/<branch>` commit（蒐集前 `git fetch`，不動工作樹）、`memory/daily` 段落（只取標題與第一行）、知識庫入庫紀錄與新素材、`docs/` 新增修改；同一件事跨來源只算一次
- **對應**：規則（`T<n>`、計畫檔名、改到計畫列出的檔，熱門檔排除）→ 比對不到才單次 AI（沿用 `agent_cli.call`、後端跟 manager、快取、每日上限 5、回覆只收清單內 id）；`override` 人工校正優先
- **觸發**：預設排程 `_builtin:progress` 23:30；網站「↻ 重新分析」與「🤖 請 agent 整理」（owner 限定，agent 呼叫 403）
- **找不到計畫先問再產**：近 3 天同一主題 ≥3 筆卻對不到計畫 → 送拍板中心，選「產計畫」才派 manager 寫 `docs/plans` 草稿並加入追蹤；每次最多問 2 題、拒絕的不重問
- 設定 `team.yaml` `progress:`（全部可省略；不合法時退回預設並附建議值）；CLI `ark-agent-os progress run|status|track|override`；health 加 `progress` 區塊
- 計畫檔格式與判讀說明：`docs/guides/plan-progress.md`（進度紀錄一行裡「待：／未完」後面的代號不算完成）
- 守門：引擎 22＋第 2 階段 13＋網頁 7 項（反證皆紅）

## 2.2.22 (2026-12-05) —— TG 409 去抖動（issue #5）

- **單次 409 不再停止收訊**：2.2.11 FR-5 收到第一次 `Conflict` 就停止輪詢、降級只通報；雲端三次 409 都是單次孤立事件（網路抖動時舊 long-poll 還沒結束），服務停止收訊後要人工重啟。改成 **`channel.conflict_window_s` 秒內累積 `channel.conflict_threshold` 次才降級**（預設 300 秒／3 次），未達門檻只記 WARNING、交 PTB 照常重試；設 `conflict_threshold: 1` 可回到舊行為
- 降級通報帶實際次數與時間窗（例：「5 分鐘內 409 ×3」）；兩個設定值載入時就驗，不合法時錯誤訊息附建議值
- 守門 11 項（反證：退回一次就降級 3 紅、不清窗口外紀錄 1 紅）

## 2.2.21 (2026-12-04) —— 套件預設埠改 Agent 8888＋網站 8080

- **預設 `health_port` 13030 → 8888**（13030 與 Game360 撞號）；**網站預設 8080**（只在 health_port 也是預設、且沒設 `web.port`／`WEBSITE_PORT` 時）。只有 team.yaml **沒寫** `health_port` 的部署會從 13030 改到 8888（升級前請補寫或改反向代理）
- **網站衍生 offset `+5000` → `+1000`**（沒寫 `web.port` 時＝health_port+1000，如 33333 → 34333）；`+10000` 評估過會撞 33xxx 的 team health 而不採用。⚠️ **沒寫 `web.port` 的既有部署網站 port 會變** —— 有對外路由（cloudflared）的部署升級前先在 team.yaml 寫死現在的 `web.port`
- 範本 `team.yaml`、`init` 網站範例、獨立網站 `PORT` 預設（原 18080）一併改；守門 1 項

## 2.2.20 (2026-11-28) —— preflight 誤報與報告送不出（slotverse 問題單）

- **preflight P0 報告終於送得出去**：`run_preflight` 經 `asyncio.to_thread` 在背景執行緒跑，原本在那裡直接建 async task → `no running event loop`、coroutine 從沒被 await，**所有 P0 報告都沒送到 owner**。改由 `_submit_to_loop` 用 `run_coroutine_threadsafe` 送回 daemon 事件迴圈；找不到 loop 時降級進 log、不留 never-awaited 警告
- **`log_to_leader` 失敗不再判 P0**：它是內部回報、使用者看不到，原本一次 ✗ 就蓋掉前一秒 `send_to_instance` 的 ✓、整隊 degraded 24 小時。拆成 P2 探針 `internal_log_liveness`（只提示、不進 degraded）；reply／send 等出口的失敗照樣 P0
- **admin／manager 的 `log_to_leader` 改送 owner 私訊**：編制最上層沒有 leader，原本退到 general_topic 持有者（manager）。owner 私訊失敗或取不到時退回原路由
- **`/api/log` 拒絕要留 log**：404（找不到收件 leader）、503（TG 未就緒）、以及所有 API 的 422 參數驗證失敗都寫 warning（原本 daemon 端完全沒紀錄，只能從 tool_calls.log 看到 ✗）
- 守門 13 項（反證 4 紅）

## 2.2.19 (2026-11-27) —— port 規則與 auth doctor

- **auth doctor 指出帳號模式設定放錯位置**（nana 交接 11-25 順帶回報）：帳號庫已有帳號、但 CLI 從 `<home>/.env`／team.yaml 判帳號模式關閉時，doctor 報 P1「帳號模式設定位置」，列出 `apps/*/.env`、`web/.env` 裡開了 `AUTH_ACCOUNTS` 的檔並說明補到哪裡；`auth break-glass`／`auth reset-link` 被拒時附同一句提示。帳號模式關閉時 doctor 不再順手建空的 `state/web-auth.db`。守門 5 項（反證 2 紅）；nana／paddy／ninja 實跑無誤報
- **port 規則改寫：網站與 agent／API 各自設定**（Paddy 11-27）—— 文件與範本原本寫「網站＝health_port＋5000」像是固定規定；實際上 2.2.9 起就能用 `web.port`（或 env `WEBSITE_PORT`）獨立設定。改為：`health_port`（或 `TEAM_AGENT_PORT`）管 agent／API，`web.port` 管網站，**`web.port` 不寫才用 health_port＋5000**；兩者相同仍在啟動時報錯。範本 `team.yaml` 註明兩者、`init` 產生的網站範例寫出 `web.port`、README／migrate 說明同步。行為不變，現有部署零影響。守門：`test_profile_has_web_accounts_example` 要求範例含 `web.port`（反證紅）

## 2.2.18 (2026-11-26) —— Agent Gateway：自建網頁與 Chrome 外掛呼叫 agent

- **Agent Gateway**（spec `docs/specs/agent-gateway-api-spec.md`）—— 外部 web 工具、Chrome 外掛呼叫 agent 對話與提議操作；**預設關**（team.yaml `gateway.enabled: true` 才開）
  - **獨立唯讀對話**：外部對話在 instance 的同一個 ACP 程序開 side session，與 TG 主對話互不可見；mode `default`、內建工具只開 Read／Glob、封鎖 `.env`／secrets／state／Bash／寫檔；只放行 team 回覆與查詢類工具。Phase 1 只支援 claude-code（claude-agent-acp）後端
  - **回覆路由**：team MCP 帶 `--conv`，`reply`／`reply_file` 回到該外部對話；對不上的一律丟棄、**不會退回 TG**
  - **client key**：`ark-agent-os gateway key create|list|revoke`；secret 只存 sha256；限定 instance（admin 不開放）與 origins（`https://…`、`chrome-extension://<ID>`）；每分鐘／每日上限
  - **網站 `/gw/v1`**：Bearer 驗證、CORS 逐一比對（不回 `*`）、對話只對建立它的 key 可見、SSE 串流、`/gw/v1/chat` 一次問完
  - **操作提議**：外部對話多一個 `propose_actions`（填欄位／點擊／下拉／換頁／複製），格式不對整批拒；執行一律在使用者端勾選確認（`ArkAgent.runActions`），結果回報 agent
  - **前端**：`/gw/sdk.js`（頁面內容附「可操作元素」清單，agent 才不會猜錯 selector）、`/gw/widget.js` 一行嵌入對話框、`gateway extension init` 產生 Chrome 側邊欄外掛（MV3）
  - 上限滿時釋放閒置最久的外部對話；後端額度上限的固定句改成 `error` 事件，不當答案送出
  - 實機（kiro-bot，dev 版）：伺服器端 10/10、瀏覽器嵌入 9/9（跨網域→提議→確認→實際填表）、外掛載入與 `chrome-extension` 來源打通；守門 71 項、反證 18 項全紅

## 2.2.17 (2026-11-25) —— 網站帳號忘記密碼與改密碼

- **網站帳號：忘記密碼與改密碼**（spec `docs/specs/web-password-reset-spec.md`）—— 帳號模式原本只有密碼／Google／break-glass，忘記密碼只能上主機（11-25 nana owner 實例）
  - 改密碼：頁首「改密碼」→ `/auth/password`（舊密碼＋新密碼 ≥ 10；只用 Google 的帳號可直接設定）；舊密碼錯計入 5 次鎖 15 分鐘；成功後其他裝置登出
  - 忘記密碼：登入頁「忘記密碼」→ 回應一律相同（不洩漏帳號是否存在）、背景處理；同信箱 10 分鐘一次、全站每小時 20 次
  - owner 忘記密碼：一次性重設連結**只私訊** TG（`notify_chat_ids` 的群組 id 一律濾掉）；其他帳號：通知 owner（不含連結），owner 在「存取管理」按「重設連結」複製轉交
  - 重設連結 30 分鐘、單次、只存雜湊，新連結作廢舊連結；重設後清除鎖定、登出該帳號所有 session、通知 owner；重設頁回 `Referrer-Policy: no-referrer`
  - CLI 最後手段：`ark-agent-os auth reset-link <email>`
  - break-glass 登入後先導到改密碼頁（顯示提示，可略過到存取管理）—— nana 交接 R-3
  - 守門 `tests/website/test_web_password_reset.py` 18 項（反證 4 紅：舊密碼猜測不計次、連結可重用、owner 連結送進群組、改密碼不驗 CSRF）

## 2.2.16 (2026-11-24) —— wheel 部署不再被誤判成開發源

- **updater 把 2.x wheel 部署誤判成 editable**（aibi／aidev 議題 `2026-11-24-to-ark-agent-os-updater-misreports-editable`）：判準①查 dist metadata 時仍用 2.0 前的舊名 `ark-team-agent`，2.x wheel 的 metadata 是 `ark-agent-os` → 永遠查不到、落入「保守回 True」→ 所有 wheel 部署的更新通知都寫「本機是 editable 安裝（開發源）」、TG 一鍵更新被擋（本機 nana／ninja 實測同樣中）
  - dist 依序查 `ark-agent-os`、`ark-team-agent`；載入位置查 `ark_agent_os`（不再靠相容 shim）
  - 判準②已確認載入位置在 site-packages、只是查不到 metadata → **視為 wheel**（記 warning）；保守拒絕只留給載入位置無法判斷的情況
  - 新增 `updater.editable_reason()`：更新通知與拒絕訊息附「判斷依據」，使用者可核對
  - `deploy upgrade` 的 venv 判斷片段改 `import ark_agent_os`（它只看載入位置，本來就沒誤判）
  - 守門 `tests/test_updater_editable_wheel.py` 8 項：無 metadata 的 wheel、ark-agent-os metadata 的 wheel 判 False；`pip install -e`、舊名 metadata、`.pth` 開發源、載入位置不明判 True；文字帶依據且 HTML 跳脫（舊碼反證 6 紅）

## 2.2.15 (2026-11-23) —— Antigravity（agy）實機通過

- **team MCP 不回應 JSON-RPC 通知**：收到無 `id` 的訊息（如 `notifications/roots/list_changed`）時回了一則 `id: null` 的錯誤，違反 JSON-RPC（通知不得回應）；Antigravity 判 `invalid request` 直接關掉 team MCP 連線，agent 的 team 工具全部失敗、改用 shell 硬做（T7 實機轉錄抓到）→ 無 `id` 一律靜默；順手補 MCP `ping`（回空結果）。守門 `tests/test_mcp_notifications_silent.py`（反證 1 紅）
- **team MCP 工具清單能被 Gemini／Antigravity 接受**：`reply.template` 的 enum 第一個值是空字串，Google API 回 `INVALID_ARGUMENT: enum[0] cannot be empty` 拒收整份工具清單，agent 一輪都跑不了（Claude／Codex 不檢查，換後端才出現）→ 拿掉空值（不給參數＝現行格式）；守門 `tests/test_mcp_schema_portable.py`：所有工具的 enum 不得有空值（反證 1 紅）
- **Antigravity 內建 profile 依實測修正**（agy 1.5.14，T7）：2.2.14 照 Gemini CLI 推測的 `mode: yolo`＋`set_mode` 在 agy 上不存在（agy 的 mode 走 `set_config_option`：default／accept-edits／auto／plan）→ 改為 `mode: auto`、`config_option`，啟動帶 `--dangerously-skip-permissions`（daemon 無人可核准，等同 claude 的 bypassPermissions）；推理強度送 `thought_level`（low／medium／high）；模型別名加 antigravity 欄（fast＝gemini-3.8-flash）；拿掉 experimental 標記。實測：接回對話 1.8s 答對、套件 AcpBackend 就緒並回答

## 2.2.14 (2026-11-23) —— 通用 ACP 後端：Codex、Antigravity 可當 team instance

- **通用 ACP 後端 `type: acp`：Codex、Antigravity 可當 team instance**（spec `docs/specs/acp-generic-backend-spec.md`）—— 原本只認 kiro-cli／claude-code；用 claude-code 型別硬接時，codex 因 `mode=bypassPermissions` 被拒、Gemini 系因沒有 `set_config_option` 失敗，agent 永遠不就緒（11-23 實測）
  - 內建 profile：`codex`（`codex-acp`、`agent-full-access`）、`antigravity`（`agy acp`、`set_mode`、實驗中）；別名 `codex-acp`→codex，`agy`／`gemini`／`gemini-cli`→antigravity（Antigravity CLI 已取代 Gemini CLI）
  - profile 欄位：`command`、`vendor`、`mode`、`mode_method`（config_option／set_mode）、`options`、`context_file`、`env`（子程序變數 ← .env 變數名）
  - 握手支援 `session/set_mode`（對照 `modes.availableModes`，不在清單就失敗並列出可選值）
  - 模型別名加 codex 欄（fast＝gpt-6-luna、deep＝gpt-6.2-sol、standard＝不指定）
  - 錯誤分類認 OpenAI `insufficient_quota`／`rate_limit_exceeded`、Google `RESOURCE_EXHAUSTED`／`Quota exceeded for quota metric`（failover 可觸發）
  - health：`cost_untracked`（跑過一輪仍沒回報花費的 acp instance；codex 只回 token）、`permission_unscoped` 涵蓋 acp；網站與 `backend status` 顯示 Codex／Antigravity
  - 守門 `tests/test_acp_generic_backend.py`（19；反證 4 組皆紅）；實測：套件 AcpBackend 接 codex-acp 就緒並回答

## 2.2.13 (2026-11-21) —— hang 閒置從「這輪請求送達」起算、閒置告警精簡

- **hang 誤報修正**（AIPC kiro-bot 11-21）：閒置原本以 `last_output` 起算，agent 閒了 19 小時後一收到訊息，下一輪 health loop 就判 hang，告警寫「閒置超過 19 小時 38 分鐘／上次活動 20:06 現在 20:06」；`auto_restart` 開著時喚醒重試用同一基準，會在收到訊息後直接重啟。新增 `InstanceState.pending_since`（沒有待答請求時收到第一則訊息的時間），hang、升級、喚醒重試三處共用 `max(last_output, pending_since)`
- **閒置告警精簡**：只放代號（不再塞整段職責描述）、改「N 分鐘未回應（訊息 HH:MM 送達）」
- 守門 `tests/test_hang_pending_since.py`（7）；反證 2 組紅

## 2.2.12 (2026-11-21) —— ACP 舊錯誤行不再重複計數誤觸 quota、`[NO_REPLY]` 略過補送

- **quota 誤報修正**（11-20 問題單）：ACP 的結構化錯誤紀錄在成功回覆後不清空，health loop 只要輸出變動就重掃最近 30 行 —— 一次真的撞 Claude session limit 後，之後每個正常回合都再命中那一句，累加成「連續 2 次 [quota]」→ failover 通知。改為只掃上次之後**新增**的錯誤行（`error_scan_new`）；真的再撞上限照樣偵測
- **`[NO_REPLY]` 標記**：agent 判斷「這則不需回覆」時，不呼叫 `reply()` 並在輸出單獨一行寫 `[NO_REPLY]` → web／TG 補送都略過並清掉欠回覆。原本沒有辦法分辨「忘了 reply」與「刻意不回」，內部判斷說明會被補送到群組。TEAM.md「回覆使用者」段加這條規則（部署升級並重啟、TEAM.md 重新產生後生效）
- 守門 `tests/test_quota_rescan_and_no_reply.py`（9）；反證 3 組紅

## 2.2.11 (2026-11-20) —— TG 對話／通報／網站對話獨立開關、409 衝突降級、init 帳號模式範例

- **TG 對話／TG 通報／網站對話拆成獨立開關**（aibi 問題單 11-20；spec `docs/specs/tg-chat-notify-split-spec.md`）—— 同一個 bot token 只能有一個程序收訊；原本關掉對話（`bot_token_env: ""`／`mode: headless`）連告警、重啟通知、成本告警都一起消失
  - `channel.chat: false`（或 env `ARK_TG_CHAT=0`）＝只通報：不輪詢、不註冊收訊 handler，告警與通知照發；`channel.notify_token_env`／`notify_chat_env` 可讓通報用另一個 token／收件人；`bot_token_env` 空但有 `notify_token_env` 也會只通報
  - **409 Conflict 自動降級**：另一個程序用同一個 token 收訊時，原本只記 log、無限互搶 → 現在停止收訊、改只通報、`degraded` 加 `tg_conflict:<token env>`、通知 owner（不搶回）
  - `web.chat.enabled: false`（或 env `ARK_WEB_CHAT=0`）：網站對話頁 404、對話 API 403、導覽列與首頁不顯示對話入口
  - `/api/health.channel = {tg_chat, tg_notify, conflict}`（實際生效狀態）；只通報或降級時通報不帶按鈕
  - 未設任何新欄位＝與 2.2.10 相同；`init` 範本只附註解說明
  - 守門 `tests/test_tg_chat_split.py`（11）；反證 4 組各 1 紅
- **`init --profile bot|team` 產出的 team.yaml 附網站帳號模式範例**（註解，不直接開）：建議每人一組帳號密碼（信箱註冊 → owner 核准、三級角色）；只給範例是因為 `accounts: true` 卻沒有 owner 時沒人能核准註冊。守門 `tests/ark_agent_os/test_profiles.py`（範例必須是註解、取消註解後是合法設定；反證 2 紅）

## 2.2.10 (2026-11-19) —— 公版網站文字對齊 ark-agent-os、關於頁 MCP 工具清單恢復

- **套件公版網站文字對齊 ark-agent-os**（計畫 `docs/plans/website-copy-ark-agent-os-plan.md`；用公版網站的部署升級後即生效，自建網站如 nana 不受影響）
  - 關於頁：拿掉寫死的子專案清單與 Phase 進度（部署事實不屬於套件），改為「五層架構」與「核心能力」；快速開始改 `ark-agent-os init／start／web check`；架構圖的 agent 節點依 daemon 實際後端統計（例「Claude × 7」，原本寫死「Kiro CLI × N」）
  - 登入說明依網站實際模式顯示：帳號模式＝信箱密碼註冊、等 owner 核准、viewer／operator／owner 三級；token 模式＝管理員給的共用 token，並說明怎麼改成帳號模式
  - 首頁標籤與頁尾改「基於 ark-agent-os vX」（版本取套件，不寫死）
  - 後台：Sessions 未啟用說明、系統頁旗標位置改為部署根目錄 `.env`；拿掉 1.x 版本門檻；`APP_CONSOLE=nextjs` 未建置頁說明改回內建後台的方法
  - 守門 `tests/website/test_site_copy.py`（掃 34 個模板：舊套件名、`apps/team-website`、1.x 版本門檻、寫死後端與部署事實；兩種登入模式實際渲染）；反證：頁尾放回舊名 2 紅、放回子專案清單 1 紅、拿掉帳號分支 1 紅
- **關於頁的 MCP 工具清單恢復**（W-12）：2.1.19 起 `/api/mcp-tools` 回 0 個工具、關於頁 MCP 區塊空白 —— 載入法只 exec 原始碼裡 `_ALL_TOOLS` 那一段，清單引用段外的任務狀態 enum 就 NameError（被吞成 log error）。改為直接 import `team_mcp` 讀清單。守門 `tests/website/test_mcp_tools_loader.py`（反證：退回段落 exec 2 紅）

## 2.2.9 (2026-11-18) —— 網站 port 可設定、同機多站不互踢、遮蔽向量守門、決策筆記回寫、SOUL 範本選法

- **網站 port 可獨立設定**（AIPC 11-10 問題單）：`team.yaml` `web.port: 8377`（或 env `WEBSITE_PORT`），優先序 team.yaml > env > `health_port+5000`；不設＝原行為。綁定、`/api/health.website.port`、`web check`（顯示來源）、`auth` 指令的網址同一個出口；撞港檢查用實際生效的 port 並指出是 `web.port` 撞了；非整數／超範圍在載入時就報錯
- **同機多站登入不再互踢**：`web.cookie_prefix: slot`（或 env `WEBSITE_COOKIE_PREFIX`）→ cookie 改名 `slot_session_id`／`slot_csrf`／`slot_pending`；不設＝原名稱（零影響）。瀏覽器 cookie 不分 port，兩站共用 `session_id` 會互相覆蓋。讀寫兩端（登入、登出、CSRF、待審、各路由、頁面 JS）全部走同一組名稱。守門 `tests/website/test_website_port_cookie.py`（19；同一 cookie jar 兩站先後登入都維持、登出一站不影響另一站；對照組不設前綴重現互踢）；反證 4／1／1 紅
- **daily 機密遮蔽有向量守門了**：`secret_scan.redact_text`（daily／活動看板／command 排程落盤前用）原本沒有任何測試吃共用向量檔 —— 舊的 bot↔team parity 因 2.x 只剩一份實作而 35 條全 skip。改驗單一實作：正例機密一定被遮、負例原樣保留（`tests/test_redaction_parity.py` 76 passed／0 skipped）
- **決策筆記回寫依 working_directory 找 BRAIN**：原本寫死 `agents/<owner>/`，工作目錄在別處的 agent 永遠寫不到（只記 debug）；工作目錄＝專案根的 agent 明確跳過（專案 BRAIN 人寫、agent 唯讀），決策 DR 檔照寫並記 info
- **SOUL 範本選法與 BRAIN 一致**：`template` 明示 → instance 名 → role（原本 SOUL 是 instance 名優先，同時指定 template 時兩份人格選到不同角色）

## 2.2.8 (2026-11-18) —— ACP 重啟時以 session/load 接回上一個對話（issue #3 第 2 點）

> 預設 **off**（行為與 2.2.7 相同，不寫任何檔）。開啟：`team.yaml` 頂層 `session_resume: on`（或 instance 層覆寫）。
> 規格 `docs/specs/acp-session-resume-spec.md` 1.1、設計 `docs/designs/acp-session-resume-design.md`。

- **接回**：ACP instance（Claude／Kiro）在 daemon 啟動、延後啟動被叫醒、手動重啟、暫停恢復時，以上一次的 sessionId 送 `session/load`；模型記得之前的對話。崩潰重啟、冷卻、context reset、hang 自動重啟一律開新對話
- **失敗一律退回新對話並留原因碼**（同一程序，探針驗證兩後端可行）：`no_record`／`cwd_changed`／`backend_changed`／`mcp_changed`／`capability_missing`／`context_high`／`too_old`／`load_error`／`load_timeout`／`options_failed`／`start_reason`；journal WARNING＋event log＋`/api/status` 每 instance 的 `session_resume`（attempts／loaded／fallback／last）
- **擋重播**：load 回應前後端會重播整段歷史（含文字與工具事件）—— 以旗標擋下，不輸出、不進回合文字、不送活動看板，TG／web 不會收到舊訊息；逾時放棄的舊 session 遲到事件一併丟棄；重播途中的 permission request 照常回應
- **設定與白名單**：load 後重套 mode／model／effort；Claude 工具白名單 `_meta` 照樣帶入（探針證實 load 後仍生效）
- **花費**：Claude 的 session 累計花費接上紀錄的基準，不重複計費；沒有基準時第一筆只當基準
- **輪替**：context 用量 ≥ `usage_soft_pct`（預設 70%）、紀錄超過 24 小時未用、MCP／工具設定變了 → 開新對話；context reset 會清掉紀錄
- 設定：`session_resume: {mode: off|on, load_timeout_s: 30, max_context_pct: null, max_age_hours: 24}`；YAML 裸字 `on`／`off` 正確解讀；紀錄在 `state/acp_sessions/<instance>.json`（只有 id、路徑、數字，指紋不含 token；刪檔＝下次開新對話）
- PTY 部署不受影響（`skip_resume` 語意不變；PTY instance 設 on 時 health 標 `n/a (pty)`）
- 守門 `tests/test_acp_session_load.py`（10，假後端依探針行為）、`tests/test_acp_resume_plan.py`（30）；反證：擋重播旗標失效 3 紅、不接花費基準 1 紅、不看啟動原因 6 紅、指紋含 env 1 紅

## 2.2.7 (2026-11-18) —— 啟動提示可關（issue #4）、網頁聊天回覆不跑 TG、usage_guard per-instance、停機任務轉等回應（D6）、交接欄位提醒（D7）

> ⚠️ **行為變更**：預設 `startup_prompt: resume_only` —— 當天首次啟動**不再**自動「依優先序發派今日任務」。要舊行為在 `team.yaml` 頂層加 `startup_prompt: kickoff`；每日開工建議改用排程。

- **啟動自動提示可關、預設不派工**（GitHub issue ark-agent-os #4；雲端 11-18 為改環境變數重啟三隊 ≈ 10M token，主要是沒人要求的首日派工）：`team.yaml` 新增 `startup_prompt: off | resume_only | kickoff`
  - `off`：不送；`resume_only`（預設）：任務板有 in_progress／input_required／blocked 或有待重送訊息時才送「重啟檢查」（source=system、不派工），沒事的啟動零 LLM 回合；`kickoff`：舊行為
  - 裸字 `off` 被 YAML 讀成 False 也正確當 off；不認得的值退回 resume_only 並 warning
  - 守門 `tests/test_startup_prompt_mode.py`（18）；反證：決策退回舊邏輯 5 紅、載入不讀設定 2 紅
- **網頁聊天（`/api/chat/send`）的回覆不再跑去 TG**：原本送出時沒帶 `web:` 來源（預設 user）→ 訊息送進 agent 時被當成非網頁入站而解綁通道，回覆改走 TG；且通道綁定在送出之後，agent 很快 `reply()` 時找不到通道。改為先綁通道、再以 `web:<session>` 送出，送出失敗才解綁。守門 `tests/test_chat_send_web_source.py`；反證：不帶來源 2 紅
- **`usage_guard` 只設 per-instance 上限時也會啟用**：`enabled` 原本只看全隊上限，只填 `per_instance_limits`（費用或請求數）→ 守門整個沒建、上限形同不存在。守門 `tests/test_usage_guard_per_instance_only.py`；反證 2 紅
- **instance 停止時手上的任務轉「等回應」**（lobby D6）：崩潰停止自動重啟、手動 `team stop` 時，該 instance 的 `in_progress` 任務轉 `input_required`（note 寫原因與時間），通知派工者（沒有就通知 leader）；不自動改派、不自動轉回。閒置收回／LRU／restart／pause 不觸發（之後會自己接續）。守門 `tests/test_dispatch_d6_suspend.py`；反證 4 紅
- **完成回報缺交接欄位會提醒**（lobby D7，warn 階段）：任務新增選填 `kind`（code／doc／analysis）；`update_task(completed)` 缺 `metadata.verification`（`kind=code` 另缺 `changed_files`）→ 照收並回提醒，一週後依缺漏率決定是否改拒絕。守門 `tests/test_dispatch_d7_handoff.py`；反證 2 紅
- **2.x 版本檢查改查 ark-agent-os**（`e6ffeea`）：原本寫死舊 repo（停在 1.13.23），2.x 永遠顯示「已是最新」
- 預設排程省呼叫、重啟通知改版、memory-distill 預設每週（`3a85550`、`25af7dd`）

## 2.2.6 (2026-11-17) —— Claude 用量上限觸發 failover、failover 裸鍵 on 修正

> GitHub issue ark-agent-os #3（雲端 hoyeah／slotverse 11-17 切 Claude 主、Kiro 備援時回報）第 1、3 點

- **Claude 席位用完會觸發 failover**：Claude Code 用完時回「You've hit your session limit」（也有 weekly／Opus limit），原本 quota 規則只認 `usage limit`／`credit` → 不分類、不切換，只能手動 `backend switch --to fallback`。quota 加上「You've hit/reached your … limit」完整句型（不收裸字 `session limit`，agent 敘述與程式碼區塊不誤判）
- **`failover` 的裸鍵 `on:` 不再被靜默吃掉**：YAML 1.1 把 `on:` 讀成布林 True → 原本拿到空值、退回預設 `["quota"]`，加的 `rate_limit` 不見。載入時接受 True 鍵並 warning 建議改 `"on":`（`usage_guard.notify` 早已如此處理）；spec 範例改加引號。本機 paddy／ninja／wukong 的 team.yaml 都是裸鍵，值剛好＝預設所以之前沒出事
- issue #3 第 2 點（Claude manager resume 重啟後接不回）另見 `docs/specs/acp-session-resume-spec.md`，不在本版
- 守門 `tests/test_claude_limit_failover.py`；反證：拿掉新句型 3 紅、拿掉 True 鍵處理 1 紅

## 2.2.5 (2026-11-17) —— web 通道不再把對內收尾補成同一題第二則

- **web 通道不再把對內收尾補成同一題第二則**（aibi 11-16 實測，問題單 nana-bot `4b2d78f8b`；P1：前端答案整排錯位）
  - 原因：web 通道在 TTL（預設 30 分）內持續綁定（2.1.5 P2a，讓派工鏈晚到的 `reply()` 回同一個 conv）；回合結束的補送只看「通道還綁著、本回合沒 reply」—— agent 間回報或系統訊息觸發的回合，manager 輸出的「已在後台回覆 paddyyang：…」也被補進網頁佇列
  - 修法：daemon 送訊息進 agent 時記下這回合的觸發來源；**只有 `web:` 來源觸發的回合才補送**；沒有紀錄（舊呼叫端直接寫 map）照舊視為網頁回合。通道綁定不變，派工鏈的 `reply()` 照樣回同一個 conv
  - 補送的訊息改標 `kind: "fallback"`（原 `primary`），前端可自行決定是否顯示；內建網站照一般文字顯示
  - 設計 `web-channel-artifacts-design.md` AC-W5 修訂；守門 `tests/test_web_fallback_turn_source.py`＋改寫 `test_fallback_only_without_reply_and_keeps_binding`；反證：拿掉來源判斷 3 紅、補送改回 primary 1 紅

## 2.2.4 (2026-11-16) —— cost_guard 恢復（F1～F5）＋idle eviction 在途輪（E1～E3）＋任務板舊格式

- **idle eviction 不再殺掉「有一輪還在跑」的 instance**（問題單 `docs/issues/2026-11-16-idle-eviction-kills-inflight-turn.md`，E1～E3）：回收前先看 `Daemon._busy`（ACP `turn_in_flight`；其他 transport 看在途紀錄）與訊息佇列；有一輪在跑或有訊息在等 → 不回收；超過 idle_timeout 仍零輸出 → `log.warning`＋health `degraded` 加 `inflight_no_output:<name>`（輪結束或 instance 停止後自癒），交給 hang 偵測／告警，不靜默殺。守門 `tests/test_idle_eviction_inflight.py` 6 項（真實 Daemon；拿掉 E1 判斷 3 項紅）
- **cost_guard 旗標被清後 PAUSED instance 永遠不恢復**（問題單 `docs/issues/2026-11-15-cost-guard-paused-instance-not-resumed.md`，F1～F5 一版收齊）：恢復改依 instance **實際狀態**（`paused_instances_provider`，team.py 綁 daemon）判斷，不只看資料庫旗標；午夜 `_resume_paused`、`POST /api/costs/resume`（回 `resumed:[name]`）、`reevaluate`、TG「恢復暫停」、`send_message` 遇 PAUSED 但未達限（先恢復再投遞，不進 overflow）全走 `CostGuard.clear_and_resume` 同一個函式；health `degraded` 新增 `paused_without_limit:<name>`。真的達限者不受影響。守門 `tests/test_cost_paused_resume.py` 7 項（真實 Daemon／run_team 接線；三項反證皆紅）
- **任務板讀舊格式 board.json 不再炸**（wukong 問題單 `docs/issues/2026-11-14-task-board-legacy-list-format.md`）：2026-07 時期的 `tasks/board.json` 是純陣列 `[]`，`TaskBoard._load()` 原樣回傳 list → `list_tasks`／`has_pending`／`delegate_task` 全 `AttributeError`。改為舊陣列視為 `tasks`（log warning，下次寫入轉新格式，舊任務保留）；頂層非 dict／list 比照壞檔（唯讀回空＋log error、寫入路徑拋 `BoardCorruptError` 不覆寫）。守門 `tests/test_task_board_legacy_list.py`（5）；反證：退回舊 `_load` → 5 紅

### 已知限制（三井 qa 驗收 P3×3，2.2.4-verify）

- P3：E3 用 asyncio.Queue 私有屬性 _unfinished_tasks，Python 版本變動可能失效；該分支無獨立反證測試鎖定私有屬性存在
- P3：E1 對真正卡死的 in-flight 輪只標 degraded:inflight_no_output 不回收，需靠 hang 偵測/告警接手，無自動 kill 上限（設計取捨，宜在 CHANGELOG 註明）
- P3：stale_paused 假設 PAUSED 只由 cost_guard 產生（目前僅 team.py:1416 呼叫 pause_instance，成立）；日後若新增手動暫停會被誤叫醒

## 2.2.3 (2026-11-15) —— 成本上限執行期調整（免重啟）＋拍板中心 M1＋home 守門

### 成本上限執行期調整（免重啟）

> 需求 `docs/issues/2026-11-14-cost-guard-runtime-adjust.md`；spec／design／plan `cost-guard-runtime-adjust-*`（OQ-C1～C5 11-14 照建議拍板）。

- **免重啟調上限、重置花費**：`POST /api/costs/limits`（個別／全域／全隊、警告線、到期）、`/api/costs/limits/reset-to-default`、`/api/costs/reset`（成員或全隊，花費＋次數）、`GET /api/costs/audit`；**agent token 一律 403**（不能幫自己加預算），`reason` 必填
- **覆寫檔 `state/cost_overrides.yaml`**：不改 team.yaml；預設當日 24:00 到期（午夜自動還原並記稽核）；**壞檔 fail-closed**（回 team.yaml 值、health degraded `cost_overrides_invalid`、owner 告警），手改超過硬上限的欄位會被丟棄
- **全隊加總上限 `team_total_limit_usd`**：達上限全隊暫停（exempt 照算不停），與個別上限並存；暫停原因存 `paused_reason`，調高全隊上限只恢復「因全隊加總」暫停的成員
- **防失控**：`hard_cap_per_instance_usd`／`hard_cap_team_usd`（覆寫不得超過）、`max_raises_per_day`（預設 3，調降／還原不計）、燒錢告警（`burst_window_minutes` 內 ≥ 上限 `burst_pct`%，只告警不暫停）；個別與全隊暫停都通知 owner
- **TG**：`/status` 附成本區塊；新指令 `/cost`（提高個別／全隊、重置成員／全隊、恢復暫停、還原預設）—— 確認畫面＝執行內容、取消不改資料、舊按鈕 5 分鐘過期、自訂金額、超過硬上限的金額按鈕不顯示；allowlist 外按鈕被拒並記稽核
- **網站**：成本頁「今日上限與狀態」（只顯示；操作走 TG）；`GET /api/costs` 補 `limits`／`overrides`／`team_*`／`paused_reason`／`hard_caps`／`raises_today`
- 🔴 回滾注意：新欄位寫進 team.yaml 後，**舊版 loader 會因未知欄位拒絕載入** → 回滾前先拿掉這些欄位；`spends.__team__` 列舊版會當成一位成員顯示（可手動刪）
- 金額仍是 agent 自報 USD：kiro 後端記 $0，硬上限與全隊加總只約束會自報的後端
- 守門 64 項（`test_cost_overrides`／`test_cost_team_total`／`test_cost_ops`／`test_cost_tg`／`test_cost_web_health`）；每階段反證皆紅

### 拍板中心 M1＋home 守門

> spec `docs/specs/decision-center-spec.md`（OQ-DC-1～5 Paddy 11-14 照建議拍板）；design `docs/designs/decision-center-design.md`。M2（後台頁）～M5 待做。

- 🔴 **home 與 team.yaml 不同部署 → 拒絕啟動**（11-14 事故：kiro-bot 的 agent 從自己的 shell 重啟 lobby-bot，繼承 `ARK_TEAM_AGENT_HOME=~/kiro-cli` → lobby 的 team.yaml 搭上 kiro-cli 的 home：讀錯 `.env`、把 TEAM.md／mcp.json／agent json 寫進 kiro-bot 的 agent 目錄、kiro-bot 的 admin 被換成 lobby 的身分、state 寫進 kiro-bot 的成本與事件）。`run_team` 在**載入 `.env` 之前**比對 home 與 team.yaml 所在目錄，不一致就 CRITICAL＋拒絕，訊息附改法（systemd 重啟或明確指定 home）。守門 `tests/test_home_config_guard.py`（6）；反證：比對永遠放行、守門移到 `.env` 之後 → 各自紅
- **拍板中心服務 `decision_center.DecisionService`**：等 owner 決定的事集中登記在 `state/decisions.db`（冪等擴充欄位：`key`、短碼 `D<n>`、來源、建議、決定後動作 on_decided、ask_count）；**一條執行路徑**給 web／TG／MCP
  - `register`：同 key 已在等 → 不重建、不重送通知、ask_count+1（＝lobby D4）
  - `plan` → `submit(token)`：確認頁顯示的計畫就是執行的那份（token 一次性、5 分鐘）；逐題獨立，單題動作失敗不影響其他題；條件更新防同題雙重送出
  - 動作：`notify`（通知請求者／成員）、`unlock`（blocking 任務 blocked→pending 並派出）、`dispatch`（建任務派出，`external_id=key`）；`writeback` 留 M3
  - `overturn`：24h 內翻案、題目重開、列出已派任務供人工處理（不自動取消）
- **daemon API**：`POST /api/decisions/register`（requester 取驗證後的 agent 身分）、`GET /api/decisions`、`POST /api/decisions/plan|submit|{ref}/overturn`（**agent token 一律 403**：agent 不能替 owner 拍板）
- **MCP 工具 `decision_request`**（admin／leader／manager；worker 不給 —— 有疑問先問 leader）：取代在回覆裡打 1️⃣2️⃣3️⃣
- 發現：既有 `DecisionManager` 呼叫 `DaemonAPI.send_message`（不存在）與 `unlock_task`（no-op）—— 迴路五部署 0 筆請求所以從沒爆；新服務不沿用，舊路徑待 M2 併入
- 守門 `tests/test_decision_center.py`（18）＋`test_decision_center_api.py`（6）；反證：拿掉 key 查重／條件更新／owner-only、worker 白名單加入工具 → 各自紅

## 2.2.2 (2026-11-14) —— 派工與回報（lobby D1～D3）＋AGENTS.md 只放根

> 問題單 `docs/issues/2026-11-14-dispatch-issues-from-lobby.md`；spec `docs/specs/dispatch-improvements-spec.md`。D4／D6／D7 規格待拍板。

- 🔴 **AGENTS.md 只放 workspace 根（對齊 ark-agent-init）**：上游規定 `.kiro/steering/` 永遠不放 AGENTS.md（唯一例外：指回根的 symlink），套件卻有三處預期它在 steering／brain —— `workspace.DEFAULT_CONTEXT` 的 always 列了 AGENTS.md（`_declared_paths` 算出 `.ark/brain/AGENTS.md`、claude 轉接器遇到 steering symlink 會 @ 匯入兩次）、`ark migrate` 把 steering 的 AGENTS.md（含 symlink）搬成 brain 實體複本、`kiro status` 把 `steering/agents.md` 列為受管檔。改為：預設 context 不含 AGENTS.md、ark.yaml 若仍列則讀取時濾掉；migrate 對 steering AGENTS.md 分流（symlink／相同內容→移除、根沒有→搬到根、內容不同→不動並提示人工合併）；`kiro status` 看根那份。守門 `tests/ark_agent_os/test_agents_md_root_only.py`（12，含掃描 workspace／ark_migrate／backend／cli 的字面值）；反證 4 組各自紅
- **D1 新 MCP 工具 `commit_own(paths, message)`**（所有角色）：多 agent 共用工作樹＋共用 git index 時，A `git add` 未提交、B `git commit` 會把 A 的檔整批帶走（lobby `d059e58`）。改用暫時 index 組 commit，`update-ref` 帶舊值（HEAD 被移動就拒絕重試），提交後只對自己的路徑重設共用 index；回報共用暫存區還剩幾個別人的檔。路徑可相對 agent 工作目錄或專案根。不跑 pre-commit hook
- **D2 peer 回覆逾時先看進展**：原本只看對方有沒有回訊息 → 對方任務已 completed 仍提醒「未回覆」。現在：自請求起對方有任務 completed → 改發告知「先 get_task 看交接」、不催；剛過去這一輪任務有更新或有輸出 → 不提醒再等一輪（最多 3 輪）；照常提醒時附對方未結任務（最多 5 筆）。讀任務板失敗一律照舊提醒
- **D3 任務編號 `external_id`**：`create_task`／`delegate_task`／`smart_delegate` 可帶專案 todo 編號；同編號已有進行中或已完成的任務 → 拒絕並指出是哪個任務（取消／拒絕／失敗後釋放）；`delegate_task` 撞號在派出前就擋。標題含 `N-4` 之類編號卻沒給 `external_id` → 回覆提醒改用參數。`list_tasks`／任務板摘要顯示編號
- 守門 `tests/test_dispatch_d1_d3.py`（24 項）；反證：D1 改用共用 index、D2 一律不看進展／視窗改用請求起點、D3 拿掉撞號檢查 → 各自紅（1／2／1／4）

## 2.2.1 (2026-11-13) —— skills 啟動檢查與 ark-skills-sync 內建、deploy 下載退路

> 設計：kiro-cli `docs/designs/skills-sync-architecture-design.md`；計畫 `docs/plans/2026-11-13-skills-self-service-update-plan.md` S3。
> skill 端：ark-agent-skills `ark-skills-sync` 3.0.2（r43；ark-skills-align 併入）。

- **內建 skill 新增 `ark-skills-sync`**（`DEFAULT_SKILLS` 12 個），**只部署給 manager／admin**（`KiroBackend.ROLE_SCOPED_BUNDLED`）；其餘內建照舊給每個 agent
- 🩹 **`skills.policy: once` 會補回空殼**：原本只看目錄在不在，只剩 `__pycache__`、缺 `SKILL.md` 的目錄永遠不會補（11-13 實測 kiro-bot 8 個 agent×10 個）；有 `SKILL.md` 的照舊不覆寫
- **啟動檢查 `skills_doctor`**：daemon 啟動 60 秒後背景跑**內建版** `skills_sync.py doctor`（不阻塞、不碰網路），結果寫 `state/skills-doctor.json`
  - 必要清單由套件依 team.yaml 推出：每個 instance 工作目錄＝內建 skills（依角色範圍）；`skills.policy: skip` 的部署不要求內建
  - 缺（MISSING）／壞（BROKEN：缺 SKILL.md）> 0 → `degraded` 加 `skills:missing=N,broken=M`（每次重算）；舊名殘留、落後、LOCAL 只進 health
  - 設定 `kiro_files.skills.doctor: off｜warn｜repair`（預設 warn）；repair 只從內建版補 MISSING／BROKEN，客製不碰。🔴 YAML 的裸字 `off` 會被解析成布林 → 已對應回 off
- **`/api/health.skills`**：沒宣告 v2 `defaults.skills` 的部署（＝全部）改呈現 doctor 結果（`status／checked_at／mode／summary`）；有宣告的照舊走 align_sync heartbeat
- **CLI `ark-agent-os skills …`**：參數原樣轉給內建 `skills_sync.py`（status／plan／update／install／remove／doctor／residue），`--root` 預設 team home；`doctor` 自動帶必要清單與內建目錄
- 🩹 `scripts/sync_default_skills.py`（build 前同步內建）改從上游 **`git archive HEAD`** 取：原本複製工作樹，會把上游 clone 裡別人未提交的 WIP 打包進套件（實測 ark-wiki-engine 2 檔）；環境變數同 skill 端（`ARK_SKILLS_UPSTREAM`，`ARK_AGENT_SKILLS_DIR` 為別名），沒設看 `~/kiro-cli/github/shared/ark-agent-skills`
- 測試：`tests/test_skills_doctor.py` 6 項＋`test_skills_deploy.py` 新增 3 項；反證：拿掉空殼判定／角色範圍 → 2 紅、不清舊 degraded／YAML off 不對應 → 2 紅

- **`deploy upgrade` 下載 wheel 的退路**（TODO P1；10-27 ninja／nana 升 1.13.5 踩過）：GitHub API 查 Release 失敗（匿名配額每小時 60 次用盡等）時，改用直接下載網址 `github.com/<repo>/releases/download/vX/<whl>`（不吃 API 配額、不帶 token 以免轉址洩漏），下載後照樣驗內容與版號；守門 `tests/test_deploy_fetch_fallback.py`（反證：退回舊碼 3 項紅）
- 新 agent 的 BRAIN.md 判準段同步 ark-agent-init 2.9.0（上游 `97215bf`：MEMORY.md 里程碑改「一句、20 行滾動窗口、每行 ≤ 160 字，先跑 `memory_check.py`」；長期拍板寫「🔒 常駐定案」）
- 錯誤訊息與版號守門的舊套件名改為 `ark-agent-os`（`site_server.py` 白名單提示、`test_doc_version_drift.py`）

## 2.2.0 (2026-11-13)

> **2.2.0**（Paddy 11-10 定：command 排程是新的 scheduler 類型，以 minor 區分）。spec `docs/specs/issues-1110-batch-spec.md` FR-014～018；計畫 `docs/plans/issues-1110-batch-plan.md` Phase 4；問題單 `docs/issues/2026-11-10-scheduler-command-job.md`

- **`ark-agent-os auth doctor`（及其他 `auth` 子指令）改讀部署的 `<home>/.env`**（`load_dotenv(override=False)`）：原本只看行程環境，systemd 外手動執行時誤報「帳號模式關閉」；守門 `tests/website/test_web_accounts_ops.py`
- **排程新增 `type: command`：直接跑專案根內的腳本，零 LLM**（原本排程只能交給 agent 或用固定 `_builtin:`；game 一天約 20 次 git／檔案統計都經 LLM）
  - 設定：`command`（字串陣列、不經 shell）、`cwd`、`timeout_seconds`（預設 60、上限 3600）、`env_pass`、`on_failure: notify|silent`、`notify_on_success`；`type` 不寫＝prompt，舊 `scheduler.yaml` 不用改
  - 安全：`command[0]` 與 `cwd` 必須在專案根內（PATH 上的 `git`／`python` 不收，請包成專案內腳本或用 `.venv/bin/python`）；環境變數預設只帶 PATH／HOME／語系等最小集合，`.env` 的 token 要 `env_pass` 明列；輸出只留末 4 KB 並遮蔽機密
  - 執行：`asyncio.create_subprocess_exec`（不阻塞事件迴圈）、自己一個 process group，逾時 SIGTERM→5 秒→SIGKILL（含孫進程）；上一輪未結束本輪跳過並留 log；不經 `_send`、不產生 session/prompt、不計入用量守門
  - 通知：失敗（exit≠0／逾時／啟動失敗）連續多次只在第一次私訊 owner，恢復時再一則；走 `DaemonAPI.notify_paddy`（與 failover 同出口），輸出已 HTML 跳脫
  - 觀測：`JOB_RUN` 加 `type=command;exit_code=…;output=…`；`jobs_snapshot` 加 `type`、`last_exit_code`、`consecutive_failures`
  - 驗證：設定不合法的 job 不註冊並進 `degraded config_invalid:`（每條附改法）；preflight 新增團隊層 `command_job:<name>`（P1）：腳本不存在／沒有執行權限／cwd 不存在
  - `init` 產生的 `scheduler.yaml` 附一段註解範例
  - 通知出口綁 `DaemonAPI`（`run_team` 設 `scheduler._api`）：實機發現 scheduler 原本找 `daemon.api`（不存在）→ 通知只進 log；**既有的 preflight 報告私訊也因此一直沒送出**，一併修好
  - 只保證 Linux／WSL（Windows 未驗證，OQ-004）；daemon 重啟會中斷執行中的腳本（OQ-003）
  - 守門 `tests/test_scheduler_command.py`（26 項）；反證：不分流／每次都通知／繼承全部環境變數各自紅

## 2.1.21 (2026-11-12)

- **重啟時任務板派工不再遺失**（2026-11-12 TG 跨重啟實測：宮城派 A 給櫻木做到一半、B 依賴 A；重啟 paddy 後 A 永遠 pending、B 永遠 blocked，只留一行 info log）
  - `persist_for_restart` 原本只重送「使用者來源」的在途訊息，agent 間派工一律丟棄。現在在途訊息若是任務板派工（含「任務編號 `ID`」）且任務仍是 pending／in_progress／input_required，就存進 overflow 重送**一次**（新前綴 `TASK_REDELIVER_PREFIX`：請 agent 先 `get_task` 確認狀態，已完成就不重做；不叫它告訴使用者）；其他 agent 間訊息照舊不重送
  - 延後啟動（`auto_start: false`）的 instance 開機時若有待重送訊息 → 立即喚醒。原本 STOPPED 的 instance 沒有 queue worker，連使用者訊息的重送也要等下一則新訊息才會觸發
  - 崩潰重送路徑同樣認得任務重送前綴（不無限重試）
  - 守門 `tests/test_task_redeliver_on_restart.py`；反證：拿掉任一修正各自紅

## 2.1.20 (2026-11-12)

> agent-os-alignment Phase 2（計畫 `docs/plans/agent-os-alignment-plan.md`；報告 F-1）

- **Agent 身分驗證 `agent_identity`（預設 warn：只記錄、不改行為）**（agent-os-alignment Phase 2；報告 F-1：`/api/send` 的 `source` 取自請求本文、全 daemon 共用一個 token → worker 填 admin 的名字就能繞過派工限制）
  - 新模組 `agent_identity.py`：daemon 啟動每個 instance 時發一個只在記憶體的 token，經**子進程環境變數** `ARK_TEAM_API_TOKEN` 交給它的 team MCP（不寫進 `mcp.json`：部分部署把它納入版控）；ACP 的 `mcpServers` 也在記憶體帶上
  - 寫入請求依 token 反查呼叫者：instance token＝agent、共用 token＝system；`/api/send` 的 `source` 與 token 身分不一致 → `warn` 記錄、`enforce` 改用 token 身分；共用 token 以某個 agent 名義送 → `enforce` 拒絕（`web:`／`scheduler`／`<instance>@ide` 不受影響）；agent 以別人名義 `/api/reply` → `enforce` 拒絕
  - `/api/health.agent_identity`：`mode`、`mismatches`、`last_mismatch`（只記名稱）、`agent_calls`（>0 代表 token 有送到 MCP）、`active`（`api_auth: off` 時不驗）
  - 設定 `agent_identity: off|warn|enforce`（頂層，環境變數 `ARK_TEAM_AGENT_IDENTITY` 優先）；非法值照 warn 執行並進 `degraded config_invalid:`（比照 `api_auth`）
  - **切 enforce 的判準**（OQ-101）：各部署跑滿 24 小時 `mismatches == 0` 後，由部署擁有者手動改設定
  - 新端點 `POST /api/tasks/dispatch`：依賴解開與驗收任務改由 daemon 讀任務板（pending、依賴都完成）後以**建任務者**名義代派 —— 原本 worker 的 MCP 直接以 leader 名義送，正是要擋的冒充
  - ⚠ 保證範圍：同一 OS 使用者下沒有 sandbox 時，惡意 agent 仍可讀其他進程的環境或 `state/api_token`；本版擋「填錯名字」與「順手冒用」並留紀錄，完整保證要等 sandbox（Phase 6）
  - 未做：跨隊 `ga:` 轉發仍送原 `source`（本機部署未使用；enforce 下若與接收端 instance 同名會被拒，FR-106 延後）
  - 守門 `tests/test_agent_identity.py`；反證：拿掉比對／回覆檢查／子進程 env 各自紅（5 項）

## 2.1.19 (2026-11-12)

> 以 main 為基底（含 2.1.18 的用量守門）。agent-os-alignment Phase 1＋4；Phase 2（agent 身分）另發 2.1.20。
>
> agent-os-alignment Phase 1（計畫 `docs/plans/agent-os-alignment-plan.md`；依據報告 `docs/reports/review/2026-11-12-agent-os-standard-vs-ark-agent-os.md` F-3、F-7、F-10）

- **`smart_delegate` 不再回報假完成**：原本讀 `/api/send` 回應裡不存在的 `response` 鍵 → 每個任務的「產出」都是字串 `"sent"`，router 據此回「✅ task-xxx 完成」；設了 `loop_back` 時驗收者的回覆也只是 `"sent"` → 判不通過 → FeedbackLoop 對執行者連發「請修正」；`depends_on` 回「已排入佇列」但 router 每次呼叫新建、依賴永遠不會解開
  - 改為：自動選 worker（沿用 `AgentDiscovery`）→ 任務板建任務 → 派出一則訊息，回傳「📤 已派給 X，尚未完成」＋任務編號；完成與否看任務板
  - `loop_back` 只寫進派工訊息（請執行者做完交給誰驗收），不再自動送驗收或修正要求
  - 帶 `depends_on` 直接回錯誤並給改法（可跨呼叫的依賴在 Phase 4 以任務板重做）
  - 工具說明同步改寫（不再寫「DAG 依賴管理＋失敗自動修復」）
  - 守門 `tests/test_smart_delegate_honest.py`：回傳不含完成／通過、有 loop_back 也只送一則、AST 確認不讀 `response` 鍵；反證：還原舊版 6 項全紅
- **MCP `wiki_ingest` 入庫前過消毒關卡**：原本這條路直接寫 wiki，同一份帶提示注入的素材經 ark-wiki-engine 腳本會被隔離、經 MCP 卻入庫（OWASP ASI06）
  - 用套件內 ark-wiki-engine 的同一份 `wiki_guard`（規則單一來源）；命中時移到 `raw/_quarantine/`＋隔離報告、log 記 `quarantine`、回傳命中規則與處置方式
  - 關卡載入失敗時拒絕入庫（不靜默跳過）
  - 頁面加 `trust: deterministic`（全文原樣搬運）；`log.md` 改 ark-wiki-engine 欄位 `date | op | page | trust | by | note`
  - 不改呼叫整支 `wiki_ingest.py`：那支產「骨架待 LLM 填」，這條路要保留全文（1.13.1）
  - 守門 `tests/test_mcp_wiki_ingest_guard.py`；反證：關卡換成永遠放行時注入素材進 wiki
- **任務狀態機＋可跨重啟的 `smart_delegate`**（agent-os-alignment Phase 4；報告 F-3、F-8）
  - 新模組 `task_states.py`：狀態集合、轉移表、終態、圖示、A2A 1.0 對映的單一來源；新增 `input_required`（等人或上游回答）、`canceled`、`rejected`
  - `TaskBoard.update_status` 套轉移表：終態（completed／failed／canceled／rejected）不能再改，錯誤訊息列出可改成什麼；同狀態允許（追加備註、改派）；不認得的舊狀態只能取消；pending 可直接 completed／failed（短任務常不經 in_progress）
  - `create_task` 有未完成依賴 → 建成 `blocked`（原本一律 pending，依賴等於沒作用）；依賴編號不存在 → 拒絕並請先查 list_tasks（原本永遠不會解開又沒有錯誤）
  - 依賴解開後**自動派出**：原本 `_check_unblock` 只把 blocked 改 pending，沒有任何程式派工。現在 `update_task(completed)` 對解開的任務以建任務者的名義送出派工，失敗也講出來
  - `smart_delegate` 改以任務板為唯一來源：`depends_on` 有效（等依賴時回「🔒 尚未派出」）、`loop_back` 存成任務的驗收者，完成時自動建驗收任務並附執行者的交接摘要與驗證方式；`rejected` 也要 summary
  - 移除只被舊 `smart_delegate` 用到的 `a2a_router.py`、`a2a_graph.py`、`a2a_feedback.py`（`a2a_discovery` 選 agent 保留）
  - 舊值相容：`done` 讀成 completed、`cancelled` 讀成 canceled（實測 paddy 8 筆 `done`、ninja `done`／`cancelled`）；`archived` 等未知值保留原值、不進進行中清單、只能取消
  - 優先序對映修正：`priority: 1` 原對到任務板不存在的 `urgent` → 改 `critical`
  - 連動：MCP 工具 schema、`/tasks` 摘要與匯出、網站看板與 PATCH（非法轉移回 409）、dashboard 統計、任務板圖片腳本都改讀 `task_states`
  - 守門 `tests/test_task_states.py`、`tests/test_smart_delegate_durable.py`；反證：拿掉轉移檢查與更新後連動，9 項紅
- **移除從未被 import 的 `audit_logger.py`、`event_bus.py`**（AST 掃 src／tests／scripts 零引用；實際稽核走 `event_log.py`）。`model_failover` 已有 `degraded` 標示未實作，不另改

## 2.1.18 (2026-11-12)

- **用量守門 `usage_guard`：同時算成本（USD）與呼叫次數，兩者皆可告警與暫停**（kiro-bot 雲端維運 11-10 提；問題單 `docs/issues/2026-11-10-usage-guard-cost-and-requests.md`；規格 `docs/specs/issues-1110-batch-spec.md` FR-006～013）。原本只靠 agent 自報 USD，雲端三隊整天 $0，額度用完時全隊靜默
  - 設定頂層改 `usage_guard`（`cost_guard` 仍可用，並存時 `usage_guard` 優先並記 warning）；巢狀 `cost`／`requests`（`daily_limit`、`warn_at_percentage`、`action_on_limit: none|warn_only|pause`、`per_instance_limits`、`count_failed` 預設 true）／`exempt`／`notify`。**舊設定不改行為不變**
  - daemon 自動計次：**真正送出 prompt 時**才 +1（`_queue_worker` 兩處投遞；存 overflow／過期／取消不計、重播計 1 次），`send_input` 例外另記 `failed_requests`；入口擋下記 `rejected`
  - 達限且 `pause`：新訊息不入隊；**使用者會收到固定提示**（TG 私訊、指令路由、web `/api/chat/send` 帶 `notice`），不再靜默或誤說「離線」；`exempt` 照計次但不被擋；進行中的一輪跑完不強殺
  - 各維度各自判斷 `action_on_limit`；上限為 0 的維度＝不限制（當天殘留的暫停旗標不再生效）
  - 告警（warn 80%／達限／恢復）走 `DaemonAPI.notify_paddy`，同事件每日一次；日界線自動恢復，`POST /api/costs/resume` 手動恢復
  - `/api/health.usage`、`/api/costs` 加次數欄位；日報附當日次數
  - SQLite `spends` 加欄位（冪等 migration，舊資料為 0）
  - 守門 7 支（設定、CostGuard、閘門、API、相容反證、入口出口 AST、使用者提示）；paddy 實機：web 與 TG 私訊達限各只回一則提示、owner 告警送達、上限調回 0 後閘門與 health 一致放行
  - ⚠ 未做：團隊總量上限；web 前端是否顯示 `notice` 未驗證；次數只是 Kiro credit 的代理指標

## 2.1.17 (2026-11-10)

- **preflight `exit_liveness` 把 P2P 政策拒絕當送出失敗**（雲端 game-team 11-10：worker 間 P2P 超輪 403 共 27 次，重啟後 3 個 P0 誤報；問題單 `docs/issues/2026-11-10-preflight-exit-liveness-p2p-policy-false-p0.md`）：`tool_calls.log` 新增 `✗policy`（`/api/send` 403、`allowed_targets` 拒絕），`exit_liveness` 不計它；真失敗（非 403、連線錯誤）仍 `✗`→P0；舊 log 的 `✗` 照舊視為真失敗
  - 工具回傳改「發送被擋（政策）／委派被擋（政策）: <daemon 的說明>」—— agent 直接看到升級路徑，不再是一整包 dict
  - 新 P2 探針 `p2p_blocked_rate`：1 小時內被擋 ≥ 5 次 → 提示 worker 間討論過多（每輪都是一次 LLM 回合）；P2 不進 `degraded`、不單獨通報
  - 守門 `TestPolicyRejection`（AC-1～4）、`TestPolicyMark`；反證：拿掉 preflight／team_mcp 的分類各自紅
  - ⚠ 升級前已寫入的舊 `✗`（實為政策拒絕）仍視為真失敗 —— 誤報殘留到該 instance 下一次成功送出，或滿 24 小時判陳舊才消失；`POST /api/preflight/run` 清不掉

## 2.1.16 (2026-11-10)

- **secret_scan 誤報**（AIPC 11-10 回報；問題單 `docs/issues/2026-11-10-secret-scan-false-positives.md`）：`sk` 規則加左邊界（`task-closeout`、`risk-tier` 尾端的 `sk-` 不再命中）；`assign` 值不以 `` $ ` \ ( * < `` 開頭（`TOKEN=$(grep …)`、`token = <your-token>`、`***masked***` 不再命中）。真樣式（`sk-…`、`sk-ant-…`、`ghp_…`、`password=…`）仍命中
  - `secret_audit` 的 P0 訊息講明 ack 檔在**專案根** `state/secret_audit_ack.json`（寫到 `agents/<x>/state/` 不會生效）
  - `redaction-vectors.yaml` 補 6 負例、3 正例；新守門 `tests/test_secret_scan_false_positives.py` 直接對 `ark_agent_os.secret_scan` 跑全部向量（既有 parity 測試 27 條跳過，不能當證據）。反證：拿掉左邊界、拿掉 assign 排除、拿掉 P0 提示各自紅

- **`/publish` 確認卡與套件預設改成實際行為**（Paddy 11-10）：卡片原寫「管理 agent 會更新 MEMORY.md / README.md」—— 本機部署根目錄都沒有 MEMORY.md（記憶導覽在 `.kiro/steering/`），team 版也不派 agent 改寫。改列實際發布的 `README.md`、`TODO.md`（或 `docs/TODO.md`）、`memory/daily/`
  - 白名單加 `TODO.md`、`docs/TODO.md`；新增 `PUBLISH_DEFAULT_FILES`（/publish 預設帶的檔，不含 MEMORY.md；MEMORY.md 仍在白名單只為相容直接呼叫 `publish_repo` 的舊呼叫端）
  - 預設 commit 訊息單一來源：確認卡原顯示「由管理 agent 產生」、實際 commit 卻用另一句寫死字串 → 改成 `cmd.publish.default_message`＝實際 commit 訊息（`chore: 發布收尾更新（memory/daily + readme + todo）`）
  - 守門：確認卡列的檔＝`PUBLISH_DEFAULT_FILES`、不含 MEMORY.md；預設訊息兩處同源（反證各自紅）
  - 部署端 `messages.yaml` 是全註解範本、無覆寫 → 升版即生效；範本註解裡的舊文字不影響行為
- **failover 額度告警送不出去**（hoyeah 2.1.15 實錄：`'Daemon' object has no attribute 'notify_paddy'`）：`FailoverGuard` 綁的是 `Daemon`，`notify_paddy` 只在 `DaemonAPI` → 每次額度用完的 TG 告警都失敗、只留 log。改在 `run_team` 建好 DaemonAPI 後改綁（比照 decision_mgr）。原測試用自帶 `notify_paddy` 的假 daemon 所以一直綠 → 新守門檢查真實類別形狀＋實際綁定（反證紅）。問題單 `docs/issues/2026-11-10-failover-notify-paddy-wrong-object.md`

## 2.1.15 (2026-11-09)

> 原本要以 2.1.14 發（hotfix），但網站帳號已先以 2.1.14 發布（我方未先在遠端佔號而撞號）→ 改發 2.1.15，以 main 為基底（含 2.1.14 帳號功能，預設關閉）

- **TG `/status` 每位成員附設定**（Paddy 11-09：「不要只有現在的狀態，要附上設定狀態像模型資訊」）：改成每層一個標題、成員逐行 —— `狀態圖示 代號　後端·模型（·推理強度）　啟動方式`，例 `🟢 👨‍💻 Paddy　claude·opus　常駐`、`💤 赤木　claude·sonnet　待機·閒置 30 分關`。原本每層成員擠一行只有狀態圖示，待命成員只剩名字清單
  - 模型與後端用 `get_status` 的實際值（backend_sets 套用後）；沒在跑的成員退回設定值；後端名依前綴縮寫（`claude-code`／`claude-acp` → claude、`kiro-cli`／`kiro-acp` → kiro）
  - 啟動方式：常駐／待機（`auto_start: false`）／待機·閒置 N 分關／開機起·閒置 N 分關／開機起（`persistent: false`＋不回收）
  - 不在 primary 後端組時：頂部加「🔀 後端組 X（回切指令）」，被覆寫的成員標 `↪X`；在 primary 組不標（primary 就是正式設定）
- 啟動橫幅不變（仍為精簡版）；訊息目錄新增 `cmd.status.layer／agent／mode_*／model_default／mark_set／backend_set`，移除 `cmd.status.group／group_cont／standby`（無部署覆寫）

## 2.1.14 (2026-11-09)

> **網站帳號**：信箱＋密碼註冊登入、Google 登入、三級角色（viewer／operator／owner）、owner 存取權限審批頁。
> 移植自 nana 先行版（2026-11-06 上線）；計畫 `docs/plans/ark-os-web-accounts-port-plan.md`，規格／設計 `ark-os-google-login-*`。
> 版號：Paddy 11-09 拍板沿 2.1.x、不跳 minor（原訂 2.2.0 作廢）。
> **預設關閉**：沒設 `AUTH_ACCOUNTS`／`web.auth.accounts` 的部署，登入行為與 2.1.x 完全相同。

- **開啟方式**：`.env` 設 `AUTH_ACCOUNTS=1`、`AUTH_OWNERS=<你的信箱>`（或 team.yaml `web.auth.accounts／owners`），重啟後用該信箱註冊即成為 owner。使用指南 `docs/guides/website-accounts.md`
- **註冊申請 → owner 審批**：未列名者註冊後進等待頁，owner 在後台「存取權限」（`/app/access`）核准並指定角色，申請人**自動登入**（簽章 cookie，不必再輸密碼）；新申請經 daemon 的 TG 通知 owner
- **三級角色**：viewer 只看；operator 可對話、上傳、操作；owner 另可管權限、系統、排程。每個請求重讀帳號 —— 停用、改角色下一個請求生效
- **安全**：密碼 scrypt、5 次失敗鎖 15 分鐘；所有寫入 CSRF double-submit（頁面自動帶 header）；公開唯讀（`CONSOLE_PUBLIC_READ`）不含 owner 頁；最後一位 owner 不能降權；team.yaml `web.auth.users` 鎖定名單網頁不可改
- **Google 登入**（選配）：`pip install 'ark-agent-os[google]'`＋`GOOGLE_CLIENT_ID／SECRET`；OIDC 授權碼＋PKCE、nonce、信箱已驗證、帳號 sub 綁定。redirect URI 非 localhost 需 HTTPS 正式網域
- **CLI** `ark-agent-os auth doctor／users／approve／deny／role／disable／enable／revoke／break-glass`：break-glass 產生 15 分鐘、單次的緊急登入連結，使用時通知所有 owner
- **health** 新增 `auth`（mode、帳號數、待審數、owner 數、30 天 break-glass 次數；不含個資）
- **自建網站**：`from ark_agent_os.website.auth import mount_auth`；同名頁面範本優先用自建網站的，只掛 auth 路由
- session 表加 `email` 欄（舊庫自動遷移）；系統頁版本卡改顯示 ark-agent-os
- 修 `test_web_migrate_dryrun_runs`：改用暫存 home（9a3c860 封存 apps/team-website 後失效）
- 測試：帳號 45 項（Phase 1 18、Phase 2 16、Phase 3 11），反證 11 項各自紅

## 2.1.13 (2026-11-09)

> 由 v2.1.12 tag 開 hotfix 分支發佈：main 上另一個 session 的網站帳號功能（Phase 0+1，計畫 2.2.0）**不在本版**。依據：`docs/reports/review/2026-11-09-ark-agent-os-architecture-review.md` F-3、F-7

- **instance 沒註冊時講清楚原因**（F-3）：`auto_start: false`＋`persistent: true` 原本派工只報 `not defined in team.yaml`（明明有定義）→ 改報「這是本體工作區語意、要首次派工才啟動請改 `persistent: false`」，**開機時就警告**，不等派工失敗（2026-11-06 paddy 宮城 40 秒派不到）
- **agent 自我重啟防護**（F-3）：systemd 底下，daemon 在 agent 子程序 PATH 前置 `systemctl` 包裝（`state/agent-bin/systemctl`）—— `restart` 自己的服務改送 SIGTERM 給 daemon（systemd `Restart=always` 拉起）；`stop`／`kill` 自己的服務拒絕；其他指令原樣交給真的 systemctl。原本 agent 自我重啟會在停機時殺掉自己的 systemctl，服務停在 inactive（2026-11-06 wukong 31 分鐘）
- **`POST /api/preflight/run`**（F-7）：重跑 preflight 並更新 `degraded`，不必重啟；secret_audit 的提示改成「ack 查證過的命中後呼叫此 API」（原本 ack 完 health 仍紅，只能重啟，2026-11-09 kiro-bot）

## 2.1.12 (2026-11-09)

- **reply_file 的 TG 上傳錯誤不再變成 500**（11-09 paddy ai-dev 新聞日報：`httpx.ReadTimeout` 直接拋成 ASGI exception，agent 只看到呼叫失敗、可能重送）：
  - 送檔（document／photo）改帶 `FILE_SEND_TIMEOUTS`（read／write 60 秒；PTB 預設 read 只有 5 秒，上傳 HTML 報告常在 TG 處理中就逾時）
  - API 統一攔截：逾時回 `{"ok": false, "maybe_delivered": true}` 並明說「可能已送達、別立刻重送」；其他 TG 網路錯誤回 `ok: false`＋原因；白名單外副檔名回訊息（不再 500）
  - 守門：掃全套件，每個 `bot.send_document／send_photo` 都要帶 `FILE_SEND_TIMEOUTS`（掃到少於 4 處就紅，防範圍掃錯）

## 2.1.11 (2026-11-06)

> 原本標 2.1.10，但另一個 session 已先以 2.1.10 發布（辦公室 hang／error 亮燈）→ 改發 2.1.11，內容不變


- **修 TG 回覆後備出口的 `<b>` 被跳脫**（2.1.2～2.1.9）：agent 沒有 topic／私訊出口時（例如 paddy 的 admin），reply 改送 admin 私訊並加代號前綴（`dispatch.reply_no_exit`）—— 這條把整段內文 `_html_escape`，「⏰ <b>狀態更新</b>」照樣顯示字面標籤（11-06 17:00 paddy 赤木）。改走 `_md_to_html`（escape-first＋只還原成對 b／i／u／s／code）。2.1.2 修內文、2.1.7 修標題行，這條兩次都漏
- 守門 `test_no_tg_exit_escapes_agent_text_wholesale`：掃整個 `api.py`，agent 文字（text／req.text／body）傳進 TG 範本不得用 `_html_escape`；並檢查 `_md_to_html` 出口數量，掃到 0 就紅（防「範圍掃錯」）

## 2.1.10 (2026-11-06)

- **辦公室：hang／error 也會亮 error**（nana 回饋，`docs/issues/2026-11-06-pixel-office-p1-review-vs-2.1.8.md` R-4 補遺）：2.1.9 只有 status 變 crashed 才亮，hang 偵測、預算超限、設定錯誤、重複失敗等只寫 event_log 的錯誤，辦公室看不到。新增 `event_log.add_listener`（`record()` 寫入後、在事件迴圈上呼叫；listener 例外吞掉），daemon 登記 `ActivityHub.on_event`：hang／error／crash → `last_error`（error 顯示 30 秒）。未知 instance（排程、系統）不建假 agent
- 測試：`tests/ark_agent_os/test_activity_error_events.py` 6 項；反證：拿掉 listener 通知／daemon 登記／instance 檢查各自紅

## 2.1.9 (2026-11-06)

- **Pixel Office P1 審查修正**（nana 回饋 `docs/issues/2026-11-06-pixel-office-p1-review-vs-2.1.8.md`；設計 `docs/designs/acp-tool-events-design.md` §7）：
  - **R-3 狀態不回落**：TTL 回落原本只在 SSE 佇列閒置 15 秒時 tick → 只要有一個 agent 持續出事件，其他 agent 的 writing／thinking／error 永遠不回到 idle。改成 ActivityHub 自帶 ticker（每 2 秒；第一個訂閱者啟動、沒人訂閱自動結束）
  - **R-4 回覆中／思考／context／權限從沒出現過**：`process_acp` 把 `agent_message_chunk`→writing、`agent_thought_chunk`→thinking（同一 agent 每秒最多推一次）、`usage_update` 的 used/size→`context_pct`、`session/request_permission`→`permission`（送出拒絕後清空）接到 Hub
  - **R-10 慢訂閱者默默漏轉換**：佇列溢出改送 `event: resync`；契約：前端收到就重抓 `GET /api/v1/activity`（`static/pixel/stream.js` 已實作）
- **tailer 閒置成本歸零**（問題單 T-1／T-2／T-5）：目錄 mtime 沒變就只 stat 活躍集合（最近 `ARK_KIRO_TAIL_MAX_AGE_DAYS`＝7 天有變動），每 60 秒定期全掃接住舊 session 續寫；3000 個舊檔閒置每輪 24ms → 0.0ms。全隊 claude-code 時 daemon 不啟動 tailer（log 說明原因）
- **rate_limit 改看結構化錯誤**（問題單 A-1）：ACP instance 的錯誤偵測只掃 JSON-RPC 錯誤回應與 stdout 非 JSON 行（stderr），不再掃 agent 自己的文字 —— 連「Error: rate limit reached」這種像錯誤的敘述也不會誤判；真正的 `API Error: 429 … rate_limit_error` 照樣判出。kiro PTY 沒有結構化來源，維持 2.1.7 收緊後的比對

## 2.1.8 (2026-11-06)

- **session tailer 輪詢成本**（問題單 `docs/issues/2026-11-06-session-tailer-full-scan-cpu.md` T-3／T-4）：3000 個未變動的舊檔，每輪 CPU 88ms → 30ms（profile：主因是每檔建 `Path` 再 `str()` 當快取鍵，不是 stat）—— 改用 `os.scandir` 回傳字串路徑＋一次 stat、不排序，只有變動的檔才建 `Path`；輪詢間隔改由 `ARK_KIRO_TAIL_POLL_S` 設定，預設 1 → **3 秒**（下限 0.2）。合計閒置 CPU 約降為原本 1/9。尚未做 T-1／T-2（目錄 mtime＋只追活躍檔，閒置趨近 0）與 T-5
- **啟動 log 不再誤報人格被換成範本**（kiro-bot 回報）：`Using SOUL.md template …`、`Generated agent JSON dynamically …` 原本在判斷 policy 前就印 info —— `once` 且檔案已存在時根本不寫，卻像 manager 人格被覆寫。改成：挑範本印 debug；真的寫檔才印 info 並帶來源（`Wrote SOUL.md: …（來源 …）`）；已存在印 debug「已存在（policy=once），保留」

## 2.1.7 (2026-11-06)

> Pixel Office 移植計畫 P3～P5（計畫 paddy-bot `docs/plans/2026-11-05-pixel-office-port-plan.md`；前端來自 nana `apps/team-website`）。**預設關閉**：`PIXEL_OFFICE=1` 才出現。

- **像素辦公室**（`PIXEL_OFFICE=1`）：後台首頁 `/app` 改成辦公室，每個 agent 依 role 入座（指揮中心／戰情室／研發艙／待命艙），即時顯示讀檔、寫檔、跑指令、委派、等待；點角色或名牌開右側對話抽屜（沿用 `/api/v1/chat/*`）。總覽移到 `/app/dashboard`，側邊欄多「辦公室」。旗標關閉時 `/app`、選單、路由與 2.1.6 相同
- 網站 `GET /api/v1/activity`、`/api/v1/activity/stream` 轉發 daemon 的 ActivityHub（2.1.4）；登入規則同其他監控 API；未登入（`CONSOLE_PUBLIC_READ=1`）帶 `public=1` 由 daemon 遮蔽工具細節；daemon 不在時回 `ok: false`／SSE `offline`，前端顯示離線並自動重連
- **team.yaml `avatar`**（instance 選填）：`palette`（0–5，衣服顏色）、`area`（佈局區域 id，優先於 role 分區）、`sprite`（目前只有 `builtin:chibi`）。不合法的值不擋啟動，丟掉該欄位並寫 warning 說可用值；activity 快照多 `avatar`
- **佈局覆寫**：部署端 `web/pixel/layouts/office.json`（`ark.pixel_layout.v1`）優先於內建佈局，經 `GET /pixel/layout.json` 提供；格式不合法改用內建並寫 warning
- **後台 Agents＋對話合一頁**（`PIXEL_OFFICE=1`，移植 nana 9a46351）：`/app/agents` 左欄成員名冊、右側對話；`/chat`、`/chat/<agent>`、`/app/chat*` 轉到 `/app/agents?a=&c=`；主選單拿掉「對話」。對話主體抽成 `_chat_app.html`（`/chat` 與後台共用，保留 2.1.5 的 artifact 卡與 `fmtMsg`）。旗標關閉時 `/chat` 獨立頁、`/app/agents` 表格照舊
- **辦公室抽屜檔案卡**改讀 2.1.5 的 artifact 訊息（`kind: file／report`；開啟走簽章連結、下載走 ID）。原本沿用 nana 的路徑解析 `/api/v1/chat/artifacts/resolve`（套件沒有）→ 卡片不出現、artifact 訊息顯示成原始 JSON
- favicon；端到端測試 `tests/website/e2e/`（需 playwright＋`OFFICE_URL`，否則 skip）
- **修 TG 標題行的 `<b>` 被跳脫**（2.1.2～2.1.6）：回覆第一行 ≤ 30 字會當標題加粗，這行直接跳脫、沒走 2.1.2 的還原 → 「⏰ <b>狀態更新</b>」寫在第一行照樣顯示字面標籤（11-06 paddy 維運管家）。2.1.2 的測試只驗 `_md_to_html`，沒驗實際送出的 `_format_reply_html`
- **rate_limit 誤判**（問題單 `docs/issues/2026-11-06-rate-limit-false-positive-on-agent-narration.md` A-2～A-4）：只認錯誤句型（`rate_limit_error`、`API Error: 429`、`429 … Too Many Requests`、`ThrottlingException`、行首 `Error:` 的 rate limit…），agent 敘述裡的 throttled／rate limiting 不再觸發冷卻與告警；告警建議依後端（claude-code：共用帳號額度、換 model 無效；其他：換輕量 model）
- **`deploy doctor` FR-036 不再誤報專案根 manager 的 `.mcp.json`**（同一問題單 A-5～A-7）：team server 的 `--instance`／`--role` 與該 instance 一致 → 不算衝突（新舊模組名都認）；身分不一致、沒有 team server 或讀不了照報。專案根（有 team.yaml）的訊息改成「讓身分一致或移除」，不再建議搬到 `agents/{name}/`。nana 實機設定驗證：0 筆
- 尚未包含：rate_limit 改用 ACP 結構化錯誤（問題單 A-1）、自訂 PNG 角色（FR-F4）、在辦公室核可授權（FR-E；daemon 的 ACP 目前收到 permission 一律直接回應，沒有待決佇列）、手機版版面

## 2.1.6 (2026-11-06)

> 原本標 2.1.5，但另一個 session 已先以 2.1.5 發布 Pixel Office P2（版號撞到）→ 改發 2.1.6，內容不變

- **使用者訊息的來源標頭**：daemon 轉給 agent 的使用者訊息，第一行一律是 `[來源：TG 私訊 · 名稱]`／`[來源：TG 群組 · #topic · 名稱]`／`[來源：web · 名稱]`（網站舊前綴 `[web · 名稱]` 由 daemon 正規化，nana 自有網站同樣適用）。原本 TG 只送原文，agent 分不出 TG 與 IDE（nana 小娜依來源判斷的規則永遠判成 IDE、只能靠補送）
- **修 `backend switch`／`status` 實機不能用**（2.1.1～2.1.4）：`/api/instances` 實際回 `{name: {...}}`，原本當 list 解析 → switch 寫檔前就 TypeError、status 全是 `?`；測試的假 API 改用實機形狀。讀不到狀態時改成顯示警告（原本默默吞掉）
- **TEAM.md 統一回覆規則**：「開頭有 `[來源：…]` → 一律呼叫 reply()；沒有 → IDE 直接對話，不要呼叫 reply()」—— 各部署不必再在 CLAUDE.md 自己寫

## 2.1.5 (2026-11-06)

> Pixel Office 移植計畫 P2（設計 paddy-bot `docs/designs/web-channel-artifacts-design.md`、問題單 `docs/issues/2026-11-05-web-reply-one-shot-followups-to-telegram.md`、`docs/issues/2026-11-05-reply-file-ignores-web-source.md`）。

- **web 一級通道**：網頁發問後，agent 同回合第二則以後的 `reply()`、派工鏈的延遲回報都回同一個網頁對話（原本第一則之後跑去 TG）。解綁條件：之後收到 TG／排程訊息、閒置超過 `communication.web_channel_ttl_s`（預設 1800；`0`＝2.1.4 一次性行為）、網頁關閉對話。turn 結束補發只在本回合沒 `reply()` 時發生
- `GET /api/web-reply/<conv>` 多回 `open`；`/api/health` 多 `web_sources`（instance → conv／age／回覆數）；日誌 `🌐 WEB REPLY #n`
- **網站續收**：`chat_relay` 第一批之後背景續收到 `open: false`；發問前不再 `DELETE` 佇列（會清掉未讀續報），改成先寫進對話。舊 daemon 沒有 `open` → 行為同 2.1.4
- **網頁傳檔（artifact）**：網頁對話中 `reply_file` 不送 TG，登記到 `state/artifacts.db`（白名單沿用 reply_file、resolve 後封閉檢查、sha256）並投 `kind: file` 訊息。新 API：`GET /api/artifacts/<id>`、`/download`、`/raw`、`POST /api/artifacts/<id>/link`（10 分鐘 HMAC 簽章）、`GET /r/<id>`（`Content-Security-Policy: sandbox allow-scripts allow-popups`，無 allow-same-origin）；過期 403、原檔刪除或被換 410。網站轉發 `/api/v1/chat/artifacts/*`、`/chat/r/<id>`（只限自己的對話），chat 顯示檔案卡（開啟／下載）
- **長答覆報告回網頁**：web 來源的長答覆達 `report.min_chars` → MD＋HTML 登記成 artifact，投 `kind: report` 報告卡（不需要 TG）

- **網頁對話顯示 TG HTML**：agent 回覆直接寫的 `<b>…</b>`（如維運日報）在網站 chat 泡泡顯示成字面標籤 → 改用 `fmtMsg()`：先全體跳脫，只還原同一行、成對、無屬性的 b／i／u／s／code（與 2.1.2 TG 端同規則）；對話串預覽去標籤

## 2.1.4 (2026-11-05)

> Pixel Office 移植計畫 P1（設計 paddy-bot `docs/designs/acp-tool-events-design.md`、問題單 `docs/issues/2026-11-05-acp-structured-tool-events-for-activity.md`）。

- **ACP 結構化工具事件**：`process_acp` 把 `tool_call`／`tool_call_update`／kiro `tool_call_chunk`（`session/update` 與 `_kiro.dev/session/update` 兩條通道）送成 `ToolEvent`（call_id、kind、title、status、遮罩過的 detail）；渲染行與 `_output_count`、補送、白名單行為不變
- 渲染行不再出現 `[acp] tool ?`：沒標題的 update 用同 call_id 第一次的標題
- **ActivityHub**（daemon）：每個 agent「正在做什麼」（讀檔／寫檔／跑指令／委派／思考），狀態判斷沿用 nana 先行版的純函式
- 新 API：`GET /api/v1/activity`（快照，`ark.agent_activity.v1`）、`GET /api/v1/activity/stream`（SSE，先快照後增量、15 秒 keepalive、`Last-Event-ID`）；`?public=1` 套 `redact_public`
- 網站／Pixel Office 不再需要每 2 秒輪詢 output（前端改用此 API 在 P3）

## 2.1.3 (2026-11-05)

- **角色分 4 層**（Paddy 定）：`/status`、啟動橫幅、`/help` 統一為 👑 指揮（manager）→ 🛠 維運（admin）→ 📋 專案（leader）→ ⚙️ 執行（worker）；沒成員的層不顯示。原本 admin 與 manager 併在「指揮」、`/help` 只分兩層。層名與圖示走訊息目錄（`cmd.status.label_*`／`icon_*`），可用 `messages.yaml` 改
- `.ark` 佈局：`.claude/skills` 是自備的技能目錄時不標 `adapter_degraded`（paddy 試點前發現）

## 2.1.2 (2026-11-05)

> **`.ark` 工具中立佈局 M1～M3**（計畫 paddy-bot `docs/plans/ark-workspace-layout-os-plan.md`，R-1～R-12 定案）：`.ark` 是真相、`.kiro`／`.claude` 是投影、`AGENTS.md` 是大門。**既有 `.kiro` 佈局行為不變**（backend 產出逐字快照比對）。本版先支援 Claude；kiro 轉接器在之後的 2.1.x。

### M1 路徑解析（行為不變）
- `ArkWorkspace`：判定 `ark`（有 `.ark/ark.yaml`）／`legacy_kiro`，各層路徑唯一入口；套件 77 處寫死的 `.kiro` 全部改經它，守門：再寫死就紅
- `team.yaml ark_files`（`kiro_files` 為別名）；`/api/health.workspace_layout`
- team MCP 啟動模組改 `ark_agent_os.team_mcp`（判定新舊都認）；`team_mcp_spec()` 純函式

### M2 Claude 轉接器
- `ark-agent-os ark sync [--check]`：根 CLAUDE.md 只動 `<!-- ark:begin/end -->` 受管區塊（手寫內容一字不動）、`.mcp.json`、`.claude/commands`、`.claude/skills` 連結；`.ark/adapters.lock` 記雜湊，`--check` 抓手改／缺檔
- agent 執行：`.ark` 佈局的 claude agent 從 `.ark/brain`＋`.ark/runtime/TEAM.md` 匯入、MCP＝`.ark/mcp.json`＋team MCP 即時注入（不讀 `.kiro`）
- IDE 身分 `<instance>@ide`：權限比照本人、不動本人的回覆狀態；reply 直送本人私訊
- 工具白名單：`.ark/agents/<name>.yaml` 的 `tools` → claude `session/new._meta.claudeCode.options.tools`；未宣告照舊（health `permission_unscoped`）
- daemon 啟動時自動投影；人寫同名檔不覆寫、標 `adapter_user_owned`

### M3 遷移
- `ark-agent-os ark migrate [--apply]`：`.kiro/steering`→`.ark/brain`（inclusion 抽進 `ark.yaml`）、TEAM.md 交 daemon 寫 `.ark/runtime/`、prompts、宣告的 MCP、技能複本；手寫 CLAUDE.md 只移除 `@.kiro/steering` 匯入行；**不碰 team.yaml**；先備份、失敗全部還原；有 kiro instance 的部署拒絕
- `backend switch`：`.ark` 佈局下不准切到含 kiro instance 的組

### 其他
- doctor：手寫但已匯入 SOUL／TEAM 的 CLAUDE.md 不算衝突（ninja 升 2.1.0 驗證誤報）
- agent 回覆裡直接寫的 TG HTML（`<b>…</b>` 等成對、同一行、無屬性的 b／i／u／s／code）正常顯示 —— 原本被跳脫成字面標籤（paddy 改 claude 後 11-05 TG 實測）

## 2.1.1 (2026-11-05)

> Kiro 月額度用完（11-05 實際發生）時，整隊一行指令切到 claude、恢復後切回。規格 paddy-bot `docs/specs/backend-failover-switch-spec.md`（依 ninja 當天原型）。

- **`team.yaml backend_sets:`**（選填）：「主要／備援」各組的 backend＋model，`overrides` 逐 instance、`exclude` 排除；`active_backend_set` 記目前在哪組、`backend_set_pins` 個別 instance 釘在某組。**沒設＝行為完全不變**
- **`ark-agent-os backend status [--json]`**：每個 instance 在哪組、backend／model、執行狀態，被組覆寫的標出原值
- **`ark-agent-os backend switch --to <組> [--only a,b] [--dry-run]`**：只改 `active_backend_set`／`backend_set_pins` 兩行（其餘一字不動，回切後逐位元組相同）→ reload → **只重啟執行中且有變的** instance、逐一等就緒；起不來的自動釘回原組。claude-code 的 model 不可為 auto、找不到 claude-agent-acp → 切換前就擋
- **額度告警內建**：daemon 偵測到額度類重複失敗（含啟動時）→ 私訊管理者，附可直接貼上的切換指令（`failover.notify_cooldown_hours` 內不重發）；`failover.mode: auto` 才自動切，並每天 00:10 嘗試切回
- `/api/health.backend_set`；在備援組時 degraded 標示（附回切指令）

## 2.1.0 (2026-11-05)

> TG 系統訊息：**看得出是哪一隊**＋**文字可由設定檔改**（設計 paddy-bot `docs/designs/tg-message-templates-design.md`）。

### 🆔 團隊識別

- `team.yaml` 新增 `identity:`（name／emoji／title／env，全部選填）。沒寫就推導：隊名 deploy.yaml name → home 目錄名、emoji 取 manager 代號、環境取 `.env` 的 `ARK_ENV_TYPE`（aipc→AIPC、cloud-prod→雲端、pc→本機）
- `/start`、`/status`、`/help`、啟動／重啟橫幅、告警（hang、成本、速率限制、崩潰、記憶體）開頭帶「🐟 fish-team｜AIPC」；對話中的回覆不加

### 🗂️ 訊息目錄（約 260 則）

- 所有送 TG 給人看的系統訊息搬進 `ark_agent_os/texts/zh-TW/*.yaml`，每則一個 ID；**預設文字逐字不變**（快照比對），刻意改版的只有下列畫面
- 部署覆寫：home 的 `messages.yaml`，或 `team.yaml messages.overrides`。覆寫錯 ID／錯占位符 → 啟動時列出並附建議值；執行期渲染失敗退回套件預設，訊息照送
- **once 機制**：`messages.file_policy: once`（預設）→ home 沒有 `messages.yaml` 時寫一份**全部註解**的範本（每則的預設文字＋可用占位符），之後永不覆寫；因為不寫入實際值，升版後新的預設文字照樣生效。不想要這個檔：`file_policy: skip`
- CLI：`ark-agent-os messages list｜diff｜template`
- 守門：送給人的呼叫裡出現寫死的中文／emoji 字面值 → 測試紅

### 🖼️ 改版的畫面

- `/status`：「存活 x/y」改「常駐 x/y · 待命 n 💤 · 異常 n」—— 延後啟動的成員不再算成故障；異常直接列前 3 項；⚪ 只留給真的停掉的成員並附圖例
- `/start`：團隊識別＋title、「N 位 agent（常駐 n）」
- 啟動橫幅：各層只列常駐中的成員、待命另列一行（原本列兩次）、預算／時間／版本收成兩行、版本寫 ark-agent-os（原寫舊名 ark-team-agent）
- 代號推導：description 沒有「代號 — 職稱」分隔時改用 `display_name`，都沒有用 instance 短名（原本整段 description 當代號，nana-bot 橫幅出現長句）

### 🐛 盤點順帶修正

- crash 冷卻／記憶體過高不再顯示成「閒置 0 分鐘」（各自一則）
- 閒置告警按鈕原標「⏸ 暫停 X 今日」，實際動作是請它向 leader 要工作 → 標籤改成實際動作
- 成本暫停訊息的時區改讀 `cost_guard.timezone`（原寫死 Asia/Taipei）
- 轉呈逾時訊息的「管家」改成實際 manager 名稱
- 組 topic 送出失敗不再把例外原文送進群組（只進 log）
- 每日報告時間可設：`notifications.daily_summary_time`（預設 21:00）
- 原本 HTML 訊息裡沒 escape 的值（代號、錯誤訊息、L3 問題）現在會 escape —— 值含 `<` 時不再讓 TG 回 400
- `/api/health` 版號：editable 開發源原本回報 team 的 1.13.23，改回報實際的 os 版號
- `deploy doctor／init` 認得 `-m ark_agent_os` 的 unit（nana-bot 升級驗證誤報「exec 描述 module／實際 script」）
- 背景任務終態回報（獨立子程序）也套用部署的覆寫與識別

### 🔄 相容性

- 沒寫 `identity`／`messages` 的部署照常啟動；首次啟動在 home 多一個全註解的 `messages.yaml`（無作用）
- 回滾到 2.0.x：新的兩個頂層鍵會被忽略（2.0.3 實測），可直接降版

## 2.0.4 (2026-11-04)

> nana-bot 11-04 以 `migrate --from-bot` 遷到 2.0.2、與 nana 子 team 預覽 `deploy init` 時踩到的套件 bug。

- **🔴 migrate 產出 `backend: auto` 整隊跑不起來**：bot `backend.cli: auto` 原樣寫出，引擎不認 → 全部 CONFIG_INVALID；migrate 自己的驗證卻判通過。改成 `auto`／`kiro` → `kiro-cli`，驗證改走與 daemon 相同的 backend 解析
- **內建網站 `/wiki` 500**：wiki 頁 `tags` 有 YAML 整數（`2025`）時與字串混排拋 TypeError。建索引時 tag 一律轉字串（wiki 禁手改，只能套件端處理）
- **leader 延後啟動時每次重啟都發「📋 新的一天」**：原本查 leader 的 START 事件判斷重啟，但延後啟動的 leader 在判斷之後才寫入；查詢也沒篩日期（常駐 leader 隔天起永遠判成重啟）。改看 daemon 自己的「今天啟動次數」
- **遷移後幾乎每則回覆都附 HTML**：bot 的 `report.min_chars: 150` 照搬，但 2.0 是「同一輪累計字數 ≥ 門檻」→ 700 字的回覆也附檔、內容與文字重複。migrate 遇低於 3500 的門檻改為 3500 並註記
- **補送回覆的報告附件晚 2 分鐘才到**：FR-038 補送在 turn 結束後才發，新開的報告緩衝等 120 秒閒置。一輪已結束時改走 5 秒收尾寬限
- **deploy 對子 team（共用上層 venv）判斷全錯**：`deploy init` 依服務 ExecStart 推 venv（`../../.venv`）、找得到停用中的服務、找不到服務時不標啟用、套件名依版號；`upgrade` 遇共用 venv 擋下、`setup` 不另建 venv 也不裝套件

## 2.0.3 (2026-11-04)

- **manager 派工的「已交給」多列了被擋下的成員**：nana 實測回「已交給 羅賓、娜美」—— manager 先試著直接派 worker（羅賓）被權限擋下（403），再改派 leader（娜美）。改成**送達才記**，只列真正交辦的對象

## 2.0.2 (2026-11-04)

> 2.0.1 上線後 nana／paddy TG 實測的兩個體驗問題。

### 🧹 補送不再夾帶工作旁白

- **現象**：agent 沒呼叫 `reply()` 時整輪輸出補送給使用者，開頭夾著「有足夠的設計文件…讓我再看一下 team.py」這類工作旁白；長答覆報告的標題是使用者的提問句
- **修正**：補送只取**最後一個工具呼叫之後**的文字（那段是空的就退回整輪）；句尾標點後直接黏著 Markdown 標題的短旁白一併去掉。報告正文第一行是 H1 → 用它當標題

### 📮 manager 派工當下先回一句

- **現象**：使用者私訊 manager，manager 轉派後不說話（轉派會清掉補送），結果回來前約 1 分鐘看不到任何回應
- **修正**：manager 在「使用者等回覆」的一輪裡轉派、且該輪沒呼叫 `reply()` → turn 結束時以 manager 身分補一句「📮 已交給 {成員} 處理，完成後回報給你」。只對私訊來源；manager 自己回過就不補

## 2.0.1 (2026-11-04)

### 🔴 kiro-cli 3.0 相容：kiro backend 一律走 ACP

- **現象**：kiro-cli 2026-11-04 11:51 自動升到 3.0.0，移除了 v1 引擎；走 chat transport（`--legacy-ui --agent-engine=v1`）的 worker 啟動全部逾時（ninja ai-dev 連 3 次）。ACP 不受影響
- **修正**：偵測到 kiro-cli ≥ 3 時，kiro backend 一律走 ACP —— **不論 profile 寫 `transport: chat` 或 `ARK_KIRO_ACP_ENABLED=0`**（log 寫明原因）；版本只偵測一次，偵測失敗維持既有行為
### 🧹 build 殘留的 `.egg-info` 不再被當成「已安裝」

- **現象**：build wheel 會在 `src/` 留下 `<pkg>.egg-info`；editable 開發源（src 在 sys.path）裡 importlib.metadata 把它當成已安裝 →
  混裝偵測誤判「ark-agent-os＋ark-team-agent」、版號讀成 2.0.0。開發源只要 build 過 os 就會**拒絕啟動**
- **修正**：版號與混裝偵測只認真正安裝的 `.dist-info`

- 部署不必改設定；team 1.13.23 已凍結不修 → 仍在 team 上、有 kiro chat agent 的部署請升 2.0.1，或改 `backend: kiro-acp`（ninja 已改，5034b15）

## 2.0.0 (2026-11-04)

> **ark-agent-os 第一版 = ark-team-agent 最後一版（1.13.23）**，兩者由同一個 commit build。
> `ark_team_agent` 與 `ark_bot_agent` 併入單一套件 `ark_agent_os`：一個 daemon，以 `team.yaml` 的 profile 區分 bot（單一 manager）與 team（manager＋admin＋leader＋workers）。

### 🧭 架構

- **一個 daemon**：原 ark_team_agent 引擎（instance 管理、lazy spawn、熔斷、cost_guard、scheduler、TG、API）＋ ark_bot_agent 的獨有能力（`/job` 背景任務、長答覆報告、上傳、記憶 recall／chat trace、兩層存取、`/publish`）
- **根目錄＝manager**（使用者的分身，私訊入口）；`agents/` 是團隊（admin 維運、leader 派工驗收、workers 分工）—— 運作準則見 paddy-bot `docs/reports/2026-11-03-ark-agent-os-operating-principles.md`
- **相容 shim**：`import ark_team_agent`、`from ark_bot_agent import run_bot` 照常可用（帶 bot 專屬參數或沒有 team.yaml → 指路 `migrate`），M5 移除
- CLI：`ark-agent-os`（`ark-team-agent` 為別名）

### 🆕 相對 ark-team-agent 1.13.x 的 2.0 預設

| 設定 | 2.0（ark-agent-os） | team 1.13.x |
|---|---|---|
| `communication.chat_receiver_policy` | **block**（收訊息的 agent 走 kiro chat transport → 拒絕啟動，附 kiro-acp 改法） | warn |
| `init --profile` 新部署 | `reply_to_origin_private: true`、`relay_via_manager: true` | — |
| manager 工作目錄 | 專案根 `.`（`init`、`migrate` 預設） | — |

### 🔄 從 ark-team-agent 1.13.x 升級

```bash
ark-team-agent deploy upgrade --to 2.0.0     # 在 1.13.23 上執行：先移除 ark-team-agent、再裝 ark-agent-os，失敗自動裝回
```

- `deploy.yaml` 的 `package.name` 會一併改為 `ark-agent-os`
- 同一 venv 同時裝兩個發行版會拒絕啟動（混裝偵測，訊息附修正指令）
- bot 部署：`ark-agent-os migrate --from-bot <目錄>`（dry-run 預設；manager 留在原目錄；bot 專屬設定列出不對應項）

### ✅ 2.0 期間完成的可靠性修正（team 1.13.14～1.13.23 已先行出貨）

- 服務重啟不遺失在途訊息（停機 drain＋overflow 持久化重送，KillMode=mixed）
- ACP 一次一輪：忙碌時的訊息不再被 `Prompt already in progress` 吃掉
- 派工鏈結果經 manager 轉呈（`relay_via_manager`）；worker 回報交 leader 驗收
- 全來源未呼叫 reply 補送、外洩過濾、長答覆同一輪累計附件、直達成員寫進 manager daily
