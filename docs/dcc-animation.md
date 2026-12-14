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
