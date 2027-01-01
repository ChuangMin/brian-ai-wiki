# Agent 系統與編排

中文 | [English](../en/docs/agent-orchestration.md)

[回首頁](../README.md)

多 agent 指揮、swarm、中斷續跑、商用 agent OS 與 agent 平台全景

### [Orca](https://github.com/stablyai/orca)

在同一個工作台集中指揮多個 coding agent

![Orca 的 GitHub 預覽](https://opengraph.githubassets.com/1/stablyai/orca)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 110,828 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

集中指揮多個 coding agent（Claude Code、Codex 等）的工作台

![暗色終端風 UI：星點雲狀節點圖（力導向圖）隨選取 repo 平移聚焦、節點標籤高亮連線，下方清單同步高亮](../assets/gifs/v01-hot-repos-node-graph-ui.gif)

GIF：影片 1，星點雲狀節點圖介面。

### [Ruflo](https://github.com/ruvnet/ruflo)

部署與協調多 agent swarm 的編排框架

![Ruflo 的 GitHub 預覽](https://opengraph.githubassets.com/1/ruvnet/ruflo)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 80,250 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

部署多 agent swarm、協調自動化流程的框架

### [Reason Network](https://github.com/reason-machines/reason-network)

用加密 P2P 讓團隊看見彼此 agent 的進度

![Reason Network 的 GitHub 預覽](https://opengraph.githubassets.com/1/reason-machines/reason-network)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 1,336 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

用加密 P2P 串起團隊的 agent，看得到各自在哪個 repo、分支做什麼

### [durable-harness](https://github.com/vercel-labs/durable-harness)

讓 agent 中斷後能從原處接著跑

![durable-harness 的 GitHub 預覽](https://opengraph.githubassets.com/1/vercel-labs/durable-harness)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 274 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

讓 agent 中斷後能從原處接著跑（Vercel）

### [ZOEY OS](https://zoeyos.com/)

由總指揮 agent 分派 worker 的商用 agent 系統

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 商用・無 repo | — | 截圖（ZOEY OS） |

商用多 agent 作業系統：跟總指揮 Zoey 一直對話，她自己建立專職 worker 分工；宣稱 5 層記憶、知識庫、1,000+ 整合、能操作你已登入的瀏覽器；沒有公開 repo

### Agentic AI 實作速查心智圖

一張圖看完 Agentic AI 平台的各個元件

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| AI 生成圖 | — | 截圖（Joyatres Technology） |

Joyatres Technology 整理的 agent 平台全景：記憶（長期／情節／語意／程序）、Human-in-the-loop（核准閘門、中斷與恢復）、工具與協定（MCP、A2A、function calling、電腦／瀏覽器操作）、Agentic RAG（查詢路由、Corrective RAG）、建構堆疊、LLMOps 與安全（LangSmith、DeepEval、NeMo Guardrails、最小權限）、廠商 SDK（Google ADK、MS Agent Framework、AWS Strands）。圖本身明顯是 AI 生成（Longle-Source、Correvlic、Kubenates、Roundation Modies 等亂碼），當檢查清單用就好，細節別照抄。

### [chief-night-01：Viktor 一夜開發 25 家牙醫診所](https://viktor.com/) ⚠️

AI 員工一夜找出 25 家潛在客戶，寄信前等人核准

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 推薦碼引流 | — | 截圖（DeepRepo.ai） |

出自 @Argona0x 的推文（ARGONA 浮水印）：在 Viktor（ZETA AI 的 Slack／Teams AI 員工，跑 Opus 5.5）下目標「每月找 5 萬美元新生意、只用公開資料、沒我同意不聯絡任何人」，一夜拆成 4 個排程工作，從 Google Maps 撈 Austin 240 家牙醫、去掉連鎖剩 25 家，每家附觀察與出處，寫好開場信但 0 封寄出，報價單價格留白由人填。屬推薦碼（ARGONA100）導流，但流程設計值得學。

### [Claude Code Agent Teams：多 agent 組隊協作](https://www.facebook.com/reel/1864411088067060)

Claude Code 讓多個 agent 組隊、共用任務清單、互相傳訊協作

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念介面 | — | [影片 24](https://www.facebook.com/reel/1864411088067060) |

Lập Trình Web AI（越南語文案）介紹 Claude Code 的實驗功能 Agent Teams，官方文件確認存在：https://code.claude.com/docs/en/agent-teams 。用 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 開啟（環境變數或 settings.json）：一個 team lead 負責拆解、分派與彙整，每個 teammate 各有獨立上下文、可以直接互相傳訊，並從共用任務清單自己認領工作。跟 subagent 的差別：subagent 只把結果回報給主 agent，team 成員彼此協調。文案與官方文件都提醒：相依任務多或改同一檔案容易衝突，token 用量也明顯更高，這類工作用單一 session 或 subagent 較好；teams 需要互動式 session，`-p` 與 Agent SDK 不會產生 teammate。影片本身是概念儀表板動畫，不是真實錄屏：lead（Opus 5.5）把 epic 拆成 3 個任務，dev／api／scout 透過 mailbox bus 認領，api 測試因 lock race 失敗兩次、改用 Redlock TTL 修好，review agent（標為 Fable 5.1）抓到 4 個安全回歸並擋下出貨，lead 看過 git diff 後 commit、開 PR #184。配樂：未確認（未分析音軌）。

![等寬字 TUI 風格儀表板：多個 agent 面板進度條推進、狀態數字更新、底部時間軸與 log 滾動；可用 CSS grid + monospace + setInterval 更新進度條重現](../assets/gifs/v24-agent-teams-dashboard.gif)

等寬字 TUI 風格儀表板：多個 agent 面板進度條推進、狀態數字更新、底部時間軸與 log 滾動；可用 CSS grid + monospace + setInterval 更新進度條重現

### [Paperclip：把 AI agent 當一家公司來管](https://github.com/paperclipai/paperclip)

用組織圖、工單、預算與核准關卡，管理一整個 AI agent 團隊

![Paperclip：把 AI agent 當一家公司來管 的 GitHub 預覽](https://opengraph.githubassets.com/1/paperclipai/paperclip)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高・模擬示範資料 | 109.2k | [影片 33](https://www.facebook.com/reel/1785583925890920) |

開源平台，把多個 AI agent 組成一家公司：組織圖 CEO→CMO／CTO→ClaudeCoder／CodexCoder；工作以工單（PAP-xxx）派發，agent 在留言回報；儀表板顯示進行中任務、當月花費、待核准項目。agent 靠 heartbeat（有任務或排程）喚醒，不是一直開著；可依公司、agent、專案設花費上限，接近時警告、到限自動暫停；新增 agent 要你核准，也能暫停、改派或停掉 agent；共用 skill 有版本紀錄可回滾；一個部署可跑多家互相隔離的公司，組織可匯出／匯入。支援 Claude Code、Codex、Cursor、Gemini CLI、OpenClaw，每個 agent 可用不同模型。安裝：`npx` 一行啟動、不用註冊，需 Node 24+。README 注意事項：聊天／Email 連接器仍是實驗功能；預設開啟匿名遙測，可用環境變數關掉。MIT，2026-03-02 建立，官網 https://paperclip.ing 。影片（小礦工挖挖礦，AI 配音）用的是 README 的官方導覽影片；更正：0:26 打開的工單寫明這個 live demo 沒有資料庫，agent 是「pretending to do work」，是「a mock replay of a busy organization」，所以畫面是真的產品介面，但跑的是模擬示範資料、不是真實工作量；repo 本身可信度仍高。配樂：電子 lo-fi（音量小），壓在 AI 配音底下。GIF 片段：0:14–0:25。

![Paperclip 暗色 SaaS 介面導覽：代理儀表板（統計卡片＋Issues by Priority/Status 長條圖）→ Issue 清單（IN PROGRESS / BLOCKED 分組）→ CEO→CTO→工程師 組織圖節點卡片與連線，游標移動點選；可用 CSS grid 卡片 + 小型長條圖 + SVG 樹狀連線重現（已裁掉底部字幕，畫面中央綠色大字幕疊在 UI 上無法裁除）](../assets/gifs/v33-paperclip-dashboard-orgchart.gif)

Paperclip 暗色 SaaS 介面導覽：代理儀表板（統計卡片＋Issues by Priority/Status 長條圖）→ Issue 清單（IN PROGRESS / BLOCKED 分組）→ CEO→CTO→工程師 組織圖節點卡片與連線，游標移動點選；可用 CSS grid 卡片 + 小型長條圖 + SVG 樹狀連線重現（已裁掉底部字幕，畫面中央綠色大字幕疊在 UI 上無法裁除）

### [Cindy：開源 AI Agent 外殼（整合 Claude Code、Codex、Pi，跨電腦與手機接力）](https://github.com/makecindy/cindy) ⚠️

不是新模型，而是把你已有的 Claude Code、Codex 或 Pi 包進同一個桌面／手機 App，讓工作在不同裝置間接力

![makecindy/cindy 的 GitHub 預覽](https://opengraph.githubassets.com/1/makecindy/cindy)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・可信度中 | 8.9k | [影片 42](https://www.facebook.com/watch/?v=2575196886290079) ⚠️ |

GitHunt 上傳的 28 秒影片，只有捲動 README 加英文 AI 語音，沒有實機示範；片尾要人留言「AGENT」拿連結。標題說是「免費的 Claude Code 替代品」，但 README 寫的是 harness：選 Claude Code、Codex 或 Pi（開源、可接多家模型）其一來跑，還是要用你自己的訂閱、API key 或本機模型。功能：筆電／桌機／手機串起來（手機可遠端桌面）、automations 排程例行工作、透過 Slack、Telegram 交辦，可裝外掛。程式在 apps/desktop（Electron）和 apps/mobile（Expo／React Native）。Apache-2.0，2026-07-22 建立，最後推送 2026-11-01。可信度：中，repo 是真的，但「替代 Claude Code」說法誤導；README 的 CI 徽章 2026-11-01 查看時顯示 failing（最近幾次 main 執行被取消）；官方發行版預設含 TapDB 使用分析並綁帳號 ID，可在設定關閉。配樂：無。無 GIF 片段（只是捲動 README）。

### [Altair AI：Claude Code 一場 session 三模型分工（Sonnet／Haiku／Opus）](https://code.claude.com/docs/en/sub-agents)

同一場 Claude Code：Sonnet 寫碼、Haiku 做便宜唯讀搜尋與測試、Opus 只在三個關卡做是／否審查

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度中 | — | [影片 52](https://www.facebook.com/reel/2504853660346325) |

Altair AI 上傳的 22 秒 Facebook Reel，純動態設計（非真實錄屏／未展示實際設定步驟）。構想：一場 Claude Code session 分三角色——Sonnet 當主 session 寫與改碼（`claude --model sonnet`）；Haiku 當便宜唯讀助手，負責搜 repo、grep 呼叫點、跑測試（構想是在 CLAUDE.md 規定：每次 repo 搜尋與測試都交給 haiku）；Opus 當審查者、從不寫碼，只回 yes／no，且只在三個時機醒來：計畫鎖定前、同一錯誤重複超過兩次（打斷迴圈）、宣告「完成」前（agent 最常在此誤報成功）。可對照 SEQ 0069（Agent Teams 多 agent 協作）、0054（多 agent 看板＋verify／gate）、0095（第二大腦記憶分工）。畫面數字（432 runs、0.91→0.74、diff +12 -3）為示意，標未驗證；「Sonnet／Haiku／Opus 5.5」型號標籤屬宣稱待驗證。實際設定（對照官方文件 https://code.claude.com/docs/en/sub-agents ）：主 session 用 `claude --model sonnet`（或 opus／haiku）；subagent 在 frontmatter 設 `model: sonnet|haiku|opus|inherit`（與 `--model` 接受的別名相同），也可在 Agent 呼叫時指定 model 參數，或以 `CLAUDE_CODE_SUBAGENT_MODEL` 統一覆寫。配樂：未標。GIF：0:05–0:08（https://wiki.singularityengine.dev/assets/gifs/v52-altair-multi-model-claude-code.gif）

![三模型分工動態示意](../assets/gifs/v52-altair-multi-model-claude-code.gif)

GIF：0:05–0:08。

### [15 個給 AI agent team 的 GitHub repo（含交易相關庫）](https://github.com/serenakeyitan/agent-org-chart)

說明文列出 15 個 repo：10 個 agent 組隊／角色範本，5 個行情與回測庫；畫面是模擬 Grok Bot Teams 儀表板，不是真實操作

![serenakeyitan/agent-org-chart 的 GitHub 預覽](https://opengraph.githubassets.com/1/serenakeyitan/agent-org-chart)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度中 | — | [影片 64](https://www.facebook.com/reel/1827893618429238) |

Lê Quốc Nghĩa 上傳的約 22 秒 Facebook Reel（2026-11-11），無留言換連結。畫面是模擬「Grok Bot Teams」儀表板概念動畫。說明文 15 個 repo 查證（GitHub API 2026-11-11 台北時間）全部存在。agent 組隊類多為小型專案（星數約 46–174，hypergrok-trading-desk 490）：[serenakeyitan/agent-org-chart](https://github.com/serenakeyitan/agent-org-chart)（174，MIT）、[jaredtrichard/grok-factory](https://github.com/jaredtrichard/grok-factory)（73，無 license 欄）、[simo255/multiBot](https://github.com/simo255/multiBot)（67，MIT）、[mKay00/grok-bot-second-brain](https://github.com/mKay00/grok-bot-second-brain)（69，無 license 欄）、[Archive228/foreman](https://github.com/Archive228/foreman)（60，MIT）、[YannisKiefer/grokbot-x](https://github.com/YannisKiefer/grokbot-x)（76，MIT）、[function1st/PhoneZero](https://github.com/function1st/PhoneZero)（47，MIT）、[mandarwagh9/botroster](https://github.com/mandarwagh9/botroster)（46，Apache-2.0）、[HAEGONG/grok-bot-profiles](https://github.com/HAEGONG/grok-bot-profiles)（61，CC-BY-4.0）、[galleonlabs/hypergrok-trading-desk](https://github.com/galleonlabs/hypergrok-trading-desk)（490，MIT；README 稱研究優先、執行需確認）。行情／回測庫較大：[bmoscon/cryptofeed](https://github.com/bmoscon/cryptofeed)（3,020，license 欄 NOASSERTION）、[ccxt/ccxt](https://github.com/ccxt/ccxt)（44,857，MIT）、[freqtrade/freqtrade](https://github.com/freqtrade/freqtrade)（56,763，GPL-3.0）、[polakowo/vectorbt](https://github.com/polakowo/vectorbt)（9,813，NOASSERTION）、[ranaroussi/quantstats](https://github.com/ranaroussi/quantstats)（7,851，Apache-2.0）。涉及真金或下單的工具（尤其交易桌與 freqtrade／ccxt）應加人人核准閘門，不要直接讓 agent 動用資金。可對照 SEQ 0069（Agent Teams）與站內「Agent 分工模式」頁。SkillSpector 掃描待補（本批不 clone）。配樂：未標。GIF：0:05–0:15。

![模擬 Grok Bot Teams 儀表板](../assets/gifs/v62-agent-team-repos.gif)

### [Fable 5.2 當 CEO：過夜帳單稽核（多模型分工）](https://www.facebook.com/reel/1071773105932698)

說明文稱 Fable 指揮、Haiku 讀帳、Opus 核實、Sonnet 寫信，一夜找出每月 11,640 美元漏洞；畫面是模擬儀表板，數字未驗證

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度低 | — | [影片 65](https://www.facebook.com/reel/1071773105932698) |

Prakhar Saxena 上傳的約 41 秒 Facebook Reel（2026-11-10）。畫面是「CLAUDE CODE／FABLE 5.2」動態設計儀表板（非真實錄屏）。說明文編排：Fable 5.2 當 CEO 下指令；約 40 個 Haiku 5.5 讀完 41,806 筆交易；Opus 核對每項發現（需交易代號）；Sonnet 5.5 寫催收信；寄出前要人核准。宣稱一夜找出客戶隱漏三年、每月 11,640 美元（顧問超收 7,420、失敗扣款未重試 2,980、離職員工座位 1,240，另有 214 小時未請款 20,330），並稱客戶按首年追回的 20% 付了 27,936 美元——以上金額、筆數、「3 年」與「40 個 Haiku」皆未驗證。Sonnet 5.5 在畫面未出現。Fable 5.2 本身是 Anthropic 於 2026-11-09 發布的 Claude 模型（見 SEQ 0106）。可對照 SEQ 0098（Sonnet 寫／Haiku 搜／Opus 審的分工）。說明文附提示詞；無留言換連結。配樂：未標。GIF：0:15–0:25。

![模擬 Fable 5.2 對帳儀表板](../assets/gifs/v63-fable-ceo-audit.gif)

### ⚠️ [每間公司該建的 10 種 AI Employees（角色清單，無實作）](https://www.facebook.com/reel/2226812394848085) ⚠️

素材片上疊十張模擬角色卡，沒有真實軟體、網址或價格；片尾要留言 Community 換教學

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・概念動畫・可信度低 | — | ⚠️ [影片 68](https://www.facebook.com/reel/2226812394848085) ⚠️ |

Taki Wong - AI For Business 上傳的約 21 秒 Facebook Reel（2026-10-25）。說明文要留言 Community 才寄 10 種 AI Employees 的逐步指南，屬引流。畫面是素材片加上模擬卡片，沒有真實軟體、網址或價格，「10x」業績宣稱未驗證。角色清單（僅供核對、未示範）：① 幕僚長（調度其他 agent、每日簡報）；② 行銷（發文、剪片、看數據）；③ 銷售（回線索、資格篩選、約通話）；④ 客服（全通路 24/7）；⑤ 總機（接聽、預約）；⑥ 收件匣（分信、草擬回覆、約會議）；⑦ 財務（費用歸類、催帳、現金流）；⑧ 研究（對手、趨勢、客戶）；⑨ 評價（邀請與回覆評論）；⑩ 招聘（刊登職缺、篩選應徵、安排應徵者約見）。點名工具：Stripe、CRM、Instagram、TikTok、LinkedIn、YouTube、help desk、WhatsApp、SMS、Gmail、Outlook、Slack、QuickBooks、Xero、Google、Yelp、Facebook、Indeed。可對照 SEQ 0069（Agent Teams）、0078（Paperclip 公司化 agent）、0109（組隊 repo）。配樂：未標。GIF：0:00–0:10。

![十張模擬角色卡片段](../assets/gifs/v66-10-ai-employees.gif)

### [騰訊混元 Hy4：首次加入視覺與 computer use（說明文有把 preview 規格算進正式版）](https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/)

官方 2026-11-04 發布 Hy4，確認首次支援視覺理解與 CLI／GUI computer use；說明文的 770B／49B 與 100 萬 token，官方只寫在較早的 Hy4 preview。畫面是通用科幻 CGI，沒有型號或操作介面

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・可信度中 | — | [影片 71](https://www.facebook.com/reel/2350688215687462) |

Marc.AI 上傳的 10 秒 Facebook Reel（2026-11-05）。畫面只有通用科幻 CGI（發光大腦、機械手、全息儀表），無文字、標誌或產品介面，所有資訊在說明文；片尾只問「會不會讓 AI 直接操作你的電腦」，不是留言換連結，故不標引流。因畫面是庫存式 CGI、沒有可核對的產品畫面，本則未截 GIF。

查證（2026-11-11 台北時間）對照[騰訊官方英文稿](https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/)、[中文稿](https://www.tencent.com/zh-cn/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/)與研究頁 [hy.tencent.ai/research/hy4](https://hy.tencent.ai/research/hy4)：

1. 發布日 2026-11-04 已核到。
2. 首次加入視覺理解，以及 CLI 與 GUI 的 computer use（官方寫 command-line interfaces 與 graphical user interfaces，與說明文「螢幕和命令列」相符）已核到。
3. 說明文把「7700 億總參數、每次只啟動 490 億、100 萬 token 上下文、已經開放」都寫成 11 月 4 日這次發布的規格。770B／49B MoE 與 1M 上下文，官方寫在 2026-08-28 的 Hy4 preview（[preview 公告](https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/)、[GitHub](https://github.com/Tencent-Hunyuan/Hy4-preview)、[Hugging Face](https://huggingface.co/tencent/Hy4-preview)）；README 標 Apache License 2.0（查證當日 438 星，GitHub license 欄為 NOASSERTION）。11 月 4 日正式版官方稿只說相對 preview 加大預訓練與後訓練、長上下文理解有提升，並未重述 770B／49B 或 1M，這三項套在正式版上標未驗證。
4. 「開放」：官方寫「將於近期開源權重並發布 system card／plans to release model weights and system cards in the coming days」。查證當日 GitHub 無 Tencent-Hunyuan/Hy4（404），Hugging Face 公開清單只有 tencent/Hy4-preview 與 tencent/Hy4-preview-FP8，正式版權重是否已釋出標未驗證。

可對照 SEQ 0009（同一騰訊混元體系的 Hy-Memory，不是同一個產品）。配樂：未標。無 GIF。

### ⚠️ [SkillTree：宣稱 47 個 agent 跑一家公司（共享 Company Brain＋Council）](https://skilltree.altari.ai/) ⚠️

Ahmed Alassafi／Altari 的 SkillTree 操作畫面：公司記憶、分部門 agent、排程與多模型 Council。說明文要留言 47 才寄拆解與系統權限；「47 個 agent」未在畫面上點數，儀表板標明是虛構公司樣本資料

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・宣稱待驗證・可信度中 | — | ⚠️ [影片 72](https://www.facebook.com/reel/1329619602540541) ⚠️ |

Alassafi AI（Ahmed Alassafi）上傳的約 41 秒 Facebook Reel（2026-11-09）。說明文開頭要留言 47 才寄完整拆解，結尾要留言 47 才給系統權限，屬引流。畫面是看起來像真實產品的自製介面，品牌為 SkillTree，導覽有 Map、Chats、Dashboards、Files。Company Brain 來源列 Uploads 5,887、Gmail 1,840、Fireflies 412（數字未驗證）。地圖部門節點：Intelligence、Operations、Customer、Marketing、Back office、Deals、Sales、Finance。儀表板總覽寫明「Sample data for a fictional agency, Brightline」，可見來源包括 HubSpot（Open Pipeline 277,500 美元）、Xero（應收 55,700 美元，不是 MRR）、Instagram＋TikTok、Instantly＋HeyReach 等，以上金額皆為示範數字、標未驗證。另示範 LinkedIn 輪播、外聯研究提示詞（德州 20 家 10–50 人會計事務所）、把通話做成提案 PDF、紐約時間排程（Daily Brief 平日 7:30、Overnight lead research、Repurpose the best reels、Competitor watch），以及手機 Slack 機器人 Atlas。

模型挑選器（經 OpenRouter，標價為每百萬 token 輸入／輸出）列出 Claude Fable 5.1（10／50 美元）、Opus 5.5（4／20）、Sonnet 5.5（2／10）、GPT-6 Astra（10／50）、Grok 4.7（2／6）、Gemini 4 Argon（2／10）。名稱查證：GPT-6 Astra 已見 SEQ 0039；Opus 5.5、Sonnet 5.5、Fable 5.1 為 Anthropic 正式型號，但現行旗艦是 Fable 5.2（見 SEQ 0106，2026-11-09 發布，本片同日上傳，挑選器仍列 5.1）；Grok 4.7、Gemini 4 Argon 亦為當時已發布的型號。Ask the Council：Opus 作答、GPT 盲評、Grok 裁決（畫面按鈕為 Answer alone／Critique blind／Chair decides）。本則抽到的 Council 畫面寫的是 GPT-6 Astra，未在抽幀中看到「GPT-4 Astra」。說明文稱 47 個 agent，畫面從未點數，標未驗證。

公開網站 ⚠️ [skilltree.altari.ai](https://skilltree.altari.ai/) ⚠️ 存在（Altari／Ahmed Alassafi 的產品頁，宣傳 137 個 agent、7 個部門、可加入 waitlist；亦提供客製建置），與片中「47」數字不一致。可帶走的編排：共享公司記憶、分部門 agent、排程、聊天入口、重大決策用多模型 Council。可對照 SEQ 0069（Agent Teams）、0078（Paperclip 公司化 agent）、0109（組隊 repo）、0110（多模型對帳）、0113（十種 AI 角色清單）。配樂：未標。GIF：0:27–0:37。

![Slack Atlas、模型選擇器與 Council](../assets/gifs/v69-skilltree-council.gif)

### [Claude Code（Fable 5.2）＋Herdr：四個本機 Pi agent 並行分窗](https://herdr.dev)

主窗 Claude Code 當監看編排，用 Herdr skill 在同一 tab 開四個本機 Pi pane（前端／後端／資料庫／review），工人跑本機 Nemotron 3.5 Super VL。真實錄屏，無引流

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度中 | 50,210 | [影片 74](https://www.facebook.com/reel/1609258920348255) |

胡嘉璽上傳的約 20 秒 Facebook Reel（2026-11-10；Brian 於 2026-11-12 00:01 Asia/Taipei 從 LINE 轉來裸連結 [這則分享連結](https://www.facebook.com/share/v/1CTf2CKEmi/)）。無留言換連結。畫面是真實操作錄屏：Herdr 桌面裡的 Claude Code 主窗（本機 repo 名稱 4panes），狀態列可見 Fable 5.2；提示詞請用 Herdr skill 在同一 tab 開四個 pi pane，工人模型為 nemotron-3.5-super-vl，經本機區網的 OpenAI 相容端點（畫面出現內網位址，本則不公開）。約 0:07 介面分成 1＋4：左側主窗監看，右側四個 Pi pane 分別擔任 frontend、backend、database、review，對同一個 4panes repo 工作（畫面可見 SPEC.md、README.md、docker-compose.yml；工人 pane 標 nemotron-super）。說明文寫需要 Herdr App、Herdr Skill、Herdr CLI、Claude Code CLI。

查證（2026-11-12 台北時間）：Herdr 是公開產品，官網 [herdr.dev](https://herdr.dev)，定位為給 coding agent 用的終端／工作區（spaces、tabs、panes，關窗後終端仍可跑）。GitHub：[herdrdev/herdr](https://github.com/herdrdev/herdr)（「the runtime your coding agents live on」，Apache-2.0，50,210 星，最近推送 2026-11-07 20:32 台北時間）；[herdrdev/herdr-app](https://github.com/herdrdev/herdr-app) 桌面應用（Apache-2.0，2,713 星，最近推送 2026-11-11 23:59）；另有 herdr-core（Apache-2.0）。官方文件有 agent skill，可讓 Claude Code 等在 Herdr pane 內檢查並開鄰近 pane。Pi 即 Pi coding agent（[badlogic/pi-mono](https://github.com/badlogic/pi-mono)，與 earendil-works/pi-mono 為同一庫，MIT，121,421 星，最近推送 2026-11-12 00:00；Herdr 官方文件有 Pi integration）。NVIDIA Nemotron 3.5 Super VL 是正式型號：2026-10-15 發布的開源多模態模型，120B 總參數／12B 啟動的 MoE，權重授權 OpenMDW-1.1（[官方部落格](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-super-vl-powers-specialized-agents-with-multimodal-reasoning/)，Hugging Face [nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16)）。Fable 5.2 為正式型號（見 SEQ 0106）。本則示範用的 4panes repo 不是公開專案。SkillSpector 掃描待補（本批不 clone）。可帶走的編排：主窗用較強模型當監看／編排，旁邊用本機較便宜模型分角色並行，而且工人 pane 看得到、可介入。可對照 SEQ 0089（Cindy 可接 Claude Code、Codex、Pi）、0069（Agent Teams）、0098（一場 session 三模型分工）、0110（Fable 當 CEO 過夜對帳）。配樂：未標。GIF：約 0:07–0:17（略避開稍早畫面中的內網端點）。

![Herdr 裡 1＋4 分窗：主窗監看、四個本機 Pi pane 並行](../assets/gifs/v71-herdr-pi-panes.gif)

### [Altair AI：Fable 5.2 讀完筆電，告訴我為什麼專案都開了不完（概念動畫）](https://www.facebook.com/reel/1980204536698183)

風格化 3D 科幻 HUD，不是 Claude／Claude Code 真實錄屏。說明文與畫面列出筆記、session 與未完成專案的自述數字，皆為上傳者宣稱、未驗證；不是產品示範

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中 | — | [影片 76](https://www.facebook.com/reel/1980204536698183) |

Altair AI 上傳的約 24 秒直式 Facebook Reel（2026-11-11；Brian 於 2026-11-12 20:36 Asia/Taipei 在 LINE 寫 To wiki，轉來裸連結 [這則分享連結](https://www.facebook.com/share/v/1UH72zNprk/)）。同一上傳者已見 SEQ 0094、0095、0097、0098。畫面是風格化 3D 科幻 HUD 動態設計（標題 FABLE 5.2 READ MY ENTIRE LAPTOP／IT TOLD ME WHY NOTHING I START SHIPS），不是 Claude 或 Claude Code 的真實操作錄屏，也未出現提示詞或產品設定步驟。片尾橫幅「Altair AI | Follow Altair AI for more AI tips and tricks」是普通追蹤呼籲，與 SEQ 0094、0097 的 Follow 橫幅相同，不是留言換連結，故不標引流。

畫面數字與說明文大致相符，皆為上傳者的個人自述、標未驗證：notes 2,400（說明文寫 2,400 notes）、claude code 11 months、31 個專案開始／2 個交貨、把「make it better」計為 147 次。說明文寫沒說 better 是什麼；畫面上「better defined」的計數並不一致（抽幀見過 0 與 8）。ideas_final_v3 在說明文是資料夾（稱三月後沒開過），畫面也作 ideas_final_v3／資料夾（可見 ideas_final.md 等檔名），不是已核到的真實檔案。最有效率時段寫 6–9 am；landing.html 寫重寫約 40 次、花在這段時間（畫面有 landing.html · v40、rewritten 40 times、40 layers；重寫面板的版本號在跳動，抽幀見過 v1、v11、v21、v31、v40）。VERDICT：「You treat starting as the achievement. You drop every project at the exact moment it needs a decision only you can make.」Fable 5.2 是 Anthropic 正式型號（見 SEQ 0106）。

可帶走的作法：把長上下文模型對準筆記庫與 Claude Code session 紀錄，直問已開始對已交貨、統計含糊提示詞（例如 make it better）、找出自己的高產出時段；寫提示詞時先定義 better 是什麼。數字與「昨晚讀完整台筆電」的情節未驗證，不當產品示範。可對照 SEQ 0110（同樣是 Fable 5.2 的模擬稽核儀表板）、0104、0106、0111、0119（其他 Fable 5.2 條目）。配樂：未標。GIF：0:03–0:08。

![Fable 5.2 讀筆電的風格化 3D HUD 與 VERDICT](../assets/gifs/v73-fable-laptop-verdict.gif)

### [Altair AI：Fable 5.2 用五個 agent 管社群（概念動畫，非產品錄屏）](https://www.facebook.com/reel/40885633571023865)

風格化 SOCIAL HQ 儀表板，標題 FABLE 5.2／5 AI AGENTS RUN MY SOCIAL MEDIA。說明文沒有點名產品或 repo，畫面也沒有網址；數字與「一天、五平台、零手動發文」皆為動畫宣稱、未驗證

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中 | — | [影片 81](https://www.facebook.com/reel/40885633571023865) |

Altair AI 上傳的約 24 秒直式 Facebook Reel（2026-11-12；Brian 於 2026-11-13 12:59 Asia/Taipei 從 LINE 轉來裸連結 https://www.facebook.com/share/v/1Dtd5T4uCo/，對應 [這則 Reel](https://www.facebook.com/reel/40885633571023865)）。同一上傳者已見 SEQ 0094、0095、0097、0098、0121、0122。說明文是泛用的多 agent 社群管理提案（內容產製、規劃、agent 自動化、成效追蹤），沒有點名產品、repo 或網址；片尾只有「Follow Altair AI for more AI tips and tricks」，是普通追蹤呼籲，與 SEQ 0094、0097、0121 的 Follow 橫幅相同，不是留言換連結，故不標引流。

畫面是風格化暗色科幻 HUD（與 SEQ 0121 同一系列），不是真實產品錄屏，也未出現私人 IP 或本機路徑。標題列寫 FABLE 5.2 AGENT MODE、5 AI AGENTS RUN MY SOCIAL MEDIA、one day, 5 platforms, zero manual posting。主面板標 01 SOCIAL HQ · agents on duty · 5 platforms，並列出研究、內容、排程、互動、分析等職能（另有 platforms · live）：research／trends、content／drafts、scheduler／queued、engage／replies、analytics／lift。中央軌道圖把 FABLE 5.2 放在中間，周圍是 LinkedIn、YouTube、Instagram、X／Twitter、TikTok；agent mode 會從 listening、writing、planning、replying、learning 走到 reporting，時鐘像在走完「一天」。底部有研究趨勢、草稿、週曆排程、平台連結數、留言互動、核准佇列、hashtag 排行、觸及分析、週報、成長分數，以及一則寫在畫面右下的提示詞：「Run my social media like a team of agents. Research trends, draft posts in my voice, schedule at the best times, reply to comments, then report weekly. Ask me before anything sensitive.」（effort: high · tools: browser, scheduler）。核准列寫 nothing sensitive goes out alone。

片尾大標「2 hrs saved / day」「I only approve anything sensitive」，並出現「Fable 5.2 sends me one weekly report. My job is to approve and post less.」週報卡抽幀可見 This week: 14 posts, 38 replies, reach up 212%. Best post: prompt templates。頂列計數會跳到 TRENDS 12、POSTS 14、REPLIES 38、REACH 184K、SAVED 2.0h。這些數字與「零手動發文／每天省兩小時／觸及 +212%」都是動畫裡的宣稱，未驗證。畫面上的 SOCIAL HQ、FABLE 5.2 是這張概念儀表板的標題；Fable 5.2 是 Anthropic 正式型號（見 SEQ 0106、0121），但沒有找到叫 SOCIAL HQ 的官方產品或 repo，也不把這則當成已上線工具的示範。可對照 SEQ 0078（Paperclip：用組織與核准關卡管 agent 團隊）、0113（10 種 AI Employees 角色清單，無實作）、0091（FounderOS／Content Lab 創作者情報系統）、0121（同一上傳者的 Fable 5.2 概念 HUD）。配樂：未標。GIF：0:16–0:21。

![Fable 5.2 SOCIAL HQ 概念儀表板，從觸及統計轉到每天省兩小時與週報](../assets/gifs/v78-fable-social-hq.gif)

### [Machine Learning & AI：所謂 Google 9 頁 Agent Harness Engineering 文件（並非官方 Google PDF）](https://www.facebook.com/reel/1669067301263733)

說明文稱 Google 公布 9 頁 Agent Harness Engineering PDF（Agent = Model + Harness，六步）；畫面是獨立技術筆記第 1 頁，頁尾寫 made by @Mr_Buzzoni。本則未找到官方 Google 的同名 9 頁 PDF。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・可信度中 | — | [影片 88](https://www.facebook.com/reel/1669067301263733) |

Machine Learning & AI 上傳的約 22.5 秒直式 Facebook Reel（2026-11-12；1440×1920；Brian 於 2026-11-13 在對話傳來 [這則 Reel](https://www.facebook.com/reel/1669067301263733)）。越南文說明文稱 Google 剛公布一份 9 頁 PDF，談 Agent Harness Engineering，公式是 Agent = Model + Harness，並列出 6 個步驟：從舊失敗寫出規則；加上 linter、測試等檢查；建立 plan-execute-verify-fix 迴圈；跨 session 保存記憶與狀態；權限與核准控制；以及監看工具、成本、重試與異常。重點是每次失敗要變成以後不再犯的規則。無留言換連結，故不標引流。

畫面全程是同一頁技術筆記的動畫，並未翻到後頁。頁首寫 Production Agent Engineering Practice 2026，標題為 Harness Engineering，副標 Agent = Model + Harness: The 6-Layer Production Playbook，頁尾寫 made by @Mr_Buzzoni、頁碼 1。圖上六層是 GUIDES、SENSORS、AGENTIC LOOP（Plan／Execute／Verify／Fix）、MEMORY、PERMISSIONS、OBSERVABILITY，與說明文的 6 步大致對應。標題旁有 Google 風格的 G 標誌，但出處行寫的是根據 Mitchell Hashimoto 的方法、OpenAI Codex field report、Martin Fowler 的 guides-and-sensors、以及 Anthropic、LangChain、Cursor 等材料整理。

查證（2026-11-13 台北時間）：

- 本則沒有找到由 Google 正式發布、標題為 Agent Harness Engineering 的 9 頁 PDF，因此不把「Google 公布這份 9 頁文件」當成事實
- 畫面這份筆記也不是官方 Google 文件。公開搜尋未能取得可自行點算頁數的檔案；多則獨立評介把它寫成 2026 年 8 月的非官方技術筆記、約 9 頁，且不是會議論文、也不是任何公司的官方文件，故「9 頁」並非本則自行點算
- 頁上 95% 企業 agent 未能上線、同模型 +44、Terminal Bench +25 名、100 萬行零手寫等數字，本則未核對
- Google 另有公開談 harness 的材料，但標題與性質都不同，不可與畫面這份六層手冊當成同一份文件：例如 2026-09-09 Google Developers Blog 的 [The Anatomy of Harness Engineering: How to Evaluate, Iterate, and Guard AI Coding Agents](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/)，以及 Google Research 的 [Industrial Agentic Engineering](https://research.google/pubs/industrial-agentic-engineering/)
- 公式 Agent = Model + Harness 在其他公開文章也常見，本則不把它當成 Google 獨有發表

可對照 SEQ 0004、0069、0078。配樂：未標。

![獨立六層 Harness Engineering 筆記第 1 頁，圖層依序亮起](../assets/gifs/v83-harness-engineering.gif)

### [Altair AI：Claude Code 空資料夾建六部門公司（概念動畫；說明文來自 @birmeya）](https://www.facebook.com/reel/1152801101050169)

風格化 Claude Code 公司資料夾 HUD，按七步從空資料夾走到六個部門與 8:00 Telegram 核准。說明文與 @birmeya 的貼文幾乎逐字相同且未標出處；37 分鐘、20 筆名單與每日簡報皆為動畫宣稱、未驗證。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中 | — | [影片 90](https://www.facebook.com/reel/1152801101050169) |

Altair AI 上傳的約 24 秒直式 Facebook Reel（2026-11-13；1080×1350；Brian 於 2026-11-13 在對話傳來 [這則 Reel](https://www.facebook.com/reel/1152801101050169)）。同一上傳者已見 SEQ 0094、0095、0097、0098、0121、0122、0125。說明文寫晚餐後把空資料夾丟進 Claude Code，37 分鐘後六個部門在早上 8 點用一則 Telegram 叫醒，並列出 7 步：安裝並指向空資料夾、用 5 題寫成最多 150 行的公司手冊（硬規則放最上面）、一次建立 sales／marketing／support／finance／ops／research 六個部門且各有列出輸入與輸出的 README、建立 lead-finder 寫下 20 筆附原因的名單且從不主動聯絡、同時啟動 lead-finder／post-writer／inbox 三個 agent（各鎖在自己的資料夾）並收回一則短摘要、經 MCP 接上 Make 列出可跑的 scenario 再草擬 follow-up、用 Gmail 寄出並記入試算表、最後設定每天 8:00，由 inbox 草擬回覆、analyst 讀昨日、planner 排當日，再用一則 Telegram 列出所有要你點頭的事項。文末「Subscribe to the exclusive content today」連到 Facebook 訂閱頁，再加上片尾 Follow Altair AI for more AI tips and tricks，都是普通訂閱／追蹤呼籲，不是留言換連結，故不標引流。

這段說明文與 [@birmeya 的貼文](https://x.com/birmeya/status/2120904800871096798)幾乎逐字相同，本則沒有標出原作者；Altair AI 只在文末多了訂閱呼籲。畫面是風格化暗色 Claude Code company folder 概念 HUD，不是真實產品錄屏，也沒有 repo 或操作逐字稿（僅配樂、無旁白）。頂列一開始就亮著 QUESTIONS 5、LINES MAX 150、DEPTS 6、LEADS 20，並以 1／7 走到 7／7。中央轉盤依步驟顯示 claude · empty folder、5 questions · CLAUDE.md、6 departments · READMEs、lead-finder · 20 leads、3 agents · 1 summary、Make · Gmail · sheet、inbox · analyst · planner。左上 HANDBOOK 寫 CLAUDE.md，硬規則可見 no email without approval、finance only when asked。六個部門塊在第 3 步長出 README，之後 lead-finder、post-writer、inbox 分別掛上 sales、marketing、support；第 7 步再出現 analyst、planner，SUPPORT 標 DRAFTS、FINANCE 標 YESTERDAY、OPS 標 DAY PLAN。

右上 STAGES 各步標了 Install 5 min、CLAUDE.md 10 min、Departments 2 min、lead-finder 5 min、Parallel run x3（沒有分鐘）、Make MCP 15 min、Autopilot daily（沒有分鐘）。有標分鐘的五段相加是 37，但七步並非都有分鐘數，不能把「全程 37 分鐘」當成已核對的計時。右下 MIN. SETUP 累計為 5→15→17→22（第 5 步仍為 22）→37→37，與這五段分鐘相符，同屬動畫宣稱。

查證（2026-11-13 台北時間）：

- 沒有找到對應的公開 repo
- [Make MCP](https://help.make.com/get-started-with-make-mcp-server) 是真實產品，可把 Make scenario 接到包含 Claude 在內的 MCP 客戶端；本則未核對片中「列出可跑 scenario、用 Gmail 寄出並記入試算表」是否為一次真實執行
- 20 筆名單、37 分鐘建置，以及每天 8:00 用一則 Telegram 做簡報，皆為說明文與動畫裡的宣稱，未驗證

可對照 SEQ 0121、0125（同一上傳者的概念 HUD）、0098（同一上傳者談 Claude Code 分工）、0078（用組織與核准關卡管 agent 團隊）、0117（分部門 agent 與排程的公司系統宣稱）。

互動重現：[空資料夾六部門公司 demo](https://wiki.singularityengine.dev/demos/company-folder-autopilot/)（7 步可逐步操作；名單與信件為虛構資料，不會連網或寄信）。配樂：僅配樂、無旁白。

![第 6 步 Make 鏈轉入第 7 步 Autopilot 與 8:00 Telegram 核准卡](../assets/gifs/v85-company-folder-autopilot.gif)

### [Altair AI：Fable 5.2 四模型一腦任務分流（概念動畫；說明文與畫面不符）](https://www.facebook.com/reel/3438861689623518)

風格化四模型分流板（Fable／Opus／Sonnet／Haiku）與 Prompt Doctor、Night Shift、Bill Autopsy。說明文是未署名轉貼的鏡像提示文案，與畫面不符；帳單與每 1 美元拆分未驗證。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中（說明文與畫面不符） | — | [影片 91](https://www.facebook.com/reel/3438861689623518) |

Altair AI 上傳的約 26 秒直式 Facebook Reel（2026-11-14；1080×1468；Brian 於 2026-11-14 18:38 Asia/Taipei 從 LINE 傳來 [這則分享連結](https://www.facebook.com/share/r/1Fig8c7sAH/)，對應 [這則 Reel](https://www.facebook.com/reel/3438861689623518)）。同一上傳者已見 SEQ 0094、0095、0097、0098、0121、0122、0125、0132。本則依畫面書寫，不依說明文敘事。畫面是風格化暗色 FABLE 5.2 // CLAUDE CODE 概念 HUD，標題 THE BRAIN · TASKS ROUTING · FOUR MODELS · ONE BRAIN，不是真實產品錄屏，也沒有 repo 或操作逐字稿（僅配樂、無旁白）。片尾 Follow Altair AI for more AI tips and tricks，加上說明文末「Subscribe to the exclusive content today」連到 Facebook 訂閱頁，都是普通追蹤／訂閱呼籲，不是留言換連結，故不標引流。

右上 MODEL LANES 把任務分到四條模型車道，標了用途與列表價：Fable 負責 plans · architecture · root causes，標 $8／$40；Opus 負責 complex reasoning · real builds，標 $4／$20；Sonnet 負責 daily coding · reviews · checks，標 $2／$10；Haiku 負責 rename · tag · extract，標 $0.10／$0.50。這些數字與官方 Fable 5.2、Opus 5.5、Sonnet 5.5，以及 Haiku 5.5（prompt 在 10 萬 token 以內那一檔）的列表價相符，見 [官方定價頁](https://platform.claude.com/docs/en/about-claude/pricing)。另有 Advisor、Cache、Subagents 三列：Cache 寫 read at 1/40 of input price · keep the session。查證（2026-11-14 台北時間）：Fable 5.2 的 cache hit 確為輸入價的 0.025 倍（1／40，即 $0.20／MTok）；但 Opus 5.5 與 Sonnet 5.5 的 cache hit 是 0.05 倍（1／20），畫面把 1／40 寫在共用 Cache 列，不能套到所有車道。Advisor 列寫 consulted at decision points，並有 ADVISOR · SONNET ASKS FABLE 與 /advisor fable 字樣；本則未找到叫 Advisor 的獨立產品。官方發表稿把 Advisor 寫成 Fable 5.2 可扮演的角色（Haiku、Sonnet 或 Opus 遇到較難問題時向它諮詢），見 [Claude Fable 5.2 and Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)，並不把畫面上的 /advisor 當成已核對的指令。中央球體把任務從 TASK STACK 路由出去，並寫 THINKING IS FABLE'S JOB, TYPING IS NOT。

PROMPT DOCTOR 標 11 CHECKS · OLD LINES THAT COST YOU，掃描 ~/.claude、CLAUDE.md、skills、agents、memory，可標 DELETE／REWRITE／KEEP，並寫 nothing changes without your yes 與 BACKUP FIRST。NIGHT SHIFT 標 NIGHT-SHIFT.md · AUTO MODE，時間軸從 23:45 先把問題問完，再寫目標與檢查清單，其後是示範用的分支與分段工作。BILL AUTOPSY 標 CCUSAGE · LOCAL LOGS，並有 $/SESSION 長條與佔比、80x less 等句子。[ccusage](https://github.com/ccusage/ccusage) 是真實的本地用量工具，但片中的長條、佔比與 80x less 都是動畫宣稱，未驗證。左下 EVERY $1 ON FABLE 把 1 美元拆成 THINKING 71¢、TYPING 27¢、RENAMES 2¢，同樣未驗證。跑馬燈與底部字條寫 PER TOKEN FABLE = 80x HAIKU，本則把 80× 當口號，不把它當成已量到的省錢倍數。

CORE BENCHMARKS 把 REMOTE LABOR INDEX 動畫到 41.3%，並并列 89.3%、83.5%、49.1%，以及 OPUS 21.3、GPT-6 20.8。查證官方發表稿：Remote Labor Index（High effort）Fable 5.2 為 41.3%、Opus 5.5 為 21.3%、GPT-6 Astra 為 20.8%；OSWorld 2.1（offline set, partial）Fable 5.2 為 89.3%；FrontierCode 2.0（Xhigh effort）Fable 5.2 為 49.1%。跑馬燈的 BENCHCAB 83.5 vs 65.3，與官方 BenchCAD 2.1（Max effort）Fable 5.2 的 83.5、Opus 5.5 的 65.3 相符，只是畫面把名稱寫成 BENCHCAB。

說明文與畫面不符：說明文談的是用一則 Fable 鏡像提示去讀本機 session 歷史、畫出行為肖像與 30 天計畫，並要調高 cleanupPeriodDays；畫面卻是四模型分流板、Prompt Doctor 與帳單解剖。這段說明文與 [@Kuzoxbt 的貼文](https://x.com/Kuzoxbt/status/2121392596970819722)幾乎逐字相同（Altair AI 在開頭多了 f*cking，文末多了訂閱呼籲），本則沒有標出原作者。該則貼文引用 @0xCodila，對應 [這則狀態](https://x.com/0xCodila/status/2120187587209896001)（本則讀到 Kuzoxbt 原文與引用卡，0xCodila 原帖頁面本則未能打開）。說明文裡「預設 30 天會刪掉完整 session、要改 cleanupPeriodDays 紀錄才不會每個月消失」只說對一半：官方 [Manage sessions](https://code.claude.com/docs/en/sessions) 與 [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory) 寫明，cleanupPeriodDays 預設 30 天，session 逐字稿會過期刪除；但 ~/.claude/history.jsonl 在一般情況下會保留到你自行刪除，只有套用 HIPAA 設定時，清理才會一併刪掉超過此天數的 history.jsonl 條目。

可對照 SEQ 0098、0121、0106、0132。

互動重現：[四模型一腦 demo](https://wiki.singularityengine.dev/demos/four-models-one-brain/)（可把任務點選或拖到四條車道；時程與花費為虛構資料，不會連網）。配樂：僅配樂、無旁白。

![四模型分流球體把任務路由到四條車道](../assets/gifs/v86-four-models-one-brain.gif)

### [DeepResource.ai：JEV agent-router 四路研究寫作分流（概念圖；說明文來自 @Flandermaxx）](https://www.facebook.com/reel/1513020620686286)

風格化 jev-agent-router 節點圖，用 TypeSafe Jev 的 Choice／Score／Noul 把研究寫作分成四路。jev-1.13.0 與列表價屬實；單次 4 ms、把 $0.000042 當固定費、1 萬次 $0.02，以及把 GATE 0.85 當官方預設，皆未驗證。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中 | — | [影片 92](https://www.facebook.com/reel/1513020620686286) |

DeepResource.ai 上傳的約 24 秒直式 Facebook Reel（2026-11-13；1440×1800；Brian 於 2026-11-14 19:05 Asia/Taipei 從 LINE 傳來[這則分享連結](https://www.facebook.com/share/v/1EM1MrttCh/)，對應[這則 Reel](https://www.facebook.com/reel/1513020620686286)）。泰文說明文與畫面相符，並註明來自 [@Flandermaxx](https://x.com/Flandermaxx/status/2121315745275543653)（2026-11-13 18:54 UTC，即 2026-11-14 02:54 Asia/Taipei）；說明文是該則貼文的忠實摘要，本則有標出原作者。文末「Link อยู่ในคอมเมนต์」（連結在留言）只是指向，不是留言關鍵字換檔，故不標引流。畫面是風格化暗色節點圖，標題列 jev-agent-router-12（nodes 20、edges 371、bus readers 14），不是真實產品錄屏，也沒有這個 agent-router 的公開產品 repo（僅配樂、無旁白）。左側狀態節點是 goal、notes、evidence、gaps、last_error。中央圖把問題送到 jev-1.13.0 · system_one（標 typed、parallel、no_chat），再寫出三個類型化答案：Choice next_worker（research／write／revise／review）、Score urgency（low 到 critical）、Noul safe_to_run（yes／no），然後進 result.*、queues／或 human review。疊字可見 02 JEV DECIDES、03 CHOICE → WRITE、04 GATE HOLDS、06 CODE ACTS。

查證（2026-11-14 台北時間）：jev-1.13.0 是 TypeSafe 真實的 System One 模型，Choice、Score、Noul 也是官方輸出型別；目前最新是 jev-1.14.0（2026-10-14，另加 Box），見[官方模型頁](https://docs.typesafe.ai/models)。官方列表價為每百萬輸入 token $0.042、輸出免費；畫面 GRAPH COST 面板的 input／M tokens $0.042、output free 與此相符。節點上的 cost_usd 0.000042 等於官方價乘上 1,000 個輸入 token，不是一筆固定手續費。X 貼文寫「1 萬次分流只要 $0.02」與 $0.000042 × 10,000 = $0.42 對不上，也與畫面 GRAPH COST 累計金額對不上（稍後畫面可見約 $0.39）。動畫裡單跳延遲約 4 ms（latency_ms 常見 2、4、5），說明文與 X 寫端到端平均 251 ms，畫面 GRAPH COST 則標 median 246 ms。官方文件寫多數呼叫大約 100 ms（發表文給 70–500 ms、從美西典型接近 100 ms），見 [How to build with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one) 與 [System One 發表文](https://typesafe.ai/blog/introducing-system-one-models-and-jev)，因此 4 ms 與 251／246 ms 都是動畫或上傳者宣稱，不是官方典型值。GATE ≥ 0.85 寫在畫面 chief.py 的 `if answer.confidence >= 0.85`，以及 hold 0.71 → rev 這類紀錄，是使用者政策，不是 TypeSafe 預設。同一段 chief.py 寫 `from typesafe import Client, Choice, Score, Noul`，以及 `Client(model=jev-1.13.0)`；現行官方 Python SDK 是 `from typesafe_sdk import Choice, Noul, Score, TypeSafeClient`（套件 typesafe-sdk，客戶端類別是 TypeSafeClient 不是 Client），見 [Python usage](https://docs.typesafe.ai/sdk/python/usage/basic)，畫面 import 與現行 SDK 不符。說明文還寫 DISPATCH 以緊急程度把 8 個 worker 分到四條佇列，以及 HUMAN REVIEW 先留待簽名、每個狀態存成 JSON、稿件超過審查窗就提醒；這些是作者的流程設計，不是已發表的 TypeSafe 功能。

可對照 SEQ 0120（JEV Engineering 的科幻 FUI 儀表板，是另一個「JEV」名稱，不是 TypeSafe 的 Jev 模型，兩則不要併在一起）。

互動重現：[jev-agent-router 示範](https://wiki.singularityengine.dev/demos/jev-agent-router/)（可調信心門檻、送出示範狀態，看 Choice／Score／Noul 與閘門 hold 或派遣；花費與延遲標成示範數字，不會連網）。配樂：僅配樂、無旁白。

![jev-agent-router 節點圖：Choice／Score／Noul 與閘門分流](../../assets/gifs/v87-jev-agent-router.gif)

### [DeepResource.ai：Claude Code Subagent Tip（Sonnet 寫碼／Haiku swarm／Opus advisor／JEV fork）](https://www.facebook.com/reel/1122824923965641)

概念動畫：Sonnet 主 session 寫碼，Haiku 三人 swarm 掃 repo，Opus 只在關卡審查，JEV 做 fork 分流

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・宣稱待驗證・可信度中 | — | 影片 95 |

DeepResource.ai 上傳的約 22 秒直式 Facebook Reel（2026-11-10 01:00 Asia/Taipei，1080×1350；Brian 於 2026-11-15 從電腦傳來 [reel/1122824923965641](https://www.facebook.com/reel/1122824923965641)）。畫面標題 CLAUDE CODE SUBAGENT TIP，右下角浮水印 X @Bober_smart，是概念看板動畫，不是真實 Claude Code 錄屏。Facebook 說明文為泰文，歸功 @Flandermaxx，並寫 Link อยู่ในคอมเมนต์（連結在留言裡），沒有要留言關鍵字換東西，故不標引流。

構想與 SEQ 0098 相近，再疊上 JEV fork 層：Sonnet 當主 session 寫碼、跑測試、fork 之後回到主線，畫面寫沒有其他 agent 碰 main；Haiku 以三人 swarm（search、grep、audit）各在自己的 worktree 跑，一邊幫主線掃 repo；Opus 當 ON CALL 顧問，讀整場 session、在計畫前與完成前等關卡出聲，平時安靜、不寫碼；JEV 在 fork layer 看 which file／which tool／retry or stop，並把分流寫進 router.jsonl；SPLIT 遇到 same error x2 就打回 Sonnet。

畫面右下角寫 `~/app $ claude --swarm`，但這不是官方 CLI 旗標（查證 2026-11-15 台北時間，官方 CLI 參考與 subagent、Agent Teams 文件未列出 `--swarm`）。官方對等寫法是：主 session 用 `claude --model sonnet`（畫面也有這行）、顧問用 `--advisor opus`、session 內子代理用 `--agents` JSON，並在定義裡設 `model: haiku` 與 `isolation: worktree`；多 session 組隊則是實驗功能，需開啟 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。見 [Create custom subagents](https://code.claude.com/docs/en/sub-agents)、[Agent teams](https://code.claude.com/docs/en/agent-teams) 與 [CLI reference](https://code.claude.com/docs/en/cli-reference)。

本則 Facebook 說明文沒有寫 Anthropic leaked；畫面也沒有這句。若其他轉貼把這套用法寫成 Anthropic 外流，這說得過滿，因為 subagent、`--advisor`、`--agents` 與實驗性 Agent Teams 都已有官方文件。說明文與畫面上的數字（例如約 313k tokens、3 次顧問呼叫、p=0.94／0.80、1,331 forks、7 個信心越線的 fork、測試 4/248 一路加到 248/248）會隨動畫跳動，是示意值，不是實測。若把 JEV 畫成幾乎即時或亞毫秒級分流，也與 TypeSafe 官方多數呼叫約 100 ms 的說明不符，見 SEQ 0134 的查證與 [How to build with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one)。

可對照 SEQ 0098（同一場 session 三模型分工）、0069（官方 Agent Teams）、0134（DeepResource.ai 的 JEV agent-router，同一上傳帳號、說明文同樣歸功 @Flandermaxx）。

互動重現：[claude-code-subagent-tip](https://wiki.singularityengine.dev/demos/claude-code-subagent-tip/)（可點節點圖、Haiku swarm、Opus 關卡、JEV fork 卡、SPLIT、htop 與 router.jsonl；數字為隨機示範，不會連網；畫面的 `claude --swarm` 旁標了官方對等寫法）。配樂：有配樂，曲名未標。

![Claude Code Subagent Tip 看板：節點圖、htop 與 router.jsonl](../../assets/gifs/v90-claude-code-subagent-tip.gif)

### 0140　MIT Professional Education：Applied Agentic AI for Organizational Transformation（8 週線上課）

MIT PE 的 8 週線上課程，講生成式與 agentic AI 如何接到組織流程；所列梯次報名已截止。標籤：可信度高。來源：Facebook 貼文（MIT PE，2026-11-15）。

MIT Professional Education 粉專的公開圖文貼文（https://www.facebook.com/MITProfessionalEducation/posts/gain-insights-to-move-from-ai-experimentation-to-scalable-implementation-across-/1601396092028738/ ；Brian 於 2026-11-15 08:21 Asia/Taipei 經 LINE 傳來短網址 https://www.facebook.com/share/p/1FZ5w5fjGh/）。貼文說明是從 AI 試驗走到可規模化落地，並附宣傳圖。圖上列出四個主題：Generative & Agentic AI、Workflow Automation、Enterprise Integration、Risk & Governance，並標 8 weeks、Online course、NO CODING REQUIRED。沒有要留言關鍵字換東西，故不標引流。這是官方宣傳圖，不是課程錄影。

課程官方頁為 https://professional.mit.edu/course-catalog/applied-agentic-ai-organizational-transformation （查證 2026-11-15 台北時間）。授課講師為 Abel Sanchez、John R. Williams；8 週線上、學費 $3,250、7 個 CEU，頁面寫 no coding required。招生與繳費由 Global Alumni 辦理（官方頁說明它是合作的 ed-tech 公司，負責報名、收款與學員支援）。頁面上列出的梯次是 2026-10-20 至 2026-12-15，報名截止日寫 2026-10-20；以查證當日 2026-11-15 來看，這個梯次的報名已經截止，課程尚在進行。之後是否再開班，以官方頁為準。

宣傳文與官方頁都引用 McKinsey「Generative AI 每年可為全球經濟增加最多 4.4 兆美元」。這是 2023-06-14 報告 The economic potential of generative AI: The next productivity frontier 的區間上限；原文是對 63 個使用情境估每年約 2.6 至 4.4 兆美元，見 https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier 。

本則因宣傳圖是機構行銷素材，故意沒有做 GIF，公開站也不放海報圖。沒有另做互動 demo。配樂：不適用（無影片）。

### 0146　Bekalu Tamene：四種 AI Agent 框架的架構差異（LangGraph／CrewAI／AutoGen／LlamaIndex）（比較圖，非實作錄屏）

一張比較圖對照 LangGraph、CrewAI、AutoGen、LlamaIndex 的編排方式；畫面把 LangChain 和 LangGraph 混在一起，又把可循環的狀態圖寫成 DAG。數字為 2026-11-16 查證快照。AutoGen 官方已封存，後繼是 Microsoft Agent Framework。標籤：比較圖。來源：影片 102。

Bekalu Tamene 上傳的約 15 秒直式 Facebook Reel（1080×1920；info.json 的 timestamp 為 1793869708，即 2026-11-05 09:08:28 UTC、2026-11-05 17:08 Asia/Taipei；upload_date 欄為 20261105，是 UTC 日期，與台北日期同一天）。Brian 於 2026-11-16 18:37 Asia/Taipei 經 LINE 傳來 https://www.facebook.com/share/r/1E8wJckTqQ/ （canonical https://www.facebook.com/reel/1798828088038729）。畫面是對一張靜態比較海報做 Ken Burns 推鏡，不是實作或產品錄屏。海報標題為 AI Agent Frameworks: Architectural Differentiators，分四格介紹 LangChain/Graph、CrewAI、Microsoft AutoGen、LlamaIndex。說明文把它寫成幫你省下數週除錯的快速對照，並請讀者在留言區說自己的專案適合哪一個；這是普通互動呼籲，不是留言關鍵字換東西，故不標引流。片中只有配樂、沒有旁白，逐字稿未提供，曲名未標。本則不收錄海報上的講者職稱列，也沒有做 GIF（這是宣傳比較圖）。四格原文與查證（GitHub API，2026-11-16 晚間台北時間）如下。① LangChain/Graph：畫面寫 Cyclic State Graphs，並接著寫 Stateful, Non-Linear DAGs，Best for complex state management。循環的狀態圖是 LangGraph 的重點，但 DAG 不能有環，「循環的 DAG」這個說法是錯的。原圖把 LangChain 和 LangGraph 混稱；LangGraph 才是這套圖編排，LangChain 是更廣的框架。查證 [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) 為 45,022 星、MIT；同組織的 [langchain](https://github.com/langchain-ai/langchain) 為 149,622 星、MIT。② CrewAI：畫面寫 Hierarchical Orchestration，Structured Manager-Worker delegation，並說 Best for linear, task-oriented teams。它確實有經理／員工式的層級委派，但也支援順序流程，並不是只有線性編排。查證 [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) 為 60,982 星、MIT。③ Microsoft AutoGen：畫面寫 Conversational Groups，Multi-Agent Chats & Debates。多 agent 對話與協作是它原本的定位，但官方 [microsoft/autogen](https://github.com/microsoft/autogen) 的 README 寫已封存、不再維護，後繼是 [Microsoft Agent Framework](https://github.com/microsoft/agent-framework)。查證 autogen 為 61,869 星、CC-BY-4.0，已封存；agent-framework 為 14,705 星、MIT。④ LlamaIndex：畫面寫 Data Agents 與 RAG-First Data Retrieval，Best for context-heavy search applications。資料優先、偏 RAG 與檢索是合理的對照，但說明文稱它是 data-heavy 應用的 gold standard，這是行銷語句，本則未查核。查證 [run-llama/llama_index](https://github.com/run-llama/llama_index) 為 52,921 星、MIT。說明文所說的 save you weeks of debugging，本則也無法查核。可對照 SEQ 0048（Agentic AI 實作速查心智圖，同樣是一張架構全景圖，細節不宜照抄）與 SEQ 0072（用 LangGraph 做 PDF 問答的範本）。SkillSpector 掃描未做：這些是大型既有框架，不是 skill／MCP 包。互動重現：https://wiki.singularityengine.dev/demos/agent-framework-differentiators/ （四張可點卡片與示意動畫，採用更正後的說法；這不是原海報複製，也不會連網）。配樂：有配樂、無旁白，曲名未標。

互動 Demo：[agent-framework-differentiators](https://wiki.singularityengine.dev/demos/agent-framework-differentiators/)

### 0152　irongiantXBT：Diogo Almeida《Jev Engineering for Coding Agents》工作筆記第 1 頁（動畫，非實作錄屏）

直式動畫只展示 Diogo Almeida 2026 年 11 月工作筆記第 1 頁：把編碼迴圈裡五個型別決策（Score／Choice／Noul）從 frontier 模型拿開。頁首 400 倍、200 倍與每月 $51 是筆記自己的 Table I 算法；Jev 單價寫每百萬 token $0.08，與 2026-11-17 官方 $0.042 不符。轉貼另引 AnnatarXBT 一篇 Fable 5.2 文章，不是同一份文件。來源：影片 108。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 工作筆記動畫・數字待核對 | — | [影片 108](https://x.com/irongiantXBT/status/2122433777943396737) |

Iron Giant（@irongiantXBT）上傳的約 24 秒直式 X 影片（1800×2400；2026-11-17 04:57 Asia/Taipei）。Brian 於 2026-11-17 18:05 Asia/Taipei 經 LINE 傳來。帳號名稱帶 XBT，但這則是編碼 agent harness 說明，不是交易內容，也沒有錢包字串。沒有要留言關鍵字換檔，故不標引流。畫面是對一份 PDF 第 1 頁做推近拉遠，不是實作錄屏。只有配樂、沒有旁白，曲名未標。

頁眉寫 2026 Working Note on Jev Engineering Practice，日期 November 2026，頁碼 1。標題 Jev Engineering for Coding Agents，副標 Five Typed Decisions Around Every Loop, and What They Take Off the Frontier Model。作者列 Diogo Almeida，Founder, Jev • co-author of InstructGPT。查證：InstructGPT 論文（[arXiv 2203.02155](https://arxiv.org/abs/2203.02155)）作者名單確有 Diogo Almeida，並標為主要作者之一；TypeSafe 官方介紹他為創辦人兼 CEO，Jev 是 TypeSafe 的 System One 模型。

頁首四格與 Table I（frontier cached／cold prefix／cheap llm／jev）的 400×、200×（4.8 s → 24 ms）與每月 $51，是筆記用自訂假設算的：frontier 重讀 160,000 token，Jev 讀 40,000 token，並把 Jev 寫成每百萬 token $0.08、輸出免費。2026-11-17 查 [官方模型頁](https://docs.typesafe.ai/models)，Jev 為每百萬輸入 token $0.042、輸出免費，與 $0.08 不符；官方多數呼叫約 70–500 ms，筆記寫 24 ms。畫面程式 `client.system_one(...)` 應視為示意，現行 SDK 是 TypeSafeClient。

這則貼文沒有附上該 PDF 的下載連結，另引 @AnnatarXBT 的 Fable 5.2 文章，不是同一份文件。網路上另有一份 2026 年 9 月、12 頁的獨立整理稿，封面寫明未獲 TypeSafe 背書，不要把它當成這一頁的原件。可對照 SEQ 0134、0137；SEQ 0120 的「JEV Engineering」是另一個儀表板，不要併在一起。SkillSpector 不適用。

互動重現：[jev-coding-loop](https://wiki.singularityengine.dev/demos/jev-coding-loop/)（可逐步走完五個型別決策與一次寫碼；Table I 標成筆記原文。不是原頁翻製，不會連網）。本則沒有做 GIF（來源是帶作者名與論文式版面的工作筆記頁）。

### 0156　0xwhrrari：Anthropic 多代理研究系統六要點（講解卡，附作者自己的 Claude Code 提示）

把 2025-06-13 Anthropic〈How we built our multi-agent research system〉整理成六塊。官方寫 token 用量解釋 80% 表現變異，3–5 個子代理並行可把複雜查詢研究時間最多縮短約 90%；另有一項內部評測是比單一 Opus 4 高出 90.2%，不要混為一談。片中 20 行提示是作者寫給 Claude Code、並標了 Fable 5.2 的濃縮版，不是官方 Cookbook 原文。來源：影片 112。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫 | — | [影片 112](https://x.com/0xwhrrari/status/2125973796079218926) |

0xwhrrari（顯示名稱 rari🈀，Harness Notes）約 24.0 秒直式影片（1800×2600；2026-11-26 23:23 Asia/Taipei）。Brian 於 2026-11-27 15:33:00 Asia/Taipei 經 LINE 傳來 https://x.com/0xwhrrari/status/2125973796079218926/video/1?a=_rMIyX-oM5mfcykGDt8&s=19 ，對應 https://x.com/0xwhrrari/status/2125973796079218926 ，沒有備註。畫面是一張「Harness Notes / November 2026」講解卡，標題 One Lead Agent, Parallel Subagents: Research Time Cut by Up to 90%，六塊圖與一段 20 行提示會依序被框起來，不是現場跑研究系統，也不是演講。片中沒有留言換檔，20 行提示已寫在畫面裡，不標引流。有持續配樂，曲名未標；未另做逐字聽寫。貼文也寫 independent notes, not affiliated with Anthropic。

貼文長文把這六塊寫成：tokens are the score、fan out in parallel、scale effort to the question、start wide then narrow、files not telephone、pay 15x only when it pays，並說已收成一段可丟進 Claude Code 的提示。文末 Then read the article below 引用的是作者 2026-11-05 的另一則帖 [status/2118327478250840140](https://x.com/0xwhrrari/status/2118327478250840140)（講 harness、loop 與 graph，連到 [X Article](https://x.com/i/article/2118252167026864128)），不是 Anthropic 原文。畫面頁腳來源寫 anthropic.com/engineering/multi-agent-research-system，2026-11-27 查證會 308 轉到現行頁 [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)（2025-06-13，作者 Jeremy Hadfield、Barry Zhang、Kenneth Lien、Florian Scholz、Jeremy Fox、Daniel Ford）。

查證（2026-11-27 台北時間）與原文相符的部分：BrowseComp 裡 token 用量單獨解釋 80% 的表現變異，加上工具呼叫次數與模型選擇共解釋 95%；主代理一次派出 3–5 個子代理、每個再並行呼叫 3 個以上工具，原文寫可把複雜查詢的研究時間最多縮短約 90%，並在數分鐘而不是數小時內做完更多工作；力度為簡單事實 1 個代理、3–10 次呼叫，比較題 2–4 個子代理、各 10–15 次，複雜研究 10 個以上，早期曾出現簡單題派出 50 個子代理；先短而廣再縮小範圍；子代理把產出存檔、只交回輕量參照；一般 agent 約 4 倍對話 token，多代理約 15 倍，多數寫程式任務能真正並行的部分比研究少。另外還有一個不同的數字：Opus 4 主代理加 Sonnet 4 子代理，在內部研究評測上比單一 Opus 4 高出 90.2%。標題強調的是研究時間，不要和這項評測分數混為一談。

片中 20 行提示標 for Fable 5.2 in Claude Code，並有畫面示意指令 `claude -p 「research [QUESTION]」`。這是作者濃縮版，不是官方 Cookbook 原文；官方文末寫範例見 [claude-cookbooks](https://github.com/anthropics/claude-cookbooks)。Fable 5.2 是作者標示，不是本則已核到的官方模型名稱；可對照 SEQ 0150、0133，不要合併。也可對照 SEQ 0069（官方 Agent Teams）與 SEQ 0137（另一則 subagent 概念動畫），不要合併。SkillSpector 不適用：沒有找到作者公開的 skill 倉庫。

互動重現：[multi-agent-research-parts](https://wiki.singularityengine.dev/demos/multi-agent-research-parts/)（可逐步走完六點，並標出兩個 90% 的差別；不整段抄寫提示，不會代為啟動研究代理）。GIF：約 7.0–13.5 秒，六塊圖依序被框起，已裁掉下方 20 行提示（[v101-multi-agent-research-parts.gif](https://wiki.singularityengine.dev/assets/gifs/v101-multi-agent-research-parts.gif)）。

![講解卡上六塊圖依序被框起，已裁掉下方提示全文](../assets/gifs/v101-multi-agent-research-parts.gif)

### 0160　Altair AI：Andrew Ng 的 OpenWorker 桌面助手概念儀表板（andrewyng/openworker；4,000 美元月薪是說明文宣稱）

暗色概念儀表板介紹 andrewyng/openworker：把筆記做成 brief、排程早報與週報、連 Slack／日曆／程式碼審查，並以核准閘門與 NVIDIA OpenShell 沙箱處理風險操作。這是 Altair 概念 HUD，不是官方產品錄屏。倉庫與多數功能說明查得到；畫面 19.7K 星略舊，4,000 美元月薪與儀表板上的時數、核准百分比是宣稱，未查到官方出處。來源：影片 116。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度中（月薪與儀表板數字為宣稱） | 20,162 | [影片 116](https://www.facebook.com/reel/1156537100691883) |

Altair AI 上傳的約 25.0 秒直式 Facebook Reel（1080×1350、30 fps；info.json 的 timestamp 為 1796316722，即 2026-12-03 16:52:02 UTC、2026-12-04 00:52:02 Asia/Taipei；upload_date 欄為 20261203）。Brian 於 2026-12-04 18:09 Asia/Taipei 在對話傳來 https://www.facebook.com/reel/1156537100691883 ，沒有經 LINE，也沒有備註。畫面是風格化暗色概念儀表板，標題寫 andrewyng // OPENWORKER，並標 LOCAL-FIRST AGENT、APPROVAL GATE、DOES THE WORK NOT THE CHAT，不是官方產品或操作錄屏。底部 Altair AI | Follow Altair AI for more tips & tricks，以及橘色 SAVE IT，是普通追蹤／收藏呼籲，沒有要留言關鍵字換檔，故不標引流。說明文與畫面主題相符。

說明文稱 Andrew Ng 把價值每月 4,000 美元的助手免費放到 GitHub；OpenWorker 有 19.7K 星，跳過聊天、直接做事；能把筆記做成 brief／文件／報告，送 Slack、更新日曆、審查程式碼，並自動交出早報與週報；風險操作先問你，預設未經核准不執行，風險指令鎖在 NVIDIA 沙箱；可用 Claude、GPT、Gemini 或免費本機模型，接上 25+ 應用；要用在自己的應用就執行 `npx @openworkerai/openworker-harness-builder --agent claude --project .`；不是工程師可從倉庫下載 Mac／Windows 桌面應用。

畫面頂列固定寫 19.7K 星、2.8K fork、CONNECT 25+，核准百分比在約 96.01% 到 96.30% 間跳動。中央是工作漏斗（IN notes／slack／calendar／code，OUT brief／doc／report／reply）；右側即時任務會輪播 notes→finished brief、草稿文件、Slack 回覆、日曆改期（ASK）、Gmail 發票（ASK）、shell `rm -rf`（LOCK）、審查 PR #412 等示意列。另有 MODEL MIX（Claude／GPT／Gemini／Local）、DECISION TRACE、CONNECTOR CALLS，以及 NVIDIA OPENSHELL 面板。左上工作時數從約 +413 小時累加到 +437 小時、AUTO 約 96.1% 等，都是 HUD 示意數字，不是可核的產品遙測。底部指令列會打出與說明文相同的 npx 指令。

查證（2026-12-04 傍晚 Asia/Taipei，GitHub API、原始檔與公開頁）：

官方倉庫為 [andrewyng/openworker](https://github.com/andrewyng/openworker)，擁有者是 GitHub 使用者 andrewyng（顯示名稱 Andrew Ng，個人頁連結 [andrewng.org](http://andrewng.org)），MIT，未封存。當日 20,162 星、2,899 個 fork、135 個 watch；倉庫建立於 2026-07-20，最近推送 2026-12-04 06:07:15 UTC（14:07:15 Asia/Taipei），預設分支 main 的 HEAD 為 83dc779b。畫面 19.7K 星與當日星數方向相符但略舊；2.8K fork 與 2,899 接近。官網 [openworker.com](https://openworker.com) 標題為 OpenWorker — Put AI to work.，當日頁面也寫 20.1k，與 API 較近。

說明文「價值每月 4,000 美元」在 README、發行說明與官網首頁文案中都沒有出現，視為說明文宣稱，不是官方標價。「跳過聊天、直接做事」是行銷用語；官網示範流程仍有 Approve／Not now 的核准步驟。README 把產品寫成 Desktop App 加 Harness SDK，並註明桌面應用仍在 open beta。

「把筆記做成 brief／文件／報告」與「連 GitHub、Slack、email、日曆」可對上 README 的用途表；也可在 Slack 用 @OpenWorker 交辦。「排程早報與週報」可對上 README 原句 Schedule morning briefs, weekly reports and other repeatable tasks, with transcripts to review；說明文寫 on autopilot 是簡化，官方仍把未值守的詢問留在 inbox 等人回答，且未值守不會自行核准。本則未實機重測。

核准閘門：README「Governed by design」寫 Actions are approval-gated by default，另有不可降低的危險操作底線，以及可選的 auto-approve。說明文「預設未經核准什麼都不跑」方向對，但比文件簡略。NVIDIA 沙箱：指令與檔案工具可在 [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) 裡跑，一個 agent 一個 Linux 容器，連線器留在沙箱外；macOS 可用系統內建沙箱、Windows 用看不到個人設定檔的本機帳戶。沙箱是可選能力，不是畫面那種永遠鎖死的產品錄屏。

模型：README 寫可接 OpenAI、Anthropic、Google Gemini、OpenRouter，或經 Ollama、LM Studio、llama.cpp、vLLM 跑本機模型，與畫面及說明文方向相符。「免費本機模型」取決於你自己準備的模型。「25+ connectors」是 README 架構圖的原文，本則未逐一盤點。畫面 CONNECTOR CALLS 點名 Slack、GCal、Gmail、GitHub、Notion、Drive、Jira，只是示意。

說明文中的 `npx @openworkerai/openworker-harness-builder --agent claude --project .` 與 `skills/README.md` 完全相同；npm 套件存在，當日 latest 為 0.1.0-beta.9，MIT。桌面應用：README 提供 macOS（Apple Silicon，signed & notarized）與 Windows 10/11 x64 下載（download.openworker.com），並寫 Windows 安裝檔尚未程式碼簽章，SmartScreen 會警告。GitHub 最新發行版 v0.3.1（2026-10-05）另外也有 Linux 與 Intel Mac 安裝檔，說明文沒提到 Linux。應用宣稱會自動更新，本則不把現行安裝檔等同於那個標籤。

SkillSpector 靜態掃描（2026-12-04 台北時間，skillspector 2.12.0，`scan --no-llm`，commit 83dc779b）：只掃官方 agent skill `skills/openworker-harness-builder`，沒有把整份桌面應用／SDK 當單一 skill 掃。issues 23（HIGH 4、MEDIUM 16、LOW 3）；risk score 57、severity HIGH、recommendation DO_NOT_INSTALL、max_issue_severity HIGH；覆蓋率 94.1%（17 個元件中 16 個完整、1 個部分，狀態 partial）。這是 pattern 命中，DO_NOT_INSTALL 不是惡意軟體證明。抽查 4 則 HIGH：都在說明文件裡提到 `~/.env` 或 access tokens，不是可執行的洩漏程式。Dockerfile 裡被標成 `rm -rf /` 的實際是清理 apt 清單的 `rm -rf /var/lib/apt/lists/*`。多數 MEDIUM 是文件在說明官方的 auto-approve 選項。

可對照同一上傳帳號的其他概念儀表板（例如 SEQ 0158），題材不同，不要合併；SEQ 0099 只在別則裡提到 Andrew Ng 的課程，不是 OpenWorker，也不要合併。互動重現：[openworker-desktop-facts](https://wiki.singularityengine.dev/demos/openworker-desktop-facts/)（查核卡，對照說明文、畫面與官方文件，不會代為安裝或連到你的 Slack／日曆）。配樂：有配樂（loudness range 約 7.6 LU，true peak 約 -0.8 dBFS），曲名未標；未另做逐字聽寫。GIF：四張關鍵畫面，取自約 3、7、15、20 秒，可見工作漏斗、即時任務與 NVIDIA OpenShell 面板；已裁掉底部 Follow 橫幅，保留 SAVE IT（[v105-openworker-desktop-facts.gif](https://wiki.singularityengine.dev/assets/gifs/v105-openworker-desktop-facts.gif)）。

![OpenWorker 概念儀表板的工作漏斗、即時任務與 NVIDIA OpenShell 面板](../assets/gifs/v105-openworker-desktop-facts.gif)

### 0168　⚠️ [hayderdotdev：Harness² 讓 AI agent 遞迴改進自己的執行設定（google-research/harness2；⚠️ 留言「HARNESS」換設定指南）](https://github.com/google-research/harness2) ⚠️

hayderdotdev 的約 51 秒 Reel，以 3D 機器人動畫介紹 Harness²（google-research/harness2）：模型本身不變，而是測試並改進模型外圍的執行設定（harness，包含提示、工具、記憶、skills 等），並把每次改進的經驗累積下來給之後的任務用。說明文要留言「HARNESS」才給 setup guide，屬引流；GitHub 倉庫與論文可直接開啟。與 SEQ 0130（所謂 Google 9 頁 Agent Harness Engineering 文件）題材相近但不是同一份東西，不合併。來源：影片 124。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・動畫講解・可信度中高（倉庫、Apache-2.0、論文作者單位與 +11.5 分都對得上 README／論文；畫面星數動畫已過時） | 27,918（2026-12-11；畫面 27,049） | ⚠️ [影片 124](https://www.facebook.com/reel/1010563482130010) ⚠️ |

hayderdotdev 上傳的約 51.0 秒直式 Facebook 影片（1080×1920、30 fps、AV1；info.json 的 timestamp 為 1796844676，即 2026-12-09 19:31:16 UTC、2026-12-10 03:31:16 Asia/Taipei；upload_date 欄為 20261209）。Brian 在對話傳來 [分享連結](https://www.facebook.com/share/r/1DE6r4Z7dx/)，沒有經 LINE；解析後的影片 id 為 1010563482130010，對應 [這則 Reel](https://www.facebook.com/reel/1010563482130010)。有旁白（積分響度 −14.1 LUFS，LRA 1.6 LU），曲名未標，未另做逐字聽寫。

說明文：Your AI agent can rewrite its own setup now 🧰。列出 Open source, from Google researchers；The model stays the same；The setup around it gets tested and improved；Real runs use paid model calls。結尾 Comment HARNESS and I'll send you the setup guide. 片尾畫面也有留言框打 harness，接著出現一則私訊畫面：「Here's your setup guide」、Harness²、Setup guide 按鈕。這是留言關鍵字換指南，屬引流，故標 ⚠️。公開來源可直接開啟：[google-research/harness2](https://github.com/google-research/harness2)、[論文 arXiv:2610.14224](https://arxiv.org/abs/2610.14224)、[專案網站 harness2.github.io](https://harness2.github.io/)。README 的 Install 與 [setup guide](https://github.com/google-research/harness2/blob/main/docs/SETUP.md) 也是公開的。

畫面：GitHub 頁 google-research／harness2，側欄 Apache-2.0 license、27.0k stars；星數動畫從 2,178 跳到 27,049。標題字卡 It's called Harness²，副標 Recursive Agent Harnessing for an Open World。動畫以機器人為主角，字幕出現 first does、that same、After that it、the right、what it learned、starts from、a single、by up to、The code。中段成績畫面引用 README 原文：Across three professional benchmarks and four model–harness configurations, a single Harness² step improves GLM-5 and Gemini 3.5 Flash over their base harnesses, with gains of up to 11.5 points on WorkBuddy-Bench…，大字 +11.5 pts。示範畫面顯示 $ harness2-demo --output runs/demo --k 2，上方是 README 的 The local demo runs both recursion modes with deterministic editors and real Python executions. It requires no model credentials. 程式畫面可見 paid model 與 Codex or OpenCode 字樣。

查證（2026-12-11 台北時間，GitHub API、README、arXiv 與 Hugging Face 論文頁）：

- [google-research/harness2](https://github.com/google-research/harness2) 存在、未封存，Apache-2.0，27,918 星、2,788 個 fork；建立於 2026-10-06。開源：對得上。

- 星數：畫面側欄 27.0k，動畫停在 27,049；今天是 27,918。畫面數字已過時。

- 來自 Google 研究者：論文作者單位寫 Northwestern University 與 Google Cloud AI Research，第一作者註明在 Google Cloud AI Research 實習期間完成這項工作。README 的 Disclaimer 寫 This is not an officially supported Google product. 所以「from Google researchers」大致成立，但不是 Google 官方支援的產品。

- 模型不變、改進外圍設定：README 寫 harness 是模型周圍讓它能當 agent 運作的系統（提示、工具、記憶、skills、編排等），Harness² 在保持模型權重不變的情況下做兩層遞迴：任務層用 Propose–Probe–Compose 改進當前任務的執行 harness；harnessing 層把採用的 harness 與有證據支持的經驗更新到持續的 improvement harness。可編輯的元件有八個：system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins。與說明文相符。本則沒有實際執行。

- +11.5 分：README 與論文摘要都寫單一步驟最多在 WorkBuddy-Bench 提升 11.5 分、JobBench 4.5 分、LAB 部分通過率 11.8 個百分點。與畫面 +11.5 pts 相符。這是作者自報的基準測試結果，本則沒有重跑。

- 真實執行要付費呼叫模型：README 寫 Model-backed runs incur API costs，並說本機 demo 不需要模型憑證。與說明文相符。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-11 台北時間），掃整份倉庫（140 個檔，含 third_party 與 tests）：score 100、CRITICAL、DO_NOT_INSTALL；issues 123（CRITICAL 4、HIGH 39、MEDIUM 59、LOW 21）；覆蓋率 97.0%（133 個元件中 129 個完整，partial）。4 則 CRITICAL 都是 AST8，位於 tests/ 底下的測試檔。46 則命中在 third_party/。這是規則與模式命中，DO_NOT_INSTALL 不是惡意程式的證明。

互動重現：[harness2-recursive-harness-facts](https://wiki.singularityengine.dev/demos/harness2-recursive-harness-facts/)（查核卡；不會代為留言或安裝）。GIF：約 6 秒 It's called Harness²、約 16 秒 Its memory、約 30 秒 a better setup、約 40 秒 +11.5 pts 成績畫面；已略過片尾留言 harness 卡。token 用量未提供。

![It's called Harness²、記憶、better setup 與 +11.5 pts 成績畫面](../assets/gifs/v113-harness2-recursive-harness.gif)

### 0170　[@cnemalek：Anthropic「第二大腦」七個 GitHub repo 清單（附的影片是無關的公司資料夾概念動畫）](https://x.com/cnemalek/status/2131004272460382438)

@cnemalek 在 X 發的阿拉伯文長貼文，說 Anthropic 團隊悄悄在 GitHub 公開了 Claude Code 的內部工作，全部免費，並稱為「第二大腦」：七個倉庫，不用範本、不用設定精靈，clone 下來 Claude Code 就有 Anthropic 團隊的知識。貼文分兩組列出：Anthropic 自家三個，社群四個。貼文附的 24 秒影片與這份清單無關，是 Claude Code 公司資料夾的概念動畫，和影片 90（SEQ 0132）是同一段畫面。貼文沒有要求留言或追蹤換連結，連結全部是公開的 GitHub 頁面，所以不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 貼文清單・倉庫皆為公開真實倉庫・說明多數對得上・影片與文字不符・可信度中 | 見下列七個倉庫（2026-12-11） | [影片 126](https://x.com/cnemalek/status/2131004272460382438) |

貼文時間 2026-12-10 20:33（Asia/Taipei；X 資料為 2026-12-10T12:33:05Z）。2026-12-11 讀取時，X 顯示約 2,389 個讚、273 次轉發、4,304 個書籤、264,612 次曝光、35 則回覆。長文取自 X 連結的完整內文（note_tweet），不是只有開頭 280 字。

貼文列的七個倉庫，星數、授權與狀態取自 GitHub 公開頁面與 API（2026-12-11 台北時間，皆未封存）：

- [anthropics/claude-code](https://github.com/anthropics/claude-code)：Anthropic 的組織，158,947 星。貼文說「從 v2.1.198 起子代理預設平行執行」。
- [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks)：Anthropic 的組織，56,084 星，MIT。貼文說有 Orchestrator-Subagents 模式的可執行筆記本。
- [anthropics/skills](https://github.com/anthropics/skills)：Anthropic 的組織，206,920 星。貼文說是 Anthropic 團隊與 Claude 一起用的技能資料夾（PDF、文件、簡報）。
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)：社群，MIT，27,139 星。貼文說有 100 多個專用子代理。
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)：社群，MIT，61,731 星。貼文說超過 53K 星。
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)：社群，MIT，46,161 星。貼文說超過 28K 星。
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)：92,752 星，授權欄為 NOASSERTION。貼文說有 20 多個 MCP 伺服器。

查證（2026-12-11 台北時間，貼文長文、GitHub API 與頁面、claude-code 的 CHANGELOG；沒有實際 clone 後執行任何程式）：

- 七個倉庫都存在、公開、未封存，且前三個確實在 anthropics 組織下。屬實。
- 「Anthropic 悄悄公開內部工作」：anthropics 組織的 claude-code、claude-cookbooks、skills 都是 Anthropic 自己維護的公開倉庫，但貼文沒有證據說它們是「內部工作」或「悄悄」公開，這是貼文的說法，未驗證。
- 「v2.1.198 起子代理預設平行」：部分屬實。claude-code 的 CHANGELOG 2.1.198 寫的是 Subagents now run in the background by default（預設在背景執行，Claude 可繼續工作），不是「平行」。同一版的條目沒有提到平行。
- 「Opus 5.5」：屬實。CHANGELOG 2.1.345 有 Opus 5.5 的字樣。貼文說有人還在用 Opus 5.5 開空白對話，這是貼文的口氣，不是可查證的資料。
- 「claude-cookbooks 有 Orchestrator-Subagents 模式」：大致對得上。倉庫的 patterns/agents/ 下有 orchestrator_workers.ipynb、async_multi_agent_orchestration.ipynb 與 README（Building Effective Agents 的參考實作）；貼文說「和文章同一份程式碼」，文章沒有附上，無法比對。
- 「anthropics/skills 是 Anthropic 團隊自己用的技能」：部分。倉庫 README 與目錄存在，內容含文件類技能，但「團隊自己在用」沒有查到公開說明，未驗證。
- 「VoltAgent 100 多個專用子代理」：屬實。categories 目錄下有 166 個代理檔、README 列出 170 個項目。放進 .claude/agents 即可使用的做法，是該倉庫 README 的用法，這裡未實際執行。
- crewAI「超過 53K 星」、LangGraph「超過 28K 星」：下限成立，但數字已偏舊，實測為 61,731 與 46,161。
- modelcontextprotocol/servers「20 多個 MCP 伺服器」：不成立。README 寫明這個倉庫只放 MCP 指導小組維護的少數參考伺服器，src/ 現有 7 個（everything、fetch、filesystem、git、memory、sequentialthinking、time），其餘已移到 servers-archived。
- 「七個倉庫就是第二大腦」「差距到一月就結束」：貼文的比喻與預測，沒有可驗證的依據。
- 影片：24 秒、1080×1350、沒有音訊，內容是 Claude Code 公司資料夾概念動畫，七步、六個部門、5→17→22→37 分鐘計時、最後 7/7 Autopilot 與 Telegram 核准。與清單的任何倉庫都沒有關係，與影片 90（SEQ 0132，Altair AI）是同一段素材。影片中的 37 分鐘、20 筆名單等數字是動畫宣稱，不是量測。
- 沒有逐字稿：影片無聲音，也沒有字幕。

SkillSpector 2.12.0 `--no-llm`（只跑規則與模式，結果只是模式命中；DO_NOT_INSTALL 不是惡意程式的證明；沒有重跑任何程式）。只掃了兩個以文字與技能內容為主的倉庫，其餘三個是大型程式專案或已知產品倉庫，沒有逐一掃描：

- anthropics/skills（commit c82f95b）：414 個元件，掃描 367 個（覆蓋 88.6%，部分檔案只掃了一部分），196 個命中（HIGH 57、MEDIUM 122、LOW 17），主要是 Data Exfiltration（74）、Excessive Agency（41）、Privilege Escalation（21）、Dangerous Code Execution（16）。分數 100／CRITICAL／DO_NOT_INSTALL，來自整個倉庫的範例腳本與文件類技能的寫檔、呼叫外部程式等模式。
- VoltAgent/awesome-claude-code-subagents：202 個元件全數掃描，14 個命中（HIGH 6、MEDIUM 4、LOW 4），多為 Excessive Agency（4）、Data Exfiltration（3）。同樣是 100／CRITICAL／DO_NOT_INSTALL。
- 其餘五個倉庫沒有掃描。若要使用，建議只裝需要的單一技能或單一子代理，先讀過內容，不要整個倉庫 clone 進專案。

相近的條目：SEQ 0109（15 個 agent team 的 GitHub repo）與 SEQ 0132（同一段公司資料夾概念動畫，另一來源）。主題與素材相近，但來源與內容不同，不合併。

互動重現：[seven-repos-claim-check](https://wiki.singularityengine.dev/demos/seven-repos-claim-check/)（七個倉庫與宣稱的查核卡，不會安裝或 clone 任何東西）。GIF：約 1 秒 1/7 安裝、約 8 秒 3/7 六部門、約 16 秒 6/7 Make MCP、約 23 秒 7/7 Autopilot 四格，是貼文附的概念動畫，不是倉庫畫面。token 用量未提供。

![貼文附的 Claude Code 公司資料夾概念動畫，四個步驟畫面](../assets/gifs/v115-x-cnemalek-seven-repos.gif)

### 0175　⚠️ [Luke Builds AI：Azaris（Jarvis 背後的託管式多模型 agent 平台）一鍵換模型、記憶跟著走（⚠️ 留言「Azaris」換連結）](https://azaris.ai) ⚠️

Luke Builds AI 的約 72 秒 Reel：他說「很多人問 Jarvis 怎麼跑的」，這次直接展示 Jarvis 背後的平台 Azaris（azaris.ai）。畫面是對著螢幕拍的 Azaris 網頁版：左側是他的一排 agent，輸入框下方的模型選單目前是 GPT-6.1 Sol，展開後可選 Anthropic 的 Claude 系列、xAI 的 Grok、DeepSeek 等；再展開「How do you want to talk to Jarvis?」（Telegram、iMessage、WhatsApp、WhatsApp Business、Discord、Slack、Buzz）、整合清單，最後切到全螢幕語音介面，Jarvis 開口自我介紹。說明文最後要留言「Azaris」才私訊連結，屬引流，故標 ⚠️；平台與文件都是公開網站，條目直接連到 azaris.ai，不需留言。這是 Azaris 共同創辦人自己的產品宣傳，Reel 本身沒有講明這層關係（他的較長 YouTube 影片說明有寫）。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・產品導覽・可信度中（平台、模型選單、通道與「1,000+ 工具」對得上官方頁；「任何模型」「記憶一鍵跟著走」只有畫面與官方文字、沒有實測；「免費」其實是 3 天試用，之後每月 97 美元） | 不適用（閉源 SaaS，沒有公開倉庫） | ⚠️ [影片 131](https://www.facebook.com/reel/1782242676390235) ⚠️ |

Luke Builds AI 上傳的約 72.4 秒直式 Facebook 影片（1080×1920、AV1；info.json 的 timestamp 為 1793489709，即 2026-10-31 23:35:09 UTC、2026-11-01 07:35:09 Asia/Taipei；upload_date 欄為 20261031；info.json 的 view_count 為 31,535，影片標題欄寫 65K views・987 reactions）。Brian 在對話傳來連結 https://www.facebook.com/reel/1782242676390235，沒有經 LINE。有音訊（積分響度 −14.1 LUFS），有燒進畫面的逐字英文字幕。逐字稿是用箱子上的 faster-whisper（small 模型）自動聽寫，再對照字幕與同一支影片在 YouTube 的公開自動字幕（[Luke Builds AI 的 YouTube 版](https://www.youtube.com/watch?v=XUA0EfcbRfw)）；自動聽寫可能有小錯字，下面只引大意。

說明文：Many of you asked for it, so I am finally showing you how Jarvis actually runs. I can switch him between GPT-6.1, Claude, Grok, DeepSeek, pretty much any model. I just need to do one click and all his memory and everything he knows about how I work comes with him. 結尾 Comment 「Azaris」 and I’ll send you the link.（留言「Azaris」換連結）。標籤 #jarvis #aiagents #azaris。

旁白大意：很多人問怎麼擁有自己的 Jarvis，今天展示背後的平台 Azaris；它像 Grok Bot 一樣左側列出所有 agent（自動字幕把這個名字轉成 Grockbots／Rockbot，確切說的是哪個產品無法從字幕確認），但說自己「完全不綁模型」；現在 Jarvis 跑在 GPT-6.1 Sol，可以改選任何 Claude、Grok、DeepSeek 模型；每個 agent 有自己的電話號碼，可傳訊、可叫它打電話給你（走 iMessage 整合），另有 Slack、Telegram、WhatsApp、Discord；有超過一千種工具可接；開語音全螢幕可直接對話，Jarvis 說「Hello everyone, I’m Jarvis, Luke’s assistant」。最後說：想免費試看看，留言 Azaris。

畫面：片頭字卡 How I built Jarvis，藍色圓形 HUD 介面；Azaris 網頁版聊天，輸入框顯示 GPT-6.1 Sol；模型清單（搜尋框 Search models…）列出 Anthropic 的 Claude Sonnet 5.5、Opus 5.5、Opus 5、Haiku 5.5、Fable 5、Opus 4.8、Opus 4.7、Sonnet 4.6、Opus 4.6，每個標「Uses AI credits」、1M context 與 $ 價位標記；左側圖示列有多家模型供應商的圖示（依圖示辨認，有 OpenAI、Google Gemini、xAI、DeepSeek 等）；通道選單「How do you want to talk to Jarvis?」有 Telegram、iMessage、WhatsApp、WhatsApp Business…、Discord、Slack、Buzz；整合視窗是一面應用圖示牆；結尾是全螢幕語音 HUD。聊天視窗裡可見的文字也在說：換到新模型時，Azaris 已經認識你，不必重新教一遍。沒有片尾字卡。

查證（2026-12-13 台北時間；[azaris.ai 文件](https://azaris.ai/docs/what-is-azaris)、[launch.azaris.ai](https://launch.azaris.ai/)、[FAQ](https://azaris.ai/docs/faq)、[平台導覽](https://azaris.ai/docs/video-tutorials/azaris-walkthrough)、[Inkbox 部落格](https://inkbox.ai/blog/azaris-assistants-on-imessage-and-phone-calls)、[OpenAI GPT-6.1 Sol 公告](https://openai.com/index/introducing-gpt-6-1-sol/)）：

- 平台存在、就是 Jarvis 影片用的那個：屬實。azaris.ai 有文件站；launch.azaris.ai 首頁寫「Get your own Jarvis」「Every Jarvis video you’ve watched was running on Azaris」。
- 作者與產品的關係：Reel 沒講。Luke 在他較長的 YouTube 影片說明寫自己是 Azaris 共同創辦人，並說 Azaris 是和共同創辦人在 Hermes harness 上做的平台。所以這是創辦人的產品宣傳，不是第三方評測。
- 「不綁模型」：部分屬實。官方文件與 Inkbox 都寫 model-agnostic；FAQ 說方案含每月 AI 額度，也可接自己的 ChatGPT 方案或 OpenAI／Claude 金鑰；平台導覽說可在聊天裡選模型，GPT 模型走 ChatGPT 方案、其他走 Azaris 額度。畫面的選單是有限的目錄（有搜尋與價位），不是「任何模型」。
- GPT-6.1 Sol、Claude、Grok、DeepSeek 都能選：GPT-6.1 Sol 確實存在（OpenAI 公告頁，API 型號 gpt-6.1-sol）；Claude 系列、Grok 與 DeepSeek 在畫面的清單與供應商圖示裡看得到，但官方文件沒有列出 Grok、DeepSeek，本則沒有實際操作，列為「畫面可見、未獨立驗證」。
- 「一鍵換模型，記憶跟著走」：部分。官方文件寫記憶存在專屬的記憶服務、各通道共用同一個 agent 與記憶，換模型是在聊天裡選；與影片的說法一致，但沒有實測換模型前後記憶是否完整保留。文件也寫記憶由隱私政策列出的 AI 模型根據你的對話建立。
- 「每個 agent 有自己的電話號碼，可傳訊、可打電話」：部分。Inkbox 部落格（2026-11-04）寫 iMessage 與電話通道由 Inkbox 提供，Azaris 官網寫 iMessage 與雙向通話；「每個 agent 各一個號碼」沒有在公開文件找到。
- 通道清單（iMessage、Slack、Telegram、WhatsApp、Discord）：部分。畫面的通道選單有 WhatsApp 與 WhatsApp Business；FAQ 只列 Telegram、Slack、Discord、Buzz，官網首頁列 iMessage、Telegram、Slack、Discord，沒有 WhatsApp。文件可能比產品舊，也可能功能尚未全面開放。
- 「超過一千種工具」：官方宣稱屬實。launch.azaris.ai 寫「1,000+ integrations」；Luke 較長影片說約 1,300 個。這是廠商自己的數字，沒有獨立驗證。
- 「可以免費試看看」：部分。官網寫「Free for 3 days」，之後每月 97 美元，隨時可取消；不是長期免費。
- 與 Grok Bot 的比較（說它不是完全不綁模型）：沒有查核，影片也沒有拿出佐證。
- 留言「Azaris」換的連結：沒有留言，也沒有取得私訊內容；公開網站已可直接開啟。FAQ 列有分潤計畫（Business 方案 40%、其他方案每月 10 美元），所以私訊的連結有可能是推薦連結；這點沒有證據，只是提醒。
- 安全性：影片沒有評估。官方文件寫每位客戶一台獨立機器、金鑰放保險庫、操作留下紀錄，但這是廠商自述，本則沒有驗證；agent 會讀信箱、日曆並代發訊息，連接前要自行評估權限。

SkillSpector：沒有執行。Azaris 是閉源託管服務，沒有公開倉庫或 skill 包可掃。

相近條目：SEQ 0041（Apex，JARVIS 風格的 AI 幕僚長介面）與 SEQ 0159（Fatih Makes，Jarvis／Holo Desk 手勢示範）只是名字同樣叫 Jarvis，內容、來源都不同；SEQ 0110（多模型分工的 Fable 5.2 CEO）談的是在一個流程裡分工使用多個模型，與這則的「換模型但記憶不變」不同。皆不合併。

互動重現：[azaris-jarvis-claims-check](https://wiki.singularityengine.dev/demos/azaris-jarvis-claims-check/)（查核卡，列出影片的說法與查證狀態；不會連到 Azaris，也不會代為留言）。GIF：約 13 秒輸入框的 GPT-6.1 Sol、約 19.5 秒模型清單、約 31 秒通道選單、約 47 秒整合視窗、約 59 秒全螢幕語音 HUD；影片沒有片尾字卡可略過。token 用量未提供。

![Azaris 的模型輸入框、模型清單、通道選單、整合視窗與語音介面](../assets/gifs/v120-azaris-jarvis-model-agnostic.gif)

### 0177　⚠️ [ai.native.founder（Christian A）：Software Factory 101，會自我學習與自我修復的軟體工廠（⚠️ 留言「factory」換完整指南）](https://factory.ai-native-founder.com/) ⚠️

Instagram 帳號 ai.native.founder（顯示名稱 Christian A）的約 66 秒 Reel，標題字卡「Software Factory 101」。畫面是用手機對著螢幕拍的網頁：一張互動式的軟體工廠圖解，先看整個工廠（工作佇列、處理中的 agent、review gate、修正、自我改進與自我學習），再放大看核心的 harness（agent 在迴圈中執行、可使用工具與讀資料、有記憶可以自我改進、有檢查確認達到品質門檻），最後捲到一頁文字說明「AI-native 公司像一座會學習、會自我修復的軟體工廠」。說明文最後要留言「factory」才給完整指南與做法，屬引流，故標 ⚠️；影片裡出現的 one-pager 網頁本身是公開的，條目直接連到 factory.ai-native-founder.com，不需留言。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・概念圖解・可信度中高（圖上的組成、定義與網頁文字對得上公開的 one-pager；「每個新功能花更少時間與金錢」是網頁自己的說法，沒有數據；留言換的完整指南沒有取得） | 不適用（沒有倉庫） | ⚠️ [影片 133](https://www.instagram.com/reel/Dgt5pjzNSI4/) ⚠️ |

ai.native.founder 上傳的約 66.3 秒直式 Instagram 影片（1080×1920、VP9；info.json 的 timestamp 為 1796796575，即 2026-12-09 06:09:35 UTC、2026-12-09 14:09:35 Asia/Taipei；upload_date 欄為 20261209；擷取時讚數 4,645，沒有觀看數）。Brian 在 2026-12-21 14:40 從手機傳來連結，沒有經 LINE。有音訊（積分響度 −15.0 LUFS），有燒進畫面的逐字英文字幕。逐字稿用箱子上的 faster-whisper（small）自動聽寫，並對照字幕；以下只引大意。

說明文：A software factory is one that learns and heals itself. Agents do the core work, and people work alongside them, steering and making the calls. Every lesson improves the entire company. The basic unit of a software factory is an agent working in a loop, and a software factory is composed of many of these loops running at once. 結尾 Comment "factory" to get access to the full guide and how to build a software factory.（留言「factory」換完整指南）。

旁白大意：這是一座軟體工廠，由工作佇列、做事的 agent、檢查成果是否正確的 review gate 組成；可用的成果送到正式環境，學到的東西回饋進 company brain，所以會一直變好，agent 會自我改進、自我學習。核心是 harness：agent 在迴圈中執行，有工具可用、能讀資料，也有記憶，並有檢查確認達到品質門檻才算完成。AI-native 公司像一座會學習、會自我修復的軟體工廠；核心是 agent 在自我改進的迴圈中打造東西，人與 agent 在同一個 session 裡合作。軟體工廠運作良好時，每個新功能花的時間與金錢都比前一個少，因為是在前面累積的成果上繼續。最後：留言 factory，取得這份打造軟體工廠的完整指南。

畫面：螢幕上方標題 Software Factory 101，瀏覽器分頁列看得到多個分頁，網址列可辨識出「…/one-pager」。圖上的標籤依序有 A WORK QUEUE、THAT ARE PROCESSING、A REVIEW GATE、CORRECT、SELF IMPROVING AND SELF LEARNING、A HARNESS IS、IT HAS ACCESS、DONE AND READ INFORMATION、SELF LEARN、QUALITY BAR BEFORE。圖上的 Company brain 計數會變動，讀到過 167 lessons 等數字，屬示意動畫。後段是文字頁：THE DEFINITION 段落寫「An AI-native company runs like a software factory that learns and heals itself…」，THE SHIFT 是 AI-assisted 與 AI-native 的對照表，頁面註明 Loop、harness、factory 依 Addy Osmani 的模型，learning loop 是作者自己加的。影片沒有片尾字卡。

查證（2026-12-21 台北時間；[The AI-Native Company 公開頁](https://factory.ai-native-founder.com/)、[AI-Native Founder 首頁](https://www.ai-native-founder.com/)）：

- 公開來源存在：屬實。factory.ai-native-founder.com 的標題是「A software factory that learns and heals itself.」，開頭文字與說明文幾乎相同；頁面有四層說明與定義段落。影片畫面的網址列顯示「…/one-pager」，但 /one-pager 這個路徑今天回 404，首頁 ai-native-founder.com 則寫「The AI-Native Company one-pager」。
- 「基本單位是在迴圈中工作的 agent，工廠是許多同時運行的迴圈」：對得上公開頁原文「The basic unit is one agent working in a loop, and a software factory is many of those loops running at once.」
- 組成（工作佇列、harnessed loops、review gate、production、company brain）：對得上公開頁。公開頁把前三層（loop、harness、factory）標為依 Addy Osmani 的模型，learning loop 標為作者自己加的；影片沒有提到 Osmani。
- harness 的內容（sandbox、tools、memory、done checks）：對得上公開頁第二層。
- 「人與 agent 在同一個 session 合作」「每個新功能花更少時間與金錢」：前者對得上公開頁定義；後者是公開頁定義段的原句「When it works, each new feature takes less time and money to build than the one before.」，是作者的主張，頁面沒有附數據，本則無法驗證。
- 公開頁的案例數字（例如 Stripe、Ramp、Anthropic 等公司自報的數字）：影片沒有出現，本則沒有逐一查證。
- 「留言 factory 換完整指南」：沒有留言，也沒有取得內容。首頁 ai-native-founder.com 提供「Get the free lesson」，寫明確認 email 後開啟，內容包含 one-pager、迴圈示範與第一堂課；留言後拿到的是否就是這個，沒有證據。
- 作者：首頁「About Christian」寫他曾在 Superhuman 負責 AI GTM，並參與 Grammarly 的 Event Store；這是作者自述，本則沒有獨立查證。
- 安全性與實際效果：影片是概念圖解，沒有展示可執行的系統，也沒有提供數據。

SkillSpector：沒有執行。這是概念圖解與網頁說明，沒有公開倉庫或 skill 包可掃。

相近條目：SEQ 0117（SkillTree，共享 Company Brain）、SEQ 0168（Harness²，agent 遞迴改進自己的執行設定）與 SEQ 0078（Paperclip，把 agent 當一家公司來管）都談 agent 的組織或 harness，但來源與內容不同，不合併。演講類條目裡也有講者提到 software factory 一詞，只是用詞相同。

互動重現：[software-factory-101-layers](https://wiki.singularityengine.dev/demos/software-factory-101-layers/)（四層說明卡：loop、harness、factory、learning loop，並列出查證狀態與留言「factory」引流；不會連到外部服務，也不會代為留言）。GIF：約 2 秒整個工廠圖、約 10 秒工作佇列與 review gate、約 20 秒 company brain、約 29 秒 harness、約 36 秒 harness 的組成、約 46 秒定義文字頁；影片沒有片尾字卡。token 用量未提供。

![Software Factory 101 的工廠圖、harness 與定義文字頁](../assets/gifs/v122-software-factory-101.gif)

### 0186　[搬砖阿灿（@Linwzot）：Google Research 的 Harness²，讓 AI agent 遞迴改進自己的執行架構（google-research/harness2）](https://github.com/google-research/harness2)

搬砖阿灿（@Linwzot）在 X 上的長文貼文，附一段約 47 秒、沒有音訊的影片。貼文說 Google Research 已將 Harness² 開源，模型本身一字不改，只讓 agent 依執行結果反覆優化自身的執行架構（harness），可調整系統提示詞、安全規則、記憶系統、工具呼叫策略、子智能體、Skills、Scripts、Plugins 八個部分；流程分兩層遞迴，一層改進目前這次任務，另一層把經驗累積下來給之後的任務。貼文也列出官方測試的提升數字，並說 Codex 與 OpenCode 都能接入、以 Apache 2.0 開源，最後提醒這是研究型框架，提升數字出自官方實驗。貼文直接附上 GitHub 與論文連結，沒有留言換連結，不標 ⚠️。影片是專案網站 harness2.github.io 的動畫簡報錄影。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 專案介紹・可信度中高（倉庫、Apache-2.0、八個元件、兩層遞迴、Codex／OpenCode 與 +11.5 分、+11.8 個百分點都對得上 README／論文；「GitHub 星數達到 33.5 万」與實際星數不符） | 33,789（2026-12-28；SEQ 0168 收錄時為 27,918） | [X 貼文](https://x.com/Linwzot/status/2137341509334646796) |

搬砖阿灿（@Linwzot）發布的 X 貼文，時間為 2026-12-28 00:15 UTC，即 2026-12-28 08:15（台北時間）；擷取時約 2,611 次觀看、21 個讚。Brian 在 2026-12-28 從手機傳來這個連結，沒有經 LINE。附帶影片約 47 秒、1920×1080、H.264，沒有音訊軌，所以沒有逐字聽寫。這不是演講。貼文是單則長文，conversation_id 就是這則貼文本身。

貼文重點：

- 開頭問「谷歌这次是让 AI Agent 学会自我进化了？」，說 Google Research 已將 Harness² 開源，並寫「GitHub 星数达到 33.5 万」。
- 核心理念是模型本身一字不改，只讓 agent 反覆優化自身的執行架構；普通 agent 任務失敗後只能重來，Harness² 則依執行結果回頭調整八個組成部分。
- 兩層遞迴：一層把目前這次任務做得更好，另一層把經驗累積下來，讓後續任務更順。
- 官方測試數據：WorkBuddy-Bench 最多提升 11.5 分，LAB 部分通過率最多提升 11.8 個百分點。
- Codex 與 OpenCode 都能接入，專案以 Apache 2.0 開源。附 [google-research/harness2](https://github.com/google-research/harness2) 與 [論文 arXiv:2610.14224](https://arxiv.org/abs/2610.14224)。
- 結尾說這是研究型框架，不是拿來就能用的個人助手，提升出自官方實驗，換成其他任務未必有同樣結果。

畫面（專案網站 harness2.github.io 的動畫簡報）：

- 頁首：Google 標誌、harness2.github.io、標題「Harness²: Recursive Agent Harnessing for an Open World」，作者列 Northwestern University 與 Google Cloud AI Research。
- 「Recursive self-improvement in an open world.」：Stronger across three domains 長條圖（Code、Web、Office，比較 Base harness、Meta-Harness、Harness²），以及 Scale task-level recursion 折線圖。
- 「New tasks. New demands.」：Code、Web、Office 任務接到 Model 與 Harness 組成的 agent。
- 「Eight components. One harness.」：System prompt、Guardrails、Memory、Tool guidance、Subagents、Skills、Scripts、Plugin。
- 「Harness the agent.」：Propose、Probe、Compose 三步。
- 「Two ways to recurse.」：Parallel 與 Sequential 兩種任務層遞迴。
- 「Then harness its self-improvement.」：improvement harness 依採用的 harness、支持的經驗與下一項任務更新。
- 「One step. Consistent gains.」：WorkBuddy-Bench +11.5、JobBench +4.5、LAB +11.8。
- 片尾：「Harness the agent. Then harness its self-improvement.」與 harness2.github.io 按鈕；底部小字寫 This work was done while Ruiyao interned at Google Cloud AI Research.

查證（2026-12-28 台北時間，GitHub API、README、arXiv 與專案網站）：

- [google-research/harness2](https://github.com/google-research/harness2) 存在、未封存，授權 Apache-2.0，33,789 星、3,309 個 fork。開源與 Apache 2.0：對得上。

- 「GitHub 星數達到 33.5 万」：不符。33.5 万是 335,000；實際是 33,789 星，約 3.4 万。

- 「Google Research 開源」：大致成立，但要加註。倉庫在 google-research 組織下；論文作者單位是 Northwestern University 與 Google Cloud AI Research；README 的 Disclaimer 寫 This is not an officially supported Google product.

- 模型不變、改進執行架構與八個元件：README 寫 Harness² 在模型權重不變下做兩層遞迴，可編輯的元件有 system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins。對得上。

- 兩層遞迴：論文摘要寫任務層遞迴用 Propose–Probe–Compose 改進目前任務的 harness，harnessing 層遞迴把經驗更新到持續的 improvement harness。對得上，影片畫面也有這兩層。

- +11.5 分與 +11.8 個百分點：README 與論文摘要都寫單一步驟最多在 WorkBuddy-Bench 提升 11.5 分、JobBench 4.5 分、LAB 部分通過率 11.8 個百分點。對得上。這是作者自報的結果，本則沒有重跑。貼文回覆中有人指出論文表 1 裡 GLM-5 配 OpenCode 在 WorkBuddy-Bench 從 64.2 到 75.7，與論文內容相符。

- Codex 與 OpenCode 可接入：README 寫支援 OpenCode 與 Codex executor。對得上。README 也提醒 executor 的網路存取沒有限制，Codex 以關閉 sandbox 的方式執行。

- 專案網站 [harness2.github.io](https://harness2.github.io/) 可以開啟，影片內容就是這個網站的動畫簡報。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-28 台北時間），掃整份倉庫（commit 6868817，140 個檔）：score 100、CRITICAL、DO_NOT_INSTALL；issues 123（CRITICAL 4、HIGH 39、MEDIUM 59、LOW 21）；覆蓋率 97.0%（134 個元件中 130 個完整）。4 則 CRITICAL 都是 AST8，位於 tests/ 底下的測試檔。46 則命中在 third_party/。結果與 SEQ 0168 收錄時相同。這是規則與模式命中，DO_NOT_INSTALL 不是惡意程式的證明。

相近條目：SEQ 0168「hayderdotdev：Harness² 讓 AI agent 遞迴改進自己的執行設定」是同一個 google-research/harness2 專案，但來源是 hayderdotdev 的 Facebook Reel（3D 機器人動畫，留言「HARNESS」換指南，標 ⚠️）；這則是 @Linwzot 的 X 貼文，影片是專案網站的動畫簡報，來源不同，所以分開收錄，互相參照。

互動重現：[harness2-x-linwzot-facts](https://wiki.singularityengine.dev/demos/harness2-x-linwzot-facts/)（查核卡，列出貼文各項主張與查證結果；不會連到外部服務）。GIF：約 1 秒、5 秒、9 秒、17 秒、25 秒、33 秒、37 秒、41 秒的專案網站動畫簡報；已略過片尾的專案標誌畫面。token 用量未提供。

![Harness² 專案網站動畫簡報：三個領域的成績、八個元件、Propose–Probe–Compose、兩種遞迴與 +11.5、+4.5、+11.8 成績](../assets/gifs/v131-harness2-project-site.gif)

### 0195　[急急国王（@libhhv）轉述：Lauren Tan（poteto）的七步驟軟體工廠與七個開源倉庫](https://x.com/0xCodez/status/2137619388945604997)

X 帳號急急国王（@libhhv）的約 28 秒影片與長文，轉述 Codez（@0xCodez）整理的 Lauren Tan（@poteto）軟體工廠做法：找出瓶頸、由不寫程式的主管 Bot 分工、安裝 pstack 技能包、合併前驗證、把錯誤變成規則、夜間自動執行，以及查看成效。影片本身標明畫面是非官方概念，Bot 的分工、任務與畫面上的數量都是範例。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 轉述・概念展示・可信度中高（pstack 的 60 個技能、22 套工作流程與夜間指令對得上公開倉庫；多個連結被截斷，其中 Verific 不是獨立工具；團隊數字是講者自述；影片是非官方概念） | 多個倉庫，見下方清單 | [影片 151](https://x.com/libhhv/status/2137916304212574469)・[Codez 的原文](https://x.com/0xCodez/status/2137619388945604997) |

急急国王（@libhhv）上傳的約 28.1 秒 X 影片與長文 [影片 151](https://x.com/libhhv/status/2137916304212574469)（1920×1200、60 fps、H.264），發布時間 2026-12-29 22:19（台北時間）；擷取時約 321,820 次瀏覽，該帳號約 2,773 位追蹤者，簡介寫理性發聲、AI、金融等。Brian 在 2026-12-30 直接在對話傳來這則貼文的影片連結。貼文結尾的「原帖完整配置」連結是截斷的 http://x.com/0xCodez/status；對照內容，這則長文基本上是 [Codez 在 2026-12-29 02:39（台北時間）發布的七步驟英文貼文](https://x.com/0xCodez/status/2137619388945604997) 的中文改寫，兩支影片長度相同，都是 28.08 秒。Codez 的貼文開頭說有 10 個 GitHub 倉庫，中文貼文則說 7 個。音訊：faster-whisper 只辨識出音樂，沒有旁白。

貼文重點：一個不寫程式的主管 Bot（Matcha）負責派工，其他 Bot 分別處理使用者回饋、開發、驗證與清理；工作分為待規劃、開發中、驗證中、等待審批、已合併；合併前要有錄影證明；修復錯誤後刪除錯誤範例並寫成規則。夜間執行的前提是登入與付款功能須經人工批准、一個錯誤只提交一個 PR、沒有錄影驗證不能合併。結尾建議先收藏這 7 個倉庫。

畫面：

- 約 0–2 秒：「Lauren Tan Software Factory」總覽，顯示 10,926 個 10 月合併的 PR、6 月至 10 月的長條圖，以及 Daifuku、Crumb、Matcha、Gyoza、Katsu 五個主管 Bot；下方列出 pstack 等倉庫。
- 約 2–8 秒：進入 Build loop，看板分為 Planned、Building、Proving、Needs you、Merged，下方顯示各 agent 的電腦畫面。
- 約 9–15 秒：建立新工廠，輸入 /poteto-mode 的夜間指令，再顯示目標、角色、工作流程、檢查規則與 pstack，按下 Start the factory。
- 約 15–23 秒：Night shift 看板，agent 自動修正錯誤、錄製證明並合併任務。
- 約 24–28 秒：回到總覽。整支影片底部都標示 Unofficial concept，表示這是非官方概念，畫面上的 Bot 分工、任務與數量是範例。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| pstack 包含 60 個免費技能，poteto-mode 有 22 套工作流程 | 已查證 | [cursor/plugins 的 pstack](https://github.com/cursor/plugins/tree/main/pstack) 是 MIT 授權；skills/ 底下有 60 個 SKILL.md，另有 3 個自動化用技能。poteto-mode/playbooks/ 正好有 22 個檔案。setup-pstack 用來選模型與預算，make-bot-ui 用來製作可喚醒 Grok Bot 的按鈕介面。 |
| 夜間指令 /poteto-mode i'm going to bed. … | 已查證 | [pstack README](https://github.com/cursor/plugins/tree/main/pstack#readme) 收錄了同一句指令。Codez 的貼文也說明這句話來自她自己的 README。 |
| 貼文列出 7 個開源倉庫的連結 | 部分有誤 | [Codez 的原文](https://x.com/0xCodez/status/2137619388945604997) 保留了完整網址：pstack 是 cursor/plugins/tree/main/pstack，驗證工具是 poteto/verification-skill-example，另有 microsoft/playwright、antithesishq/bombadil、poteto/brainmaxxing。中文貼文把這些網址截斷後直接存成連結，截斷的 github.com/poteto/verific、microsoft/play、antithesishq/b、poteto/brainma 都回傳不存在；「Verific」是把截斷的網址誤當成工具名稱，實際是一個虛構應用的驗證技能範例。pstack 的截斷連結仍會開到父倉庫 cursor/plugins。 |
| noodle 可在終端機調度 agent；how 解釋舊程式碼；brainmaxxing 保存經驗 | 已查證 | [poteto/noodle](https://github.com/poteto/noodle) 是用 Go 寫的技能式 agent 編排工具；[poteto/how](https://github.com/poteto/how) 解釋程式碼庫架構，pstack 內也有 how 技能；[poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) 是給 Claude Code 用的 Markdown 持久記憶。 |
| 6 月到 10 月，月合併 PR 從 809 增至 10,926，開發人數從 15 人增至 227 人 | 講者自述 | SEQ 0144 記錄 Lauren Tan 在 AI Engineer CODE 2026 的投影片寫 10 月合併 10,926 個 PR，10 月約 227 人至少貢獻一個 PR。這些是講者自述，沒有獨立查核。 |
| 個人月合併 PR 從 685 增至 3,127；回滾率約 1/200 | 無法獨立驗證 | SEQ 0144 只記錄她個人上一個月約 3,000 個 PR，以及約 0.5% 的撤銷率；投影片的撤銷率指的是被還原的 commit 百分比。685 與 3,127 這兩個確切數字只見於 Codez 與本則轉述。 |
| 錯誤的計時器修正在 5 週內被複製到 183 個計時器；lint 規則從 7 條增至 167 條，註解從 65,824 條減至 1,227 條 | 無法獨立驗證 | 與 Codez 的貼文一致，Codez 說計時器事件發生在 Cursor。沒有找到可核對這些變化的公開資料；影片總覽也顯示 167 lint rules。 |
| 影片展示 Lauren Tan 的軟體工廠配置 | 非官方概念 | 影片底部標示 Unofficial concept. Bot jobs, tasks and counts on screen are examples.，所以影片是依據她公開的做法製作的概念介面，不是她實際使用的系統錄影。畫面中的倉庫星數也比現在少。 |

倉庫與星數（2026-12-30 台北時間，依 Codez 原文的完整網址查詢）：

| 倉庫 | 星數 | 授權 | 用途 |
| --- | --- | --- | --- |
| [poteto/noodle](https://github.com/poteto/noodle) | 2,358 | MIT | 以技能編排 agent 的 Go 工具 |
| [cursor/plugins（pstack）](https://github.com/cursor/plugins/tree/main/pstack) | 31,924（整個父倉庫） | MIT（pstack） | 60 個工作技能 |
| [poteto/how](https://github.com/poteto/how) | 1,399 | MIT | 解釋程式碼庫架構 |
| [poteto/verification-skill-example](https://github.com/poteto/verification-skill-example) | 402 | GitHub 未標示 | 驗證技能與功能地圖範例 |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 103,879 | Apache-2.0 | 網頁測試與自動化 |
| [antithesishq/bombadil](https://github.com/antithesishq/bombadil) | 4,478 | MIT | 網頁與終端機介面的屬性測試 |
| [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) | 770 | MIT | Markdown 持久記憶 |

這則貼文直接列出倉庫連結，只建議讀者收藏，沒有要求留言特定關鍵字才提供連結，不標 ⚠️。

SkillSpector 2.12.0 靜態掃描（2026-12-30 台北時間，`scan --no-llm`，一次掃一個倉庫，每個上限 120 秒；cursor/plugins 只掃 pstack 子目錄）：

- poteto/noodle：SkillSpector：掃描未完成（逾時）。
- cursor/plugins/pstack：SkillSpector：掃描未完成（逾時）。
- poteto/how：score 0、LOW、SAFE；模式命中 0 則（無）。
- poteto/verification-skill-example：score 8、LOW、SAFE；模式命中 1 則（MEDIUM 1）。
- microsoft/playwright：SkillSpector：掃描未完成（逾時）。
- antithesishq/bombadil：SkillSpector：掃描未完成（逾時）。
- poteto/brainmaxxing：score 89、CRITICAL、DO_NOT_INSTALL；模式命中 6 則（HIGH 3、MEDIUM 3）。

這是規則與模式掃描，不是已確認的漏洞；安裝前應自行評估。

相近條目：SEQ 0144 是 Lauren Tan 本人在 AI Engineer CODE 2026 的演講，已介紹 pstack、Bombadil 與相同的團隊數字；SEQ 0149 是 Matt Pocock 與她的對談；SEQ 0177 是另一個軟體工廠概念圖解；程式開發與品質分類另有 Playwright MCP。本則是另一支影片與另一篇轉述貼文，另立條目並交叉參照，不合併。

互動重現：[lauren-tan-software-factory-seven-repos-facts](https://wiki.singularityengine.dev/demos/lauren-tan-software-factory-seven-repos-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 1、4、8、14.5、17、21、24、27 秒，共 8 格，依序是總覽、開發看板、建立夜間工廠與夜間執行。token 用量未提供。

![急急国王（@libhhv）轉述：Lauren Tan（poteto）的七步驟軟體工廠與七個開源倉庫](../assets/gifs/v140-lauren-tan-software-factory-concept.gif)

### 0197　[msitarzewski/agency-agents：The Agency，18 個部門、284 個可安裝的專業 AI agent（MIT）](https://github.com/msitarzewski/agency-agents)

msitarzewski/agency-agents（The Agency）是 Michael Sitarzewski 與社群維護的開源 AI agent 角色庫，採 MIT 授權。每個 agent 是一份帶有 frontmatter 的 Markdown 提示檔，定義角色身分與個性、核心任務、工作流程、交付成果與成功指標，本身不是獨立執行的模型或程式。目前共 284 個 agent，分布在工程、設計、行銷、產品、測試、安全等 18 個部門；可用桌面應用程式安裝，或以 scripts/convert.sh 與 scripts/install.sh 轉換並安裝到 Claude Code、Cursor、Codex 等工具。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 開源倉庫・可信度高（GitHub API 與倉庫內容核對過 agent 數量、部門、安裝腳本與授權；README 宣稱已在正式環境驗證的效果未另行測試） | 179,315（2027-01-01） | [影片 153](https://github.com/msitarzewski/agency-agents)・[GitHub 倉庫](https://github.com/msitarzewski/agency-agents) |

Brian 在 2027-01-01 直接在對話傳來這個 GitHub 倉庫 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)。本則只記錄倉庫，沒有影片；來源列沿用 SEQ 0187 等非影片條目的編號方式，記為影片 153。查核版本是 main 分支的最新 commit [fd23acf](https://github.com/msitarzewski/agency-agents/commit/fd23acfd643df79c208da537d94a2ba7afc1fe6a)，時間為 2026-12-28 15:56（台北時間），內容是更新 LICENSE 的著作權人。這些都是公開內容，直接連到原始倉庫，不標 ⚠️。

結構：

`divisions.json` 是部門清單的依據。`scripts/` 放轉換、安裝與檢查腳本；`integrations/` 放各工具的轉換說明與輸出，不算原始 agent；`strategy/` 放協作手冊與 runbook（`strategy/runbooks.json` 有 4 組），`examples/` 放工作流程範例，這兩處也不計入 284 個 agent。以 [Frontend Developer](https://github.com/msitarzewski/agency-agents/blob/fd23acfd643df79c208da537d94a2ba7afc1fe6a/engineering/engineering-frontend-developer.md) 為例，檔案開頭的 frontmatter 寫 name、description、color、emoji 與 vibe，內文接著寫身分、核心任務等內容。

各部門（commit fd23acf）：

| 部門 | 數量 | 範例 |
| --- | --- | --- |
| [Academic（學術）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/academic) | 6 | Historian, Psychologist |
| [Design（設計）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/design) | 10 | UI Designer, Brand Guardian |
| [Engineering（工程）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/engineering) | 67 | Frontend Developer, AI Engineer |
| [Finance（財務）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/finance) | 5 | Financial Analyst, Tax Strategist |
| [Game Development（遊戲開發）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/game-development) | 21 | Game Designer, Godot Gameplay Scripter |
| [GIS（地理資訊）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/gis) | 13 | GIS Analyst |
| [Healthcare（醫療）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/healthcare) | 3 | Clinical Evidence Agent |
| [Marketing（行銷）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/marketing) | 37 | Reddit Community Builder |
| [Paid Media（付費廣告）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/paid-media) | 7 | Paid Media Auditor |
| [Product（產品）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/product) | 6 | Product Manager, Sprint Prioritizer |
| [Project Management（專案管理）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/project-management) | 7 | Meeting Notes Specialist |
| [Research（研究）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/research) | 1 | Research Synthesist |
| [Sales（銷售）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/sales) | 9 | Sales Engineer, Deal Strategist |
| [Security（安全）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/security) | 12 | Security Architect, Application Security Engineer |
| [Spatial Computing（空間運算）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/spatial-computing) | 6 | visionOS Spatial Engineer |
| [Specialized（特殊領域）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/specialized) | 59 | Agents Orchestrator |
| [Support（支援）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/support) | 6 | Analytics Reporter |
| [Testing（測試）](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/testing) | 9 | Accessibility Auditor, Performance Benchmarker |
| 合計（18 個部門） | 284 | |

安裝方式：

- README 最推薦使用獨立的 [Agency Agents 桌面應用程式](https://agencyagents.app)，支援 macOS、Linux 與 Windows，可瀏覽並安裝 agent；Mac 也可用 `brew install --cask msitarzewski/agency-agents/agency-agents`。
- Claude Code：複製倉庫後執行 `./scripts/install.sh --tool claude-code`，或手動把某個部門的 Markdown 檔複製到 `~/.claude/agents/`，例如 `cp engineering/*.md ~/.claude/agents/`。
- 其他工具：先執行 `./scripts/convert.sh` 產生各工具的格式，再執行 `./scripts/install.sh` 以互動方式選擇；也可直接指定工具，例如 `./scripts/install.sh --tool cursor` 或 `./scripts/install.sh --tool codex`。README 的支援工具清單列出 Claude Code、GitHub Copilot、Cursor、Codex、Gemini CLI、OpenCode 等 17 種工具；tools.json 另登記 Mistral Vibe 與 ZCode，共 19 種。
- 只安裝部分 agent：`--division engineering,security`、`--agent frontend-developer,ui-designer` 或 `--agents-file`；加 `--dry-run` 可先預覽。也可以不安裝，直接閱讀並改寫需要的檔案。

查證（2027-01-01 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 284 個專業 agent、18 個部門 | 已查證 | 逐一檢查 divisions.json 列出的 18 個目錄，共有 284 份帶有 name frontmatter 的 Markdown 檔，與 README 的 Stats 一致。最多的是 Engineering（67）、Specialized（59）與 Marketing（37）。 |
| 179,315 顆星、29,295 個 fork | 已查證 | GitHub API 在 2027-01-01 10:54（台北時間）回傳 179,315 stars、29,295 forks。倉庫建立於 2025-10-13，預設分支 main，未封存。 |
| MIT 授權 | 已查證 | [LICENSE](https://github.com/msitarzewski/agency-agents/blob/fd23acfd643df79c208da537d94a2ba7afc1fe6a/LICENSE) 與 GitHub API 都標示 MIT，著作權為 2025 Michael Sitarzewski。README 寫 Attribution appreciated but not required，但 LICENSE 本文要求所有副本或實質部分保留著作權聲明與授權聲明，應以 LICENSE 為準。 |
| 可用腳本轉換、安裝並挑選部分 agent | 已查證 | 倉庫中有 scripts/convert.sh 與 scripts/install.sh，腳本支援 --tool、--division、--agent、--agents-file 與 --dry-run。本次只閱讀腳本，沒有實際安裝。 |
| OpenCode 只會註冊約 119 個 agent | 作者自述 | README 提醒 OpenCode 目前約只註冊 119 個 agent，其餘會被略過，建議用 --division 安裝子集。這項限制未實測。 |
| agent 已在正式環境驗證、可直接上線 | 作者自述 | README 稱這些 agent 是 Production-Ready、Battle-tested。本次沒有逐一執行或評估 agent 的輸出品質。 |

SkillSpector 2.12.0（--no-llm，commit fd23acf）：整個倉庫的掃描未完成，300 秒逾時，沒有產出報告。之後分別掃描 22 個目錄（18 個 agent 部門，以及 scripts、integrations、strategy、examples），全部有產出報告；未掃描根目錄檔案（含 README）與 .github。這 22 個目錄共 369 個檔案，其中 328 個完整檢查、41 個部分檢查；共 209 筆模式命中（CRITICAL 3、HIGH 69、MEDIUM 129、LOW 8），最多的類別是 Agent Snooping（76）、Excessive Agency（30）與 Tool Misuse（18）。scripts 目錄有 93 筆、分數 100。scanner 對 engineering、marketing、scripts、security、specialized 五個目錄標為 DO_NOT_INSTALL，另外 10 個目錄為 CAUTION、7 個為 SAFE。以上只是靜態規則與模式命中，不是已確認的漏洞；DO_NOT_INSTALL 並不證明有惡意程式，覆蓋不完整也不能證明其餘內容安全。

相近條目：SEQ 0174「UTech：AITMPL（Claude Code Templates）」也提供可安裝的 agent 元件，但還包含 skills、hooks 與 MCP；SEQ 0113 是每間公司可建立的 10 種 AI Employees 角色清單，沒有實作；SEQ 0137 介紹 Claude Code 子代理的分工。站內原先沒有 agency-agents 的條目，另立本則。

互動重現：[agency-agents-divisions-facts](https://wiki.singularityengine.dev/demos/agency-agents-divisions-facts/)（部門目錄卡，可依部門規模篩選 18 個部門；不會安裝或執行 agent）。README 只有徽章，倉庫內沒有截圖，也沒有影片，因此沒有做 GIF。token 用量未提供。

### 0198　⚠️ [Tyrin Barney：CentraMind，用 3D 辦公室查看分部門 AI agent 團隊（⚠️ 留言「HQ」換連結）](https://centramind.app/) ⚠️

Tyrin Barney 的約 46 秒直式 Facebook Reel，展示他以 Eternium 的 CentraMind 經營公司：3D 辦公室把設計、影片剪輯、銷售、財務與行銷等部門的 AI agent 放在同一畫面，並由名為 Sovereign 的 agent 負責調度。公開官網是 https://centramind.app/，但說明文與片尾都要求留言「HQ」才提供連結，所以標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・工具展示・可信度中（官網證實 CentraMind 的部門 agent、調度者與 Claude／Codex 連接；Hermes 分支、整家公司完全由 AI 經營與五分鐘內建好都是作者自述） | 不適用（託管服務；未公開服務本體的倉庫） | [影片 154](https://www.facebook.com/reel/1107956192268531)・[CentraMind 官網](https://centramind.app/) |

Tyrin Barney（@theaityrant）上傳的約 46.2 秒直式 Facebook [影片 154](https://www.facebook.com/reel/1107956192268531)（1440×2560、30 fps、AV1），發布時間 2026-12-29 10:25（台北時間）；下載時的數據欄記錄 13,167 次觀看，標題欄寫 26K views · 177 reactions。Brian 在 2027-01-01 直接在對話傳來分享連結 https://www.facebook.com/share/r/1AMcaP6rrU/。[Eternium AI 官網](https://eternium.ai/) 將 Tyrin Barney 的 YouTube 與 Instagram 列為關聯帳號，影片中的地球標誌也寫著 Eternium。音訊以 faster-whisper 轉成英文逐字稿；第一次開啟語音偵測時漏掉中段，關閉後重新轉寫，補齊全部內容。

說明文全文：Business has changed forever. Comment “HQ” for this tool。旁白：整家公司完全由 AI agent 經營；這週有近 300 個新潛在客戶與近 200 次廣告轉換；所有 agent 原生執行在 CentraMind harness 上，它是 Hermes harness 的分支；已連接 Claude 與 Codex 訂閱，讓 agent 需要時使用；不到五分鐘就能建好；最後說留言「HQ」就會傳連結。

畫面：

- 約 0–4 秒：用相機拍攝螢幕，呈現 Eternium 的 3D 辦公室全景，各個球形 agent 分布在不同工作區。
- 約 5–10 秒：「Centralized HQ／Eternium」趨勢面板顯示 7 天內已發布 8 則、新潛在客戶 276、廣告轉換 175。
- 約 11–17 秒：成排的 agent 工作桌、任務看板與活動面板，頂端顯示即時運作的 agent 數量；接著轉到標示 Development（18 agents）的區域。
- 約 19–30 秒：打開 Sovereign（Orchestrator）面板，有 Profile、Work、Tasks、Baseline 分頁，以及 Claude、Codex、Centralized 來源；面板也顯示某項每日進度檢查因錯誤而停止。
- 約 31–42 秒：中央指揮區，接著依序進入設計、影片剪輯工作室、銷售與行銷部門，各部門有自己的流程或數據看板。
- 約 43–46 秒：Tyrin Barney 本人出鏡，說不到五分鐘就能建好，並要求留言「HQ」。

查證（2027-01-01 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片工具是 Eternium 的 CentraMind | 已查證 | 旁白提到 CentraMind，畫面中的書籤與中央地球標誌指向 CentraMind 與 Eternium。[CentraMind 官網](https://centramind.app/) 由 Eternium LLC 發布，介紹「營運你的事業的 AI 團隊」，可取得行銷、設計、影片、網頁、銷售、客服、產品或財務部門的 agent。 |
| 由調度 agent 分派工作，可連接 Claude 與 Codex | 已查證 | [官網](https://centramind.app/) 寫明每個工作區都從一個負責分派工作的 Orchestrator 開始，可連接 Claude、ChatGPT、Claude Code、Codex 或 Muse；[EterniumAI/centramind-plugins](https://github.com/EterniumAI/centramind-plugins) 提供 Claude Code 與 Codex 的 MCP 連接方式。官網沒有明確說明可直接使用個人的 Claude 與 Codex 訂閱額度。 |
| CentraMind 是 Hermes harness 的分支 | 作者自述 | [官網](https://centramind.app/) 沒有提到 Hermes，EterniumAI 的公開 GitHub 帳號下也沒有 CentraMind 本體的原始碼，因此無法核對。可參考 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)。 |
| 這週近 300 個新潛在客戶、近 200 次廣告轉換 | 畫面相符 | 影片面板顯示 7 天內 276 個新潛在客戶與 175 次廣告轉換，和旁白大致相符；這些是上傳者自己的數據，沒有獨立查證。 |
| 整家公司完全由 AI agent 經營 | 作者自述 | 無法從影片驗證整家公司的運作。[官網](https://centramind.app/) 說明使用者可以要求 agent 在發布內容或聯絡客戶前先取得核准；影片中也看得到停止運作的排程檢查。 |
| 不到五分鐘就能建好 | 作者自述 | 影片沒有展示建置過程，本次也沒有實際建置。EterniumAI 另一個入門用的 [armory-centramind-blueprint](https://github.com/EterniumAI/armory-centramind-blueprint) 寫著首次執行約 15 分鐘，但它不是影片中的 CentraMind 服務本身。 |
| 試用與付費方式 | 已查證 | [官網](https://centramind.app/) 列出 Launch、Growth、Scale 三種方案，新試用期 7 天、含 250 credits；agent 工作與生成內容會消耗 credits。官網公開頁面沒有列出各方案價格。 |

⚠️ 引流：說明文寫 Comment “HQ” for this tool，片尾旁白也說留言「HQ」才會傳連結。公開官網是 [CentraMind](https://centramind.app/)，不需留言即可開啟。

SkillSpector 2.12.0（--no-llm）：沒有找到 CentraMind 服務本體的公開倉庫，因此只補充掃描 EterniumAI 的兩個相關公開倉庫。① [EterniumAI/centramind-plugins](https://github.com/EterniumAI/centramind-plugins)（commit 4091378）：score 82、CRITICAL、DO_NOT_INSTALL；35 筆命中（HIGH 8、MEDIUM 27），主要是 Data Exfiltration 17 筆與 Agent Snooping 12 筆；30 個檔案中 26 個完整檢查、4 個部分檢查。② [EterniumAI/armory-centramind-blueprint](https://github.com/EterniumAI/armory-centramind-blueprint)（commit e6affa1，MIT）：score 100、CRITICAL、DO_NOT_INSTALL；76 筆命中（CRITICAL 3、HIGH 26、MEDIUM 31、LOW 16），主要是 Supply Chain 28 筆、Data Exfiltration 17 筆與 Privilege Escalation 12 筆；145 個檔案中 90 個完整檢查、55 個部分檢查。以上只是靜態規則與模式命中，不是已確認的漏洞；DO_NOT_INSTALL 並不證明有惡意程式。GitHub API：2027-01-01，centramind-plugins 為 0 stars、0 forks；armory-centramind-blueprint 為 1 star、1 fork。

相近條目：SEQ 0078「Paperclip：把 AI agent 當一家公司來管」與 SEQ 0117「SkillTree：宣稱 47 個 agent 跑一家公司」也是用多部門 agent 管理公司；SEQ 0197「msitarzewski/agency-agents」是可自行安裝的各部門 agent 提示檔集合。站內原先沒有 CentraMind 的條目，另立本則。

互動重現：[centramind-3d-agent-office-facts](https://wiki.singularityengine.dev/demos/centramind-3d-agent-office-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：裁切到螢幕上的 3D 辦公室與部門畫面，去掉瀏覽器書籤列，約 1、3、7、13、15、21、31、35、37、41 秒，共 10 格；略過片尾本人出鏡要求留言的段落。token 用量未提供。

![⚠️ Tyrin Barney：CentraMind，用 3D 辦公室查看分部門 AI agent 團隊（⚠️ 留言「HQ」換連結）](../assets/gifs/v142-centramind-3d-agent-office.gif)

### 0201　[Ben Liu：Naomi，自建的台灣建築師事務所多部門 AI 數位公司與本機共用記憶](https://www.facebook.com/share/p/1CemDNuotd/)

Ben Liu 的 Facebook 圖文貼文介紹一套仍在測試中的自建系統：為台灣建築師事務所打造的多部門數位公司，附圖上方標示為 Naomi。各部門下有多個組員，可跨部門組隊，自主處理行政、財務、設計、品管與法務等工作；圖中另畫出本機共用記憶庫 My_AI_Agent，以及整理記憶、比對衝突的總管流程。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 個人經驗・作者自述（貼文文字與附圖一致；沒有公開程式碼、網站或實際執行紀錄可獨立查證） | 不適用（自建系統，未公開倉庫） | [影片 157](https://www.facebook.com/share/p/1CemDNuotd/) |

Ben Liu 發布的 Facebook 圖文貼文，時間為 2026-12-29 22:10（台北時間）。Brian 在 2027-01-01 直接在對話傳來分享連結 [原始貼文](https://www.facebook.com/share/p/1CemDNuotd/)。本則沒有影片，來源列沿用 SEQ 0187、0197 的編號方式，記為影片 157。

作者說這是為了解決雲端模型上下文與技術迭代緩慢而測試的系統。每個大框是一個部門，每部門有五個以上組員，不同部門可組隊成新部門；外出時可交辦經理分配行政、財務、設計、品管等工作，設計涵蓋文書、綠建材、面積、透視、動畫、結構、機電、法規到最後交付 BIM，各項可進行 agent 對 agent（A to A）自主作業。拍照上傳停車費收據後，總管會通知行政與財務處理；系統也會彙整報稅文件、提醒合約到期、依判例預先檢查合約。作者說除了案例樣本、記憶體與本機算力不足外，絕大部分作業都已落地，並認為 AI 可把一個人的能力放大 10 到 20 倍，也可能把弱點放大 100 倍。

附圖：

- 上半部是標示 Naomi 的整體架構圖，可看出 4 列、每列 4 個，共 16 個相互連接的大方框，內部再分成多層節點；圖片較小，大部分細節無法辨讀，留言也提到圖很模糊。
- 下方「Naomi 全公司記憶交換與跨案防錯」分成三部分：各組設計與開發、本機共用記憶庫 My_AI_Agent（公司制度、組別規範、組長經驗、組員技術、案件決議、工作進度），以及 S00 記憶總管。此流程標為「流程提案」。
- 結案時列出缺失、追查原因、合成通用、條件適用或個案限定的規則；新案開工時讀取已核准規則並檢查是否重蹈覆轍；換窗接手時先交接案件，有缺漏或衝突才回原始對話。

查證（2027-01-01 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 多部門、多組員的數位公司 | 圖文相符 | [原始貼文](https://www.facebook.com/share/p/1CemDNuotd/) 的文字與附圖都呈現多個部門，以及部門內的多個節點；圖中另將記憶流程標為流程提案，因此不能把下方每一項都當成已完成功能。 |
| 自建系統，不是現成套件 | 作者自述 | 作者說這套系統以前台搭配多模態模型的程式碼發展而成，專供台灣建築師事務所使用。貼文沒有提供公開產品網站或 GitHub 倉庫，本次也沒有找到可確認是同一系統的其他公開資料。 |
| 絕大部分作業已落地簽約、能力放大 10 到 20 倍 | 作者自述 | 這些是作者自述，沒有提供可查核的案例或成效數據；作者也說系統仍在測試，且案例樣本、記憶體與本機算力不夠。 |

貼文沒有要求留言換連結，不標 ⚠️。公開來源是 [Ben Liu 的原始貼文](https://www.facebook.com/share/p/1CemDNuotd/)。

SkillSpector：沒有執行。貼文沒有提供公開倉庫。

相近條目：本篇與 SEQ 0198「Tyrin Barney：CentraMind」都用多部門 agent 經營公司，但本篇是作者自建、專供建築師事務所的系統，也不是同一支影片；SEQ 0113 是每間公司可建立的 10 種 AI Employees 角色清單；SEQ 0161「TencentDB Agent Memory 團隊記憶中心」同樣處理團隊共用記憶。站內原先沒有 Naomi 的條目，另立本則。

互動重現：[naomi-digital-architecture-firm-facts](https://wiki.singularityengine.dev/demos/naomi-digital-architecture-firm-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。沒有影片，因此沒有做 GIF。token 用量未提供。
