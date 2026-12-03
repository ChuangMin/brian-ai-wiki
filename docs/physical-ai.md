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
