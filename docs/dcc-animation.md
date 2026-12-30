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
