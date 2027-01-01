# 記憶與上下文

中文 | [English](../en/docs/memory-context.md)

[回首頁](../README.md)

知識圖譜、程式碼圖譜、長期記憶、跨 agent 交接

### [Graphify](https://github.com/Graphify-Labs/graphify)

把程式碼與文件轉成可查詢的知識圖譜

![Graphify 的 GitHub 預覽](https://opengraph.githubassets.com/1/Graphify-Labs/graphify)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 139,236 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

把程式碼、文件、schema 轉成可查詢的知識圖譜

### [ai-memory](https://github.com/akitaonrails/ai-memory)

給 agent CLI 的長期記憶，方便跨 agent 交接

![ai-memory 的 GitHub 預覽](https://opengraph.githubassets.com/1/akitaonrails/ai-memory)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 14,563 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

agent CLI 的長期記憶，方便跨 agent 交接

### [Graphicle](https://github.com/Graphicle-AI/graphicle)

單一 Rust 程式同時提供程式碼圖譜與記憶

![Graphicle 的 GitHub 預覽](https://opengraph.githubassets.com/1/Graphicle-AI/graphicle)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 477 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

一支 Rust 程式同時提供程式碼圖譜和記憶

### [Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory)

騰訊混元的跨工具 agent 記憶引擎

![Hy-Memory 的 GitHub 預覽](https://opengraph.githubassets.com/1/Tencent-Hunyuan/Hy-Memory)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 1,876 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

騰訊混元的 agent 記憶引擎，跨工具共享記憶

### [CodeGraph](https://github.com/colbymchenry/codegraph)

預先索引程式碼成知識圖譜，透過 MCP 給 agent 精準上下文

![CodeGraph 的 GitHub 預覽](https://opengraph.githubassets.com/1/colbymchenry/codegraph)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 76.1k | Brian 推薦清單 2026-10-31 |

colbymchenry 的本地端程式碼知識圖譜（Rust 核心）：預先索引函式、類別、呼叫鏈與跨檔關係，程式碼變動時自動同步，透過 MCP server 讓 Claude Code、Cursor、Codex、Gemini、Copilot、Grok Build 等直接查詢，不必每次 grep 整個 repo；100% 本地。安裝：`curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh`（或 `npm i -g @colbymchenry/codegraph`），再 `codegraph install` 接上 agent，每個專案 `codegraph init` 建索引；MIT。同名專案很多（CodeGraphContext 4.4k 星等），這個星數最高。

### [RAG Design Patterns：7 種 RAG 架構圖解](https://www.facebook.com/reel/4570321283241437)

一張圖看懂 7 種 RAG 架構：從基本檢索到多 agent 協作

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 21](https://www.facebook.com/reel/4570321283241437) |

Ankur Mishra 轉貼、@MindBoost-Tutorix（YouTube）／@MindBoostTutorix（X）製作的靜態圖表「RAG Design patterns (You must know in 2026)」。① Naive RAG（圖上誤寫成 Native RAG）：文件切塊→嵌入→向量庫，查詢嵌入後取回上下文送 LLM，適合起步與單純問答；② Retrieve-and-Rerank：取回後加 reranker 重排，適合召回夠但前幾名不準時；③ Multimodal RAG：圖片、影音一起切塊嵌入，交給多模態 LLM，適合資料不只文字時；④ Graph RAG：抽實體→LLM 建圖→圖資料庫→圖檢索，適合要跨文件推關係的問題；⑤ Hybrid RAG：向量＋關鍵字＋圖檢索合併成混合上下文，適合有專有名詞、代碼等精確匹配需求時；⑥ Agentic RAG（Router）：由 agent 決定要不要查、查哪裡，可反覆查向量庫，適合問題類型多變時；⑦ Multi-Agent RAG：總指揮 agent 分派給子 agent（程式工具、網路搜尋、向量引擎 A／B、Slack／Gmail），適合要跨多個來源與工具的任務。圖的小問題：「Native」是錯字、Hybrid 的關鍵字搜尋沒接到任何索引、Router 那格沒畫資料匯入。人工繪製，非 AI 生成。配樂：無旁白，通用的免版稅輕快 synth-pop。

### [ai-pdf-chatbot-langchain：LangGraph PDF 問答範本](https://github.com/mayooear/ai-pdf-chatbot-langchain)

用 LangGraph + Next.js 做 PDF 問答的全端範本

![ai-pdf-chatbot-langchain：LangGraph PDF 問答範本 的 GitHub 預覽](https://opengraph.githubassets.com/1/mayooear/ai-pdf-chatbot-langchain)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 16.6k | [影片 27](https://www.facebook.com/reel/1687227069493469) |

mayooear 的 monorepo 範本（也是 O'Reilly《Learning LangChain》的配套範例）：Next.js 前端＋Node／TypeScript 的 LangGraph agent，graph 節點分為匯入、檢索路由、回應；Supabase 向量庫、OpenAI LLM、token 串流、每個對話串各自保留歷史、LangSmith 追蹤。可對照影片 21 的 RAG 架構：大致是 Naive RAG 加上 Router 式的檢索判斷。維護狀態：MIT，GitHub 上已封存（archived），最後一次 commit 是 2026-03-28（台北時間），README 寫明不再維護、僅供參考。影片（AI Star Pick）是架構動畫，不是錄屏。配樂：無旁白無音樂，只有 UI 音效。

![Stack / Workflow / Delivery 三區塊依序點亮，邊框描邊動畫、節點流程圖逐步連線、底部字幕切換；可用 SVG stroke 描邊 + 分段 reveal 重現](../assets/gifs/v27-pdf-chatbot-motion-graphic.gif)

Stack / Workflow / Delivery 三區塊依序點亮，邊框描邊動畫、節點流程圖逐步連線、底部字幕切換；可用 SVG stroke 描邊 + 分段 reveal 重現

### [gbrain：YC CEO Garry Tan 開源的 agent 第二大腦](https://github.com/garrytan/gbrain)

Garry Tan 開源的 OpenClaw／Hermes agent 大腦，強調每筆事實保留來源

![garrytan/gbrain 的 GitHub 預覽](https://opengraph.githubassets.com/1/garrytan/gbrain)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度高 | 31.9k | [影片 46](https://x.com/imryven/status/2119433356584604119) |

Ryven（@imryven）上傳的 27 秒 X 影片，畫面是 GBRAIN／GARRY TAN 字樣與發光節點網路的動態設計（非真實錄屏），沒有在畫面上打出完整 URL；說明文寫「YC CEO 開源自己的 second brain」並點名 gbrain (by garrytan)。查證：https://github.com/garrytan/gbrain 存在，MIT，簡介「Garry's Opinionated OpenClaw/Hermes Agent Brain」，GitHub API 2026-11-09 為 31.9k 星／4.7k fork，未封存、最近推送 2026-11-09（台北時間）。配樂：未標。GIF 片段：0:00–0:02.5（https://wiki.singularityengine.dev/assets/gifs/v46-gbrain-network.gif）。SkillSpector 掃描待補（本批不 clone）。

![gbrain 節點網路](../assets/gifs/v46-gbrain-network.gif)

GIF：影片 0:00–0:02.5，gbrain 節點網路動態設計。

### ⚠️ [Altair AI：Claude Second Brain（Obsidian repo 清單＋純 Markdown 變體）](https://github.com/kepano/obsidian-skills) ⚠️

Altair AI 多支動態片與概念動畫：Obsidian repo 清單、純 .md＋CLAUDE.md 地圖、隔夜一指令整理筆記，以及 Prakhar Saxena 同家族概念片（三種回答結果、people 名片欄位；畫面皆非真實運作軟體）

![kepano/obsidian-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![AgriciDaniel/claude-obsidian 的 GitHub 預覽](https://opengraph.githubassets.com/1/AgriciDaniel/claude-obsidian)

![Astro-Han/karpathy-llm-wiki 的 GitHub 預覽](https://opengraph.githubassets.com/1/Astro-Han/karpathy-llm-wiki)

![undefined-ui/second-brain-os 的 GitHub 預覽](https://opengraph.githubassets.com/1/undefined-ui/second-brain-os)

![vouchdev/vouch 的 GitHub 預覽](https://opengraph.githubassets.com/1/vouchdev/vouch)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・概念動畫・可信度中 | — | ⚠️ [影片 48](https://www.facebook.com/reel/1666945238466731) ⚠️；[影片 51](https://www.facebook.com/reel/2062559707739569)；[X @Flinzu](https://x.com/Flinzu/status/2119892851387769273)；[影片 61](https://www.facebook.com/reel/3503498356478626)；[影片 77](https://www.facebook.com/reel/1473932208004781)；[影片 86](https://www.facebook.com/reel/3002409066786760) |

Altair AI 動態設計短片（非真實錄屏）。【影片 48】22 秒「10 AI REPOS」看板，畫面字太小多半無法辨識；說明文點名並描述流程（sources→raw→ingest→link→check→wiki→ask）。依說明文核對 GitHub（只取名稱清楚對得上的）：kepano/obsidian-skills（51.2k，與影片 47 同一 repo）；AgriciDaniel/claude-obsidian（16.3k，MIT，最近推送 2026-10-25）；Astro-Han/karpathy-llm-wiki（2.7k，MIT，Karpathy 風格 LLM wiki，最近推送 2026-07-23）；undefined-ui/second-brain-os（1.5k，MIT，最近推送 2026-11-03）；vouchdev/vouch（66，MIT，「no source means error／你核准才寫入」與文案相符）。其餘名稱（obsidian-second-brain、second-brain、llm-wiki、ai-second-brain、LLM_Wiki_SecondBrain 等）有多個同名或對不上，標為未確認、不猜測 owner。片尾要留言編號，屬引流。【影片 51】25 秒變體：不用 Obsidian／Notion／資料庫，改以純 .md 檔＋根目錄一份 CLAUDE.md 當索引地圖；三個資料夾 notes／people／projects／；規則是回答必須引用來源檔，否則回 NOT FOUND。畫面是動畫模擬儀表板，沒有真實操作步驟，也未展示 CLAUDE.md 內容；畫面上「247 files／0 hallucinations」只是模擬 UI 計數（未驗證）；「OPUS 5.5」標籤同 SEQ 0096，屬宣稱待驗證。本支無留言換連結。【X @Flinzu／影片 60】25 秒概念動畫（無實際運作軟體）。稱一堆純文字檔繞一份地圖：notes／people／projects，以及 MEMORY／LEARNINGS／decisions；先載入地圖；回答要引用檔案；Claude 不會編造你沒寫下的理由。說明文指向 @Bober_smart 的指南 https://x.com/Bober_smart/status/2078784709253841039。畫面「OPUS 5.5」標籤同 SEQ 0096，屬宣稱待驗證。無留言換連結。【影片 61】Lê Quốc Nghĩa 上傳的 Facebook Reel，同樣是概念動畫（無實際運作軟體）：raw/→wiki/，根目錄 CLAUDE.md 當地圖；說明文附完整設置提示詞。動畫出現讀取 people 檔、weekly-review skill、remember、／doctor 提示詞健檢。本支無留言換連結。【影片 77】Altair AI 上傳的約 30 秒直式 Facebook Reel（2026-11-06；Brian 於 2026-11-12 21:28 Asia/Taipei 在對話直接傳來 [這則分享連結](https://www.facebook.com/share/v/1A4xaosai3/)）。說明文自稱為 concept demo（概念示範），不是真實運作軟體。一句指令「I'm going to bed. Sort my notes into the brain」；管線角色 Intake／Split／Mapper／Dedupe／Learnings／Citer／Honest（畫面另有 Namer、Pinner、Morning 等卡片）。資料夾 notes／people／projects／decisions（帶日期的決策紀錄）。Mapper 寫 CLAUDE.md 地圖，下次 session 開始時載入。說明文列五則當天就能用的作法：一題一檔、用內容命名；用 CLAUDE.md 當資料夾地圖；回答要引用來源檔；允許說 not in the files；只釘兩個檔（例如 memory 與 decisions log）。說明文也寫 /brain-mode、/map、/pin 是這則概念裡的自訂捷徑，不是 Claude Code 內建指令，可用 skills／自訂指令自做（畫面可見 /brain-mode）。結尾數字 143 files、37 cited answers、0 guesses（畫面另寫 3 folders · 1 CLAUDE.md；與列出的四個資料夾名稱不完全一致）為概念示範計數、未驗證。說明文問 Comment 1, 2 or 3（排序、地圖或引用何者最省時間），只是互動提問、沒有換連結，不另標引流；既有 ⚠️ 仍因影片 48 留言編號而保留。片尾 Follow Altair AI 為普通追蹤呼籲。無私人資訊。【影片 86】Prakhar Saxena 上傳的約 25 秒 Facebook Reel（2026-11-09；536×670；Brian 於 2026-11-13 在對話傳來 [這則 Reel](https://www.facebook.com/reel/3002409066786760)）。說明文同樣是純文字檔繞一份地圖、不靠 App；片尾要「save it」，只是普通收藏呼籲，不是留言換連結，不另標引流；既有 ⚠️ 仍因影片 48 留言編號而保留。畫面是與影片 51、Flinzu／影片 60 同一家族的概念儀表板動畫（OPUS 5.5、247 files、CLAUDE.md 當地圖、CITED／NOT FOUND），不是真實運作軟體；中間視覺是漩渦（說明文稱 storm），有別於 Flinzu 的軌道與影片 51 的「+ ONE INDEX FILE」加 Altair 追蹤橫幅。既有 GIF 已涵蓋這類畫面，本支不另做 GIF。「OPUS 5.5」標籤同 SEQ 0096，屬宣稱待驗證。相對既有來源，本則補上或寫得更清楚的有：三種回答結果——sourced（打開並點名一個檔）、never stored（告訴你沒存過，而不是硬補）、new（新建一個檔，地圖加一行）；people 名片欄位為角色、負責什麼、怎麼聯絡；根目錄放長期記憶、lessons，以及「為什麼這樣決定」的 decision log（與 Flinzu 已寫的 MEMORY／LEARNINGS／decisions 相同，說明文強調的是 why）。說明文附一段可貼進空資料夾的 5 步提示詞（先顯示布局再建立）：建 notes／people／projects；在根目錄加 memory、lessons 與 decision log；寫一份地圖並讓 memory 與 decisions 保持在焦點；一題一檔、以內容小寫連字號命名；只從地圖指出的檔作答並點名，沒有就明說。Flinzu 的 X 說明文在本則存檔裡被截斷，沒有對得到完整 paste 提示詞，故不宣稱兩者逐字相同；整體設定與 Flinzu／影片 51 是同一套。無私人資訊。配樂：未標。GIF（影片 51）：0:03–0:06。GIF（影片 77）：0:24–0:29。SkillSpector 掃描待補（本批不 clone）

![純 .md 第二大腦模擬儀表板](../assets/gifs/v51-altair-plain-md-second-brain.gif)

![隔夜一指令整理筆記進第二大腦的概念示範收尾](../assets/gifs/v74-altair-overnight-brain-sort.gif)

此則的影片 48 為引流：標題與影片 48 連結旁保留 ⚠️；影片 51／60／61／77／86 與 Bober_smart 指南無留言換連結，不加 ⚠️。

### [Lamis Mukta（Anthropic）：從 CLAUDE.md 到 Dreaming 的 agent 記憶演進](https://x.com/David_eficaz/status/2118745007628726684)

此則已改列到[演講與 Talk（SEQ 0096）](talks.md#seq-0096)。主題仍與記憶與上下文相關，故在此留短註，避免舊分類頁的連結失效。完整說明、分段重點與時間軸見該則。

### [Altair AI：Obsidian CEO 開源的 Claude＋Obsidian 工具清單](https://github.com/kepano/defuddle)

動態看板整理 kepano／Obsidian 官方開源的 Claude＋Obsidian 工具：skills、Defuddle、Clipper、Help、Importer

![kepano/defuddle 的 GitHub 預覽](https://opengraph.githubassets.com/1/kepano/defuddle)

![obsidianmd/obsidian-clipper 的 GitHub 預覽](https://opengraph.githubassets.com/1/obsidianmd/obsidian-clipper)

![obsidianmd/obsidian-help 的 GitHub 預覽](https://opengraph.githubassets.com/1/obsidianmd/obsidian-help)

![obsidianmd/obsidian-importer 的 GitHub 預覽](https://opengraph.githubassets.com/1/obsidianmd/obsidian-importer)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫・可信度高 | —（各 repo 見內文） | [影片 50](https://www.facebook.com/reel/1895633831459873) |

Altair AI 上傳的 25 秒 Facebook Reel（2026-11-08），動態設計（非真實錄屏），橫幅 Follow Altair AI；說明文稱 Obsidian CEO（kepano）開源 Claude＋Obsidian 工具。OPEN SOURCE 面板列出五個項目（畫面星數／API 2026-11-09）：① [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)（畫面 58.0k、API 51.2k）→ 已見 SEQ 0094／0095，本則只交叉引用、不重複建檔；② [kepano/defuddle](https://github.com/kepano/defuddle)（畫面 9.0k、API 9.9k，MIT，把網頁主內容轉成 Markdown，最近推送 2026-10-25）；③ [obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper)（畫面 5.5k、API 5.5k，MIT，官方 Web Clipper 擴充功能，最近推送 2026-09-22）；④ [obsidianmd/obsidian-help](https://github.com/obsidianmd/obsidian-help)（畫面 1.9k、API 2.0k，官方說明文件 repo，最近推送 2026-11-07）；⑤ [obsidianmd/obsidian-importer](https://github.com/obsidianmd/obsidian-importer)（畫面 1.7k、API 1.7k，MIT，把 Apple Notes／OneNote 等轉成 Markdown，最近推送 2026-10-21）。五個帳號與 repo 皆可直接開啟。配樂：未標。SkillSpector 掃描待補（本批不 clone）。

![動態設計 OPEN SOURCE 面板：obsidian-skills、defuddle、clipper、help、importer](../assets/gifs/v50-altair-obsidian-open-source.gif)

GIF：影片 0:01–0:03.5，OPEN SOURCE 工具清單看板（動態設計，非錄屏）。

### ⚠️ [小礦工挖挖礦：TencentDB Agent Memory 團隊記憶中心（⚠️ 留言「團隊記憶」換連結）](https://github.com/TencentCloud/TencentDB-Agent-Memory) ⚠️

字卡加產品介面截圖介紹騰訊開源的 TencentCloud/TencentDB-Agent-Memory：四種記憶資產（對話記憶、技能、知識庫、程式碼圖）與 L0 到 L3 提煉。倉庫與多數功能說明查得到；畫面 31.2K 星略舊。說明文與片尾要留言「團隊記憶」才私訊連結，屬引流；官方倉庫與網站可直接開啟。PersonaMem 48% 到 76% 是官方 README 基準表，本則未重跑。官方文件寫的是個人 Skill 預設私有，不是所有新記憶。來源：影片 117。

![TencentCloud/TencentDB-Agent-Memory 的 GitHub 預覽](https://opengraph.githubassets.com/1/TencentCloud/TencentDB-Agent-Memory)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・字卡講解・可信度中高（PersonaMem 為官方表未重跑；「新記憶預設私有」比文件更寬） | 31,342 | ⚠️ [影片 117](https://www.facebook.com/reel/3051734151847922) ⚠️ |

小礦工挖挖礦上傳的約 83.8 秒直式 Facebook Reel（1080×1440、30 fps；info.json 的 timestamp 為 1796256017，即 2026-12-03 00:00:17 UTC、2026-12-03 08:00:17 Asia/Taipei；upload_date 欄為 20261203）。Brian 於 2026-12-04 18:17 Asia/Taipei 在對話傳來 https://www.facebook.com/reel/3051734151847922 ，沒有經 LINE，也沒有備註。畫面是字卡加產品介面截圖的講解片，不是連續操作錄屏；角落有上傳者的柴犬安全帽貼圖。說明文與畫面主題相符。說明文與片尾都要觀眾留言「團隊記憶」，再私訊傳連結，屬引流，故標 ⚠️。官方倉庫與網站都可直接開啟，不必靠私訊。

說明文稱這是免費開源、讓 AI 助手共用團隊記憶的 TencentDB Agent Memory，GitHub 上有三萬一千兩百顆星；把對話、文件、程式碼變成四種記憶資產：對話記憶、技能、知識庫和程式碼圖；講過的事不必再講，做過的做法能存起來重複用，改程式前還能先看影響範圍；新記憶預設私有，要分享才開給團隊；Claude Code、Codex、CodeBuddy、OpenClaw 都能接，多數不用外掛；官方基準測試 PersonaMem 從 48% 提到 76%；MIT 授權。

畫面依序是：騰訊開源／AI 助手的記憶、GitHub 卡片寫 Star 31.2k 與「31,200 顆星」、四種記憶資產圖（Skill、Wiki、CodeGraph、Chat Memory 匯入 Memory Hub）、對話記憶與偏好／決定、L0 Conversation → L1 Atom → L2 Scenario → L3 Persona、技能做法可存成有版本、可編輯的資產、知識庫把文件變頁面、程式碼圖先看影響（畫面打出 deepseek-ai/deepseek-harness，3,839 個檔、40,300 個節點、226,215 條邊，這是產品截圖上的數字，本則未自行測量）、冷啟動可匯入程式碼庫／文件／過去對話、新記憶預設私有→要分享才開給團隊、四步驟累積迴圈、多種助手都能接（畫面點名 Claude Code、Codex、CodeBuddy、OpenClaw，並寫多數不用外掛）、PersonaMem 沒開 48%／開了 76%，以及 MIT 授權／騰訊雲開源。片尾是「想要這個工具嗎？留言「團隊記憶」，我傳給你」，GIF 已略過這張引流卡。

查證（2026-12-04 傍晚 Asia/Taipei，GitHub API、預設分支原始檔與公開頁）：

官方倉庫為 [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)，未封存，語言以 TypeScript 為主，建立於 2026-04-07；當日 31,342 星、3,081 個 fork、89 個 watch、861 個未關 issue。畫面 31.2K／31,200 與當日星數方向相符但略舊。官網 [tencentdb-agent-memory.com](https://tencentdb-agent-memory.com/) 當日可開啟。GitHub API 的 license 欄是 Other／NOASSERTION，但預設分支根目錄 LICENSE 寫明 TencentDB Agent Memory is licensed under the MIT，標題 Copyright (C) 2026 Tencent，故本則以 MIT 計。預設分支是 `feat/server_team`，不是 `main`；當日 HEAD 為 b388ad7d（2026-12-02 12:45:29 UTC、20:45:29 Asia/Taipei）。`main` 停在 1907450f（2026-11-24 12:40:13 UTC、20:40:13 Asia/Taipei），比預設分支舊，查證以預設分支為準。倉庫最近推送 2026-12-04 02:13:31 UTC（10:13:31 Asia/Taipei）。

四種記憶資產可對上預設分支 README 與 README_CN：Chat Memory（對話記憶）、Skill、Wiki（文件知識庫）、CodeGraph（程式碼圖）。L0 Conversation → L1 Atom → L2 Scenario → L3 Persona 是 README 原句，指把原始對話一層層提煉。Wiki 支援 Markdown、純文字、HTML、Word、Excel、PowerPoint 與 PDF；CodeGraph 可查 callers／callees，並在改程式前做 impact analysis，與畫面「先看影響」方向相符。畫面上 deepseek-harness 的檔案／節點／邊數量未獨立核對。

隱私：說明文與字卡寫「新記憶預設私有，要分享才開給團隊」。官方 README 對應原句是 Personal Skills are private by default; they can be shared with the team and assigned to other Agents（中文：個人 Skill 預設私有；可分享給團隊，再配裝給其他 Agent）。範圍比影片更窄，本則不把官方文件理解成所有新記憶、知識庫或程式碼圖都預設私有。Chat Memory 另寫 session bindings and permissions 決定哪個 Agent 能讀哪些記憶，並非同一句預設私有。

接上助手：畫面點名的 Claude Code、Codex、CodeBuddy、OpenClaw 都在 README 的支援表裡。同一張表還有 DeepSeek Harness、WorkBuddy、Hermes、OpenCode 與 Pi，影片沒提到。README 原句 Most clients don't require a plugin, hook, or MCP server，與「多數不用外掛」相符；接法是把 Agent 的 base URL 指到 Proxy 並設定 User Key。Pi 是例外，要用 MemoryCore 的 pi-plugin 擴充。本則未實機接入。

PersonaMem：預設分支 README 與 README_CN 的 Benchmark 表都寫沒開是 48%、開了是 76%、相對提升 +59%，並說明這項測試看 Agent 在長期互動後能否正確理解並運用使用者資訊。數字與影片一致，但是官方自列基準，本則沒有重跑，也不把 +59% 當成獨立驗證。相對提升可由 (76-48)/48 算出約 58.3%，與表上四捨五入的 +59% 相符。

SkillSpector 靜態掃描（2026-12-04 台北時間，skillspector 2.12.0，`scan --no-llm`，預設分支 commit b388ad7d）：只掃兩份官方 skill 包，沒有把整座 monorepo 或 MemoryCore/src 當單一 skill 掃。

- `agents/skills/setup-proxy`（SKILL.md 與 setup-proxy.sh）：issues 36（HIGH 25、MEDIUM 11）；risk score 100、severity CRITICAL、recommendation DO_NOT_INSTALL、max_issue_severity HIGH；覆蓋率 50.0%（2 個元件中 1 個完整、1 個部分，狀態 partial）。這是 pattern 命中，DO_NOT_INSTALL 不是惡意軟體證明。多數 HIGH 是這支安裝 skill 本來就要寫入 `~/.claude/settings.json`、`~/.codex/config.toml`、credentials.yaml 或探測本機 Proxy，另有 curl 探測與 npx 呼叫。
- MemoryCore 給 OpenClaw 用的安裝 skill，只掃 SKILL.md、SKILL-MIGRATION.md 與 SKILL-DIAGNOSTIC-EXPORT.md，不含 MemoryCore 引擎原始碼：issues 3（HIGH 1、MEDIUM 2）；risk score 32、severity MEDIUM、recommendation CAUTION、max_issue_severity HIGH；覆蓋率 66.7%（3 個元件中 2 個完整、1 個部分，狀態 partial）。唯一的 HIGH 是遷移說明裡刪除 `/tmp` 備份檔，屬 pattern 命中，不是實測漏洞。

可對照同一上傳帳號的其他講解片（例如 SEQ 0050 RuView、0071 CLI-Anything、0086 PPT Master、0092 Scrapling、0107 Claude Science），題材不同，不要合併。SEQ 0009 的 Hy-Memory 是騰訊混元另一個記憶引擎（[Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory)），不是本則這個 TencentCloud 倉庫，也不要合併。

互動重現：[tencentdb-agent-memory](https://wiki.singularityengine.dev/demos/tencentdb-agent-memory/)（查核卡，對照說明文、畫面與官方文件，不會代為安裝或寫入你的助手設定）。配樂：有旁白與持續配樂（loudness range 約 0.9 LU，true peak 約 -1.5 dBFS），曲名未標；未另做逐字聽寫。GIF：五張字卡，取自約 5、10、20、63、78 秒，可見 31.2K 星、四種記憶資產、L0 到 L3、預設私有字卡，以及 PersonaMem 48 到 76；已略過片尾留言換連結卡。

![五張字卡：31.2K 星、四種記憶資產、L0 到 L3、預設私有、PersonaMem 48 到 76](../assets/gifs/v106-tencentdb-agent-memory.gif)

### 0199　[G哥AI：RAGFlow，支援多種文件與掃描檔、回答附引用出處的開源 RAG 引擎（infiniflow/ragflow）](https://github.com/infiniflow/ragflow)

G哥AI 的約 27 秒直式 Facebook Reel 介紹 RAGFlow：結合 RAG 與 agent 能力的開源引擎，可處理 Word、Excel、PDF 與掃描檔，回答會附可追溯的引用出處，複雜問題會拆解並多輪檢索，也能查看與調整文件切分。可使用雲端版，或以 Docker 自行架設。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 工具展示・可信度高（功能、星數、雲端版與 Docker 部署都對得上官方 README 與 GitHub API；影片沒有展示完整的實際問答流程） | 97,498（2027-01-01） | [影片 155](https://www.facebook.com/reel/1720492949707837)・[RAGFlow GitHub](https://github.com/infiniflow/ragflow) |

G哥AI 上傳的約 27.4 秒直式 Facebook [影片 155](https://www.facebook.com/reel/1720492949707837)（1080×1920、30 fps、AV1），發布時間 2026-12-31 10:30（台北時間）；下載時的數據欄記錄 2,772 次觀看，標題欄寫 8.2K views · 29 reactions。Brian 在 2027-01-01 直接在對話傳來分享連結 https://www.facebook.com/share/r/1a66vT5ngK/。影片屬於「每天一個開源神器」系列。

說明文：RAGFlow 是開源的 RAG 引擎，Word、Excel、PDF、掃描檔都能丟進去，問問題時回答會附上引用出處，一路追到原文。GitHub 上已經九萬六千多顆星，雲端版可以直接試，也能用 Docker 自己架。接著問觀眾最想丟哪種文件給它讀。配樂依說明文為 Kevin MacLeod 的「Pyro Flow」（CC BY 4.0）。faster-whisper 轉錄的中文旁白另外提到融合 RAG 與 agent、自動拆解複雜問題、多輪檢索核對證據，以及查看和手動調整文件切分。

畫面：

- 約 0–2 秒：開場字卡「問 AI 老是亂掰？丟文件進去，答案附出處」，接著顯示 README 的主要功能與 RAGFlow 標誌。
- 約 3–9 秒：中文版 README 與 GitHub 倉庫簡介，說明 RAGFlow 融合 RAG 與 Agent；畫面圈出 96.3k 顆星。
- 約 10–13 秒：支援 Word、Excel、PDF 與掃描檔的說明，以及資料集中的檔案清單。
- 約 14–16 秒：引用片段與對應表格、文字的畫面，接著回到 README 說明可追溯的引用。
- 約 17–20 秒：多步驟檢索的說明，以及智慧檢索的工作流程與推理、工具呼叫紀錄。
- 約 21–24 秒：原文文件旁顯示解析出的文字區塊與圖表，README 寫明文本切片可視覺化並支援手動調整。
- 約 25–27 秒：README 的快速開始與本機部署段落，分別指出 cloud.ragflow.io 與 Docker；沒有片尾字卡。

查證（2027-01-01 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| RAGFlow 是融合 RAG 與 Agent 的開源引擎 | 已查證 | [官方 README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) 將 RAGFlow 描述為融合 RAG 與 Agent 能力的開源檢索增強生成引擎；GitHub 與 [LICENSE](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/LICENSE) 標示 Apache-2.0。最新發布版本是 2026-12-07 的 v1.1.0。 |
| GitHub 九萬六千多顆星 | 已查證 | 影片畫面顯示 96.3k。GitHub API 在 2027-01-01 17:05（台北時間）回傳 [infiniflow/ragflow](https://github.com/infiniflow/ragflow) 97,498 stars、11,958 forks。 |
| 支援 Word、Excel、PDF 與掃描檔 | 已查證 | [官方 README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) 列出 Word、PowerPoint、Excel、TXT、圖片、PDF、掃描副本、結構化資料與網頁等來源。 |
| 回答附引用出處，文件切分可查看與調整 | 已查證 | [官方 README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) 寫明可將文字切分視覺化並由人工介入，以及快速查看關鍵參考資料與可追溯的引用。 |
| 複雜問題會拆解、多輪檢索並核對證據 | 已查證 | [官方 README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) 的 Agentic Retrieval 段落如此說明，並提供 Low、Medium、High、Ultra 四種思考模式。 |
| 有雲端版，也能用 Docker 自行架設 | 已查證 | [RAGFlow Cloud](https://cloud.ragflow.io/) 頁面可開啟（未登入試用）；[README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) 同時說明 Docker 與從原始碼部署。Docker 部署建議至少 4 核心 CPU、16 GB RAM、50 GB 可用磁碟。 |

說明文只是問觀眾最想讓 RAGFlow 讀哪種文件，影片畫面也直接顯示 infiniflow/ragflow 與 cloud.ragflow.io；不是留言換連結，不標 ⚠️。

SkillSpector 2.12.0（--no-llm，[infiniflow/ragflow](https://github.com/infiniflow/ragflow) commit 665a2f2）：整個倉庫的掃描未完成，120 秒逾時，沒有產出報告。補充掃描 plugins、docker、sdk 三個目錄的結果：plugins：score 58、HIGH、DO_NOT_INSTALL；5 筆命中（HIGH 3、MEDIUM 2），主要類別為 Privilege Escalation 3、Agent Snooping 1、Data Exfiltration 1；6 個檔案中 6 個完整檢查、0 個部分檢查。docker：score 100、CRITICAL、DO_NOT_INSTALL；46 筆命中（HIGH 35、MEDIUM 11），主要類別為 Privilege Escalation 35、Tool Misuse 5、MCP Rug Pull 4；27 個檔案中 24 個完整檢查、3 個部分檢查。sdk：score 100、CRITICAL、DO_NOT_INSTALL；36 筆命中（CRITICAL 16、HIGH 1、MEDIUM 14、LOW 5），主要類別為 Data Flow 18、Data Exfiltration 11、Dangerous Code Execution 5；33 個檔案中 33 個完整檢查、0 個部分檢查。其餘目錄沒有完成掃描。以上只是靜態規則與模式命中，不是已確認的漏洞；DO_NOT_INSTALL 並不證明有惡意程式。

相近條目：SEQ 0066「RAG Design Patterns：7 種 RAG 架構圖解」與 SEQ 0072「ai-pdf-chatbot-langchain：LangGraph PDF 問答範本」。站內原先沒有 RAGFlow 的條目，另立本則。

互動重現：[ragflow-document-rag-facts](https://wiki.singularityengine.dev/demos/ragflow-document-rag-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 3.3、8.3、10.3、15.3、19.3、21.3、22.3、25.3 秒，共 8 格，略過開場字卡；token 用量未提供。

![G哥AI：RAGFlow，支援多種文件與掃描檔、回答附引用出處的開源 RAG 引擎（infiniflow/ragflow）](../assets/gifs/v143-ragflow-document-rag.gif)
