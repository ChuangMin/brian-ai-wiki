# Skills／MCP／工具

中文 | [English](../en/docs/skills-mcp-tools.md)

[回首頁](../README.md)

通用的 agent 能力元件：MCP、skill、開發方法論 skill、語音、抽取模型

### [earshot](https://github.com/Leonxlnx/earshot)

讓 agent 在本地端處理語音的工具

![earshot 的 GitHub 預覽](https://opengraph.githubassets.com/1/Leonxlnx/earshot)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 3,290 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

讓 agent 在本地處理語音

### [axuse](https://github.com/ctoldigital/axuse)

透過無障礙樹操作瀏覽器的 MCP 工具

![axuse 的 GitHub 預覽](https://opengraph.githubassets.com/1/ctoldigital/axuse)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 648 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

透過無障礙樹操作瀏覽器，走 MCP

### [imozuru](https://github.com/MaryCache/imozuru)

沿引用追回原始文獻的 Claude Code skill

![imozuru 的 GitHub 預覽](https://opengraph.githubassets.com/1/MaryCache/imozuru)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 1,385 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

沿引用往回追到原始文獻的 Claude Code skill

### [audio-studio-mcp](https://github.com/kanaworksai-hue/audio-studio-mcp)

在本地生成音樂與音效的 MCP 工具

![audio-studio-mcp 的 GitHub 預覽](https://opengraph.githubassets.com/1/kanaworksai-hue/audio-studio-mcp)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 541 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

在本地生成音樂和音效

### [Cloudflare Clairic 抽取模型](https://blog.cloudflare.com/clairic-extraction-model/)

一次前向就抽出結構化欄位的 Cloudflare 模型

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | 截圖（Marc.AI） |

2026-10-19 Workers AI 預覽模型 @cf/cloudflare/clairic：給文字（最多 4 張圖）加欄位 schema，一次前向就回傳有型別的值，不生成 token，附信心分數、null 機率與字元位置。每百萬輸入 token $0.10、輸出不收費，預告開權重。多步數學與預測仍弱

### [Superpowers](https://github.com/obra/superpowers)

讓 coding agent 先釐清需求、寫計畫、TDD 再動手的 skill 方法論

![Superpowers 的 GitHub 預覽](https://opengraph.githubassets.com/1/obra/superpowers)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 309.7k | Brian 推薦清單 2026-10-31 |

Jesse Vincent（obra）的 agentic skills 框架：agent 一開工先 brainstorming 問清楚需求、分段給你確認設計，再寫出連新手都能照做的實作計畫，強調紅綠 TDD、YAGNI、DRY，最後用 subagent-driven-development 逐項派工並審查成果；skill 會自動觸發。支援 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI、Grok Build 等。安裝：Claude Code 用 `/plugin install superpowers@claude-plugins-official`，Cursor 用 `/add-plugin superpowers`；MIT。預設會載入官網 logo 統計版本，可用 `SUPERPOWERS_DISABLE_TELEMETRY` 關閉。

### [Matt Pocock Skills（Skills For Real Engineers）](https://github.com/mattpocock/skills)

Matt Pocock 每天用的小型工程 skill，主打先對齊再寫碼

![Matt Pocock Skills（Skills For Real Engineers） 的 GitHub 預覽](https://opengraph.githubassets.com/1/mattpocock/skills)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 319.2k | Brian 推薦清單 2026-10-31；[影片 47](https://www.facebook.com/reel/1815732602882824) |

TypeScript 講師 Matt Pocock 從自己 .agents 目錄公開的 skill 集，刻意做得小、可組合、不綁流程（相對 GSD、BMAD、Spec-Kit 那種接管整個流程的做法）。招牌是 /grill-me、/grill-with-docs：開工前讓 agent 反過來拷問你需求，順便建立專案共用詞彙表（ubiquitous language）並把難解釋的決策寫成 ADR，讓 agent 用詞精簡、命名一致。安裝：Claude Code 用 `claude plugin install mattpocock-skills@claude-plugins-official`，其他 agent 用 `npx skills@latest add mattpocock/skills`；MIT。

### [Ponytail](https://github.com/DietrichGebert/ponytail)

讓 agent 像資深工程師一樣少寫程式、先重用現有元件的 skill

![Ponytail 的 GitHub 預覽](https://opengraph.githubassets.com/1/DietrichGebert/ponytail)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 181.2k | Brian 推薦清單 2026-10-31 |

DietrichGebert 的「懶惰資深工程師」skill：只寫任務需要的程式，優先重用 repo 既有元件，但不准砍驗證、錯誤處理、安全與無障礙。附 /ponytail-review（連 diff 以外受影響的檔案一起審）、/ponytail-audit 等指令。README 自述 Ponytail 5 在 Claude Code 39 個任務的測試：程式碼 -53%、時間 -41%、成本 -26%、token -45%，高風險邏輯 98% 附測試（無 skill 為 68%），屬作者自測。安裝：Claude Code 先 `/plugin marketplace add DietrichGebert/ponytail` 再 `/plugin install ponytail@ponytail`，其他 agent 可直接放 AGENTS.md；MIT。作者提醒只從這個 repo 或 npm `@dietrichgebert/ponytail` 安裝，帶 .exe／.dll 的是假冒版。

### [CLI-Anything：讓所有軟體都有命令列](https://github.com/HKUDS/CLI-Anything)

自動幫專業軟體生出命令列，讓 AI agent 不用點畫面就能操作

![CLI-Anything：讓所有軟體都有命令列 的 GitHub 預覽](https://opengraph.githubassets.com/1/HKUDS/CLI-Anything)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 57.9k | [影片 26](https://www.facebook.com/reel/1857279712725267) |

香港大學 HKUDS 的開源專案（repo 簡介：Making ALL Software Agent-Native）：替專業軟體自動產生 CLI，讓 agent 用指令操作，而不是截圖加點擊。在 Claude Code 執行 `/cli-anything <軟體路徑或 GitHub 網址>`，走 7 個階段：分析程式碼→設計 CLI→實作→規劃測試→寫測試→寫測試文件→發佈到 PyPI。會呼叫真的軟體（LibreOffice 轉 PDF、Blender 算圖），輸出結構化 JSON，文案稱有 2,000+ 個測試；CLI-Hub（https://clianything.cc/ ）讓 agent 搜尋、安裝社群做好的 CLI（SKILL.md）。影片示範 FreeCAD 做好奇號風探測車、Blender 軌道中繼無人機、《殺戮尖塔 2》CLI；但畫面上的殺戮尖塔看起來是一代不是二代，示範畫面也是 README 裡美化過的展示。和本 wiki 的 blender-skills、Spider Walker 等 DCC 項目是同一方向：讓 agent 用可測試的介面操作 3D 軟體。Python、Apache-2.0，2026-03-08 建立、5.2k fork。影片是小礦工挖挖礦的繁中 AI 配音。配樂：無。

### [archify：把想法或程式碼變成互動架構圖](https://github.com/tt-a1i/archify)

讓 AI agent 把想法、計畫或程式碼轉成可互動的圖

![archify：把想法或程式碼變成互動架構圖 的 GitHub 預覽](https://opengraph.githubassets.com/1/tt-a1i/archify)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 92.0k | Brian 推薦清單 2026-10-31 |

給 Claude Code、Codex 等 agent 用的 skill，把一個想法、計畫或整個 codebase 轉成互動式圖表。Apache-2.0，2026-04-15 建立，官網 https://archify.si 。出自 Brian 的文字推薦，無影片。配樂：不適用（無影片）。

### [diagram-design：編輯級品質的圖表 skill](https://github.com/cathrynlavery/diagram-design)

讓 AI agent 畫出雜誌等級的 HTML＋SVG 圖表

![diagram-design：編輯級品質的圖表 skill 的 GitHub 預覽](https://opengraph.githubassets.com/1/cathrynlavery/diagram-design)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 63.4k | Brian 推薦清單 2026-10-31 |

給 Claude Code、Codex、Copilot、Cursor 等 agent 用的圖表 skill，產出獨立 HTML 加內嵌 SVG 的編輯級品質圖表。MIT，官網 https://diagramdesign.dev 。中文 fork patrick-xin/diagram-design-zh（https://github.com/patrick-xin/diagram-design-zh ，48 ⭐）內建中日韓文字排版。出自 Brian 的文字推薦，無影片。配樂：不適用（無影片）。

### [PPT Master：文件或主題 → 可編輯的原生 PPTX（AI 技能包）](https://github.com/hugohe3/ppt-master)

丟 PDF／Word／文字或只給主題，AI 做出文字框、形狀、圖表都能改的真 PowerPoint，不是圖片

![hugohe3/ppt-master 的 GitHub 預覽](https://opengraph.githubassets.com/1/hugohe3/ppt-master)

![hugohe3/ppt-master-examples 的 GitHub 預覽](https://opengraph.githubassets.com/1/hugohe3/ppt-master-examples)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高 | 71.6k | [影片 39](https://www.facebook.com/reel/1051071164608370) |

小礦工挖挖礦上傳的 1:28 影片，畫面是官方範例網站的錄影，沒有現場生成示範。給 Claude Code、Cursor、Codex CLI 用的技能包。功能：生成前先確認模板、比例、頁數等規格（要求快速模式才跳過）；圖表預設是可編輯的形狀，加參數可改成原生圖表；會加轉場與動畫，並把旁白稿寫進備忘稿；圖片來自 AI 生成或開放圖庫，並在投影片上標註來源；也能套用公司模板並保留原設計。官方範例站有 72 份簡報、1012 頁，涵蓋中、日、韓、德文；範例 repo：https://github.com/hugohe3/ppt-master-examples （22 ⭐）。需求：Python 3.10–3.14 加一個 AI 程式助理。作者提醒別期待第一次就完美，仍要自己再修。值得一看的 fork：academic-ppt-master（論文轉 PPTX）、ppt-master-plus。MIT，2025-12-10 建立，最近推送 2026-10-30。可信度：高，星數與 GitHub API 一致；片尾只問你最想先做哪份簡報，是輕微的留言引導，不算引流。配樂：輕快、俏皮的電子配樂（休閒遊戲風）。無 GIF 片段。

### [VibeVoice：微軟開源語音 AI（長音檔 ASR＋說話者分離＋即時 TTS）](https://github.com/microsoft/VibeVoice)

一次吃進最長約 1 小時錄音，直接輸出「誰講・幾秒・講什麼」的逐字稿，另有可在 Colab 跑的即時語音合成

![microsoft/VibeVoice 的 GitHub 預覽](https://opengraph.githubassets.com/1/microsoft/VibeVoice)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高 | 55.1k | [影片 40](https://www.facebook.com/watch/?v=2181912112534967) |

AI懶人報上傳的 59 秒影片，AI 語音國語旁白。重點：VibeVoice-ASR 不用先把長錄音切段，單次處理最長約 1 小時，同時做說話者分離與時間戳（誰講、幾秒到幾秒、講什麼），支援 50 多種語言，可給熱詞（hotwords）提高專有名詞辨識率（旁白念成 WhyVoice，正確是 VibeVoice）；另有即時 TTS，附 Colab T4 快速上手筆記本。示範片段是官方 demo 的 Jimmy Fallon 訪談 Lady Gaga，字幕標出講者 0／講者 1。以前要 ASR 加 diarization 兩個工具接起來，現在一個模型搞定。MIT 授權，2025-08-25 建立，最後推送 2026-10-08；影片顯示 54.9k 星。可信度：高，微軟官方 repo，影片內容與 README 一致；片尾只叫人追蹤，沒有導流。配樂：烏克麗麗加輕打擊樂。

![VibeVoice 官方 demo：Jimmy Fallon 訪談片段逐句標出講者 1／講者 0 與字幕](../assets/gifs/v40-vibevoice-diarization.gif)

GIF：影片 0:22.5–0:26，說話者分離示範。

### ⚠️ [Android 手機 AI agent（ADB 無線偵錯＋Claude Code MCP）｜預覽圖是替代方案 mobile-mcp，不是影片的 repo](https://www.facebook.com/reel/1628595922149351)

宣稱「某 GitHub repo＋Opus 5.5」能讓任何 Android 手機變成免手動 agent，但影片裡的 repo 查無此帳號；底層手法只是 ADB 無線連線加截圖、點擊、打字

替代方案預覽（不是影片裡的 repo）：⚠️ [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp)

![替代方案 mobile-next/mobile-mcp 的 GitHub 預覽（不是影片的 repo）](https://opengraph.githubassets.com/1/mobile-next/mobile-mcp)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・宣稱待驗證・可信度低 | —（替代方案 mobile-mcp：10.2k） | ⚠️ [影片 43](https://www.facebook.com/reel/1628595922149351) |

Tauhid IQ 上傳的 17 秒影片，沒有旁白。上半部是標題「dkrv-dev / Reverse Engineer Phone」的 GitHub 頁面（頁面顯示 17k 星、2.1k fork），About 寫「Turn any Android phone into an agent that uses its own apps over Wi-Fi. Say one sentence. Claude taps the rest.」，README 列出 tools/phone.py --probe、tools/agent.sh、claude mcp add phone tools/venv/bin/python tools/mcp.py；下半部是 Windows cmd.exe 的執行紀錄，加上一支真手機放在桌上加速播放，自己開 Telegram、再開到 Play 商店的 ChatGPT 頁面。英文說明文步驟：手機與筆電連同一個 Wi-Fi→開發人員選項開啟無線偵錯→把 repo 和手機「關於手機」截圖連同提示詞貼給 Claude Code→Opus「找到漏洞」（其實就是走網路的 ADB）→探測型號、版本、已安裝 App 並存還原點→寫出只有 3 個工具（看畫面、點擊、打字）的 agent→加進 Claude Code 當 MCP→按一次 Allow，說「open Telegram and install ChatGPT」。還宣稱支援 40 個品牌、300 多款機型、免 root；結尾寫「Find GitHub repo + full prompt below」卻沒給 repo。查證：⚠️ https://github.com/dkrv-dev 回 404（帳號不存在），GitHub API 搜尋也找不到這個 repo；而且 GitHub repo 名稱不能有空格，頁面很可能是做出來的假畫面或已刪除。Opus 5.5 只是說明文點名的模型，這裡不做判斷。可信度：低，repo 查無、數字無從驗證，加上「repo＋完整提示詞在下面」的導流寫法和誇張口吻。手法本身是真的也很普通：adb connect 走 Wi-Fi，再用截圖、點擊、輸入文字三個動作操作手機，就是標準做法。可用的替代方案（不是影片裡的 repo）：mobile-next/mobile-mcp（⚠️ https://github.com/mobile-next/mobile-mcp），10,198 星，Apache-2.0，MCP server，支援模擬器與實機，可接 Claude Code、Codex、Cursor。配樂：phonk／電子。

![影片下半部：cmd.exe 執行紀錄加上桌上的手機自己開 Telegram 與 Play 商店](../assets/gifs/v43-android-adb-agent.gif)

GIF：影片 0:02–0:06，終端機紀錄與手機自動操作（加速播放）。

### ⚠️ [Scrapling：Python 網頁爬取框架（隱形瀏覽器＋MCP）](https://github.com/D4Vinci/Scrapling) ⚠️

整合隱形瀏覽器、代理輪替、CSS／XPath 與 Markdown 輸出的 Python 爬蟲框架，並附 MCP

![D4Vinci/Scrapling 的 GitHub 預覽](https://opengraph.githubassets.com/1/D4Vinci/Scrapling)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・可信度中 | 100.2k | ⚠️ [影片 45](https://www.facebook.com/reel/2088263658998884) ⚠️ |

小礦工挖挖礦上傳的 1:26 繁中影片，畫面是做成 GitHub UI 的投影片／動態設計（非真實錄屏），顯示約 97.1k 星、10.2k fork。介紹 Scrapling：Python 框架，整合快速請求、隱形瀏覽器、解析（CSS／XPath）、整站爬取（節流、暫停續爬、代理輪替）、輸出 JSON／CSV，並可把網頁轉成 Markdown 餵給 AI；也有 MCP server 讓 Claude、Cursor 這類代理直接用。影片宣稱可自動處理 Cloudflare 驗證頁（宣稱待驗證）。查證：真實 repo 為 ⚠️ [https://github.com/D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) ⚠️ ，BSD-3-Clause，2024-10-13 建立，GitHub API 2026-11-09 為 100.2k 星／10.5k fork（與畫面接近）、未封存、最近推送 2026-11-09（台北時間）。官網 ⚠️ [https://scrapling.readthedocs.io/en/latest/](https://scrapling.readthedocs.io/en/latest/) ⚠️ 。片尾要留言「爬蟲」才私訊連結，屬引流；repo 本身可直接開啟。配樂：未標。SkillSpector 掃描待補（本批不 clone；URL 模式被 SSRF 擋下）。

### [Altair AI：五個公開 agent skill／設定清單](https://github.com/addyosmani/agent-skills)

動態看板整理五個公開 skill／設定 repo：Matt Pocock、Addy Osmani、Cloudflare、Obsidian CEO、Google

![addyosmani/agent-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/addyosmani/agent-skills)

![cloudflare/security-audit-skill 的 GitHub 預覽](https://opengraph.githubassets.com/1/cloudflare/security-audit-skill)

![kepano/obsidian-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![google/elephant-goldfish-model 的 GitHub 預覽](https://opengraph.githubassets.com/1/google/elephant-goldfish-model)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度高 | — | [影片 47](https://www.facebook.com/reel/1815732602882824) |

Altair AI 上傳的 21 秒 Facebook Reel，動態設計 skill 看板（非真實錄屏），橫幅 Follow Altair AI。畫面列出五個 repo（畫面星數／說明文星數與 API 2026-11-09 對照）：① mattpocock/skills（畫面 295.8K、文案 318K、API 319.2k）→ 已有條目 SEQ 0058，本則只加來源、不重複建檔；② addyosmani/agent-skills（畫面 86.9K、文案 92K、API 114.3k，MIT，最近推送 2026-11-01）；③ cloudflare/security-audit-skill（畫面／文案 63.9K、API 67.5k，MIT，最近推送 2026-09-14）；④ kepano/obsidian-skills（畫面 58.0K、文案 51K、API 51.2k，MIT，最近推送 2026-09-15；與影片 48 交叉）；⑤ google/elephant-goldfish-model（畫面 13.4K、文案 14.8K、API 15.9k，Apache-2.0，最近推送 2026-11-09）。五個帳號與 repo 皆可直接開啟。配樂：未標。GIF 片段：0:00–0:02（https://wiki.singularityengine.dev/assets/gifs/v47-altair-skill-board.gif）。SkillSpector 掃描待補（本批不 clone）。

![Altair AI skill 看板](../assets/gifs/v47-altair-skill-board.gif)

GIF：影片 0:00–0:02，Altair AI skill 看板（動態設計，非錄屏）。

### [倉頡 SKILL 2.0（cangjie-skill）：長影片／課程／播客蒸餾成 Agent Skills](https://github.com/kangarooking/cangjie-skill)

把長影片、課程、播客、書的文字內容蒸餾成可呼叫的 Agent Skills（步驟、框架、安全邊界）；搭配 video-downloader skill 先下載與轉寫

![kangarooking/cangjie-skill 的 GitHub 預覽](https://opengraph.githubassets.com/1/kangarooking/cangjie-skill)

![kangarooking/kangarooking-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/kangarooking/kangarooking-skills)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・可信度中 | 12.5k | [影片 53](https://www.facebook.com/reel/1308612614774010) |

一人公司研究所上傳的 3:15 Facebook Reel（來源標 B 站 AI袋鼠帝／kangarooking）。工具：kangarooking/cangjie-skill（畫面稱倉頡 SKILL 2.0；README 版本徽章 2.5.0），並搭配同作者的 [video-downloader](https://github.com/kangarooking/kangarooking-skills/tree/main/video-downloader) skill。流程：影片連結→下載→抽音訊→語音轉文字→cangjie-skill 把文字蒸餾成可重用 Agent Skills（步驟、框架、安全邊界）。這是**文字蒸餾**，不是畫面／多模態視覺分析——Facebook 說明文寫「多模態、同時理解畫面和聲音」與實際流程不符，已更正。輸入可為長影片、課程、播客、書；作者示範搭配 Longcat-2.0 與 Claude Code。宣稱（畫面僅素材片、**未驗證**）：Andrew Ng 2026 課程 26 支／4 小時以上→約 1 小時產出 25 個 skills；4 支 YouTube（80+ 分鐘）→ 8 個 skills。無留言換連結、無安裝指令畫面。查證（GitHub API 2026-11-10 台北時間）：repo 存在，MIT，12,523 星／1,481 fork，未封存，建立 2026-04-16，最近推送 2026-10-02 11:17 Asia/Taipei；母 repo kangarooking-skills 715 星、無 license 欄、最近推送 2026-11-04。可對照 SEQ 0095、0057、0058、0094。配樂：未標。GIF：0:33–0:38（https://wiki.singularityengine.dev/assets/gifs/v53-cangjie-skill-distill.gif）。SkillSpector 掃描待補（本批不 clone）

![倉頡 skill 蒸餾流程示意](../assets/gifs/v53-cangjie-skill-distill.gif)

### ⚠️ [Broch Builds：10 個新 Claude Code／Codex skill 清單](https://github.com/heydamir/unslop) ⚠️

短片列出多個設計／動畫 skill repo，片尾要留言 SKILLS 才寄 320 份清單

![heydamir/unslop 的 GitHub 預覽](https://opengraph.githubassets.com/1/heydamir/unslop)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・可信度中 | 14.2k | ⚠️ [影片 63](https://www.facebook.com/reel/1439815074924674) ⚠️ |

Broch Builds 上傳的約 12 秒 Facebook Reel（2026-11-11）。說明文要留言 SKILLS 才寄「依 GitHub 星數排序、附安裝指令的 320 份清單」，屬引流。畫面點名的 repo 查證（GitHub API 2026-11-11 台北時間）：存在——⚠️ [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) ⚠️（2,345 星，MIT，最近推送 2026-11-09 14:00 Asia/Taipei）；⚠️ [elvarofficial/teardown](https://github.com/elvarofficial/teardown) ⚠️（3,076，MIT，2026-10-31 22:01）；⚠️ [t3dotgg/tstack](https://github.com/t3dotgg/tstack) ⚠️（3,469，MIT，2026-11-11 19:33）；⚠️ [heydamir/unslop](https://github.com/heydamir/unslop) ⚠️（14,232，CC-BY-4.0，2026-11-09 05:18；畫面稱 #1、＋13,630，增幅未核對）。畫面路徑 mromdev/claude-animated-shorts 回 404；名稱只差一字母、確實存在的是 ⚠️ [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) ⚠️（2,867，MIT，2026-11-01 13:57）。benjitaylor/stageshow、haydenchetty/floorplan 皆 404，未猜測替代。#4 Earshot、#3 Rea-Video、#2 PixelFX 未給 repo（Earshot 已有條目 SEQ 0011，本則不另猜路徑）。已核到的 repo SkillSpector 掃描待補（本批不 clone）。配樂：未標。GIF：0:00–0:10。

![技能清單／repo 看板輪播](../assets/gifs/v61-broch-10-skills.gif)

### [AI懶人報：Anthropic 官方法務外掛（triage-nda／review-contract／legal-risk-assessment／claude-for-legal）](https://github.com/anthropics/knowledge-work-plugins)

介紹 Anthropic 官方法務外掛：knowledge-work-plugins 的 legal 資料夾，以及 claude-for-legal 的領域外掛。預設依美國法與美國實務，台灣相關事項仍應由律師審查。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高 | 35,612／9,992 | [影片 89](https://www.facebook.com/reel/2280311616036852) |

AI懶人報上傳的約 95 秒直式 Facebook Reel（2026-11-13；360×640；Brian 於 2026-11-13 在對話傳來 [這則 Reel](https://www.facebook.com/reel/2280311616036852)）。說明文介紹四塊：triage-nda 把 NDA 分成綠／黃／紅燈；review-contract 先問你站哪邊再逐條標色，紅黃條文附修改建議；legal-risk-assessment 用嚴重程度乘發生機率打分；claude-for-legal 有 12 個領域外掛，其中商務合約可列出 90 天內要通知解約的合約。並寫要付費版 Claude（桌面版 Cowork 或 Claude Code）。說明文也註明這些外掛預設照美國法與美國實務寫，台灣的法律問題與要簽的文件最後還是要律師看；風險備忘錄、續約清單兩段是示意。片尾追蹤 @ai.lanrenbao 是普通追蹤呼籲，不是留言換連結，故不標引流。

查證（2026-11-13 台北時間）：

- 兩個官方倉庫都存在，授權皆為 [Apache 2.0](https://github.com/anthropics/knowledge-work-plugins)：[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)、[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)
- knowledge-work-plugins 官方說明是給知識工作者、主要以 Claude Cowork 使用、也相容 Claude Code 的外掛集；legal 資料夾確實在內。GitHub API 當日 35,612 星（畫面寫 34.6k，數字已過時），最近推送 2026-11-13 10:09 台北時間，掃描用 commit 02717ef
- legal／skills 目錄可見 triage-nda、review-contract、legal-risk-assessment 等技能資料夾，這三個名稱屬實；同資料夾還有 brief、compliance-check、legal-response、meeting-briefing、signature-request、vendor-check。legal／README 的技能表仍寫 contract-review、nda-triage 等較舊名稱，與現有資料夾名不完全一致
- 該 README 的免責聲明寫明：此外掛協助法務流程，不提供法律意見，AI 分析須由合格律師審查後才能作為法律決定依據；預設 playbook 例子反映美國法律立場與 Delaware、New York、California 等管轄，若在其他法系（並舉 EU、UK 等為例）必須先改 playbook 再依賴分析
- claude-for-legal 官方說明是法務工作流程外掛套件。GitHub API 當日 9,992 星（畫面寫破 9,800／9.9k，接近當日數字），掃描用 commit 4a6c651（該淺層 clone 的 main 尖端；倉庫 updated_at 較新，可能含其他活動）
- marketplace.json 列出 13 個外掛：12 個官方領域外掛（commercial-legal、privacy-legal、product-legal、corporate-legal、employment-legal、regulatory-legal、ai-governance-legal、litigation-legal、law-student、legal-clinic、legal-builder-hub、ip-legal），再加上由 Thomson Reuters 維護的合作外掛 cocounsel-legal。說明文的「12 個領域外掛」與官方第一方數量相符
- 官方 README 寫可作為 Claude Cowork 或 Claude Code 外掛安裝，也可經 Claude Managed Agents API 部署
- commercial-legal 確有 renewal-tracker 技能，預設列出未來 90 天內的解約通知期限（紅 0–13 天、橙 14–44 天、黃 45–89 天），與畫面指令說明相符；該段畫面標了「示意」，本則把示意清單視為示範，不把片中列舉的日期當成真實案件
- 官方也強調產出都是供律師審查的草稿，不是法律意見或法律結論，不能取代律師
- 關於「要付費版 Claude」：官方 Cowork 產品頁寫 Claude Cowork is now just Claude，並寫正在推給 Pro、Max 與 Ultra，後續還會有更多方案。外掛文件指定的使用面是 Cowork 或 Claude Code（claude-for-legal 另支援 Managed Agents API）。本則未逐一核對每一種 Claude 方案能否安裝這些外掛

SkillSpector 靜態掃描（2026-11-13 台北時間，skillspector 2.12.0，--no-llm）：

- 對 knowledge-work-plugins 整個倉庫（marketplace 外掛數量很多）以 300 秒逾時未跑完，沒有完整 JSON。改掃其中的 legal 外掛包：issues 1（HIGH 1，位於 README.md，規則為 Anti-Refusal Statement），risk score 20、severity LOW、recommendation SAFE、max_issue_severity HIGH；覆蓋率 100%（14／14 個元件，狀態 complete）
- 對 claude-for-legal 整個倉庫：issues 233（HIGH 22、MEDIUM 207、LOW 4），risk score 100、severity CRITICAL、recommendation DO_NOT_INSTALL、max_issue_severity HIGH；覆蓋率 98.7%（311／315 個元件，狀態 partial）
- 這是規則與模式掃描，不是已確認的產品漏洞；許多命中出在技能說明的用語與 MCP 設定文件

配樂：未標。

![NDA 檢查表與綠燈／黃燈說明](../assets/gifs/v84-legal-plugins.gif)

### [labring/sealos-skills：在 Sealos Cloud 部署應用、資料庫與物件儲存的 agent skill 包](https://github.com/labring/sealos-skills)

labring 的 Sealos Cloud agent skill 包（v2.0.0）。互動入口是 use-sealos，另兩個 skill 給 Brain 託管沙盒。GitHub 未偵測到授權檔，package.json 與多個 manifest 寫 MIT；官方介紹頁仍列出舊的八個 skill。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高 | 84 | [GitHub（2026-11-14）](https://github.com/labring/sealos-skills) |

Brian 於 2026-11-14 22:04 Asia/Taipei 從電腦先傳來 [已失效的 README.zh-TW.md](https://github.com/labring/sealos-skills/blob/main/readmes/README.zh-TW.md)（查證當日 404，目前倉庫沒有 `readmes/` 或 `README.zh-TW.md`），隨後傳來倉庫本身 [labring/sealos-skills](https://github.com/labring/sealos-skills)，並說之後可能參考它來寫自己的 skill。本則依目前 `main` 的 v2.0.0 書寫（最後推送 2026-09-28 08:36 UTC，即 2026-09-28 16:36 Asia/Taipei；提交 `a8e45c97`）。labring 是 Sealos 官方組織，倉庫首頁也指向 [sealos.io/sealos-skills](https://sealos.io/sealos-skills)。

查證當日（2026-11-14 台北時間）GitHub API 星數 84、fork 21、未歸檔；`license` 欄為空，`/license` 端點回 Not Found，倉庫根目錄也沒有 `LICENSE` 或 `COPYING` 檔。`package.json` 與多個 host manifest（例如 `.claude-plugin/plugin.json`、`plugins/sealos` 底下的 Claude／Codex／Cursor／Qoder 清單）寫 `license: MIT`，本則把這記成檔案裡的聲明，不把它當成已附完整授權條款、已獲 GitHub 偵測的 MIT 倉庫。

README 說明這是給 Sealos Cloud 部署與維運用的 agent plugin，同一份 `use-sealos` 可裝到 Claude Code、Codex、Cursor、Qoder、CodeBuddy、Gemini CLI、Qwen Code、DeepSeek Harness、skills.sh、OpenClaw 等；典型用法是對 agent 說 deploy X to Sealos 或「帮我把 X 部署到 Sealos」。2.0 把先前八個 skill 收成三個，舊實作留在分支 `codex/backup-before-next-20260928`。`skills/` 底下三個名字是指向 `plugins/sealos/skills/` 的符號連結，實作只在後者：

- `use-sealos` 是互動入口，負責登入、選部署路徑、資料庫、物件儲存、公開 HTTPS 與部署後檢查，細節放在 `references/`（deploy／build／databases／platform／operate／recipes）與 `scripts/sealos-api.py`（OAuth2 device flow 與 Template API，強調只用 Python 標準庫）、`wait-app.sh`。
- `sealos-deploy` 只在 Brain 託管模式（`SEALAI_DEPLOY_MODE=managed`）走 MCP 閘道（`template_ready`／`deployment_completed`）。
- `k8s-kaniko-job` 是該沙盒沒有 Docker daemon 時，用叢集內 Kaniko Job 建映像並推到 GHCR。互動部署則用 docker buildx。

README 寫三條部署路徑都走 Sealos Template API：模板商店（稱 200+ 一鍵模板，約 3 分鐘）、官方 Docker 映像產生模板（約 5–10 分鐘）、從專案原始碼建 linux/amd64 映像再部署。官方 [App Store 說明](https://sealos.io/docs/guides/app-store/)確認有模板商店，模板來自應用倉庫；200+ 與各路徑分鐘數是 README 數字，本則未清點也未實測。`use-sealos` 的 description 列出可開 PostgreSQL、MySQL、MongoDB、Redis、Kafka，以及 S3 相容物件儲存與公開 HTTPS。官方[總覽](https://sealos.io/docs/overview/intro/)與[資料庫產品頁](https://sealos.io/products/databases/)確認有託管 PostgreSQL、MySQL、MongoDB、Redis，以及內建 S3 相容物件儲存；產品頁另外列了 Milvus（skill 沒寫）。Kafka 未出現在該託管資料庫清單，只在部分 App Store 模板裡作為訊息元件出現，不以 skill 文案當成官方獨立 Kafka 產品。對照官方介紹頁（查證當日）仍寫 eight root skills，並列 sealos-deploy、sealos-database、sealos-s3、sealos-canvas、sealos-app-builder、cloud-native-readiness、dockerfile-skill、docker-to-sealos，與目前 main 的三個 skill 不符，介紹頁尚未跟上 2.0。

值得學習的寫法（依實際檔案，供寫自己的 skill 參考，不是使用教學）：

- 把實作集中在 `plugins/sealos/skills/`，根目錄 `skills/` 只放符號連結給 skills.sh 與通用安裝器。
- 每個 `SKILL.md` 以 `---` 包住 YAML frontmatter，含 `name`、折行 `description`，以及 `allowed-tools` 的 Bash 工具允許清單；本文再分節寫決策樹、路由與執行規則，較長的平台細節改放到 `references/`，需要時再讀。
- 同一倉庫用多份清單分發給不同 host：`.claude-plugin/marketplace.json` 與根目錄 `marketplace.json` 指向 `./plugins/sealos`；Claude 的 plugin 清單在 `.claude-plugin/plugin.json` 與 `plugins/sealos/.claude-plugin/plugin.json`；Codex 用 `.codex-plugin/plugin.json`、`.agents/plugins/marketplace.json` 與 `plugins/sealos/.codex-plugin/plugin.json`；Cursor 用 `.cursor-plugin/marketplace.json` 與 `plugins/sealos/.cursor-plugin/plugin.json`。另外還有 `.qoder-plugin`、`.codebuddy-plugin`，以及 `gemini-extension.json`／`qwen-extension.json`（`contextFileName` 皆為 `CLAUDE.md`，並寫明不主張 slash command）。
- `AGENTS.md` 是給改這個倉庫的 agent 看的專案說明，寫清三個 skill 的分工、各 host 該讀哪份清單、驗證指令與執行安全（刪除資源前要明確確認等）。`CLAUDE.md` 則是給 Gemini／Qwen 等只吃上下文的 host 的短指針：跟著 `use-sealos` 走，不要另發明一套流程，也不在這份檔裡主張 `/sealos`。
- 測試方面，`package.json` 的 `npm test` 跑 `node --test test.js test-host-coverage.js`：`test.js` 檢查 DeepSeek Harness 的 `index.js` 會從打包的 `SKILL.md` 註冊 `use-sealos`，並去掉 frontmatter；`test-host-coverage.js` 檢查 Gemini／Qwen 只載入 `CLAUDE.md`、OpenClaw／CodeBuddy 的指向、`skills/` 符號連結、Brain 所需的兩個兄弟 skill 名稱，以及 README 有寫到的安裝指令。`AGENTS.md` 另列了 use-sealos 與 Kaniko 腳本的 Python unittest，以及改 host 清單時要跑的 `scripts/validate-host-distribution.py`。

SkillSpector 靜態掃描（2026-11-14 台北時間，skillspector 2.12.0，`--no-llm`）針對 `plugins/sealos/skills` 下三個 skill 做遞迴掃描，合併結果 risk score 100、severity CRITICAL、recommendation DO_NOT_INSTALL；分析狀態 complete_with_caveats，各 skill 元件覆蓋率 100%（use-sealos 10／10、k8s-kaniko-job 3／3、sealos-deploy 1／1）。分項：k8s-kaniko-job 11 則（CRITICAL 1、HIGH 5、MEDIUM 5），recommendation DO_NOT_INSTALL；sealos-deploy risk 34、MEDIUM、recommendation CAUTION，3 類發現、6 筆紀錄（HIGH 5、MEDIUM 1）；use-sealos 10 類發現、100 筆紀錄（CRITICAL 1、HIGH 98、MEDIUM 1），recommendation DO_NOT_INSTALL。這是規則與模式掃描，不是已確認的產品漏洞。兩則 CRITICAL 都是腳本把環境變數組成 HTTP 請求再 `urlopen`，對齊 OAuth／Template API／GitHub API 這類部署流程。use-sealos 裡大量 HIGH 是文件與腳本出現 kubeconfig／KUBECONFIG 字樣（Credential Access），以及 `sealos-api.py` 使用 env／network／file_write，但 frontmatter 只宣告 Bash 工具允許清單。另有 `wait-app.sh` 的 `curl -k`（略過 TLS 驗證）。sealos-deploy 的「Never ask the user」命中 Autonomous Decision Making，對應託管模式的控制面流程。安裝前應自行評估，尤其是會寫入 `~/.sealos/kubeconfig`、呼叫 kubectl 與對外 HTTP。

本則無影片，故無 GIF，也不另做互動示範。可對照 SEQ 0057（Superpowers）、0058（Matt Pocock Skills）等其他 skill 包的組織方式。

### ⚠️ [Isaac Wong（@isaac.startup）：7 個 Claude Code 每日指令（/grill-me 等；留言 Claude 加社群）](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/) ⚠️

宣傳圖列出 7 個每日指令；要留言 Claude 才加入社群，並預告免費課程

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流 | — | ⚠️ [Facebook 貼文（2026-11-15）](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/) ⚠️ |

Isaac Wong（@isaac.startup）在 Facebook 社團「台灣 Claude Taiwan」發的圖文貼文（⚠️ [社團貼文](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/)；Brian 於 2026-11-15 01:43 Asia/Taipei 經 LINE 傳來短網址 ⚠️ [share/p/14sjB2JYxbi](https://www.facebook.com/share/p/14sjB2JYxbi/)）。同一作者的 Threads 為 ⚠️ [@isaac.startup](https://www.threads.com/@isaac.startup)。貼文開頭寫 2025 年每天花 6 小時用 ChatGPT 存提示、2026 年改用 Claude Code、把重複工作寫成指令；這段個人經歷未查證。文中列出 7 個他說每天會用的指令，並在圖末宣傳即將更新的免費 Claude 課程（稱內容涵蓋 2026–2027），要留言「Claude」才免費加入社群，故標 ⚠️ 引流。這是靜態宣傳圖，不是操作錄屏。

七個指令與來源如下：

1. `/grill-me`（先想清楚再動手）：來自 Matt Pocock 的公開 skill，見 SEQ 0058（⚠️ [mattpocock/skills](https://github.com/mattpocock/skills) 的 `/grill-me`、`/grill-with-docs`）。
2. `/造假檢測`（動筆前先審自己）：上傳者說是動筆前先查立場、親身經歷與矛盾，屬個人指令，未找到對應的公開 repo。
3. `/last30days`（找出熱門主題）：圖上說明是輸入主題後在 X、Reddit 等平台找過去 30 天的熱門討論。公開名稱對得上的 repo 是 ⚠️ [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)（查證當日 2026-11-15 台北時間，GitHub API 67,648 星、5,948 fork，MIT；貼文沒有附這個網址，本則只寫很可能是這一份，不是已證實為他所裝的版本）。SkillSpector 2026-11-15 CRITICAL / DO_NOT_INSTALL (pattern-only, partial)。掃描看到 cookie／憑證輔助相關的模式命中（例如憑證路徑，以及把環境變數送進網路請求的資料流），這是規則與模式掃描，不是已確認的漏洞或利用證明。該 repo 的 README 自己也寫，要用你自己的 API key 與瀏覽器 session 才能解鎖部分平台。安裝前應自行評估。
4. `/bullet-viral-post`（寫出高互動內容）：圖上寫「我自建的 Skill」，依品牌風格產生 Threads 內容再依回饋優化，屬個人指令，未找到對應公開 repo。
5. `fable-mode`（快速做決定；畫面上沒有斜線）：名稱很普通、同名用法很多，無法對到單一公開 skill。
6. `/content-repurpose`（一條長內容變多個素材）：同樣是常見名稱，無法對到單一公開 skill。
7. `/eli5`（用最簡單的方式解釋）：是通用寫法，不是獨有的公開套件。

本則因宣傳圖是行銷素材，故意沒有做 GIF，公開站也不放海報圖。沒有另做互動 demo（這則是指令清單，不是適合重製的操作畫面）。配樂：不適用（無影片）。

### 0154　Altair AI：Anthropic Academy 七堂免費課學習路徑（概念動畫，非上課錄屏）

淺色概念儀表板依序走完七堂 Anthropic 官方課：Claude 101、AI Fluency、Claude Code 101、Claude Code in Action、Agent Skills、Subagents、MCP。課程頁 2026-11-23 都打得開，報名鈕寫 Register | FREE。官方目錄其實還有更多課；劇院座位數與進度畫面已標示意。另引 2025-05-28 Axios 對 Amodei 的訪問，屬引述而非查核過的預測。來源：影片 110。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫 | — | [影片 110](https://www.facebook.com/reel/2207522713309878) |

Altair AI 約 49.7 秒直式 Reel（1080×1468；2026-11-22 19:44 Asia/Taipei）。短網址 https://www.facebook.com/share/r/1BqmjKZUom/ 。畫面是風格化 CLAUDE CODE／ACADEMY 概念儀表板，不是上課或官方網站錄屏。底部 Follow 橫幅是普通追蹤呼籲，說明文已列出七個課程連結，不標引流。只有配樂、沒有旁白。

中央是七塊扇形觀眾席（標 15 排、每排 98 席、共 1,470 席），底列已寫 PROGRESS, SEATS, LOG: SIMULATED，這些數字與進度都是示意。頂列 COST $0、AT RISK ≤50%、HORIZON 1–5y。建議順序為 basics → fluency → cli → agentic → skills → delegation → mcp。指令列裡的 claude 指令是畫面示意，不能當成現行官方指令手冊。

查證（2026-11-23 台北時間）：七個課程頁都回 200，標題與官方說明大致相符：[Claude 101](https://anthropic.skilljar.com/claude-101)、[AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations)（官方說明含 ethically，說明文少寫了這個字）、[Claude Code 101](https://anthropic.skilljar.com/claude-code-101)、[Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action)、[Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills)、[Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents)、[Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)。七頁報名按鈕都寫 Register | FREE；頁面 JSON-LD 的 isAccessibleForFree 為 false，應理解成要先註冊才能上課，不是已核到的付費牆。Skilljar 目錄裡還有 Claude Platform 101、Introduction to Claude Cowork、認證考試等，影片選了七堂並給建議順序，不是官方完整目錄，也不是官方規定的唯一路徑。[anthropic.com/learn](https://www.anthropic.com/learn) 會轉到 [academy.claude.com](https://academy.claude.com/)（Claude Academy，官網寫 Free courses）；anthropic.com/academy 本次為 404。

畫面另引 2025-05-28 Axios〈[Behind the Curtain: A white-collar bloodbath](https://www.axios.com/2025/05/28/ai-jobs-white-collar-unemployment-anthropic)〉對 Dario Amodei 的訪問：他說 AI 可能讓一半的初階白領工作消失，並在一到五年內把失業率推到 10–20%。這是當時的引述，不是本則查核過的預測；頂列 ≤50% 與 1–5y 只是把這則引述畫成儀表。可對照 SEQ 0094；SEQ 0139 是另一則七個 Claude Code 指令且屬引流，不要併在一起。SkillSpector 不適用。

互動重現：[anthropic-academy-path](https://wiki.singularityengine.dev/demos/anthropic-academy-path/)（可逐步走完七堂建議路徑並連到官方頁；進度為示意，不會代為註冊）。GIF：約 19–25.5 秒，課程從 2／7 走到 3／7，已裁掉底部 Follow 橫幅（[v99-anthropic-academy-path.gif](https://wiki.singularityengine.dev/assets/gifs/v99-anthropic-academy-path.gif)）。

![Anthropic Academy 概念儀表板，課程從 2／7 走到 3／7](../assets/gifs/v99-anthropic-academy-path.gif)

### 0155　AI懶人報：Leon Lin 的 Cook（對參考圖設數字門檻的視覺迴圈 skill）

taste-skill 作者 Leon Lin 把「用參考圖當目標、把門檻寫成數字」的做法開源成 Cook。官方 README 的校正例子與畫面相同（自評 90、你說 60–70，就先扣約 25）。Athenaion 約 45 小時等數字為作者自報。畫面裡 taste-skill 114.6k 星已過時（2026-11-25 API 為 121,123）。來源：影片 111。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 可信度高 | 828（2026-11-25） | [影片 111](https://www.facebook.com/reel/1877078416807783) |

AI懶人報約 50.6 秒直式 Reel（1080×1920；2026-11-24 20:31 Asia/Taipei）。Brian 於 2026-11-25 08:38 Asia/Taipei 在對話傳來 https://www.facebook.com/reel/1877078416807783 ，沒有備註。畫面是翻頁講解卡，不是現場寫程式，也不是演講。片尾是「AI懶人報 YouTube 頻道、追蹤！」，說明文寫追蹤 @ai.lanrenbao，屬普通追蹤呼籲，不標引流。有持續音軌與配樂，曲名未標；未另做逐字聽寫。

說明文：這座古希臘城是 Claude Code 自己寫程式蓋出來的。taste-skill 作者 Leon Lin 把「逼 AI 一路改到像」的做法開源成 Cook。① 目標用圖給（不寫長描述，直接丟參考圖）② 門檻寫成數字（99.9% 像；AI 自評 90、你說只有六七十，之後每輪先扣掉落差）③ 給它時間（你睡覺，它整晚自己改，每輪傳截圖）。用法：在 Claude Code 打 `/cook`，貼上參考圖，問題一次答完就放著。repo 搜尋 Leonxlnx/cook。畫面來源：Leon Lin（@LexnLin）Athenaion、Shanshui、Alpine Lake；GitHub。

畫面對應：開場 Athenaion 古城，標題「不是遊戲」「Leon Lin 用 Claude Code 做的」「是 Claude Code 自己寫程式」「跑了大約 45 小時」。接著 GitHub 風卡片寫 taste-skill Public、114.6k stars、298 watching，並稱作者「開源不到九個月」。再講「能跑 ≠ 做完」，把做法開源成 Cook。① 直接丟圖，標「參考圖（9 張之一）」。② 門檻 99.9%，並寫「他也說：大概做不到」。校正卡：AI「我 90 分」被劃掉，你說 60–70，之後每輪 −25；打分的是沒看過過程的新 agent。③ 給它時間，你睡覺它在改，每改一輪就傳截圖。接著 Shanshui 水墨，寫「10 張參考圖 → 10 幅山水」「連配樂都是程式寫的」。說明文也列 Alpine Lake，本支畫面主要是 Athenaion 與 Shanshui。

查證（2026-11-25 台北時間）：[Leonxlnx/cook](https://github.com/Leonxlnx/cook) 為 MIT（Copyright (c) 2026 Leon Lin），828 星、62 個 fork，建立於 2026-10-31 21:48 UTC（2026-11-01 05:48 Asia/Taipei），HEAD b23cac6。官方安裝指令是 `npx skills add Leonxlnx/cook`，在 Claude Code 打 `/cook`（Codex 為 `$cook`）。README 的 Cook Loop 與影片相符：一次 intake（可接受預設）、用參考圖當門檻、把門檻寫成數字（例如 99.9%）、用你的估分校正模型偏高的自評、過夜迭代、每輪出 stills、未核准前不做最終輸出，並用沒有過程上下文的 critic 打分。`references/target-and-bar.md` 寫 99.9% is probably not reachable. That is the point；校正例子也是「若模型說 90%、使用者說 60 to 70%，就記約 minus 25 的偏移」。

同一 README 的 Made with this — Athenaion 為作者自報，不是本則實測：約 45 小時；55 個子代理、最多 12 路並行；約 4.5 萬行 JavaScript；約 1,100 萬 output tokens；等價 API 花費約 1,800–2,300 美元（實際跑在 Max 方案）；在整合顯示晶片 AMD Radeon 780M 上出 4K；並寫 built by Claude Opus 5.5 to match 9 AI-generated reference images. No external assets。對應貼文 [x.com/LexnLin/status/2111582260818239777](https://x.com/LexnLin/status/2111582260818239777)，倉庫 [Leonxlnx/athenaion](https://github.com/Leonxlnx/athenaion)。同日查證相關展示倉庫：[athenaion](https://github.com/Leonxlnx/athenaion) 735 星、92 個 fork、MIT；[shanshui](https://github.com/Leonxlnx/shanshui) 71 星、11 個 fork、MIT，說明為十幅以程式繪製並動畫的水墨山水，並有合成配樂；[procedural-alpine-lake](https://github.com/Leonxlnx/procedural-alpine-lake) 70 星、16 個 fork，GitHub 未列出 SPDX 授權，說明為全程式渲染的高山湖泊短片，配樂亦為合成。作者展示總頁 [leonlin.de/demos](https://leonlin.de/demos)。

taste-skill 畫面寫 114.6k 星、298 watching，已過時：同日 API 為 121,123 星、8,129 個 fork，MIT，建立於 2026-02-19。影片說「開源不到九個月」，從 2026-02-19 到本片上傳 2026-11-24 約 9 個月又 5 天，略長於九個月。taste-skill 見 SEQ 0030（2026-11-15 記錄 115.7k 星）。SEQ 0141 是另一則把 taste-skill 與其他設計倉庫放進 HUD 的片子，不是 Cook，不要併在一起。同一作者還有 SEQ 0011 earshot。同一上傳帳號另見 SEQ 0087、0131。

SkillSpector 靜態掃描（2026-11-25 台北時間，skillspector 2.12.0，`--no-llm`）對 Leonxlnx/cook（HEAD b23cac6）：issues 5（HIGH 2、MEDIUM 3），risk score 55、severity HIGH、recommendation DO_NOT_INSTALL、max_issue_severity HIGH；覆蓋率 92.3%（12／13 個元件完全檢視，1 個部分檢視，狀態 partial）。兩則 HIGH 都是 AE1，指向 `scripts/side-by-side.mjs`（SKILL.md 以 `node <skill>/scripts/side-by-side.mjs` 呼叫；掃描器寫 referenced artifact was not completely inspected，另有 static parse limit）。三則 MEDIUM 為 README 的未釘版本 `npx skills add Leonxlnx/cook`（RP1），以及 intake.md、templates/ROUNDS.md 的 without asking 類用語（EA2；對應官方「一次問完後自主過夜迴圈」的設計）。這是規則與模式掃描，不是已確認的產品漏洞；DO_NOT_INSTALL 是掃描器依模式給的建議，不能當成已證實的惡意程式。

互動重現：[cook-loop](https://wiki.singularityengine.dev/demos/cook-loop/)（可逐步走完迴圈與校正例子；分數與 Athenaion 數字為示意或作者自報，不會代為安裝，也不重繪那兩件作品的畫面）。GIF：約 8.9–14.0 秒，從「你叫 AI 做畫面」走到「能跑 ≠ 做完／開源成 Cook」，只有講解字卡與標了「示意」的線稿，沒有 Athenaion 或 Shanshui 畫面（[v100-leon-cook-loop.gif](https://wiki.singularityengine.dev/assets/gifs/v100-leon-cook-loop.gif)）。

![翻頁講解卡從「你叫 AI 做畫面」走到「能跑 ≠ 做完／開源成 Cook」](../assets/gifs/v100-leon-cook-loop.gif)

### 0158　Altair AI：九個官方／實驗室 agent skill 倉庫概念儀表板（說明文是另一則 Obsidian 六 repo 清單）

暗色概念儀表板依序點名九個官方或實驗室 agent skill／plugin 倉庫，片尾寫 9 repos → 1,200+ skills、300k+ stars、100+ plugins on top。這是 Altair 概念 HUD，不是操作錄屏；Facebook 說明文卻是另一則 Obsidian 六 repo 清單，與畫面不符，不要和 0095／0097 合併。anthropics/skills 畫面 281.9K 星與當日 API 不符；NVIDIA 與 awslabs 卡片星數也曾閃過偏高數字。來源：影片 114。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度中（說明文與畫面不符） | — | [影片 114](https://www.facebook.com/reel/2358156251641958) |

Altair AI 上傳的約 20.3 秒直式 Facebook Reel（1436×1952、30 fps；info.json 的 timestamp 為 1796037546，即 2026-11-30 11:19:06 UTC、2026-11-30 19:19:06 Asia/Taipei；upload_date 欄為 20261130）。Brian 於 2026-12-01 18:59 Asia/Taipei 經 LINE 傳來 https://www.facebook.com/share/r/1RYHR384md/ ，沒有備註；對應 https://www.facebook.com/reel/2358156251641958 。本則依畫面書寫，不依說明文敘事。畫面是風格化暗色 CLAUDE CODE · agent skills 概念儀表板，標題寫 9 GitHub repos · no prompts by hand，不是真實產品或終端錄屏。底部 Follow Altair AI for more AI tips and tricks 是普通追蹤呼籲，沒有要留言關鍵字換檔，故不標引流。片中只有配樂、沒有旁白（loudness range 約 0.7 LU），曲名未標。左上 PROMPTS NOT WRITTEN 旁的數字會從 55、230、426 累加到片尾約 1,200，並標 repos 1/9 到 9/9；這是 HUD 的 skills loaded 計數，不是 GitHub 倉庫數。下方 pipeline、session log、files、plugins、orchestrator、shipped 等面板都是示意。

Facebook 說明文與畫面不符：說明文稱 Obsidian CEO 與團隊把 second brain 工具放到 GitHub，列出 kepano/obsidian-skills、kepano/defuddle、obsidianmd/obsidian-clipper、obsidianmd/jsoncanvas、obsidianmd/obsidian-sample-plugin、kepano/obsidian-minimal。這份清單接近 SEQ 0097 與 SEQ 0095，但本支畫面完全沒有 Obsidian 倉庫，故只加交叉、不合併。

查證（2026-12-01 晚上 Asia/Taipei，GitHub API 與 default branch HEAD）：

① [anthropics/skills](https://github.com/anthropics/skills)：卡片 281.9K，文案 how Claude makes Word, PDF, PowerPoint, Excel。API 203,005 星、23,760 個 fork，HEAD e4bb5d96。API 未列出倉庫級 SPDX；README 寫許多 skill（含 docx／pdf／pptx／xlsx）為 Apache 2.0，方向與畫面相符。281.9K 與當日星數差距很大，視為畫面錯誤。樹上 20 個 SKILL.md。

② [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)：卡片 37.3K，文案 turns Claude into a sales, legal, finance specialist。API 37,450 星、4,171 個 fork，Apache-2.0，HEAD 0f946530，與 37.3K 接近。頂層確有 sales、legal、finance 等資料夾。法務細節見 SEQ 0131。樹上 252 個 SKILL.md。

③ [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)：卡片約 35K（長條 35.6K），文案 faster React, web design reviews like a senior。API 35,272 星、3,078 個 fork，接近 35K；35.6K 略高。API 未列出 SPDX（SEQ 0141 已註），HEAD 5a37a632。確有 web-design-guidelines 與 react-best-practices（共 9 個 SKILL.md）。另見 SEQ 0031。

④ [huggingface/skills](https://github.com/huggingface/skills)：卡片 11.4K，文案 train and ship AI models、fine-tune · push to Hub。API 11,440 星、809 個 fork，Apache-2.0，HEAD aafb3adf，與畫面相符。README 有 hf-cli、vision trainer、TRL 等。樹上 20 個 SKILL.md。

⑤ [openai/plugins](https://github.com/openai/plugins)：卡片 8.4K，文案 62 ready Codex plugins, from Figma to Notion。API 8,488 星、1,130 個 fork，與 8.4K 相符。API 未列出 SPDX，HEAD 981b02c0。這不是 [openai/skills](https://github.com/openai/skills)，也不是已封存的 plugins-quickstart。plugins/ 底下有 62 個外掛資料夾，README 點名含 figma 與 notion。樹上另有 541 個 SKILL.md（外掛內的 skill 檔，不是 62 這個外掛數）。

⑥ [NVIDIA/skills](https://github.com/NVIDIA/skills)：卡片一度寫 6.2K、文案 500+ skills from NVIDIA own product repos；結尾長條改為 4.2K。API 4,250 星、577 個 fork，與 4.2K 相符，6.2K 視為畫面錯誤。Apache-2.0（README 另標 + CC-BY-4.0），HEAD b3d4dff4。當日樹上 649 個 SKILL.md，故 500+ 以檔案數可成立；不要把 500+ 理解成 plugin 數。

⑦ [cloudflare/skills](https://github.com/cloudflare/skills)：卡片 3.5K，文案 builds and ships on Workers，並示意 wrangler deploy。API 3,554 星、374 個 fork，Apache-2.0，HEAD ff191de7，與 3.5K 接近。這不是 SEQ 0094 的 cloudflare/security-audit-skill。README 確有 wrangler 與 workers-* skill，共 24 個 SKILL.md。

⑧ [microsoft/skills](https://github.com/microsoft/skills)：卡片 3.3K，文案 175 skills + AGENTS.md templates for Azure。API 3,286 星、378 個 fork，MIT，HEAD 47eb3888，與 3.3K 接近。README 確寫 175 skills 與 AGENTS.md 範本；當日樹上有 215 個 SKILL.md，本則把 175 視為官方自述。

⑨ [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)：卡片一度寫 3.7K，稍後改成 1.7K；結尾長條為 1.7K／1.8K。文案 one boss agent runs Claude Code, Codex, Kiro。API 1,792 星、358 個 fork，Apache-2.0，HEAD 26b4ae61，與 1.7K／1.8K 相符；3.7K 視為畫面錯誤。官方說明是本機 supervisor 協調這些 CLI。樹上 66 個 SKILL.md。

片尾 9 repos → 1,200+ skills，並寫 300k+ stars、100+ plugins on top。九庫當日 API 星數合計 308,537（約 308.5k），故 300k+ 以當日總和可以成立。1,200+：九個 HEAD 樹上 SKILL.md 合計 1,796，作為檔案數下限可以成立；片中 GRAPH 的 1,208 SKILLS 與累加計數都是 HUD 示意，不是官方總數。100+ plugins 與 no prompts by hand／0 prompts 是概念動畫宣稱；本則只獨立數到 openai/plugins 的 62 個外掛資料夾，沒有把九庫官方 plugin 總數數成 100+。

同一上傳者另見 SEQ 0094（另一組五個 skill 倉庫看板，不要和本則混為同一支）、0154、0141、0133（說明文與畫面不符的先例）。說明文的 Obsidian 清單見 0095、0097。

SkillSpector 靜態掃描（2026-12-01 晚上 Asia/Taipei，skillspector 2.12.0，`scan --no-llm --recursive`）只掃四個較小倉庫，而且掃描器警告 `--recursive specified but no sub-skills detected`，是把整個倉庫當單一 skill 掃，命中包含 CI 與 README 安裝例句，分數會被灌高。huggingface/skills（aafb3adf）：issues 137（HIGH 21、MEDIUM 94、LOW 22），risk 100、CRITICAL、DO_NOT_INSTALL；覆蓋率 89.9%（狀態 partial）。cloudflare/skills（ff191de7）：issues 134（HIGH 8、MEDIUM 126），同樣是 risk 100／CRITICAL／DO_NOT_INSTALL；覆蓋率 97.7%（狀態 partial）。vercel-labs/agent-skills（5a37a632）：issues 56（HIGH 30、MEDIUM 23、LOW 3），risk 100、CRITICAL、DO_NOT_INSTALL；覆蓋率 85.5%（454／531 完全檢視，77 部分檢視，狀態 partial）。anthropics/skills（e4bb5d96）：掃描器在 `--recursive` 下只偵測到 template/ 裡的 template-skill，issues 0、risk score 0、severity LOW；沒有把 skills/ 底下的文件與範例 skill 當成子技能掃進去，故這次結果不能當成整個倉庫的安全結論。另外五個較大倉庫未掃（openai/plugins 7,845 個檔、NVIDIA/skills 13,072、microsoft/skills 3,880、knowledge-work-plugins 1,861、awslabs/cli-agent-orchestrator 3,877），比照 SEQ 0141，不自動重試。這是規則與模式掃描，不是已確認的產品漏洞；DO_NOT_INSTALL 不能當成已證實的惡意程式。

互動重現：[nine-official-skill-repos](https://wiki.singularityengine.dev/demos/nine-official-skill-repos/)（九張可點查核卡；星數與授權是 2026-12-01 快照，不會連網，也不會代為安裝）。GIF：約 14.5–19.9 秒四張關鍵畫面，從 Microsoft 175 skills 卡走到 AWS CLI Agent Orchestrator，再停在片尾 9 repos → 1,200+ skills；已裁掉底部 Follow 橫幅（[v103-nine-official-skill-repos.gif](https://wiki.singularityengine.dev/assets/gifs/v103-nine-official-skill-repos.gif)）。

![概念儀表板從 Microsoft skills 卡走到片尾 9 repos → 1,200+ skills](../assets/gifs/v103-nine-official-skill-repos.gif)

### ⚠️ [AI郵報：五個公開 agent skill 倉庫與 Skill Shot 29（⚠️ 留言「Skill」換課程連結）](https://github.com/mattpocock/skills) ⚠️

字卡疊在一支 X 貼文影片上，介紹與 SEQ 0094 相同的五個公開 agent skill 倉庫，並宣傳 12/22 的 Skill Shot 29 直播課。五個倉庫都查得到，但畫面 54 萬星與最大一個 31 萬星都已過時。說明文與片尾要留言「Skill」才私訊課程連結，屬引流；公開課程頁可直接開啟。「11/29 整理影片一週 30 萬人看」未核對來源與數字。來源：影片 118。

![mattpocock/skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/mattpocock/skills)

![addyosmani/agent-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/addyosmani/agent-skills)

![cloudflare/security-audit-skill 的 GitHub 預覽](https://opengraph.githubassets.com/1/cloudflare/security-audit-skill)

![kepano/obsidian-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![google/elephant-goldfish-model 的 GitHub 預覽](https://opengraph.githubassets.com/1/google/elephant-goldfish-model)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・字卡講解・可信度中（五個倉庫對得上既有條目；星數已過時；11/29 觀看數未核） | —（各 repo 見內文） | ⚠️ [影片 118](https://www.facebook.com/reel/1149756874361724) ⚠️ |

AI郵報上傳的約 31.6 秒直式 Facebook Reel（1080×1920、30 fps；info.json 的 timestamp 為 1796542229，即 2026-12-06 07:30:29 UTC、2026-12-06 15:30:29 Asia/Taipei；upload_date 欄為 20261206）。Brian 於 2026-12-07 00:02 Asia/Taipei 在對話傳來 [這則分享連結](https://www.facebook.com/share/r/1Cq635Jse4/)，沒有經 LINE，也沒有備註；對應 https://www.facebook.com/reel/1149756874361724 。前半是字卡疊在一支 X 貼文影片上（畫面註記：畫面：X 貼文影片。旁白為 AI 生成語音），不是本則自己的操作錄屏；背景是風格化的 Agent Skills 圖譜與星數看板。後半是觀點動畫，以及 AI郵報學院 Skill Shot 29 的課程頁截圖與早鳥倒數卡。說明文與畫面主題相符。說明文與片尾都要觀眾留言「Skill」，再私訊課程連結，屬引流，故標 ⚠️。公開課程頁可直接開啟：[Skill Shot 29 課程頁](https://academy.aiposthub.com/p/skill-shot-29-agent-skills-workflow)，不必靠私訊。

說明文稱 Google、Cloudflare 和前 Chrome 工程師公開 AI 工作技能，把做事方法整理成代理可以遵循的流程；Skill Shot 29 直播課在 12/22 20:00，由維元拆解 grill-me、pstack、OpenSpec，早鳥至 12/15 中午 12:00。

畫面字卡依序是：Google、Cloudflare 都公開 AI 工作方法；一句「先寫測試」、AI 就照他的整套流程做；五個技能庫 54 萬星、最多的一個 31 萬星；整理影片 11/29、一週超過 30 萬人看；觀點是高手不再每次從頭講做法，改寫成技能交給 AI；接著是 Skill Shot 29 課程頁（拆解 31 萬星專案、314.4k Stars 示意資料夾，並點名 grill-me、pstack、OpenSpec）；最後是早鳥倒數 12/15（二）中午 12:00 截止、留言「Skill」課程連結私訊給你、過了就恢復原價，以及 AI POST 標誌。GIF 已略過課程海報與留言換連結卡。

背景圖譜可以讀到與 [SEQ 0094](skills-mcp-tools.md) 相同的五個倉庫，星數看板寫 MAT 307.2K、ADY 113.9K、CFL 65.9K、OBS 50.0K、DGL 13.4K，頂列還有 5 REPOS、548.4k STARS。對得上的是 [mattpocock/skills](https://github.com/mattpocock/skills)（可見 grill-me）、[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（可見 spec-driven-development、test-driven-development、shipping-and-launch）、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)（可見 recon）、[kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)（可見 json-canvas），以及 [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)。看板與圖譜上的工作數、tok/s、coverage 等是示意數字，不是可核的產品遙測。

查證（2026-12-07 凌晨 Asia/Taipei，GitHub API 與公開課程頁）：五個倉庫都存在、未封存。

- [mattpocock/skills](https://github.com/mattpocock/skills)：341,013 星、28,939 個 fork，MIT，預設分支 main 的 HEAD 為 c31e1691（推送 2026-12-06 13:30:16 UTC、21:30:16 Asia/Taipei）。
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)：122,993 星、12,786 個 fork，MIT。
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)：82,699 星、5,637 個 fork，MIT。
- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)：56,674 星、3,995 個 fork，MIT。
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)：25,430 星、1,885 個 fork，Apache-2.0。

五個加總 628,809 星，約 62.9 萬，比畫面「54 萬星」與頂列 548.4k 都高，那些數字已過時。最大一個是 mattpocock/skills，當日 341,013 星，比字卡「31 萬星」、看板 307.2K 與課程頁 314.4k Stars 都高，同樣已過時。課程頁把 314.4k Stars 畫在 grill-me／pstack／openspec 資料夾旁，容易讓人以為是這三個工具的合計；314.4k 只接近舊的 mattpocock/skills 星數，不是這三個倉庫相加。grill-me 是 mattpocock/skills 裡的 skill（實際執行會呼叫同倉的 grilling）；pstack 是 [backnotprop/pstack](https://github.com/backnotprop/pstack)（當日 6,175 星，MIT）；OpenSpec 是 [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)（當日 76,529 星，MIT，網站 [openspec.dev](https://openspec.dev/)）。

「11/29 整理影片一週超過 30 萬人看」在說明文與字卡都有，但沒有附上該則影片網址，本則未核對來源與觀看數，視為未驗證。

公開課程頁確認直播在 2026-12-22 星期二 20:00–21:30 GMT+8，標題與影片相符，並寫原價 NT$800。說明文與字卡另寫早鳥至 12/15 中午 12:00、過了恢復原價；本則在課程頁摘錄的正文裡沒有看到早鳥價或 12/15 欄位，早鳥條件以課程頁當時顯示為準。講師在課程頁署名維元（「資料科學家的工作日常」）。本則不轉述課程頁上的個人經歷清單。

SkillSpector 靜態掃描（2026-12-07 台北時間，skillspector 2.12.0，`scan --no-llm`）：只掃官方 skill 包，沒有把五個倉庫或 pstack 的整份 skill 目錄當單一 skill 掃。

- `mattpocock/skills` 的 `skills/productivity/grill-me`（commit c31e1691）是一份很短的轉接說明，會改去呼叫 grilling：issues 0；risk score 0、severity LOW、recommendation SAFE；覆蓋率 100%（2 個元件都完整）。
- 同倉 `skills/productivity/grilling` 才是實際內容：issues 1（MEDIUM 1，EA2，命中「能自己查的事實不要拿去問使用者」這類寫法）；risk score 8、severity LOW、recommendation SAFE；覆蓋率 100%（2 個元件都完整）。這是 pattern 命中，不是實測漏洞。
- `Fission-AI/OpenSpec` 的 `skills/openspec`（commit 7413e414，含 SKILL.md 與兩份 references）：issues 0；risk score 0、severity LOW、recommendation SAFE；覆蓋率 100%（3 個元件都完整，狀態 complete_with_caveats）。
- `backnotprop/pstack` 底下官方 skills 目錄有約 60 份，本則沒有整包掃描。

這五個倉庫已見 SEQ 0094（Altair AI 的五 repo 看板）與 SEQ 0058（mattpocock/skills）；grill-me 也在 SEQ 0139 的指令清單裡出現過。本則是 AI郵報的字卡新聞加課程宣傳，不要和 0094、0058 或 0139 合併。可對照同一上傳帳號的 0153、0157，題材不同，也不要合併。

互動重現：[aipost-five-skill-repos](https://wiki.singularityengine.dev/demos/aipost-five-skill-repos/)（查核卡，對照字卡、說明文、倉庫星數與公開課程頁，不會代為報名或留言換連結）。配樂：有旁白與配樂（loudness range 約 2.7 LU，true peak 約 -1.8 dBFS），畫面註記旁白為 AI 生成語音，曲名未標；未另做逐字聽寫。GIF：四張字卡，取自約 5、8、10、14 秒，可見先寫測試、五庫 54 萬星、最大 31 萬星，以及 11/29 整理影片字卡；已略過課程海報與留言換連結卡。

![四張字卡：先寫測試、五庫 54 萬星、最大 31 萬星、11/29 整理影片](../assets/gifs/v107-aipost-five-skill-repos.gif)

### 0165　Pinoyfreecoder：icm-architect 用資料夾結構當 agent 架構（RinDig/icm-architect）

Pinoyfreecoder 的約 41 秒 Reel，畫面是 [RinDig/icm-architect](https://github.com/RinDig/icm-architect) 的 GitHub README 捲動，頂部直接寫出倉庫網址。這是依 ICM（Interpretable Context Methodology）把流程整理成資料夾與 Markdown 的 agent skill，有 Build 與 Restructure 兩個模式。說明文寫六種工作區模式，但 README 與 references/forms.md 列出的是五種 forms。說明文寫 GitHub link is in the comments，畫面上已直接顯示公開網址，不是留言換連結，不標 ⚠️。來源：影片 121。

![RinDig/icm-architect 的 GitHub 預覽](https://opengraph.githubassets.com/1/RinDig/icm-architect)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 畫面講解・可信度中高（公開 GitHub 頁可直接開啟；兩個模式與 MIT 對得上；說明文「六種工作區模式」與 README／SKILL.md 的五種 forms 不符） | 10,854（2026-12-10） | [影片 121](https://www.facebook.com/reel/1155388507376191) |

Pinoyfreecoder 上傳的約 41.2 秒直式 Facebook 影片（1080×1920、30 fps；info.json 的 timestamp 為 1796710501，即 2026-12-08 06:15:01 UTC、2026-12-08 14:15:01 Asia/Taipei；upload_date 欄為 20261208）。Brian 在對話傳來 [分享連結](https://www.facebook.com/share/r/1JkkD6kh9b/)，沒有經 LINE；解析後的影片 id 為 1155388507376191，對應 [這則 Reel](https://www.facebook.com/reel/1155388507376191)。有聲音（積分響度 −14.1 LUFS，LRA 2.0 LU），曲名未標，未另做逐字聽寫。

畫面全程是 GitHub README 捲動。頂部固定字卡寫 https://github.com/RinDig/icm-architect。底部固定 Follow @pinoyfreecoder，屬一般追蹤。

說明文稱 AI agents 不一定需要另一個 framework，有時需要更好的資訊組織方式；介紹開源 agent skill icm-architect，把想法、流程甚至雜亂的既有資料夾整理成 AI agent 能理解與導航的結構化工作區。概念基於 ICM，用資料夾結構、編號步驟與 Markdown 定義工作如何進行。說明文列出 Build mode、Restructure mode、Six workspace patterns（例子包括 pipelines、knowledge libraries、record collections 與 system maps）、各資料夾的職責說明、walk test，以及 Claude Code、Codex、Gemini CLI 等環境。並提醒這是 agent skill，不是獨立 AI 應用。稱 MIT 授權。結尾寫 GitHub link is in the comments。

查證（2026-12-10 台北時間）：

- [RinDig/icm-architect](https://github.com/RinDig/icm-architect)：存在、未封存，MIT，10,854 星、1,038 個 fork。稀疏 checkout 的 HEAD 為 8bc2f56。根目錄有 SKILL.md。
- 兩個模式對得上。README 的 Build 從你描述工作的方式抽出已有結構，選一種 form，搭出最小工作區；Restructure 稽核既有資料夾，把檔案分成 catalog／contract／factory／product／dead，提出遷移對照供核准，再遷移並驗證。
- 模式數量不符。說明文寫 Six workspace patterns。README 寫三種 primitives（sequence、shelf、catalog），其上的 forms 是 Pipeline、Record library、Knowledge bundle、Context map、System map，共五種。SKILL.md 寫 the five forms in depth。[references/forms.md](https://github.com/RinDig/icm-architect/blob/main/references/forms.md) 的五個小節也是這五種。說明文舉的例子對得上其中四種，但「六種」對不上。
- walk test 對得上：沒有記憶的 agent 必須只靠檔案就能定位、行動並回報狀態。
- 相容環境：README 安裝表列出 Codex、Gemini CLI、Hermes Agent、Claude Code、Claude apps，以及 Cursor、GitHub Copilot 與其他 Agent Skills 用戶端。說明文點名的三個方向相符。
- MIT 對得上。
- 「GitHub link is in the comments」是說連結放在留言區，不是要觀眾留言某個關鍵字才私訊連結；影片頂部已直接顯示公開網址，故不標 ⚠️。
- README 連到論文 [Interpretable Context Methodology: Folder Structure as Agent Architecture](https://arxiv.org/abs/2603.16021)（Van Clief & McDermott）。本則沒有另讀論文全文。

SkillSpector 2.12.0 以 `scan --no-llm` 掃這份 skill 倉庫（不含 .git，2026-12-10 台北時間）：risk score 14、severity LOW、recommendation CAUTION；issues 2，皆 MEDIUM。LP3 在 SKILL.md 第 1 行（沒有宣告 permissions）。EA2 在 SKILL.md 第 53 行附近，該處正文是 Build mode 用來從對話抽出工作結構的提問清單。這兩則是規則與模式命中，不是已確認的漏洞或惡意程式證明。覆蓋率 100%（25 個元件都完整，狀態 partial）。

互動重現：[icm-architect-facts](https://wiki.singularityengine.dev/demos/icm-architect-facts/)（查核卡，對照兩個模式、六種模式與五種 forms，以及公開 GitHub 網址；不會代為安裝）。配樂：有聲音，曲名未標。GIF：約 1 秒 README 開頭、約 25 秒 Install 與 forms、約 29 秒 What it does。

![icm-architect 的 GitHub README：開頭、Install 與 What it does](../assets/gifs/v110-icm-architect.gif)

### 0166　⚠️ [Artem Novitckii：七個 Claude 動畫 skill（teardown、anatomy、factory-skill、TinyCharts、SeeCode、anima、machine-skill；⚠️ 留言「ANIMATE」換連結）](https://novitckii.com/resources/claude-3d-animation-skills/) ⚠️

Artem Novitckii 的約 60 秒 Reel，介紹七個把一句話做成互動動畫的 Claude skill。畫面上的倉庫路徑與公開資源頁對得上。說明文與片尾要留言「ANIMATE」才給 7 個 skill 與安裝步驟，屬引流；公開資源頁可直接開啟。來源：影片 122。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・畫面講解・可信度中高（六個 GitHub 倉庫與 TinyCharts 網站都查得到；說明文列 6 個具名 skill 加 1 個 bonus，合計 7） | —（各 repo 見內文） | ⚠️ [影片 122](https://www.facebook.com/reel/3319980734862320) ⚠️ |

Artem Novitckii 上傳的約 59.7 秒直式 Facebook 影片（1080×1920、30 fps；info.json 的 timestamp 為 1796758411，即 2026-12-08 19:33:31 UTC、2026-12-09 03:33:31 Asia/Taipei；upload_date 欄為 20261208）。Brian 在對話傳來 [分享連結](https://www.facebook.com/share/r/14xok69n1k1/)，沒有經 LINE；解析後的影片 id 為 3319980734862320，對應 [這則 Reel](https://www.facebook.com/reel/3319980734862320)。有旁白（積分響度 −14.1 LUFS，LRA 3.1 LU，true peak −0.8 dBFS），曲名未標，未另做逐字聽寫。

說明文開頭：Comment “ANIMATE” and I’ll send you all 7 skills + the install steps for each. 片尾畫面有留言框寫 ANIMATE。這是留言關鍵字換連結，屬引流，故標 ⚠️。公開資源頁可直接開啟：[7 Claude skills for 3D animations](https://novitckii.com/resources/claude-3d-animation-skills/)，頁面寫 From the reel: you commented ANIMATE，並列出 7 個 skill 與安裝步驟。

說明文稱一句話變成互動 3D 動畫，不用 Blender、不用 After Effects，只要在 Claude Code 下一個 prompt。列出 Teardown、Anatomy、Factory Skill、TinyCharts、SeeCode、Anima，以及 Bonus Machine Skill。

查證（2026-12-11 台北時間）：

- [elvarofficial/teardown](https://github.com/elvarofficial/teardown)：4,949 星、726 個 fork，MIT。
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)：31,076 星、2,675 個 fork，MIT。
- [AirsupHQ/factory-skill](https://github.com/AirsupHQ/factory-skill)：217 星、34 個 fork。GitHub 授權欄是 NOASSERTION；LICENSE 正文是 MIT License。
- [TinyCharts](https://april-zhu.com/tinycharts)：網站寫 Free skill，並有 Get Pro · $34.90。資源頁寫 6 個 MIT GitHub 倉庫加 TinyCharts（免費，或 Pro $34.90）。
- [Aryanutkarsh/SeeCode](https://github.com/Aryanutkarsh/SeeCode)：1,143 星、89 個 fork，MIT。
- [Garinmckayl/anima](https://github.com/Garinmckayl/anima)：409 星、40 個 fork，MIT。
- [AirsupHQ/machine-skill](https://github.com/AirsupHQ/machine-skill)：839 星、113 個 fork，MIT。

七個的算法：說明文編號 1 到 6，再加 Bonus，合計 7，與資源頁一致。

SeeCode 匯出 MP4：畫面匯出選單可見 MP4 (video)，資源頁也寫 export to MP4。沒有實際匯出檔案。

Anima「每一點都引用真實研究」：資源頁寫 citation pinned to every number，方向相符。本則沒有逐點核對引用。

不用 Blender、不用 After Effects：說明文描述，本則沒有安裝執行來驗證。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-11 台北時間），掃各 skill 包；SeeCode 只掃 `skills/seecode`；TinyCharts 掃官方 `tinycharts.tar.gz` 解開的 skill 資料夾：

- teardown：score 19、LOW、CAUTION；issues 6，皆 MEDIUM（RP1 5、LP3 1）。覆蓋率 70.0%（7/10，partial）。
- anatomy：score 60、HIGH、DO_NOT_INSTALL；issues 14（HIGH 1 AS1；MEDIUM 13）。覆蓋率 100%（9/9）。
- factory-skill：score 12、LOW、SAFE；issues 6，皆 MEDIUM RP1。覆蓋率 100%（8/8）。
- SeeCode `skills/seecode`：score 10、LOW、CAUTION；issues 2（MEDIUM LP3、LOW EA3）。覆蓋率 83.9%（151/180，partial）。
- anima：score 31、MEDIUM、CAUTION；issues 6，皆 MEDIUM。覆蓋率 100%（11/11）。
- machine-skill：score 16、LOW、SAFE；issues 8（MEDIUM 6、LOW 2）。覆蓋率 100%（9/9）。
- TinyCharts：score 63、HIGH、DO_NOT_INSTALL；issues 9（HIGH 6 AE1，referenced artifact was not completely inspected；MEDIUM LP3、AST4）。覆蓋率 81.6%（31/38，partial）。

以上是規則與模式命中。DO_NOT_INSTALL 不是惡意程式的證明。

互動重現：[seven-claude-animation-skills-facts](https://wiki.singularityengine.dev/demos/seven-claude-animation-skills-facts/)（查核卡；不會代為留言或安裝）。GIF：約 8 秒 teardown、約 16 秒 anatomy、約 28 秒 factory-skill、約 38 秒 TinyCharts；已略過片尾留言 ANIMATE 卡。

![teardown、anatomy、factory-skill 與 TinyCharts 的畫面](../assets/gifs/v111-seven-claude-animation-skills.gif)

### 0173　[Tech by aly：MCP Market 的 Agent Skills 目錄（可逛、可裝、可賣 Claude／Codex 技能的市集）](https://mcpmarket.com/tools/skills)

Tech by aly 的約 15.3 秒螢幕錄影 Reel，介紹網站 MCP Market（mcpmarket.com）的 Agent Skills 目錄：一個給 Claude、Codex、ChatGPT 等 agent 找、裝、賣技能（skill）與 MCP 工具的市集。畫面依序是首頁 Discover The Best Claude Skills、Browse All Agent Skills 的技能卡片牆、搜尋 agent skill，最後點進 Background Coding Agent 的介紹頁，結尾是吉祥物與 FOLLOW FOR MORE 的字卡。說明文只是普通的追蹤呼籲（Follow for more amazing websites），沒有留言換連結，網站連結公開，所以不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 網站導覽・網站與畫面對得上・卡片上的「388k」是被包裝的開源專案的星數，不是技能本身的星數・可信度中高 | 畫面 388k；openclaw/openclaw 現為 396,024（2026-12-12） | [影片 129](https://www.facebook.com/reel/1472989091460832) |

Tech by aly 上傳的約 15.3 秒直式 Facebook 影片（1080×1920、AV1；info.json 的 timestamp 為 1795191653，即 2026-11-20 16:20:53 UTC、2026-11-21 00:20:53 Asia/Taipei；upload_date 欄為 20261120；擷取時顯示約 11,083 次觀看）。Brian 在對話傳來分享連結（https://www.facebook.com/share/r/1KuhPFQmLM/），沒有經 LINE；解析後的影片 id 為 1472989091460832，對應 [這則 Reel](https://www.facebook.com/reel/1472989091460832)。有音訊（積分響度 −14.2 LUFS），沒有字幕，沒有做逐字聽寫（箱子沒有語音辨識工具）。

說明文：Looking for amazing AI tools and agent skills? MCP Market is a marketplace where you can discover skills and tools to enhance your AI agents and explore new possibilities with AI. 網站：mcpmarket.com。Follow for more amazing websites and useful tech tools! 標籤 #MCPMarket #AITools #ArtificialIntelligence #AgentSkills。

畫面：瀏覽器（分頁寫 Agent Skills Directory & Marketplace，網址 mcpmarket.com/tools/skills）。首頁標題 Discover The Best Claude Skills，頂端橫幅 NEW MCP Market Hub — Manage the skills and tools your agents use。接著 mcpmarket.com/tools/skills/all 的 Browse All Agent Skills 卡片牆，捲動並用滑鼠掠過卡片，卡片上有技能名稱、一句描述與 388k 的星形數字；可辨認的卡片有 Background Coding Agent、Agent Skill Creator、Sherpa ONNX Local Text-to-Speech、OpenClaw Channel Configurator、Shipguard Pro（標 PREMIUM，價格 $10.99）等。再來是搜尋框輸入 agent skill 的結果、分類按鈕（Developer Tools、Data Science & ML、AI Development、Productivity & Workflow），最後點進 Background Coding Agent（by openclaw）頁面，看 About、Key Features（含 387,936 GitHub stars）。

查證（2026-12-12 台北時間；mcpmarket.com 的公開頁面、GitHub API、搜尋結果；直接用 curl 抓網站會被擋，改用網頁讀取）：

- [MCP Market 的 Agent Skills 目錄](https://mcpmarket.com/tools/skills) 存在，標題與副標與影片相符：給 Claude.ai、Claude Code、Codex 與 ChatGPT 找、裝、賣技能，並有 Official Skills 區（Firecrawl、Shopify、Figma、Supabase、Stripe 等）。屬實。
- 說明文「找 skills 與 tools 強化 agent」：屬實，網站同時有 MCP Servers 與 Agent Skills 兩個入口。
- 卡片上的 388k：不是各技能自己的星數。[Background Coding Agent 頁面](https://mcpmarket.com/tools/skills/background-coding-agent) 寫 387,936 GitHub stars，作者是 openclaw；對應的來源是 [openclaw/openclaw](https://github.com/openclaw/openclaw)（MIT，未封存，今天 396,024 星），技能放在該倉庫的 skills/ 底下。所以同一個倉庫的多個技能卡都顯示同一個約 388k 的數字，容易讓人以為每個技能都有 38 萬顆星。
- 影片「Background Coding Agent」的描述：頁面寫它在隔離的背景工作階段裡啟動並監督 Claude Code、Codex、OpenCode 做長時間編碼，使用隔離的 Git worktree 與通知。倉庫裡對應的技能是 skills/coding-agent，SKILL.md 描述為把編碼工作交給 Codex、Claude Code 或 OpenCode 當背景 worker，與頁面相符。
- Shipguard Pro 標 PREMIUM、價格 $10.99：部分。畫面價格取自 2026-11-20 前後；賣家頁（搜尋結果摘錄）現在列 $19.99，第三方市集列 $9.99。價格會變動，本則沒有登入或購買，也沒有檢查技能內容。
- 網站「軟體多、技能數十萬」之類的規模：畫面有技能總數的小字，字太小讀不準，不採用。
- 技能是否安全或好用：影片沒有評估。這是市集，任何人都能上架（頁面有 Sell Skills），上架技能沒有統一審查資訊。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-12 台北時間；openclaw/openclaw commit 994f0d3；只是規則與模式掃描，不是安全保證）。只掃了影片裡出現且在該倉庫有原始檔的三個技能資料夾，不是整個倉庫也不是整個市集：

- skills/coding-agent（Background Coding Agent）：score 0、LOW、SAFE；issues 0；覆蓋率 100%（1 個檔）。
- skills/sherpa-onnx-tts（Sherpa ONNX Local Text-to-Speech）：score 13、LOW、CAUTION；2 個 MEDIUM（MCP Least Privilege、Rogue Agent 模式）；覆蓋率 50%（2 個檔中 1 個）。
- skills/skill-creator（Agent Skill Creator）：score 41、MEDIUM、CAUTION；3 個命中（HIGH 2、MEDIUM 1，Privilege Escalation 與 MCP Least Privilege 模式）；覆蓋率 100%。
- 市集上其他幾十萬個技能沒有掃描。命中只是樣式，不代表有惡意。

相近條目：SEQ 0158（九個官方 skill 倉庫的概念動畫）與 SEQ 0136（labring/sealos-skills）也談 agent skill，但這則介紹的是 MCP Market 這個市集網站本身，來源與內容不同，不合併。

互動重現：[mcpmarket-skills-claims-check](https://wiki.singularityengine.dev/demos/mcpmarket-skills-claims-check/)（查核卡，列出影片的說法與查證狀態；不會連到市集，也不會安裝任何技能）。GIF：約 1 秒首頁 Discover The Best Claude Skills、約 4 秒 Browse All Agent Skills 卡片牆、約 8 秒搜尋 agent skill、約 12.5 秒 Background Coding Agent 介紹頁；已略過片尾吉祥物 FOLLOW FOR MORE 字卡。token 用量未提供。

![MCP Market 首頁、技能卡片牆、搜尋結果與 Background Coding Agent 頁面](../assets/gifs/v118-mcpmarket-agent-skills.gif)

### 0174　⚠️ [UTech：AITMPL（Claude Code Templates）一千多個可直接裝的 skills、agents、hooks、MCP 元件（⚠️ 留言「temp」換連結）](https://www.aitmpl.com) ⚠️

UTech 的約 26 秒螢幕錄影 Reel，介紹網站 AITMPL（aitmpl.com，開源專案 davila7/claude-code-templates）：一個給 Claude Code 用的元件目錄，有 skills、agents、commands、settings、hooks、MCPs、plugins 等，每個元件都能複製 CLI 指令，或複製整段提示給 AI 編碼 agent 用。畫面是瀏覽器逛 aitmpl.com：首頁數字、搜尋 frontend、點進 Frontend Design 技能（安裝指令與終端機示範）、再看 Mods 頁。說明文最後要留言「temp」才私訊連結，屬引流，故標 ⚠️；網站與 GitHub 倉庫都是公開的，條目直接連到 aitmpl.com 與 GitHub，不需留言。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・網站導覽・可信度高（網站、MIT 倉庫、安裝指令與數字都對得上，說明文的「1,000+」是低估；畫面計數已過時） | 34,964（2026-12-12） | ⚠️ [影片 130](https://www.facebook.com/reel/2443501919517274) ⚠️ |

UTech 上傳的約 26.2 秒直式 Facebook 影片（1080×1920、AV1；info.json 的 timestamp 為 1797005729，即 2026-12-11 16:15:29 UTC、2026-12-12 00:15:29 Asia/Taipei；upload_date 欄為 20261211；擷取時顯示約 2,764 次觀看）。Brian 在對話傳來分享連結（https://www.facebook.com/share/r/1Jc9RQPviY/），沒有經 LINE；解析後的影片 id 為 2443501919517274，對應 [這則 Reel](https://www.facebook.com/reel/2443501919517274)。有音訊（積分響度 −14.3 LUFS），沒有字幕，沒有做逐字聽寫（箱子沒有語音辨識工具）。

說明文：AITMPL has 1,000+ ready-to-use components designed to extend and customize your AI coding workflow. 列出 Skills、Agents、Commands、Settings、Hooks、MCPs、Plugins，and a lot more。You can copy the CLI command or the entire prompt and use it with your AI coding agent. 結尾 Comment “temp” and I’ll DM you the link.（留言「temp」換連結）。標籤 #ClaudeCode #AICoding #AITools 等。

畫面：Chrome 開 aitmpl.com，首頁 AI Templates，統計 1,592,426 Downloads、272 Component PRs、239,968 npm Installs；側欄分類與數量：Skills 886、Agents 422、Commands 288、Settings 72、Hooks 62、MCPs 184、Mods 27、Plugins 34。搜尋 frontend 得到 13 個元件（Frontend Design、Artifacts Builder、Cc Skill Frontend Patterns、Frontend Dev Guidelines 等）。點進 aitmpl.com/component/skill/creative-design/frontend-design：安裝指令 npx claude-code-templates@latest --skill creative-design/frontend-design，下方終端機示範裝好後在 Claude Code 說 Use the frontend-design skill on this project，顯示 Installed to: .claude/skills/frontend-design/SKILL.md、Total files downloaded: 2。最後是 aitmpl.com/mods/：Mods（BETA），function-hooks 外掛，說明要 CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1。片尾字卡 Follow For More。

查證（2026-12-12 台北時間；[aitmpl.com](https://www.aitmpl.com)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) 的 GitHub API 與 README、npm 公開資料）：

- 網站與開源專案：aitmpl.com 存在；GitHub 倉庫 davila7/claude-code-templates 未封存、MIT，34,964 星、4,364 個 fork，最近推送 2026-12-12 03:11 UTC（2026-12-12 11:11 Asia/Taipei），描述為 Open-source registry and CLI for Claude Code components。免費、開源：對得上。
- 「1,000+ 現成元件」：屬實但低估。畫面側欄各分類相加約 1,975 個（886＋422＋288＋72＋62＋184＋27＋34）；網站今天標題寫 2,130+，頁內寫 2,135+ 個元件，README 寫超過 1,980 個。
- 元件種類（Skills、Agents、Commands、Settings、Hooks、MCPs、Plugins）：對得上網站分類，另有 Mods（影片後段展示）與 loops。
- 「複製 CLI 指令或整段提示」：網站每個元件頁都寫出安裝指令；README 的範例為 npx claude-code-templates@latest --skill creative-design/frontend-design，與畫面完全相同。npm 套件 claude-code-templates 最新版 1.33.1，MIT。對得上。
- 畫面計數已過時：影片的 1,592,426 Downloads、239,968 npm Installs，今天網站是 1,798,813 與 306,467（npm 公開下載統計加總也是 306,467）；Component PRs 272 現為 858 Merged PRs。影片當時的數字，不代表現況。
- Mods 為 BETA：頁面寫是 Claude Code 2.1.259+ 搭配 CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 的早期功能；本則沒有實測。
- 元件品質與安全：影片沒有評估。網站寫每個元件都是可先讀的純文字檔，但目錄由社群貢獻，本則不保證每個元件安全。
- 留言「temp」換的連結：沒有留言，也沒有取得內容；公開來源已可直接開啟，不需要留言。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-12 台北時間；倉庫 commit 358f57a；只是規則與模式掃描，不是安全保證）。倉庫有約 7,400 個元件檔，不是單一 skill 包，沒有整庫掃描；只掃了影片裡裝的那一個技能與網站同一組合的另一個技能：

- cli-tool/components/skills/creative-design/frontend-design（影片展示的技能）：score 13、LOW、SAFE；1 個 HIGH 命中（Anti-Refusal 模式，SKILL.md 第 69 行，從內容看是介面文案裡「錯誤訊息不要道歉」這類句子，疑似誤判）；覆蓋率 100%（2 個檔）。
- cli-tool/components/skills/development/senior-frontend（網站同一組合的 senior-frontend，影片沒有展示）：score 0、LOW、SAFE；0 個問題；覆蓋率 100%（6 個檔）。
- 其他數千個元件沒有掃描。命中只是樣式，不代表有惡意。

相近條目：SEQ 0154（Anthropic 官方學習路徑）、SEQ 0173（MCP Market 技能市集）與 SEQ 0158（九個官方 skill 倉庫）也談 agent skill 的找法與來源；這則介紹的是 AITMPL／Claude Code Templates 這個目錄與 CLI，來源與內容不同，不合併。

互動重現：[aitmpl-claude-code-templates-facts](https://wiki.singularityengine.dev/demos/aitmpl-claude-code-templates-facts/)（查核卡，列出影片的說法與查證狀態；不會安裝任何元件，也不會代為留言）。GIF：約 2 秒首頁與統計、約 6 秒搜尋 frontend 的結果、約 16 秒 Frontend Design 頁、約 22 秒 Mods 頁；已略過片尾 Follow For More 字卡。token 用量未提供。

![AITMPL 首頁、搜尋 frontend、Frontend Design 技能頁與 Mods 頁](../assets/gifs/v119-aitmpl-claude-code-templates.gif)

### 0187　[Jonny（@Jonnyhlkw）：Grok University，learn.grok.com 上 SpaceXSI 的免費課程、文章與錄播會目錄（22 項）](https://learn.grok.com/)

Jonny（X最真诚的人，@Jonnyhlkw）在 X 上的長文貼文，附 4 張截圖。貼文說馬斯克團隊開了一所免費 AI 大學，叫 Grok University，由 SpaceXSI 團隊在 12 月悄悄上線，共有 22 份官方 AI 智能體內容，不要學費、不要學生證，點開就能學，並分成 3 條路徑：AI Fluency 3 項、Grok Bot 12 項、Grok Build 7 項。貼文列出其中 9 項的名稱、簡介與連結，其餘指向總目錄 learn.grok.com。貼文直接附上公開連結，沒有留言換連結，不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 課程目錄整理・可信度高（站名、SpaceXSI、免費說明、22 項與 3／12／7 的分法、列出的課程名稱與徽章都對得上 learn.grok.com；「12 月悄悄上線」對得上第三方整理的 12 月 7 日 beta 上線；「點開就能學」大致成立，但課程頁寫要登入才能保存進度，第三方報導說部分錄播會需要註冊） | 不適用（沒有連結倉庫） | [X 貼文](https://x.com/Jonnyhlkw/status/2137556680930201984) |

Jonny（@Jonnyhlkw）發布的 X 貼文，時間為 2026-12-28 14:30 UTC，即 2026-12-28 22:30（台北時間）；擷取時約 75,382 次觀看、1,574 個讚、1,928 個收藏。Brian 在 2026-12-29 08:15（台北時間）直接在對話貼上這段文字，沒有附連結，也沒有經 LINE；用 X 搜尋找到原文，文字與 Brian 貼上的內容一致，原文附的連結是完整網址。貼文附 4 張截圖，沒有影片，所以沒有做 GIF。這不是演講。

貼文列出的項目與解析後的連結：

- AI Fluency：[AI Foundations](https://learn.grok.com/courses/ai-foundations)（eLearning）、[AI Adoption Maturity Model](https://learn.grok.com/courses/ai-adoption-maturity-model)（Article）、[AI Durable Skills Framework](https://learn.grok.com/courses/ai-durable-skills-framework)（Article）。
- Grok Bot：[Introduction to Grok Bot](https://learn.grok.com/courses/introduction-to-grok-bot)（eLearning，有徽章）、[Grok Bot for Marketing](https://learn.grok.com/courses/grok-bot-for-marketing)（eLearning，有徽章）、[Grok Bot Best Practices](https://learn.grok.com/learn/article/grok-bot-best-practices)（Article）、[Getting Started With Grok Bot in 5 Steps](https://learn.grok.com/learn/article/getting-started-with-grok-bot-in-5-steps)（Article）、[Meet Grok Bot: Your Team of AI Agents](https://learn.grok.com/courses/meet-grok-bot-your-team-of-ai-agents)（Recorded webinar）。
- Grok Build：[Getting Started With Grok Build](https://learn.grok.com/courses/getting-started-with-grok-build)（eLearning，有徽章）、[Coding Agents](https://learn.grok.com/courses/coding-agents)（eLearning）、[Directing Agents](https://learn.grok.com/courses/directing-agents)（eLearning，有徽章）、[Rules, Skills, and MCPs](https://learn.grok.com/courses/rules-skills-and-mcps)（Recorded webinar）、[Model Selection and Token Efficiency](https://learn.grok.com/courses/model-selection-token-efficiency)（Recorded webinar）。

總目錄 [learn.grok.com/catalog](https://learn.grok.com/catalog) 的 22 項（2026-12-29 台北時間）：

| 路徑 | 項目數 | 項目 |
| --- | --- | --- |
| AI Fluency | 3 | AI Foundations、AI Adoption Maturity Model、AI Durable Skills Framework |
| Grok Bot | 12 | Introduction to Grok Bot、Grok Bot for Marketing、Grok Bot Best Practices、Getting Started With Grok Bot in 5 Steps、Meet Grok Bot: Your Team of AI Agents、Grok Bot for Admins、Grok Bot for Customer Support、Grok Bot for Enterprise Teams、Grok Bot for Financial Services、Grok Bot for GTM、Ship Code at Scale with Grok Bot and Cursor、SpaceXSI for Higher Education |
| Grok Build | 7 | Getting Started With Grok Build、Coding Agents、Directing Agents、Rules, Skills, and MCPs、Model Selection and Token Efficiency、Cloud Agents and Automations、Grok Build for Admins |

查證（2026-12-29 台北時間，learn.grok.com 首頁、總目錄與各項目頁）：

- 「叫 Grok University」：已查證。首頁標題區寫「Welcome to Grok University」，導覽列也寫 Grok University。

- 「由 SpaceXSI 團隊上線」：已查證。首頁寫「Free courses, articles, and webinars on Grok Bot and Grok Build, from the SpaceXSI team.」，頁尾寫 © 2026 SpaceX Super Intelligence LLC。

- 「馬斯克團隊」：部分可查證。網站屬於 Grok 品牌，但頁面上的營運者名稱是 SpaceXSI，貼文沒有提供其他依據。

- 「12 月悄悄上線」：已查證（第三方）。第三方整理指出 @agrimsingh 在 2026-12-07 發文說「we quietly launched Grok University in beta」，連結指向 learn.grok.com；另一篇報導說 12 月 7 日目錄有 21 項，12 月 28 日更新為 22 項。

- 「22 份」與 3 條路徑 3／12／7：已查證。總目錄顯示 22 Items，篩選欄寫 AI Fluency (3)、Grok Bot (12)、Grok Build (7)。

- 「不要學費」：已查證。首頁寫 Free courses, articles, and webinars；查看的項目頁沒有顯示價格。

- 「不要學生證，點開就能學」：部分可查證。未登入就能打開首頁、總目錄與項目頁，文章頁可直接閱讀；但課程頁寫「Sign in to save your progress」，第三方報導也說部分錄播會需要註冊。網站沒有提到學生證。

- 「交互課帶官方徽章」：已查證。Introduction to Grok Bot、Grok Bot for Marketing、Getting Started With Grok Build、Directing Agents 四門課的頁面寫「Earns the course badge … Pass the quiz to earn it.」；AI Foundations 與 Coding Agents 沒有這行。

- 各項簡介：已查證。AI Foundations 講模型怎麼產生回答、幻覺、token 成本與上下文；AI Adoption Maturity Model 寫「5 levels of working with AI」；Grok Bot Best Practices 寫「20 practical tips」；Getting Started With Grok Bot in 5 Steps 列出 5 個步驟。都與貼文描述相符。

- 貼文中的文章連結用 /learn/article/ 路徑，總目錄用 /courses/ 路徑；兩個路徑都能開啟。

SkillSpector：沒有執行。沒有連結的倉庫或 skill 包。

相近條目：SEQ 0154「Altair AI：Anthropic Academy 七堂免費課學習路徑」同屬免費課程整理，但平台與內容不同，不合併。站內沒有其他 learn.grok.com 或 Grok University 條目。

互動重現：[grok-university-catalog-facts](https://wiki.singularityengine.dev/demos/grok-university-catalog-facts/)（查核卡，可依路徑瀏覽 22 項目錄，並列出貼文各項主張與查證結果；不會連到外部服務）。GIF：沒有做，貼文只有文字與截圖，沒有影片。token 用量未提供。

### 0196　⚠️ [Techinsixty：0toAI，把 273 份官方免費資源整理成十個階段的互動 AI 工程學習地圖（⚠️ 留言「Ai」換連結）](https://0toai.app/) ⚠️

Techinsixty 的約 15.7 秒直式 Facebook Reel，介紹免費網站 0toAI：以 3D 書架、十個學習階段、系統組裝畫面與關聯圖整理 273 份 AI 工程學習資源。網站可直接從 https://0toai.app/ 開啟，但這支 Reel 的說明文要求留言「Ai」才提供連結，所以標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・工具展示・可信度高（官網列出 273 份資源與十個階段，免費、免帳號；可讓使用者建成可上線系統的說法是宣傳描述） | 不適用（沒有連結網站本身的倉庫） | [影片 152](https://www.facebook.com/reel/1125138360583989)・[0toAI 官網](https://0toai.app/) |

Techinsixty 上傳的約 15.7 秒直式 Facebook [影片 152](https://www.facebook.com/reel/1125138360583989)（1080×1920、30 fps、AV1），發布時間 2026-12-30 23:11（台北時間）；下載時記錄 20,592 次觀看，標題欄寫 3.7K views · 447 reactions。Brian 在 2027-01-01 直接在對話傳來分享連結 https://www.facebook.com/share/r/1FW3Vm4b31/。這是第三方帳號轉述的影片；[0toAI 作者 NO1ennn（@N01ennn）的 X 貼文](https://x.com/N01ennn/status/2137742272170959164) 發布於 2026-12-29 10:47（台北時間），早於這支 Reel，官網跳出的提示也指向這個 X 帳號。音訊：faster-whisper 開啟語音偵測時沒有辨識出語音，本則以說明文與畫面為準。

說明文第一行：Comment " Ai " for link。接著列出十個學習階段、LLM、提示工程、RAG、MCP、AI agent 與微調、互動知識圖譜、各家公司的資源、24 個開放專案與 AI 系統藍圖、依主題公司與階段搜尋，以及完全免費、不需付費訂閱。

畫面：

- 整支影片是直式畫面，中段放橫向的網站錄影，上方固定字幕寫「Someone has organized 273 AI learning resources into one free platform.」。
- 約 0–3 秒：首頁掛著九家 AI 公司的名牌，接著進入 Anthropic 的課程清單。
- 約 3–6 秒：十個步驟的學習清單與 3D 平台，畫面上有進度與勾選紀錄。
- 約 6–8 秒：「The shelf」依公司排列資源，下方是一排書本。
- 約 8–11 秒：Builders 頁列出開發者，接著是 Build a system，用元件組裝研究助理等 AI 系統。
- 約 11–15 秒：「Everything, connected」關聯圖，可依公司與主題篩選，並顯示學習路徑。
- 約 15–15.7 秒：回到首頁；沒有片尾字卡。

查證（2027-01-01 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 273 份資源、十個學習階段 | 已查證 | [0toAI 官網](https://0toai.app/) 的靜態清單共有 273 項，分成 Models、Prompting & Context、RAG & Memory、Tools & MCP、Agents、Coding Agents、Evals、Fine-Tuning & Training、Inference & Production、Safety 十個階段。 |
| 資源來自 OpenAI、Anthropic、Google、NVIDIA、Microsoft、Hugging Face | 已查證 | 官網清單包含這幾家公司（Google 標為 Google DeepMind），另有 Meta、DeepSeek 與 Mistral AI，共九家。官網也註明與這些公司沒有隸屬或背書關係；沒有逐一開啟全部 273 個外部連結。 |
| 可依主題、公司與學習階段搜尋 | 已查證 | 官網的搜尋區寫明可搜尋標題、描述、公司、主題、類型與步驟名稱。 |
| 有互動知識圖譜，以及 24 個開放專案與系統藍圖 | 已查證 | 官網與 Reel 都有「Everything, connected」關聯圖。官網寫明可使用現成藍圖，或從 24 個開放專案自行組合；網站程式中也有供組裝系統的開源專案清單。 |
| 完全免費，不需付費訂閱 | 已查證 | 官網公開載入的內容寫著 273 份資源全部免費，網站程式中的提示寫明免費且不需帳號，並有可略過的追蹤提示。[作者貼文](https://x.com/N01ennn/status/2137742272170959164) 也說不需帳號、不收集電子郵件，進度存在使用者自己的裝置上；這些細節是作者自述。 |
| 能幫助使用者從初學到建立可上線的 AI 系統 | 作者自述 | 這是 Reel 對學習效果的描述，沒有實際測試學習成果。 |

⚠️ 引流：說明文第一行是 Comment 「Ai」 for link，要求留言關鍵字才提供連結。公開官網是 [0toAI](https://0toai.app/)，不需留言即可開啟。

SkillSpector：沒有執行。0toAI 是網站，這支 Reel 沒有提供 0toAI 本身的 GitHub 倉庫。

相近條目：SEQ 0154「Altair AI：Anthropic Academy 七堂免費課學習路徑」與 SEQ 0187「Grok University」也是免費 AI 學習資源的整理，但來源與收錄範圍不同。站內原先沒有 0toAI 的條目，另立本則。

互動重現：[zero-to-ai-roadmap-facts](https://wiki.singularityengine.dev/demos/zero-to-ai-roadmap-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：裁切到網站畫面，約 0.5、2.5、3.5、5.5、6.5、9.5、11.5、12.5 秒，共 8 格；略過 Builders 頁。token 用量未提供。

![⚠️ Techinsixty：0toAI，把 273 份官方免費資源整理成十個階段的互動 AI 工程學習地圖（⚠️ 留言「Ai」換連結）](../assets/gifs/v141-0toai-interactive-roadmap.gif)
