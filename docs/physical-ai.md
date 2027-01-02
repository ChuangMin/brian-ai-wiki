# 實體 AI 與硬體

中文 | [English](../en/docs/physical-ai.md)

[回首頁](../README.md)

ESP32、機器人等實體裝置

### [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)

用 7 美元的 ESP32 讓 AI 操作實體 iPhone

![esp32-iphone-agent 的 GitHub 預覽](https://opengraph.githubassets.com/1/onehumanbeing/esp32-iphone-agent)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 4,120 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

用約 7 美元的 ESP32 讓 AI 操作實體 iPhone

### [Microduck：4 隻小雙足機器人聊天（Grok 儀表板）](https://github.com/pollen-robotics/microduck)

開源小型雙足機器人，影片儀表板是後製

![Microduck：4 隻小雙足機器人聊天（Grok 儀表板） 的 GitHub 預覽](https://opengraph.githubassets.com/1/pollen-robotics/microduck)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 後製包裝 | 13.2k | 截圖（DeepRepo.ai） |

機器人是真的：Pollen Robotics × Hugging Face 的 Microduck，25 cm／800 g、15 顆馬達，MuJoCo＋PPO 訓練的 RL 策略匯出 ONNX 上機，預購 $399；軟體 Apache-2.0（microduck_rl 的 3D 模型為 CC BY-NC-SA 4.0）。官方能力是走路、滑輪、撿東西、跌倒爬起，四種聲紋對話和「Grok Robot Brain Engine」數位分身儀表板查無出處，應是後製的視覺包裝。另有 apirrone 的 Open Duck Mini（4,605 星、Apache-2.0）外型相近，兩者關係待確認

### [Edge0：手機／筆電跑 35B MoE 模型（SSD 串流專家權重）](https://github.com/Edge0-AI/Edge0) ⚠️

不把整個模型載入記憶體，而是用到哪些專家權重才從 SSD 讀，讓 35B MoE 模型在約 3 GB 記憶體裡跑

![Edge0-AI/Edge0 的 GitHub 預覽](https://opengraph.githubassets.com/1/Edge0-AI/Edge0)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・可信度中高 | 8.8k | [影片 38](https://www.facebook.com/share/r/1CcD2Vgk2Y/) ⚠️ |

GitHunt 上傳的 38 秒影片，內容是捲動 README 加 AI 語音旁白，沒有實機示範；片尾說「Comment EDGE and I'll send you the repo link」導流。機制：SSD 專家卸載（記憶體峰值取決於當下啟用的專家，不是總參數量）；Prerouter（訓練過的預測頭先猜下一步路由，讓讀取和運算重疊，解碼速度最多 +59%）；Recover-LoRA（int4 基底加蒸餾 LoRA 轉接器，補回量化損失）。模型：Edge0-35B-A3B-preview（基於 Qwen3.6-35B-A3B）、Edge0-8B-A1B-preview。平台：Python／MLX、macOS、iOS、Android、Windows（Vulkan）。有 arXiv 論文 2609.18063。README 基準：35B 記憶體峰值約 2.9 GB，Mac mini M4 Pro 24 GB 上約 15–18 tok/s。Apache-2.0，2026-09-08 建立。可信度：中高，repo、論文與模型都是真的；但文案說 2.5 GB，和 README 基準的 2.9 GB 不一致，速度也取決於 SSD 讀取速度，旁白說「人形機器人公司在用」查無佐證。配樂：低音量的電子／ambient synth。無 GIF 片段（只是捲動 README）。

### 0159　Fatih Makes：用手勢把模型送到 3D 列印機（Jarvis／Holo Desk 示範；Mark 59 在付費 Academy）

實機示範：拍掌喚醒 Jarvis 後，用手勢在 Holo Desk 介面上選模型並送到桌上的封閉式 3D 列印機；畫面字幕預估約 4 小時 20 分鐘。作者說這還是示範。公開程式是 Mark 57（FatihMakes/Mark-LVII），Mark 59 只在付費 Academy 早鳥；到 2026-12-02 尚未找到已公開的 Mark 58 發行。來源：影片 115。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 實機示範・可信度中 | 2,421 | [影片 115](https://www.instagram.com/reel/DgDDsvoi_Rf/) |

Fatih Makes（Instagram 帳號 fatihmakes）上傳的約 25.8 秒直式 Instagram Reel（1080×1920、30 fps；info.json 的 timestamp 為 1795359070，即 2026-11-22 14:51:10 UTC、2026-11-22 22:51:10 Asia/Taipei；upload_date 欄為 20261122）。Brian 於 2026-12-02 01:48 Asia/Taipei 經 LINE 傳來 https://www.instagram.com/reel/DgDDsvoi_Rf/ ，沒有備註。這是實機操作錄影，不是概念動畫：作者坐在桌前，用雙手手勢操作螢幕上的 Holo Desk 式介面（網路攝影機自拍、列印機鏡頭、檔案列與橘色模型預覽），旁邊是一台封閉式 3D 列印機（外觀接近 Bambu Lab 機種，正面有類似標誌與上方小螢幕；本則不指定確切型號）。房間裡還有一頂鋼鐵人頭盔。沒有要留言關鍵字換檔；說明文寫 Everything you need is in the bio，以及已在 Academy 推出 Mark 59、會儘快把 Mark 58 放到 YouTube，屬普通置頂／付費課程呼籲，故不標引流。說明文與畫面主題相符，並寫這只是示範，還有要改進的地方。

畫面字幕不是一次出齊，依序可見 home（開機畫面寫 J.A.R.V.I.S，語意應接在 Welcome 之後）、Activate、Let's go、you are ready、Alright、I got that、Understood sir、I'll leave、in your、capable hands、to complete it、Expected、in about、4 hours、20 minutes。合起來大致是拍掌喚醒後助手歡迎回家並啟動，接手後把工作交到 capable hands，並預估約 4 小時 20 分鐘（應指列印時間，本則未計時重測）。Academy 在 2026-11-14 的貼文也寫 Clap to start. Two claps and Jarvis is up, welcoming you home，與開場相符；這是對方行銷文案，不是本則獨立重測。

查證（2026-12-02 凌晨 Asia/Taipei，GitHub API、原始檔與公開頁）：

公開程式為 [FatihMakes/Mark-LVII](https://github.com/FatihMakes/Mark-LVII)。當日 2,421 星、979 個 fork、109 個 watch；倉庫建立於 2026-03-02，最近推送 2026-11-11 16:25:15 UTC（2026-11-12 00:25:15 Asia/Taipei），HEAD 為 752ff618。這是公開的 Mark 57 快照星數，不是未公開 Mark 59 的星數。API 授權欄為 Other／NOASSERTION；倉庫裡的 LICENSE 檔標題是 MARK 56 — JARVIS，Copyright (c) 2026 FatihMakes，採 CC BY-NC 4.0（不許商業使用）。說明檔是 readme.md（小寫）；標題寫 MARK LVII (57)，內容是給 Windows／macOS／Linux 用的 Gemini Live API 語音助手。README 的目錄說明列出 `plugins/printer_control.py`，註解為 3D printers, over MQTT；但 HEAD 樹（121 個檔）的 `plugins/` 實際只有 `__init__.py` 與 `_template.py`，沒有 `printer_control.py` 或其他已列名的外掛檔。因此本則不把公開倉庫當成影片裡正在跑的那份程式。README 路線圖的 LVIII+ 列的是未來項目，不是已發行的 Mark 58。

到 2026-12-02，GitHub 上找不到名為 Mark-LVIII、Mark-58、Mark58、jarvis 或 Torvis 的公開倉庫（皆為 404）。YouTube 頻道 [@FatihMakes](https://www.youtube.com/@FatihMakes) 在同一天稍早（2026-11-22 14:49:47 UTC，比 Instagram 上傳約早 83 秒）放了約 26 秒 Short「[Printing models with holo desk](https://www.youtube.com/shorts/fNsCvpZM-gA)」，片長與主題相同，幾乎可確定是同一段。另有 2026-11-24 的 Short「[Creating models with hand gesture and sending them to print with Jarvis](https://www.youtube.com/watch?v=RkKb_sSb3wc)」，是另一支，只交叉、不合併。頻道有「Jarvis Mark 57 -- Installation and Torvis」（2026-11-11），沒有找到名為 Mark 58 Installation 的公開安裝影片；2026-10-14 的 Short「It's raining heavy fr -- Torvis MK58」是較早、標題不同的短片，不當成 Mark 58 的公開發行。作者宣稱會把 Mark 58 放到 GitHub 與 YouTube，截至查證日尚未找到。

付費頁 [joinfatihmakes.com](https://joinfatihmakes.com/)（當日 HTTP 200）標題為 FatihMakes Academy | Build Your Own AI Voice Assistant (Jarvis)，是從每月 14.99 美元起的付費會員（經 Whop）。頁面自稱 13,188 名會員，並把 3D 列印機外掛列在 Torvis 外掛中，標 Updated November 20, 2026。2026-11-14 的 Academy 貼文寫 Mark 59 已在 Academy 以 early access 推出，以及 Mark 58 is coming to GitHub and YouTube very soon。2026-10-28 的貼文稱 Torvis 0.6.0 加入 Gesture Control 與 Holo Desk 外掛（Academy 產品）。這些是對方行銷頁與貼文，本則未加入 Academy，也未重跑手勢或列印流程。

SkillSpector 靜態掃描（2026-12-02 台北時間，skillspector 2.12.0，`scan --no-llm --recursive`，commit 752ff618）：倉庫沒有被識別成多個 skill，掃描器把整份桌面助手當單一 skill 掃。issues 368（HIGH 16、MEDIUM 315、LOW 37）；risk score 100、severity CRITICAL、recommendation DO_NOT_INSTALL、max_issue_severity HIGH；覆蓋率 95.4%（108 個元件中 103 個完整、5 個部分，狀態 partial）。這是 pattern 命中，DO_NOT_INSTALL 不是惡意軟體證明；把整份應用當 skill 掃也會把正常的系統控制程式當成命中而把分數抬高。抽查若干 HIGH：`core/cloud.py` 被標成 `rm -rf ~` 的實際內容是遠端安裝指令裡的 `rm -rf ~/jarvis-src`（只刪該資料夾）；`actions/open_app.py` 與 `core/outcome.py` 的 `shell=True` 出現在說明先前錯誤、現已改掉的註解，不是現行啟動列；`core/hotkey.py` 的 `GetAsyncKeyState` 是文件寫明的 Windows 按住說話熱鍵輪詢，不是本則認定的鍵盤側錄。本倉庫不是給 Claude 安裝的 skill 包。

可對照 SEQ 0041（Apex 的 JARVIS 風概念介面，題材相近但不是同一專案，不要合併）。互動重現：[fatihmakes-gesture-print](https://wiki.singularityengine.dev/demos/fatihmakes-gesture-print/)（查核卡，對照影片畫面、公開 Mark 57 與付費 Academy，不會代為安裝或連到列印機）。配樂：有語音對白與配樂（loudness range 約 10.1 LU），曲名未標。GIF：八張關鍵畫面，取自約 1.8、3.5、14.5、17.2、19.2、22.2、24.4、25.0 秒，依序為 J.A.R.V.I.S 開機與 home、Activate、手勢操作 Holo Desk、I got that 與模型卡、Understood sir、capable hands、以及片尾 4 hours／20 minutes 字卡；已裁掉上方層架，不特寫架上紙物（[v104-fatihmakes-gesture-print.gif](https://wiki.singularityengine.dev/assets/gifs/v104-fatihmakes-gesture-print.gif)）。

![拍掌喚醒後用手勢把模型送到 3D 列印機，片尾字幕預估約 4 小時 20 分鐘](../assets/gifs/v104-fatihmakes-gesture-print.gif)

### 0167　⚠️ [Nick Saraev：Magnitude 在一般電腦跑大型 AI 模型（開源推論引擎；⚠️ 留言「LOCAL」換連結）](https://github.com/magnitudedev/magnitude) ⚠️

Nick Saraev 的約 41 秒 Reel，介紹開源推論引擎 Magnitude：把模型拆到顯示卡、RAM 與 SSD 三層，只在需要時載入用到的專家（expert），讓大型 MoE 模型在一般電腦上跑，並可一鍵接到 Claude Code、Codex、Cline 等 coding agent。說明文開頭要留言「LOCAL」才給這個免費工具，屬引流；GitHub 倉庫與官網可直接開啟。機制與 SEQ 0085 Edge0（SSD 串流專家權重）相近，但不是同一專案，不合併。來源：影片 123。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・畫面講解・可信度中（倉庫、Apache-2.0、約 5% 專家與一鍵接 agent 對得上官網／README；「16 GB RAM 跑 35B」與不卡頓未實測） | 16,374（2026-12-11；畫面 10,455） | ⚠️ [影片 123](https://www.facebook.com/reel/1166808946278895) ⚠️ |

Nick Saraev 上傳的約 41.3 秒直式 Facebook 影片（1080×1920、30 fps、AV1；info.json 的 timestamp 為 1796918580，即 2026-12-10 16:03:00 UTC、2026-12-11 00:03:00 Asia/Taipei；upload_date 欄為 20261210）。Brian 在對話傳來 [分享連結](https://www.facebook.com/share/r/1JmW8FDcZM/)，沒有經 LINE；解析後的影片 id 為 1166808946278895，對應 [這則 Reel](https://www.facebook.com/reel/1166808946278895)。有旁白（積分響度 −14.3 LUFS，LRA 1.8 LU，true peak −0.6 dBFS），曲名未標，未另做逐字聽寫。

說明文開頭：Comment “LOCAL” to get this free tool to run Big AI models on your normal PC. 片尾畫面也有 comment 加 Local 的字卡。這是留言關鍵字換連結，屬引流，故標 ⚠️。公開來源可直接開啟：[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) 與 [magnitude.dev](https://magnitude.dev)。

說明文稱：不用昂貴電腦也能跑大型 AI 模型，因為現在可以在 16 GB RAM 的一般筆電上跑像 Qwen 這樣的 350 億參數模型；參數是模型訓練時學到的數字，參數越多通常越聰明；全部透過免費開源的 Magnitude，已在 GitHub 突破 9,000 星；這類模型由很多小的 AI 專家組成，任何時候只有少數在工作；Magnitude 把模型分散到 RAM、顯示卡與儲存空間，只在需要時載入對的專家，所以大模型在你的電腦上跑不會卡；另外一鍵就能接到 Claude Code，讓 coding agent 跑在你自己的模型上，100% 免費。

畫面：開頭字卡 You Can Run AI Models，疊一張 NVIDIA H100 GPU 標 $0；列出 Qwen、DeepSeek、Gemma、Nemotron，各標 Free。接著 Magnitude 介面正在載入 Qwen3.6 35B-A3B（Loading model · 19%），旁邊 Available to download 列出 Qwen3.6 27B（Best Quality）、Gemma 4 26B-A4B（Fastest）、Gemma 4 12B（Lightweight）。GitHub 頁畫面寫 magnitude.dev、Apache-2.0 license、10.5k stars、779 forks。星數大字動畫從 4,821 跳到 10,455，並標 Crossed 9,000。記憶體分層圖標 Graphics card · the most used parts。專家圖寫 5% of the model, per word。裝置推薦畫面顯示 Gemma 4 26B-A4B（Q4 QAT）、100K CONTEXT，雷達圖 INTELLIGENCE 26%、ACCURACY High (Q4)、SPEED ~66–88 tok/s、MEMORY Light (17.8 GB)、SPECULATION None，推薦清單第 1 名是 Gemma 4 26B-A4B (Q4 QAT)，第 3 到 6 名是 Qwen3.6 35B-A3B 的不同量化。設定畫面 MAGNITUDE SETUP 第三步 Select harness，列出 Magnitude Harness、Pi、OpenCode、Hermes、Codex、Claude Code、Oh My Pi、Cline（皆 Installed）與 OpenClaw（Not installed）。後段圖示 Claude Code、Codex、Cline 連到 Magnitude。

查證（2026-12-11 台北時間，GitHub API、README 與 magnitude.dev/models）：

- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) 存在、未封存，Apache-2.0，16,374 星、1,377 個 fork；建立於 2026-06-12，最近推送 2026-12-10 23:03:32 UTC（2026-12-11 07:03:32 Asia/Taipei）。GitHub 說明與 README 都寫：開源推論引擎，把模型分散到 GPU、RAM 與 SSD，讓它們在一般 Mac 與 PC 上跑。免費與開源：對得上。

- 星數：說明文「已突破 9,000」與畫面 Crossed 9,000 以今天的 16,374 來看成立，但已過時。畫面上的大字 4,821 與 10,455 是星數動畫的中間與結束畫面，側欄同張畫面寫 10.5k stars。本則以 2026-12-11 的 16,374 為準。

- 約 5% 專家：README 寫大多數大型開源模型是超稀疏 MoE，分成數百個專家，每個 token 只有約 5% 會啟動；GPU VRAM 放共享層與最常用的專家，系統 RAM 放次常用的，NVMe SSD 放其餘，並預測、預取接下來要用的專家。與畫面 5% of the model, per word 相符。這是官方自述，本則沒有量測。

- 一鍵接 Claude Code：README 寫一鍵連接 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi 與 Cline，其他工具可透過 OpenAI 相容 API。與畫面設定清單相符（畫面另列 Magnitude Harness）。本則沒有實際連接測試。

- 16 GB RAM 跑 35B：畫面有 16 GB of RAM 字卡，也顯示正在載入 Qwen3.6 35B-A3B。官方模型頁列 Qwen3.6 35B-A3B 為 35B · 3B active，from 13.9 GB；Qwen4 35B-A3B 為 from 29.4 GB。README 寫 VRAM 至少要放得下模型的 active experts，其餘越多快取在 VRAM 與 RAM 越快，PCIe 5.0 這類較快的 NVMe SSD 會加快溢出到磁碟的部分。畫面的裝置推薦卡寫 MEMORY Light (17.8 GB)，推薦第 1 名是 Gemma 4 26B-A4B，不是 35B 的 Qwen。官方頁沒有找到寫明「16 GB RAM 筆電跑 35B」的句子。所以這項是說明文宣稱，本則沒有在 16 GB 機器上實測。

- 不卡頓：說明文宣稱，未實測。SSD 串流通常比全部放在記憶體慢，實際速度取決於硬體與模型。

- 100% 免費：README 寫 100% 免費、Apache 2.0，模型下載後不需 token 費用、API key 或網路。對得上授權與官方說法。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-11 台北時間），只掃倉庫內的 skill 檔 `packages/harness-connections/src/magnitude-skill.md`（2,701 bytes）：score 0、LOW、SAFE；issues 0；覆蓋率 100%（2/2，complete）。整個倉庫有 6,429 個檔，是推論引擎程式，不是 skill 包，沒有整庫掃描。這是規則與模式掃描，不是安全保證。

可對照 SEQ 0085（Edge0：手機／筆電跑 35B MoE 模型，SSD 串流專家權重；題材相近但不是同一專案，不要合併）。互動重現：[magnitude-local-inference-facts](https://wiki.singularityengine.dev/demos/magnitude-local-inference-facts/)（查核卡；不會代為留言、下載或安裝）。GIF：約 5 秒載入 Qwen3.6 35B-A3B、約 14 秒星數 10,455 與 Crossed 9,000、約 25 秒 5% of the model, per word、約 37 秒 Claude Code／Codex／Cline 連到 Magnitude；已略過片尾留言 Local 卡。token 用量未提供。

![載入 Qwen3.6 35B-A3B、星數卡、5% 專家圖與 coding agent 連接圖](../assets/gifs/v112-magnitude-local-inference.gif)

### 0171　⚠️ [David Ooi：24GB 顯示卡跑 66GB 模型的 Magnitude（開源推論引擎；⚠️ 留言「RUN」換連結與硬體清單）](https://github.com/magnitudedev/magnitude) ⚠️

David Ooi 的約 40.7 秒中文 Reel，真人出鏡、中英雙語字幕，介紹開源推論引擎 Magnitude：24 GB 顯示卡要跑 66 GB 的模型，做法是把最常用的部分放顯示卡、其次放 RAM、其餘放 SSD；因為大模型現在多是由數百個小專家組成，每個字只用到其中幾個。片中引用 The Neuron 的報導與 Magnitude 自己的測量，並提醒「這是他們自己的測算」。說明文與片尾要留言「RUN」才給連結與所需硬體，屬引流；GitHub 倉庫與 The Neuron 原文都可直接開啟。同一工具另有 SEQ 0167（Nick Saraev），來源與講法不同，不合併。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・真人講解＋引用報導・可信度中高（倉庫、Apache-2.0、66 GB／41 tok/s 與 The Neuron 原文逐項對得上；速度是廠商自測，未實測） | 17,328（2026-12-11） | ⚠️ [影片 127](https://www.facebook.com/reel/1895563678374223) ⚠️ |

David Ooi 上傳的約 40.7 秒直式 Facebook 影片（1080×1920；info.json 的 timestamp 為 1796977794，即 2026-12-11 08:29:54 UTC、2026-12-11 16:29:54 Asia/Taipei；upload_date 欄為 20261211；擷取時顯示約 3,164 次觀看）。Brian 在對話傳來 [這則 Reel](https://www.facebook.com/reel/1895563678374223)，沒有經 LINE。有旁白（積分響度 −14.1 LUFS），內容取自畫面上的雙語字幕，沒有另做逐字聽寫（箱子沒有語音辨識工具），所以下面是字幕大意，不是逐字稿。

說明文：显卡只有 24GB，也能跑 66GB 的 AI 模型 🖥️ Magnitude（免费开源）；链接 + 要什么硬体：留言「RUN」📩；来源：GitHub magnitudedev/magnitude · The Neuron（2026-11-25）；標籤 #AI #本地AI #显卡。

字幕大意（依出現順序）：

- 你的顯示卡只有 24 GB，但你想跑一個 66 GB 的 AI 模型。以前是不可能的，現在可以了。這個免費開源工具叫 Magnitude。
- 最常用的部分放在顯示卡，第二常用的放在電腦記憶體（RAM），剩下的放在 SSD 硬碟。
- 為什麼行得通：現在很多大模型是「專家團隊」，由幾百個小專家組成，每個字只會用到其中幾個，所以顯卡只要住著常被叫到的那幾個，不用把整個模型塞進顯卡。
- 引用 The Neuron：跑 66 GB 的千問，也有每秒 41 個 token（字幕出現「也有每秒」，數字在畫面截圖裡是 41）。
- 但要注意，這是他們自己的測算，只算出字的速度，沒有算模型讀你輸入的時間。要連結與要什麼硬體，留言 RUN。

畫面：開頭是顯示卡與模型大小的示意字卡；接著是 GitHub 頁 magnitudedev/magnitude 的 About（Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.，Apache-2.0 license）；一張 README 圖卡 How does it run models bigger than my memory?（超稀疏 MoE、數百個專家、約 5% 啟動）；The Neuron（Nov 25, 2026）報導截圖，標示 A 66 GB AI model has no business fitting on a graphics card with 24 GB of memory… 2-bit version of Qwen 3.8 Flash Next… 41 tokens per second on an RTX 3090 with 64 GB of system RAM and a PCIe 4.0 SSD；另有 GeForce RTX 3060 的商品畫面；最後一張報導截圖標出 decode 速度是 Magnitude 自己的數字、64K context、speculative decoding，以及 You’ll still wait while the model processes your input。片尾是真人出鏡的留言 RUN 字幕，沒有另外的促銷海報。

查證（2026-12-11 台北時間；The Neuron 原文、GitHub API 與 README、Tom Greenwald 的 X 貼文；沒有在自己的機器上跑）：

- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) 存在、未封存，Apache-2.0，17,328 星、1,480 個 fork；最近推送 2026-12-11 07:40:03 UTC（2026-12-11 15:40:03 Asia/Taipei）。免費、開源：對得上。（SEQ 0167 寫的 16,374 星是稍早的數字。）
- 「24 GB 顯示卡跑 66 GB 模型」：[The Neuron（Corey Noles，2026-11-25）](https://www.theneuron.ai/news/magnitude-uses-your-ssd-to-run-ai-models-bigger-than-your-memory/) 寫 Magnitude says 2-bit Qwen 3.8 Flash Next（66 GB）在 24 GB 的 RTX 3090、64 GB 系統 RAM、PCIe 4.0 SSD 上每秒 41 個 token。與影片逐項對得上，但這是 Magnitude 的自報數字（The Neuron 本人尚未實測，文中說要在自己的機器上測）。本則沒有實測。
- 「最常用放 GPU、其次 RAM、其餘 SSD」：The Neuron 與倉庫 README 都這樣描述（GPU VRAM 放共享層與最常用的專家，系統 RAM 放次常用的，NVMe SSD 放其餘，並預取）。對得上。
- 「幾百個專家、每個字只用幾個」：README 寫約 5% 的專家會啟動；The Neuron 對 Qwen 3.8 Flash Next 寫每個 token 用 512 個路由專家中的 10 個。對得上。
- 但書「自己的測算、只算出字速度」：The Neuron 寫這是 decode 數字，在 64K context、開 speculative decoding 下量測，等待模型讀取輸入的時間不在內。影片的提醒是準確的。
- 數字後續已被廠商更新：Magnitude 的 Tom Greenwald 在 2026-11-27 的 [X 貼文](https://x.com/tomgreenwald/status/2126387304541339827) 寫 Qwen 3.8 Flash Next（2-bit）在 RTX 3090 + 64 GB RAM 從 41 提高到 54 tok/s（+31%）。影片的 41 是 11 月 25 日的舊數字。
- 硬體需求：影片提到的 24 GB 顯卡單靠顯卡放不下 66 GB，要靠 64 GB 系統 RAM 與 SSD；影片字幕有提到 RAM 與 SSD，但「要什麼硬體」的完整清單被放在留言 RUN 之後，沒有公開。公開資訊見上列 The Neuron（RTX 3090、64 GB RAM、PCIe 4.0 SSD）與倉庫 README。
- 不卡頓、可日常使用：影片沒有直接這樣說，但 The Neuron 提醒首字等待時間是另一回事。本則未實測。
- 留言 RUN 的內容：說明文與字幕說會寄連結與硬體清單，本則沒有留言，也沒有取得內容；公開來源已可直接開啟，不需要留言。

SkillSpector 2.12.0，`scan --no-llm`（2026-12-11 台北時間；倉庫 commit 4df9fb6）：只掃倉庫內的 skill 檔 `packages/harness-connections/src/magnitude-skill.md`（2,701 bytes）：score 0、LOW、SAFE；issues 0；覆蓋率 100%。整個倉庫是推論引擎程式，不是 skill 包，沒有整庫掃描。這是規則與模式掃描，不是安全保證。

相近但不同的條目：SEQ 0167（Nick Saraev 介紹同一個工具，⚠️ 留言「LOCAL」，不同講法與畫面）與 SEQ 0085（Edge0，SSD 串流專家權重，不同專案）。來源不同，不合併。

互動重現：[magnitude-66gb-claims-check](https://wiki.singularityengine.dev/demos/magnitude-66gb-claims-check/)（查核卡，列出影片的說法與查證狀態；不會下載模型，也不會代為留言）。GIF：約 7 秒 GitHub About、約 17 秒 How does it run models bigger than my memory、約 29 秒 The Neuron 的 66 GB／41 tokens 報導、約 36 秒 decode 數字的但書；已略過片尾留言 RUN 字幕。token 用量未提供。

![GitHub About、README 專家圖卡、The Neuron 的 66 GB 報導與 decode 但書](../assets/gifs/v116-david-ooi-magnitude-66gb.gif)

### 0211　[IEEE Computer Society PSUT Student Chapter：無人機自主飛行的三個步驟——建立地圖、A* 路徑規劃與 AI 降落](https://www.facebook.com/reel/2184491508840668/)

IEEE Computer Society PSUT Student Chapter 發布的 35 秒直式 Facebook 動畫，從一架撞上障礙物的無人機開始，接著展示無人機如何建立地圖、用 A* 規劃及重新規劃路徑，再以 AI 尋找並降落在移動的降落墊上。這支影片同時宣傳 PSUT 的 Drones Week 第三天活動。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・活動宣傳・可信度中（所介紹的深度建圖、A* 路徑規劃與精準降落都是公開文件記載的技術；畫面是動畫，顯示的程式碼是簡化的示意碼，未提供實際實作） | 不適用（活動宣傳動畫；發布者未提供公開程式碼倉庫） | [影片 167](https://www.facebook.com/reel/2184491508840668/) |

IEEE Computer Society PSUT Student Chapter 上傳的 35 秒直式 Facebook [影片 167](https://www.facebook.com/reel/2184491508840668/)（1080×1920、30 fps、AV1），發布時間 2026-12-30 22:34（台北時間）。Brian 在 2027-01-02 直接在對話傳來 https://www.facebook.com/reel/2184491508840668。

貼文以「No pilot. No code. You saw how that ends.」開頭，接著說明讓程式碼擔任飛行員的三個步驟，並附上活動資訊。語音轉錄未辨識出旁白，本則內容依畫面文字與貼文說明記錄。

畫面：

- 約 0–3 秒：以「No pilot. No code.」開場，無人機撞上立板並摔落地面。
- 約 3–9 秒：第一步建立地圖，無人機從相機向周圍紙箱射出測距線，上方同步顯示深度影像與逐漸形成的網格地圖。
- 約 9–14 秒：第二步規劃路徑，地圖上標出繞過障礙物的路線，無人機沿著路線飛行。
- 約 14–18 秒：路線被障礙物擋住，無人機重新規劃另一條路徑。
- 約 18–25 秒：第三步使用 AI，相機畫面框出標有 H 的降落墊，無人機跟隨移動中的降落墊。
- 約 25–28 秒：無人機下降並降落在降落墊上。
- 約 28–35 秒：片尾是 Drones Week 第三天「Coding, Control & AI」的活動海報。

**影片中的 3 個步驟與示意程式碼**

畫面上方的程式碼標示為 `day3.cpp`，以下依影片順序逐字記錄。這些是簡化的示意程式碼，不能直接執行。影片沒有提供提示詞。

1. **Mapping（建立地圖）**：相機測量距離並建立地圖。

```cpp
// 1. mapping
depth = camera.depth();
map.add(depth);
```

2. **Path planning（路徑規劃）**：A* 找出路徑；若路徑被阻擋，就重新規劃。

```cpp
// 2. path planning
path = astar(map, start, goal);
fly.along(path);
if (blocked) replan();
```

3. **AI（人工智慧）**：找出降落墊、跟隨降落墊，並降落在上面。

```cpp
// 3. AI
pad = model.find(camera);
fly.follow(pad);
fly.land(pad);
```

**活動介紹的四項內容**

貼文與片尾海報寫明，活動由 IEEE Computer Society 與 IEEE AESS 在 PSUT 舉辦，時間為 Tuesday, January 5（1 月 5 日星期二）2:00–6:00 PM，地點為 Room 307, PSUT。貼文未寫時區。活動內容如下：

1. **`Flight controllers`**（飛控）：飛行控制器。
2. **`Embedded programming`**（嵌入式程式設計）：嵌入式系統的程式開發。
3. **`PID implementation`**（PID 實作）：實作 PID 控制。
4. **`AI for drones`**（無人機的 AI）：將人工智慧應用於無人機。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片依序展示建立地圖、路徑規劃與 AI 降落 | 畫面相符 | [原始影片](https://www.facebook.com/reel/2184491508840668/)的三個段落與貼文說明一致。畫面是電腦動畫；其中的距離、檢查過的格子數及 0.96 至 0.98 的偵測信心值，只是動畫中顯示的數值，不是實際飛行測試數據。 |
| 深度相機可用於建立環境地圖 | 已查證 | [RTAB-Map 官方網站](https://introlab.github.io/rtabmap/)說明該系統可用 RGB-D、立體相機或光達進行即時定位與建圖。這只證明此類技術可行，不代表影片使用 RTAB-Map。 |
| A* 可用於在地圖上尋找路徑 | 已查證 | [Red Blob Games 的 A* 介紹](https://www.redblobgames.com/pathfinding/a-star/introduction.html)說明，A* 結合從起點到目前位置的實際距離與到目標的估計距離，尋找通往目標的路徑。影片中路徑受阻後重新規劃，是另外加上的處理；畫面只顯示 `if (blocked) replan();`。 |
| 以 AI 找出移動中的降落墊，跟隨並降落 | 部分相符 | [PX4 精準降落文件](https://docs.px4.io/main/en/advanced_features/precland)說明多旋翼無人機可精準降落在靜止或移動目標上，文件列舉的目標來源是紅外線感測器與信標，或外部定位系統。它證實跟隨移動目標降落是可行的，但影片沒有說明所用的 AI 模型或訓練資料。 |
| PSUT 將於 1 月 5 日舉辦 Drones Week 第三天活動 | 作者自述 | 活動時間、地點與內容僅依貼文及片尾海報記錄；本次未找到其他公開的活動頁面或報名網址。2027 年 1 月 5 日確實是星期二。 |

未標示 ⚠️：片尾海報寫「Register: link in bio」，請觀眾透過發布者的個人簡介連結報名，沒有要求留言換取資料。原始影片可直接觀看；公開技術資料可參考 [RTAB-Map](https://introlab.github.io/rtabmap/)、[A* 介紹](https://www.redblobgames.com/pathfinding/a-star/introduction.html)與 [PX4 精準降落](https://docs.px4.io/main/en/advanced_features/precland)。

SkillSpector：沒有執行。發布者沒有提供公開倉庫；條目引用的 RTAB-Map 與 PX4 只作為技術佐證。

站內原先沒有這支影片或這位發布者的條目，另立本則。

互動重現：[psut-autonomous-drone-three-steps-facts](https://wiki.singularityengine.dev/demos/psut-autonomous-drone-three-steps-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 0.5、2、5、8、12、15.5、21、24、26.5 秒，共 9 格，呈現失控墜機與三個自主飛行步驟；略過片尾活動海報；token 用量未提供。

![IEEE Computer Society PSUT Student Chapter：無人機自主飛行的三個步驟——建立地圖、A* 路徑規劃與 AI 降落](../assets/gifs/v154-psut-autonomous-drone-three-steps.gif)
