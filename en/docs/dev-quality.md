# Software development and quality

[中文](../../docs/dev-quality.md) | English

[Home](../index.md)

Version control, process replay, browser self-check, verify-then-gate

### [git-ai](https://github.com/feder-cr/git-ai)

Version control for many agents committing small batches at once

![git-ai GitHub preview](https://opengraph.githubassets.com/1/feder-cr/git-ai)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 1,028 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Version control for a lot of agents making small commits at the same time. Implemented from an Anthropic article. Unofficial.

### [agentplay](https://github.com/Entelligence-AI/agentplay)

Replay an agent's work as a map and a timeline

![agentplay GitHub preview](https://opengraph.githubassets.com/1/Entelligence-AI/agentplay)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 337 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Replay an agent's work as a map and a timeline

### [Playwright MCP](https://github.com/microsoft/playwright-mcp)

Let the AI open a real browser, test the page, and fix layout bugs itself

![Playwright MCP GitHub preview](https://opengraph.githubassets.com/1/microsoft/playwright-mcp)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 38.9k | [Video 9](https://www.facebook.com/reel/1780228483203385) |

From Microsoft. Claude opens a real browser, clicks through the page it built, takes screenshots, finds layout bugs, and fixes them. Apache-2.0.

### [OPUS 5.5 → REVERSE ENGINEER six-agent board](https://github.com/morluto/rea)

A six-agent reverse-engineering board. The tool behind it is REA.

![OPUS 5.5 → REVERSE ENGINEER six-agent board GitHub preview](https://opengraph.githubassets.com/1/morluto/rea)

| Credibility | Stars | Source |
| --- | --- | --- |
| Concept animation | 412.7k (REA) | Screenshot (DeepRepo.ai) |

A visualization of @skunzu's long post "Turn Opus 5.5 into a reverse engineer in one night: REA, clean-room, and a prompt pack" (@Klonzu forwarded a discussion; the board author is guessed to be him). Six agents, OWL, MEDUSA, CLAUDE, P&L, GUARD, and SHIP, follow ingest → plan → execute → verify → gate → commit. The board is a concept animation. The real tool behind it is MIT-licensed REA (an MCP server / CLI wired to Hopper, Ghidra, and IDA). The method is to write a spec that only describes behavior, then rewrite it in a clean context and test for consistency. Only for software you have the right to analyze.

### [GitHub Spec Kit: spec-driven development](https://github.com/github/spec-kit)

GitHub's official tool: write the spec, the plan, and the tasks, then let AI implement them

![GitHub Spec Kit: spec-driven development GitHub preview](https://opengraph.githubassets.com/1/github/spec-kit)

| Credibility | Stars | Source |
| --- | --- | --- |
| High repo credibility · low-effort video | 144.2k | [Video 34](https://www.facebook.com/reel/1430221521958832) |

GitHub's official spec-driven development toolkit (MIT, docs at https://github.github.com/spec-kit/ ). The README's usage: install with `uv tool install specify-cli`, then `specify init my-project --integration ...` to create a project. `specify` also searches extensions, presets, workflows, and bundles. Flows include Spec-Driven Development, bug fixing, and idea assessment. The video (Dann Paker - LeadGen & AI) is only an AI voice reading the README over a scrolling screen, with no live demo. The repo's credibility is high. The video itself is simple. Music: none.

### 0176　[奧微軟體 (augur｜奧微軟體): the 5 hottest AI open-source projects on GitHub this week (12/13): Orca, Strata, Magnitude, the DESIGN.md collection, OpenUI](https://github.com/trending?since=weekly)

An infographic reel of about 49 seconds from 奧微軟體 (the top-left of the frame reads “augur｜奧微軟體”), summarizing GitHub’s weekly trending list for 2026-12-13: the 5 AI open-source projects that gained the most stars this week, counted down from #5 to #1. Each card shows the project name, a one-line feature description, the stars gained this week, the total stars, and the license, followed by a top-five recap and “subscribe to AI 策略室”. The caption lists the five GitHub links directly and does not ask for a comment, so it is not marked ⚠️. When Brian sent it he asked: “他們有什麼功能所以多了很多星？” (what features made them gain so many stars?). Below, the video’s claims, the checked facts, and inference are kept separate.

| Credibility | Stars | Source |
| --- | --- | --- |
| weekly-chart roundup · high credibility (the five weekly star gains match GitHub’s weekly trending page exactly; the feature descriptions roughly match the READMEs, simplified to one line each) | gained this week: Orca +19,818, Strata +9,798, Magnitude +8,325, DESIGN.md collection +5,515, OpenUI +5,302 (GitHub weekly trending, read 2026-12-13) | [Video 132](https://www.facebook.com/reel/1467938371629098) |

奧微軟體 uploaded this vertical Facebook video of about 48.6 seconds (1080×1920; info.json timestamp 1797128800, which is 2026-12-13 02:26:40 UTC and 2026-12-13 10:26:40 Asia/Taipei; upload_date 20261213; about 2,556 views when fetched, while the title field says 9.2K views · 53 reactions). Brian sent the share link https://www.facebook.com/share/r/1CeWa7bgp6/ in chat and asked “他們有什麼功能所以多了很多星？”, not through LINE; it resolves to video id 1467938371629098, which is [this reel](https://www.facebook.com/reel/1467938371629098). It has audio (integrated loudness −14.0 LUFS) and burned-in Chinese subtitles. The transcript was produced on the box with faster-whisper (small) and checked against the subtitles; the automatic transcript misheard project names as “NaniG”, “Strada”, and “Oka”, so the on-screen text is used below.

Caption: “2026/12/13 這週 GitHub 上誰爆紅？本週最紅的 5 個 AI 開源專案：” #1 Orca｜+19,818 ★｜讓代理分工修程式; #2 Strata｜+9,798 ★｜免註冊就能在本機看圖寫程式; #3 Magnitude｜+8,325 ★｜用固態硬碟分擔模型容量; #4 DESIGN.md 選集｜+5,515 ★｜從真實網站整理設計規範; #5 OpenUI｜+5,302 ★｜讓 AI 邊生成邊顯示介面. It links the five GitHub repos, says the star counts are from GitHub weekly trending at 10:02 on Sunday 12/13, and says the full video is on the YouTube channel AI 策略室.

On screen: an opening card “這週誰爆紅？本週爆紅的 5 個 AI 開源專案 TOP 5”. Then #5/05 OpenUI (AI generates and displays interfaces, +5,302, thesysdev/openui, MIT, 23,144 total stars), #4/05 DESIGN.md collection (design guidelines collected from real websites, +5,515, VoltAgent/awesome-design-md, MIT, 139,702 total, 2 weeks on the chart), #3/05 Magnitude (uses the SSD to share model capacity, +8,325, magnitudedev/magnitude, Apache-2.0, 18,426 total), #2/05 Strata (no sign-up, view images and write code locally, +9,798, Niko1221/Strata, MIT, 61,643 total), and #1/05, this week’s champion, Orca (agents split up and fix code, +19,818, stablyai/orca, MIT, 177,833 total, 2 weeks on the chart). The closing “前五名回顧” recap lists the same five numbers, and the subtitle says the links are in the caption and to subscribe to AI 策略室 until next Sunday.

The five projects and repos:

- Orca: [stablyai/orca](https://github.com/stablyai/orca) (MIT, TypeScript)
- Strata: [Niko1221/Strata](https://github.com/Niko1221/Strata) (MIT)
- Magnitude: [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) (Apache-2.0)
- DESIGN.md collection: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT)
- OpenUI: [thesysdev/openui](https://github.com/thesysdev/openui) (MIT)

Checked on 2026-12-13, Taipei time ([GitHub weekly trending](https://github.com/trending?since=weekly), each repo page and README, each repo’s releases, and the daily star counts on [githubtrending.today](https://githubtrending.today/repo/stablyai/orca/)):

- Stars gained this week: all five numbers match today’s GitHub weekly trending page exactly (Orca +19,818, Strata +9,798, Magnitude +8,325, awesome-design-md +5,515, OpenUI +5,302). True. Note that these five are the AI projects the video picked, not necessarily the top five of the whole site: the same page also lists hindsightai/hindsight +7,402 and RinDig/icm-architect +6,557, whose gains fall between these five.
- Total stars (read on the evening of 2026-12-13): Orca 178,797, Strata 62,102, Magnitude 18,707, awesome-design-md 139,920, OpenUI 23,285. The totals on screen (177,833, 61,643, 18,426, 139,702, 23,144) are the numbers at recording time, slightly lower than now, a normal difference. The licenses (MIT, Apache-2.0) match the screen.
- Feature descriptions:
  - Orca, “agents split up and fix code”: matches the README. Orca is an agent IDE that runs several agents on your own Claude Code, Codex, or similar subscription; its “Orchestrate Agents” section says one agent splits the work, starts worker agents, and brings the results back; “Orca Bots” says you ask a bot in Slack, Linear, or GitHub to fix a bug and come back to a tested pull request. The video’s line that it returns a tested fix matches the Bots description.
  - Strata, “no sign-up, view images and write code locally”: partly matches. The README says free, open source, “No account needed”, and that you can chat, code, and work with images locally; the desktop app puts chat, files, and a live preview in one window. “View images and write code” is a loose phrasing.
  - Magnitude, “uses the SSD to share model capacity”: matches the README. It spreads models across GPU, RAM, and SSD so larger models run on ordinary Macs and PCs.
  - DESIGN.md collection, “design guidelines collected from real websites”: matches the README. It is a collection of DESIGN.md files extracted from real websites, dropped into a project so a coding agent generates a UI in a matching style.
  - OpenUI, “AI generates and displays interfaces as it goes”: matches the README. OpenUI is a generative UI framework built around the compact, streaming-first OpenUI Lang, rendering the interface progressively as the model streams.
- Why the stars grew: the video gives only a one-line feature description and does not explain the growth. The daily counts and release notes are summarized below; which feature caused the growth is only inference, and no source proves causation.

Star trends and possible reasons (the numbers and dates are checked; the reasons are inference):

- Orca: not a one-week spike but sustained high growth. Daily gains on githubtrending.today rose from about 700–1,200 a day in mid-November to about 3,100–3,400 a day on 12/7–12/10, then fell back to about 2,400 and 1,900 on 12/11 and 12/12; agentdataco snapshots likewise show about 123,688 on 11/13 and about 178,118 on 12/13. v1.4.265 on 11/19 added Orca Bots (per a third-party article), v1.4.302 on 12/9 added switching agents mid-chat, and v1.4.304 on 12/10 added automatic account switching for Codex and Antigravity terminals. Inference: multi-agent orchestration and Bots, plus near-daily releases and a mobile app, kept long-running attention; no single event was found.
- Strata: a clear wave. Daily gains were about 270–350 on 12/1–12/3, rose to 1,091 on 12/5, peaked at 2,609 on 12/6 (#1 on the daily list), were 1,953 on 12/7, then settled at about 800–1,300. This coincides with 0.2.26 and 0.2.27 on 12/4–12/5 adding Qwen4-35B-A3B support and the Compact, Balanced, and Ultra local model packs, with several third-party benchmark posts in the same days. Inference: support for the new model drove the wave, but this is a coincidence in time, not proof.
- Magnitude: also a clear wave. Daily gains were only about 60–200 on 12/1–12/5, rose to 975 on 12/6, ran about 1,300–1,660 a day on 12/7–12/10 (#1 on the daily list on 12/9), and fell back to about 900 and 760 on 12/11 and 12/12. Third-party reports say it relaunched on 11/24, and several articles in early December covered “streaming large models from SSD”; this week’s releases are mostly fixes and performance tuning (0.3.22–0.3.29), and 0.3.29 on 12/13 added image, text, and PDF attachments. Inference: the growth relates to media coverage and the “run big models from SSD” pitch; no single feature release was found.
- DESIGN.md collection: from 12/2 daily gains rose from about 270 to 1,352, ran about 1,400–1,500 on 12/4–12/5 (#13 on the daily list on 12/5), then declined day by day to about 490 on 12/12. Around then an article discussed Google’s DESIGN.md format and its npm downloads, and VoltAgent published a blog post introducing DESIGN.md on 12/7. Inference: the DESIGN.md format itself became popular and lifted the collection; this cannot be confirmed.
- OpenUI: only a few dozen a day in late November, rising to hundreds from 12/2, about 1,000–1,255 a day on 12/5–12/7 (#3 on the daily list on 12/4, #4 on 12/7), and back to about 320–440 a day after 12/9. On 12/7 it released Vue and Svelte 1.3.0 and a Swift version. Inference: the generative-UI topic and multi-framework support drew attention, and a third-party post mentions A2UI interoperability; the cause likewise cannot be confirmed.
- Common thread (inference): all five address practical needs around AI coding or running models locally, and all are on GitHub weekly trending; being on the list itself brings more exposure. The video gives no reason for the growth.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-13 Taipei time; rules and patterns only, not a security guarantee): only the text-heavy VoltAgent/awesome-design-md was scanned (commit f263c87, 223 files); the other four are large software projects and were not scanned one by one. Result: score 100, CRITICAL, DO_NOT_INSTALL; 48 issues (HIGH 5, MEDIUM 42, LOW 1); coverage 94.6% (212 of 224 components complete). HIGH hits: 2 YARA (description text at the top of the ibm and midjourney DESIGN.md files), 2 Supply Chain (curl install commands quoted in the ollama and opencode.ai DESIGN.md files), and 1 Memory Poisoning (“Reset state” in the theverge DESIGN.md). 37 MEDIUM hits are MCP Rug Pull. These are pattern hits on text inside design-description documents; DO_NOT_INSTALL is not proof of malware, and nothing was executed.

Related entries: Orca already has SEQ 0001, Awesome DESIGN.md has SEQ 0028, and Magnitude has SEQ 0167 (Nick Saraev) and SEQ 0171 (David Ooi). This one is a weekly-chart roundup from a different uploader covering five projects, so it is not merged with those entries, only cross-referenced. No existing entry was found for Strata or OpenUI.

Interactive recreation: [github-weekly-top5-stars-check](https://wiki.singularityengine.dev/demos/github-weekly-top5-stars-check/) (a fact card listing the five projects’ weekly star gains, features, and star trends, separating checked facts, the video’s claims, and inference; it installs or clones nothing). GIF: six frames, the opening card, OpenUI, the DESIGN.md collection, Magnitude, Strata, and Orca; the closing top-five recap and subscribe card was skipped. Token usage was not provided.

![GitHub weekly top five: opening card, OpenUI, the DESIGN.md collection, Magnitude, Strata, Orca](../../assets/gifs/v121-augur-github-weekly-top5.gif)
