# Agent systems and orchestration

[中文](../../docs/agent-orchestration.md) | English

[Home](../index.md)

Multi-agent command, swarms, resume-after-interrupt, commercial agent OSes, and the agent-platform landscape

### [Orca](https://github.com/stablyai/orca)

Command several coding agents from one workbench

![Orca GitHub preview](https://opengraph.githubassets.com/1/stablyai/orca)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 110,828 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

A workbench that centrally directs several coding agents (Claude Code, Codex, and others)

![A dark terminal-style UI: a force-directed node cloud pans to the selected repo, labels highlight their links, and the list below stays in sync](../../assets/gifs/v01-hot-repos-node-graph-ui.gif)

GIF: video 1, the node-graph interface.

### [Ruflo](https://github.com/ruvnet/ruflo)

A framework for deploying and coordinating a multi-agent swarm

![Ruflo GitHub preview](https://opengraph.githubassets.com/1/ruvnet/ruflo)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 80,250 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

A framework for deploying a multi-agent swarm and coordinating automated flows

### [Reason Network](https://github.com/reason-machines/reason-network)

Encrypted P2P so a team can see what each other's agents are doing

![Reason Network GitHub preview](https://opengraph.githubassets.com/1/reason-machines/reason-network)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 1,336 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Connect a team's agents over encrypted P2P, and see which repo and branch each one is in

### [durable-harness](https://github.com/vercel-labs/durable-harness)

Let an agent resume from where it stopped

![durable-harness GitHub preview](https://opengraph.githubassets.com/1/vercel-labs/durable-harness)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 274 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Let an agent resume from where it stopped after an interruption (Vercel)

### [ZOEY OS](https://zoeyos.com/)

A commercial agent system in which a lead agent assigns workers

| Credibility | Stars | Source |
| --- | --- | --- |
| Commercial · no repo | — | Screenshot (ZOEY OS) |

A commercial multi-agent operating system. You keep talking to the lead, Zoey, and she creates specialist workers and splits the work. It claims five layers of memory, a knowledge base, 1,000+ integrations, and the ability to operate a browser you are already logged into. There is no public repo.

### An Agentic AI implementation cheat-sheet mind map

One picture of the pieces of an agentic AI platform

| Credibility | Stars | Source |
| --- | --- | --- |
| AI-generated image | — | Screenshot (Joyatres Technology) |

Joyatres Technology's panorama of an agent platform: memory (long-term, episodic, semantic, procedural), human-in-the-loop (approval gates, interrupt and resume), tools and protocols (MCP, A2A, function calling, computer and browser control), agentic RAG (query routing, corrective RAG), the build stack, LLMOps and security (LangSmith, DeepEval, NeMo Guardrails, least privilege), and vendor SDKs (Google ADK, MS Agent Framework, AWS Strands). The picture is clearly AI-generated (garbled labels such as Longle-Source, Correvlic, Kubenates, and Roundation Modies). Use it as a checklist. Do not copy the details.

### [chief-night-01: Viktor develops 25 dental clinics overnight](https://viktor.com/) ⚠️

An AI employee finds 25 prospects overnight and waits for a person before sending mail

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ referral-code engagement bait | — | Screenshot (DeepRepo.ai) |

From a post by @Argona0x (ARGONA watermark). In Viktor (ZETA AI's Slack / Teams AI employee, running Opus 5.5) the goal is "find $50,000 of new business a month, use only public data, and contact nobody without my approval". Overnight it splits into 4 scheduled jobs, pulls 240 Austin dental clinics from Google Maps, drops chains, and keeps 25. Each has observations and a source. Opening emails are written and zero are sent. Quote prices are left blank for a person to fill. It is a referral-code (ARGONA100) funnel, but the flow is worth learning.

### [Claude Code Agent Teams: multi-agent collaboration](https://www.facebook.com/reel/1864411088067060)

Claude Code lets several agents team up, share a task list, and message each other

| Credibility | Stars | Source |
| --- | --- | --- |
| Concept interface | — | [Video 24](https://www.facebook.com/reel/1864411088067060) |

Lập Trình Web AI (Vietnamese copy) introduces Claude Code's experimental Agent Teams. Official docs confirm it: https://code.claude.com/docs/en/agent-teams . Turn it on with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (environment variable or settings.json). A team lead splits, assigns, and summarizes. Each teammate has its own context, can message the others directly, and claims work from a shared task list. The difference from a subagent: a subagent only reports back to the main agent, while teammates coordinate with each other. Both the copy and the docs warn that many dependencies, or several agents editing the same file, cause conflicts, and token use is clearly higher. For that work a single session or a subagent is better. Teams need an interactive session. `-p` and the Agent SDK do not spawn teammates. The video itself is a concept-dashboard animation, not a real screen recording: the lead (Opus 5.5) splits an epic into 3 tasks, dev / api / scout claim them over a mailbox bus, api's test fails twice on a lock race and is fixed with a Redlock TTL, a review agent (labeled Fable 5.1) catches 4 security regressions and blocks the ship, and the lead looks at the git diff, commits, and opens PR #184. Music: unconfirmed (the audio was not analyzed).

![A monospace TUI dashboard: several agent panels advance their progress bars, status numbers update, and a timeline and log scroll at the bottom. Recreate it with CSS grid, a monospace font, and setInterval updating the bars.](../../assets/gifs/v24-agent-teams-dashboard.gif)

A monospace TUI dashboard: several agent panels advance their progress bars, status numbers update, and a timeline and log scroll at the bottom. Recreate it with CSS grid, a monospace font, and setInterval updating the bars.

### [Paperclip: run AI agents like a company](https://github.com/paperclipai/paperclip)

Manage a whole team of AI agents with an org chart, tickets, budgets, and approval gates

![Paperclip: run AI agents like a company GitHub preview](https://opengraph.githubassets.com/1/paperclipai/paperclip)

| Credibility | Stars | Source |
| --- | --- | --- |
| High credibility · simulated demo data | 109.2k | [Video 33](https://www.facebook.com/reel/1785583925890920) |

An open-source platform that organizes many AI agents as a company. The org chart runs CEO → CMO / CTO → ClaudeCoder / CodexCoder. Work is assigned as tickets (PAP-xxx) and agents report in comments. The dashboard shows tasks in progress, spend this month, and items waiting for approval. Agents wake on a heartbeat (a task or a schedule), rather than staying on. You can set spend caps per company, agent, and project. Near the cap it warns. At the cap it pauses. Adding an agent needs your approval. You can also pause, reassign, or stop an agent. Shared skills have version history and can roll back. One deployment can run several isolated companies. An organization can be exported and imported. It supports Claude Code, Codex, Cursor, Gemini CLI, and OpenClaw, and each agent can use a different model. Install with one `npx` line, no signup, Node 24+. README caveats: chat and email connectors are still experimental. Anonymous telemetry is on by default and can be turned off with an environment variable. MIT, created 2026-03-02. Site: https://paperclip.ing . The video (小礦工挖挖礦, AI voiceover) uses the official tour from the README. Correction: the ticket opened at 0:26 says this live demo has no database and the agents are "pretending to do work", "a mock replay of a busy organization". The UI is the real product, but the run is simulated demo data, not a real workload. The repo itself is still highly credible. Music: electronic lo-fi, quiet, under the AI voiceover. GIF segment: 0:14–0:25.
![A Paperclip dark SaaS tour: an agent dashboard (stat cards and Issues by Priority/Status bars), an issue list grouped IN PROGRESS / BLOCKED, then an org chart of CEO → CTO → engineer cards and links, with the cursor clicking. Recreate it with CSS grid cards, small bar charts, and an SVG tree. Bottom subtitles were cropped. A large green caption in the center of the UI could not be cropped out.](../../assets/gifs/v33-paperclip-dashboard-orgchart.gif)

A Paperclip dark SaaS tour: an agent dashboard (stat cards and Issues by Priority/Status bars), an issue list grouped IN PROGRESS / BLOCKED, then an org chart of CEO → CTO → engineer cards and links, with the cursor clicking. Recreate it with CSS grid cards, small bar charts, and an SVG tree. Bottom subtitles were cropped. A large green caption in the center of the UI could not be cropped out.

### [Cindy: an open-source AI agent shell (wraps Claude Code, Codex, and Pi, and hands work between computer and phone)](https://github.com/makecindy/cindy) ⚠️

Not a new model. It wraps the Claude Code, Codex, or Pi you already have in one desktop and phone app, so work can continue across devices.

![makecindy/cindy GitHub preview](https://opengraph.githubassets.com/1/makecindy/cindy)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · medium credibility | 8.9k | [Video 42](https://www.facebook.com/watch/?v=2575196886290079) ⚠️ |

A 28-second video uploaded by GitHunt. It only scrolls the README with an English AI voice, and there is no live demo. The end asks people to comment "AGENT" to get the link. The title calls it a "free Claude Code alternative", but the README describes a harness: you pick Claude Code, Codex, or Pi (open source, can attach several model providers) and you still use your own subscription, API key, or local model. Features: laptop, desktop, and phone linked together (the phone can remote-desktop), automations for routine work, assignments through Slack and Telegram, and plugins. Code is in apps/desktop (Electron) and apps/mobile (Expo / React Native). Apache-2.0, created 2026-07-22, last push 2026-11-01. Credibility: medium. The repo is real, but "replaces Claude Code" is misleading. The README's CI badge showed failing when checked on 2026-11-01 (recent main runs were cancelled). The official build includes TapDB usage analytics tied to an account id by default. It can be turned off in settings. Music: none. No GIF clip (it only scrolls the README).

### [Altair AI: three-model Claude Code session (Sonnet / Haiku / Opus)](https://code.claude.com/docs/en/sub-agents)

One Claude Code session, three roles: Sonnet writes code; Haiku does cheap read-only search and tests; Opus only says yes/no at three gates

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · medium credibility | — | [Video 52](https://www.facebook.com/reel/2504853660346325) |

A 22s Altair AI motion-graphics reel (not a real setup). Idea: Sonnet as the main session (`claude --model sonnet`) writing code; Haiku as cheap read-only helpers for repo search, grepping call sites, and running tests (CLAUDE.md rule: every repo search and test run goes to haiku); Opus as a reviewer that never writes code, only yes/no, waking only three times — before the plan locks, when the same error repeats >2 times (stop the loop), and before declaring "done" (where agents most often falsely claim success). Cross-links: SEQ 0069 Agent Teams, 0054 multi-agent verify/gate board, 0095 second-brain memory split. On-screen numbers (432 runs, 0.91→0.74, diff +12 -3) illustrative (**unverified**). "Sonnet/Haiku/Opus 5.5" labels unverified. **How to actually set it up** (official docs https://code.claude.com/docs/en/sub-agents): main session `claude --model sonnet` (or opus/haiku); subagent frontmatter `model: sonnet|haiku|opus|inherit` (same aliases as `--model`); optional Agent-call model param or `CLAUDE_CODE_SUBAGENT_MODEL`.

![Three-model role board (motion graphics)](../../assets/gifs/v52-altair-multi-model-claude-code.gif)

GIF: 0:05–0:08.

### [15 GitHub repos for AI agent teams (including trading libraries)](https://github.com/serenakeyitan/agent-org-chart)

The caption lists 15 repos: 10 agent-team / role templates and 5 market-data / backtest libraries; the video is a mock Grok Bot Teams dashboard, not a real session

![GitHub preview for serenakeyitan/agent-org-chart](https://opengraph.githubassets.com/1/serenakeyitan/agent-org-chart)

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · medium credibility | — | [Video 64](https://www.facebook.com/reel/1827893618429238) |

~22s Facebook Reel by Lê Quốc Nghĩa (2026-11-11); no comment-for-link. The picture is a mock “Grok Bot Teams” dashboard. All 15 caption repos exist (GitHub API 2026-11-11, Asia/Taipei). Team-template repos are mostly small (about 46–174★; hypergrok-trading-desk 490): [serenakeyitan/agent-org-chart](https://github.com/serenakeyitan/agent-org-chart) (174, MIT), [jaredtrichard/grok-factory](https://github.com/jaredtrichard/grok-factory) (73, no license field), [simo255/multiBot](https://github.com/simo255/multiBot) (67, MIT), [mKay00/grok-bot-second-brain](https://github.com/mKay00/grok-bot-second-brain) (69, no license field), [Archive228/foreman](https://github.com/Archive228/foreman) (60, MIT), [YannisKiefer/grokbot-x](https://github.com/YannisKiefer/grokbot-x) (76, MIT), [function1st/PhoneZero](https://github.com/function1st/PhoneZero) (47, MIT), [mandarwagh9/botroster](https://github.com/mandarwagh9/botroster) (46, Apache-2.0), [HAEGONG/grok-bot-profiles](https://github.com/HAEGONG/grok-bot-profiles) (61, CC-BY-4.0), [galleonlabs/hypergrok-trading-desk](https://github.com/galleonlabs/hypergrok-trading-desk) (490, MIT; README says research first, execution needs confirmation). Larger market / backtest libs: [bmoscon/cryptofeed](https://github.com/bmoscon/cryptofeed) (3,020, license field NOASSERTION), [ccxt/ccxt](https://github.com/ccxt/ccxt) (44,857, MIT), [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) (56,763, GPL-3.0), [polakowo/vectorbt](https://github.com/polakowo/vectorbt) (9,813, NOASSERTION), [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) (7,851, Apache-2.0). Tools that can move real money (especially the trading desk, freqtrade, and ccxt) need a human confirmation gate — do not let an agent place live orders on its own. Cross-links: SEQ 0069 (Agent Teams) and the site page “Agent 分工模式”. SkillSpector pending. GIF: 0:05–0:15.

![Mock Grok Bot Teams dashboard](../../assets/gifs/v62-agent-team-repos.gif)

### [Fable 5.2 as CEO: overnight billing audit (multi-model split)](https://www.facebook.com/reel/1071773105932698)

The caption says Fable directs, Haiku reads the books, Opus verifies, and Sonnet drafts email, finding $11,640/month in one night; the video is a mock dashboard and the numbers are unverified

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claim unverified · low credibility | — | [Video 65](https://www.facebook.com/reel/1071773105932698) |

~41s Facebook Reel by Prakhar Saxena (2026-11-10). Motion-graphics “CLAUDE CODE / FABLE 5.2” dashboard (not a real screen recording). Caption orchestration: Fable 5.2 as CEO; about 40 Haiku 5.5 reading 41,806 transactions; Opus verifying each finding (needs a transaction id); Sonnet 5.5 drafting collection emails; human approval before send. Claims an overnight find of a three-year miss totaling $11,640/month (overbilled consulting $7,420, failed charges not retried $2,980, unused seats for departed staff $1,240, plus 214 unbilled hours $20,330) and that the client paid $27,936 as 20% of the first-year recovery — dollar amounts, counts, “3 years,” and “40 Haiku” are all **unverified**. Sonnet 5.5 never appears on screen. Fable 5.2 itself is the Claude model Anthropic announced on 2026-11-09 (see SEQ 0106). Cross-link SEQ 0098 (Sonnet writes / Haiku searches / Opus reviews). Caption includes a prompt; no comment-for-link. GIF: 0:15–0:25.

![Mock Fable 5.2 audit dashboard](../../assets/gifs/v63-fable-ceo-audit.gif)

### ⚠️ [10 AI Employees every business should build (role list only, nothing demonstrated)](https://www.facebook.com/reel/2226812394848085) ⚠️

Ten mock role cards over stock footage; no real software, URLs, or prices; the end asks you to comment Community for the guides

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · concept animation · low credibility | — | ⚠️ [Video 68](https://www.facebook.com/reel/2226812394848085) ⚠️ |

~21s Facebook Reel by Taki Wong - AI For Business (2026-10-25). Caption: comment Community for step-by-step guides to 10 AI Employees — engagement bait. Mock cards over stock footage; no real software, URLs, or prices. The “10x” performance claim is **unverified**. Role checklist only (nothing demonstrated): (1) chief of staff (orchestrate other agents, daily brief); (2) marketing (posts, cuts, metrics); (3) sales (follow up leads, qualify, book calls); (4) support (omnichannel 24/7); (5) receptionist (answer, book); (6) inbox (sort mail, draft replies, schedule meetings); (7) finance (categorize expenses, chase invoices, cash flow); (8) research (competitors, trends, customers); (9) reviews (ask for and reply to reviews); (10) hiring (post roles, screen applicants, schedule candidate meetings). Named tools: Stripe, CRM, Instagram, TikTok, LinkedIn, YouTube, help desk, WhatsApp, SMS, Gmail, Outlook, Slack, QuickBooks, Xero, Google, Yelp, Facebook, Indeed. Cross-links: SEQ 0069 (Agent Teams), 0078 (Paperclip company-style agents), 0109 (team repos). GIF: 0:00–0:10.

![Mock role-card clip](../../assets/gifs/v66-10-ai-employees.gif)

### [Tencent Hy4: vision and computer use for the first time (the caption applies preview specs to the GA release)](https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/)

Official Hy4 launch on 2026-11-04 confirms vision understanding and CLI/GUI computer use for the first time; the caption’s 770B/49B and 1M-token figures are officially documented only for the earlier Hy4 preview. The video is generic sci-fi CGI, with no model name or product UI

| Credibility | Stars | Source |
| --- | --- | --- |
| claim unverified · medium credibility | — | [Video 71](https://www.facebook.com/reel/2350688215687462) |

10s Facebook Reel by Marc.AI (2026-11-05). Generic sci-fi CGI only (a glowing brain, robot hands, holographic dashboards); no on-screen text, logos, or product UI. All of the claims are in the caption. The closing line is a generic question (“Would you let an AI operate your computer…?”), not a comment-for-link CTA, so this is not tagged as engagement bait. No GIF: the clip is stock-style CGI with nothing to verify on screen.

Checked 2026-11-11 (Asia/Taipei) against Tencent’s [English announcement](https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/), [Chinese announcement](https://www.tencent.com/zh-cn/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/), and the research page [hy.tencent.ai/research/hy4](https://hy.tencent.ai/research/hy4):

1. Release date 2026-11-04: verified.
2. Vision understanding, and computer use via CLI and GUI (official wording: command-line interfaces and graphical user interfaces, matching the caption’s “screen and command line”): verified as first-time Hy4 features versus Hy4 preview.
3. The caption assigns “770B total / 49B active, 1M-token context, already open” to this Nov 4 launch. The 770B/49B MoE and 1M context window are officially stated for Hy4 preview (2026-08-28): [preview post](https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/), [GitHub](https://github.com/Tencent-Hunyuan/Hy4-preview), [Hugging Face](https://huggingface.co/tencent/Hy4-preview). The README says Apache License 2.0 (438★ on the check date; GitHub license field is NOASSERTION). The Nov 4 GA post says pre-training and post-training were scaled up versus preview and that long-context understanding improved; it does **not** restate 770B/49B or 1M for the GA model, so those three figures are **unverified** for Hy4 itself.
4. “Open”: official text is “plans to release model weights and system cards in the coming days” / 「將於近期開源」. On the check date, GitHub had no Tencent-Hunyuan/Hy4 (404), and the public Hugging Face list only showed tencent/Hy4-preview and tencent/Hy4-preview-FP8. Whether GA weights have actually been published is **unverified**.

Cross-link SEQ 0009 (Hy-Memory, same Tencent Hunyuan family, not the same product). No GIF.

### ⚠️ [SkillTree: claims 47 AI agents run one company (shared Company Brain + Council)](https://skilltree.altari.ai/) ⚠️

Ahmed Alassafi / Altari’s SkillTree UI: company memory, per-department agents, schedules, and a multi-model Council. The caption asks you to comment 47 for a breakdown and for system access; “47 agents” is never counted on screen, and the dashboards are labeled sample data for a fictional agency

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · claim unverified · medium credibility | — | ⚠️ [Video 72](https://www.facebook.com/reel/1329619602540541) ⚠️ |

~41s Facebook Reel by Alassafi AI (Ahmed Alassafi) (2026-11-09). Caption: comment “47” at the start for a full breakdown and again at the end for access to the system — engagement bait. The recording shows a real-looking custom app branded SkillTree, with Map, Chats, Dashboards, and Files. Company Brain source chips: Uploads 5,887, Gmail 1,840, Fireflies 412 (figures **unverified**). Department nodes: Intelligence, Operations, Customer, Marketing, Back office, Deals, Sales, Finance. The dashboard overview is explicitly labeled “Sample data for a fictional agency, Brightline.” Visible sources include HubSpot (open pipeline $277,500), Xero (receivables $55,700 — not MRR), Instagram + TikTok, and Instantly + HeyReach. All of those dollar amounts are demo figures (**unverified**). Other walkthroughs: a LinkedIn carousel, an outbound research prompt (20 accounting firms in Texas, 10–50 staff), a call turned into a proposal PDF, America/New_York schedules (Daily Brief weekdays 7:30, Overnight lead research, Repurpose the best reels, Competitor watch), and a Slack bot named Atlas used from a phone.

The model picker (via OpenRouter; prices shown as input/output per million tokens) lists Claude Fable 5.1 ($10/$50), Opus 5.5 ($4/$20), Sonnet 5.5 ($2/$10), GPT-6 Astra ($10/$50), Grok 4.7 ($2/$6), and Gemini 4 Argon ($2/$10). Name check: GPT-6 Astra is already in SEQ 0039; Opus 5.5, Sonnet 5.5, and Fable 5.1 are official Anthropic models, but the current flagship is Fable 5.2 (see SEQ 0106, announced 2026-11-09 — the same day as this reel, and the picker still shows 5.1). Grok 4.7 and Gemini 4 Argon were also already released by then. Ask the Council: Opus answers, GPT critiques blind, Grok decides (on-screen controls: Answer alone / Critique blind / Chair decides). Council frames sampled here show GPT-6 Astra; a “GPT-4 Astra” typo was not found in those frames. The caption’s “47 agents” is never counted on screen (**unverified**).

A public site exists at ⚠️ [skilltree.altari.ai](https://skilltree.altari.ai/) ⚠️ (Altari / Ahmed Alassafi; it markets 137 agents across 7 departments, a waitlist, and custom builds). That 137 figure does not match the reel’s 47. Takeaway pattern: shared company memory, per-department agents, schedules, chat access, and a multi-model council for big decisions. Cross-links: SEQ 0069 (Agent Teams), 0078 (Paperclip company-style agents), 0109 (team repos), 0110 (multi-model audit), 0113 (ten AI role cards). GIF: 0:27–0:37.

![Slack Atlas, model picker, and Council](../../assets/gifs/v69-skilltree-council.gif)

### [Claude Code (Fable 5.2) + Herdr: four local Pi agents in parallel panes](https://herdr.dev)

The main pane is Claude Code as supervisor. A Herdr skill opens four local Pi panes in the same tab (frontend / backend / database / review), each running local Nemotron 3.5 Super VL. Real screen recording, no engagement bait

| Credibility | Stars | Source |
| --- | --- | --- |
| medium credibility | 50,210 | [Video 74](https://www.facebook.com/reel/1609258920348255) |

~20s Facebook Reel by 胡嘉璽 (2026-11-10; Brian forwarded [this bare share link](https://www.facebook.com/share/v/1CTf2CKEmi/) via LINE at 00:01 Asia/Taipei on 2026-11-12). No comment-for-link bait. The clip is a real recording: Claude Code in a Herdr desktop window (local repo name 4panes), status bar showing Fable 5.2. The prompt asks the Herdr skill to open four pi panes in the same tab, with worker model nemotron-3.5-super-vl via a local LAN OpenAI-compatible endpoint (a private address is visible on screen; this entry does not publish it). Around 0:07 the UI splits 1+4: supervisor on the left, four Pi panes on the right as frontend, backend, database, and review, all on the same 4panes repo (SPEC.md, README.md, and docker-compose.yml are visible; worker panes are labeled nemotron-super). Caption lists Herdr App, Herdr Skill, Herdr CLI, and Claude Code CLI as requirements.

Verification (2026-11-12, Asia/Taipei): Herdr is a public product at [herdr.dev](https://herdr.dev), a terminal / workspace for coding agents (spaces, tabs, panes; terminals can keep running after the window closes). GitHub that day: [herdrdev/herdr](https://github.com/herdrdev/herdr) (“the runtime your coding agents live on”, Apache-2.0, 50,210 stars, last push 2026-11-07 20:32 Asia/Taipei); [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app) desktop app (Apache-2.0, 2,713 stars, last push 2026-11-11 23:59); plus herdr-core (Apache-2.0). Official docs include an agent skill so Claude Code (and similar) can inspect and open neighboring panes from inside a Herdr pane. Pi is the Pi coding agent ([badlogic/pi-mono](https://github.com/badlogic/pi-mono), same repository as earendil-works/pi-mono, MIT, 121,421 stars, last push 2026-11-12 00:00; Herdr documents a Pi integration). NVIDIA Nemotron 3.5 Super VL is a real model: an open multimodal MoE announced 2026-10-15, 120B total / 12B active, weights under OpenMDW-1.1 ([NVIDIA blog](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-super-vl-powers-specialized-agents-with-multimodal-reasoning/), Hugging Face [nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16)). Fable 5.2 is a real model (see SEQ 0106). The demo 4panes repo is not a public project. SkillSpector scan pending (not cloned in this batch). Takeaway: a stronger model as visible supervisor in the main pane, cheaper local models as role-split workers you can watch and steer side by side. Cross-links: SEQ 0089 (Cindy can host Claude Code, Codex, and Pi), 0069 (Agent Teams), 0098 (three models in one session), 0110 (Fable as CEO overnight audit). GIF: about 0:07–0:17 (started slightly later so the on-screen LAN endpoint is not in the clip).

![1+4 Herdr layout: supervisor pane plus four local Pi agents](../../assets/gifs/v71-herdr-pi-panes.gif)

### [Altair AI: Fable 5.2 reads the laptop and says why nothing ships (motion graphic)](https://www.facebook.com/reel/1980204536698183)

A stylized 3D sci-fi HUD, not a real Claude / Claude Code screen recording. The on-screen and caption figures about notes, sessions, and unfinished projects are the poster’s claims, unverified; this is not a product demo

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claim unverified · medium credibility | — | [Video 76](https://www.facebook.com/reel/1980204536698183) |

~24s vertical Facebook Reel by Altair AI (2026-11-11; Brian sent “To wiki” plus [this bare share link](https://www.facebook.com/share/v/1UH72zNprk/) via LINE at 20:36 Asia/Taipei on 2026-11-12). Same uploader as SEQ 0094, 0095, 0097, and 0098. The clip is a stylized 3D sci-fi HUD (title: FABLE 5.2 READ MY ENTIRE LAPTOP / IT TOLD ME WHY NOTHING I START SHIPS), not a recording of Claude or Claude Code, and no prompts or product setup steps appear. The footer “Altair AI | Follow Altair AI for more AI tips and tricks” is an ordinary follow CTA, treated the same way as the Follow banners in SEQ 0094 and 0097 — not comment-for-link bait, so no ⚠️.

The on-screen figures largely match the caption and are the poster’s personal claims, marked **unverified**: 2,400 notes, 11 months of Claude Code, 31 projects started / 2 shipped, and 147 uses of “make it better.” The caption says “better” was never defined; the on-screen “better defined” counters are inconsistent (sampled frames show both 0 and 8). ideas_final_v3 is a folder in the caption (unopened since March) and a folder on screen (ideas_final_v3/ with names such as ideas_final.md), not a verified real path. Sharpest hours are given as 6–9 am; landing.html is said to have been rewritten about 40 times in those hours (on screen: landing.html · v40, “rewritten 40 times,” 40 layers; the rewrite-panel version number ticks, and sampled frames show v1, v11, v21, v31, and v40). VERDICT: “You treat starting as the achievement. You drop every project at the exact moment it needs a decision only you can make.” Fable 5.2 is a real Anthropic model (see SEQ 0106).

Practical takeaway: point a long-context model at a notes vault plus Claude Code session logs, and ask it bluntly to list started vs shipped projects, count vague prompts such as “make it better,” and find your productive hours; when writing prompts, define what “better” means. The numbers and the “it read my entire laptop last night” story are unverified; this is not a product demo. Cross-links: SEQ 0110 (another Fable 5.2 mock-audit dashboard), 0104, 0106, 0111, 0119 (other Fable 5.2 entries). GIF: 0:03–0:08.

![Stylized 3D HUD of Fable 5.2 reading a laptop, with the VERDICT](../../assets/gifs/v73-fable-laptop-verdict.gif)

### [Altair AI: Fable 5.2 runs social media with five agents (motion graphic, not a product recording)](https://www.facebook.com/reel/40885633571023865)

A stylized SOCIAL HQ dashboard titled FABLE 5.2 / 5 AI AGENTS RUN MY SOCIAL MEDIA. The caption names no product or repo, and no URL appears on screen; figures such as “one day, five platforms, zero manual posting” are animation claims and unverified

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claims unverified · medium credibility | — | [Video 81](https://www.facebook.com/reel/40885633571023865) |

~24s vertical Facebook Reel by Altair AI (2026-11-12; Brian sent the bare LINE link https://www.facebook.com/share/v/1Dtd5T4uCo/ at 12:59 Asia/Taipei on 2026-11-13, which resolves to [this reel](https://www.facebook.com/reel/40885633571023865)). The same uploader already appears in SEQ 0094, 0095, 0097, 0098, 0121, and 0122. The caption is a generic pitch for a multi-agent social media workflow (content creation, planning, agent automation, performance tracking) and names no product, repo, or URL. The footer is only “Follow Altair AI for more AI tips and tricks,” the same ordinary follow CTA as SEQ 0094, 0097, and 0121, not comment-for-link bait, so no ⚠️.

The clip is a stylized dark sci-fi HUD in the same series as SEQ 0121, not a recording of a real product, and it shows no private IPs or local paths. The header reads FABLE 5.2 AGENT MODE, 5 AI AGENTS RUN MY SOCIAL MEDIA, and “one day, 5 platforms, zero manual posting.” The main panel is labeled 01 SOCIAL HQ · agents on duty · 5 platforms, with roles for research/trends, content/drafts, scheduler/queued, engage/replies, and analytics/lift (plus platforms · live). An orbital map puts FABLE 5.2 in the center, surrounded by LinkedIn, YouTube, Instagram, X/Twitter, and TikTok; agent mode moves through listening, writing, planning, replying, learning, and reporting, while a clock walks through a “day.” Lower cards cover trending research, drafts, a weekly scheduler, linked platforms, replies, an approval queue, ranked hashtags, reach analytics, a weekly report, and a growth score, plus an on-screen prompt at lower right: “Run my social media like a team of agents. Research trends, draft posts in my voice, schedule at the best times, reply to comments, then report weekly. Ask me before anything sensitive.” (effort: high · tools: browser, scheduler). The approval row says “nothing sensitive goes out alone.”

Late titles include “2 hrs saved / day,” “I only approve anything sensitive,” and “Fable 5.2 sends me one weekly report. My job is to approve and post less.” A report card in sampled frames says “This week: 14 posts, 38 replies, reach up 212%. Best post: prompt templates.” Header counters climb to TRENDS 12, POSTS 14, REPLIES 38, REACH 184K, SAVED 2.0h. Those figures, and the “zero manual posting / two hours saved a day / +212% reach” claims, are unverified animation copy. SOCIAL HQ and FABLE 5.2 are titles on this concept dashboard; Fable 5.2 is an official Anthropic model (see SEQ 0106, 0121), but no official product or repo named SOCIAL HQ was found, so this is not treated as a demo of a shipping tool. Cross-links: SEQ 0078 (Paperclip: managing an agent team with org charts and approvals), 0113 (a list of 10 AI Employee roles, nothing implemented), 0091 (FounderOS / Content Lab creator-intel system), and 0121 (the same uploader’s Fable 5.2 concept HUD). GIF: 0:16–0:21.

![Fable 5.2 SOCIAL HQ concept dashboard moving from reach stats to two hours saved a day and a weekly report](../../assets/gifs/v78-fable-social-hq.gif)

### [Machine Learning & AI: a so-called Google 9-page Agent Harness Engineering PDF (not an official Google document)](https://www.facebook.com/reel/1669067301263733)

The caption says Google published a 9-page Agent Harness Engineering PDF (Agent = Model + Harness, with six steps). The clip shows page 1 of an independent technical note, footered “made by @Mr_Buzzoni.” This entry did not find an official Google PDF of that title.

| Credibility | Stars | Source |
| --- | --- | --- |
| claim unverified · medium credibility | — | [Video 88](https://www.facebook.com/reel/1669067301263733) |

~22.5s vertical Facebook Reel by Machine Learning & AI (2026-11-12; 1440×1920; Brian sent [this reel](https://www.facebook.com/reel/1669067301263733) in chat on 2026-11-13). The Vietnamese caption says Google has just published a 9-page PDF on Agent Harness Engineering, with the formula Agent = Model + Harness, and lists six steps: turn past failures into rules; add checks such as linters and tests; build a plan-execute-verify-fix loop; keep memory and state across sessions; control permissions and approvals; and monitor tools, cost, retries, and anomalies. The point is that each failure should become a rule so it does not repeat. There is no comment-for-link gate, so this entry is not marked as engagement bait.

The clip is an animation of a single page and never turns to later pages. The header reads Production Agent Engineering Practice 2026; the title is Harness Engineering, with the subtitle Agent = Model + Harness: The 6-Layer Production Playbook; the footer says “made by @Mr_Buzzoni” and shows page 1. The six layers are GUIDES, SENSORS, AGENTIC LOOP (Plan / Execute / Verify / Fix), MEMORY, PERMISSIONS, and OBSERVABILITY, which roughly match the caption’s six steps. A Google-style G sits in the title, but the credit line says the note is based on Mitchell Hashimoto’s method, OpenAI’s Codex field report, Martin Fowler’s guides-and-sensors taxonomy, and materials from Anthropic, LangChain, and Cursor.

Verification (2026-11-13, Asia/Taipei):

- This entry did not find a 9-page PDF officially published by Google under the title Agent Harness Engineering, so “Google published this 9-page document” is not treated as fact
- The on-screen note is not an official Google document. No hosted file was obtained this turn to count pages independently; several independent write-ups describe it as an unofficial August 2026 technical note of about nine pages, not a conference paper and not any company’s official document, so “9 pages” is not a count made here
- On-page figures such as 95% of enterprise agents never reaching production, +44 on the same model, +25 Terminal Bench ranks, and 1 million lines with none written by hand were not verified here
- Google has other public writing on harnesses, but the titles and genre differ, and they should not be treated as the same document as this six-layer playbook: for example the 2026-09-09 Google Developers Blog post [The Anatomy of Harness Engineering: How to Evaluate, Iterate, and Guard AI Coding Agents](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/), and Google Research’s [Industrial Agentic Engineering](https://research.google/pubs/industrial-agentic-engineering/)
- The formula Agent = Model + Harness also appears in other public essays; this entry does not treat it as a Google-only publication

Cross-links: SEQ 0004, 0069, and 0078. Music: not labeled.

![Page 1 of the independent six-layer Harness Engineering note, with layers lighting in turn](../../assets/gifs/v83-harness-engineering.gif)

### [Altair AI: a six-department company from an empty Claude Code folder (concept animation; caption from @birmeya)](https://www.facebook.com/reel/1152801101050169)

A stylized Claude Code “company folder” HUD that walks seven steps from an empty folder to six departments and an 8:00 Telegram approval. The caption is nearly verbatim from a @birmeya post and is uncredited. The 37-minute setup, the 20 leads, and the daily briefing are animation claims, unverified.

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claim unverified · medium credibility | — | [Video 90](https://www.facebook.com/reel/1152801101050169) |

~24s vertical Facebook Reel by Altair AI (2026-11-13; 1080×1350; Brian sent [this reel](https://www.facebook.com/reel/1152801101050169) in chat on 2026-11-13). The same uploader already appears in SEQ 0094, 0095, 0097, 0098, 0121, 0122, and 0125. The caption says that after dinner a folder was dropped into Claude Code, and 37 minutes later six departments woke the author at 8 AM with one Telegram message. It then lists seven steps: install Claude Code, point it at the empty folder, and log in through the browser; a first prompt asks 5 questions and writes a company handbook of 150 lines max, with hard rules at the top; one prompt builds six departments — sales, marketing, support, finance, ops, and research — each with a README of inputs and outputs; lead-finder writes 20 leads to a file with a reason for each and never contacts anyone; three agents (lead-finder, post-writer, inbox) run at once, each locked to its own folder, and return one short summary; Make is attached over MCP, lists runnable scenarios, drafts a follow-up, “sends” it from Gmail, and logs it in a sheet; then an 8:00 trigger has inbox draft replies, analyst read yesterday, and planner build the day, with one Telegram message of every item that needs a yes. The closing “Subscribe to the exclusive content today” Facebook link, plus the end-card “Follow Altair AI for more AI tips and tricks,” are ordinary subscribe / follow CTAs, not a comment-for-link gate, so this entry is not marked as engagement bait.

The caption is nearly verbatim from [this @birmeya post](https://x.com/birmeya/status/2120904800871096798) and does not credit the original author; Altair AI only adds the subscribe CTA at the end. The clip is a stylized dark Claude Code company-folder concept HUD, not a recording of a real product, and there is no repo or spoken transcript (music only, no voice-over). The top chips already show QUESTIONS 5, LINES MAX 150, DEPTS 6, and LEADS 20 from the first step, and the counter walks 1/7 to 7/7. The center wheel labels the steps as claude · empty folder, 5 questions · CLAUDE.md, 6 departments · READMEs, lead-finder · 20 leads, 3 agents · 1 summary, Make · Gmail · sheet, and inbox · analyst · planner. The handbook card shows CLAUDE.md with the hard rules “no email without approval” and “finance only when asked.” The six department tiles grow README placeholders at step 3; lead-finder, post-writer, and inbox then attach to sales, marketing, and support; step 7 adds analyst and planner, with SUPPORT marked DRAFTS, FINANCE YESTERDAY, and OPS DAY PLAN.

The STAGES list marks Install 5 min, CLAUDE.md 10 min, Departments 2 min, lead-finder 5 min, Parallel run x3 (no minutes), Make MCP 15 min, and Autopilot daily (no minutes). The five stages that do have minute badges add up to 37, but all seven steps do not have minute figures, so “37 minutes end to end” is not a verified timing. The MIN. SETUP cumulative reads 5 → 15 → 17 → 22 (still 22 at step 5) → 37 → 37, which matches those five badges and is likewise an animation claim.

Verification (2026-11-13, Asia/Taipei):

- No matching public repo was found
- [Make MCP](https://help.make.com/get-started-with-make-mcp-server) is a real product and can attach Make scenarios to MCP clients including Claude. This entry did not verify that the on-screen “list runnable scenarios, send from Gmail, and log to a sheet” was a real run
- The 20 leads, the 37-minute setup, and a daily 8:00 Telegram briefing are claims in the caption and the animation, unverified

Cross-links: SEQ 0121 and 0125 (concept HUDs by the same uploader), 0098 (the same uploader on Claude Code role split), 0078 (managing an agent team with org charts and approvals), and 0117 (a claimed company system with departmental agents and scheduling).

Interactive recreation: [company-folder-autopilot demo](https://wiki.singularityengine.dev/demos/company-folder-autopilot/) (step through all 7 stages; leads and mail are fictional and nothing is sent on the network). Music: music only, no voice-over.

![Step 6’s Make chain moving into step 7 Autopilot and the 8:00 Telegram approval card](../../assets/gifs/v85-company-folder-autopilot.gif)

### [Altair AI: Fable 5.2 four-model one-brain task routing (concept animation; the caption does not match the pictures)](https://www.facebook.com/reel/3438861689623518)

A stylized four-model routing board (Fable / Opus / Sonnet / Haiku) with Prompt Doctor, Night Shift, and Bill Autopsy. The caption is an uncredited copy of a “mirror prompt” post and does not match the pictures. The bill charts and the $1 split are unverified.

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claim unverified · medium credibility (caption does not match the pictures) | — | [Video 91](https://www.facebook.com/reel/3438861689623518) |

~26s vertical Facebook Reel by Altair AI (2026-11-14; 1080×1468; Brian sent [this share link](https://www.facebook.com/share/r/1Fig8c7sAH/) from LINE at 18:38 Asia/Taipei on 2026-11-14, which is [this reel](https://www.facebook.com/reel/3438861689623518)). The same uploader already appears in SEQ 0094, 0095, 0097, 0098, 0121, 0122, 0125, and 0132. This entry is written from the pictures, not from the caption’s narrative. The clip is a stylized dark FABLE 5.2 // CLAUDE CODE concept HUD titled THE BRAIN · TASKS ROUTING · FOUR MODELS · ONE BRAIN, not a recording of a real product, and there is no repo or spoken transcript (music only, no voice-over). The end-card “Follow Altair AI for more AI tips and tricks,” plus the caption’s “Subscribe to the exclusive content today” Facebook link, are ordinary follow / subscribe CTAs, not a comment-for-link gate, so this entry is not marked as engagement bait.

The MODEL LANES panel routes jobs down four model lanes, with roles and list prices: Fable for plans · architecture · root causes at $8 / $40; Opus for complex reasoning · real builds at $4 / $20; Sonnet for daily coding · reviews · checks at $2 / $10; Haiku for rename · tag · extract at $0.10 / $0.50. Those figures match official list prices for Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 (the tier for prompts up to 100,000 tokens); see the [official pricing page](https://platform.claude.com/docs/en/about-claude/pricing). There are also Advisor, Cache, and Subagents rows. Cache says “read at 1/40 of input price · keep the session.” Verification (2026-11-14, Asia/Taipei): cache hits on Fable 5.2 really are 0.025× the input price (1/40, or $0.20 / MTok), but cache hits on Opus 5.5 and Sonnet 5.5 are 0.05× (1/20). The board writes 1/40 on a shared Cache row, so it should not be applied to every lane. The Advisor row says it is “consulted at decision points,” and a panel is labeled ADVISOR · SONNET ASKS FABLE with /advisor fable. This entry did not find a standalone product named Advisor. Anthropic’s announcement describes Advisor as a *role* Fable 5.2 can play (Haiku, Sonnet, or Opus consult it on harder problems); see [Claude Fable 5.2 and Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2). The on-screen /advisor label is not treated as a verified command. The center sphere routes tasks out of the TASK STACK and reads THINKING IS FABLE'S JOB, TYPING IS NOT.

PROMPT DOCTOR is labeled 11 CHECKS · OLD LINES THAT COST YOU. It scans ~/.claude, CLAUDE.md, skills, agents, and memory, offers DELETE / REWRITE / KEEP, and says nothing changes without your yes, with BACKUP FIRST. NIGHT SHIFT is labeled NIGHT-SHIFT.md · AUTO MODE; the timeline starts at 23:45 by asking every question in one message, then writes a goal and checklist, then shows fictional branch and segment work. BILL AUTOPSY is labeled CCUSAGE · LOCAL LOGS, with a $/SESSION bar chart and claims such as 2 / 20 tasks taking a large share of spend, and “80x less.” [ccusage](https://github.com/ccusage/ccusage) is a real local usage tool, but the on-screen bars, share, and “80x less” are animation claims, unverified. EVERY $1 ON FABLE splits a dollar into THINKING 71¢, TYPING 27¢, and RENAMES 2¢, also unverified. The ticker and footer say PER TOKEN FABLE = 80x HAIKU; this entry treats 80× as a slogan, not a measured saving.

CORE BENCHMARKS animates REMOTE LABOR INDEX to 41.3%, and also shows 89.3%, 83.5%, 49.1%, plus OPUS 21.3 and GPT-6 20.8. Against the official announcement: Remote Labor Index (High effort) is 41.3% for Fable 5.2, 21.3% for Opus 5.5, and 20.8% for GPT-6 Astra; OSWorld 2.1 (offline set, partial) is 89.3% for Fable 5.2; FrontierCode 2.0 (Xhigh effort) is 49.1% for Fable 5.2. The ticker’s BENCHCAB 83.5 vs 65.3 matches official BenchCAD 2.1 (Max effort, 0–100 with partial credit): 83.5 for Fable 5.2 and 65.3 for Opus 5.5; the clip just spells the name BENCHCAB.

The caption does not match the pictures. It describes a single Fable “mirror prompt” that reads local session history, writes a portrait and a 30-day plan, and tells you to raise cleanupPeriodDays. The clip is a four-model routing board, Prompt Doctor, and a bill autopsy. The caption is nearly verbatim from [this @Kuzoxbt post](https://x.com/Kuzoxbt/status/2121392596970819722) (Altair AI adds “f*cking” at the start and a subscribe CTA at the end) and does not credit the original author. That post quotes @0xCodila at [this status](https://x.com/0xCodila/status/2120187587209896001) (this entry read the Kuzoxbt text and its quote card; the 0xCodila page itself did not load this turn). The caption’s claim that full sessions vanish after 30 days unless you change cleanupPeriodDays is only half right: official [Manage sessions](https://code.claude.com/docs/en/sessions) and [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory) say cleanupPeriodDays defaults to 30 days and session transcripts age out, but ~/.claude/history.jsonl is kept until you delete it, except that a HIPAA configuration also sweeps history.jsonl entries older than that period.

Cross-links: SEQ 0098, 0121, 0106, and 0132.

Interactive recreation: [four-models-one-brain demo](https://wiki.singularityengine.dev/demos/four-models-one-brain/) (click or drag tasks onto the four lanes; times and costs are fictional, and nothing is sent on the network). Music: music only, no voice-over.

![The routing sphere sending tasks into the four model lanes](../../assets/gifs/v86-four-models-one-brain.gif)

### [DeepResource.ai: JEV agent-router four-way research/writing dispatch (concept diagram; caption from @Flandermaxx)](https://www.facebook.com/reel/1513020620686286)

A stylized jev-agent-router node graph that uses TypeSafe Jev’s Choice / Score / Noul to send research and writing down four routes. jev-1.13.0 and the list price check out; 4 ms per hop, $0.000042 as a flat fee, $0.02 for 10,000 decisions, and GATE 0.85 as a vendor default are unverified.

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · claims unverified · medium credibility | — | [Video 92](https://www.facebook.com/reel/1513020620686286) |

~24s vertical Facebook Reel by DeepResource.ai (2026-11-13; 1440×1800). Brian sent [this share link](https://www.facebook.com/share/v/1EM1MrttCh/) from LINE at 19:05 Asia/Taipei on 2026-11-14, which is [this reel](https://www.facebook.com/reel/1513020620686286). The Thai caption matches the pictures and credits [@Flandermaxx](https://x.com/Flandermaxx/status/2121315745275543653) (posted 2026-11-13 18:54 UTC, 2026-11-14 02:54 Asia/Taipei). The caption is a faithful summary of that post, and this entry names the original author. It ends with “Link อยู่ในคอมเมนต์” (the link is in the comments), which is a pointer, not a keyword-for-download bait, so this entry has no ⚠️.

The clip is a stylized dark node graph titled jev-agent-router-12 (nodes 20, edges 371, bus readers 14), not a product recording, and there is no public repo for this “agent-router.” Music only, no voice-over. Left-side state nodes are goal, notes, evidence, gaps, and last_error. The graph sends questions to jev-1.13.0 · system_one (labeled typed, parallel, no_chat) and writes three typed answers: Choice next_worker (research / write / revise / review), Score urgency (low to critical), and Noul safe_to_run (yes / no), then result.* into queues or human review. Overlay labels include “02 JEV DECIDES,” “03 CHOICE → WRITE,” “04 GATE HOLDS,” and “06 CODE ACTS.”

Checked on 2026-11-14 (Taipei time): jev-1.13.0 is a real TypeSafe System One model, and Choice, Score, and Noul are official output types. The current latest is jev-1.14.0 (2026-10-14, which adds Box). See the [official models page](https://docs.typesafe.ai/models). The official list price is $0.042 per million input tokens, with output tokens free. The on-screen GRAPH COST panel shows the same list price (input / M tokens $0.042, output free). The $0.000042 per-decision figure on the jev node equals $0.042/MTok × 1,000 input tokens; it is not a flat fee. The X post’s “10,000 routing decisions for $0.02” does not line up with $0.000042 × 10,000 = $0.42, or with the on-screen running GRAPH COST total (which later climbs to about $0.39). The animation shows about 4 ms per hop (latency_ms ticks around 2, 4, or 5). The caption and X post give 251 ms end-to-end; the GRAPH COST panel shows a 246 ms median. Official docs say most calls complete in about 100 ms (the announcement blog gives a 70–500 ms range, typically near 100 ms from the US West Coast); see [How to build with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one) and the [System One announcement](https://typesafe.ai/blog/introducing-system-one-models-and-jev). So 4 ms and 251/246 ms are animation or uploader claims, not the vendor’s typical figure. GATE ≥ 0.85 is written in the on-screen chief.py (`if answer.confidence >= 0.85`) and in hold lines such as “hold 0.71 → rev”; it is a user policy, not a TypeSafe default. The same scroll of chief.py uses `from typesafe import Client, Choice, Score, Noul` and `Client(model=jev-1.13.0)`. The current official Python SDK is `from typesafe_sdk import Choice, Noul, Score, TypeSafeClient` (package `typesafe-sdk`; the client class is TypeSafeClient, not Client). See the [Python usage page](https://docs.typesafe.ai/sdk/python/usage/basic). The on-screen import does not match the current SDK. The caption also describes DISPATCH of 8 workers across four urgency-sorted queues, and a HUMAN REVIEW step that holds shipping for a signature, stores every state as JSON, and alerts when a draft sits past the review window. Those workflow details are the author’s design, not a published TypeSafe feature.

Cross-link only SEQ 0120, and do not merge the two: that entry is JEV Engineering’s stylized FUI dashboard (filed as design inspiration). It is a different “JEV,” not TypeSafe’s Jev model.

Interactive recreation: [jev-agent-router demo](https://wiki.singularityengine.dev/demos/jev-agent-router/) (confidence-floor slider, sample state, Choice / Score / Noul, and gate hold vs dispatch; cost and latency are labeled as demo numbers, and nothing is sent on the network). Music: music only, no voice-over.

![jev-agent-router node graph sending Choice, Score, and Noul into four queues](../../assets/gifs/v87-jev-agent-router.gif)

### [DeepResource.ai: Claude Code Subagent Tip (Sonnet writes code / Haiku swarm / Opus advisor / JEV fork)](https://www.facebook.com/reel/1122824923965641)

A concept animation: Sonnet is the main session writing code, a three-Haiku swarm maps the repo, Opus only reviews at gates, and JEV handles fork routing

| Credibility | Stars | Source |
| --- | --- | --- |
| Concept animation · claims unverified · medium confidence | — | Video 95 |

A roughly 22-second vertical Facebook Reel uploaded by DeepResource.ai (2026-11-10 01:00 Asia/Taipei, 1080×1350; Brian sent [reel/1122824923965641](https://www.facebook.com/reel/1122824923965641) from his computer on 2026-11-15). The title on screen is CLAUDE CODE SUBAGENT TIP, with an X watermark for @Bober_smart at the lower right. It is a concept-board animation, not a live Claude Code recording. The Facebook caption is in Thai, credits @Flandermaxx, and says the link is in the comments. That is not a keyword-for-a-link, so there is no ⚠️.

The idea is close to SEQ 0098, with a JEV fork layer added on top. Sonnet is the main session: it writes code, runs tests, and comes back after a fork; the pictures say no other agent touches main. Haiku runs as a three-agent swarm (search, grep, audit), each in its own worktree, mapping the repo while Sonnet writes. Opus is an on-call advisor: it reads the whole session and speaks at gates such as before a plan and before done, stays quiet on routine turns, and never writes code. JEV sits in the fork layer, scoring which file, which tool, and retry or stop, and writes routes to router.jsonl. SPLIT sends "same error x2" back to Sonnet.

The lower right of the board shows `~/app $ claude --swarm`, but that is not an official CLI flag (checked 2026-11-15 Taipei time: the official CLI reference, subagent, and Agent Teams docs do not list `--swarm`). The official equivalents are: `claude --model sonnet` for the main session (that line also appears on screen), `--advisor opus` for the advisor, `--agents` JSON for in-session subagents, with `model: haiku` and `isolation: worktree` in the definition. Coordinated multi-session teams are experimental and need `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. See [Create custom subagents](https://code.claude.com/docs/en/sub-agents), [Agent teams](https://code.claude.com/docs/en/agent-teams), and [CLI reference](https://code.claude.com/docs/en/cli-reference).

This Facebook caption does not say "Anthropic leaked", and the pictures do not either. If a repost frames the setup as an Anthropic leak, that overstates it: subagents, `--advisor`, `--agents`, and experimental Agent Teams are already in official docs. The numbers in the caption and on screen (about 313k tokens, three advisor calls, p=0.94 / 0.80, 1,331 forks, seven over-confidence forks, tests moving from 4/248 to 248/248) tick with the animation. They are illustrative, not measurements. If JEV is drawn as near-instant or sub-millisecond routing, that also conflicts with TypeSafe's official typical latency of about 100 ms; see the checks in SEQ 0134 and [How to build with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one).

See also SEQ 0098 (three models in one session), 0069 (official Agent Teams), and 0134 (DeepResource.ai's JEV agent-router, same uploader, caption also credited to @Flandermaxx).

Interactive recreation: [claude-code-subagent-tip](https://wiki.singularityengine.dev/demos/claude-code-subagent-tip/) (a clickable node graph, Haiku swarm, Opus gates, JEV fork cards, SPLIT, htop, and router.jsonl; numbers are random demos; no network calls; the on-screen `claude --swarm` is labelled with the official equivalents). Music: there is a soundtrack, but the track is not labelled.

![Claude Code Subagent Tip board: node graph, htop, and router.jsonl](../../assets/gifs/v90-claude-code-subagent-tip.gif)

### 0140　MIT Professional Education: Applied Agentic AI for Organizational Transformation (8-week online course)

An eight-week MIT Professional Education online course on how generative and agentic AI connect to organizational workflows. The listed cohort's registration is already closed. Tag: High confidence. Source: Facebook post (MIT PE, 2026-11-15).

This is a public image post from the MIT Professional Education Facebook page (https://www.facebook.com/MITProfessionalEducation/posts/gain-insights-to-move-from-ai-experimentation-to-scalable-implementation-across-/1601396092028738/; Brian sent the short URL https://www.facebook.com/share/p/1FZ5w5fjGh/ via LINE at 2026-11-15 08:21 Asia/Taipei). The caption is about moving from AI experimentation to scalable implementation, with a promotional graphic. The graphic lists four themes: Generative & Agentic AI, Workflow Automation, Enterprise Integration, and Risk & Governance, and marks 8 weeks, Online course, and NO CODING REQUIRED. There is no comment-a-keyword-to-get-something hook, so this entry is not marked as gated bait. The image is official promotional art, not a recording of the course.

The official course page is https://professional.mit.edu/course-catalog/applied-agentic-ai-organizational-transformation (checked 2026-11-15, Taipei time). Instructors are Abel Sanchez and John R. Williams. The page lists eight weeks online, a course fee of $3,250, 7 CEUs, and no coding required. Enrollment and payment are handled by Global Alumni (the page describes it as a collaborating ed-tech company that manages registration, payment, and participant support). The listed cohort runs 2026-10-20 to 2026-12-15, with a registration deadline of 2026-10-20. As of the check date 2026-11-15, registration for this cohort is already closed and the course is still in progress. Whether later cohorts open is left to the official page.

The post and the official page both cite McKinsey as saying generative AI could add up to $4.4 trillion annually to the global economy. That figure is the top of the range in the 2023-06-14 report The economic potential of generative AI: The next productivity frontier; the original estimate is about $2.6 to $4.4 trillion annually across 63 use cases. See https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier.

No GIF was made for this entry, and the public site does not host the promotional art, because it is institutional marketing material. There is no interactive demo. Music: not applicable (no video).

### 0146　Bekalu Tamene: architectural differences among four AI agent frameworks (LangGraph / CrewAI / AutoGen / LlamaIndex) (comparison graphic, not a workflow recording)

A comparison graphic contrasts how LangGraph, CrewAI, AutoGen, and LlamaIndex orchestrate agents. The slide mixes LangChain with LangGraph and calls a cyclic state graph a DAG. Figures are a 2026-11-16 snapshot. AutoGen’s official repo is archived; Microsoft Agent Framework is the successor. Tag: comparison graphic. Source: Video 102.

An approximately 15-second vertical Facebook Reel by Bekalu Tamene (1080×1920; the timestamp in info.json is 1793869708, which is 2026-11-05 09:08:28 UTC / 2026-11-05 17:08 Asia/Taipei; the upload_date field is 20261105, the UTC date, which is the same calendar day in Taipei). Brian forwarded https://www.facebook.com/share/r/1E8wJckTqQ/ via LINE at 18:37 Asia/Taipei on 2026-11-16 (canonical URL https://www.facebook.com/reel/1798828088038729). The clip is a Ken Burns move across a static comparison poster, not a workflow or product recording. The poster is titled AI Agent Frameworks: Architectural Differentiators and has four panels for LangChain/Graph, CrewAI, Microsoft AutoGen, and LlamaIndex. The caption presents it as a quick breakdown that will save you weeks of debugging, and it asks readers to say in the comments which one fits their project. That is an ordinary engagement CTA, not a comment-a-keyword funnel, so this entry is not marked as gated bait. The clip has music and no narration. No transcript was available, and no track title is given. This entry does not repeat the job-title line on the poster, and there is no GIF because the source is a promotional comparison graphic. The four panels, and a check against the GitHub API on the evening of 2026-11-16, Taipei time, are as follows. 1. LangChain/Graph: the slide says Cyclic State Graphs, then Stateful, Non-Linear DAGs, best for complex state management. Cyclic state graphs are the point of LangGraph, but a DAG cannot have cycles, so “cyclic DAG” is the wrong term. The slide also mixes LangChain and LangGraph; LangGraph is the graph orchestrator, and LangChain is the broader framework. Checked: [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) had 45,022 stars, MIT; [langchain](https://github.com/langchain-ai/langchain) in the same org had 149,622 stars, MIT. 2. CrewAI: the slide says Hierarchical Orchestration, structured manager-worker delegation, and that it is best for linear, task-oriented teams. It does support manager-worker hierarchy, but it also supports a sequential process, so it is not linear-only. Checked: [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) had 60,982 stars, MIT. 3. Microsoft AutoGen: the slide says Conversational Groups, multi-agent chats and debates. Multi-agent conversation and collaboration were the original pitch, but the official [microsoft/autogen](https://github.com/microsoft/autogen) README says the repo is archived and unmaintained. The successor is [Microsoft Agent Framework](https://github.com/microsoft/agent-framework). Checked: autogen had 61,869 stars, CC-BY-4.0, and is archived; agent-framework had 14,705 stars, MIT. 4. LlamaIndex: the slide says Data Agents and RAG-first data retrieval, best for context-heavy search applications. Data-first retrieval is a fair contrast, but the caption’s claim that it is the gold standard for data-heavy apps is marketing, and this entry does not independently verify it. Checked: [run-llama/llama_index](https://github.com/run-llama/llama_index) had 52,921 stars, MIT. The caption’s “save you weeks of debugging” is also unverifiable here. See also SEQ 0048 (an Agentic AI landscape mind map; likewise a overview graphic whose details should not be copied blindly) and SEQ 0072 (a LangGraph PDF-QA template). SkillSpector was not run: these are large, established frameworks, not skill or MCP packs. Interactive recreation: https://wiki.singularityengine.dev/demos/agent-framework-differentiators/ (four clickable cards and diagram sketches using the corrected wording; this is not a copy of the poster, and it does not go online). Music: a music bed, no narration; no title given.

Interactive demo: [agent-framework-differentiators](https://wiki.singularityengine.dev/demos/agent-framework-differentiators/)

### 0152　irongiantXBT: page 1 of Diogo Almeida’s working note “Jev Engineering for Coding Agents” (an animation, not a live session)

A vertical animation of page 1 of a November 2026 working note by Diogo Almeida: five typed decisions (Score / Choice / Noul) around a coding loop, with the frontier model kept for writing code. The header 400×, 200×, and $51 / month figures are the note’s own Table I arithmetic. The note prices Jev at $0.08 per million tokens; TypeSafe’s official list price on 2026-11-17 is $0.042. The post also quotes a separate Fable 5.2 article by AnnatarXBT. Source: Video 108.

| Credibility | Stars | Source |
| --- | --- | --- |
| animated working-note page · figures unverified | — | [Video 108](https://x.com/irongiantXBT/status/2122433777943396737) |

An approximately 24-second vertical X video by Iron Giant (@irongiantXBT) (1800×2400; 2026-11-17 04:57 Asia/Taipei). Brian sent the link via LINE at 18:05 Asia/Taipei on 2026-11-17. The handle includes “XBT”, but this post is about a coding-agent harness, not trading, and it has no wallet strings. It is not a comment-a-keyword funnel, so this entry is not marked as gated bait. The clip is a Ken Burns move over page 1 of a PDF, not a live implementation. It has a music bed and no narration; no track title is given.

The running head is “2026 Working Note on Jev Engineering Practice”, dated November 2026, page 1. The title is *Jev Engineering for Coding Agents*; the subtitle is “Five Typed Decisions Around Every Loop, and What They Take Off the Frontier Model.” The byline is Diogo Almeida, “Founder, Jev • co-author of InstructGPT.” That author credit checks out: Diogo Almeida is listed among the primary authors of the InstructGPT paper ([arXiv 2203.02155](https://arxiv.org/abs/2203.02155)). TypeSafe presents him as founder and CEO, and Jev as its System One model.

The header tiles and Table I (frontier cached / cold prefix / cheap llm / jev) give 400×, 200× (4.8 s → 24 ms), and $51 a month. Those figures follow the note’s own assumptions (a 160,000-token frontier reread, a 40,000-token Jev state, and a Jev list price of $0.08 / million tokens, output free). On 2026-11-17, TypeSafe’s [official models page](https://docs.typesafe.ai/models) lists Jev at $0.042 per million input tokens with free output, which does not match $0.08. Official docs also describe most calls as about 70–500 ms; the note’s 24 ms is below that range. The on-screen `client.system_one(...)` snippet should be treated as illustration; the current Python SDK uses TypeSafeClient.

The post itself does not include a download link for that PDF. The quoted X Article by @AnnatarXBT is a Fable 5.2 harness guide, not the November note on screen. A separate 12-page September synthesis also circulates online; its cover says it is independently compiled and not affiliated with or endorsed by TypeSafe, and it is not the page shown here. See also SEQ 0134 and 0137. SEQ 0120’s “JEV Engineering” dashboard is a different work and should not be merged with this one. SkillSpector does not apply.

Interactive recreation: [jev-coding-loop](https://wiki.singularityengine.dev/demos/jev-coding-loop/) (step through five typed decisions and one code-write; Table I is labeled as the note’s figures; not a copy of the page; the demo does not go online). There is no GIF because the source is a working-note page with the author’s name and paper-like layout.

### 0156　0xwhrrari: six points from Anthropic’s multi-agent research system (a typography card, with the author’s own Claude Code prompt)

A typography card that turns Anthropic’s 2025-06-13 post “[How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)” into six parts. The official text says token usage explains 80% of performance variance, and that spinning up 3–5 subagents in parallel can cut research time by up to 90% on complex queries. A separate official figure is a 90.2% gain over a single Opus 4 agent on an internal research eval; do not mix the two. The 20-line prompt on screen is the author’s condensation for Claude Code, labeled Fable 5.2, not the official Cookbook text. Source: Video 112.

| Credibility | Stars | Source |
| --- | --- | --- |
| typography / concept animation | — | [Video 112](https://x.com/0xwhrrari/status/2125973796079218926) |

An approximately 24.0-second vertical video by 0xwhrrari (display name rari🈀, Harness Notes; 1800×2600; 2026-11-26 23:23 Asia/Taipei). Brian sent https://x.com/0xwhrrari/status/2125973796079218926/video/1?a=_rMIyX-oM5mfcykGDt8&s=19 via LINE at 2026-11-27 15:33:00 Asia/Taipei, which resolves to https://x.com/0xwhrrari/status/2125973796079218926 , with no note. The picture is a “Harness Notes / November 2026” typography card titled “One Lead Agent, Parallel Subagents: Research Time Cut by Up to 90%”. The six diagrams and a 20-line prompt are highlighted in turn. It is not a live run of a research system, and it is not a talk. The prompt is already on screen, and there is no comment-to-unlock bait, so this entry is not marked as gated bait. There is a continuous music bed; no track title is given, and no verbatim narration was transcribed. The card also says “independent notes, not affiliated with Anthropic”.

The longer post text lists the six parts as: tokens are the score; fan out in parallel; scale effort to the question; start wide, then narrow; files, not telephone; and pay 15x only when it pays. It says the author packed them into one prompt for Claude Code. “Then read the article below” quotes the author’s earlier post from 2026-11-05, [status/2118327478250840140](https://x.com/0xwhrrari/status/2118327478250840140), about a harness, loop, and graph, linking to [an X Article](https://x.com/i/article/2118252167026864128). That is not the Anthropic essay. The on-screen source is anthropic.com/engineering/multi-agent-research-system, which on 2026-11-27 returned a 308 to the current page at [anthropic.com/research/multi-agent-research-system](https://www.anthropic.com/research/multi-agent-research-system) (2025-06-13; Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, and Daniel Ford).

Checked on 2026-11-27, Taipei time, against that essay: on BrowseComp, token usage alone explains 80% of performance variance, and token usage, tool-call count, and model choice together explain 95%. For speed, the lead agent spins up 3–5 subagents in parallel, and those subagents use 3+ tools in parallel; the official wording is that these changes “cut research time by up to 90% for complex queries,” letting Research do more work in minutes instead of hours. Effort is written into the prompt: a simple fact uses 1 agent and 3–10 tool calls; a comparison may use 2–4 subagents with 10–15 calls each; complex research may use more than 10. Early versions sometimes spawned 50 subagents for a simple query. Search should start short and broad, then narrow. Subagents should write results to files or external systems and pass back only a light reference, to reduce a “game of telephone.” Agents typically use about 4× the tokens of chat; multi-agent systems use about 15×; most coding tasks have fewer truly parallel parts than research. A different official figure is that a Claude Opus 4 lead with Claude Sonnet 4 subagents outperformed a single Opus 4 agent by 90.2% on an internal research eval. The title is about research time; do not conflate it with that eval score.

The on-screen Listing 1 is labeled “for Fable 5.2 in Claude Code,” with a decorative command `claude -p 「research [QUESTION]」`. That 20-line text is the author’s condensation, not the official Cookbook prompts; the essay points to open-source examples in [claude-cookbooks](https://github.com/anthropics/claude-cookbooks). Fable 5.2 is the author’s label, not a model name verified in this entry; see SEQ 0150 and 0133, but do not merge. See also SEQ 0069 (official Claude Code Agent Teams) and SEQ 0137 (a different subagent concept animation); do not merge those either. SkillSpector does not apply: no public skill or MCP repo for this prompt was found (the GitHub user 0xwhrrari returned 404 on this check).

Interactive recreation: [multi-agent-research-parts](https://wiki.singularityengine.dev/demos/multi-agent-research-parts/) (step through the six points and the two different 90% figures; the demo does not paste the 20-line prompt and does not start a research agent). GIF: roughly 7.0–13.5 s, as the six diagrams are highlighted in turn, with the prompt listing cropped out ([v101-multi-agent-research-parts.gif](https://wiki.singularityengine.dev/assets/gifs/v101-multi-agent-research-parts.gif)).

![Typography card with the six diagrams highlighted in turn; the prompt listing is cropped out](../../assets/gifs/v101-multi-agent-research-parts.gif)

### 0160　Altair AI: a concept HUD of Andrew Ng’s OpenWorker desktop assistant (andrewyng/openworker; the $4,000-a-month figure is a caption claim)

A dark concept dashboard presents andrewyng/openworker: notes become briefs, scheduled morning and weekly reports, Slack / calendar / code review, plus approval gates and an NVIDIA OpenShell sandbox for risky commands. This is an Altair concept HUD, not an official product recording. The repository and most feature blurbs check out; the on-screen 19.7K stars are slightly stale, and the $4,000-a-month figure and the dashboard’s hour and approval-rate typography are caption or HUD claims without an official source. Source: Video 116.

| Confidence | Stars | Source |
| --- | --- | --- |
| Concept animation · medium confidence (the monthly price and dashboard figures are claims) | 20,162 | [Video 116](https://www.facebook.com/reel/1156537100691883) |

An approximately 25.0-second vertical Facebook Reel from Altair AI (1080×1350, 30 fps; info.json timestamp 1796316722, i.e. 2026-12-03 16:52:02 UTC / 2026-12-04 00:52:02 Asia/Taipei; upload_date 20261203). Brian sent https://www.facebook.com/reel/1156537100691883 in chat at 2026-12-04 18:09 Asia/Taipei, not via LINE, with no caption of his own. The frame is a stylized dark concept dashboard titled andrewyng // OPENWORKER, tagged LOCAL-FIRST AGENT, APPROVAL GATE, and DOES THE WORK NOT THE CHAT — not an official product or a live recording. The bottom banner “Altair AI | Follow Altair AI for more tips & tricks” and the orange SAVE IT control are ordinary follow / save prompts, not comment-keyword bait, so this entry is not marked ⚠️. The Facebook caption matches the picture.

The caption says Andrew Ng put an assistant worth $4,000 a month on GitHub for free; OpenWorker has 19.7K stars and “skips the chat and just does the work”; it turns notes into a brief, doc or report, sends Slack messages, updates a calendar, reviews code, and drops a morning brief and a weekly report on autopilot; risky work is checked first, nothing runs without approval by default, and risky commands stay locked in an NVIDIA sandbox; it works with Claude, GPT, Gemini or a free local model and plugs into 25+ apps; to use it in your own app, run `npx @openworkerai/openworker-harness-builder --agent claude --project .`; non-coders can grab a Mac or Windows desktop app from the repo.

The top bar is fixed at 19.7K stars, 2.8K forks, and CONNECT 25+, while the approval percentage ticks between about 96.01% and 96.30%. The center is a work funnel (IN notes / slack / calendar / code, OUT brief / doc / report / reply). The live-task list rotates typography such as notes → finished brief, a draft doc, a Slack reply, a calendar move (ASK), a Gmail invoice (ASK), a shell `rm -rf` (LOCK), and review PR #412. There is also a MODEL MIX (Claude / GPT / Gemini / Local), a decision trace, connector calls, and an NVIDIA OPENSHELL panel. The running hour counter (about +413 h to +437 h) and AUTO ≈ 96.1% are HUD typography, not verifiable product telemetry. The footer types the same npx command as the caption.

Checked on the evening of 2026-12-04 Asia/Taipei (GitHub API, the tree, and public pages):

The official repository is [andrewyng/openworker](https://github.com/andrewyng/openworker), owned by GitHub user andrewyng (display name Andrew Ng; profile site [andrewng.org](http://andrewng.org)), MIT, not archived. That day it had 20,162 stars, 2,899 forks, and 135 watchers; it was created on 2026-07-20, last pushed at 2026-12-04 06:07:15 UTC (14:07:15 Asia/Taipei), default branch main, HEAD 83dc779b. The on-screen 19.7K stars are in the right direction but slightly stale; 2.8K forks are close to 2,899. The site [openworker.com](https://openworker.com) is titled “OpenWorker — Put AI to work.” and also showed 20.1k that day, closer to the API.

The caption’s “worth $4,000 a month” does not appear in the README, the release notes, or the homepage copy, so it is treated as a caption claim, not an official price. “Skips the chat and just does the work” is marketing language; the official site’s sample flows still show Approve / Not now. The README describes a Desktop App plus a Harness SDK and says the desktop app is in open beta.

Turning notes into briefs, documents and reports, and connecting GitHub, Slack, email and calendars, match the README use-case table; Slack can also mention @OpenWorker. Scheduled morning briefs and weekly reports match the README sentence “Schedule morning briefs, weekly reports and other repeatable tasks, with transcripts to review.” The caption’s “on autopilot” is a simplification: unattended asks park in an inbox, and unattended runs never self-approve. This entry did not retest the flows.

Approvals: the README’s “Governed by design” section says actions are approval-gated by default, with hard floors that cannot be lowered and an optional auto-approve path. The caption’s “nothing runs without your approval by default” is directionally right but less precise. NVIDIA sandboxing: commands and file tools can run in [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell), one Linux container per agent, with connectors left outside the wall; macOS can use the built-in sandbox and Windows a hidden local account that cannot see your profile. Sandboxing is optional, not the always-locked product recording the HUD suggests.

Models: the README lists OpenAI, Anthropic, Google Gemini, OpenRouter, or a local model through Ollama, LM Studio, llama.cpp or vLLM, which matches the HUD and caption. A “free local model” depends on the model you supply. “25+ connectors” is the wording on the README architecture diagram; this entry did not inventory the list. The HUD’s connector-call panel naming Slack, GCal, Gmail, GitHub, Notion, Drive and Jira is illustrative.

The caption’s `npx @openworkerai/openworker-harness-builder --agent claude --project .` matches `skills/README.md` exactly; the npm package exists, latest 0.1.0-beta.9 that day, MIT. Desktop app: the README offers macOS (Apple Silicon, signed and notarized) and Windows 10/11 x64 downloads (download.openworker.com), and says the Windows installer is not yet code-signed, so SmartScreen will warn. GitHub release v0.3.1 (2026-10-05) also has Linux and Intel Mac installers, which the caption does not mention. The app claims automatic updates, so this entry does not treat the current installer as identical to that tag.

SkillSpector static scan (2026-12-04 Taipei time, skillspector 2.12.0, `scan --no-llm`, commit 83dc779b): only the official agent skill `skills/openworker-harness-builder` was scanned, not the whole desktop app or SDK as one skill. 23 issues (4 HIGH, 16 MEDIUM, 3 LOW); risk score 57, severity HIGH, recommendation DO_NOT_INSTALL, max_issue_severity HIGH; coverage 94.1% (16 of 17 components fully inspected, 1 partial, status partial). These are pattern hits; DO_NOT_INSTALL is not proof of malware. The four HIGH findings are documentation mentions of `~/.env` or access tokens, not executable leakage. The Dockerfile hit labeled `rm -rf /` is actually `rm -rf /var/lib/apt/lists/*`. Most MEDIUM hits are the docs describing the official auto-approve option.

See also other Altair concept dashboards from the same uploader (for example SEQ 0158); the subjects differ, so do not merge. SEQ 0099 only mentions an Andrew Ng course in a different tool write-up, not OpenWorker, and should not be merged either. Interactive recreation: [openworker-desktop-facts](https://wiki.singularityengine.dev/demos/openworker-desktop-facts/) (fact cards comparing the caption, the picture and official docs; the page does not install anything or connect to your Slack or calendar). Audio: music (loudness range about 7.6 LU, true peak about -0.8 dBFS); the track is unlabeled; no separate verbatim transcript was made. GIF: four keyframes from about 3, 7, 15 and 20 s, showing the work funnel, live tasks and the NVIDIA OpenShell panel; the Follow banner is cropped and SAVE IT is kept ([v105-openworker-desktop-facts.gif](https://wiki.singularityengine.dev/assets/gifs/v105-openworker-desktop-facts.gif)).

![OpenWorker concept HUD showing the work funnel, live tasks and the NVIDIA OpenShell panel](../../assets/gifs/v105-openworker-desktop-facts.gif)

### 0168　⚠️ [hayderdotdev: Harness² lets an AI agent recursively improve its own setup (google-research/harness2; comment “HARNESS” for the setup guide)](https://github.com/google-research/harness2) ⚠️

A hayderdotdev reel of about 51 seconds that uses 3D robot animation to introduce Harness² (google-research/harness2). The model itself stays the same; what gets tested and improved is the execution setup around it (the harness: prompts, tools, memory, skills, and more), and the lessons from each improvement are kept for later tasks. The caption asks viewers to comment “HARNESS” to get the setup guide, so this is gated bait. The GitHub repo and the paper can be opened directly. SEQ 0130 (the so-called Google 9-page Agent Harness Engineering document) has a similar theme but is a different thing, so the two are not merged. Source: Video 124.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · animated explainer · mid-to-high credibility (the repo, Apache-2.0, the paper’s author affiliations, and the +11.5 points all match the README and paper; the on-screen star counter is out of date) | 27,918 (2026-12-11; 27,049 on screen) | ⚠️ [Video 124](https://www.facebook.com/reel/1010563482130010) ⚠️ |

hayderdotdev uploaded this vertical Facebook video of about 51.0 seconds (1080×1920, 30 fps, AV1; info.json timestamp 1796844676, which is 2026-12-09 19:31:16 UTC and 2026-12-10 03:31:16 Asia/Taipei; upload_date 20261209). Brian sent the [share link](https://www.facebook.com/share/r/1DE6r4Z7dx/) in chat, not through LINE. It resolves to video id 1010563482130010, [this reel](https://www.facebook.com/reel/1010563482130010). There is a voiceover (integrated loudness −14.1 LUFS, LRA 1.6 LU); the track is not named, and no verbatim transcript was made.

The caption reads: “Your AI agent can rewrite its own setup now 🧰”. It lists: Open source, from Google researchers; The model stays the same; The setup around it gets tested and improved; Real runs use paid model calls. It ends: “Comment HARNESS and I'll send you the setup guide.” The end card also shows a comment box with “harness” typed, followed by a mock DM: “Here's your setup guide”, Harness², and a Setup guide button. That is comment-keyword bait, so this entry is marked ⚠️. The public sources can be opened directly: [google-research/harness2](https://github.com/google-research/harness2), [the paper arXiv:2610.14224](https://arxiv.org/abs/2610.14224), and [the project site harness2.github.io](https://harness2.github.io/). The README’s Install section and the [setup guide](https://github.com/google-research/harness2/blob/main/docs/SETUP.md) are public too.

On screen: the GitHub page google-research / harness2, with Apache-2.0 license and 27.0k stars in the sidebar; the star counter animates from 2,178 to 27,049. A title card reads “It’s called Harness²”, with the subtitle “Recursive Agent Harnessing for an Open World”. The animation follows a robot, with captions including first does, that same, After that it, the right, what it learned, starts from, a single, by up to, and The code. A results screen quotes the README: “Across three professional benchmarks and four model–harness configurations, a single Harness² step improves GLM-5 and Gemini 3.5 Flash over their base harnesses, with gains of up to 11.5 points on WorkBuddy-Bench…”, with large “+11.5 pts” text. A demo screen shows `$ harness2-demo --output runs/demo --k 2`, under the README text “The local demo runs both recursion modes with deterministic editors and real Python executions. It requires no model credentials.” Code screens show the words “paid model” and “Codex or OpenCode”.

Checked on 2026-12-11, Taipei time (GitHub API, README, arXiv, and the Hugging Face paper page):

- [google-research/harness2](https://github.com/google-research/harness2) exists and is not archived: Apache-2.0, 27,918 stars, 2,788 forks; created 2026-10-06. Open source: matches.

- Stars: the sidebar reads 27.0k and the counter stops at 27,049; today it is 27,918. The on-screen number is out of date.

- From Google researchers: the paper lists affiliations Northwestern University and Google Cloud AI Research, and notes the first author did this work while interning at Google Cloud AI Research. The README disclaimer says “This is not an officially supported Google product.” So “from Google researchers” broadly holds, but it is not an officially supported Google product.

- Model stays the same, setup around it improved: the README defines a harness as the system around a model that enables it to act as an agent (prompts, tools, memory, skills, orchestration, and more). Harness² does two levels of recursion while keeping model weights fixed: task-level recursion refines the current task’s execution harness with a Propose–Probe–Compose step, and harnessing-level recursion updates a persistent improvement harness with adopted harnesses and evidence-supported lessons. It exposes eight editable components: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins. This matches the caption. Nothing was run for this entry.

- +11.5 points: the README and the paper abstract both say a single step improves by up to 11.5 points on WorkBuddy-Bench, 4.5 points on JobBench, and 11.8 percentage points on LAB’s partial pass rate. This matches the on-screen +11.5 pts. These are the authors’ own benchmark results and were not rerun here.

- Real runs use paid model calls: the README says “Model-backed runs incur API costs,” and says the local demo requires no model credentials. This matches the caption.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-11, Taipei time), on the whole repo (140 files, including third_party and tests): score 100, CRITICAL, DO_NOT_INSTALL; 123 issues (4 CRITICAL, 39 HIGH, 59 MEDIUM, 21 LOW); coverage 97.0% (129 of 133 components fully inspected, partial). All 4 CRITICAL hits are AST8 in test files under tests/. 46 hits are in third_party/. These are rule and pattern hits; DO_NOT_INSTALL is not proof of malware.

Interactive recreation: [harness2-recursive-harness-facts](https://wiki.singularityengine.dev/demos/harness2-recursive-harness-facts/) (a fact card; it does not comment or install anything). GIF: “It’s called Harness²” at about 6 seconds, “Its memory” at about 16 seconds, “a better setup” at about 30 seconds, and the +11.5 pts results screen at about 40 seconds; the end-card “comment harness” bait is omitted. Token usage: 未提供.

![It’s called Harness², memory, better setup, and the +11.5 pts results screen](../../assets/gifs/v113-harness2-recursive-harness.gif)

### 0170　[@cnemalek: seven GitHub repos for Anthropic’s “second brain” (the attached video is an unrelated company-folder concept animation)](https://x.com/cnemalek/status/2131004272460382438)

A long Arabic-language post on X by @cnemalek. It says the Anthropic team quietly published their internal Claude Code work on GitHub, all free, and calls it a “second brain”: seven repos, no templates, no setup wizard, and once you clone them Claude Code has the Anthropic team’s knowledge. The post lists them in two groups: three from Anthropic itself and four from the community. The 24-second video attached to the post has nothing to do with the list. It is a concept animation of a Claude Code company folder, the same footage as Video 90 (SEQ 0132). The post does not ask for a comment or a follow in exchange for links, and every link is a public GitHub page, so it is not marked ⚠️.

| Credibility | Stars | Source |
| --- | --- | --- |
| a post with a list · the repos are real and public · most descriptions match · the video does not match the text · mid credibility | see the seven repos below (2026-12-11) | [Video 126](https://x.com/cnemalek/status/2131004272460382438) |

Posted 2026-12-10 20:33 Asia/Taipei (X data: 2026-12-10T12:33:05Z). When read on 2026-12-11, X showed about 2,389 likes, 273 reposts, 4,304 bookmarks, 264,612 impressions, and 35 replies. The text is the full long post (note_tweet), not only the first 280 characters.

The seven repos the post lists, with stars, license, and status from GitHub pages and the API (2026-12-11, Taipei time; none archived):

- [anthropics/claude-code](https://github.com/anthropics/claude-code): Anthropic’s organization, 158,947 stars. The post says subagents run in parallel by default from v2.1.198.
- [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks): Anthropic’s organization, 56,084 stars, MIT. The post says it has runnable notebooks for the Orchestrator-Subagents pattern.
- [anthropics/skills](https://github.com/anthropics/skills): Anthropic’s organization, 206,920 stars. The post says it is the skills folder the Anthropic team uses with Claude (PDFs, documents, slides).
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents): community, MIT, 27,139 stars. The post says 100+ specialized subagents.
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI): community, MIT, 61,731 stars. The post says over 53K stars.
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph): community, MIT, 46,161 stars. The post says over 28K stars.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers): 92,752 stars, license field NOASSERTION. The post says 20+ MCP servers.

Checked on 2026-12-11, Taipei time (the full post text, the GitHub API and pages, and the claude-code CHANGELOG; nothing was cloned and run):

- All seven repos exist, are public, and are not archived, and the first three are in the anthropics organization. True.
- “Anthropic quietly published internal work”: claude-code, claude-cookbooks, and skills are public repos maintained by Anthropic, but the post gives no evidence that they are “internal work” or “quietly” published. That is the post’s framing and is unverified.
- “Subagents run in parallel by default from v2.1.198”: partly true. The claude-code CHANGELOG for 2.1.198 says “Subagents now run in the background by default” (so Claude keeps working), not in parallel. That version’s entries do not mention parallel runs.
- “Opus 5.5”: true. CHANGELOG 2.1.345 mentions Opus 5.5. The line about people still opening Opus 5.5 on an empty chat is the post’s tone, not checkable data.
- “claude-cookbooks has the Orchestrator-Subagents pattern”: broadly matches. patterns/agents/ holds orchestrator_workers.ipynb, async_multi_agent_orchestration.ipynb, and a README (a reference implementation of Building Effective Agents). The post says it is “the same code as in the article”; no article is attached, so it could not be compared.
- “anthropics/skills is the skills the Anthropic team uses”: partly. The README and folders exist and include document-type skills, but no public statement that the team itself uses them was found. Unverified.
- “VoltAgent has 100+ specialized subagents”: true. The categories folder holds 166 agent files and the README lists 170 entries. Dropping one into .claude/agents is the usage the repo’s README describes; it was not run here.
- crewAI “over 53K stars” and LangGraph “over 28K stars”: the lower bounds hold, but the numbers are out of date; the measured values are 61,731 and 46,161.
- modelcontextprotocol/servers “20+ MCP servers”: not true. The README says the repo houses only the small number of reference servers maintained by the MCP steering group. src/ now has 7 (everything, fetch, filesystem, git, memory, sequentialthinking, time), and the rest were moved to servers-archived.
- “Seven repos are the second brain” and “the gap ends in January”: the post’s metaphor and prediction, with no way to verify them.
- Video: 24 seconds, 1080×1350, no audio track. It is a Claude Code company-folder concept animation: seven steps, six departments, a setup timer going 5 → 17 → 22 → 37 minutes, and a final 7/7 Autopilot with a Telegram approval. It has no relation to any repo on the list and is the same footage as Video 90 (SEQ 0132, Altair AI). The 37 minutes, 20 leads, and similar numbers are animation claims, not measurements.
- No transcript: the video has no audio and no subtitles.

SkillSpector 2.12.0 `--no-llm` (rules and patterns only, so the hits are pattern hits; DO_NOT_INSTALL is not proof of malware; nothing was run). Only two repos that are mostly text and skill content were scanned; the other five are large code projects or well-known product repos and were not scanned one by one:

- anthropics/skills (commit c82f95b): 414 components, 367 scanned (88.6% coverage; some files only partly inspected), 196 hits (HIGH 57, MEDIUM 122, LOW 17), mainly Data Exfiltration (74), Excessive Agency (41), Privilege Escalation (21), and Dangerous Code Execution (16). Score 100 / CRITICAL / DO_NOT_INSTALL, driven by patterns in the example scripts and document skills across the whole repo, such as writing files and calling external programs.
- VoltAgent/awesome-claude-code-subagents: all 202 components scanned, 14 hits (HIGH 6, MEDIUM 4, LOW 4), mostly Excessive Agency (4) and Data Exfiltration (3). Also 100 / CRITICAL / DO_NOT_INSTALL.
- The other five repos were not scanned. If you use any of this, install only the single skill or single subagent you need, read it first, and do not clone a whole repo into a project.

Related entries: SEQ 0109 (15 GitHub repos for agent teams) and SEQ 0132 (the same company-folder concept animation from a different source). The theme and footage are similar but the sources and contents differ, so they are not merged.

Interactive recreation: [seven-repos-claim-check](https://wiki.singularityengine.dev/demos/seven-repos-claim-check/) (a fact card for the seven repos and the claims; it installs and clones nothing). GIF: four frames at about 1 s step 1/7 install, about 8 s 3/7 six departments, about 16 s 6/7 Make MCP, and about 23 s 7/7 Autopilot. They show the concept animation attached to the post, not any repo. Token usage was not provided.

![Four steps of the Claude Code company-folder concept animation attached to the post](../../assets/gifs/v115-x-cnemalek-seven-repos.gif)

### 0175　⚠️ [Luke Builds AI: Azaris, the hosted multi-model agent platform behind Jarvis, with one-click model switching and memory that follows (comment “Azaris” for the link)](https://azaris.ai) ⚠️

A reel of about 72 seconds from Luke Builds AI. He says many people asked how Jarvis actually runs, and shows the platform behind it, Azaris (azaris.ai). The footage is a phone-style recording of a monitor showing the Azaris web app: a column of his agents on the left, a model picker under the message box currently set to GPT-6.1 Sol, which opens to Claude models from Anthropic, Grok, DeepSeek, and others; then the “How do you want to talk to Jarvis?” channel picker (Telegram, iMessage, WhatsApp, WhatsApp Business, Discord, Slack, Buzz), the integrations list, and finally a full-screen voice interface where Jarvis introduces itself. The caption ends by asking viewers to comment “Azaris” to be sent the link, which is gated bait, so it is marked ⚠️; the platform and its docs are public websites, so this entry links azaris.ai directly and no comment is needed. This is a product promotion by a co-founder of Azaris, which the reel itself does not say (his longer YouTube video description does).

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · product tour · medium credibility (the platform, the model picker, the channels, and “1,000+ tools” match the official pages; “any model” and “memory follows in one click” are supported only by the screen and the vendor’s text, not tested; “free” is a 3-day trial, then $97 a month) | n/a (closed-source SaaS, no public repo) | ⚠️ [Video 131](https://www.facebook.com/reel/1782242676390235) ⚠️ |

Luke Builds AI uploaded this vertical Facebook video of about 72.4 seconds (1080×1920, AV1; info.json timestamp 1793489709, which is 2026-10-31 23:35:09 UTC and 2026-11-01 07:35:09 Asia/Taipei; upload_date 20261031; info.json view_count 31,535, while the title field says 65K views · 987 reactions). Brian sent the link https://www.facebook.com/reel/1782242676390235 in chat, not through LINE. It has audio (integrated loudness −14.1 LUFS) and burned-in English subtitles. The transcript was produced on the box with faster-whisper (small model) and checked against the subtitles and the public auto-captions of the same video on YouTube ([the YouTube copy from Luke Builds AI](https://www.youtube.com/watch?v=XUA0EfcbRfw)); automatic transcription can have small errors, so only the gist is quoted below.

Caption: “Many of you asked for it, so I am finally showing you how Jarvis actually runs. I can switch him between GPT-6.1, Claude, Grok, DeepSeek, pretty much any model. I just need to do one click and all his memory and everything he knows about how I work comes with him.” It ends with: Comment “Azaris” and I’ll send you the link. Tags #jarvis #aiagents #azaris.

Narration, in gist: many people ask how to get their own Jarvis, so today he shows the platform behind it, Azaris; like Grok Bot it lists all his agents on the side (the captions render this name as “Grockbots” or “Rockbot”, so which product he names cannot be confirmed from the captions), but he says it is “completely model agnostic”; right now Jarvis runs on GPT-6.1 Sol, and he can pick any Claude, Grok, or DeepSeek model instead; each agent gets its own phone number, so he can text it or have it call him (through the iMessage integration), plus Slack, Telegram, WhatsApp, and Discord; more than a thousand tools can be connected; opening the voice feature full screen lets him talk to Jarvis, who says “Hello everyone, I’m Jarvis, Luke’s assistant”. He closes by saying that if you want to check it out for free, comment Azaris.

On screen: an opening title card “How I built Jarvis” over a blue circular HUD; the Azaris web chat with the message box showing GPT-6.1 Sol; a model list (search box “Search models…”) showing Anthropic’s Claude Sonnet 5.5, Opus 5.5, Opus 5, Haiku 5.5, Fable 5, Opus 4.8, Opus 4.7, Sonnet 4.6, and Opus 4.6, each tagged “Uses AI credits”, 1M context, and a $ price marker; a left icon rail with icons for several model providers (by their logos: OpenAI, Google Gemini, xAI, DeepSeek, and others); the channel picker “How do you want to talk to Jarvis?” with Telegram, iMessage, WhatsApp, WhatsApp Business…, Discord, Slack, and Buzz; the integrations window, a wall of app icons; and the closing full-screen voice HUD. Text visible in the chat window also says that when a new model comes out, Azaris already knows you, so you do not have to teach another assistant from scratch. There is no end card.

Checked on 2026-12-13, Taipei time ([azaris.ai docs](https://azaris.ai/docs/what-is-azaris), [launch.azaris.ai](https://launch.azaris.ai/), the [FAQ](https://azaris.ai/docs/faq), the [platform walkthrough](https://azaris.ai/docs/video-tutorials/azaris-walkthrough), the [Inkbox blog](https://inkbox.ai/blog/azaris-assistants-on-imessage-and-phone-calls), and [OpenAI’s GPT-6.1 Sol announcement](https://openai.com/index/introducing-gpt-6-1-sol/)):

- The platform exists and is the one used in the Jarvis videos: true. azaris.ai has a docs site; the launch.azaris.ai home page says “Get your own Jarvis” and “Every Jarvis video you’ve watched was running on Azaris”.
- The author’s tie to the product: the reel does not say. Luke’s longer YouTube video description says he is a co-founder of Azaris, and that Azaris is a platform he and a co-founder built on the Hermes harness. So this is a founder’s product promotion, not a third-party review.
- “Model agnostic”: partly true. The official docs and Inkbox both say model-agnostic; the FAQ says the plan includes monthly AI credits and you can also connect your own ChatGPT plan or an OpenAI or Claude key; the walkthrough says you pick the model in the chat, with GPT models running on your ChatGPT plan and the others on Azaris credits. The picker on screen is a finite catalog (with search and price tiers), not “any model”.
- GPT-6.1 Sol, Claude, Grok, and DeepSeek can all be chosen: GPT-6.1 Sol exists (OpenAI’s announcement page, API id gpt-6.1-sol); the Claude models, Grok, and DeepSeek appear in the on-screen list and provider icons, but the official docs do not name Grok or DeepSeek and nothing was operated here, so this is “visible on screen, not independently verified”.
- “One click and the memory comes with him”: partly. The docs say memory lives in a dedicated memory service and every channel shares the same agent and memory, and the model is chosen in the chat; that is consistent with the video, but nobody tested whether memory is fully preserved across a model switch. The docs also say the memory is built from your conversations by the AI models named in the privacy policy.
- “Each agent gets its own phone number; text it or have it call you”: partly. The Inkbox blog (2026-11-04) says Inkbox provides the iMessage and phone channels, and the Azaris site lists iMessage and calls both ways; “one number per agent” was not found in public docs.
- The channel list (iMessage, Slack, Telegram, WhatsApp, Discord): partly. The on-screen picker has WhatsApp and WhatsApp Business; the FAQ lists only Telegram, Slack, Discord, and Buzz, and the site home page lists iMessage, Telegram, Slack, and Discord, with no WhatsApp. The docs may lag the product, or the feature may not be fully open.
- “Over a thousand tools”: the official claim is as stated. launch.azaris.ai says “1,000+ integrations”; Luke’s longer video says about 1,300. This is the vendor’s own number, not independently verified.
- “Check it out for free”: partly. The site says “Free for 3 days”, then $97 a month, cancel anytime; it is not free long term.
- The comparison with Grok Bot (that it is not fully model agnostic): not checked, and the video gives no evidence.
- What the “Azaris” comment returns: we did not comment and did not receive the message; the public site opens directly. The FAQ lists an affiliate program (40% on Business payments, $10 a month on other plans), so the DM’d link could be a referral link; there is no evidence either way, just a heads-up.
- Security: the video does not assess it. The docs describe one isolated machine per customer, keys in a vault, and an action log, but that is the vendor’s own description and was not verified here; the agent reads email and calendars and can send messages, so judge the permissions yourself before connecting anything.

SkillSpector: not run. Azaris is a closed-source hosted service, with no public repo or skill package to scan.

Related entries: SEQ 0041 (Apex, a JARVIS-style AI chief-of-staff interface) and SEQ 0159 (Fatih Makes, a Jarvis / Holo Desk gesture demo) only share the Jarvis name; their content and sources differ. SEQ 0110 (the Fable 5.2 CEO) is about dividing work among several models inside one workflow, which differs from this entry’s “switch the model, keep the memory”. None are merged.

Interactive recreation: [azaris-jarvis-claims-check](https://wiki.singularityengine.dev/demos/azaris-jarvis-claims-check/) (a fact card listing the video’s claims and their verification status; it does not connect to Azaris and posts no comment). GIF: about 13 s the GPT-6.1 Sol message box, about 19.5 s the model list, about 31 s the channel picker, about 47 s the integrations window, and about 59 s the full-screen voice HUD; there is no end card to skip. Token usage was not provided.

![The Azaris message box, model list, channel picker, integrations window, and voice interface](../../assets/gifs/v120-azaris-jarvis-model-agnostic.gif)

### 0177　⚠️ [ai.native.founder (Christian A): Software Factory 101, a software factory that learns and heals itself (comment “factory” for the full guide)](https://factory.ai-native-founder.com/) ⚠️

A reel of about 66 seconds from the Instagram account ai.native.founder (display name Christian A), with the title card “Software Factory 101”. The footage is a phone recording of a monitor showing a web page: an interactive diagram of a software factory. It first shows the whole factory (work queue, agents processing work, review gate, corrections, self-improving and self-learning), then zooms into the core harness (an agent running in a loop, with access to tools and information, memory to self-improve, and checks that confirm the quality bar), and finally scrolls to a text page saying an AI-native company “runs like a software factory that learns and heals itself”. The caption ends by asking viewers to comment “factory” to get the full guide and how to build one, which is gated bait, so it is marked ⚠️. The one-pager web page shown in the video is itself public, so this entry links factory.ai-native-founder.com directly and no comment is needed.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · concept diagram · medium-high credibility (the parts on the diagram, the definition, and the page text match the public one-pager; “each new feature takes less time and money” is the page’s own claim with no data; the full guide offered for a comment was not obtained) | n/a (no repo) | ⚠️ [Video 133](https://www.instagram.com/reel/Dgt5pjzNSI4/) ⚠️ |

ai.native.founder uploaded this vertical Instagram video of about 66.3 seconds (1080×1920, VP9; info.json timestamp 1796796575, which is 2026-12-09 06:09:35 UTC and 2026-12-09 14:09:35 Asia/Taipei; upload_date 20261209; 4,645 likes when fetched, no view count). Brian sent the link from his phone on 2026-12-21 at 14:40, not through LINE. It has audio (integrated loudness −15.0 LUFS) and burned-in English subtitles. The transcript was produced on the box with faster-whisper (small) and checked against the subtitles; only the gist is quoted below.

Caption: “A software factory is one that learns and heals itself. Agents do the core work, and people work alongside them, steering and making the calls. Every lesson improves the entire company. The basic unit of a software factory is an agent working in a loop, and a software factory is composed of many of these loops running at once.” It ends with: Comment “factory” to get access to the full guide and how to build a software factory.

Narration, in gist: this is a software factory, made of a work queue, agents doing the work, and a review gate that checks whether the work is correct; what works ships to production, and learnings feed into the company brain so it keeps getting better, with agents self-improving and self-learning. At the core is a harness: an agent running in loops, with tools to do the job and read information, memory so it can self-improve and self-learn, and checks so the work meets the quality bar before it is done. An AI-native company runs like a software factory that learns and heals itself; at the core, agents build in self-improving loops, and people and agents work together in the same session. When a software factory is working, each new feature takes less time and money to build, because it compounds on the work done before. Finally: comment factory to get access to this full guide on building a software factory.

On screen: the title “Software Factory 101” at the top, a browser tab bar with several tabs, and an address bar where “…/one-pager” is legible. Diagram labels appear in turn: A WORK QUEUE, THAT ARE PROCESSING, A REVIEW GATE, CORRECT, SELF IMPROVING AND SELF LEARNING, A HARNESS IS, IT HAS ACCESS, DONE AND READ INFORMATION, SELF LEARN, QUALITY BAR BEFORE. The Company brain counter on the diagram changes, and values such as 167 lessons were read; it is an illustrative animation. Later a text page: the THE DEFINITION paragraph reads “An AI-native company runs like a software factory that learns and heals itself…”, THE SHIFT is a comparison table of AI-assisted and AI-native, and the page notes that the loop, harness, and factory follow Addy Osmani’s model while the learning loop is the author’s addition. There is no end card.

Checked on 2026-12-21, Taipei time (the [public page “The AI-Native Company”](https://factory.ai-native-founder.com/) and the [AI-Native Founder home page](https://www.ai-native-founder.com/)):

- The public source exists: true. factory.ai-native-founder.com is titled “A software factory that learns and heals itself.”, and its opening text is almost identical to the caption; the page has the four-layer explanation and the definition section. The address bar in the video shows “…/one-pager”, but that path returns 404 today, while the home page ai-native-founder.com mentions “The AI-Native Company one-pager”.
- “The basic unit is an agent working in a loop, and a factory is many loops running at once”: matches the public page’s wording, “The basic unit is one agent working in a loop, and a software factory is many of those loops running at once.”
- The parts (work queue, harnessed loops, review gate, production, company brain): match the public page. The public page labels the first three layers (loop, harness, factory) as following Addy Osmani’s model and the learning loop as the author’s addition; the video does not mention Osmani.
- What the harness contains (sandbox, tools, memory, done checks): matches the second layer on the public page.
- “People and agents work together in the same session” and “each new feature takes less time and money”: the first matches the definition on the public page; the second is the page’s own sentence, “When it works, each new feature takes less time and money to build than the one before.” It is the author’s claim, the page gives no data, and it cannot be verified here.
- The case figures on the public page (company-reported numbers from Stripe, Ramp, Anthropic, and others): not shown in the video and not checked one by one here.
- The “comment factory for the full guide” offer: we did not comment and did not obtain it. The home page ai-native-founder.com offers “Get the free lesson”, which opens after you confirm your email and includes the one-pager, a loop demo, and a first lesson; there is no evidence that a comment returns the same thing.
- The author: the home page’s “About Christian” says he led AI GTM at Superhuman and worked on Grammarly’s Event Store; that is the author’s own statement and was not independently checked.
- Security and real-world effect: the video is a concept diagram, shows no working system, and gives no data.

SkillSpector: not run. This is a concept diagram and a web page, with no public repo or skill package to scan.

Related entries: SEQ 0117 (SkillTree, a shared Company Brain), SEQ 0168 (Harness², an agent recursively improving its own harness), and SEQ 0078 (Paperclip, running agents like a company) all touch agent organization or harnesses, but their sources and content differ, so they are not merged. A talks entry also mentions the term software factory, but only the wording is shared.

Interactive recreation: [software-factory-101-layers](https://wiki.singularityengine.dev/demos/software-factory-101-layers/) (a four-layer card: loop, harness, factory, learning loop, listing the verification status and the “factory” comment bait; it connects to no external service and posts no comment). GIF: about 2 s the whole factory diagram, about 10 s the work queue and review gate, about 20 s the company brain, about 29 s the harness, about 36 s the harness parts, and about 46 s the definition page; there is no end card. Token usage was not provided.

![The Software Factory 101 factory diagram, harness, and definition page](../../assets/gifs/v122-software-factory-101.gif)

### 0186　[搬砖阿灿 (@Linwzot): Google Research’s Harness², which lets an AI agent recursively improve its own execution harness (google-research/harness2)](https://github.com/google-research/harness2)

A long X post by 搬砖阿灿 (@Linwzot) with an attached video of about 47 seconds and no audio. The post says Google Research has open-sourced Harness²: the model itself is left unchanged, and the agent repeatedly optimizes its own execution harness based on run results, adjusting eight parts — system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins. The process runs as two levels of recursion, one improving the current task and one accumulating experience for later tasks. The post also gives the official test gains and says Codex and OpenCode can both be connected and the project is Apache 2.0 open source, and it ends by noting this is a research framework and the gains come from the authors’ own experiments. The post links the GitHub repo and the paper directly, with no comment-for-link request, so it is not marked ⚠️. The video is a recording of the animated presentation on the project site harness2.github.io.

| Credibility | Stars | Source |
| --- | --- | --- |
| project introduction · credibility medium-high (the repo, Apache-2.0, the eight components, the two recursion levels, Codex/OpenCode, and the +11.5 points and +11.8 percentage points all match the README and the paper; “GitHub 星数达到 33.5 万” does not match the actual star count) | 33,789 (2026-12-28; 27,918 when SEQ 0168 was filed) | [X post](https://x.com/Linwzot/status/2137341509334646796) |

An X post by 搬砖阿灿 (@Linwzot), posted 2026-12-28 00:15 UTC, which is 2026-12-28 08:15 Taipei time; about 2,611 views and 21 likes when fetched. Brian sent this link from his phone on 2026-12-28, not through LINE. The attached video is about 47 seconds, 1920×1080, H.264, and has no audio track, so no transcription was made. It is not a talk. The post is a single long post; its conversation_id is the post itself.

Post highlights:

- It opens with “谷歌这次是让 AI Agent 学会自我进化了？”, says Google Research has open-sourced Harness², and writes “GitHub 星数达到 33.5 万”.
- The core idea is that the model stays unchanged and the agent repeatedly optimizes its own execution harness; an ordinary agent can only start over after a failure, while Harness² uses the run results to adjust eight components.
- Two levels of recursion: one makes the current task go better, and one accumulates experience so later tasks go more smoothly.
- Official test data: up to 11.5 points on WorkBuddy-Bench, and up to 11.8 percentage points on the LAB partial pass rate.
- Codex and OpenCode can both be connected, and the project is Apache 2.0 open source. It links [google-research/harness2](https://github.com/google-research/harness2) and the [paper arXiv:2610.14224](https://arxiv.org/abs/2610.14224).
- It ends by saying this is a research framework, not a ready-to-use personal assistant, and the gains come from the authors’ experiments and may not carry over to other tasks.

On screen (the animated presentation on the project site harness2.github.io):

- Header: the Google logo, harness2.github.io, the title “Harness²: Recursive Agent Harnessing for an Open World”, and an author line listing Northwestern University and Google Cloud AI Research.
- “Recursive self-improvement in an open world.”: a Stronger across three domains bar chart (Code, Web, Office, comparing Base harness, Meta-Harness, and Harness²), and a Scale task-level recursion line chart.
- “New tasks. New demands.”: Code, Web, and Office tasks feed an agent made of a Model and a Harness.
- “Eight components. One harness.”: System prompt, Guardrails, Memory, Tool guidance, Subagents, Skills, Scripts, Plugin.
- “Harness the agent.”: the three steps Propose, Probe, Compose.
- “Two ways to recurse.”: Parallel and Sequential task-level recursion.
- “Then harness its self-improvement.”: the improvement harness is updated from adopted harnesses, supported lessons, and the next task.
- “One step. Consistent gains.”: WorkBuddy-Bench +11.5, JobBench +4.5, LAB +11.8.
- End card: “Harness the agent. Then harness its self-improvement.” with a harness2.github.io button; small print at the bottom says “This work was done while Ruiyao interned at Google Cloud AI Research.”

Checked on 2026-12-28, Taipei time (GitHub API, README, arXiv, and the project site):

- [google-research/harness2](https://github.com/google-research/harness2) exists and is not archived, licensed Apache-2.0, with 33,789 stars and 3,309 forks. Open source and Apache 2.0: matches.

- “GitHub 星数达到 33.5 万”: does not match. 33.5 万 is 335,000; the actual count is 33,789 stars, about 3.4 万.

- “Open-sourced by Google Research”: roughly true, with a caveat. The repo is under the google-research organization; the paper’s author affiliations are Northwestern University and Google Cloud AI Research; the README disclaimer says “This is not an officially supported Google product.”

- Model unchanged, harness improved, eight components: the README says Harness² runs two levels of recursion while keeping model weights fixed, and the editable components are system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins. Matches.

- Two levels of recursion: the paper abstract says task-level recursion refines the current task’s harness with Propose–Probe–Compose, and harnessing-level recursion updates a continual improvement harness from these edits. Matches, and the video shows both levels.

- +11.5 points and +11.8 percentage points: the README and the paper abstract both say a single step improves results by up to 11.5 points on WorkBuddy-Bench, 4.5 points on JobBench, and 11.8 percentage points on LAB. Matches. These are author-reported results and were not rerun here. A reply to the post points out that in Table 1 of the paper, GLM-5 with OpenCode goes from 64.2 to 75.7 on WorkBuddy-Bench, which matches the paper.

- Codex and OpenCode supported: the README says it supports OpenCode and Codex executors. Matches. The README also warns that executor network access is unrestricted and Codex runs with its sandbox disabled.

- The project site [harness2.github.io](https://harness2.github.io/) opens, and the video is the animated presentation on that site.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-28, Taipei time), scanning the whole repo (commit 6868817, 140 files): score 100, CRITICAL, DO_NOT_INSTALL; 123 issues (CRITICAL 4, HIGH 39, MEDIUM 59, LOW 21); coverage 97.0% (130 of 134 components complete). All 4 CRITICAL findings are AST8, in test files under tests/. 46 findings are in third_party/. The result is the same as when SEQ 0168 was filed. These are rule and pattern hits; DO_NOT_INSTALL is not proof of malware.

Related entries: SEQ 0168, “hayderdotdev: Harness² lets an AI agent recursively improve its own setup”, covers the same google-research/harness2 project, but its source is hayderdotdev’s Facebook reel (a 3D robot animation, comment “HARNESS” for the guide, marked ⚠️). This one is @Linwzot’s X post, and its video is the project site’s animated presentation, so it is filed separately and the two cross-reference each other.

Interactive recreation: [harness2-x-linwzot-facts](https://wiki.singularityengine.dev/demos/harness2-x-linwzot-facts/) (a fact card listing the post’s claims and the check results; it connects to no external service). GIF: the project site’s animated presentation at about 1 s, 5 s, 9 s, 17 s, 25 s, 33 s, 37 s, and 41 s; the closing project logo screen is left out. Token usage was not provided.

![Harness² project-site animated presentation: results across three domains, eight components, Propose–Probe–Compose, two recursion modes, and the +11.5, +4.5, +11.8 gains](../../assets/gifs/v131-harness2-project-site.gif)

### 0195　[急急国王 (@libhhv) recounts Lauren Tan’s (poteto) seven-step software factory and seven open-source repositories](https://x.com/0xCodez/status/2137619388945604997)

A roughly 28-second video and long post by the X account 急急国王 (@libhhv), recounting Codez’s (@0xCodez) summary of Lauren Tan’s (@poteto) software factory: find bottlenecks, divide work through a lead bot that writes no code, install the pstack skills, verify before merging, turn mistakes into rules, run overnight, and review results. The video itself says the interface is an unofficial concept and that the bot jobs, tasks and counts on screen are examples.

| Credibility | Stars | Source |
| --- | --- | --- |
| recounted · concept showcase · mid-to-high credibility (pstack’s 60 skills, 22 playbooks and overnight prompt match the public repository; several links are truncated, and Verific is not a separate tool; team figures are the speaker’s own; the video is an unofficial concept) | Multiple repositories; see list below | [Video 151](https://x.com/libhhv/status/2137916304212574469) · [Codez’s original post](https://x.com/0xCodez/status/2137619388945604997) |

An X video of about 28.1 seconds with a long post, [Video 151](https://x.com/libhhv/status/2137916304212574469) (1920×1200, 60 fps, H.264), posted by 急急国王 (@libhhv) on 2026-12-29 22:19 Taipei time; about 321,820 views were recorded at capture, and the account, with about 2,773 followers, describes itself as covering rational commentary, AI and finance. Brian sent the link to this post’s video directly in chat on 2026-12-30. The closing link to the “original full configuration” is the truncated http://x.com/0xCodez/status; comparing the content, this long post is essentially a Chinese rewrite of [the seven-step English post by Codez on 2026-12-29 02:39 Taipei time](https://x.com/0xCodez/status/2137619388945604997), and both videos last 28.08 seconds. The Codez post opens by saying there are 10 GitHub repositories, while the Chinese post says 7. Audio: faster-whisper recognized only music, with no narration.

Key points of the post: a lead bot that writes no code (Matcha) assigns work, while other bots handle user feedback, development, verification and cleanup; work moves through planned, building, verifying, awaiting approval and merged; merging requires video proof; after fixing a mistake, delete the bad example and write a rule. Overnight runs require manual approval for login and payment features, one PR per bug, and no merge without video verification. It ends by suggesting viewers bookmark the 7 repositories.

On screen:

- About 0–2 s: the “Lauren Tan Software Factory” overview shows 10,926 PRs merged in October, a June-to-October bar chart, and five lead bots: Daifuku, Crumb, Matcha, Gyoza and Katsu; repositories including pstack are listed below.
- About 2–8 s: the Build loop opens, with a board divided into Planned, Building, Proving, Needs you and Merged, and each agent’s computer screen below.
- About 9–15 s: a new factory is created by entering the overnight /poteto-mode prompt; the goal, roles, workflow, checks and pstack appear, and Start the factory is clicked.
- About 15–23 s: the Night shift board shows agents fixing bugs, recording proof and merging tasks automatically.
- About 24–28 s: the video returns to the overview. The bottom of the video is labelled “Unofficial concept” throughout, meaning the interface is an unofficial concept and the bot jobs, tasks and counts on screen are examples.

Verification (2026-12-30 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| pstack contains 60 free skills, and poteto-mode has 22 playbooks | verified | [pstack in cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) is MIT-licensed; skills/ contains 60 SKILL.md files, with 3 additional automation skills. poteto-mode/playbooks/ has exactly 22 files. setup-pstack selects models and budget, and make-bot-ui builds button interfaces that wake a Grok Bot. |
| Overnight prompt /poteto-mode i'm going to bed. … | verified | The [pstack README](https://github.com/cursor/plugins/tree/main/pstack) contains the same prompt. The Codez post also says the prompt comes from her own README. |
| The post lists links to 7 open-source repositories | partly incorrect | [The Codez post](https://x.com/0xCodez/status/2137619388945604997) keeps the full URLs: pstack is cursor/plugins/tree/main/pstack, verification is poteto/verification-skill-example, and the others are microsoft/playwright, antithesishq/bombadil and poteto/brainmaxxing. The Chinese post saved these truncated URLs as links; the truncated github.com/poteto/verific, microsoft/play, antithesishq/b and poteto/brainma do not exist. “Verific” treats a truncated URL as a tool name; it is actually an example verification skill for a fictional app. The truncated pstack link still opens the parent repository cursor/plugins. |
| noodle orchestrates agents in the terminal; how explains old code; brainmaxxing retains lessons | verified | [poteto/noodle](https://github.com/poteto/noodle) is a skill-based agent orchestrator written in Go; [poteto/how](https://github.com/poteto/how) explains codebase architecture, and pstack also contains a how skill; [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) is persistent Markdown memory for Claude Code. |
| From June to October, monthly merged PRs rose from 809 to 10,926 and contributors from 15 to 227 | speaker’s statement | SEQ 0144 records that Lauren Tan’s AI Engineer CODE 2026 slide shows 10,926 PRs merged in October, and that about 227 people contributed at least one PR in October. These are the speaker’s own figures and were not independently verified. |
| Personal monthly merged PRs rose from 685 to 3,127; rollback rate about 1/200 | unverified | SEQ 0144 records only about 3,000 personal PRs in the previous month and a revert rate of about 0.5%; the slide’s revert rate is the percentage of reverted commits. The exact figures 685 and 3,127 appear only in the Codez post and this retelling. |
| A bad timer fix was copied into 183 timers within 5 weeks; lint rules grew from 7 to 167, and comments fell from 65,824 to 1,227 | unverified | Consistent with the Codez post, which says the timer incident happened at Cursor. No public data was found to check these changes; the video overview also shows 167 lint rules. |
| The video shows Lauren Tan’s software factory setup | unofficial concept | The bottom of the video reads “Unofficial concept. Bot jobs, tasks and counts on screen are examples.” The video is therefore a concept interface based on her public methods, not a recording of the system she actually uses. The repository star counts on screen are also lower than the current counts. |

Repositories and stars (2026-12-30 Taipei time, checked against the full URLs in the Codez post):

| Repository | Stars | License | Use |
| --- | --- | --- | --- |
| [poteto/noodle](https://github.com/poteto/noodle) | 2,358 | MIT | Go tool for skill-based agent orchestration |
| [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) | 31,924 (entire parent repository) | MIT (pstack) | 60 workflow skills |
| [poteto/how](https://github.com/poteto/how) | 1,399 | MIT | Explains codebase architecture |
| [poteto/verification-skill-example](https://github.com/poteto/verification-skill-example) | 402 | Not listed on GitHub | Example verification skill and feature map |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 103,879 | Apache-2.0 | Web testing and automation |
| [antithesishq/bombadil](https://github.com/antithesishq/bombadil) | 4,478 | MIT | Property-based testing for web and terminal UIs |
| [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) | 770 | MIT | Persistent Markdown memory |

Neither the video nor the caption requires commenting with a specific keyword to receive a link, so no warning is applied.

SkillSpector 2.12.0 static scan (2026-12-30 Taipei time, `scan --no-llm`, one repository at a time, up to 120 seconds each; for cursor/plugins only the pstack subdirectory was scanned):

- poteto/noodle: SkillSpector: scan not completed (timed out).
- cursor/plugins/pstack: SkillSpector: scan not completed (timed out).
- poteto/how: score 0, LOW, SAFE; 0 pattern hits (none).
- poteto/verification-skill-example: score 8, LOW, SAFE; 1 pattern hits (MEDIUM 1).
- microsoft/playwright: SkillSpector: scan not completed (timed out).
- antithesishq/bombadil: SkillSpector: scan not completed (timed out).
- poteto/brainmaxxing: score 89, CRITICAL, DO_NOT_INSTALL; 6 pattern hits (HIGH 3, MEDIUM 3).

This is a rule and pattern scan, not confirmation of vulnerabilities; assess the repositories before installing.

Related entries: SEQ 0144 is Lauren Tan’s own AI Engineer CODE 2026 talk, which already covers pstack, Bombadil and the same team figures; SEQ 0149 is her conversation with Matt Pocock; SEQ 0177 is another software factory concept diagram; the Software development and quality category also has Playwright MCP. This is a different video and a different retelling, so it is a separate entry with cross-references.

Interactive recreation: [lauren-tan-software-factory-seven-repos-facts](https://wiki.singularityengine.dev/demos/lauren-tan-software-factory-seven-repos-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). GIF: 8 frames at about 1, 4, 8, 14.5, 17, 21, 24 and 27 seconds, showing the overview, the development board, creation of an overnight factory and the night shift. Token usage not provided.

![急急国王 (@libhhv) recounts Lauren Tan’s (poteto) seven-step software factory and seven open-source repositories](../../assets/gifs/v140-lauren-tan-software-factory-concept.gif)

### 0197　[msitarzewski/agency-agents: The Agency, 284 installable specialist AI agents across 18 divisions (MIT)](https://github.com/msitarzewski/agency-agents)

msitarzewski/agency-agents (The Agency) is an open-source, MIT-licensed library of AI agent personas maintained by Michael Sitarzewski and the community. Each agent is a Markdown prompt file with frontmatter that defines an identity and personality, core mission, workflows, deliverables and success metrics; the files are not standalone models or programs. There are currently 284 agents in 18 divisions, including engineering, design, marketing, product, testing and security. They can be installed with the desktop app or converted and installed into tools such as Claude Code, Cursor and Codex with scripts/convert.sh and scripts/install.sh.

| Credibility | Stars | Source |
| --- | --- | --- |
| open-source repository · high credibility (agent count, divisions, installation scripts and license checked against the GitHub API and repository contents; the README’s claim of production testing was not separately tested) | 179,315 (2027-01-01) | [Video 153](https://github.com/msitarzewski/agency-agents) · [GitHub repository](https://github.com/msitarzewski/agency-agents) |

On 2027-01-01, Brian sent the GitHub repository [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) directly in chat. This entry records only the repository and there is no video; following the numbering used for non-video entries such as SEQ 0187, the source row is Video 153. The checked version is the latest commit on main, [fd23acf](https://github.com/msitarzewski/agency-agents/commit/fd23acfd643df79c208da537d94a2ba7afc1fe6a), from 2026-12-28 15:56 Taipei time, which updated the copyright holder in LICENSE. The content is public and links directly to the original repository, so no warning is applied.

Structure:

`divisions.json` is the authoritative list of divisions. `scripts/` contains conversion, installation and checking scripts. `integrations/` contains conversion documentation and outputs for each tool, which are not source agents. `strategy/` contains coordination playbooks and runbooks (`strategy/runbooks.json` has 4), and `examples/` contains workflow examples; neither is counted among the 284 agents. [Frontend Developer](https://github.com/msitarzewski/agency-agents/blob/fd23acfd643df79c208da537d94a2ba7afc1fe6a/engineering/engineering-frontend-developer.md), for example, starts with frontmatter for name, description, color, emoji and vibe, followed by its identity, core mission and other sections.

Divisions (commit fd23acf):

| Division | Agents | Examples |
| --- | --- | --- |
| [Academic](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/academic) | 6 | Historian, Psychologist |
| [Design](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/design) | 10 | UI Designer, Brand Guardian |
| [Engineering](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/engineering) | 67 | Frontend Developer, AI Engineer |
| [Finance](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/finance) | 5 | Financial Analyst, Tax Strategist |
| [Game Development](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/game-development) | 21 | Game Designer, Godot Gameplay Scripter |
| [GIS](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/gis) | 13 | GIS Analyst |
| [Healthcare](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/healthcare) | 3 | Clinical Evidence Agent |
| [Marketing](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/marketing) | 37 | Reddit Community Builder |
| [Paid Media](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/paid-media) | 7 | Paid Media Auditor |
| [Product](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/product) | 6 | Product Manager, Sprint Prioritizer |
| [Project Management](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/project-management) | 7 | Meeting Notes Specialist |
| [Research](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/research) | 1 | Research Synthesist |
| [Sales](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/sales) | 9 | Sales Engineer, Deal Strategist |
| [Security](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/security) | 12 | Security Architect, Application Security Engineer |
| [Spatial Computing](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/spatial-computing) | 6 | visionOS Spatial Engineer |
| [Specialized](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/specialized) | 59 | Agents Orchestrator |
| [Support](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/support) | 6 | Analytics Reporter |
| [Testing](https://github.com/msitarzewski/agency-agents/tree/fd23acfd643df79c208da537d94a2ba7afc1fe6a/testing) | 9 | Accessibility Auditor, Performance Benchmarker |
| Total (18 divisions) | 284 | |

Installation:

- The README recommends the separate [Agency Agents desktop app](https://agencyagents.app) for macOS, Linux and Windows, which browses and installs agents; on a Mac, it can also be installed with `brew install --cask msitarzewski/agency-agents/agency-agents`.
- Claude Code: after cloning the repository, run `./scripts/install.sh --tool claude-code`, or manually copy a division’s Markdown files into `~/.claude/agents/`, for example `cp engineering/*.md ~/.claude/agents/`.
- Other tools: run `./scripts/convert.sh` to generate each tool’s format, then `./scripts/install.sh` to choose interactively, or name a tool directly, such as `./scripts/install.sh --tool cursor` or `./scripts/install.sh --tool codex`. The README’s supported-tools section lists 17 tools, including Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI and OpenCode; tools.json also registers Mistral Vibe and ZCode, for 19 in total.
- To install a subset, use `--division engineering,security`, `--agent frontend-developer,ui-designer` or `--agents-file`; add `--dry-run` to preview. The files can also be read and adapted without installing them.

Verification (2027-01-01 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| 284 specialist agents in 18 divisions | verified | Checking the 18 directories listed in divisions.json gives 284 Markdown files with a name in their frontmatter, matching the README’s Stats. The largest divisions are Engineering (67), Specialized (59) and Marketing (37). |
| 179,315 stars and 29,295 forks | verified | The GitHub API returned 179,315 stars and 29,295 forks on 2027-01-01 at 10:54 Taipei time. The repository was created on 2025-10-13, uses main as its default branch and is not archived. |
| MIT license | verified | Both [LICENSE](https://github.com/msitarzewski/agency-agents/blob/fd23acfd643df79c208da537d94a2ba7afc1fe6a/LICENSE) and the GitHub API indicate MIT, with copyright 2025 Michael Sitarzewski. The README says “Attribution appreciated but not required”, but the LICENSE text requires the copyright and permission notices to be included in all copies or substantial portions; the LICENSE is the controlling text. |
| Scripts convert, install and select subsets of agents | verified | The repository contains scripts/convert.sh and scripts/install.sh, and the installer supports --tool, --division, --agent, --agents-file and --dry-run. The scripts were read; nothing was installed. |
| OpenCode registers only about 119 agents | author’s statement | The README warns that OpenCode currently registers only about 119 agents and drops the rest, and recommends installing a subset with --division. This limitation was not tested. |
| Agents are battle-tested and production-ready | author’s statement | The README describes the agents as production-ready and battle-tested. The agents were not run individually and the quality of their output was not evaluated. |

SkillSpector 2.12.0 (--no-llm, commit fd23acf): the scan of the whole repository did not finish; it timed out after 300 seconds without producing a report. 22 directories were then scanned separately (the 18 agent divisions, plus scripts, integrations, strategy and examples), and all produced reports; root files (including the README) and .github were not scanned. These 22 directories contain 369 files, of which 328 were fully inspected and 41 partially inspected. There were 209 pattern hits (3 CRITICAL, 69 HIGH, 129 MEDIUM, 8 LOW); the most common categories were Agent Snooping (76), Excessive Agency (30) and Tool Misuse (18). The scripts directory had 93 hits and a score of 100. The scanner marked engineering, marketing, scripts, security and specialized as DO_NOT_INSTALL, 10 other directories as CAUTION and 7 as SAFE. These are only static rule and pattern hits, not confirmed vulnerabilities; DO_NOT_INSTALL is not proof of malware, and incomplete coverage does not prove that the remaining content is safe.

Related entries: SEQ 0174, “UTech: AITMPL (Claude Code Templates)”, also offers installable agent components but additionally covers skills, hooks and MCP; SEQ 0113 is a list of 10 kinds of AI employees a company could build, without an implementation; SEQ 0137 describes dividing work among Claude Code subagents. The wiki had no previous entry for agency-agents, so this is a new entry.

Interactive recreation: [agency-agents-divisions-facts](https://wiki.singularityengine.dev/demos/agency-agents-divisions-facts/) (a division catalog card that filters the 18 divisions by size; it does not install or run agents). The README contains only badges, there are no screenshots in the repository and there is no video, so no GIF was made. Token usage not provided.

### 0198　⚠️ [Tyrin Barney: CentraMind, a 3D office for viewing AI agent teams across departments (⚠️ comment “HQ” for the link)](https://centramind.app/) ⚠️

A vertical Facebook Reel of about 46 seconds by Tyrin Barney, showing how he runs his company with Eternium’s CentraMind: a 3D office puts AI agents for design, video editing, sales, finance and marketing in one view, coordinated by an agent named Sovereign. The public website is https://centramind.app/, but both the caption and the ending ask viewers to comment “HQ” to receive the link, so a warning is applied.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · tool showcase · medium credibility (the official site confirms CentraMind’s departmental agents, orchestrator and Claude/Codex connections; the Hermes fork, the claim that the entire company is run by AI, and setup in under five minutes are the author’s own statements) | Not applicable (hosted service; source of the service itself is not public) | [Video 154](https://www.facebook.com/reel/1107956192268531) · [CentraMind website](https://centramind.app/) |

A vertical Facebook video of about 46.2 seconds, [Video 154](https://www.facebook.com/reel/1107956192268531) (1440×2560, 30 fps, AV1), uploaded by Tyrin Barney (@theaityrant) on 2026-12-29 10:25 Taipei time; at download, the metrics field recorded 13,167 views, while the title field reads 26K views · 177 reactions. Brian sent the share link https://www.facebook.com/share/r/1AMcaP6rrU/ directly in chat on 2027-01-01. [The Eternium AI website](https://eternium.ai/) lists Tyrin Barney’s YouTube and Instagram accounts as associated accounts, and the globe in the video is also labelled Eternium. The audio was transcribed in English with faster-whisper; the first pass with voice detection missed the middle, and a second pass without it captured the full narration.

Full caption: Business has changed forever. Comment “HQ” for this tool. Narration: his entire company is run completely by AI agents; this week there were almost 300 new leads and almost 200 ad conversions; all agents run natively on the CentraMind harness, a fork of the Hermes harness; he has connected his Claude and Codex subscriptions for the agents to use when needed; it can be set up in under five minutes; finally, he says commenting “HQ” will get the viewer the link.

On screen:

- About 0–4 s: a camera films a monitor showing an overview of Eternium’s 3D office, with spherical agents spread across work areas.
- About 5–10 s: the “Centralized HQ / Eternium” trends panel shows 8 published items, 276 new leads and 175 ad conversions over 7 days.
- About 11–17 s: rows of agent desks, a task board and an activity panel, with the number of live agents at the top; the view then moves to an area labelled Development (18 agents).
- About 19–30 s: the Sovereign (Orchestrator) panel opens, with Profile, Work, Tasks and Baseline tabs and Claude, Codex and Centralized sources; it also shows that a daily progress check stopped because of an error.
- About 31–42 s: the central coordination area, followed by design, the video editing studio, sales and marketing, each with its own pipeline or metrics board.
- About 43–46 s: Tyrin Barney appears on camera, says it can be set up in under five minutes and asks viewers to comment “HQ”.

Verification (2027-01-01 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| The tool is Eternium’s CentraMind | verified | The narration names CentraMind, and bookmarks and the central globe on screen point to CentraMind and Eternium. [The CentraMind website](https://centramind.app/), published by Eternium LLC, describes “the AI team that runs your business”, with agents for marketing, design, video, web, sales, customer success, product or finance. |
| An orchestrator assigns work; Claude and Codex can connect | verified | [The official site](https://centramind.app/) says every workspace starts with an Orchestrator that hands out work and can connect Claude, ChatGPT, Claude Code, Codex or Muse; [EterniumAI/centramind-plugins](https://github.com/EterniumAI/centramind-plugins) provides MCP connections for Claude Code and Codex. The site does not explicitly say that agents can use the allowance of personal Claude and Codex subscriptions. |
| CentraMind is a fork of the Hermes harness | author’s statement | [The official site](https://centramind.app/) does not mention Hermes, and the public EterniumAI GitHub account has no source code for CentraMind itself, so this could not be checked. For reference, see [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent). |
| Almost 300 new leads and almost 200 ad conversions this week | matches the screen | The panel in the video shows 276 new leads and 175 ad conversions over 7 days, roughly matching the narration; these are the uploader’s own figures and were not independently verified. |
| The entire company is run completely by AI agents | author’s statement | The video cannot verify how the entire company operates. [The official site](https://centramind.app/) says users can require agents to get approval before publishing content or contacting customers, and the video also shows a scheduled check that has stopped. |
| Can be set up in under five minutes | author’s statement | The video does not show the setup process, and no setup was attempted for this entry. A separate introductory repository from EterniumAI, [armory-centramind-blueprint](https://github.com/EterniumAI/armory-centramind-blueprint), says the first run takes about 15 minutes, but it is not the CentraMind service shown in the video. |
| Trial and pricing | verified | [The official site](https://centramind.app/) lists Launch, Growth and Scale plans; new trials last 7 days and include 250 credits. Agent work and generated content consume credits. The public page does not list prices for the plans. |

⚠️ Engagement bait: the caption says Comment “HQ” for this tool, and the ending narration also says commenting “HQ” gets you the link. The public website is [CentraMind](https://centramind.app/) and opens without commenting.

SkillSpector 2.12.0 (--no-llm): no public repository for the CentraMind service itself was found, so two related public EterniumAI repositories were scanned as a supplement. ① [EterniumAI/centramind-plugins](https://github.com/EterniumAI/centramind-plugins) (commit 4091378): score 82, CRITICAL, DO_NOT_INSTALL; 35 hits (8 HIGH, 27 MEDIUM), mainly Data Exfiltration (17) and Agent Snooping (12); 26 of 30 files fully inspected and 4 partially inspected. ② [EterniumAI/armory-centramind-blueprint](https://github.com/EterniumAI/armory-centramind-blueprint) (commit e6affa1, MIT): score 100, CRITICAL, DO_NOT_INSTALL; 76 hits (3 CRITICAL, 26 HIGH, 31 MEDIUM, 16 LOW), mainly Supply Chain (28), Data Exfiltration (17) and Privilege Escalation (12); 90 of 145 files fully inspected and 55 partially inspected. These are only static rule and pattern hits, not confirmed vulnerabilities; DO_NOT_INSTALL is not proof of malware. GitHub API on 2027-01-01: centramind-plugins has 0 stars and 0 forks; armory-centramind-blueprint has 1 star and 1 fork.

Related entries: SEQ 0078, “Paperclip: managing AI agents like a company”, and SEQ 0117, “SkillTree: claims 47 agents run a company”, also manage a company with agents across departments; SEQ 0197, “msitarzewski/agency-agents”, is a collection of self-installable agent prompt files for different departments. The wiki had no previous entry for CentraMind, so this is a new entry.

Interactive recreation: [centramind-3d-agent-office-facts](https://wiki.singularityengine.dev/demos/centramind-3d-agent-office-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). GIF: cropped to the 3D office and department views on the monitor, removing the browser bookmarks bar; 10 frames at about 1, 3, 7, 13, 15, 21, 31, 35, 37 and 41 seconds, omitting the ending where the uploader appears and asks for comments. Token usage not provided.

![⚠️ Tyrin Barney: CentraMind, a 3D office for viewing AI agent teams across departments (⚠️ comment “HQ” for the link)](../../assets/gifs/v142-centramind-3d-agent-office.gif)

### 0201　[Ben Liu: Naomi, a custom multi-department AI digital company for a Taiwanese architecture firm, with local shared memory](https://www.facebook.com/share/p/1CemDNuotd/)

A Facebook post with text and an image by Ben Liu introducing a custom system still being tested: a multi-department digital company built for Taiwanese architecture firms, labelled Naomi in the attached image. Each department has several members, which can form cross-department teams to independently handle administration, finance, design, quality control, legal matters and other work. The image also shows a local shared memory store, My_AI_Agent, and a manager process that organizes memory and checks for conflicts.

| Credibility | Stars | Source |
| --- | --- | --- |
| personal experience · author’s statement (the text and attached image agree; there is no public code, website or execution record for independent verification) | Not applicable (custom system; no public repository) | [Video 157](https://www.facebook.com/share/p/1CemDNuotd/) |

A Facebook post with text and an image by Ben Liu, published on 2026-12-29 22:10 Taipei time. On 2027-01-01, Brian sent the share link directly in chat: [original post](https://www.facebook.com/share/p/1CemDNuotd/). There is no video; following the numbering used for SEQ 0187 and 0197, the source row is Video 157.

The author says the system is being tested to address the context of cloud models and the slow pace of technological iteration. Each large box is a department with five or more members, and members from different departments can form a new department. While away, the user can ask a manager to assign administration, finance, design and quality-control work; design covers documents, green building materials, floor area, perspectives, animation, structure, mechanical and electrical systems, regulations and final BIM delivery, with agents able to work independently agent to agent (A to A). After the user uploads a photo of a parking receipt, the overall manager notifies administration and finance; the system also compiles tax documents, gives reminders about expiring contracts and pre-checks contracts against case law. The author says that, apart from insufficient project samples, memory and local computing power, most tasks have been put into practice, and that AI can amplify a person’s ability 10 to 20 times but can also amplify weaknesses 100 times.

Attached image:

- The upper part is an overall architecture diagram labelled Naomi, with 16 connected large boxes arranged in 4 rows of 4, each divided into multiple levels of nodes. The image is small and most details are illegible; comments also mention that it is blurry.
- The lower section, “Naomi: company-wide memory exchange and cross-project error prevention”, has three parts: design and development by each group; the local shared memory store My_AI_Agent (company rules, group rules, team leaders’ experience, members’ skills, project decisions and work progress); and S00, the memory manager. This flow is labelled as a proposed process.
- When a project closes, the system lists gaps, traces causes and synthesizes rules that are general, conditional or specific to one project; when a new project starts, it reads approved rules and checks whether earlier mistakes recur; when handing over to another window, it transfers the project first and returns to the original conversation only when information is missing or conflicting.

Verification (2027-01-01 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| A digital company with multiple departments and members | text matches image | Both the text and image in [the original post](https://www.facebook.com/share/p/1CemDNuotd/) show multiple departments with multiple nodes inside them. The image labels the memory flow as a proposed process, so not every item in the lower section can be treated as a completed feature. |
| Custom-built system, not an off-the-shelf package | author’s statement | The author says the system was developed with a front end and code using multimodal models, specifically for Taiwanese architecture firms. The post provides no public product website or GitHub repository, and no other public information confirming the same system was found. |
| Most tasks led to real projects and contracts; ability amplified 10 to 20 times | author’s statement | These are the author’s own statements; no verifiable cases or performance data are provided. The author also says the system is still being tested and lacks project samples, memory and local computing power. |

The post does not ask viewers to comment for a link, so no warning is applied. The public source is [Ben Liu’s original post](https://www.facebook.com/share/p/1CemDNuotd/).

SkillSpector: not run. The post provides no public repository.

Related entries: this post and SEQ 0198, “Tyrin Barney: CentraMind”, both use multi-department agents to run a company, but this post describes the author’s custom system for architecture firms and is a different source; SEQ 0113 lists 10 kinds of AI employees a company could build; SEQ 0161, “TencentDB Agent Memory team memory center”, also deals with shared team memory. The wiki had no previous entry for Naomi, so this is a new entry.

Interactive recreation: [naomi-digital-architecture-firm-facts](https://wiki.singularityengine.dev/demos/naomi-digital-architecture-firm-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). There is no video, so no GIF was made. Token usage not provided.
