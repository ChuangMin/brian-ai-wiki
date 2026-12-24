# 金融與交易

中文 | [English](../en/docs/finance-trading.md)

[回首頁](../README.md)

交易圖表、財務 Claude 技巧，以及交易機器人導流片

### [TradingView K 線回放動畫](https://www.facebook.com/reel/1632204671708366)

用 Bar Replay 錄成帶標註的 K 線回放動畫

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 3](https://www.facebook.com/reel/1632204671708366) |

用 TradingView 的 Bar Replay 高速重播行情並螢幕錄影，疊上 Premium／Discount 分區、成交量分布、Buy/Sell 與 TP 標籤和狀態面板；可改用 canvas 自己做成 HTML

這支的 canvas 重現在本倉庫：[K 線回放圖表演示](../demos/chart-replay/index.html)。

![K 線逐根回放、Premium/Discount 半透明色帶、右側成交量分布直方圖與狀態面板即時更新；可用 Canvas 2D 逐幀畫蠟燭 + 疊加矩形區塊重現](../assets/gifs/v03-tradingview-bar-replay-chart.gif)

K 線逐根回放、Premium/Discount 半透明色帶、右側成交量分布直方圖與狀態面板即時更新；可用 Canvas 2D 逐幀畫蠟燭 + 疊加矩形區塊重現

### [財務人員的 25 個 Claude 技巧](https://www.facebook.com/reel/1411775787706586)

財務人員用 Claude 處理 Excel 與報表的 25 招

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| — | — | [影片 12](https://www.facebook.com/reel/1411775787706586) |

Nicolas Boucher 整理，分五類：Claude in Excel（儲存格引用、解釋公式、找 #REF、預算差異、對帳、三表模型、PDF 抽表）、Dashboard（Styles、一客戶一 Project、Artifact 互動儀表板、KPI 追溯）、Claude Cowork（只開專用資料夾的最小權限、先列計畫等核准再動檔案、批次改名、截圖轉 Excel）、最佳實務（Opus／Sonnet／Haiku 分工、XML 標籤、防幻覺驗證、直接產出 XLSX／PPT、用 Claude Code 自動化報表）。配樂：女聲 EDM／House，無法辨識曲名

### [⚠️ AI 交易機器人導流片（反面教材）](https://www.facebook.com/reel/1893910828071251) ⚠️

用假獲利畫面導流的 AI 交易影片，反面教材

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流 | — | [影片 13](https://www.facebook.com/reel/1893910828071251) ⚠️ |

Tauhid 2.0 宣稱「給 Grok Bot 53 美元自動調槓桿」，畫面從 $54.76 漲到 $3,874.56、勝率 68%、平均 67.5 倍槓桿。但沒有任何真實交易所或 Grok 介面、權益曲線完全沒回撤、平倉還會噴彩帶，幾乎確定是 AE 動畫；「私訊 GROK BOT」是典型課程／單子群導流。配樂：駭客風 synthwave

![暗綠玻璃擬態交易儀表板：權益曲線繪製、交易 log 捲動、底部角色卡輪流高亮，中途彩帶粒子爆發＋獲利彈窗；可用 Canvas 折線動畫 + canvas-confetti 重現（內容本身為假獲利，僅參考 UI）](../assets/gifs/v13-trading-dashboard-concept-ui.gif)

暗綠玻璃擬態交易儀表板：權益曲線繪製、交易 log 捲動、底部角色卡輪流高亮，中途彩帶粒子爆發＋獲利彈窗；可用 Canvas 折線動畫 + canvas-confetti 重現（內容本身為假獲利，僅參考 UI）

### [ALGORY：「打造自動化避險基金第 289 天」](https://algory.app/) ⚠️

用基因演算法產生 MT5 交易機器人的付費軟體；新片用 Goldman 限制 AI 寫程式工具當引子

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| ⚠️ 引流 | — | 截圖（Tommy Vaga）；影片 94 |

Tommy Vaga（應即 VagaFX 的 Tomas Edgar）賣的 Windows 軟體：用基因演算法讓策略分 Consistency／Growth 兩族繁殖約 20 代，以沒看過的 30% 歷史資料做樣本外測試、再跟 MT5 逐筆比對，存活者匯出成 MetaTrader 5 機器人，原型有 Multi Signal、Breakout Hunter、Reversion 等。官網自己寫「Algory 不會幫你交易」，作者也承認「避險基金」只是文字遊戲。

2026-11-13 05:12 Asia/Taipei 他又上傳一支約 36 秒的直式 Reel（⚠️ [reel/1127435123333312](https://www.facebook.com/reel/1127435123333312)；Brian 於 2026-11-14 從電腦傳來）。前半段是科幻交易 HUD 動畫（畫面上有 NOVAKINE、MERIDYX、VANTIX、VOLTAQ、TERRADEPTH、HALCYX、SYNAPTRA 等標題），例如 MERIDYX 出現 +$1,286,764、VANTIX 出現 +$143,240.46 與截斷的錢包位址，這些數字是動畫，不是實盤損益。中段切到紅色 Algory 介面：策略點圖（畫面可見 MULTI_SIGNAL、BREAKOUT_HUNTER、MEAN_REVERTER、PATTERN_SPOTTER、LEVEL_TRADER 等）、約 20 代的權益曲線、generation 20 的 forward test，以及標成 overfit or decayed 的篩選。片尾官網大標「Trading strategies that survive live」，並附「Trading leveraged products carries a high risk of loss. Backtested results are not a guide to future returns.」。

開頭用 2026-11-02 Bloomberg 報導當引子。畫面出自 2026-11-04 FStech 轉寫（Jonathan Easton，[Goldman Sachs restricts AI coding tools for traders and bankers](https://www.fstech.co.uk/fst/Goldman_Sachs_Restricts_AI_Coding_Tools_For_Traders_And_Bankers.php)）：Bloomberg（Todd Gillespie，2026-11-02）寫的是高盛限制進階 AI 寫程式工具（點名 Claude Code、GitHub），量化策略人員（strats）仍可使用。旁白把事情說成 stopped traders using AI tools，說明文則寫 Goldman pulled AI coding tools from its traders and bankers, and only engineers keep them，都說得過滿。

說明文又寫 Comment ALGO and I'll send you the link to breed your own bots with zero AI——留言關鍵字換連結，故保留 ⚠️。同一則說明文寫 zero AI，畫面卻疊「use machine learning」；基因演算法本身就是機器學習的一種，這裡的 zero AI 應讀成「不用 LLM」，不是完全沒用機器學習。把最近幾個月資料全程留白、最後再做 forward testing，是真實的驗證作法，但過關也不等於「survive live」，更不能當成實盤保證。回測不代表未來，請比照 Tauhid 2.0 存疑。

互動重現：[trading-hud-ui](https://wiki.singularityengine.dev/demos/trading-hud-ui/)（UI 設計參考，非交易工具；可切換數個虛構 HUD 面板，數字皆為隨機示範，不會連網）。先前截圖配樂：ayaibrahimx 原聲；本則新片未標配樂。GIF：0:20–0:26 的 Algory 介面，已避開前半段 HUD 美元數字與截斷錢包。

![0:20–0:26 的 Algory 介面，已避開前半段 HUD 美元數字與截斷錢包](../assets/gifs/v89-algory-ui.gif)

### [Grok Desk：6 個 AI agent 的 BTC 交易終端](https://x.com/marlenuii/status/2115396645131022816)

六個 AI agent 交易 BTC 的概念動畫介面

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 概念動畫 | — | 截圖（DeepRepo.ai） |

作者留言標明出處是 @Marlenuii（本 wiki 港口動畫、Claude Code vs Blender 的作者）：TAKER、SPOTTER、EDGE、CLOSER、PRIOR、KELLY 六個 agent 圍著中央反應爐，搭配 18 個資料訊號與即時盤面。這是設計好的動畫概念，不是可用的產品；Grok Bot 目錄上確實有類似分工的 Poly 範本（paper-first、先模擬盤的 Polymarket BTC 5 分鐘漲跌盤），可參考但別當成這支影片的實作

### 0182　[Finance With Prabhu：Phoenix Screener 的 Option Buyer & Seller Radar（印度 F&O 選擇權買方／賣方雷達）](https://phoenixscreener.com/option-radar)

Finance With Prabhu 的約 26 秒直式 Reel，介紹印度 NSE 股票選擇權工具 Phoenix Screener 的「Option Buyer & Seller Radar」：說明文說它能在幾秒內掃描 218 檔 F&O 股票，分成適合買選擇權與適合賣選擇權兩份清單，附 IV 百分位與 OI 分析、滿分 10 分的分數，以及每一檔被選上的理由。畫面是對著桌上多台螢幕拍的實拍：開頭是「Today's flow」的 F&O 個股路徑圖，接著是紅綠色的格子牆與 Phoenix Screener 左側選單（Dashboard、Algo Bots、Paper Trading、Genie、Market Pulse、FII DI Data、F&O Ban List 等），之後是 Money Flow／Follow the Money 的資金流向圖，以及 TradingView 的 K 線圖。整支影片都疊著「Link in BIO」字樣，但說明文沒有留言換連結，所以不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 產品介紹・部分可查證（Phoenix Screener 官網確有 Option Buyer / Seller Radar 頁面，218 檔 F&O、兩份清單、IV 百分位、OI、滿分 10 分、列出理由、會員盤中每分鐘更新都與官網說明相符；影片是對螢幕實拍，畫面模糊，看不出雷達清單本身；說明文沒有提到 AI，雷達是規則式篩選器） | 不適用（沒有連結倉庫） | [影片 138](https://www.facebook.com/reel/3555672711308076) |

Finance With Prabhu 上傳的約 26.1 秒直式 Facebook Reel（1080×1920、AV1；info.json 的 timestamp 為 1797902313，即 2026-12-22 09:18:33 Asia/Taipei；upload_date 欄為 20261222；擷取時標題欄寫 1.5K views · 26 reactions）。Brian 在 2026-12-24 08:31 從手機傳來分享連結 https://www.facebook.com/share/r/1D5MoCEuuX/，沒有經 LINE；解析後的 Reel id 為 3555672711308076。有音訊（積分響度 −17.5 LUFS），是一段音樂歌曲，不是旁白；用箱子上的 faster-whisper 聽寫只得到葡萄牙語／英語歌詞片段，沒有介紹內容。這不是演講。

說明文重點：Option Buying or Option Selling? Which stocks are suitable today? Phoenix Screener's Option Buyer & Seller Radar scans 218 F&O stocks in seconds! 並列出 Option Buying Setups、Option Selling Setups、IV Percentile & OI Analysis、Setup Score out of 10、Reasons for Every Selection、Live Updates Every Minute for Members，接著是「Link in Bio – Register for FREE!」，並附「For educational purposes only. Not investment advice.」。沒有留言關鍵字。

畫面：
- 約 0–1 秒：深色介面，標題「Today's flow」，副標寫依 setup score 排序的格子、flow checks 與 order-block quality，每條線是一檔 F&O 股票從前一天收盤開始的路徑；看得到 BANKS −2.82%、TELECOM +0.05%，以及 BULLISH 42／BEARISH 148。
- 約 3–7 秒：紅綠色的格子牆，每格是一檔股票的小型走勢圖與量柱，分成上下兩區。
- 約 9 秒：左側是 TradingView 風格的多格 K 線；右側螢幕是淺色清單頁，上方有藍色鳳凰標誌與登入按鈕。
- 約 12 秒：淺色的「Money Flow」頁，三張卡片分別是 INFLOW EST. ₹1,454 cr、₹2,937 cr、NET FLOW EST. −₹1,483…，下方是依產業分的資金流向條帶圖（Capital Goods、Healthcare、Banks 等）。
- 約 16 秒：深色的 Phoenix Screener 左側選單，項目有 Dashboard、Algo Bots、Paper Trading（NEW）、Heatmap、Charts（NEW）、Genie、Markets、Market Pulse（LIVE）、Morning Brief、Nifty PE Ratio、FII DI Data、F&O Ban List、ASM GSM List。
- 約 18–22 秒：深色的「Follow the Money」頁，由 NSE MARKET 節點分出 Capital Goods、Banks、Metals、Auto、Infra 等產業分支與個股。
- 約 25 秒：TradingView 上的 JSW Steel 等 K 線圖，螢幕上貼著「SOUTHERN OCEAN」與「ANTARCTICA」貼紙。影片沒有片尾字卡。

查證（2026-12-24 台北時間）：
- 「Phoenix Screener」：已查證。https://phoenixscreener.com/ 是印度 NSE 選股網站，首頁標題為「Stock Screener India: Stage 2, Intraday & Swing Scans for NSE」；影片左側選單與鳳凰標誌和官網相符。
- 「Option Buyer & Seller Radar」「218 檔 F&O 股票」：已查證。官網 https://phoenixscreener.com/option-radar 的頁面標題是「Option Buying and Selling Stocks Today … F&O Radar」，麵包屑寫「Option Buyer / Seller Radar」，並列出「Stocks scanned 218 with options」。
- 「Option Buying Setups」「Option Selling Setups」：已查證。官網分成 Buyer-friendly 與 Seller-friendly 兩份清單：買方看權利金便宜、突破與新 OI，賣方看權利金貴、區間小、兩邊都有 OI 牆。
- 「IV Percentile & OI Analysis」：已查證（官網說明）。官網寫 IV 百分位是把今天的價平隱含波動率，和該股自己過去一年的 NSE 收盤資料比較；OI 則看期貨 OI 增倉（long buildup、short buildup、short covering、long unwinding）以及買賣方的 OI 牆。
- 「Setup Score out of 10」「Reasons for Every Selection」：已查證。官網寫每檔都有理由與滿分 10 分的分數，並列出各項規則的配分；買方清單只收 IV 百分位 45 以下的股票，賣方清單只收 55 以上的股票，F&O 禁令名單上的股票會被排除。
- 「Live Updates Every Minute for Members」：官網這樣寫，未實測。官網頁寫「Members see the same lists live, every minute, during market hours」，FAQ 寫登入會員在 9:15–15:30 用自己券商的資料每分鐘更新；公開頁則每晚依 NSE 盤後檔案更新。這裡的「Members」指免費註冊帳號（官網寫 Sign up free）。
- 「Register for FREE!」：部分可查證。官網有免費註冊，也寫公開的雷達頁可直接看；但會員與付費方案的界線沒有逐項查證。
- 影片畫面是不是雷達本身：無法確認。影片是對螢幕實拍，畫面模糊，可辨識的是 Today's flow、格子牆、Money Flow／Follow the Money 與 TradingView K 線，沒有清楚拍到 Buyer-friendly／Seller-friendly 清單。
- 「AI」：說明文沒有提到 AI。官網把 Option Radar 放在「Genie」這組決策工具下，但公開說明是依規則計分的篩選器，沒有說明使用 AI 或機器學習。官網也聲明這是教育用途的篩選器，不是投資建議，並寫明 Phoenix Screener 不是 SEBI 註冊的投資顧問。

SkillSpector：沒有執行。這是網站服務，沒有連結的倉庫或 skill 包。

相近條目：金融與交易分類已有 SEQ 0036「AI 交易機器人導流片（反面教材）」與 SEQ 0049「ALGORY」，但那兩則是交易機器人，這則是選擇權篩選器，上傳者也不同。站內沒有其他 Phoenix Screener 條目，不合併。

互動重現：[phoenix-option-radar-facts](https://wiki.singularityengine.dev/demos/phoenix-option-radar-facts/)（查核卡，列出說明文各項主張與官網對照結果，以及影片畫面看得到什麼；不會連到外部服務）。GIF：約 0.5 秒、3 秒、7 秒、12 秒、18 秒、20 秒的螢幕實拍；影片沒有片尾字卡。token 用量未提供。

![Phoenix Screener：Today's flow 路徑圖、紅綠色格子牆、Money Flow 與 Follow the Money 資金流向畫面](../assets/gifs/v127-phoenix-option-radar.gif)

### 0184　[Dhar Lucero：用 Claude Fable 5.1 打造的 Quant Volatility Stack 交易系統（Polymarket 加密貨幣漲跌盤儀表板）](https://polymarket.com/@antsaslyku)

Dhar Lucero 的約 26 秒影片（分享連結是 /v/ 形式，解析後是 Reel）。說明文說有人用 Claude Fable 5.1 打造「Quant Volatility Stack」交易系統，在加密貨幣市場做短期「漲或跌」交易，平均每筆 $65.32，每小時重複同一個交易循環 83.6 次；接著說明兩段模型：HAR 波動率模型用過去 1、5、15 分鐘的已實現變異數估計 BTC 在收盤前還能移動多少，Student-t 評價模型再用這個估計判斷是否進場，並舉例模型估上漲機率 62%（62 美分）、含手續費進場成本 57 美分時，每張合約的理論優勢是 5 美分，只有優勢超過門檻才進場，進場後持有到結算。畫面是一個深色交易儀表板的動畫：標題寫「antsaslyku // POLYMARKET BOT」，左上錢包顯示 ALL-TIME PNL 約 +$335,495 到 +$336,006，中央是一個會轉動的粒子環面，旁邊有即時交易列表、決策紀錄、成交分布、庫存與避險指標等面板。說明文沒有連結，也沒有留言換連結，不標 ⚠️。

| 可信度 | 星數 | 出處 |
| --- | --- | --- |
| 交易儀表板展示・部分可查證（畫面上的 Polymarket 帳號 antsaslyku 確實存在，交易的是 5–15 分鐘加密貨幣漲跌盤；但畫面的累計損益約 +$335K 接近扣費前的毛利，Polymarket 官方排行榜的累計損益約 +$109.7K；「用 Claude Fable 5.1 打造」與 HAR／Student-t 模型無法從畫面或公開資料證實；畫面上的每小時交易次數約 72，與說明文的 83.6 不同） | 不適用（沒有連結倉庫） | [影片 140](https://www.facebook.com/reel/1729447455204177) |

Dhar Lucero 上傳的約 25.6 秒 Facebook 影片（1080×1350、AV1；info.json 的 timestamp 為 1798072804，即 2026-12-24 08:40:04 Asia/Taipei；upload_date 欄為 20261224；擷取時顯示約 1,158 次觀看，標題欄寫 4.1K views · 31 reactions）。Brian 在 2026-12-24 12:42 從手機傳來分享連結 https://www.facebook.com/share/v/1A4JkKMgZg/，沒有經 LINE；解析後是 Reel 1729447455204177。有音訊（積分響度 −14.1 LUFS），是背景音樂；用箱子上的 faster-whisper（small）聽寫只得到 Music，沒有旁白。這不是演講。

說明文重點：Using Claude Fable 5.1 for Quant Volatility Stack trading system. The system makes short-term “up or down” trades in the cryptocurrency market. It averages $65.32 per trade, repeating the same trading cycle 83.6 times per hour. 之後列出 HAR 波動率公式 ln(v_τ)=β₀+β₁ln(RV₁)+β₅ln(RV₅)+β₁₅ln(RV₁₅)，以及 Student-t 評價公式 p_Up=1−T_ν[(ln(K/S)−μ_τ)/s_τ]，並以 62% 對 57 美分的例子說明 5 美分的理論優勢。沒有連結、沒有留言關鍵字。同一段文字在 2026-11 下旬也出現在 X 與其他平台的貼文，那些貼文寫「This guy used Claude Fable 5.1 to build the Quant Volatility Stack trading system and made +$336,403.05」，並指出 Polymarket 帳號是 antsaslyku。

畫面：
- 頂端：標題「antsaslyku // POLYMARKET BOT」，副標「HFT DIRECTIONAL · FLIP TO OPPOSITE SIDE · VOLATILITY HARVESTING」，標示 CRYPTO 5M / 15M · BTC ETH SOL XRP；右側有 BTC 價格、SIDE RATIO、DIRECTIONAL 百分比與 UTC 時間。
- 左上 WALLET 面板：0x3c58…8b776b · antsaslyku，ALL-TIME PNL 從約 +$335,495.67 增加到 +$336,005.96；AVG 約 $59–61、MED 約 $23，TRADES / HR 約 72，WIN RATE 約 55%，AVG HOLD 約 3 分 28 秒到 3 分 33 秒。
- 上方中間：MODEL-BOOK OPPORTUNITIES 折線圖，以及 WHERE A BUY LANDS · ASK CURVE 曲線；右上是 INVENTORY PHASE PORTRAIT。
- 中央左側：NEURAL SHELL · FAIR-P TORUS，一個大型旋轉的粒子環面，下方標示訊號與庫存數字。
- 中央右側：LIVE TRADES 列表，有 BUY UP、BUY DOWN、SETTLED 等紀錄，例如 ETH 15M、XRP 15M、BTC 15M 的漲跌盤；下方是 QUANT METRICS · INVENTORY & HEDGE。
- 下方：EDGE SIGNIFICANCE · SEQUENTIAL TESTS PER MARKET 的分布與曲線，DECISION TRACE · FLIP LOG 決策紀錄（例如 fair P: dist + mom · vol、BUY DN @ .45、flip、matched UP + DN shares），以及 FILL ARRIVAL · EDGE BUYS 成交分布。
- 影片沒有片尾字卡。

查證（2026-12-24 台北時間）：
- 「antsaslyku」Polymarket 帳號：已查證。Polymarket 的公開搜尋找得到 antsaslyku，代理錢包為 0x3c58ef422754ff22c7e806336feba0064d8b776b，與畫面錢包 0x3c58…8b776b 相符；公開頁 https://polymarket.com/@antsaslyku 。
- 交易標的：已查證。第三方追蹤站記錄這個帳號交易 BTC、SOL、ETH、XRP 的 5 分鐘與 15 分鐘漲跌盤，與畫面標示 CRYPTO 5M / 15M 相符。
- 累計損益：數字不一致。畫面顯示約 +$335K 到 +$336K；Polymarket 官方資料 API 的排行榜（ALL、依損益）回傳這個帳號 pnl 約 109,674 美元。BotRanked 寫扣費後含回饋的累計約 +$171.6K，扣費前毛利約 +$335.6K，已付手續費約 $226.2K。畫面的數字接近扣費前毛利，不是扣費後淨利。
- 「平均每筆 $65.32」：無法確認。畫面顯示平均成交約 $59–61、中位數約 $23，與 $65.32 不同；不同統計口徑可能造成差異，但沒有公開資料可以核對。
- 「每小時 83.6 次」：與畫面不符。畫面的 TRADES / HR 約 72.2–72.7，決策紀錄寫 72.3 trades / active hr。
- 「用 Claude Fable 5.1 打造」：無法查證。說明文與畫面都沒有提供程式碼、倉庫或作者說明；網路上有一系列格式相同的「用 Claude Fable 5.1 打造 Quant … 交易系統」貼文（Quant Binomial、Quant Laplace、Quant Tree Turnover 等），屬於同一類宣傳文案。
- HAR 波動率模型與 Student-t 評價模型：方法本身是常見的統計模型，但無法確認這個帳號實際使用這兩個模型。畫面寫 fair P: dist + mom · vol，沒有出現 HAR 或 Student-t 字樣。
- 畫面是否為真實交易系統介面：無法確認。畫面是動畫儀表板，無法確認是真實系統的錄屏，還是依帳號資料製作的展示動畫。

SkillSpector：沒有執行。沒有連結的倉庫或 skill 包。

相近條目：金融與交易分類已有 SEQ 0036「AI 交易機器人導流片（反面教材）」、SEQ 0049「ALGORY」、SEQ 0051「Grok Desk」與 SEQ 0182「Phoenix Screener 的 Option Buyer & Seller Radar」，但上傳者與題材都不同；站內沒有其他 Polymarket 交易機器人條目，不合併。

互動重現：[polymarket-quant-volatility-dashboard-facts](https://wiki.singularityengine.dev/demos/polymarket-quant-volatility-dashboard-facts/)（查核卡，列出說明文各項主張、畫面數字與公開資料的對照結果；不會連到外部服務）。GIF：約 0.5 秒、5 秒、10 秒、15 秒、20 秒、25 秒的儀表板畫面；影片沒有片尾字卡。token 用量未提供。

![antsaslyku // POLYMARKET BOT 儀表板：錢包累計損益、旋轉的粒子環面、即時交易列表與決策紀錄](../assets/gifs/v129-polymarket-quant-volatility-dashboard.gif)
