# 生產力與開源工具

中文 | [English](../en/docs/productivity-tools.md)

[回首頁](../README.md)

本身不是 AI 的實用工具：轉檔、桌面效率、開源小工具

### [Filee：拖曳就轉檔的本機工具](https://github.com/KnifeLemon/Filee)

按住按鍵拖曳檔案，游標旁直接選格式轉檔的本機工具

![Filee：拖曳就轉檔的本機工具 的 GitHub 預覽](https://opengraph.githubassets.com/1/KnifeLemon/Filee)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 19.0k | [影片 20](https://www.facebook.com/reel/1143388538027657) |

KnifeLemon 的免費開源轉檔工具：按住 Ctrl（macOS 是 Option）拖曳檔案，游標旁彈出只列出可用格式的環狀選單，放上去就轉好、存在原檔旁邊。支援圖片、PDF、Word、Excel、PowerPoint、HWP、影音、電子書、壓縮檔等，不需 Office／LibreOffice、全程離線不上傳；Windows 10／11、Linux x64／ARM64，macOS 為預覽版；MIT。格式數 README 寫 270、repo 簡介寫 263。最新版 v2.2.0（2026-10-28），歷來安裝檔下載約 55.2 萬次。本身不是 AI 工具。影片（DevPik）是 AI 配音加 README 捲動的精緻 mockup，沒有實際操作示範。配樂：輕快的免版稅 synth-pop。

### 0157　AI郵報：Concat 開源剪輯軟體（本機字幕／去背／TTS 與 MCP；最新版安裝檔沒有 iOS）

AI郵報查核解說開源剪輯軟體 Concat：免費、不用登入、沒有浮水印，支援字幕、去背、文字轉語音與內建 MCP。官方最新版 v0.2.13 已不再提供 iOS／iPadOS 安裝檔，最後一版是 0.2.12；授權是 AGPL-3.0-or-later，改做商業封閉產品須另洽商業授權。來源：影片 113。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 查核解說 | 23,540 | [影片 113](https://www.facebook.com/reel/1696357232275399) |

AI郵報上傳的約 37.4 秒直式 Facebook Reel（1080×1920、30 fps；info.json 的 timestamp 為 1796029229，即 2026-11-30 09:00:29 UTC、2026-11-30 17:00:29 Asia/Taipei；upload_date 欄為 20261130）。Brian 於 2026-11-30 22:02 Asia/Taipei 在對話傳來 https://www.facebook.com/reel/1696357232275399 ，沒有經 LINE，也沒有備註。影片是查核解說：錄製公開的 GitHub Concat 專案頁，疊上條目與字幕，不是作者操作錄屏，未出現私人 IP 或本機路徑。畫面自註「畫面：GitHub Concat 專案頁・旁白為 AI 生成語音」，講解卡另註「動畫為示意」。片尾要人追蹤 AI郵報、每天幫你整理 AI 新聞，沒有答應留言就寄連結或檔案，不是留言換東西，故不標引流。

查證（2026-11-30 台北時間，GitHub API 與原始檔）：官方 repo 為 [jub0t/Concat](https://github.com/jub0t/Concat)，網站 [concatapp.com](https://concatapp.com)，LICENSE 為 AGPL-3.0-or-later；[LICENSING.md](https://github.com/jub0t/Concat/blob/main/LICENSING.md) 另提供商業授權給無法或不願遵守 AGPL 的封閉產品。當日 23,540 星、2,898 個 fork；倉庫建立於 2026-08-25，最近推送 2026-11-30 10:58 UTC（18:58 Asia/Taipei），HEAD 為 21b76dfa。說明文寫 GitHub 兩萬三千顆星，與當日星數相合，是四捨五入。

最新發行版為 [v0.2.13](https://github.com/jub0t/Concat/releases/tag/v0.2.13)（2026-11-27 09:10 UTC），資產有 macOS、Windows、Linux、Android，沒有 iOS／iPadOS 的 .ipa。該版發行說明原文寫 iOS and iPadOS: there is no build from this version on. 0.2.12 remains the last one。0.2.10 至 0.2.12 的發行資產確實含 Concat-*-ios-arm64.ipa。現行 README 寫 Concat is a free, open-source video editor for macOS, Windows, Linux and Android，並寫 No watermarks. No account. No paywall. Ever.、本機自動字幕／去背／文字轉語音與聲音複製、匯出最高 4K 60、10-bit，以及內建 MCP（`concat --mcp`）與 JSON-RPC。沒有浮水印、不用帳號、不用訂閱、最高 4K、以及「都在自己電腦跑」是官方 README 的寫法，本則未自行安裝重測。

[docs/MCP.md](https://github.com/jub0t/Concat/blob/main/docs/MCP.md) 寫代理會編自己的專案，不會改你正在畫面上打開的那份；現場連動（live mode）列在 issue [#337](https://github.com/jub0t/Concat/issues/337)，還是規劃中。影片把這點收成「AI 代理可以直接操作它剪片」，方向對，細節比文件簡略。concatapp.com 頁面的結構化資料仍把 operatingSystem 寫成含 iOS，與最新發行檔和現行 README 不一致。影片裡的 GitHub 頁截圖還顯示 Version 0.2.12、Downloads 937k 等徽章，以及一份仍列出 iOS 的中文 README；本則未重核歷來下載總數，也不把當時的 CI failing 徽章當成現行結論。另查同一天 main 分支最新的 ci.yml 工作流程結論為 failure（[run 46404968825](https://github.com/jub0t/Concat/actions/runs/46404968825)），這只是當下快照，不是漏洞證明。

「中文爆紅貼文說 iOS 也能裝」是影片對轉述貼文的形容，本則沒有獨立找到那則貼文。「剪輯軟體的付費功能正在被開源追上」「剪片會越來越像下指令」是影片的觀點，不是可核數字。Windows 安裝檔尚未程式碼簽章，見官方發行說明與 [CODE_SIGNING.md](https://github.com/jub0t/Concat/blob/main/CODE_SIGNING.md)。可對照 SEQ 0153（同一上傳帳號的查核解說，題材不同，不要合併）。

SkillSpector 靜態掃描（2026-11-30 台北時間，skillspector 2.12.0，`scan --no-llm`，commit 21b76dfa）：倉庫內官方 agent skill 為 `.claude/skills/run-concat`（給開發時建置／啟動桌面應用，不是一般使用者的 MCP 剪輯包）。issues 0；risk score 0、severity LOW、recommendation SAFE、max_issue_severity NONE；覆蓋率 100%（1／1 個元件，狀態 complete_with_caveats：兩處 SKILL.md 路徑參照指向執行時或開發布局的檔案，不是漏洞證明）。pattern 命中不是漏洞證明。

互動重現：[concat-editor-facts](https://wiki.singularityengine.dev/demos/concat-editor-facts/)（依講解卡做查核步驟，不是 Concat 本體，不會替你安裝或連到本機應用）。

配樂：有旁白（畫面註明為 AI 生成語音）與持續配樂（loudness range 約 1.8 LU），曲名未標。GIF：約 16.0–22.5 秒，講解卡從「iOS 能裝嗎？」走到「版本 0.2／AGPL／商用要注意」；未收入 GitHub 專案頁上的編輯器宣傳截圖，也未收入片尾追蹤卡（[v102-concat-editor-facts.gif](https://wiki.singularityengine.dev/assets/gifs/v102-concat-editor-facts.gif)）。

![講解卡從「iOS 能裝嗎？」走到「版本 0.2／AGPL／商用要注意」](../assets/gifs/v102-concat-editor-facts.gif)

### 0180　[10xboost AndyLin：VoiceStudio 全本機開源語音工作室（ElevenLabs 替代、聲音複製、配音與 MCP）](https://github.com/debpalash/VoiceStudio)

10xboost AndyLin 的約 2 分 15 秒直式 Reel，用旁白加字卡介紹開源專案 VoiceStudio：全本機的 ElevenLabs 替代工具，可做聲音複製、影片配音、聲音設計、轉錄，並內建 /mcp 伺服器讓 Claude Code 或 Cursor 直接生成語音或轉錄。畫面輪流放 GitHub 專案頁截圖、官方介面截圖與重點字卡（01 複製、設計到影片配音、02 全平台免費下載安裝、03 4 個限制與授權提醒），頂端標示原始來源 github.com/debpalash/VoiceStudio。說明文直接附上專案、README、發布頁、授權說明與 MCP 文件連結；片尾字卡「你會想拿 VoiceStudio 來配音嗎？留言告訴我｜連結見說明」是請觀眾留言看法，專案連結已在說明欄，不是留言換連結，不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 專案介紹・可信度高（功能、平台、約 10 GB、Intel Mac、Windows 未簽章、AGPL-3.0 與 OmniVoice 非商業權重都對得上 README、文件與 v0.6.2-beta.1 發布頁；星數與說明文相近；「單日新增 656 顆星」與 Trendshift 的每日數字對不上） | 132,491（2026-12-21 晚間擷取；授權 AGPL-3.0） | [影片 136](https://www.facebook.com/reel/2274788176777149) |

10xboost AndyLin 上傳的約 134.8 秒直式 Facebook Reel（1080×1920、AV1；info.json 的 timestamp 為 1797826802，即 2026-12-21 04:20:02 UTC、2026-12-21 12:20:02 Asia/Taipei；upload_date 欄為 20261221；擷取時顯示約 897 次觀看，標題欄寫 3.3K views · 16 reactions）。Brian 在 2026-12-21 21:40 從桌機傳來 https://www.facebook.com/reel/2274788176777149，沒有經 LINE。有音訊（積分響度 −17.1 LUFS），是中文旁白配背景音樂；用箱子上的 faster-whisper（small）聽寫了旁白，內容與說明文大致一致。這是解說型短片，不是演講，因此不放在演講與 Talk。

說明文重點：截至 2026-12-21，VoiceStudio 在 GitHub 累計 131,249 顆星，單日新增 656 顆星衝上熱門榜；近期完成 v0.6.x Electron 架構重構並推出 v0.6.2-beta.1；定位為全本機、開源的 ElevenLabs 替代工具，支援 646 種語言，免帳號、免付費 API 金鑰。核心功能：一段參考音檔即可複製聲音，支援 16、24 與 32 位元 float 無壓縮 WAV 匯出；影片配音可拖入檔案或貼網址，雙軌對照原音與翻譯配音；聲音設計可用文字描述捏出新聲線，文稿支援停頓、笑聲、氣音標籤；可開啟內建 /mcp 伺服器，讓 Claude Code 或 Cursor 直接生成語音或轉錄。安裝與限制：支援 Apple Silicon Mac、Windows 10/11、Linux、Docker 及手機預覽版；需約 10 GB 空間；無 GPU 可跑 CPU；Intel Mac 僅能連遠端介面；Windows 安裝檔尚待簽章會跳警告；程式為 AGPL-3.0，預設 OmniVoice 權重限非商業使用，商用請改選可商用引擎並取得本人同意。說明文最後附 10倍學院 的推廣連結。

查證（2026-12-21 台北時間；[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)、[README](https://github.com/debpalash/VoiceStudio/blob/main/README.md)、[LICENSE-NOTICE.md](https://github.com/debpalash/VoiceStudio/blob/main/LICENSE-NOTICE.md)、[docs/mcp.md](https://github.com/debpalash/VoiceStudio/blob/main/docs/mcp.md)、[v0.6.2-beta.1 發布頁](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.2-beta.1)、[Trendshift](https://trendshift.io/repositories/28176)；淺層 clone 的 commit 為 9a4bdeb）：

- 定位：對得上。GitHub 專案頁的 About 寫 VoiceStudio 是「open-source, fully-local ElevenLabs alternative」，README 標語為「AI voice studio. On your device.」。
- 646 種語言：對得上。README 寫「Clone, design, dub, dictate, transcribe and narrate in 646 languages.」。
- 免帳號：對得上。README 寫「Everything above is free, runs on your own hardware and needs no account. Pro and Cloud are optional.」；免付費 API 金鑰與 README 所說不需付費雲端一致。
- 星數：大致對得上。說明文寫截至 2026-12-21 累計 131,249 顆星；本則於 2026-12-21 晚間擷取時為 132,491 顆，差距約 1,200，可能是當天持續增加，無法回推說明文當下的數字。
- 單日新增 656 顆星：對不上。Trendshift 的每日星數為 2026-12-19 607、2026-12-20 1,012、2026-12-21 1,052，近幾天沒有 656 這個數字；GitHub trending 的歷史快照沒有查到。
- v0.6.2-beta.1 與 Electron：對得上。發布列表有 v0.6.0（2026-12-10）、v0.6.1（2026-12-12）、v0.6.2-beta.1（2026-12-19 11:54 UTC、2026-12-19 19:54 Asia/Taipei）；CHANGELOG 有從 Tauri 移轉到 Electron 的說明。
- 聲音複製只要一段參考音檔：對得上。README 寫加入一段乾淨的參考錄音即可生成，並稱「Turn a clean reference recording into speech in a familiar voice.」。
- 16、24 與 32 位元 float WAV 匯出：對得上。docs/audio-quality.md 列出預設 16-bit WAV、「For editing (24-bit PCM)」與「Original (32-bit float)」。
- 影片配音拖入檔案或貼網址：對得上。docs/electron-dubbing.md 寫「Upload or drop audio/video, or explicitly submit a video URL」。雙軌對照原音與翻譯配音：文件提到輸出可含原音與另一條配音軌，但畫面中的雙軌介面本則沒有逐一比對。
- 聲音設計與文稿標籤：對得上。README 有 Voice design 區塊，docs/voice-design.md 寫不需要參考音檔；docs/mobile.md 有 [pause:0.5] 這類標記，docs/voice-design.md 與 docs/expressive-speech.md 提到停頓、笑聲、呼吸等表現。
- 有聲書與語音輸入：對得上。README 列出「Stories, audiobooks and queued jobs」與「A floating dictation widget and local transcription」。
- 內建 /mcp 伺服器：對得上。docs/mcp.md 寫 MCP 伺服器掛在執行中的後端 /mcp，讓 Claude Code、Cursor 等 agent 在本機合成語音、複製聲音、轉錄；工具清單有 generate_speech、clone_voice、design_voice、transcribe 等。
- 首次開啟下載模型、約 8 秒載入：大致對得上。README 寫產生前會先詢問是否下載模型；docs/performance.md 多次寫模型延遲載入或重新載入約 8 秒。
- 平台：對得上。README 有 Apple Silicon Mac DMG、Windows 10/11、Linux、Docker 與手機版；docs/mobile.md 寫 iOS 與 Android app 可在手機上離線執行，並可與電腦配對、選擇在手機或電腦上運算。
- 約 10 GB 空間：對得上。docs/install/macos.md 與 docs/install/windows.md 都寫「~10 GB free disk for the app, its Python environment, and model weights.」。
- 無 GPU 可跑 CPU：對得上。README 寫「No GPU? The app is fully usable on the CPU, just slower.」。
- Intel Mac 僅能連遠端介面：對得上。README 的 Intel Mac 區塊寫介面可在 Intel 上執行，但要連到另一台電腦上的 VoiceStudio 後端。
- Windows 安裝檔未簽章：對得上。v0.6.2-beta.1 發布頁的下載表把 Windows x64 與 ARM64 安裝檔標為 Unsigned，SmartScreen 會顯示警告；docs/install/windows.md 寫 Windows 安裝檔正改用 SignPath Foundation 簽章。
- 授權：對得上。GitHub 顯示授權 AGPL-3.0；README 寫預設 OmniVoice 權重為非商業（CC-BY-NC），商用前要在 Model Manager 檢查各模型授權；README 與 LICENSE-NOTICE.md 都提到聲音複製需本人同意。
- 旁白說的「首次開啟從 Hugging Face 下載模型」：大致對得上，文件有模型下載說明；模型來源是否一定是 Hugging Face，本則沒有逐項確認。

SkillSpector：掃描未完成（2.12.0 的 scan --no-llm 對倉庫 commit 9a4bdeb 執行，在 900 秒時限內沒有產出報告）。

相近條目：站內有 VibeVoice（微軟開源語音 AI，Skills／MCP／工具）與 earshot（本地端語音處理），以及 AI郵報：Concat 開源剪輯軟體（本機字幕／去背／TTS 與 MCP，生產力與開源工具）；主題相近但專案不同，沒有找到其他介紹 VoiceStudio 的條目。不合併。

互動重現：[voicestudio-local-voice-facts](https://wiki.singularityengine.dev/demos/voicestudio-local-voice-facts/)（查核卡，列出說明文各項說法與 README、文件、發布頁的對照狀態；不會連到外部服務，也不會生成或複製任何聲音）。GIF：約 1 秒 GitHub 專案頁、約 15 秒「雲端配音又貴又上雲」字卡、約 33 秒影片配音介面、約 52 秒內建 MCP 串接開發工具字卡、約 80 秒全平台免費下載安裝字卡、約 86 秒「下載前注意硬體與系統限制」10 GB 字卡；後面的「誰適合本機裝來用」畫面帶有片尾互動字卡，未收錄。token 用量未提供。

![VoiceStudio：GitHub 專案頁、配音介面與功能、安裝字卡](../assets/gifs/v125-voicestudio-local-voice.gif)
