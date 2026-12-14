# 程式開發與品質

中文 | [English](../en/docs/dev-quality.md)

[回首頁](../README.md)

版控、過程重播、瀏覽器自我驗收、verify＋gate 流程

### [git-ai](https://github.com/feder-cr/git-ai)

讓大量 agent 小批次並行提交的版控工具

![git-ai 的 GitHub 預覽](https://opengraph.githubassets.com/1/feder-cr/git-ai)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 1,028 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

給大量 agent 同時小批次提交用的版控，依 Anthropic 文章實作（非官方）

### [agentplay](https://github.com/Entelligence-AI/agentplay)

把 agent 工作過程重播成地圖與時間軸

![agentplay 的 GitHub 預覽](https://opengraph.githubassets.com/1/Entelligence-AI/agentplay)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 337 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

把 agent 的工作過程重播成地圖和時間軸

### [Playwright MCP](https://github.com/microsoft/playwright-mcp)

讓 AI 開瀏覽器測試頁面並自己修跑版

![Playwright MCP 的 GitHub 預覽](https://opengraph.githubassets.com/1/microsoft/playwright-mcp)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 38.9k | [影片 9](https://www.facebook.com/reel/1780228483203385) |

Microsoft 出品，讓 Claude 開真的瀏覽器點過自己做的頁面、截圖、找出跑版並自己修；Apache-2.0

### [OPUS 5.5 → REVERSE ENGINEER 六 agent 看板](https://github.com/morluto/rea)

六 agent 逆向工程流程看板，背後工具是 REA

![OPUS 5.5 → REVERSE ENGINEER 六 agent 看板 的 GitHub 預覽](https://opengraph.githubassets.com/1/morluto/rea)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫 | 412.7k（REA） | 截圖（DeepRepo.ai） |

視覺化 @skunzu 的長文〈一晚把 Opus 5.5 變成逆向工程師：REA、Clean-Room 與 Prompt Pack〉（@Klonzu 有轉發討論，看板作者推測是他）：OWL、MEDUSA、CLAUDE、P&L、GUARD、SHIP 六個 agent 走 ingest→plan→execute→verify→gate→commit。看板是概念動畫，背後真正的工具是 MIT 授權的 REA（MCP server／CLI，串 Hopper、Ghidra、IDA），作法是先寫只描述行為的規格、再在乾淨的上下文重寫並做一致性測試，只用於有權分析的軟體。

### [GitHub Spec Kit：規格驅動開發](https://github.com/github/spec-kit)

先寫規格、計畫與任務，再讓 AI 照著實作的 GitHub 官方工具

![GitHub Spec Kit：規格驅動開發 的 GitHub 預覽](https://opengraph.githubassets.com/1/github/spec-kit)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| repo 可信度高・影片低成本 | 144.2k | [影片 34](https://www.facebook.com/reel/1430221521958832) |

GitHub 官方的 Spec-Driven Development 工具包（MIT，文件 https://github.github.com/spec-kit/ ）。README 寫的用法：`uv tool install specify-cli` 安裝，`specify init my-project --integration ...` 建立專案，另有 `specify` 的 extension／preset／workflow／bundle 搜尋；流程包含 Spec-Driven Development、Bug fixing、Idea assessment。影片（Dann Paker - LeadGen & AI）只是 AI 配音唸 README 配捲動畫面，沒有實際示範；repo 可信度高，影片本身做得很簡單。配樂：無。

### 0176　[奧微軟體（augur｜奧微軟體）：GitHub 本週最紅的 5 個 AI 開源專案（12/13）：Orca、Strata、Magnitude、DESIGN.md 選集、OpenUI](https://github.com/trending?since=weekly)

奧微軟體（畫面左上角寫 augur｜奧微軟體）的約 49 秒資訊圖卡 Reel，整理 2026/12/13 的「GitHub 本週熱門」：本週新增星數最多的 5 個 AI 開源專案，從第 5 名倒數到第 1 名。每張卡片有專案名、一句功能說明、本週新增星數、總星數與授權，最後是前五名回顧與「訂閱 AI 策略室」。說明文直接列出五個 GitHub 連結，沒有留言換連結，所以不標 ⚠️。Brian 傳來時問：「他們有什麼功能所以多了很多星？」下面把影片的說法、查到的事實與推測分開寫。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 週榜整理・可信度高（五個本週新增星數與 GitHub 每週熱門頁完全一致；各專案功能說明大致對得上 README，只有一句話的簡化） | 本週新增：Orca +19,818、Strata +9,798、Magnitude +8,325、DESIGN.md 選集 +5,515、OpenUI +5,302（GitHub 每週熱門，2026-12-13 讀取） | [影片 132](https://www.facebook.com/reel/1467938371629098) |

奧微軟體上傳的約 48.6 秒直式 Facebook 影片（1080×1920；info.json 的 timestamp 為 1797128800，即 2026-12-13 02:26:40 UTC、2026-12-13 10:26:40 Asia/Taipei；upload_date 欄為 20261213；擷取時顯示約 2,556 次觀看，影片標題欄寫 9.2K views・53 reactions）。Brian 在對話傳來分享連結 https://www.facebook.com/share/r/1CeWa7bgp6/，並問「他們有什麼功能所以多了很多星？」，沒有經 LINE；解析後的影片 id 為 1467938371629098，對應 [這則 Reel](https://www.facebook.com/reel/1467938371629098)。有音訊（積分響度 −14.0 LUFS）與燒進畫面的中文字幕。逐字稿用箱子上的 faster-whisper（small）自動聽寫，對照字幕；自動聽寫把專案名聽成「NaniG」「Strada」「Oka」，以下以畫面文字為準。

說明文：2026/12/13 這週 GitHub 上誰爆紅？本週最紅的 5 個 AI 開源專案：#1 Orca｜+19,818 ★｜讓代理分工修程式；#2 Strata｜+9,798 ★｜免註冊就能在本機看圖寫程式；#3 Magnitude｜+8,325 ★｜用固態硬碟分擔模型容量；#4 DESIGN.md 選集｜+5,515 ★｜從真實網站整理設計規範；#5 OpenUI｜+5,302 ★｜讓 AI 邊生成邊顯示介面。連結五個 GitHub 倉庫。星數為 12/13（日）10:02 的 GitHub 每週熱門。完整影片在 YouTube 頻道 AI 策略室。

畫面：片頭「這週誰爆紅？本週爆紅的 5 個 AI 開源專案 TOP 5」。接著 #5/05 OpenUI（讓 AI 邊生成邊顯示介面，+5,302，thesysdev/openui，MIT，總星數 23,144）、#4/05 DESIGN.md 選集（從真實網站整理設計規範，+5,515，VoltAgent/awesome-design-md，MIT，總星數 139,702，連續上榜 2 週）、#3/05 Magnitude（用固態硬碟分擔模型容量，+8,325，magnitudedev/magnitude，Apache-2.0，總星數 18,426）、#2/05 Strata（免註冊就能在本機看圖寫程式，+9,798，Niko1221/Strata，MIT，總星數 61,643）、#1/05 本週冠軍 Orca（讓代理分工修程式，+19,818，stablyai/orca，MIT，總星數 177,833，連續上榜 2 週）。片尾「前五名回顧」列出同樣五個數字，字幕寫五個專案的連結都在說明欄，訂閱 AI 策略室，下週日見。

五個專案與倉庫：

- Orca：[stablyai/orca](https://github.com/stablyai/orca)（MIT，TypeScript）
- Strata：[Niko1221/Strata](https://github.com/Niko1221/Strata)（MIT）
- Magnitude：[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)（Apache-2.0）
- DESIGN.md 選集：[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（MIT）
- OpenUI：[thesysdev/openui](https://github.com/thesysdev/openui)（MIT）

查證（2026-12-13 台北時間；[GitHub 每週熱門](https://github.com/trending?since=weekly)、各倉庫頁與 README、各倉庫的 releases、[githubtrending.today](https://githubtrending.today/repo/stablyai/orca/) 的每日星數）：

- 本週新增星數：五個數字與今天的 GitHub 每週熱門頁完全一致（Orca +19,818、Strata +9,798、Magnitude +8,325、awesome-design-md +5,515、OpenUI +5,302）。屬實。注意這五個是影片挑出的 AI 專案，不一定是全站新增星數前五名：同一頁另有 hindsightai/hindsight +7,402、RinDig/icm-architect +6,557 等倉庫，新增星數介於這五個之間。
- 總星數（2026-12-13 晚間讀取）：Orca 178,797、Strata 62,102、Magnitude 18,707、awesome-design-md 139,920、OpenUI 23,285。影片畫面的總星數（177,833、61,643、18,426、139,702、23,144）是錄製當時的數字，略低於現在，屬正常差異。授權（MIT、Apache-2.0）與畫面一致。
- 各專案的功能說明：
  - Orca「讓代理分工修程式」：對得上 README。Orca 是 agent IDE，可用自己的 Claude Code、Codex 等訂閱同時跑多個 agent；README 的 Orchestrate Agents 寫一個 agent 拆工作、開多個 worker agent 再收回結果；Orca Bots 寫在 Slack、Linear、GitHub 請 bot 修 bug，回來拿到測過的 pull request。影片說「修好還會送回測試過的修改」，與 Bots 描述一致。
  - Strata「免註冊就能在本機看圖寫程式」：部分對得上。README 寫免費、開源、No account needed，可在本機聊天、寫程式、處理圖片；桌面 app 把聊天、檔案與即時預覽放在同一個視窗。「看圖寫程式」這個說法比較籠統。
  - Magnitude「用固態硬碟分擔模型容量」：對得上 README。它把模型分散到 GPU、RAM 與 SSD，讓一般 Mac 與 PC 能跑較大的模型。
  - DESIGN.md 選集「從真實網站整理設計規範」：對得上 README。它是從真實網站整理的 DESIGN.md 檔案集合，放進專案讓 coding agent 生成風格一致的 UI。
  - OpenUI「讓 AI 邊生成邊顯示介面」：對得上 README。OpenUI 是生成式 UI 框架，核心是精簡、以串流為先的 OpenUI Lang，模型輸出時逐步渲染介面。
- 星數為什麼漲：影片只給一句功能說明，沒有解釋漲星原因。以下依每日星數與版本紀錄整理；「哪個功能造成」只能推測，沒有來源能證明因果。

星數走勢與可能原因（已查證的是數字與日期；原因是推測）：

- Orca：不是單週突然爆紅，而是持續高成長。githubtrending.today 的每日新增從 11 月中約每天 700～1,200，升到 12/7～12/10 每天約 3,100～3,400，12/11、12/12 回到約 2,400、1,900；agentdataco 的快照也顯示 11/13 約 123,688、12/13 約 178,118。11/19 的 v1.4.265 加入 Orca Bots（第三方文章記載），12/9 的 v1.4.302 加入「聊天中途換 agent」，12/10 的 v1.4.304 讓 Codex、Antigravity 終端機自動換帳號。推測：多 agent 編排與 Bots 這類功能，加上幾乎每天發版與手機 app，讓它長期被關注；沒有找到單一事件。
- Strata：有明顯的一波。每日新增在 12/1～12/3 約 270～350，12/5 升到 1,091，12/6 達 2,609（當日每日榜第 1），12/7 為 1,953，之後回到約 800～1,300。時間點與 12/4～12/5 的 0.2.26、0.2.27 支援 Qwen4-35B-A3B 並推出 Compact、Balanced、Ultra 三種本機模型包重合，同期有多篇第三方實測文章。推測：新模型支援帶動這一波，但這是時間上的重合，不是證明。
- Magnitude：也有明顯的一波。12/1～12/5 每天只有約 60～200，12/6 升到 975，12/7～12/10 每天約 1,300～1,660（12/9 每日榜第 1），12/11、12/12 回到約 900、760。第三方報導說它在 11/24 重新推出，12 月上旬有多篇介紹「SSD 串流大模型」的文章；本週的版本多是修補與效能調整（0.3.22～0.3.29），12/13 的 0.3.29 加入圖片、文字與 PDF 附件。推測：漲星與媒體曝光和「用 SSD 跑大模型」的賣點有關，找不到單一功能發佈。
- DESIGN.md 選集：12/2 起每日新增從約 270 升到 1,352，12/4～12/5 約 1,400～1,500（12/5 每日榜第 13），之後逐日降到 12/12 的約 490。同期有文章談到 Google 的 DESIGN.md 格式與 npm 下載量，VoltAgent 也在 12/7 發了介紹 DESIGN.md 的部落格文章。推測：DESIGN.md 這個格式本身變熱門帶動了選集，無法證實。
- OpenUI：11 月底每天只有幾十，12/2 起升到數百，12/5～12/7 每天約 1,000～1,255（12/4 每日榜第 3、12/7 第 4），12/9 之後回到每天約 320～440。12/7 發佈 Vue、Svelte 的 1.3.0 與 Swift 版。推測：生成式 UI 題材與多框架支援吸引關注，另有第三方文章提到 A2UI 互通；原因同樣無法證實。
- 共同點（推測）：五個都在解決「讓 AI 寫程式或在本機跑模型」的實際需求，而且都在 GitHub 每週熱門上；上榜本身也會帶來更多曝光。影片沒有提供漲星原因。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-13 台北時間；只是規則與模式掃描，不是安全保證）：只掃了以文字為主的 VoltAgent/awesome-design-md（commit f263c87，223 個檔）；其餘四個是大型程式專案，沒有逐一掃描。結果：score 100、CRITICAL、DO_NOT_INSTALL；issues 48（HIGH 5、MEDIUM 42、LOW 1）；覆蓋率 94.6%（224 個元件中 212 個完整）。HIGH 命中：2 個 YARA（ibm、midjourney 的 DESIGN.md 開頭描述文字）、2 個 Supply Chain（ollama、opencode.ai 的 DESIGN.md 內文引用 curl 安裝指令）、1 個 Memory Poisoning（theverge 的 DESIGN.md 內「Reset state」）。37 個 MEDIUM 是 MCP Rug Pull。這些都是設計說明文件裡的文字樣式命中；DO_NOT_INSTALL 不是惡意程式的證明，也沒有重跑任何程式。

相近條目：Orca 已有 SEQ 0001，Awesome DESIGN.md 已有 SEQ 0028，Magnitude 已有 SEQ 0167（Nick Saraev）與 SEQ 0171（David Ooi）。這則是另一個上傳者的週榜整理，涵蓋五個專案，不與上述條目合併，只互相參照。Strata 與 OpenUI 在站內沒有找到既有條目。

互動重現：[github-weekly-top5-stars-check](https://wiki.singularityengine.dev/demos/github-weekly-top5-stars-check/)（查核卡，列出五個專案的本週新增星數、功能與星數走勢，並區分查證、影片說法與推測；不會安裝或 clone 任何東西）。GIF：片頭、OpenUI、DESIGN.md 選集、Magnitude、Strata、Orca 六格；已略過片尾的前五名回顧與訂閱字卡。token 用量未提供。

![GitHub 本週熱門前五名：片頭、OpenUI、DESIGN.md 選集、Magnitude、Strata、Orca](../assets/gifs/v121-augur-github-weekly-top5.gif)
