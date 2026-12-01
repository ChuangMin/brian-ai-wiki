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
