# Finance and trading

[中文](../../docs/finance-trading.md) | English

[Home](../index.md)

Trading charts, Claude techniques for finance, and trading-bot engagement bait

### [TradingView bar-replay chart animation](https://www.facebook.com/reel/1632204671708366)

Record a Bar Replay into an annotated candlestick replay

| Credibility | Stars | Source |
| --- | --- | --- |
| — | — | [Video 3](https://www.facebook.com/reel/1632204671708366) |

Use TradingView's Bar Replay to play the market back at high speed and screen-record it, with Premium / Discount zones, a volume profile, Buy/Sell and TP labels, and a status panel. You can rebuild it in HTML with canvas.

A canvas recreation in this repo: [Bar-replay chart demo](../../demos/chart-replay/index.html).

![Candles replay one bar at a time, with translucent Premium/Discount bands, a volume-profile histogram on the right, and a status panel updating live. Recreate it by drawing candles frame by frame on Canvas 2D and overlaying rectangles.](../../assets/gifs/v03-tradingview-bar-replay-chart.gif)

Candles replay one bar at a time, with translucent Premium/Discount bands, a volume-profile histogram on the right, and a status panel updating live. Recreate it by drawing candles frame by frame on Canvas 2D and overlaying rectangles.

### [25 Claude techniques for finance people](https://www.facebook.com/reel/1411775787706586)

25 ways finance people use Claude for Excel and reports

| Credibility | Stars | Source |
| --- | --- | --- |
| — | — | [Video 12](https://www.facebook.com/reel/1411775787706586) |

Compiled by Nicolas Boucher, in five groups. Claude in Excel (cell references, explain a formula, find #REF, budget variance, reconciliation, a three-statement model, extract a table from a PDF). Dashboard (Styles, one Project per client, an interactive Artifact dashboard, trace a KPI). Claude Cowork (least privilege by opening only a dedicated folder, list a plan and wait for approval before touching files, batch rename, screenshot to Excel). Best practices (split Opus / Sonnet / Haiku, XML tags, anti-hallucination checks, emit XLSX / PPT directly, automate reports with Claude Code). Music: female-vocal EDM / House. The track name was not identified.

### [⚠️ An AI trading-bot funnel video (a cautionary example)](https://www.facebook.com/reel/1893910828071251) ⚠️

An AI trading video that funnels viewers with fake profit. A cautionary example.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait | — | [Video 13](https://www.facebook.com/reel/1893910828071251) ⚠️ |

Tauhid 2.0 claims "give Grok Bot $53 and it adjusts leverage automatically". The screen goes from $54.76 to $3,874.56, with a 68% win rate and 67.5x average leverage. There is no real exchange or Grok interface. The equity curve never draws down. Closing a trade sprays confetti. It is almost certainly an After Effects animation. "DM GROK BOT" is a typical course or signal-group funnel. Music: hacker-style synthwave.

![A dark-green glassmorphism trading dashboard: an equity curve draws, a trade log scrolls, character cards highlight in turn, then confetti and a profit popup. Recreate it with a Canvas line animation and canvas-confetti. The profit itself is fake; this is only a UI reference.](../../assets/gifs/v13-trading-dashboard-concept-ui.gif)

A dark-green glassmorphism trading dashboard: an equity curve draws, a trade log scrolls, character cards highlight in turn, then confetti and a profit popup. Recreate it with a Canvas line animation and canvas-confetti. The profit itself is fake; this is only a UI reference.

### [ALGORY: "day 289 of building an automated hedge fund"](https://algory.app/) ⚠️

Paid Windows software that uses a genetic algorithm to produce MT5 trading robots; the new clip uses Goldman's limits on AI coding tools as a hook

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait | — | Screenshot (Tommy Vaga); Video 94 |

Windows software sold by Tommy Vaga (likely Tomas Edgar of VagaFX). A genetic algorithm breeds strategies in Consistency and Growth families for about 20 generations, tests them on an unseen 30% of history, then compares them tick by tick with MT5. Survivors export as MetaTrader 5 robots. Prototypes include Multi Signal, Breakout Hunter, and Reversion. The site itself says "Algory will not trade for you", and the author admits "hedge fund" is wordplay.

On 2026-11-13 at 05:12 Asia/Taipei he uploaded a roughly 36-second vertical reel (⚠️ [reel/1127435123333312](https://www.facebook.com/reel/1127435123333312); Brian sent it from his computer on 2026-11-14). The first half is a sci-fi trading HUD animation (on-screen titles include NOVAKINE, MERIDYX, VANTIX, VOLTAQ, TERRADEPTH, HALCYX, and SYNAPTRA). MERIDYX shows +$1,286,764 and VANTIX shows +$143,240.46 plus a truncated wallet address; those figures are animation, not live profit and loss. The middle cuts to the red Algory UI: a strategy-dot map (MULTI_SIGNAL, BREAKOUT_HUNTER, MEAN_REVERTER, PATTERN_SPOTTER, LEVEL_TRADER, and others), equity curves over about 20 generations, a forward test at generation 20, and a filter labelled overfit or decayed. The ending site headline is "Trading strategies that survive live", with "Trading leveraged products carries a high risk of loss. Backtested results are not a guide to future returns."

The hook is a 2 November 2026 Bloomberg report. The clip shows the 4 November 2026 FStech rewrite (Jonathan Easton, [Goldman Sachs restricts AI coding tools for traders and bankers](https://www.fstech.co.uk/fst/Goldman_Sachs_Restricts_AI_Coding_Tools_For_Traders_And_Bankers.php)). Bloomberg (Todd Gillespie, 2 November 2026) reported that Goldman restricted advanced AI coding tools (Claude Code and GitHub are named) and that strats still have access. The voiceover's "stopped traders using AI tools", and the caption "Goldman pulled AI coding tools from its traders and bankers, and only engineers keep them", both overstate that.

The caption also says "Comment ALGO and I'll send you the link to breed your own bots with zero AI" — a keyword-for-a-link, so the existing ⚠️ stays. The same caption says zero AI, while the pictures overlay "use machine learning". A genetic algorithm is a form of machine learning, so read "zero AI" as "no LLM", not as "no machine learning at all". Forward testing — holding back the latest months and only testing on them at the end — is a real practice, but passing it does not prove "survive live", and it is not a live-trading guarantee. A backtest is not the future. Treat it with the same doubt as Tauhid 2.0.

Interactive recreation: [trading-hud-ui](https://wiki.singularityengine.dev/demos/trading-hud-ui/) (UI design reference, not a trading tool; switch between fictional HUD panels; all numbers are random demos; no network calls). Music on the earlier screenshot clip: original audio by ayaibrahimx. The new reel does not label a track. GIF: the Algory UI at 0:20–0:26, cropped to avoid the early HUD dollar figures and the truncated wallet.

![Algory UI at 0:20–0:26, cropped to avoid the early HUD dollar figures and the truncated wallet](../../assets/gifs/v89-algory-ui.gif)

### [Grok Desk: a BTC trading terminal with 6 AI agents](https://x.com/marlenuii/status/2115396645131022816)

A concept-animation interface of six AI agents trading BTC

| Credibility | Stars | Source |
| --- | --- | --- |
| Concept animation | — | Screenshot (DeepRepo.ai) |

A comment credits @Marlenuii (the author of this wiki's port animation and the Claude Code vs Blender pieces). TAKER, SPOTTER, EDGE, CLOSER, PRIOR, and KELLY sit around a central reactor, with 18 data signals and a live tape. This is a designed animation concept, not a usable product. The Grok Bot catalog does have a similarly divided Poly template (paper-first, a simulated Polymarket BTC 5-minute up/down market). It is a reference, not an implementation of this video.

### 0182　[Finance With Prabhu: Phoenix Screener’s Option Buyer & Seller Radar (buyer/seller radar for Indian F&O options)](https://phoenixscreener.com/option-radar)

A vertical reel of about 26 seconds from Finance With Prabhu, introducing the “Option Buyer & Seller Radar” on Phoenix Screener, an options tool for Indian NSE stocks. The caption says it scans 218 F&O stocks in seconds and splits them into option-buying and option-selling lists, with IV percentile and OI analysis, a setup score out of 10, and a reason for every selection. The footage is filmed off several desk monitors: it opens on a “Today's flow” chart of F&O stock paths, then shows a wall of green and red tiles and the Phoenix Screener left-hand menu (Dashboard, Algo Bots, Paper Trading, Genie, Market Pulse, FII DI Data, F&O Ban List, and more), followed by Money Flow / Follow the Money flow charts and TradingView candlestick charts. A “Link in BIO” overlay stays on screen throughout, but the caption does not ask viewers to comment for a link, so it is not marked ⚠️.

| Credibility | Stars | Source |
| --- | --- | --- |
| product intro · partly verifiable (Phoenix Screener’s site does have an Option Buyer / Seller Radar page; 218 F&O stocks, two lists, IV percentile, OI, a score out of 10, listed reasons, and per-minute live updates for members all match the site’s description; the footage is filmed off screens and is blurry, so the radar lists themselves are not visible; the caption does not mention AI, and the radar is a rule-based screener) | n/a (no linked repo) | [Video 138](https://www.facebook.com/reel/3555672711308076) |

Finance With Prabhu uploaded this vertical Facebook reel of about 26.1 seconds (1080×1920, AV1; info.json timestamp 1797902313, which is 2026-12-22 09:18:33 Asia/Taipei; upload_date 20261222; the title field read 1.5K views · 26 reactions when fetched). Brian sent the share link https://www.facebook.com/share/r/1D5MoCEuuX/ from his phone on 2026-12-24 at 08:31, not through LINE; it resolves to reel id 3555672711308076. It has audio (integrated loudness −17.5 LUFS), a music track rather than narration; transcribing it on the box with faster-whisper returned only fragments of Portuguese and English song lyrics and no explanation. It is not a talk.

Caption highlights: “Option Buying or Option Selling? Which stocks are suitable today? Phoenix Screener's Option Buyer & Seller Radar scans 218 F&O stocks in seconds!”, listing Option Buying Setups, Option Selling Setups, IV Percentile & OI Analysis, Setup Score out of 10, Reasons for Every Selection, and Live Updates Every Minute for Members, followed by “Link in Bio – Register for FREE!” and “For educational purposes only. Not investment advice.” There is no comment keyword.

On screen:
- About 0–1 s: a dark interface titled “Today's flow”, with a subtitle about tiles ranked by setup score, flow checks, and order-block quality, and each line being one F&O stock's path from the previous close; BANKS −2.82%, TELECOM +0.05%, and BULLISH 42 / BEARISH 148 are visible.
- About 3–7 s: a wall of green and red tiles, each a small stock chart with volume bars, split into upper and lower zones.
- About 9 s: TradingView-style multi-pane candlesticks on the left; on the right, a light list page with a blue phoenix logo and a sign-in button.
- About 12 s: a light “Money Flow” page with three cards, INFLOW EST. ₹1,454 cr, ₹2,937 cr, and NET FLOW EST. −₹1,483…, above a flow diagram by sector (Capital Goods, Healthcare, Banks, and others).
- About 16 s: the dark Phoenix Screener left-hand menu, with Dashboard, Algo Bots, Paper Trading (NEW), Heatmap, Charts (NEW), Genie, Markets, Market Pulse (LIVE), Morning Brief, Nifty PE Ratio, FII DI Data, F&O Ban List, and ASM GSM List.
- About 18–22 s: a dark “Follow the Money” page, where an NSE MARKET node branches into sectors such as Capital Goods, Banks, Metals, Auto, and Infra, then into stocks.
- About 25 s: TradingView candlestick charts such as JSW Steel, on a monitor with “SOUTHERN OCEAN” and “ANTARCTICA” stickers. There is no end card.

Checked on 2026-12-24, Taipei time:
- “Phoenix Screener”: verified. https://phoenixscreener.com/ is an Indian NSE stock-screening site whose home page is titled “Stock Screener India: Stage 2, Intraday & Swing Scans for NSE”; the left-hand menu and phoenix logo in the video match the site.
- “Option Buyer & Seller Radar” and “218 F&O stocks”: verified. The site’s page https://phoenixscreener.com/option-radar is titled “Option Buying and Selling Stocks Today … F&O Radar”, its breadcrumb reads “Option Buyer / Seller Radar”, and it lists “Stocks scanned 218 with options”.
- “Option Buying Setups” and “Option Selling Setups”: verified. The site splits results into Buyer-friendly and Seller-friendly lists: buyers look for cheap premium, a breakout, and fresh OI; sellers look for rich premium, a small range, and OI walls on both sides.
- “IV Percentile & OI Analysis”: verified (as described by the site). The site says IV percentile compares today’s at-the-money implied volatility with the stock’s own past year of NSE closes; OI covers futures OI buildup (long buildup, short buildup, short covering, long unwinding) and the OI walls on the seller list.
- “Setup Score out of 10” and “Reasons for Every Selection”: verified. The site says each stock has a reason and a score out of 10 and lists the points for each rule; the buyer list only shows stocks with IV percentile 45 or below, the seller list only 55 or above, and stocks on the F&O ban list are left out.
- “Live Updates Every Minute for Members”: stated by the site, not tested. The page says “Members see the same lists live, every minute, during market hours”, and the FAQ says signed-in members get per-minute updates from 9:15 to 15:30 using their own broker’s data; the public page updates every evening from NSE’s end-of-day files. “Members” here means free registered accounts (the site says Sign up free).
- “Register for FREE!”: partly verified. The site offers free sign-up and says the public radar page can be viewed directly; the boundary between member and paid features was not checked item by item.
- Whether the video shows the radar itself: cannot be confirmed. The footage is filmed off screens and blurry; Today's flow, the tile wall, Money Flow / Follow the Money, and TradingView charts are recognisable, but the Buyer-friendly / Seller-friendly lists are not clearly shown.
- “AI”: the caption does not mention AI. The site places Option Radar under “Genie”, its group of decision tools, but the public description is a rule-scored screener and does not say it uses AI or machine learning. The site also says it is an educational screener, not investment advice, and that Phoenix Screener is not a SEBI-registered investment adviser.

SkillSpector: not run. This is a web service, and there is no linked repo or skill package.

Related entries: the Finance and trading category already has SEQ 0036, the “AI trading bot” engagement-bait clip, and SEQ 0049, ALGORY, but both are about trading bots, whereas this is an options screener from a different uploader. There is no other Phoenix Screener entry in the wiki, so nothing is merged.

Interactive recreation: [phoenix-option-radar-facts](https://wiki.singularityengine.dev/demos/phoenix-option-radar-facts/) (a fact card listing each caption claim against the site and what the footage shows; it connects to no external service). GIF: the filmed monitors at about 0.5 s, 3 s, 7 s, 12 s, 18 s, and 20 s; there is no end card. Token usage was not provided.

![Phoenix Screener: Today's flow paths, a green and red tile wall, and the Money Flow and Follow the Money screens](../../assets/gifs/v127-phoenix-option-radar.gif)

### 0184　[Dhar Lucero: the Quant Volatility Stack trading system built with Claude Fable 5.1 (a Polymarket crypto up/down dashboard)](https://polymarket.com/@antsaslyku)

A video of about 26 seconds from Dhar Lucero (the share link is a /v/ link that resolves to a reel). The caption says someone used Claude Fable 5.1 to build the “Quant Volatility Stack” trading system, which makes short-term “up or down” trades in the cryptocurrency market, averages $65.32 per trade, and repeats the same trading cycle 83.6 times per hour. It then describes two models: a HAR volatility model that uses realized variance over the past 1, 5, and 15 minutes to estimate how much BTC might move before the market closes, and a Student-t valuation model that uses this estimate to decide whether to enter. Its example: if the model estimates a 62% chance of an increase (62 cents) and the entry cost including fees is 57 cents, the theoretical edge is 5 cents per contract; the system enters only when the edge exceeds a minimum threshold and holds until settlement. The footage is an animated dark trading dashboard titled “antsaslyku // POLYMARKET BOT”: the wallet panel at the upper left shows ALL-TIME PNL of about +$335,495 to +$336,006, a rotating particle torus sits in the centre, and panels around it show live trades, a decision trace, fill arrivals, and inventory and hedge metrics. The caption has no link and does not ask viewers to comment for a link, so it is not marked ⚠️.

| Credibility | Stars | Source |
| --- | --- | --- |
| trading-dashboard showcase · partly verifiable (the Polymarket account antsaslyku on screen does exist and trades 5–15 minute crypto up/down markets; but the on-screen all-time PnL of about +$335K is close to gross profit before fees, while Polymarket’s official leaderboard shows all-time PnL of about +$109.7K; “built with Claude Fable 5.1” and the HAR / Student-t models cannot be confirmed from the footage or public data; the on-screen trades per hour are about 72, not the caption’s 83.6) | n/a (no linked repo) | [Video 140](https://www.facebook.com/reel/1729447455204177) |

Dhar Lucero uploaded this Facebook video of about 25.6 seconds (1080×1350, AV1; info.json timestamp 1798072804, which is 2026-12-24 08:40:04 Asia/Taipei; upload_date 20261224; about 1,158 views when fetched, while the title field says 4.1K views · 31 reactions). Brian sent the share link https://www.facebook.com/share/v/1A4JkKMgZg/ from his phone on 2026-12-24 at 12:42, not through LINE; it resolves to reel 1729447455204177. It has audio (integrated loudness −14.1 LUFS), background music; transcribing it on the box with faster-whisper (small) returned only “Music” and no narration. It is not a talk.

Caption highlights: “Using Claude Fable 5.1 for Quant Volatility Stack trading system. The system makes short-term “up or down” trades in the cryptocurrency market. It averages $65.32 per trade, repeating the same trading cycle 83.6 times per hour.” It then gives the HAR volatility formula ln(v_τ)=β₀+β₁ln(RV₁)+β₅ln(RV₅)+β₁₅ln(RV₁₅) and the Student-t valuation formula p_Up=1−T_ν[(ln(K/S)−μ_τ)/s_τ], with the 62% versus 57-cent example of a 5-cent theoretical edge. No link and no comment keyword. The same text also appeared in late November 2026 in posts on X and other platforms, which say “This guy used Claude Fable 5.1 to build the Quant Volatility Stack trading system and made +$336,403.05” and name the Polymarket account as antsaslyku.

On screen:
- Top bar: the title “antsaslyku // POLYMARKET BOT”, the subtitle “HFT DIRECTIONAL · FLIP TO OPPOSITE SIDE · VOLATILITY HARVESTING”, and CRYPTO 5M / 15M · BTC ETH SOL XRP; on the right, the BTC price, SIDE RATIO, a DIRECTIONAL percentage, and UTC time.
- Upper-left WALLET panel: 0x3c58…8b776b · antsaslyku, with ALL-TIME PNL rising from about +$335,495.67 to +$336,005.96; AVG about $59–61, MED about $23, TRADES / HR about 72, WIN RATE about 55%, AVG HOLD about 3 min 28 s to 3 min 33 s.
- Upper middle: a MODEL-BOOK OPPORTUNITIES line chart and a WHERE A BUY LANDS · ASK CURVE chart; upper right, an INVENTORY PHASE PORTRAIT.
- Centre left: NEURAL SHELL · FAIR-P TORUS, a large rotating particle torus, with signal and inventory figures below.
- Centre right: a LIVE TRADES list with BUY UP, BUY DOWN, and SETTLED records, such as ETH 15M, XRP 15M, and BTC 15M up/down markets; below it, QUANT METRICS · INVENTORY & HEDGE.
- Bottom: EDGE SIGNIFICANCE · SEQUENTIAL TESTS PER MARKET distributions and curves, a DECISION TRACE · FLIP LOG (for example fair P: dist + mom · vol, BUY DN @ .45, flip, matched UP + DN shares), and a FILL ARRIVAL · EDGE BUYS grid.
- There is no end card.

Checked on 2026-12-24, Taipei time:
- The “antsaslyku” Polymarket account: verified. Polymarket’s public search finds antsaslyku with proxy wallet 0x3c58ef422754ff22c7e806336feba0064d8b776b, matching the on-screen wallet 0x3c58…8b776b; public page https://polymarket.com/@antsaslyku .
- What it trades: verified. Third-party trackers record this account trading BTC, SOL, ETH, and XRP 5-minute and 15-minute up/down markets, matching the on-screen CRYPTO 5M / 15M label.
- All-time PnL: figures disagree. The screen shows about +$335K to +$336K; Polymarket’s official data API leaderboard (ALL, ordered by PnL) returns pnl of about $109,674 for this account. BotRanked reports about +$171.6K all-time kept after fees with rebates included, about +$335.6K gross before fees, and about $226.2K in fees paid. The on-screen figure is close to gross profit before fees, not net profit after fees.
- “Averages $65.32 per trade”: cannot be confirmed. The screen shows an average fill of about $59–61 and a median of about $23, different from $65.32; different measures could explain the gap, but no public data allows a check.
- “83.6 times per hour”: does not match the screen. The on-screen TRADES / HR is about 72.2–72.7, and the decision trace says 72.3 trades / active hr.
- “Built with Claude Fable 5.1”: cannot be verified. Neither the caption nor the screen provides code, a repo, or an author statement; online there is a series of similarly formatted “built a Quant … trading system with Claude Fable 5.1” posts (Quant Binomial, Quant Laplace, Quant Tree Turnover, and others), the same kind of promotional copy.
- HAR volatility model and Student-t valuation model: both are common statistical models, but it cannot be confirmed that this account actually uses them. The screen says fair P: dist + mom · vol and does not show HAR or Student-t.
- Whether the screen is a real trading-system interface: cannot be confirmed. The footage is an animated dashboard, and it is not possible to tell whether it is a recording of a real system or a showcase animation built from the account’s data.

SkillSpector: not run. There is no linked repo or skill package.

Related entries: the Finance and trading category already has SEQ 0036, the “AI trading bot” engagement-bait clip, SEQ 0049 ALGORY, SEQ 0051 Grok Desk, and SEQ 0182, Phoenix Screener’s Option Buyer & Seller Radar, but the uploaders and subjects differ; there is no other Polymarket trading-bot entry in the wiki, so nothing is merged.

Interactive recreation: [polymarket-quant-volatility-dashboard-facts](https://wiki.singularityengine.dev/demos/polymarket-quant-volatility-dashboard-facts/) (a fact card listing each caption claim and comparing the on-screen numbers with public data; it connects to no external service). GIF: the dashboard at about 0.5 s, 5 s, 10 s, 15 s, 20 s, and 25 s; there is no end card. Token usage was not provided.

![The antsaslyku // POLYMARKET BOT dashboard: wallet all-time PnL, a rotating particle torus, live trades, and the decision trace](../../assets/gifs/v129-polymarket-quant-volatility-dashboard.gif)
