# 3D／動畫與 DCC

中文 | [English](../en/docs/dcc-animation.md)

[回首頁](../README.md)

Blender 等 DCC 外掛、運鏡、程序化動畫、遊戲生成

### [blender-skills](https://github.com/EL4CTEO/blender-skills)

讓 agent 操作 Blender 工作流程的 skill

![blender-skills 的 GitHub 預覽](https://opengraph.githubassets.com/1/EL4CTEO/blender-skills)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 598 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

給 agent 用的 Blender 工作流程 skill

### [rossark-motion-skill](https://github.com/rossark0/rossark-motion-skill)

把 SVG 轉成 60fps 動畫的 skill

![rossark-motion-skill 的 GitHub 預覽](https://opengraph.githubassets.com/1/rossark0/rossark-motion-skill)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 575 | [影片 1](https://www.facebook.com/reel/2050168028979180) |

把 SVG 做成 60fps 動畫

### [Blender 魚群沿曲線游動](https://www.facebook.com/reel/1433262628273189)

用 Bezier 曲線路徑做出大量魚群游動動畫

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 4](https://www.facebook.com/reel/1433262628273189) |

一條 BezierCurve 當路徑，讓大量發光平面魚沿著曲線游，示範用路徑加物件實例化做出複雜群體動畫

![大量發光平面魚沿 Bezier 路徑游動並轉向俯衝，暖色加法混合發光；可用 Three.js InstancedMesh + CatmullRom 曲線取點 + additive blending 重現](../assets/gifs/v04-blender-fish-swarm-curve.gif)

大量發光平面魚沿 Bezier 路徑游動並轉向俯衝，暖色加法混合發光；可用 Three.js InstancedMesh + CatmullRom 曲線取點 + additive blending 重現

### [自動化垂直港口動畫](https://www.facebook.com/reel/1665373244995510)

3D 等角港口物流動畫，搭配同步儀表板

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 5](https://www.facebook.com/reel/1665373244995510) |

等角視角 3D 動態設計：15 個貨櫃經輸送帶、配重升降機、旋轉橋、蜘蛛吊臂跨三層運送，搭配即時儀表板（已出貨數、運送中、完成率、升降機高度）同步跳動；看起來是 Blender／C4D 渲染加後製，不是 AI 生成。作者 @marlenuii

![等角視角 3D 多層港口：貨櫃經輸送帶與升降機移動，上方儀表板數字（出貨數／完成率）同步遞增；可用 Three.js OrthographicCamera 等角 + GSAP 時間軸同步 DOM 數字](../assets/gifs/v05-isometric-port-dashboard.gif)

等角視角 3D 多層港口：貨櫃經輸送帶與升降機移動，上方儀表板數字（出貨數／完成率）同步遞增；可用 Three.js OrthographicCamera 等角 + GSAP 時間軸同步 DOM 數字

### [video-to-game](https://github.com/lovisdotio/video-to-game)

從影片設計稿自動生成可玩 Three.js 遊戲的 skill

![video-to-game 的 GitHub 預覽](https://opengraph.githubassets.com/1/lovisdotio/video-to-game)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 278 | [影片 6](https://www.facebook.com/reel/1118797844231418) |

OdinLovis 的 agent skill：先用影片模型生成遊戲畫面當設計稿，agent 逐格分析，再用 fal 生成圖片、3D 模型、音效，寫成單一 HTML 的 Three.js 遊戲，最後自己玩並錄下精彩片段驗收。31 款遊戲平均每款約 6 美元，MIT 授權

![AI 生成的 Three.js 遊戲實機畫面（第三人稱飛行／跑酷場景）與旁邊程式碼並排；參考低多邊形場景、相機跟隨與天空霧化](../assets/gifs/v06-video-to-game-threejs.gif)

AI 生成的 Three.js 遊戲實機畫面（第三人稱飛行／跑酷場景）與旁邊程式碼並排；參考低多邊形場景、相機跟隨與天空霧化

### [VirtuCamera：手機手持運鏡驅動 AI 動畫](https://virtucamera.com/)

用手機手持運鏡控制 3D 攝影機，再生成 AI 影片

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 10](https://www.facebook.com/reel/2599932377114150) |

手機 App 透過 Wi-Fi 連 Blender（也支援 Maya、Houdini、C4D、3ds Max、Nuke），把手機的移動即時變成 3D 攝影機動作，滑桿可即時推拉焦距；先用簡單 3D 角色手持拍好運鏡，再當控制層生成寫實 AI 影片，不用靠抽卡賭運鏡。App $19.99 買斷，Pro $9.99/月

![三段直式分屏：手機手持控制 Blender 攝影機 → 簡易 3D 角色鏡頭 → 生成的寫實 AI 影片，同一運鏡同步；參考同步分屏敘事版型](../assets/gifs/v10-virtucamera-phone-mocap.gif)

三段直式分屏：手機手持控制 Blender 攝影機 → 簡易 3D 角色鏡頭 → 生成的寫實 AI 影片，同一運鏡同步；參考同步分屏敘事版型

### [Spider Walker：多足生物程序化走路](https://github.com/iltaen/spider_walker)

自動產生多足生物走路動畫的 Blender 外掛

![Spider Walker：多足生物程序化走路 的 GitHub 預覽](https://opengraph.githubassets.com/1/iltaen/spider_walker)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | 63 | [影片 11](https://www.facebook.com/reel/1442232340569116) |

免費 Blender 外掛（Blender 3.2）：設好骨架、中心骨與各腳 IK 控制器，只要移動身體，腳就會依步態順序自動跟上、預測前進方向，並用射線貼合不平地形；滿意後一鍵 bake 成關鍵影格。作者註明程式部分由 AI 撰寫重構；MIT。配樂：純演奏的 synthwave／賽博龐克電子樂，無法辨識曲名

![Blender 機械蜘蛛移動身體時各腳依步態順序 IK 自動抬腳落地、貼合地形；可用 Three.js CCDIKSolver 或 2D 兩節 IK + 步態相位重現](../assets/gifs/v11-spider-walker-procedural.gif)

Blender 機械蜘蛛移動身體時各腳依步態順序 IK 自動抬腳落地、貼合地形；可用 Three.js CCDIKSolver 或 2D 兩節 IK + 步態相位重現

### [Higgsfield＋Fable 5.2：宣稱 3.5 小時做出射擊遊戲模型（Blender／UE5）](https://x.com/higgsfield_ai/status/2119890046748938248)

宣稱 Fable 5.2 搭配 Higgsfield，用 Blender 與 UE5 約 3.5 小時幾乎一次完成射擊遊戲模型；畫面證據不足

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・後製包裝・可信度低 | — | [影片 57](https://www.facebook.com/reel/1610065000234607) |

류내원 上傳的 25 秒 Facebook Reel（2026-11-10），轉貼來源 [X @higgsfield_ai](https://x.com/higgsfield_ai/status/2119890046748938248)（本次抓取 X 回 403，貼文本文未核到）。上半是帶 HIGGSFIELD／FABLE 5.2 浮水印的第一人稱射擊畫面；下半標「Blender」，但介面完全靜止、只有模型在變形，較像把 AI 變形疊在 Blender 截圖上；未出現 UE5、提示詞或 3.5 小時證據。Fable 5.2 是 Anthropic 於 2026-11-09 發布的 Claude 模型（見 SEQ 0106、[官方公告](https://www.anthropic.com/claude-fable-and-mythos-5-2)），不是 Higgsfield 自家 3D 生成模型；Higgsfield 是影像／影片／音訊平台，可經 MCP 接到 Claude。3.5 小時一次完成與 Blender／UE5 工作流標**未驗證**。

![上半射擊、下半靜止 Blender 介面](../assets/gifs/v57-higgsfield-fable-game.gif)

### [text-to-cad：用文字讓 agent 做 3D／CAD 模型（earthtojake）](https://github.com/earthtojake/text-to-cad)

開源 skill／外掛，讓 AI agent 用文字做 3D CAD 模型並可接工程圖、DFM、切片與印表機；畫面星數與 repo 路徑有誤

![earthtojake/text-to-cad 的 GitHub 預覽](https://opengraph.githubassets.com/1/earthtojake/text-to-cad)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・可信度中 | 25.9k | [影片 58](https://www.facebook.com/reel/1051298501315719) |

YuNo老師 上傳的約 43 秒 Facebook Reel（2026-11-08），無留言換連結。畫面寫 earthtejake/text-to-cad、22,499 星、MIT。查證（GitHub API 2026-11-10 台北時間）：earthtejake 不存在；真實 repo 為 [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad)，MIT，25,948 星／2,467 fork，最近推送 2026-11-10 16:46 Asia/Taipei；官網 [texttocad.dev](https://www.texttocad.dev)。README 確認工程圖、DFM、G-code、Bambu、螺絲／軸承／馬達、URDF／SDF 等 skill；鉸鏈與「10 分鐘做出支架」未實測，標未驗證。SkillSpector 掃描待補。

![text-to-cad 3D 零件畫面](../assets/gifs/v58-text-to-cad.gif)

### [Ming Cheng Ho（indiehack in）：Fable 5.2 寫程式蓋出渋谷 3D（製程尚未公開）](https://www.facebook.com/reel/2190397408553774)

短片展示風格化的渋谷交叉口 3D 場景，畫面像是可推鏡的立體模型，不像常見的影片生成模型。說明文稱由 Fable 5.2 加一套未具名新製程做成，並說長片之後才介紹；公開搜尋尚未找到該長片。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 宣稱待驗證・可信度中 | — | [影片 83](https://www.facebook.com/reel/2190397408553774) |

Ming Cheng Ho 上傳的約 40.5 秒直式 Facebook Reel（2026-11-10；Brian 於 2026-11-13 在對話傳來 [這則 Reel](https://www.facebook.com/reel/2190397408553774)）。說明文很短：這支 Short 要介紹的是製程，畫面裡的渋谷是 Fable 5.2 結合新製程的結果，想知道怎麼做請訂閱 YouTube 頻道 indiehack in，之後會出一支長片專門介紹這套製程。片尾是訂閱卡（indiehack.in、YouTube @indiehackin），屬於普通訂閱呼籲，不是留言換連結，故不標引流。

畫面是風格化、類似平塗／描邊的渋谷十字路口立體場景，浮水印寫 indiehack in 程式寫出來的 3D，有指南針與 1 到 5 號地點點。鏡頭會從壓平的長焦視角推進產生深度，移動時有運動模糊，建物輪廓在轉場中保持穩定，行人是簡化的塊狀人型，看板文字清楚，整體看起來像立體場景被推動，不像常見影片生成模型那種形狀糊掉、招牌崩解的變形。片中沒有出現程式編輯器、three.js、Blender 或其他函式庫／工具名稱，也沒有製作過程或提示詞；除片尾的 indiehack.in 與 @indiehackin 外，沒有其他網址。

疊字宣稱包括：沒開 3D 軟體、沒有手繪；344 棟建物、真實尺寸、一行一行寫出來；建物來自政府開放資料；配樂和音效也是程式合成的；從建模到配樂都是 AI agent 做的。這些都是畫面或說明文的宣稱，本則未核對棟數、開放資料來源、是否真沒用 3D 軟體，也未驗證音效做法。過程中會跳出五張店家資訊卡（渋谷西村水果店、STARBUCKS 渋谷 TSUTAYA 2F、ロクシタンカフェ、USHIHACHI 極、MAG8 屋頂酒吧），片尾列表並註「店家資訊 2026 年 11 月查自官方網站」，這些聯絡資訊是否與官網一致，本則未逐筆核對，也未把電話抄進本站。

查證（2026-11-13 台北時間）：Fable 5.2 是 Anthropic 於 2026-11-09 發布的 Claude 模型（見 SEQ 0106、https://www.anthropic.com/claude-fable-and-mythos-5-2）。作者網站 https://indiehack.in 與聯絡頁寫明 YouTube 為 @indiehackin。查 indiehack.in/videos 與公開搜尋，都沒有找到這支介紹製程的長片，也沒有找到具名的製程說明或 repo；該製程目前尚未公開。可對照 SEQ 0106（同樣宣稱用 Fable 5.2 做出在瀏覽器裡畫出的視覺作品，且作品頁可開啟）、0104（另一則把 Fable 5.2 和 3D 製作綁在一起，但畫面證據不足，且點名了 Higgsfield／Blender）。無私人 IP 或本機路徑。配樂：未標來源（畫面宣稱程式合成，未驗證）。

![風格化渋谷交叉口 3D 場景的推鏡](../assets/gifs/v80-shibuya-fable.gif)

### 0145　Altair AI：14 個免費 repo 組成動態影像工作室（概念動畫）

概念 HUD 把 14 個影像／動畫／聲音 repo 排成 Helix／Stack／Grid；畫面合計 418K 星，2026-11-16 查證 421,958。不是 After Effects 替代品，也不能當成 0 元一體工作室。標籤：概念動畫・可信度高。來源：影片 101。

Altair AI 上傳的約 31.9 秒直式 Facebook Reel（1080×1350；info.json 的 timestamp 為 1794750000，即 2026-11-15 13:40:00 UTC、2026-11-15 21:40 Asia/Taipei；upload_date 欄為 20261115，是 UTC 日期）。Brian 於 2026-11-16 08:24 Asia/Taipei 經 LINE 傳來 https://www.facebook.com/share/v/1A8AdYsbof/ （canonical https://www.facebook.com/reel/1129832049651368/）。畫面是風格化 MOTION STUDIO 概念 HUD（可切 Helix／Stack／Grid，並用 Motion、Physics、Data、2D、3D、AI video、Sound 篩選），不是真實工作流程錄屏。片尾與底部有 Follow Altair AI，說明文另有訂閱連結，都是普通追蹤／訂閱呼籲，不是留言關鍵字換東西，故不標引流。片中只有配樂、沒有旁白，逐字稿未提供，曲名未標。說明文標題寫 AFTER EFFECTS HAS A NEW ENEMY，並稱 Fable 5.2 加 14 個免費 GitHub repo 就等於一間完整動態影像工作室，animation、3D、AI video、sound 全都 0 元，還寫 no subscription、no Adobe、no render farm。這些當成一整套來說過頭了：這 14 個專案並沒有被接成單一產品；Fable 5.2 是 Anthropic 的付費模型（見 SEQ 0106），把整包說成 0 元、不用訂閱並不成立；需要 GPU 的生成模型也不能用「不用 render farm」來略過算力。畫面上的 FREE · OPEN SOURCE 印章對部分項目只說對一半。這是另一組概念動畫彙整，與 SEQ 0141 的 10 個設計 repo 並列，不是同一則的更新。畫面頂列寫 418K GITHUB STARS COMBINED，是各卡畫面星數相加後四捨五入的快照（逐項相加約 418.6k），不是即時總和。查證 2026-11-16 約 08:25 台北時間（GitHub API）合計 421,958。各項畫面／查證如下：① [anime.js](https://github.com/juliangarnier/anime)（Motion）74k／74,769，MIT；② [react-spring](https://github.com/pmndrs/react-spring)（Motion）29.3k／29,302，MIT；③ [PixiJS](https://github.com/pixijs/pixijs)（Motion）48.7k／48,741，MIT；④ [p5.js](https://github.com/processing/p5.js)（Motion）24k／24,362，LGPL-2.1，不是 MIT；⑤ [matter-js](https://github.com/liabru/matter-js)（Physics）18.4k／18,640，MIT；⑥ [D3](https://github.com/d3/d3)（Data）113.8k／113,934，ISC；⑦ [OpenToonz](https://github.com/opentoonz/opentoonz)（2D）7.9k／8,255，BSD-3-Clause（源於 Studio Ghibli 的 Toonz，由 DWANGO 開源；GitHub 的 SPDX 常顯示 NOASSERTION，因為授權檔還有附加說明）；⑧ [Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2)（3D）15.2k／15,429，騰訊混元社群授權，在歐盟、英國、韓國不可用，且需要 GPU；⑨ [TRELLIS](https://github.com/microsoft/TRELLIS)（3D）14.1k／14,285，MIT，仍需要 GPU；⑩ [LTX-2](https://github.com/Lightricks/LTX-2)（AI video）9.8k／10,253，程式 Apache-2.0，權重另有社群授權；說明文寫 up to 4K，準備查證解析度為 3840×2176；⑪ [LivePortrait](https://github.com/KlingAIResearch/LivePortrait)（AI video）19.3k／19,493，倉庫現在在 KlingAIResearch，舊路徑 KwaiVGI 會轉址；程式是 MIT，InsightFace 相關權重是非商業條款；⑫ [RIFE](https://github.com/hzwer/ECCV2022-RIFE)（AI video）5.6k／5,699，MIT；⑬ MusicGen，倉庫為 [audiocraft](https://github.com/facebookresearch/audiocraft)（Sound）23.8k／23,879，函式庫 MIT，模型權重條款需另查；⑭ [Tone.js](https://github.com/Tonejs/Tone.js)（Sound）14.7k／14,917，MIT。SkillSpector 掃描未做：這些是大型既有函式庫或生成模型，不是 skill／MCP 包。互動重現：https://wiki.singularityengine.dev/demos/motion-studio-repos/ （可切 Helix／Stack／Grid，並篩選 14 張卡片；這不是產品，也不會連網或執行生成）。配樂：有配樂、無旁白，曲名未標。GIF：1.2–4.5 Helix 的 anime.js 卡、13.0–16.5 Stack 的 TRELLIS 3D 檢視、27.8–31.6 片尾 14 張 Grid（已裁掉底部 Follow 橫幅；https://wiki.singularityengine.dev/assets/gifs/v95-motion-studio-repos.gif）。

互動 Demo：[motion-studio-repos](https://wiki.singularityengine.dev/demos/motion-studio-repos/)

![Helix 的 anime.js 卡、Stack 的 TRELLIS 3D 檢視，與片尾 14 張 Grid；已裁掉底部 Follow 橫幅](../assets/gifs/v95-motion-studio-repos.gif)

### 0163　Aifocus：NVIDIA 與大連理工的 NeDO 神經變形求解器（scottstts/NeDO-Web-Sim）

Aifocus 的約 48 秒 Reel，畫面是社群 NeDO Web Sim 的布料與軟體示範。官方求解器是 NVIDIA 與大連理工大學的 NeDO。訓練資料 15 款單層衣物與 56 組人體動作、約 11 萬參數對得上。論文與專案頁寫訓練 98 分鐘；官方 README 把釋出的 checkpoint 更正為 48 分 47 秒。「快上百倍」是說明文的簡化。大一微積分與 iPhone 16 瀏覽器實測未驗證。片尾只是 Follow，不標 ⚠️。來源：影片 119。

![zhojyu/nedo 的 GitHub 預覽](https://opengraph.githubassets.com/1/zhojyu/nedo)

![scottstts/NeDO-Web-Sim 的 GitHub 預覽](https://opengraph.githubassets.com/1/scottstts/NeDO-Web-Sim)

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 畫面講解・可信度中（訓練資料與約 11 萬參數對得上；論文／專案頁寫 98 分鐘，README 把釋出 checkpoint 更正為 48 分 47 秒；「快上百倍」是簡化；大一微積分與 iPhone 16 未驗證） | 1,449（[zhojyu/nedo](https://github.com/zhojyu/nedo)，2026-12-09）；67（[scottstts/NeDO-Web-Sim](https://github.com/scottstts/NeDO-Web-Sim)，2026-12-09） | [影片 119](https://www.facebook.com/reel/2992795477779743) |

Aifocus 上傳的約 48.0 秒直式 Facebook Reel（1080×1350、30 fps；info.json 的 timestamp 為 1796728547，即 2026-12-08 11:15:47 UTC、2026-12-08 19:15:47 Asia/Taipei；upload_date 欄為 20261208）。Brian 在對話傳來 [這則 Reel](https://www.facebook.com/reel/2992795477779743)，沒有經 LINE。音軌接近靜音（ebur128 積分響度 −70.0 LUFS，true peak −100.4 dBFS）。

畫面上下是固定字卡：動漫主角唔再怕衫袖「穿崩」、NVIDIA 研超輕量物理引擎、手機開網頁都玩到電影級特效。底部註明影片來源：開發者Scott X帳戶（@scottstts），以及有開發者打包成「即插即用」網頁組件。中段是人台上的條紋上衣布料模擬，右側有材質、風力、Jolt、Reset、Pause；後段是托盤上的軟體甜點被按壓。開頭與結尾是 NeDO Web Sim 落地頁「Cloth and gel, solved on the GPU.」，卡片為 Atelier Nocturne 與 Gelée。沒有留言換連結的片尾卡。結尾說明文請 Follow @aifocus.io，屬一般追蹤，不是留言換連結，故不標 ⚠️。

說明文稱 NVIDIA 與大連理工大學發布物理求解器 NeDO，試玩網站 [zhoujingyu.com/nedo](https://zhoujingyu.com/nedo/?fullscreen)。又稱系統小、比主流技術快上百倍，手機瀏覽器就能拉扯虛擬布料；社群推出即插即用的 NeDO-Web-Sim。訓練採無監督，一張 RTX 4090、98 分鐘，訓練教材僅 15 款簡單單層衣物及 56 組人體動作。泛化例子包括機械臂摺 T 恤、汽水罐被壓扁、玻璃杯碎裂、揉皺的茶壺還原。稱它只接收梯度；開發者用大學一年級程度的基本微積分就能加入新作用力。神經網絡約 11 萬參數。團隊成員實測 iPhone 16 瀏覽器。社群開發者 Scott（scottstts）的 NeDO-Web-Sim 支援 Three.js、WebGPU 與 WebGL，內置絲綢、棉、牛仔布、啫喱、橡膠；蘋果 M5 測試軟球場景約每秒 100 格。

查證（2026-12-09 台北時間）：

- 項目頁 [Neural Deformable Optimizer (NeDO)](https://zhoujingyu.com/nedo/)：作者 Jingyu Zhou、Chenyang Zhou、Junjie Cao（大連理工大學）；Miles Macklin、Anka He Chen（NVIDIA）。項目頁寫 2026 年 12 月 6 日發布。論文 [nedo.pdf](https://zhoujingyu.com/nedo.pdf)。
- 官方庫 [zhojyu/nedo](https://github.com/zhojyu/nedo)：1,449 星、146 個 fork，Apache-2.0，未封存。
- 社群庫 [scottstts/NeDO-Web-Sim](https://github.com/scottstts/NeDO-Web-Sim)：67 星、5 個 fork，Apache-2.0。

訓練資料：項目頁與論文寫 15 garment assets and 56 human motion sequences，fully unsupervised。與說明文相符。

訓練時間要分開記。項目頁與論文寫訓練 98 分鐘、單張 NVIDIA RTX 4090。官方 README 對釋出的 pretrained checkpoint（`checkpoints/2026-12-05.pt`）寫 taking ~~98 minutes~~ **48 minutes and 47 seconds** on a single NVIDIA RTX 4090，並另寫測試中訓練 takes 48 minutes。說明文的 98 分鐘對得上論文與項目頁，不是 README 更正後的 checkpoint 時間。

速度：「快上百倍／一百倍」是說明文簡化，不是論文的單一 100×。論文寫相同 wall-clock 下殘差比 VBD 低兩個數量級、比 Newton 低四個數量級；同一個 time step 上比 VBD 快數倍（several times faster than VBD），比 GIPC 快兩個數量級。

參數：項目頁與論文寫 around 110K。NeDO-Web-Sim README 寫內附權重 `nedo-2026-12-05`、113,574 parameters、Apache-2.0。「約 11 萬」成立。

梯度：論文寫網絡讀取目前位能梯度與一小段先前梯度／更新的歷史。說明文「只接收梯度」方向相符。

大一微積分就能加入新作用力：在已搜的論文與項目頁文字中沒有找到，標為未驗證。

iPhone 16 瀏覽器：論文與項目頁沒有找到這句。項目頁引用社群 Snapchat Lens 軟體示範寫「30 fps on a phone」，那不是 iPhone 16 實測，標為未驗證。

Web Sim：安裝寫 `npm install nedo-web-sim`。支援 Three.js 的 WebGPURenderer 與 WebGLRenderer。布料預設 silk／cotton／denim，軟體預設 jelly／rubber。效能表測試環境 Apple M5、Chrome 158。Squishy Ball 的 Effective 60 Hz FPS：fp32 為 114.7，f16 為 134.5。說明文「約 100 格」量級接近，但不是表上那一格的精確數字。

兩個倉庫都沒有 SKILL.md，不是 skill 包。SkillSpector 2.12.0 以 `scan --no-llm` 掃不含大型權重的稀疏原始碼（2026-12-09 台北時間）：

- [zhojyu/nedo](https://github.com/zhojyu/nedo)：risk score 33、severity MEDIUM、recommendation CAUTION；issues 11（MEDIUM 4、LOW 7）。MEDIUM 為 `prepare_data.py` 的 `pickle.load`（AST10）與 `render.py` 以 subprocess 呼叫 ffmpeg（AST4）。LOW 含 getattr（AST7）與 pyproject 相依套件列記（SC4）。覆蓋率 98.4%（62 個完整、1 個部分，共 63）。
- [scottstts/NeDO-Web-Sim](https://github.com/scottstts/NeDO-Web-Sim)：risk score 16、severity LOW、recommendation CAUTION；issues 13（MEDIUM 2、LOW 11）。兩則 MEDIUM 是 AE4（可疑的 Unicode 正規化或混用文字），檔案是 `docs/design.md` 與 `src/core/types.ts`，內容是數學與框線符號。LOW 是 package.json 相依套件列記（SC1）。覆蓋率 86.4%（95 個完整、15 個部分，共 110）。

以上是規則與模式命中，不是已確認的漏洞或惡意程式證明。

互動重現：[nedo-web-sim-facts](https://wiki.singularityengine.dev/demos/nedo-web-sim-facts/)（查核卡，對照說明文、論文／項目頁／README 的訓練時間，以及兩個公開倉庫；不會代為安裝）。配樂：音軌接近靜音，沒有可辨識的旁白或曲名。GIF：約 6、14 秒的人台布料，以及約 33、38 秒的 Gelée 軟體托盤。

![人台布料與 Gelée 軟體托盤](../assets/gifs/v108-nedo-web-sim.gif)

### 0169　⚠️ [Do Agenticly：Claude 用純 Python 分八層在 Blender 蓋出雨夜霓虹巷（⚠️ 留言「SYSTEM」換八層指南；未找到公開來源）](https://www.facebook.com/reel/1466015249062188) ⚠️

Do Agenticly 的約 29.6 秒 Reel，展示 Claude 在 Blender 裡用純 Python 分八層蓋出一條雨夜霓虹小巷：blockout、model、color、texture、materials、neon、rain、air。畫面逐層顯示對應的腳本檔名與統計，例如 804K 個三角形、97 條霓虹管、11,000 顆雨滴，並寫明 0 張圖片貼圖。說明文要留言「SYSTEM」才給八層指南與四個提示，屬引流；沒有找到公開來源，本則只能依畫面與說明文記錄。來源：影片 125。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・畫面講解・可信度中（八層名稱與各層統計畫面對得上說明文；2,443 行、四個提示與指南內容無法查證；沒有公開來源） | — | ⚠️ [影片 125](https://www.facebook.com/reel/1466015249062188) ⚠️ |

Do Agenticly 上傳的約 29.6 秒直式 Facebook 影片（1080×1920、30 fps、AV1；info.json 的 timestamp 為 1796883552，即 2026-12-10 06:19:12 UTC、2026-12-10 14:19:12 Asia/Taipei；upload_date 欄為 20261210）。Brian 在對話傳來 [這則 Reel](https://www.facebook.com/reel/1466015249062188)，沒有經 LINE。有聲音（積分響度 −14.1 LUFS，LRA 4.4 LU），曲名未標，未另做逐字聽寫。

說明文：Comment SYSTEM and we’ll send you the 8-layer system that built this. 並寫 Claude built this rain-soaked neon alley in Blender, layer by layer, from pure Python: blockout, model, color, texture, materials, neon, rain, air. 2,443 lines of code. 0 image textures. No scans, no downloaded models, no AI video. The guide has the 8 layers, the 4 prompts we used, and the checks that caught our mistakes before the render. 片尾畫面有 Comment SYSTEM 字卡。這是留言關鍵字換指南，屬引流，故標 ⚠️。本則搜尋公開網頁與 Facebook，沒有找到這份指南的公開頁或倉庫，所以不能直接連到來源。

畫面：開頭是完成後的雨夜霓虹巷，頂端標 Claude + Blender。接著進度條 01/08 到 08/08，逐層顯示腳本檔名與統計，字樣打字出現：

- 1 Blockout：alley_plan.py，72 blocks、a 63 m alley。
- 2 Model：alley_build.py，804K triangles、354 windows。
- 3 Color：alley_color.py，61 materials、88 colours。
- 4 Texture：alley_tex.py，21 patterns、0 image textures。
- 5 Materials：alley_mat.py，5,182 shader nodes。
- 6 Neon：alley_light.py，97 neon tubes、178 lights。
- 7 Rain：alley_rain.py，11,000 raindrops、wet asphalt。
- 8 Air：alley_air.py，volumetric haze、steam。

片尾字卡寫 no scans · no downloaded textures · no AI video，並疊上 Comment SYSTEM。

查證（2026-12-11 台北時間，只依畫面與公開網頁搜尋；沒有取得指南或腳本，未重跑）：

- 八層與順序：說明文列 blockout、model、color、texture、materials、neon、rain、air，與畫面 1 到 8 的標籤與順序一致。對得上。
- 各層統計：上列數字取自畫面字幕，與說明文的 0 image textures 一致（alley_tex.py 一行也寫 0 image textures）。這是片中顯示的數字，不是獨立量測。
- 2,443 行程式：說明文宣稱。畫面各行沒有行數，也沒有取得腳本，無法加總或驗證。
- 純 Python、沒有掃描、沒有下載模型、沒有 AI 影片：說明文與片尾字卡的宣稱。畫面是 Blender 風格的算圖，沒有找到可佐證的檔案或過程，所以無法證實。
- 四個提示與「抓出錯誤的檢查」：只在說明文提到，沒有看到內容。
- 指南的公開來源：搜尋「Do Agenticly」與關鍵字後沒有找到公開頁、倉庫或下載連結。不是倉庫，所以沒有跑 SkillSpector。

相近但不同的條目：SEQ 0104（Higgsfield＋Fable 5.2 的射擊遊戲模型）與 SEQ 0127（Fable 5.2 寫程式蓋渋谷），題材相近，來源與內容不同，不合併。

互動重現：[blender-neon-alley-layers-facts](https://wiki.singularityengine.dev/demos/blender-neon-alley-layers-facts/)（八層查核卡，只列畫面統計與查證狀態；不會算圖，也不會代為留言）。GIF：約 4 秒 blockout、約 9 秒 color、約 17 秒 neon、約 24 秒 air；已略過片尾留言 SYSTEM 卡。token 用量未提供。

![blockout、color、neon 與 air 四層的畫面](../assets/gifs/v114-blender-neon-alley-layers.gif)

### 0188　[Lê Quốc Nghĩa：Opus 5.6 3D Studio 的 12 個寫實 3D repo（原作者 Alex @de1lymoon）](https://www.facebook.com/reel/3003842646638885)

Lê Quốc Nghĩa 轉貼的 30 秒 Facebook Reel，原作者是 X 上的 Alex（@de1lymoon）。影片以「Opus 5.6 3D Studio」概念介面展示 6 個場景，並把 12 個 3D repo 分成 MODEL、WORLD、MATERIAL、RENDER 四層。越南文說明文整理各工具用途、硬體與授權限制，以及挑選方式。12 個 repo 的連結直接附在 X 原帖；說明文只寫範例提示和連結在留言，沒有要求留言關鍵字才給，不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 轉貼・概念動畫・可信度高（12 個 repo 都存在，功能、TRELLIS 硬體需求與兩項授權限制都對得上 README／LICENSE；六個場景是示範畫面，實際製作過程未驗證） | 見下方各 repo | [影片 144](https://www.facebook.com/reel/3003842646638885)・原始來源 [Alex（@de1lymoon）](https://x.com/de1lymoon/status/2136946797524169040) |

Lê Quốc Nghĩa 上傳的 30 秒 Facebook [影片 144](https://www.facebook.com/reel/3003842646638885)（1080×1350、30 fps、AV1），發布時間 2026-12-29 11:15（台北時間）；下載時 yt-dlp 記錄 13,658 次觀看。Brian 在 2026-12-30 09:38（台北時間）直接在對話傳來，沒有經 LINE。原始來源是 [Alex（@de1lymoon）的 X 貼文](https://x.com/de1lymoon/status/2136946797524169040)，發布於 2026-12-27 06:06（台北時間）。畫面上方與底部都署名 @dellymoon，底部寫「links in the post」；比對兩邊影片，五個時間點的畫面幾乎相同。配樂：有聲音，faster-whisper 沒有辨識出正常旁白，曲名未標。這不是演講。

畫面（每個場景約 5 秒）：

- 0–5 秒，Ridge Line：單車沿著綠色山脊下坡，提示是 build a bike descent on a grass ridge above sea cliffs。
- 5–10 秒，Thin Air：無人機飛越雪山，畫面字幕寫 Now the drone. Cold battery, thin air. 52 minutes, if you're gentle.
- 10–15 秒，Cathedral of Light：有彩繪玻璃的教堂，陽光透進來，提示是 build a stained glass cathedral, sun rays, wet stone。
- 15–20 秒，Forest Rally：在潮濕森林裡騎拉力賽越野車的第一人稱畫面。
- 20–25 秒，Mountain Mesh：先顯示山的線框，再顯示照片般的俯視地形。
- 25–30 秒，Giant Steps：一雙巨大的腳走過城市，揚起塵土；最後顯示 RENDERED 與 12/12 repos。

畫面下方的分層：01 MODEL 是 blender-mcp、TRELLIS、Hunyuan3D-2；02 WORLD 是 infinigen、nerfstudio、gaussian-splatting；03 MATERIAL 是 MaterialX、three-geospatial、filament；04 RENDER 是 three-gpu-pathtracer、mitsuba3、oidn。

12 個 repo 的公開連結（2026-12-30 台北時間，GitHub 頁面的星數與各倉庫的授權檔）：

| 分層 | Repo | 功能 | 授權 | 星數 | 注意事項 |
| --- | --- | --- | --- | --- | --- |
| MODEL | [Blender MCP](https://github.com/ahujasid/mcp-for-blender)（ahujasid/mcp-for-blender） | 用 AI 控制 Blender | GPL-3.0-or-later | 42,440 | 已由 ahujasid/blender-mcp 改名；2.3.4（含）以前的版本是 MIT。第三方整合，不是 Blender 官方專案。 |
| MODEL | [TRELLIS](https://github.com/microsoft/TRELLIS)（microsoft/TRELLIS） | 從文字或單張圖片生成 3D 模型 | MIT | 14,750 | 原版需要至少 16 GB 記憶體的 NVIDIA GPU；官方只在 Linux 上測試過。 |
| MODEL | [Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2)（Tencent-Hunyuan/Hunyuan3D-2） | 從圖片生成有貼圖的 3D 網格 | Tencent Hunyuan 3D 2.0 Community License Agreement | 16,239 | 自訂授權，不適用於歐盟、英國與南韓。 |
| WORLD | [Infinigen](https://github.com/princeton-vl/infinigen)（princeton-vl/infinigen） | 程序化生成自然場景 | BSD-3-Clause | 7,861 | 說明文建議只在做自然場景影片時使用。 |
| WORLD | [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio)（nerfstudio-project/nerfstudio） | 從實拍影像重建 3D 場景（NeRF） | Apache-2.0 | 12,426 | 需要實拍素材，不是從文字憑空生成。 |
| WORLD | [Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting)（graphdeco-inria/gaussian-splatting） | 即時觀看重建的真實場景 | Gaussian-Splatting License | 24,851 | 原版限非商業使用，商用前要另看授權。 |
| MATERIAL | [MaterialX](https://github.com/AcademySoftwareFoundation/MaterialX)（AcademySoftwareFoundation/MaterialX） | 跨 3D 軟體與算圖器交換的材質標準 | Apache-2.0 | 2,365 | 是材質描述與交換標準，本身不是算圖器。 |
| MATERIAL | [Three Geospatial](https://github.com/takram-design-engineering/three-geospatial)（takram-design-engineering/three-geospatial） | Three.js 的天空、體積雲與大氣 | MIT | 1,882 | README 把 atmosphere、clouds 標為 Beta，core 標為 Alpha。 |
| MATERIAL | [Filament](https://github.com/google/filament)（google/filament） | 即時物理渲染引擎 | Apache-2.0 | 21,466 | 影片列在材質層；說明文歸在燈光與算圖，並建議做網頁 3D 時參考。 |
| RENDER | [Three GPU Pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)（gkjohnson/three-gpu-pathtracer） | 在瀏覽器中用 three.js 做路徑追蹤 | MIT | 2,252 | README 提醒 WebGPU 路徑追蹤仍不穩定。 |
| RENDER | [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3)（mitsuba-renderer/mitsuba3） | 精確的光照模擬算圖器 | BSD-3-Clause | 3,126 | 與即時算圖的 Filament 用途不同。 |
| RENDER | [Open Image Denoise](https://github.com/RenderKit/oidn)（RenderKit/oidn） | 去除算圖噪點 | Apache-2.0 | 2,280 | Intel 的降噪函式庫，只處理算圖結果的噪點。 |

查證（2026-12-30 台北時間）：

- 12 個公開 repo：已查證。Alex 原帖附的 12 個連結都能開到對應的 GitHub 倉庫，各倉庫的功能說明與越南文說明文大致一致。Blender MCP 的原網址會轉到改名後的 ahujasid/mcp-for-blender。不過不是 12 個都能自由商用：Gaussian Splatting 限非商業使用，Hunyuan3D-2 用的是有地區限制的自訂授權，不能把整個清單當成無限制的開源工具。
- TRELLIS 原版需要 16 GB 以上的 NVIDIA 顯示卡，建議用 Linux：已查證。README 寫程式目前只在 Linux 測試，Windows 設定未完整測試；需要至少 16GB 記憶體的 NVIDIA GPU。
- Gaussian Splatting 原版不能商用：已查證。graphdeco-inria/gaussian-splatting 的 LICENSE.md 寫軟體用於非商業用途，使用者不得將軟體用於商業目的。這指的是原始倉庫，不是 Gaussian Splatting 這項技術本身。
- Hunyuan3D-2 授權排除歐盟、英國與南韓：已查證。LICENSE 開頭寫明不適用於 European Union、United Kingdom and South Korea。
- AI 3D 場景像塑膠，通常缺材質、燈光，以及讓 AI 自己檢查算圖的步驟：部分對得上。這是上傳者的看法。12 個 repo 涵蓋材質、燈光與算圖，但沒有任何一個專門讓 AI 檢查自己的算圖；畫面也沒有展示 AI 檢查並修正的過程。
- 起步建議：兩個來源說法不同。Alex 的 X 原帖寫「start with 3: Blender MCP, TRELLIS, Infinigen」，建議從這三個開始，也可把整份清單交給 Opus 5.6。越南文說明文則說不要 12 個全裝，新手從 Blender MCP 開始，有強顯示卡再加 TRELLIS，做自然場景影片才需要 Infinigen，做網頁 3D 可看 Filament 或 Three GPU Pathtracer。兩者都是建議，不是客觀規定。
- 六個場景：已查證。畫面依序是單車下坡、雪山無人機、彩繪玻璃教堂、森林拉力賽、地形網格與城市裡的巨人，和說明文描述一致。說明文自己也說這些是示意 demo，不要期待裝好就得到一樣的結果。影片沒有提供製作檔案，無法驗證這些場景是用 Claude Opus 5.6 和這 12 個 repo 做出來的；畫面上的取樣數與進度應視為介面動畫。
- 連結位置：說明文最後寫「Đề mẫu và đủ 12 link ở bình luận.」，意思是範例提示和全部 12 個連結在留言。它沒有要求觀看者留言特定關鍵字，所以不標 ⚠️。這次沒有取得 Facebook 留言內容，範例提示未核到；12 個 repo 的公開連結可直接從 X 原帖取得。

SkillSpector 2.12.0 以 scan --no-llm 掃描 12 個倉庫（不含 .git，2026-12-30 台北時間）：下面只是規則與模式命中，沒有逐筆人工確認，不能據此認定倉庫有惡意或安全。每個完成的掃描都回報為部分完成，有些檔案沒有完整分析。這些都是完整的程式庫，不是單一 skill 包。

| Repo | Commit | SkillSpector 結果 |
| --- | --- | --- |
| Blender MCP | b4b723b | risk 100, CRITICAL, DO_NOT_INSTALL; 527 筆（CRITICAL 89、HIGH 76、MEDIUM 295、LOW 67） |
| TRELLIS | 193e050 | risk 100, CRITICAL, DO_NOT_INSTALL; 87 筆（CRITICAL 0、HIGH 35、MEDIUM 18、LOW 34） |
| Hunyuan3D-2 | f8db630 | risk 100, CRITICAL, DO_NOT_INSTALL; 165 筆（CRITICAL 0、HIGH 143、MEDIUM 14、LOW 8） |
| Infinigen | 3a33ea7 | risk 100, CRITICAL, DO_NOT_INSTALL; 1398 筆（CRITICAL 1、HIGH 1322、MEDIUM 47、LOW 28） |
| Nerfstudio | 50e0e3c | SkillSpector：掃描未完成 |
| Gaussian Splatting | 54c035f | risk 100, CRITICAL, DO_NOT_INSTALL; 29 筆（CRITICAL 0、HIGH 27、MEDIUM 1、LOW 1） |
| MaterialX | 174e43a | SkillSpector：掃描未完成 |
| Three Geospatial | b012ad0 | risk 100, CRITICAL, DO_NOT_INSTALL; 369 筆（CRITICAL 2、HIGH 24、MEDIUM 227、LOW 116） |
| Filament | 4ba9a347 | SkillSpector：掃描未完成 |
| Three GPU Pathtracer | f94c27e | risk 100, CRITICAL, DO_NOT_INSTALL; 45 筆（CRITICAL 1、HIGH 7、MEDIUM 5、LOW 32） |
| Mitsuba 3 | a000d03 | risk 100, CRITICAL, DO_NOT_INSTALL; 84 筆（CRITICAL 0、HIGH 14、MEDIUM 35、LOW 35） |
| Open Image Denoise | 6602ee2 | risk 100, CRITICAL, DO_NOT_INSTALL; 87 筆（CRITICAL 0、HIGH 18、MEDIUM 39、LOW 30） |

相近條目：SEQ 0145「Altair AI：14 個免費 repo 組成動態影像工作室（概念動畫）」同樣用概念介面把多個 repo 分層展示，畫面也出現過 TRELLIS，但來源與內容不同，不合併。

互動重現：[opus56-3d-studio-12-repos-facts](https://wiki.singularityengine.dev/demos/opus56-3d-studio-12-repos-facts/)（四層查核卡，可依 MODEL、WORLD、MATERIAL、RENDER 篩選 12 個 repo，查看授權與注意事項；不會安裝工具或算圖）。GIF：約 3.5、8.5、13.5、18.5、22、28.5 秒，各取一個場景；影片沒有片尾引流字卡。token 用量未提供。

![Opus 5.6 3D Studio 的六個場景與四層 repo 示意](../assets/gifs/v133-opus56-3d-studio-12-repos.gif)

### 0189　[Chetan Ankola：Thunder Passage 暴風海面預告（Three.js WebGPU、GPT 6.3 Astra）](https://3ditions.com/notify/thunder-passage/)

Chetan Ankola 的 9 秒方形 Facebook 影片，展示遊戲 Thunder Passage 中一艘船在暴風海面航行、穿過海崖並遇到閃電。說明文標示 Threejs WebGPU 與 GPT 6.3 Astra，宣稱遊戲會比 DREDGE 更好，並直接附上加入願望清單的網址。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 遊戲預告・可信度中（官方頁面確認 Three.js WebGPU 與相同的預告畫面；使用 GPT 6.3 Astra 是作者自述；FPS 與「比 DREDGE 更好」的說法尚未能驗證） | 不適用（沒有連結倉庫） | [影片 145](https://www.facebook.com/reel/1019526201239514)・[官方頁面](https://3ditions.com/notify/thunder-passage/) |

Chetan Ankola 上傳的 9 秒方形 Facebook [影片 145](https://www.facebook.com/reel/1019526201239514)（1440×1440、30 fps、AV1），發布時間 2026-12-24 16:10（台北時間）；下載時記錄 443,846 次觀看。Brian 在 2026-12-30 15:18（台北時間）直接在對話傳來。[官方 Thunder Passage 頁面](https://3ditions.com/notify/thunder-passage/) 的結構化資料把 Chetan Ankola 列為創作者，頁面上的預告片與這支影片畫面相同，所以這是作者本人發布的影片，沒有找到更早的第三方原帖。配樂：有聲音，faster-whisper 沒有辨識出旁白，曲名未標。

畫面：

- 約 0–2 秒：船在陰暗多雲的海面上前進，船頭燈光掃過浪面，接著穿過陡峭的海崖之間。
- 約 3–5 秒：浪花濺起，海上有綠色標記，畫面中可見滑鼠游標。
- 約 6 秒：一道閃電打向船旁的海面。
- 約 7–9 秒：船繼續在大浪中航行；片尾沒有字卡。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 使用 Three.js WebGPU | 已查證 | 官方頁面寫明 Thunder Passage 以 Three.js WebGPU 結合 FFT 海洋、浪花、閃電與電影式鏡頭；頁面上的預告片與 Facebook 影片內容一致。 |
| 使用 GPT 6.3 Astra | 作者自述 | 官方頁面沒有提到模型。作者在 [2026-12-30 04:47（台北時間）的 X 貼文](https://x.com/chetanankola/status/2138014044674273380) 與 [2026-12-27 10:06 的 X 貼文](https://x.com/chetanankola/status/2137007145292050566) 也說用了 GPT 6.3 Astra，後者另提到 Fable 5.2。本次沒有取得遊戲原始碼，無法獨立確認。 |
| 畫質很高時仍有極佳的 FPS | 無法驗證 | 影片本身是 30 fps 的檔案，畫面沒有 FPS 計數器，也沒有硬體資訊。官方頁面寫可玩的 demo 即將推出，因此無法實測。 |
| 會比 DREDGE 更好、體驗前所未見 | 無法驗證 | 這是作者對未完成遊戲的宣傳性預測，影片只有海面場景，沒有顯示完整玩法。 |
| 可從 thunder.3ditions.com 加入願望清單 | 已查證 | 該網址會轉到 [3ditions 的 Thunder Passage 頁面](https://3ditions.com/notify/thunder-passage/)，目前開放願望清單，並寫明可玩 demo 即將推出。頁面把遊戲描述為用船與潛水艇在暴風海面上下打撈反應爐核心；列出的內容包含可直接執行與託管的完整瀏覽器體驗、可編輯的 Three.js 原始碼、建置提示與筆記，以及一份商業專案授權，不是公開的開源倉庫。 |

這支影片與說明文沒有要求留言特定關鍵字才提供連結，不標 ⚠️。

SkillSpector：沒有執行。遊戲原始碼沒有公開在 GitHub，本則沒有連結 GitHub 倉庫。

相近條目：SEQ 0190 是同一作者三天後發布的 Thunder Passage 玩法介紹，畫面不同，兩則互相參照。SEQ 0153「AI郵報：Noniv 的 Abyssal Garden」同樣是瀏覽器 WebGPU 水景，但那是開源的單一 HTML 水下世界。SEQ 0188 介紹了多個寫實 3D 工具。

互動重現：[thunder-passage-storm-preview-facts](https://wiki.singularityengine.dev/demos/thunder-passage-storm-preview-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原遊戲或下載資料）。GIF：約 0.5、1.5、4.5、6.5、8.5 秒，共 5 格。token 用量未提供。

![Chetan Ankola：Thunder Passage 暴風海面預告（Three.js WebGPU、GPT 6.3 Astra）](../assets/gifs/v134-thunder-passage-storm-sea.gif)

### 0190　[Chetan Ankola：Thunder Passage 開放世界海洋遊戲，涵蓋海面與水下探索（即將登上 Mac）](https://3ditions.com/notify/thunder-passage/)

Chetan Ankola 的約 25 秒 Facebook 影片，介紹即將登上 Mac 的開放世界海洋遊戲 Thunder Passage，前段是在暴風海面駕船，後段潛入黑暗的水下。說明文提到尋找反應爐核心、升級船隻、解鎖潛水艇，並直接附上願望清單網址。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 遊戲預告・可信度中高（水面與水下、反應爐核心、即將推出對得上畫面與官方頁面；M4 Mac mini 上運行順暢屬作者自述） | 不適用（沒有連結倉庫） | [影片 146](https://www.facebook.com/reel/4535219856700989)・[官方頁面](https://3ditions.com/notify/thunder-passage/) |

Chetan Ankola 上傳的約 25.0 秒 Facebook [影片 146](https://www.facebook.com/reel/4535219856700989)（1772×1440、30 fps、AV1），發布時間 2026-12-27 07:56（台北時間）；下載時記錄 65,333 次觀看。Brian 在 2026-12-30 15:19（台北時間）直接在對話傳來。畫面右下角有 3ditions 標誌、@chetanankola 與 thunder.3ditions.com，官方頁面也列 Chetan Ankola 為創作者，因此是作者本人的作品；沒有找到同一段影片的更早貼文。配樂：faster-whisper 只辨識到音樂，沒有旁白，曲名未標。

畫面：

- 開頭到約 10 秒：一艘後方有紅色推進器光的船在夜間或陰暗的暴風海面快速前進，經過巨大海崖，附近有綠色標記。
- 約 10–18 秒：鏡頭移向海崖下翻湧的浪，之後出現水下的紅色發光物體。
- 約 19–25 秒：進入黑暗的水下，畫面出現發光的潛航器與上升的氣泡。片尾仍是水下畫面，沒有結束字卡。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 即將登上 Mac 的開放世界海洋遊戲 | 已查證 | [官方頁面](https://3ditions.com/notify/thunder-passage/) 標示 Thunder Passage 為即將推出的遊戲，分享圖片的替代文字稱它為 3ditions 上的 Mac 遊戲。可玩 demo 尚未推出。開放世界的範圍無法從這支影片確認。 |
| 在水面上下尋找反應爐核心 | 大致相符 | 官方頁面寫玩家用船與潛水艇，在暴風海面上下打撈反應爐核心。影片有海面與水下畫面，但沒有展示收集核心的操作。 |
| 升級船隻、解鎖潛水艇、接任務或自由漂流 | 部分相符 | 影片後段可見潛航器，官方介紹也提到潛水艇；升級系統、任務與自由探索只出現在說明文。 |
| 在 M4 Mac mini 上運行非常順暢 | 作者自述 | 這支影片沒有 FPS 計數器。作者在 [較晚的 X 貼文](https://x.com/chetanankola/status/2138014044674273380) 說另一段影片是用 M4 Pro Mac mini 搭配 27 吋 Retina 螢幕拍攝，也說不少人不相信這是真的；他估計完整發行還要 2–4 週，遊戲長度約 4 小時，或可能更快。這些都無法實測。 |

這支影片與說明文沒有要求留言特定關鍵字才提供連結，不標 ⚠️。

SkillSpector：沒有執行。遊戲原始碼沒有公開在 GitHub，本則沒有連結 GitHub 倉庫。

相近條目：SEQ 0189 是同一作者、同一款 Thunder Passage 在 2026-12-24 發布的 9 秒海面預告，強調技術與畫質；本則是不同日期、不同畫面的玩法介紹，所以另立條目並互相參照。

互動重現：[thunder-passage-surface-underwater-facts](https://wiki.singularityengine.dev/demos/thunder-passage-surface-underwater-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原遊戲或下載資料）。GIF：約 1、5、8.4、15、19、23 秒，共 6 格。token 用量未提供。

![Chetan Ankola：Thunder Passage 開放世界海洋遊戲，涵蓋海面與水下探索（即將登上 Mac）](../assets/gifs/v135-thunder-passage-boat-submarine.gif)

### 0191　[10xboost AndyLin：NVIDIA SimReady Assets，3,285 個含物理屬性的 OpenUSD 3D 模型](https://huggingface.co/datasets/nvidia/simready-assets)

10xboost AndyLin 的約 2 分 25 秒直式解說影片，介紹 NVIDIA 在 Hugging Face 公開的 SimReady Assets：3,285 個 OpenUSD 3D 模型，含物理與語意資料，核心資料集採 CC BY 4.0 授權。說明文直接附上原始貼文、官方資料集與搜尋工具。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 資料集解說・可信度高（模型總數、分類數量、台灣炭火爐的物理與語意資料、蛋糕大小與授權都對得上官方資料集；總容量 506 GB 未重新計算） | 不適用（沒有連結倉庫） | [影片 147](https://www.facebook.com/reel/3383394145381873)・[Hugging Face 資料集](https://huggingface.co/datasets/nvidia/simready-assets) |

10xboost AndyLin 上傳的約 145.5 秒直式 Facebook [影片 147](https://www.facebook.com/reel/3383394145381873)（1080×1920、24 fps、AV1），發布時間 2026-12-29 18:00（台北時間）；下載時記錄 7,339 次觀看。Brian 在 2026-12-30 15:19（台北時間）直接在對話傳來。說明文註明畫面取自原始貼文、Hugging Face 資料集與輝達官方文件。原始貼文是 [夏木GROW（@Tanghulu188）的 X 貼文](https://x.com/Tanghulu188/status/2137394357275676761)，發布於 2026-12-28 11:45（台北時間）。配樂：未標曲名，以中文旁白為主，搭配字卡。

畫面：

- 開頭：顯示 @Tanghulu188 的原始貼文與 4,389 次收藏。
- 01：介紹 3,285 個 OpenUSD 模型，展示台灣炭火爐等模型與累計下載數。
- 02：展示台灣炭火爐的物理數值，並顯示較早的 @byteonai 貼文。
- 03：展示 SimReady Central 搜尋畫面與蛋糕模型，說明可單獨下載。
- 04：說明核心資料集為 CC BY 4.0，外部投稿的授權可能不同。
- 片尾：約 126 秒起是詢問觀眾用途的結束畫面，並推薦 10倍學院。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 3,285 個 OpenUSD 模型，核心資料集為 CC BY 4.0 | 已查證 | [官方資料集](https://huggingface.co/datasets/nvidia/simready-assets) 不需登入即可讀取，根目錄剛好有 3,285 個資產資料夾，加上 README.md 與 .gitattributes；資料集授權標示 cc-by-4.0，所抽查的台灣炭火爐資料夾內也附 CC BY 4.0 授權檔。 |
| 總容量 506 GB | 未重新計算 | 506 GB 與原始貼文一致。Hugging Face API 的 usedStorage 欄位回報約 107 GB，但這兩個數字的計算方式不明，不能直接視為矛盾。較早的 @byteonai 貼文寫 2,900 多件、518 GB。 |
| 567 件食物、180 件廚具、154 個紙箱、97 種手工具 | 已查證 | 依資料夾名稱前綴計算，food、kitchenware、box、handTool 分別剛好是 567、180、154、97；也有 warehouse 與 Xray_machine 類資料夾，以及 appliance_charcoalStove_taiwanese_a01。 |
| 原帖超過 4,300 次收藏；累計下載超過 526 萬次 | 已查證 | 查證時原帖有 5,282 次收藏，影片畫面顯示 4,389 次。Hugging Face API 回報資料集累計下載 5,577,044 次、近 30 天下載 3,394,316 次。數字會隨時間變動。 |
| 內建物理參數，支援 MuJoCo、Newton、PhysX；炭火爐約 36.9 公斤、4 個剛體 | 已查證 | 台灣炭火爐檔案有 MuJoCo、Newton、PhysX 三種物理變體，4 個部件標為剛體；4 個質量數值相加為 36.8855 公斤。檔案也有重心與靜摩擦、動摩擦係數 0.3。這是抽查一個資產的結果。 |
| 用維基數據 Q-Code 寫入語意標籤 | 已查證 | 同一個炭火爐檔案有 wikidata_class「brazier」與 wikidata_qcode「Q1409660」，檔案內也有 Blender 相關資訊。 |
| 可單獨下載；蛋糕模型約 9.7 MB | 已查證 | [SimReady Central](https://huggingface.co/spaces/nvidia/simready-central) 與 [官方文件](https://docs.omniverse.nvidia.com/simready/latest/simready-central.html) 都能開啟。官方文件寫可用 Hugging Face API 下載，並提到供 agent 使用的 SimReady Central Endpoint 與 simready-search。food_prepared_cake_h01 整個資料夾約 9.72 MB；其他抽查的蛋糕約 6.2–18 MB。沒有實際把模型匯入 Blender、Unreal Engine 或 Isaac Sim。 |
| 外部廠商投稿的授權各異 | 已查證 | 官方文件寫明投稿者可以使用自己的授權，包括不可商用的授權；外部的 simready-central-library 資料集本身受限，但官方文件說讀取已登錄的資料集清單不需要該存取權。CC BY 4.0 需要保留署名。大型資產接近 1 GB 的說法沒有逐一檢查。 |

片尾與說明文只是問觀眾想拿這些模型做什麼，連結已直接列在說明文；不是留言換連結，不標 ⚠️。說明文中的警示字樣是提醒使用前確認授權。

SkillSpector：沒有執行。本則沒有連結 GitHub 倉庫。

相近條目：SEQ 0180 是同一上傳者 10xboost AndyLin 介紹 VoiceStudio 的影片，主題不同。SEQ 0188 的 3D 工具清單可搭配這些資產使用。站內沒有其他 NVIDIA SimReady Assets 條目。

互動重現：[nvidia-simready-assets-facts](https://wiki.singularityengine.dev/demos/nvidia-simready-assets-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原遊戲或下載資料）。GIF：約 35、60、90、122 秒，共 4 格；已略過片尾問答與推薦 10倍學院的畫面。token 用量未提供。

![10xboost AndyLin：NVIDIA SimReady Assets，3,285 個含物理屬性的 OpenUSD 3D 模型](../assets/gifs/v136-nvidia-simready-assets.gif)

### 0192　[AI Alchemists：Foldline，Oguz（@oguzsai）用 Codex 與 Three.js 做的單一 HTML 離線下山單車遊戲](https://x.com/oguzsai/status/2136822754552811543)

AI Alchemists 的 32 秒直式 Facebook Reel，轉述 Oguz（@oguzsai）用 Codex 與 Three.js 做的下山單車遊戲 Foldline：在森林小徑追逐另一名騎士，衝上木製斜坡飛過樹林，再選擇穿過哪個拱門。作者稱遊戲是單一 11 MB HTML 檔，可離線遊玩。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 轉述・遊戲展示・可信度中（畫面與原始 X 貼文的描述一致；原始 X 貼文沒有附下載連結，未找到可下載的 HTML 檔，11 MB 與離線遊玩無法實測） | 不適用（沒有連結倉庫） | [影片 148](https://www.facebook.com/reel/1155127360784853)・[Oguz 的原始 X 貼文](https://x.com/oguzsai/status/2136822754552811543) |

AI Alchemists 上傳的 32 秒直式 Facebook [影片 148](https://www.facebook.com/reel/1155127360784853)（1080×1920、30 fps、AV1），發布時間 2026-12-29 05:32（台北時間）；下載時記錄 25,706 次觀看。Brian 在 2026-12-30 15:20（台北時間）直接在對話傳來。這是轉述影片，畫面下方標示 Video: @oguzsai on X。原始來源是 [Oguz（@oguzsai）的 X 貼文](https://x.com/oguzsai/status/2136822754552811543)，發布於 2026-12-26 21:53（台北時間），原帖附的是 61 秒影片，有標籤 #Gemini4 與 #Astra63。音訊：faster-whisper 沒有辨識出旁白，曲名未標。

畫面：

- 整支影片上方是 AI Alchemists 的帳號標頭與英文說明，中間嵌入直式遊戲畫面。
- 約 0–18 秒：第一人稱視角沿森林小徑追逐穿紅衣的騎士，畫面顯示約 46–59 km/h 的速度、高處的鋼架與觸控按鈕。
- 約 19–26 秒：玩家衝上木製斜坡，騰空越過樹林。
- 約 27–32 秒：落地後朝巨大鐘樓下方的拱門前進。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 遊戲內容是追逐騎士、飛越樹林、選擇拱門 | 已查證 | 畫面依序可見追逐、木製斜坡、騰空與大鐘下的拱門。 |
| Oguz 用 Codex 與 Three.js 製作 | 作者自述 | [原始 X 貼文](https://x.com/oguzsai/status/2136822754552811543) 寫「Codex + Three.js」。作者在回覆中說，影片中的版本約花 3.5 小時，包含物理、環境與音效設計。這同樣是作者自述。 |
| 單一 11 MB HTML 檔即可離線遊玩 | 無法驗證 | 原始 X 貼文寫 Foldline 可在單一 11 MB HTML 檔中離線執行，單車物理為 120 Hz。該貼文本身沒有檔案或下載連結；作者曾回覆說之後會貼下載連結。本次搜尋沒有找到公開的遊戲檔或 GitHub 倉庫，因此沒有實測。 |

這支影片與說明文沒有要求留言特定關鍵字才提供連結，不標 ⚠️。

SkillSpector：沒有執行。本則沒有連結 GitHub 倉庫。

相近條目：SEQ 0025「video-to-game」與 SEQ 0188 都和 Three.js 或 AI 生成遊戲、3D 場景有關，來源與作品不同。SEQ 0189、0190 是另一位作者的 Three.js 遊戲。

互動重現：[foldline-offline-bike-game-facts](https://wiki.singularityengine.dev/demos/foldline-offline-bike-game-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原遊戲或下載資料）。GIF：約 1、8、14、22、24、30 秒，共 6 格。token 用量未提供。

![AI Alchemists：Foldline，Oguz（@oguzsai）用 Codex 與 Three.js 做的單一 HTML 離線下山單車遊戲](../assets/gifs/v137-foldline-downhill-bike-demo.gif)

### 0194　[Chetan Ankola：Moonlit Swamp 沼澤場景，一艘小船在日夜與天氣變化中航行（GPT 6.3 Astra）](https://3ditions.com/watch/stillwater/)

Chetan Ankola 的約 48.5 秒 Facebook 影片，一艘編號 86 的小船在長滿柏樹的沼澤水道中航行，畫面從白天、紫色晚霞、夜晚、日出到藍天，夜晚船上亮著燈，水面上有倒影與霧氣。說明文說 GPT 6.3 Astra 改善了沼澤的效能，並標示 threejs、WebGPU、blender，直接附上 swamp.3ditions.com。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 場景展示・可信度中（連結頁面確認是作者本人的 Three.js 沼澤場景 Moonlit Swamp，並附 Blender 檔；使用 WebGPU 與 GPT 6.3 Astra 改善效能是作者自述，影片沒有效能數據） | 不適用（沒有連結倉庫） | [影片 150](https://www.facebook.com/reel/1967722557731250)・[Moonlit Swamp 頁面](https://3ditions.com/watch/stillwater/) |

Chetan Ankola 上傳的約 48.5 秒 Facebook [影片 150](https://www.facebook.com/reel/1967722557731250)（1340×1080、30 fps、VP9），發布時間 2026-12-17 15:01（台北時間）；下載時記錄 14,850 次觀看，標題欄寫 6.9K views · 262 reactions。Brian 在 2026-12-30 16:12（台北時間）直接在對話傳來分享連結 https://www.facebook.com/share/v/1AD5MupNUW/。說明文中的 swamp.3ditions.com 會轉到 [3ditions 的 Moonlit Swamp 頁面](https://3ditions.com/watch/stillwater/)，頁面的結構化資料把創作者列為 Chetan Ankola，所以這是作者本人發布的影片。頁面上的 48 秒影片是可拖曳瀏覽的錄製場景，帶有網站介面，和這支 Facebook 影片的運鏡不同。音訊：音量很低（平均約 −52 dB），faster-whisper 沒有辨識出旁白。

說明文：GPT 6.3 Astra has improved the swamp performance ! - will likely let it do more | threejs | WebGPU | blender Link -> swamp.3ditions.com

畫面：

- 約 0–10 秒：白天，小船在綠色的沼澤水面航行，兩側是高大的柏樹，水面有倒影，船身側面可見編號 86。
- 約 11–16 秒：鏡頭靠近船身側面，再拉遠。
- 約 22–24 秒：天空變成紫色與橘色的晚霞，船尾亮起紅燈。
- 約 26 秒：夜晚，紫色天空下有螢火蟲般的光點，岸邊有火光。
- 約 28–32 秒：日出或低角度陽光，鏡頭從高處俯瞰，也有接近垂直的俯拍。
- 約 34–40 秒：藍天白雲下，船在水道中前進，遠處可見木屋。
- 約 42–47 秒：傍晚與夜晚，船尾紅燈亮著，最後在月光下結束；沒有片尾字卡。

查證（2026-12-30 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| GPT 6.3 Astra 改善了沼澤的效能 | 作者自述 | 這是說明文的說法。影片沒有 FPS 計數器或前後比較，連結頁面也沒有提到模型或效能數據。 |
| 使用 Three.js、WebGPU 與 Blender | 作者自述 | [Moonlit Swamp 頁面](https://3ditions.com/watch/stillwater/) 把場景描述為可編輯的 Three.js 沼澤環境，並說下載內容包含三個 Blender 專案（小屋、樹木與鱷魚），Three.js 與 Blender 對得上。頁面沒有提到 WebGPU；套件需求寫的是支援 WebGL 2 的桌面瀏覽器，但這是下載套件的需求，不能證明影片中的場景沒有用 WebGPU。 |
| 連結 swamp.3ditions.com | 已查證 | 該網址會轉到 [3ditions 的 Moonlit Swamp 頁面](https://3ditions.com/watch/stillwater/)，頁面介紹作者的 Three.js 沼澤場景，並販售包含可駕駛小船、鱷魚與柏樹小屋的套件（特價 19.99 美元）。 |
| 之後可能會讓它做更多事 | 作者自述 | 這是作者對後續開發的預期，影片沒有顯示其他玩法。 |

這支影片與說明文沒有要求留言特定關鍵字才提供連結，不標 ⚠️。

SkillSpector：沒有執行。本則沒有連結 GitHub 倉庫。

相近條目：SEQ 0189、0190 是同一作者的 Three.js 遊戲 Thunder Passage，都標示 GPT 6.3 Astra，場景不同，互相參照。SEQ 0153「AI郵報：Noniv 的 Abyssal Garden」同樣是瀏覽器水景。

互動重現：[moonlit-swamp-performance-facts](https://wiki.singularityengine.dev/demos/moonlit-swamp-performance-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 1、11、22、26、32、38、42、46 秒，共 8 格，涵蓋白天、晚霞、夜晚、日出、藍天與月光下的沼澤。token 用量未提供。

![Chetan Ankola：Moonlit Swamp 沼澤場景，一艘小船在日夜與天氣變化中航行（GPT 6.3 Astra）](../assets/gifs/v139-moonlit-swamp-boat-day-night.gif)

### 0202　⚠️ [Creator Daniel：10 個遊戲開發開源倉庫，涵蓋地形、物理、尋路與特效（⚠️ 留言換連結）](https://www.facebook.com/reel/3122325278116569) ⚠️

Creator Daniel 的約 58 秒直式 Facebook Reel 介紹 10 個遊戲開發用的開源 GitHub 倉庫，涵蓋 Godot 體素與地形、物理模擬、尋路、粒子特效、角色動畫、程序化雜訊、材質、網格最佳化與遊戲引擎。影片沒有展示 Claude Code 實際使用這些工具。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・工具清單・可信度中高（10 個公開倉庫與各項用途大致對得上；只用這些工具就能讓 Claude Code 做出 3A 級遊戲，影片沒有證明） | 見查證表（2027-01-02） | [影片 158](https://www.facebook.com/reel/3122325278116569) |

Creator Daniel 上傳的約 58.4 秒直式 Facebook [影片 158](https://www.facebook.com/reel/3122325278116569)（1080×1920、30 fps、AV1），發布時間 2026-12-31 20:15（台北時間）；下載時記錄 16,741 次觀看，標題欄寫 212 reactions · 48 shares。片尾動畫中的帳號名稱顯示為 create_daniel2。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/1AKorm2eAo/。

說明文全文：Comment skill for a free claude skills pack。音訊以 faster-whisper 轉成英文逐字稿；第一次開啟語音偵測時只得到重複的片段，關閉語音偵測並分段轉錄後得到完整內容。旁白開場說 Claude Code 現在可以做出 3A 級遊戲，只需要這 10 個 GitHub 倉庫，接著介紹各工具；片尾說留言「prompts」就會把連結傳到私訊。

畫面：

- 約 0–6 秒：開場是兩段標示 Your Claude Code 的飛行與太空戰鬥畫面，接著列出 10 個 GitHub 倉庫。
- 約 6–14 秒：Voxel Tools for Godot，方塊地形被炸掉一部分，並載入帶有隧道的地形區塊。
- 約 14–23 秒：Jolt Physics，畫面列出 Horizon Forbidden West 與 Death Stranding 2，接著堆疊的方塊被球撞散。
- 約 23–34 秒：Terrain3D，空的 Godot 場景變成群山與河流，再繪製地面並散布樹木。
- 約 34–42 秒：Recast Navigation，角色在迷宮般的關卡中沿路徑移動，另一個畫面是兩群角色。
- 約 42–47 秒：Effekseer 的閃電、火焰與爆炸粒子效果。
- 約 47–54 秒：快速展示其餘五個：ozz-animation 的骨架動畫、FastNoiseLite 的地形、Material Maker 的材質、meshoptimizer 的簡化網格，以及 Hazel 的播放畫面。
- 約 54–58 秒：片尾引流畫面，顯示追蹤帳號、留言「prompts」，再收到 10 個倉庫的連結。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 10 個公開的遊戲開發倉庫 | 已查證 | GitHub API 在 2027-01-02（台北時間）確認以下 10 個倉庫皆為公開且未封存：[Zylann/godot_voxel](https://github.com/Zylann/godot_voxel)（MIT，4,626 stars）、[jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)（MIT，14,077 stars）、[TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D)（MIT，5,897 stars）、[recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation)（Zlib，9,135 stars）、[effekseer/Effekseer](https://github.com/effekseer/Effekseer)（MIT，3,091 stars）、[guillaumeblanc/ozz-animation](https://github.com/guillaumeblanc/ozz-animation)（MIT，3,571 stars）、[Auburn/FastNoiseLite](https://github.com/Auburn/FastNoiseLite)（MIT，3,739 stars）、[RodZill4/material-maker](https://github.com/RodZill4/material-maker)（MIT，6,940 stars）、[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer)（MIT，9,841 stars）、[TheCherno/Hazel](https://github.com/TheCherno/Hazel)（Apache-2.0，13,156 stars）。前五個有在影片中顯示完整倉庫路徑；後五個只顯示名稱，依名稱與畫面功能找到對應倉庫。 |
| Voxel Tools 可在遊戲中挖掘或破壞地形 | 已查證 | [Zylann/godot_voxel](https://github.com/Zylann/godot_voxel) 的 [README](https://github.com/Zylann/godot_voxel#readme) 說明它是 Godot Engine 4 的體積地形模組，可在遊戲中即時編輯，支援懸空地形、隧道與使用者的建立或破壞，並以區塊載入大型地形。 |
| Jolt Physics 用於 Horizon Forbidden West 與 Death Stranding 2 | 已查證 | [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) 的 [README](https://github.com/jrouwe/JoltPhysics#readme) 說明它是支援多核心的剛體物理與碰撞偵測函式庫，並明列這兩款遊戲。 |
| Terrain3D 可建立數公里地形、繪製地面並放置植被 | 已查證 | [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) 的 [README](https://github.com/TokisanGames/Terrain3D#readme) 寫明它適用於 Godot 4，地形最大可達 65.5×65.5 公里，支援雕刻、貼圖與顏色繪製，以及植被實例化。 |
| Recast 讓敵人和 NPC 尋路，群眾完全不會相撞 | 部分相符 | [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) 的 [README](https://github.com/recastnavigation/recastnavigation#readme) 說明 Recast 產生導航網格、Detour 負責尋路、DetourCrowd 處理角色移動、碰撞避免與群眾模擬。README 沒有保證任何情況下都完全不會相撞。 |
| 其餘工具分別處理特效、動畫、地形、材質、網格與引擎 | 已查證 | [effekseer/Effekseer](https://github.com/effekseer/Effekseer) 是粒子特效編輯工具，可透過執行環境或外掛在應用程式中播放；[guillaumeblanc/ozz-animation](https://github.com/guillaumeblanc/ozz-animation) 處理角色骨架動畫；[Auburn/FastNoiseLite](https://github.com/Auburn/FastNoiseLite) 是雜訊產生函式庫，可用來產生程序化地形，但本身不是完整的地形系統；[RodZill4/material-maker](https://github.com/RodZill4/material-maker) 用於製作程序化貼圖與繪製 3D 模型；[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer) 讓網格更小、渲染更快；[TheCherno/Hazel](https://github.com/TheCherno/Hazel) 的 README 自述主要是 Windows 上的早期互動應用與渲染引擎，目前實作的功能不多。 |
| 只要這 10 個倉庫，Claude Code 就能做出 3A 級遊戲 | 作者自述 | 影片只展示各工具的獨立示範畫面，沒有展示 Claude Code 操作這些工具，也沒有說明開場遊戲畫面是怎麼做的。這 10 個倉庫的 README 都沒有提到 Claude 或 Claude skills。 |

⚠️ 引流：說明文寫 Comment skill for a free claude skills pack；片尾旁白與畫面則要求留言「prompts」，兩處的關鍵字不同，畫面還顯示先追蹤帳號。不需留言即可直接開啟下列公開倉庫：[Zylann/godot_voxel](https://github.com/Zylann/godot_voxel)、[jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)、[TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D)、[recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation)、[effekseer/Effekseer](https://github.com/effekseer/Effekseer)、[guillaumeblanc/ozz-animation](https://github.com/guillaumeblanc/ozz-animation)、[Auburn/FastNoiseLite](https://github.com/Auburn/FastNoiseLite)、[RodZill4/material-maker](https://github.com/RodZill4/material-maker)、[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer)、[TheCherno/Hazel](https://github.com/TheCherno/Hazel)。

SkillSpector 2.12.0（--no-llm）：同時掃描 10 個完整倉庫，每個都在 60 秒逾時，掃描未完成，沒有產出報告。各倉庫 commit：Zylann/godot_voxel 6e52093、jrouwe/JoltPhysics 294d99a、TokisanGames/Terrain3D d562259、recastnavigation/recastnavigation b4acaf0、effekseer/Effekseer b570008、guillaumeblanc/ozz-animation 744eb9d、Auburn/FastNoiseLite 785f37a、RodZill4/material-maker bc8ed14、zeux/meshoptimizer f098fa6、TheCherno/Hazel 1feb705。補充掃描這 10 個倉庫的 README：10 個檔案皆完整檢查，score 20、LOW、SAFE；1 筆 HIGH 的 Anti-Refusal 命中，位置在 zeux/meshoptimizer 的 README，原文是程式庫建置時不應產生編譯警告（without warnings）。這只代表 README，不代表整個倉庫。以上只是靜態規則與模式命中，不是已確認的漏洞。

相近條目：SEQ 0188「Lê Quốc Nghĩa：Opus 5.6 3D Studio 的 12 個寫實 3D repo」與 SEQ 0145「Altair AI：14 個免費 repo 組成動態影像工作室」同樣是一次介紹多個 3D 或影像工具的清單。站內原先沒有這 10 個遊戲開發倉庫的條目，另立本則。

互動重現：[ten-game-development-repos-facts](https://wiki.singularityengine.dev/demos/ten-game-development-repos-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 5.3、10.3、12.3、20.3、22.3、28.3、32.3、38.3、44.3、49、52.3 秒，共 11 格，略過開場與片尾留言引流畫面；token 用量未提供。

![⚠️ Creator Daniel：10 個遊戲開發開源倉庫，涵蓋地形、物理、尋路與特效（⚠️ 留言換連結）](../assets/gifs/v145-ten-game-development-repos.gif)

### 0203　⚠️ [Omnya Lab：用 Claude 做 3D 別墅時可依序加入的 12 個渲染詞彙（⚠️ 留言「VILLA」換指南）](https://www.omnyalab.com/learn/free/omnya-lab-3d-ai-mastery-free-guide.pdf) ⚠️

Omnya Lab 的約 33 秒直式 Facebook Reel 介紹 12 個 3D 渲染詞彙，建議用 Claude 做 3D 專案時一次加入一個：從 HDRI 天空、貼圖、法線貼圖、陰影與環境光遮蔽，到路徑追蹤、體積光、反射、水體、焦散、動態模糊與調色，讓樸素的別墅場景逐步變得寫實。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・提示詞教學・可信度中（12 個詞彙都是一般的 3D 渲染或後製概念，畫面與說明文相符；由 Claude Opus 5.6 製成及依序使用的效果無法獨立查證） | 不適用（提示詞教學；未找到公開倉庫） | [影片 159](https://www.facebook.com/reel/1576614350966197)・[Omnya Lab 公開的相關免費指南 PDF](https://www.omnyalab.com/learn/free/omnya-lab-3d-ai-mastery-free-guide.pdf) |

Omnya Lab 上傳的約 33.1 秒直式 Facebook [影片 159](https://www.facebook.com/reel/1576614350966197)（1080×1920、30 fps、AV1），發布時間 2026-12-31 03:56（台北時間）；下載時的數據欄記錄 15,472 次觀看，標題欄寫 35K views · 241 reactions。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/1CzKg5oWsK/。

說明文說，只寫「make it look real」，Claude 只能猜測意思；這 12 個詞彙各自告訴它要修正什麼，建議一次用一個並依下列順序使用。12 項依序為：HDRI sky（夕陽的 360 度照片，也照亮整個場景）、Textures（石材、木頭與大理石）、Normal maps（會受光的細小凹凸）、Soft shadows（讓房間分出明暗）、Ambient occlusion（加深角落）、Path tracing（光線反彈）、Volumetric light（看見空氣中的光）、Environment map（玻璃與大理石反射夕陽）、Water shader（波浪與深度）、Caustics（池底流動的光線紋路）、Motion blur（像無人機飛行）、Color grade（最後調色）。faster-whisper 轉錄的英文旁白開頭說 Claude Opus 5.6 製作了這段飛行，接著依序念出各詞彙，最後要求留言「VILLA」。

畫面：

- 約 0–3 秒：海面上海豚躍起、背景是夕陽城市的畫面，標示 Claude Opus 5.6 made this flight。
- 約 3–5 秒：切到簡單、幾乎沒有材質的別墅與平坦的藍色水面，標示 It gave you this。
- 約 5–11 秒：HDRI sky、Textures、Normal maps，鏡頭進入別墅，出現雲層、石材、木質牆面與大理石地面。
- 約 11–21 秒：Soft shadows、Ambient occlusion、Path tracing、Volumetric light、Environment map，依序展示室內樓梯陰影、角落明暗、大廳、空氣中的光束與玻璃上的夕陽倒影。
- 約 21–26 秒：Water shader 與 Caustics，出現有波浪的泳池與池底的光線紋路。
- 約 26–29 秒：Motion blur 與 Color grade，鏡頭拉高並呈現暖色的整座別墅。
- 約 29–31 秒：Twelve words later，同方向的空拍畫面以左右對比呈現樸素與寫實版本。
- 約 31–33 秒：片尾顯示 Comment VILLA and I’ll send you the guide。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片依序展示 12 個渲染詞彙 | 畫面相符 | [原始影片](https://www.facebook.com/reel/1576614350966197) 的畫面標籤與說明文列出的 12 項順序一致，最後也出現改善前後的對比；影片沒有顯示實際輸入給 Claude 的提示詞。 |
| 這些詞彙對應既有的 3D 渲染概念 | 已查證 | [Blender 詞彙表](https://docs.blender.org/manual/en/4.5/glossary/index.html) 定義了 HDRI、貼圖、法線貼圖、環境光遮蔽、焦散與動態模糊；其中環境光遮蔽表示表面接收環境光的比例，焦散是光線經反射或折射後集中的現象。[Blender 環境貼圖](https://docs.blender.org/manual/en/4.5/render/shader_nodes/textures/environment.html) 說明可用環境影像照亮場景；[Cycles 光線路徑](https://docs.blender.org/manual/en/4.5/render/cycles/render_settings/light_paths.html) 提到路徑追蹤可處理焦散。這些是公開的通用教材，不是 Omnya Lab 承諾提供的那一份指南。 |
| 這段飛行由 Claude Opus 5.6 製作 | 作者自述 | 開場畫面與旁白如此宣稱，但影片沒有提供提示詞、程式碼或製作紀錄，無法獨立確認。 |
| 依序逐一加入這些詞彙就能得到寫實效果 | 作者自述 | 本次沒有重現。Omnya Lab 另一份公開指南 [3D to film](https://www.omnyalab.com/3d-to-film) 介紹他們的一般流程：Claude 用 three.js 建立別墅與鏡頭路徑，再用 Higgsfield 的影像與影片模型製作寫實畫面。不能確定本片是否採用完全相同的流程；這也說明寫實成果不一定只靠單一詞彙完成。 |
| Omnya Lab 官網有可直接下載的相關免費指南 | 已查證 | [Omnya Lab 官網](https://www.omnyalab.com/) 介紹這間威尼斯工作室製作互動 3D、建築影像與影片。公開的 [3D AI Mastery 免費指南 PDF](https://www.omnyalab.com/learn/free/omnya-lab-3d-ai-mastery-free-guide.pdf) 可直接開啟，內容是 Claude Code 搭配 Higgsfield 製作 3D、照片與影片；需要付費 Claude 方案與 Higgsfield 帳號，且含 Higgsfield 聯盟行銷連結。這份 PDF 沒有逐一列出本片 12 個詞彙的提示詞，因此不能視為同一份指南。 |

⚠️ 引流：說明文、旁白與片尾畫面都要求留言「VILLA」，作者才會私訊寄送免費指南。未找到這支影片專屬的 12 詞提示詞指南公開版。可直接開啟作者公開的相關 [3D AI Mastery 免費指南 PDF](https://www.omnyalab.com/learn/free/omnya-lab-3d-ai-mastery-free-guide.pdf)，或其他 [Omnya Lab 指南](https://www.omnyalab.com/guides)；其中部分免費指南需要留下電子郵件，完整版則為付費內容。術語本身可參考公開的 [Blender 詞彙表](https://docs.blender.org/manual/en/4.5/glossary/index.html)。

SkillSpector：沒有執行。影片與說明文沒有提供公開倉庫，本次查看的 Omnya Lab 官網與免費指南也沒有指出此片的公開程式碼倉庫。

相近條目：SEQ 0169「Do Agenticly：Claude 用純 Python 分八層在 Blender 蓋出雨夜霓虹巷」同樣分層展示 Claude 逐步改善 3D 場景，但工具與場景不同；SEQ 0188「Lê Quốc Nghĩa：Opus 5.6 3D Studio 的 12 個寫實 3D repo」同樣以寫實 3D 為主題，但介紹的是工具倉庫。站內原先沒有 Omnya Lab 或這支影片的條目，另立本則。

互動重現：[claude-twelve-3d-rendering-terms-facts](https://wiki.singularityengine.dev/demos/claude-twelve-3d-rendering-terms-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 4.3、8.3、9.6、10.5、12.3、14.3、16.3、18.3、20.3、22.3、24.3、26.3、28.3、30.3 秒，共 14 格，略過開場與片尾留言引流畫面；token 用量未提供。

![⚠️ Omnya Lab：用 Claude 做 3D 別墅時可依序加入的 12 個渲染詞彙（⚠️ 留言「VILLA」換指南）](../assets/gifs/v146-claude-twelve-3d-rendering-terms.gif)

### 0204　⚠️ [Clovr Guy：用 6 個渲染步驟讓 Claude 把玩具般的海洋場景變寫實（⚠️ 留言「OCEAN」換提示詞）](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models) ⚠️

Clovr Guy 的約 31 秒直式 Facebook Reel 建議，用 Claude 做 3D 海洋時不要只寫「make it realistic」，而是依序指定 Gerstner 波、PBR 材質、菲涅耳反射、泡沫與浪花、體積光及調色。影片用同一艘船與同一片海，以左右擦拭的方式展示每一步的變化。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・提示詞教學・可信度中（六項渲染概念與公開文件相符，畫面也對得上說明文；是否實際由 Claude 依六個提示詞逐步產生，無法獨立查證） | 不適用（提示詞教學；未找到作者的公開倉庫） | [影片 160](https://www.facebook.com/reel/1218722637795789)・[NVIDIA 水體模擬教學](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models) |

Clovr Guy 上傳的約 31.4 秒直式 Facebook [影片 160](https://www.facebook.com/reel/1218722637795789)（1080×1920、30 fps、AV1），發布時間 2026-12-30 02:00（台北時間）；下載時的數據欄記錄 30,003 次觀看，標題欄寫 7.5K views · 714 reactions。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/19zQNSKeqo/。

說明文說，向 Claude 要一場暴風雨，得到的卻是玩具船；不要輸入「make it realistic」，改為指定六件事：Gerstner waves 讓平坦海面起伏、PBR materials 加上濕油漆、金屬與刮痕、Fresnel reflections 讓水看起來像水、Foam and spray 讓平靜海面變洶湧、Volumetric light 讓雨中的光束可見、Color grading 帶來電影感。標籤包括 #claudeai、#threejs 與 #gamedev。第一次用 faster-whisper 並開啟語音偵測時，中後段轉錄缺漏；關閉後分段重新轉錄，主要內容與畫面相符。

畫面：

- 約 0–2 秒：暴風雨夜海中的寫實快艇，遠方有燈塔與閃電。
- 約 2–7 秒：切到低多邊形的簡化快艇、平面藍色海面與卡通雲，建議不要輸入「make it realistic」，改用六件事。
- 約 7–10 秒：Gerstner waves，海面變成立體起伏的波浪。
- 約 10–13 秒：PBR materials，天空轉暗，船身出現濕潤的深色材質與金屬質感。
- 約 13–17 秒：Fresnel reflections，水面出現天空與周圍景物的反射。
- 約 17–20 秒：加入泡沫與水花，船尾與浪面出現白色浪花。
- 約 20–23 秒：加入體積光，燈塔光束穿過霧氣與雨。
- 約 23–25 秒：調色後畫面轉為深藍色，呈現電影感。
- 約 25–27 秒：左右對比原始簡化場景與最終場景，字幕為 Same sea, same boat, six prompts later。
- 約 27–31 秒：片尾顯示 Comment OCEAN，旁白說會寄送 10 個提示詞。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 同一場景分六步改善 | 畫面相符 | [原始影片](https://www.facebook.com/reel/1218722637795789) 左側清單依序累積 Waves、Materials、Reflections、Foam、Light、Color，與說明文的六項一致；影片沒有顯示輸入給 Claude 的提示詞或程式碼。 |
| Gerstner 波可模擬起伏的海浪 | 已查證 | [NVIDIA GPU Gems 的水體模擬章節](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models) 說明 Gerstner 波最初是以物理為基礎模擬海洋水面，透過將頂點移向波峰形成較尖的浪頭，可疊加多個波來產生水面。 |
| PBR 材質與菲涅耳反射是常見的渲染技術 | 已查證 | [three.js MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html) 是使用金屬度與粗糙度流程的物理材質；[three.js MeshPhysicalMaterial](https://threejs.org/docs/pages/MeshPhysicalMaterial.html) 另提供清漆層，適用於汽車烤漆或潮濕表面。[Blender Fresnel](https://docs.blender.org/manual/en/4.5/render/shader_nodes/input/fresnel.html) 說明反射比例取決於觀看角度，以接近掠射的角度觀看時會反射更多光。影片說水面會變成鏡子，是簡化的說法。 |
| 體積光與調色可改變場景氛圍 | 已查證 | [Blender Volume Scatter](https://docs.blender.org/manual/en/4.5/render/shader_nodes/shader/volume_scatter.html) 用於模擬光線在體積內的散射；[Blender 色彩管理](https://docs.blender.org/manual/en/4.5/render/color_management.html) 說明色彩管理包含曝光與調色等藝術性調整。這些文件描述的是一般技術，並未驗證本片的製作方式。 |
| Claude 依六個提示詞做出這個海洋場景 | 作者自述 | 影片與說明文如此呈現，但沒有提供實際提示詞、程式碼或製作紀錄；標籤提到 three.js，畫面中沒有顯示使用的引擎。作者未公開提供那 10 個提示詞，本次未重現。 |

⚠️ 引流：說明文、旁白與片尾都要求留言「OCEAN」，作者會寄送 10 個提示詞；影片中實際展示的是六個步驟。未找到作者公開提供的這 10 個提示詞或此場景的程式碼。不需留言即可參考公開的 [NVIDIA 水體模擬教學](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models)、[three.js 水體範例](https://threejs.org/examples/#webgl_shaders_water) 與 [Blender Fresnel 說明](https://docs.blender.org/manual/en/4.5/render/shader_nodes/input/fresnel.html)；這些是其他公開教材，不是作者的原始提示詞。

SkillSpector：沒有執行。影片與說明文沒有提供公開倉庫，也未找到作者為此場景公開的程式碼。

相近條目：SEQ 0203「Omnya Lab：用 Claude 做 3D 別墅時可依序加入的 12 個渲染詞彙」採用相同形式，以具體渲染詞彙逐步改善場景，兩者都提到體積光與調色；但上傳者、影片與場景不同，0203 是別墅，本則是海洋快艇。SEQ 0189「Chetan Ankola：Thunder Passage 暴風海面預告」也是 Three.js 暴風海面，但內容是遊戲預告。站內原先沒有 Clovr Guy 的條目，另立本則。

互動重現：[claude-six-ocean-rendering-steps-facts](https://wiki.singularityengine.dev/demos/claude-six-ocean-rendering-steps-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 2.3、7.3、9.3、10.3、12.3、15.3、17.3、19.3、21.3、24.3、25.3 秒，共 11 格，略過開場與片尾留言引流畫面；token 用量未提供。

![⚠️ Clovr Guy：用 6 個渲染步驟讓 Claude 把玩具般的海洋場景變寫實（⚠️ 留言「OCEAN」換提示詞）](../assets/gifs/v147-claude-six-ocean-rendering-steps.gif)

### 0205　⚠️ [YuNo老師：用 13 段提示詞讓 Three.js 賽車遊戲從積木車變成寫實海濱城市（⚠️ 留言「街景」換完整提示詞）](https://threejs.org/docs/pages/MeshPhysicalMaterial.html) ⚠️

YuNo老師的約 120 秒直式 Facebook 影片展示海濱城市賽車遊戲，從方塊車開始，依序加入精細建模、懸吊、動態模糊、程序化雜訊、柔和陰影、車漆、粒子、反射、自發光、體積霧、光暈與色調映射。影片顯示第 0 至 12 段共 13 段提示詞，但每段都標示為節錄。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・提示詞教學・可信度中（多項渲染概念與 three.js 公開文件相符，畫面也對得上說明文；提示詞只有節錄，是否實際由 Codex 或 Claude Code 逐步產生無法獨立查證） | 不適用（提示詞教學；未找到作者的公開倉庫） | [影片 161](https://www.facebook.com/reel/4828990394024816)・[three.js MeshPhysicalMaterial 文件](https://threejs.org/docs/pages/MeshPhysicalMaterial.html) |

YuNo老師｜讓知識變成你的超能力 上傳的約 119.5 秒直式 Facebook [影片 161](https://www.facebook.com/reel/4828990394024816)（1080×1920、30 fps、AV1），開頭說明文為「救命，叫 AI 做賽車遊戲，第一版是一台積木車」，發布時間 2027-01-01 12:00（台北時間）。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/v/1Wc7x59MfZ/，並要求收錄每一段提示詞。

說明文說，一共 13 段提示詞，1 段打底加 12 項效果，可貼給 Codex 或 Claude Code；要照順序一次貼一段，看過畫面再貼下一段，每次做出來的車和街景都不太一樣。說明文另稱全部由程式碼製作，沒有用現成的模型和圖檔，但其中沒有提示詞原文。影片下方標示「椰風灣示範版，畫面全部由 Three.js 程式碼算出來」。取得的公開頁面與影片資料沒有包含留言內容，因此無法確認作者是否在留言區貼出提示詞。第一次 faster-whisper 轉錄有缺漏與辨識錯誤，分段重新轉錄後仍有個別字詞不準，旁白內容再以燒錄字幕核對。

畫面：

- 約 0–3 秒：呈現最終的夜晚海濱街道與紅色跑車。
- 約 3–12.5 秒：切回方塊車與方塊城市，說明只要求「再做得真實一點」，AI 不知道要改哪裡，並列出 12 個效果名稱。
- 約 12.5–21 秒：第 0 段，基礎架構；方塊車行駛在方塊城市中。
- 約 21–28 秒：第 1 段，精細建模；方塊車變成有曲面與細節的紅色跑車，大樓出現窗戶與陽台。
- 約 28–35 秒：第 2 段，懸吊模擬；上下對比加入前後的車輛姿態。
- 約 35–42 秒：第 3 段，動態模糊；車身清楚，背景與路面拉成線。
- 約 42–49 秒：第 4 段，程序化雜訊；柏油路面出現顆粒與深色磨痕。
- 約 49–56 秒：第 5 段，柔和陰影；樹影落在路面與車身上。
- 約 56–63 秒：第 6 段，車漆亮光層；紅色車身映出天空。
- 約 63–70 秒：第 7 段，粒子系統；車輛側滑，後輪產生煙霧。
- 約 70–77 秒：第 8 段，即時反射；濕潤路面倒映車輛與建築。
- 約 77–84 秒：第 9 段，自發光材質；夜景中的招牌、窗戶與車燈亮起。
- 約 84–91 秒：第 10 段，體積霧；霧氣中可見路燈的光束。
- 約 91–98 秒：第 11 段，光暈；煞車燈與招牌的光向外擴散。
- 約 98–105.5 秒：第 12 段，色調映射；調整整體亮度與色彩。
- 約 105.5–115 秒：對比第一版與 12 項全開的畫面，並建議照順序一段一段貼上提示詞；之後是請觀眾追蹤的片尾。

**影片中的 13 段提示詞（繁體中文原文節錄）**

影片把 13 段提示詞全部標示為「第 N 段提示詞（節錄）」。以下完整收錄 13 個提示詞框顯示過的全部文字。每段文字會逐字出現，這裡取的是該段最後顯示的內容。畫面上出現的字都清楚可讀、沒有被畫面裁切，但相較於作者的完整提示詞，**13 段全部不完整**。作者未標明刪省了哪些位置。以下保留畫面的換行與標點，其中部分換行可能是自動折行。

1. **第 0 段提示詞（節錄）— 基礎架構**（約 12.5–21 秒）— 建立只用方塊與純色的海濱城市賽車遊戲骨架，並讓每個效果都能獨立開關。

    ```text
    請用 Three.js 做一個海濱城市賽車遊戲的「骨架」。
    這一版故意只用方塊和純色，不要自己加任何美化。
    每個效果都能單獨開關。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

2. **第 1 段提示詞（節錄）— 精細建模**（約 21–28 秒）— 把方塊換成具有曲面與開口、完全由程式碼產生的模型。

    ```text
    把方塊換成有真實曲面和開口的模型，
    全部用程式碼產生，不要載入模型檔。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

3. **第 2 段提示詞（節錄）— 懸吊模擬**（約 28–35 秒）— 為四個輪子加入彈簧與阻尼懸吊，讓車子能真正騰空。

    ```text
    四個輪子各有一組彈簧和阻尼，一起撐住車身。
    彈簧只能往上推，不能往下拉。
    伸到底時輪子離地，車子要能真的騰空。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

4. **第 3 段提示詞（節錄）— 動態模糊**（約 35–42 秒）— 依照各像素的移動方向與距離產生動態模糊，保持車身清楚。

    ```text
    每個像素依照自己真正移動的方向和距離拉長，
    不要整個畫面一起糊。
    車身要保持清楚，背景和路面才拉成線。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

5. **第 4 段提示詞（節錄）— 程序化雜訊**（約 42–49 秒）— 不使用圖檔，以程序化雜訊產生柏油路面的各種細節。

    ```text
    表面細節全部用雜訊算出來，不要用任何圖檔。
    柏油：骨材顆粒、輪胎磨出的兩道深色、補丁、
    油漬、少量裂縫、路邊的沙土。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

6. **第 5 段提示詞（節錄）— 柔和陰影**（約 49–56 秒）— 讓車輛、棕櫚與房屋投射陰影，並在車底加入柔和的接觸陰影。

    ```text
    車子、棕櫚葉、房子都要投影，
    車身上也要看得到樹影滑過去。
    每台車底下再加一塊柔和的接觸陰影
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。最後一行停在「接觸陰影」，沒有句號。

7. **第 6 段提示詞（節錄）— 車漆亮光層**（約 56–63 秒）— 關閉底漆的鏡面反射，只讓最外層亮漆反光，避免紅色車漆泛白。

    ```text
    底漆的 specularIntensity 設成 0。
    只有最外面的亮漆接觸空氣，
    底漆如果也反光，紅車會泛白。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

8. **第 7 段提示詞（節錄）— 粒子系統**（約 63–70 秒）— 後輪側滑時產生不規則邊緣的輪胎煙霧。

    ```text
    後輪側滑超過 0.1 弧度才冒煙，滑得越多煙越濃。
    用第 4 項的雜訊把邊緣咬成不規則的一團，
    不要圓形漸層。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

9. **第 8 段提示詞（節錄）— 即時反射**（約 70–77 秒）— 每格以鏡射相機繪製半解析度街景，讓路面積水產生反射。

    ```text
    每格用一台翻到路面下方的鏡射相機，
    把街景多畫一次到半解析度的畫布
    積水處像鏡子
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。最後三行中，「把街景多畫一次到半解析度的畫布」與「積水處像鏡子」都沒有結尾標點；未顯示積水以外的路面如何處理。

10. **第 9 段提示詞（節錄）— 自發光材質**（約 77–84 秒）— 讓窗戶、招牌文字與車尾燈自行發光，煞車時尾燈變亮。

    ```text
    窗戶約四成亮、暖色深淺不一；
    亮的是字，底板保持深色。
    尾燈平常微亮，踩煞車亮好幾倍
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。最後一行停在「踩煞車亮好幾倍」，沒有句號；未顯示招牌的前半段設定。

11. **第 10 段提示詞（節錄）— 體積霧**（約 84–91 秒）— 以逐步取樣計算霧的濃度與受光情形，形成體積霧。

    ```text
    每個像素從鏡頭往場景走 30 小步
    每一步問兩件事：
    這裡的霧多濃、有哪些光照到。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

12. **第 11 段提示詞（節錄）— 光暈**（約 91–98 秒）— 設定光暈參數，只讓最亮的車燈、招牌文字與燈串產生光暈。

    ```text
    強度 0.66、半徑 0.62、門檻 0.8。
    只有真的很亮的東西會暈開：
    煞車燈、頭燈、招牌的字、燈串。
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。

13. **第 12 段提示詞（節錄）— 色調映射**（約 98–105.5 秒）— 改用 ACES 電影曲線做色調映射，並依白天、黃昏與夜晚調整曝光。

    ```text
    把原本「超過 1 就切掉」換成 ACES 電影曲線
    曝光跟著時間走：
    白天 0.74、黃昏 0.96、夜晚 1.32
    ```

    缺少：影片未顯示的其餘原文，省略的份量與位置不明。最後一行停在「夜晚 1.32」，沒有句號。

**開場與旁白補充的內容**

開場提到指令「再做得真實一點」，影片認為這樣說太模糊。基礎階段的旁白與字幕還提到以下內容，但第 0 段的提示詞框沒有顯示；以下依燒錄字幕轉錄，與提示詞框的原文分開記錄，沒有併入第 0 段：

```text
一圈賽道、方塊城市、方塊車，
再加上自動駕駛。
```

這段旁白說明基礎版本包含一圈賽道、方塊城市、方塊車與自動駕駛。其他旁白主要是介紹各項效果的名稱與視覺結果。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片依序展示 1 段基礎提示詞與 12 項效果 | 畫面相符 | [原始影片](https://www.facebook.com/reel/4828990394024816) 約 12.5 至 105.5 秒依序顯示第 0 至第 12 段，與說明文所說的 13 段一致；13 段全部標示為「節錄」。 |
| three.js 支援底漆鏡面反射控制與車漆亮光層 | 已查證 | [three.js MeshPhysicalMaterial](https://threejs.org/docs/pages/MeshPhysicalMaterial.html) 說明 clearcoat 可在另一層上加上透明反射層，例如汽車烤漆；specularIntensity 調整非金屬的鏡面反射量，設為 0 時模型實際上是 Lambert 漫反射材質。 |
| 平面反射、自發光與光暈有對應的 three.js 功能 | 已查證 | [three.js Reflector](https://threejs.org/docs/pages/Reflector.html) 可建立像鏡子的平坦反射面；[MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html) 的 emissive 是不受其他光照影響的自發光顏色；[UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html) 的參數包含強度、半徑與限制哪些亮部產生光暈的亮度門檻。文件不會驗證影片所用的特定數值。 |
| three.js 提供 ACES 電影色調映射與曝光設定 | 已查證 | [three.js WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html) 的 toneMapping 選項包含 ACESFilmicToneMapping，toneMappingExposure 設定色調映射的曝光。 |
| 這個賽車遊戲由 AI 依 13 段提示詞以程式碼逐步製成 | 作者自述 | 影片與說明文如此呈現；影片只顯示節錄，沒有顯示 AI 的操作過程或程式碼。結尾旁白說「差別就是這 12 段提示詞」，是指 12 項效果，加上打底的第 0 段共 13 段。未找到作者公開的完整提示詞或此場景的程式碼，本次未重現。 |

⚠️ 引流：說明文要求留言「街景」，作者會提供 13 段提示詞；影片本身只顯示 13 段的節錄，已全部收錄於上方。未找到作者公開的完整提示詞或此場景的程式碼。不需留言即可參考公開的 [three.js MeshPhysicalMaterial](https://threejs.org/docs/pages/MeshPhysicalMaterial.html)、[Reflector](https://threejs.org/docs/pages/Reflector.html)、[UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html) 與 [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html) 文件；這些是其他公開文件，不是作者的原始提示詞。

SkillSpector：沒有執行。影片與說明文沒有提供公開倉庫，也未找到作者為此場景公開的程式碼。

相近條目：SEQ 0203「Omnya Lab：用 Claude 做 3D 別墅時可依序加入的 12 個渲染詞彙」與 SEQ 0204「Clovr Guy：用 6 個渲染步驟讓 Claude 把玩具般的海洋場景變寫實」也是逐步改善 3D 場景，但上傳者、影片與場景不同。同一上傳者的 SEQ 0105「text-to-cad：用文字讓 agent 做 3D／CAD 模型（earthtojake）」介紹的是另一個文字轉 CAD 工具。站內原先沒有這支影片，另立本則。

互動重現：[yuno-threejs-racing-game-prompts-facts](https://wiki.singularityengine.dev/demos/yuno-threejs-racing-game-prompts-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 20、27、34、41、48、55、62、69、76、83、90、97、104 秒，共 13 格，只取上方場景畫面，提示詞原文見本則；略過開場與片尾追蹤畫面；token 用量未提供。

![⚠️ YuNo老師：用 13 段提示詞讓 Three.js 賽車遊戲從積木車變成寫實海濱城市（⚠️ 留言「街景」換完整提示詞）](../assets/gifs/v148-yuno-threejs-racing-game-prompts.gif)

### 0206　⚠️ [ItsFlxkzy：向 Claude 指定六項技術讓玩具射擊遊戲變寫實（⚠️ 追蹤並留言「RELOAD」換完整提示詞）](https://www.itsflxkzy.com/free/reload-prompts/) ⚠️

ItsFlxkzy 的約 32 秒直式 Facebook 影片建議，不要只對 Claude 說「make it realistic」，而是依序指定高多邊形建模、PBR 材質、陰影貼圖、體積霧、破壞物理與子彈時間，讓玩具般的車站射擊場景變得寫實。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・提示詞教學・可信度中（六項技術都是公開文件記載的圖形或遊戲技術，畫面也對得上說明文；是否由 Claude 逐步產生無法獨立查證，作者另說明影片是逐格渲染） | 不適用（提示詞教學；未找到作者為此場景公開的程式碼倉庫） | [影片 162](https://www.facebook.com/reel/1207369115562750/)・[作者公開的六段提示詞指南](https://www.itsflxkzy.com/free/reload-prompts/) |

ItsFlxkzy 上傳的約 32.2 秒直式 Facebook [影片 162](https://www.facebook.com/reel/1207369115562750/)（1080×1920、30 fps、AV1），說明文開頭為「Follow and Comment "RELOAD" and I'll send you all six prompts」，發布時間 2026-12-29 08:46（台北時間）。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/1Fw17zPBqq/，並要求列出影片中的所有建議。

旁白、畫面文字與說明文列出的六項技術及順序一致。說明文補充，PBR 材質會呈現鏽蝕、裸鋼與刮傷的油漆，並請觀眾追蹤後留言「RELOAD」，作者會傳送全部六段提示詞，個人簡介也有連結。兩次轉錄的旁白內容一致；其中一次把第三項技術的一句話寫成「the sun set in」，影片畫面寫的是「lets the sunset in through the broken roof」。

畫面：

- 約 0–2.5 秒：以最終的寫實車站射擊畫面開場。
- 約 2.5–6 秒：切換為方塊玩具機器人，建議不要輸入「make it realistic」，改為指定六項技術。
- 約 6–10 秒：1/6 High-poly modeling，車站、步槍與機器人變成有細節的無紋理模型。
- 約 10–13.3 秒：2/6 PBR materials，加入鏽蝕、刮痕與髒污的表面。
- 約 13.3–15.8 秒：3/6 Shadow mapping，夕陽從破損屋頂照入。
- 約 15.8–18.6 秒：4/6 Volumetric fog，空氣中出現光束。
- 約 18.6–20.4 秒：射擊牆壁，牆壁沒有破裂。
- 約 20.4–23.3 秒：5/6 Destruction physics，射擊使磚塊與碎片飛散。
- 約 23.3–26.3 秒：6/6 Bullet time，鏡頭跟隨子彈飛向機器人，接著爆炸。
- 約 26.3–28.7 秒：對比同一支步槍、同一個機器人在六段提示詞前後的樣子。
- 約 28.7–32 秒：片尾請觀眾留言「RELOAD」，並表示個人簡介也有連結。

**影片中的全部建議（依影片順序）

開頭先提出一項整體建議，再依序介紹六項技術。這七項在影片中都清楚可見，沒有被裁切。不過 Facebook 影片與說明文只列出技術名稱，完整提示詞需要留言才能取得。

1. **不要只對 Claude 說 `make it realistic`，改成指定具體的圖形技術**：說明文稱，只說讓它寫實，只會得到稍微亮一點的玩具；應直接點名以下六項技術。

2. **`High-poly modeling`（高多邊形建模）**：讓車站、步槍和機器人從簡單方塊變成細節豐富的模型；影片約 6 秒起顯示。

3. **`PBR materials`（物理基礎材質）**：在鋼鐵上加入鏽蝕，在油漆上加入刮痕；說明文也提到露出的裸鋼表面。

4. **`Shadow mapping`（陰影貼圖）**：讓夕陽從破損的屋頂照進來，在場景中形成光影。

5. **`Volumetric fog`（體積霧）**：讓空氣中的塵埃顯現出一束束光線。

6. **`Destruction physics`（破壞物理）**：影片指出前四步完成後，射擊牆壁仍不會破裂；加入這項技術後，每顆子彈都能破壞場景。

7. **`Bullet time`（子彈時間）**：讓鏡頭跟著最後一發子彈，以慢動作一路飛向目標。

**作者公開指南中的完整提示詞（Facebook 影片本身未顯示）**

作者在同一支影片的 [YouTube 版本](https://www.youtube.com/watch?v=eDKgKErRB4I) 連到免費公開指南 [Six prompts that turn a toy shooter real](https://www.itsflxkzy.com/free/reload-prompts/)，內有給 Claude Code 的六段提示詞與兩段輔助提示詞。使用前需要一個已能運作的 three.js 遊戲或場景。送出一段、等 Claude 完成並檢查結果後，再送下一段；可把 “rifle”、“robot”、“station” 換成自己遊戲中的物件。如果某一步看起來不對，不要繼續下一步，應把截圖傳給 Claude 並說明問題，例如 “the fog hides the enemy”，因為每一段都建立在前一段之上。效能提示詞用於遊戲變慢時，作者說一般筆電需要用到。

**輔助：開始前的設定**

```text
Keep the gameplay, controls and camera exactly as they are. Only change what I name. After every change, take a screenshot, look at it, and fix what looks wrong before you tell me it's done.
```

**1/6 High-poly modeling**

```text
Rebuild every object with real geometry. Give the rifle a rail, vents, screws, a sight, a magazine and a trigger, and give the hands fingers. Build the robot from separate parts with joints, hoses, bolts and panels. Build the station with brick piers, iron arches, a glass roof, benches and a clock. Bevel every edge so it catches the light. Keep the same layout and the same camera.
```

**2/6 PBR materials**

```text
Give everything physically based materials. Use noise to chip the paint, mostly on the edges, and show bare steel and rust underneath. Rust is rough, worn steel is shiny. Add thin scratches, dirty tiles, broken plaster over brick, and puddles that reflect the scene. Capture a cube map of the station for the reflections.
```

**3/6 Shadow mapping**

```text
Replace the flat light with one low sunset sun. Add a 2048 shadow map for the station and a second, smaller one just for the rifle so its shadows stay sharp. Soften the edges. Make the dirty roof glass block most of the sun and let it through where panes are missing, so patches of light land on the floor. Keep the shadows cool and the sunlight warm.
```

**4/6 Volumetric fog**

```text
Add dust in the air. For each pixel, step along the view ray about 18 times, check the shadow map at each step, and add light only where the sun reaches. Vary the density with 3D noise. Render it at half resolution and blend it over the scene. Add a few hundred tiny dust specks that light up inside the beams.
```

**5/6 Destruction physics**

```text
Make the world break when I shoot it. Swap each brick pier for a broken version when it is hit, and throw instanced bricks, concrete, tiles and glass out from the impact point. Give each piece its own speed, spin, gravity and one bounce, then leave it on the floor. Add dust, sparks and a short camera shake. Let the hanging clock fall.
```

**6/6 Bullet time**

```text
On the last round, slow the world down to about 5% speed and attach the camera to the bullet. Start behind it, swing to the side, then go back behind it for the hit. Spin the bullet, add a faint shock cone, blur the background with depth of field, and use motion blur. End with an explosion and a short flash.
```

**輔助：效能調整**

```text
Measure the frame time of each effect and show me the list. Then bring the slowest ones down (half resolution, fewer steps, fewer lights) until the game runs at 60 fps, without a visible change.
```

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片依序展示六項技術 | 畫面相符 | [原始影片](https://www.facebook.com/reel/1207369115562750/) 從約 6 秒至 26 秒依序顯示 1/6 至 6/6，與旁白、說明文及[作者公開指南](https://www.itsflxkzy.com/free/reload-prompts/)的順序一致。 |
| 增加網格細節與 PBR 材質是常見的 3D 技術 | 已查證 | [Blender 細分曲面文件](https://docs.blender.org/manual/en/4.5/modeling/modifiers/generate/subdivision_surface.html)說明，細分會把網格的面切成較小的面，讓表面看起來更平滑；這是取得精細模型的方法之一，不代表影片使用 Blender。[three.js MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html) 是採用金屬度－粗糙度流程的標準物理基礎材質。 |
| 陰影貼圖與體積散射可產生陰影與光束般的霧 | 已查證 | [three.js LightShadow](https://threejs.org/docs/pages/LightShadow.html) 說明燈光視角的相機，以及查詢陰影貼圖時依深度判斷表面是否在陰影中。[Blender Volume Scatter](https://docs.blender.org/manual/en/4.5/render/shader_nodes/shader/volume_scatter.html) 讓光線穿過體積時散射，常見用途是為場景加霧。 |
| 遊戲可用物理破壞與降低時間速度實作慢動作 | 已查證 | [Unreal Engine Chaos Destruction](https://dev.epicgames.com/documentation/en-us/unreal-engine/chaos-destruction-in-unreal-engine) 是即時的物理與破壞系統。[Unity Time.timeScale](https://docs.unity3d.com/en-us/engine/6000.0/script-reference/unityengine/time/timescale) 說明調整時間流逝速度可用於慢動作；這只證實慢動作的原理，跟隨子彈的鏡頭需要另外實作，也不代表影片使用這兩個引擎。 |
| 這個場景由 Claude 依六段提示詞逐步製成 | 作者自述 | 影片如此呈現，但沒有顯示 Claude 的操作過程或程式碼。只說「make it realistic」只會得到稍微亮一點的玩具，以及使用這六項技術就能得到類似結果，都是作者的說法；本次未重現。 |
| 即時遊戲的效果不如影片，但可接近並維持 60 fps | 作者自述 | [作者公開指南](https://www.itsflxkzy.com/free/reload-prompts/)說明，影片是逐格渲染，每格 8 至 18 個取樣，即時遊戲不會完全相同；最後一段效能提示詞可協助在 60 fps 下接近這個效果。60 fps 未實測。該指南頁面下方另推廣作者付費的 Reel Kit，Facebook 影片本身沒有提到這項產品。 |

⚠️ 引流：說明文要求追蹤並留言「RELOAD」，作者會傳送全部六段提示詞；影片本身清楚列出六項技術，但沒有顯示完整提示詞。不需留言即可從[作者公開指南](https://www.itsflxkzy.com/free/reload-prompts/)取得全部六段與兩段輔助提示詞，上方已收錄。

SkillSpector：沒有執行。影片、說明文與作者公開指南提供的是提示詞，沒有提供此場景的公開程式碼倉庫。

相近條目：SEQ 0203「Omnya Lab：用 Claude 做 3D 別墅時可依序加入的 12 個渲染詞彙」、SEQ 0204「Clovr Guy：用 6 個渲染步驟讓 Claude 把玩具般的海洋場景變寫實」與 SEQ 0205「YuNo老師：用 13 段提示詞讓 Three.js 賽車遊戲從積木車變成寫實海濱城市」也是逐步改善 3D 場景，但上傳者、影片與場景不同。站內原先沒有這支影片，另立本則。

互動重現：[itsflxkzy-claude-shooter-six-tips-facts](https://wiki.singularityengine.dev/demos/itsflxkzy-claude-shooter-six-tips-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 5.5、9.5、13、15.5、18.5、23、26、28.5 秒，共 8 格，呈現玩具版本、六項技術與最後成果；略過片尾留言畫面；token 用量未提供。

![⚠️ ItsFlxkzy：向 Claude 指定六項技術讓玩具射擊遊戲變寫實（⚠️ 追蹤並留言「RELOAD」換完整提示詞）](../assets/gifs/v149-itsflxkzy-claude-shooter-six-tips.gif)

### 0207　⚠️ [Jdlemakesai：用 12 項圖形技術讓 AI 海底潛航場景變寫實（⚠️ 留言「DEEP」換 12 段提示詞）](https://threejs.org/docs/pages/MeshStandardMaterial.html) ⚠️

Jdlemakesai 的約 41 秒直式 Facebook 影片說明，用 AI 做類似 Subnautica 的海底遊戲時，不要只說「Make it realistic」，而是在同一次潛航中依序加入 12 項圖形技術，從沙地、材質、水下光線到海帶、魚群與色調映射。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・提示詞教學・可信度中（各項圖形技術與公開資料大致相符，畫面也對得上說明；法線貼圖的旁白說法略為簡化，是否實際由 AI 逐步產生無法獨立查證） | 不適用（提示詞教學；未找到作者為此場景公開的程式碼倉庫） | [影片 163](https://www.facebook.com/reel/4034455376849313/)・[three.js MeshStandardMaterial 文件](https://threejs.org/docs/pages/MeshStandardMaterial.html) |

Jdlemakesai 上傳的約 41.1 秒直式 Facebook [影片 163](https://www.facebook.com/reel/4034455376849313/)（1080×1920、30 fps、AV1），發布時間 2026-12-28 20:11（台北時間）。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/1GZjG3ahpy/。

說明文寫著「Same dive, twelve graphics terms later. Which one made the biggest difference?」，並請觀眾留言「DEEP」取得全部 12 段提示詞；標籤為 #aitips、#gamedesign、#graphicdesign。影片與說明文都只提到 AI，沒有指明使用哪個 AI 工具或遊戲引擎。第一次 faster-whisper 轉錄幾乎沒有辨識出內容；分段重新轉錄後，結合 Facebook 自動字幕與畫面文字核對。

畫面：

- 約 0–2.5 秒：以完成的深海水下潛水器場景開場。
- 約 2.5–5 秒：從較暗的完成畫面切到色彩平淡、造型簡單的卡通海底，並把「Make it realistic」畫上刪除線。
- 約 5–9 秒：畫面分成 12 個直條，每個直條累積多一項效果。
- 約 9–11 秒：1 of 12 Procedural Noise，打破單調的沙地，讓沙面出現色澤與紋理變化。
- 約 11–13.5 秒：2 of 12 Normal Mapping，讓海底看起來有沙紋；旁白說這種效果把波紋壓進海底。
- 約 13.5–16 秒：3 of 12 Metallic Roughness，讓原本像塑膠的潛水器看起來像烤漆鋼鐵。
- 約 16–18.5 秒：4 of 12 Light Absorption，表示紅光最先被水吸收；旁白說它把單純的藍色變成深水的感覺。
- 約 18.5–20.5 秒：5 of 12 Water Caustics，在沙地上投射晃動的網狀光紋。
- 約 20.5–22 秒：6 of 12 Vertex Animation，讓海帶隨水流擺動。
- 約 22–25 秒：7 of 12 Boids，讓 400 條魚形成一個魚群一起游動。
- 約 25–27.5 秒：8 of 12 Subsurface Scattering，讓水母看起來像從內部透出光。
- 約 27.5–29 秒：9 of 12 God Rays，讓陽光從水面射入水中，形成一道道光束。
- 約 29–31.5 秒：10 of 12 Particle Snow，在水中加入飄浮的細小顆粒，增加水體的存在感。
- 約 31.5–33.5 秒：11 of 12 Volumetric Spotlights，讓潛水器燈光在黑暗中形成明顯光束；此段的燈光有些過曝。
- 約 33.5–36 秒：12 of 12 Filmic Tone Mapping，保留燈光的光暈並降低過曝；旁白說它避免燈光亮到失去細節。
- 約 36–37.5 秒：以移動分隔線對比原始場景與加入 12 項技術後的同一次潛航。
- 約 37.5–41 秒：黑暗深海中出現大型生物輪廓，片尾顯示「Comment DEEP / for all 12 prompts」與「Follow jdle.ai」。

**影片中的 12 項圖形技術（依影片順序）

開頭顯示「We tried to make Subnautica, with AI」，接著把「Make it realistic」畫上刪除線，並寫著「got us this」，表示只要求寫實只會得到簡陋的場景。作者建議改用 12 項圖形技術，畫面寫著「12 graphics terms / one more in every strip」，每個直條畫面比前一條多加一項。以下完整收錄 12 項的名稱與畫面說明，並補上旁白內容。這些是畫面標題，不是作者的完整提示詞；完整提示詞需要留言才能取得。

1. **Procedural Noise（程序化雜訊）**— `Breaks up the flat sand`：打破單調的沙地，讓沙面出現色澤與紋理變化。
2. **Normal Mapping（法線貼圖）**— `Ripples on the sea floor`：讓海底看起來有沙紋；旁白說這種效果把波紋壓進海底。
3. **Metallic Roughness（金屬度與粗糙度）**— `Painted steel, not plastic`：讓原本像塑膠的潛水器看起來像烤漆鋼鐵。
4. **Light Absorption（光線吸收）**— `Red dies first`：表示紅光最先被水吸收；旁白說它把單純的藍色變成深水的感覺。
5. **Water Caustics（水下焦散）**— `Dancing light on the sand`：在沙地上投射晃動的網狀光紋。
6. **Vertex Animation（頂點動畫）**— `The kelp sways`：讓海帶隨水流擺動。
7. **Boids（群體模擬）**— `400 fish, one school`：讓 400 條魚形成一個魚群一起游動。
8. **Subsurface Scattering（次表面散射）**— `Jellyfish glow from inside`：讓水母看起來像從內部透出光。
9. **God Rays（光束）**— `Sun through the surface`：讓陽光從水面射入水中，形成一道道光束。
10. **Particle Snow（懸浮粒子）**— `Water you can feel`：在水中加入飄浮的細小顆粒，增加水體的存在感。
11. **Volumetric Spotlights（體積聚光燈）**— `Beams cut the dark`：讓潛水器燈光在黑暗中形成明顯光束；此段的燈光有些過曝。
12. **Filmic Tone Mapping（電影感色調映射）**— `Saves the glow`：保留燈光的光暈並降低過曝；旁白說它避免燈光亮到失去細節。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片在同一次潛航中依序展示 12 項圖形技術 | 畫面相符 | [原始影片](https://www.facebook.com/reel/4034455376849313/) 從約 9 秒至 36 秒依序顯示 1 of 12 至 12 of 12，接著對比原始與最終畫面，與說明文的 12 項一致。 |
| 程序化雜訊、法線貼圖及金屬度與粗糙度可改變表面外觀 | 已查證 | [Blender Noise Texture](https://docs.blender.org/manual/en/4.5/render/shader_nodes/textures/noise.html) 會計算 Perlin 雜訊，可疊加多層越來越細的細節。[three.js MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html) 說明法線貼圖改變每個像素的受光方式，並不改變表面的實際形狀；因此旁白說它把波紋「壓進」海底，是簡化的說法。同一文件也定義 metalness 控制材質的金屬程度，roughness 控制表面看起來的粗糙程度。 |
| 水會吸收紅光，水面折射可形成焦散 | 已查證 | [美國國家海洋暨大氣總署 NOAA](https://oceanservice.noaa.gov/facts/oceanblue.html) 說明海水會吸收光譜中的紅色部分，留下藍色的光。[焦散](https://en.wikipedia.org/wiki/Caustic_(optics))是光線經曲面反射或折射後集中形成的光紋。 |
| 頂點著色器、Boids 與次表面散射是既有的圖形或模擬技術 | 已查證 | [頂點著色器](https://en.wikipedia.org/wiki/Vertex_shader)可處理並變形幾何資料；[Boids](https://en.wikipedia.org/wiki/Boids)是 Craig Reynolds 在 1986 年開發、用於模擬鳥群等群體運動的演算法；[次表面散射](https://en.wikipedia.org/wiki/Subsurface_scattering)是光線進入半透明物體內部、散射後再從表面射出的現象。影片中 400 條魚的數量未逐一核對。 |
| 光束、粒子系統與電影感色調映射有對應的渲染方法 | 已查證 | [NVIDIA GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-ii-light-and-shadows/chapter-13-volumetric-light-scattering-post-process) 介紹 god rays 等光束的渲染；[粒子系統](https://en.wikipedia.org/wiki/Particle_system)以大量微小物件模擬自然現象；[Blender Volume Scatter](https://docs.blender.org/manual/en/4.5/render/shader_nodes/shader/volume_scatter.html) 說明光線穿過體積時會散射；[Blender 色彩管理](https://docs.blender.org/manual/en/4.5/render/color_management.html)說明顯示轉換會壓縮色彩以符合裝置範圍，Filmic 也可用來呈現類似底片的外觀。 |
| 作者用 AI 製作這個海底遊戲畫面，並在同一次潛航測試 12 項技術 | 作者自述 | 旁白如此表示，但影片沒有顯示 AI 的操作過程、提示詞原文或程式碼，也沒有證明這是可遊玩的遊戲。只說「Make it realistic」就會得到簡陋場景，以及這 12 項技術能讓其他場景得到類似結果，都是作者的說法；本次未重現。 |

⚠️ 引流：影片、旁白與說明文要求留言「DEEP」，作者會傳送全部 12 段提示詞，片尾也請觀眾追蹤 jdle.ai。12 項技術名稱與簡短說明都清楚顯示在影片中，已全部收錄於上方。本次未能讀取 jdle.ai，也未找到作者公開的這 12 段提示詞或此場景的程式碼。不需留言即可參考公開的 [three.js MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html)、[NVIDIA 光束渲染教學](https://developer.nvidia.com/gpugems/gpugems3/part-ii-light-and-shadows/chapter-13-volumetric-light-scattering-post-process)與 [Blender 色彩管理](https://docs.blender.org/manual/en/4.5/render/color_management.html)；這些是其他公開文件，不是作者的原始提示詞。

SkillSpector：沒有執行。影片與說明文沒有提供公開倉庫，也未找到作者為此場景公開的程式碼。

相近條目：SEQ 0204「Clovr Guy：用 6 個渲染步驟讓 Claude 把玩具般的海洋場景變寫實」也是海洋相關場景，但 0204 呈現的是海面上的快艇。SEQ 0203、0205 與 0206 同樣以具體技術逐步改善 3D 場景。這些條目的上傳者、影片與場景都不同。站內原先沒有這支影片，另立本則。

互動重現：[jdlemakesai-underwater-twelve-graphics-terms-facts](https://wiki.singularityengine.dev/demos/jdlemakesai-underwater-twelve-graphics-terms-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 5.2、10、12.5、15、17.5、20、21、23.5、26、28.5、30.5、33、35、37 秒，共 14 格，呈現分段預覽、12 項技術與前後對比；略過片尾留言畫面；token 用量未提供。

![⚠️ Jdlemakesai：用 12 項圖形技術讓 AI 海底潛航場景變寫實（⚠️ 留言「DEEP」換 12 段提示詞）](../assets/gifs/v150-jdlemakesai-underwater-twelve-graphics-terms.gif)

### 0208　⚠️ [Han Tran：用 Claude 與 Higgsfield 分六步改善滑板遊戲畫面（⚠️ 留言「GAME」換完整提示詞）](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent) ⚠️

Han Tran 的約 32 秒直式 Facebook 影片是 Higgsfield 合作內容，展示城市高空的水上滑板場景如何從灰色方塊，依序經過建立場景、水面光澤、水花、單側打光、細緻紋理與音效六個步驟改善，後半段示範把 Higgsfield MCP 連到 Claude。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流・付費合作・提示詞教學・可信度中（貼文標有 #HiggsfieldPartner；Higgsfield 確實能連接 Claude，但官方目前文件所述的 Claude 連接方式與影片不同，場景是否逐步由 AI 產生無法獨立查證） | 不適用（產品合作教學；未找到作者為此場景公開的程式碼倉庫） | [影片 164](https://www.facebook.com/reel/1849846896778549/)・[Higgsfield 官方連接說明](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent) |

Han Tran 上傳的約 31.9 秒直式 Facebook [影片 164](https://www.facebook.com/reel/1849846896778549/)（1080×1920、30 fps、AV1），發布時間 2026-12-29 12:56（台北時間）。Brian 在 2027-01-02 直接在對話傳來分享連結 https://www.facebook.com/share/r/1Cccngde7e/。

貼文說明列出相同的六個步驟，並稱全部以 Claude Opus 5.6＋Higgsfield 製作，標有 #HiggsfieldPartner 與 #HiggsfieldCreator，因此本則視為付費合作內容。faster-whisper 轉錄、Facebook 自動字幕與畫面文字已互相核對。

畫面：

- 約 0–1.5 秒：以紅髮女孩在城市高空的水帶上滑板的完成畫面開場。
- 約 1.5–5.5 秒：切到灰色方塊的城市與簡易角色，說明只說「make it realistic」沒有用，建議改用六段提示詞。
- 約 5.5–7.5 秒：1/6 Scene Construction（Build the city and the track），先用簡單方塊建立城市與賽道。
- 約 7.5–8.5 秒：2/6 Material Shading（Make the water glossy），讓水面變得光滑有光澤，能映出光線。
- 約 8.5–10 秒：3/6 Wake Simulation（Throw spray off the board），讓滑板划過水面時向兩側濺起水花。
- 約 10–11 秒：4/6 Key Lighting（Add lighting from one side），從單側打光，形成明暗對比，讓畫面更有深度。
- 約 11–13.5 秒：5/6 Procedural Textures（Add details with Higgsfield），用 Higgsfield 加入細緻紋理，讓城市建築出現窗戶與表面細節。
- 約 13.5–16 秒：6/6 Sound Effects（Sync wind, water & wheel sounds with Higgsfield），最後用 Higgsfield 加入與畫面同步的風聲、水聲與滑板輪聲。
- 約 16–18 秒：以「Same girl, 6 prompts later.」對比完成版與簡易版。
- 約 18–24.5 秒：示範在 Claude 開啟 Plugins、搜尋 Higgsfield 並新增，接著顯示授權視窗。
- 約 24.5–26 秒：在 Claude 輸入框貼上附有參考圖的提示詞，模型顯示為 Opus 5.6 High。
- 約 26–28.5 秒：再次呈現紋理、光線與效果的變化，建議一次改善一項。
- 約 28.5–32 秒：片尾顯示「Comment GAME」，請觀眾留言以取得提示詞與設定步驟。

**影片中的 6 個步驟（依影片順序）**

開頭先呈現完成的滑板畫面，再切到灰色方塊版本；旁白說只要求「make it realistic」無法改善，建議改用六段提示詞。以下是影片畫面標題，說明合併了旁白與貼文說明。

1. **Scene Construction（場景建構）**— `Build the city and the track`：先用簡單方塊建立城市與賽道。
2. **Material Shading（材質著色）**— `Make the water glossy`：讓水面變得光滑有光澤，能映出光線。
3. **Wake Simulation（尾跡模擬）**— `Throw spray off the board`：讓滑板划過水面時向兩側濺起水花。
4. **Key Lighting（主光）**— `Add lighting from one side`：從單側打光，形成明暗對比，讓畫面更有深度。
5. **Procedural Textures（程序化紋理）**— `Add details with Higgsfield`：用 Higgsfield 加入細緻紋理，讓城市建築出現窗戶與表面細節。
6. **Sound Effects（音效）**— `Sync wind, water & wheel sounds with Higgsfield`：最後用 Higgsfield 加入與畫面同步的風聲、水聲與滑板輪聲。

**作者公開的提示詞原文**

六個步驟各自的完整提示詞沒有顯示；作者要求留言「GAME」才會告知在哪裡取得完整提示詞與設定步驟。以下兩段是本次能讀到的公開原文。

貼文說明提供的起始指示，重點是一次只改一項：

```text
Start with simple blocks, then improve one thing at a time. After each step, show me the clip and wait for my OK.
```

影片約 25–26 秒在 Claude 輸入框顯示的提示詞，附有一張角色參考圖：

```text
Make a game clip: a girl skateboards down a thin ribbon of water, high above a city. Use Higgsfield for the character.
```

**影片後半段的連接與使用步驟**

1. **連接 Higgsfield MCP**：若想做這種程度的遊戲，先把 Higgsfield MCP 連到 Claude。
2. **開啟 `Plugins`**：進入 Claude，從側邊欄開啟 `Plugins`。
3. **搜尋並新增 Higgsfield**：搜尋 `Higgsfield`，選擇 `Higgsfield AI`，點擊 `Add`；影片接著顯示授權視窗。
4. **貼上提示詞**：貼上提示詞，再一次只改善一項，例如紋理、光線與效果（`Texture, lighting, effects`）。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片依序展示六個改善步驟 | 畫面相符 | [原始影片](https://www.facebook.com/reel/1849846896778549/) 從約 5.5 秒至 16 秒依序顯示 1/6 至 6/6，與貼文說明的六個步驟一致。第 5 步標題是 `Procedural Textures`，說明寫的是用 Higgsfield 加入細節；影片沒有說明這些紋理實際如何產生。 |
| 可在 Claude 的 Plugins 搜尋並新增 Higgsfield | 部分相符 | [Higgsfield 官方連接說明](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent)確認 Higgsfield 可連接 Claude，但目前寫的 Claude 做法是在 Connectors 新增自訂連接器，網址為 `https://mcp.higgsfield.ai/mcp`；從 Plugins 新增 Higgsfield 外掛則列在 ChatGPT 與 Cursor 之下。官方說明也指出需要有效的 Higgsfield 訂閱，部分生成會扣除點數。影片發布於 2026-12-29，差異可能來自當時的介面或版本，本次未實際連接。 |
| Higgsfield MCP 可產生影像、3D 模型與音效 | 已查證 | [Higgsfield 官方連接說明](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent)列出可產生圖片、影片、3D 模型與音訊，並可用 `/sfx` 為完成的影片產生音效。這只證實工具有這些功能，不代表此片的紋理與音效確實如此產生。 |
| Claude Opus 5.6 是已發布的模型 | 已查證 | [Claude 官方模型文件](https://platform.claude.com/docs/en/models/opus-5-6/overview)記載 Claude Opus 5.6 於 2026-12-21 發布，適用於長時間的代理程式開發與知識工作。 |
| 水面光澤與程序化紋理是常見的 3D 技術 | 已查證 | [three.js MeshPhysicalMaterial](https://threejs.org/docs/pages/MeshPhysicalMaterial.html) 提供可套用於潮濕表面的清漆反射層；[Blender Noise Texture](https://docs.blender.org/manual/en/4.5/render/shader_nodes/textures/noise.html) 可產生多層細節的程序化雜訊紋理。影片未說明使用哪個遊戲引擎。 |
| 這個遊戲片段全部由 Claude Opus 5.6 與 Higgsfield 以六段提示詞製成 | 作者自述 | 貼文說明如此表示。影片只顯示一則輸入提示詞的畫面，沒有顯示其餘生成過程或程式碼；畫面中的提示詞也稱它為「game clip」，沒有展示可遊玩的遊戲。一次只改一項並等待確認，是作者建議的工作方式；本次未重現。 |

⚠️ 引流：貼文說明要求留言「GAME」，作者會回覆在哪裡取得完整提示詞與設定步驟；片尾也顯示相同要求。六個步驟與兩段公開提示詞已全部收錄於上方。未找到作者公開的其餘完整提示詞或此場景的程式碼。不需留言即可參考 [Higgsfield 官方連接說明](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent)；這不是作者的完整提示詞。本片另標有 #HiggsfieldPartner。

SkillSpector：沒有執行。影片與說明文沒有提供公開倉庫，也未找到作者為此場景公開的程式碼。

相近條目：SEQ 0104「Higgsfield＋Fable 5.2：宣稱 3.5 小時做出射擊遊戲模型（Blender／UE5）」與 SEQ 0111「Higgsfield X Fable 剪輯廣告（付費合作）」也介紹 Higgsfield，但內容不同。SEQ 0203 至 0207 同樣逐步改善 3D 場景，上傳者、影片與場景都不同。站內原先沒有這支影片，另立本則。

互動重現：[han-tran-higgsfield-skateboard-six-steps-facts](https://wiki.singularityengine.dev/demos/han-tran-higgsfield-skateboard-six-steps-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 3.5、6.5、8、9、10.5、12.5、15.5、17 秒，共 8 格，只取上方場景，呈現簡易版、六個步驟與前後對比；略過講者畫面、後段連接推廣畫面與片尾留言畫面；token 用量未提供。

![⚠️ Han Tran：用 Claude 與 Higgsfield 分六步改善滑板遊戲畫面（⚠️ 留言「GAME」換完整提示詞）](../assets/gifs/v151-han-tran-higgsfield-skateboard-six-steps.gif)

### 0209　[Giochi Academy：宣稱以 Opus 5.6 將 AI 生成影片重建為三個 3D 場景](https://platform.claude.com/docs/en/models/opus-5-6/overview)

Giochi Academy 上傳的約 69 秒橫式 Facebook 影片，將創作者遊戲中使用的 AI 生成影片，與創作者聲稱由 Opus 5.6 根據這些畫面建立的 3D 場景並排對比。內容涵蓋老房子、網咖與另一個室內空間，影片沒有提供教學提示詞或要求留言。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 3D 成果展示・可信度中（畫面確實並排呈現影片與相似的 3D 場景，Opus 5.6 官方也提到 3D 與視覺能力提升；是否實際由 Opus 5.6 完成，以及人工介入程度，無法獨立查證） | 不適用（成果展示；未找到此場景的公開程式碼倉庫） | [影片 165](https://www.facebook.com/reel/3853097424855037/)・[Claude Opus 5.6 官方文件](https://platform.claude.com/docs/en/models/opus-5-6/overview) |

Giochi Academy 上傳的約 68.7 秒橫式 Facebook [影片 165](https://www.facebook.com/reel/3853097424855037/)（1920×1080、30 fps、AV1），發布時間 2027-01-01 16:40（台北時間）。Brian 在 2027-01-02 直接在對話傳來 https://www.facebook.com/reel/3853097424855037。

取得的 Facebook 資料沒有貼文說明。影片旁白為中文，開頭說製作這支影片時手心一直冒汗；結尾認為，當 AI 能力從生成像素走向建模還原，世界恐怕會迎來巨變。影片中段多為搭配音樂的場景展示。語音轉錄有不少錯字，內容以畫面字幕為準。未找到更早的原始發布頁面，因此以 Giochi Academy 記錄上傳者。

畫面：

- 約 0–7.5 秒：左側為標示「AI 生成的视频」的網咖畫面，一名戴耳機的女子正在吃泡麵；右側為線框與灰色模型，隨後切到其他場景的對比。
- 約 7.5–13.5 秒：對比椅子上放著耳機的畫面；旁白說明左側是自己遊戲使用的 AI 影片素材，右側是讓 Opus 5.6 根據影片畫面製作的建模錄影。
- 約 13.5–25 秒：老房子的夜間外觀、線框、掀開屋頂的俯視圖，以及進入室內的鏡頭。
- 約 25–34 秒：網咖的 AI 影片與對應的 3D 場景。
- 約 34–44 秒：另一個室內房間，穿插線框、灰色模型與掀開屋頂的書店般空間；其中復原的人物模型較為粗糙。
- 約 44–50.5 秒：女子躺臥的 AI 影片，接著展示三個場景中的各種物件；字幕說能用 AI 做出來的畫面，Opus 5.6 就能還原。
- 約 50.5–57.5 秒：以線框和完成畫面的分割對比呈現街道，並列出遊戲、VR、文旅、會展、建築、家裝等應用領域。
- 約 57.5–68.7 秒：對比老房子夜景、線框與完成的建模畫面，最後鏡頭走向舊建築的門口；結尾談 AI 從生成像素走向建模還原。

**影片中沒有教學步驟或提示詞清單**

這支影片是成果展示。以下依畫面首次出現的順序列出「Opus 5.6 建模」的全部標籤；這些是展示畫面的標示，不是作者提供的完整操作流程。

1. **`线框`**（線框）：展示場景的網格結構。
2. **`一件一件摆进去`**（逐一放入物件）：以灰色無材質模型顯示建築與室內物品。
3. **`上材质`**（套用材質）：加入牆面、家具與其他物件的顏色和紋理。
4. **`开灯`**（開啟燈光）：顯示夜間或室內的照明效果。
5. **`掀开屋顶`**（掀開屋頂）：從上方移除屋頂或天花板，露出室內配置。
6. **`走进去`**（走入場景）：鏡頭進入建築內部，呈現房間與走道。
7. **`三处场景里的东西`**（三個場景中的物件）：把三個場景中的杯子、椅子、工具等物件集中排列展示。

**影片列出的應用領域**

畫面字幕列出「游戏、VR、文旅、会展、建筑、家装……」，即遊戲、VR、文化旅遊、會展、建築與居家裝修。

查證（2027-01-02 台北時間）：

| 主張 | 結果 | 說明 |
| --- | --- | --- |
| 影片並排呈現標示為 AI 生成的影片與相似的 3D 場景 | 畫面相符 | [原始影片](https://www.facebook.com/reel/3853097424855037/) 以兩種標籤區分畫面，開場對比網咖與椅子上的耳機，後半段展示三個場景中的物件。這些畫面只能證明兩種影像相似，不能證明建模由誰完成。 |
| Claude Opus 5.6 已發布，官方稱其 3D 與視覺能力提升 | 已查證 | [Claude 官方模型文件](https://platform.claude.com/docs/en/models/opus-5-6/overview)記載 Opus 5.6 於 2026-12-21 發布；[Anthropic 發布公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)提到視覺與空間理解能力提升，更擅長建立模擬與視覺化作品。 |
| Claude Opus 5.6 的模型輸入為文字與圖片 | 已查證 | [Claude 官方模型文件](https://platform.claude.com/docs/en/models/opus-5-6/overview)將輸入與輸出列為文字和圖片轉文字，未列出直接輸入影片。影片說是「根据视频画面」建模，但未說明如何把影片畫面交給模型；可能是截取畫面影格，這點無法確認。 |
| 三個 3D 場景由 Opus 5.6 根據創作者的 AI 影片素材建成 | 作者自述 | 影片如此表示，但沒有顯示提示詞、模型操作過程、使用的 3D 軟體、耗時或人工修改程度。左側素材是 AI 生成的影片，也只依影片標示記錄。 |
| 能用 AI 做出來的畫面，Opus 5.6 都能還原 | 作者自述 | 這是創作者的概括說法，影片只展示三個場景；其中人物模型明顯比環境粗糙。未進行尺寸或幾何準確度測試，本次也未重現。 |

未標示 ⚠️：影片沒有要求留言換取資料。可參考公開的 [Claude Opus 5.6 官方文件](https://platform.claude.com/docs/en/models/opus-5-6/overview)與 [Anthropic 發布公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。

SkillSpector：沒有執行。影片沒有提供公開倉庫或程式碼。

相近條目：SEQ 0208「Han Tran：用 Claude 與 Higgsfield 分六步改善滑板遊戲畫面」也使用 Claude Opus 5.6，但方向相反，是從簡單方塊逐步建立並美化場景。SEQ 0188「Lê Quốc Nghĩa：Opus 5.6 3D Studio 的 12 個寫實 3D repo（原作者 Alex @de1lymoon）」介紹的是 3D 工具。站內原先沒有這支影片，另立本則。

互動重現：[giochi-academy-opus-video-to-3d-facts](https://wiki.singularityengine.dev/demos/giochi-academy-opus-video-to-3d-facts/)（查核卡，可依查證結果篩選各項主張；不會執行原場景或下載資料）。GIF：約 0.5、1.5、4.5、12、16、20、28、38、50、64 秒，共 10 格，呈現 AI 影片與 3D 模型的對比及各種建模畫面；token 用量未提供。

![Giochi Academy：宣稱以 Opus 5.6 將 AI 生成影片重建為三個 3D 場景](../assets/gifs/v152-giochi-academy-opus-video-to-3d.gif)
