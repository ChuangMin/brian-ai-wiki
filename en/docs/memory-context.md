# Memory and context

[中文](../../docs/memory-context.md) | English

[Home](../index.md)

Knowledge graphs, code graphs, long-term memory, handoff across agents

### [Graphify](https://github.com/Graphify-Labs/graphify)

Turn code and documents into a knowledge graph you can query

![Graphify GitHub preview](https://opengraph.githubassets.com/1/Graphify-Labs/graphify)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 139,236 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Turns code, documents, and schemas into a knowledge graph you can query

### [ai-memory](https://github.com/akitaonrails/ai-memory)

Long-term memory for an agent CLI, so one agent can hand work to another

![ai-memory GitHub preview](https://opengraph.githubassets.com/1/akitaonrails/ai-memory)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 14,563 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Long-term memory for an agent CLI, so work can be handed across agents

### [Graphicle](https://github.com/Graphicle-AI/graphicle)

One Rust program that provides both a code graph and memory

![Graphicle GitHub preview](https://opengraph.githubassets.com/1/Graphicle-AI/graphicle)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 477 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

A single Rust program that provides both a code graph and memory

### [Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory)

Tencent Hunyuan's agent memory engine, shared across tools

![Hy-Memory GitHub preview](https://opengraph.githubassets.com/1/Tencent-Hunyuan/Hy-Memory)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 1,876 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Tencent Hunyuan's agent memory engine. Memory is shared across tools

### [CodeGraph](https://github.com/colbymchenry/codegraph)

Index the code into a knowledge graph ahead of time, and give the agent precise context through MCP

![CodeGraph GitHub preview](https://opengraph.githubassets.com/1/colbymchenry/codegraph)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 76.1k | Brian's recommendation list 2026-10-31 |

colbymchenry's local code knowledge graph (Rust core). It indexes functions, classes, call chains, and cross-file relations in advance, and updates when the code changes. An MCP server lets Claude Code, Cursor, Codex, Gemini, Copilot, Grok Build, and others query it directly instead of grepping the whole repo each time. It stays 100% local. Install with `curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh` (or `npm i -g @colbymchenry/codegraph`), then `codegraph install` to attach an agent, and `codegraph init` in each project. MIT. There are many projects with the same name (CodeGraphContext has 4.4k stars, among others). This one has the highest star count.

### [RAG Design Patterns: a chart of 7 RAG architectures](https://www.facebook.com/reel/4570321283241437)

One picture of seven RAG architectures, from basic retrieval to multi-agent collaboration

| Credibility | Stars | Source |
| --- | --- | --- |
| — | — | [Video 21](https://www.facebook.com/reel/4570321283241437) |

A static chart, "RAG Design patterns (You must know in 2026)", made by @MindBoost-Tutorix (YouTube) / @MindBoostTutorix (X) and reshared by Ankur Mishra. (1) Naive RAG (the chart misspells it Native RAG): chunk documents, embed them, store them in a vector database, embed the query, fetch context, send it to the LLM. Fine for a start and for simple Q&A. (2) Retrieve-and-Rerank: after retrieval, a reranker reorders the hits. Use it when recall is enough but the top hits are wrong. (3) Multimodal RAG: chunk and embed images and video too, and hand them to a multimodal LLM. Use it when the data is not only text. (4) Graph RAG: extract entities, have an LLM build a graph, store it, and retrieve over the graph. Use it when the question needs relations across documents. (5) Hybrid RAG: merge vector, keyword, and graph retrieval into one context. Use it when proper nouns, codes, and other exact matches matter. (6) Agentic RAG (Router): an agent decides whether to search and where, and can query the vector store again. Use it when question types vary. (7) Multi-Agent RAG: a lead agent assigns sub-agents (code tools, web search, vector engines A/B, Slack/Gmail). Use it when the task crosses several sources and tools. Small problems in the chart: "Native" is a typo, Hybrid's keyword search is not connected to any index, and the Router cell does not draw data ingest. Drawn by hand, not AI-generated. Music: no narration; generic royalty-free upbeat synth-pop.

### [ai-pdf-chatbot-langchain: a LangGraph PDF Q&A template](https://github.com/mayooear/ai-pdf-chatbot-langchain)

A full-stack PDF Q&A template with LangGraph and Next.js

![ai-pdf-chatbot-langchain: a LangGraph PDF Q&A template GitHub preview](https://opengraph.githubassets.com/1/mayooear/ai-pdf-chatbot-langchain)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 16.6k | [Video 27](https://www.facebook.com/reel/1687227069493469) |

mayooear's monorepo template, also the companion example for O'Reilly's Learning LangChain. A Next.js front end and a Node/TypeScript LangGraph agent. Graph nodes cover ingest, retrieval routing, and the reply. Supabase is the vector store, OpenAI is the LLM, tokens stream, each thread keeps its own history, and LangSmith traces the run. Compared with the RAG chart in Video 21, this is roughly Naive RAG plus a router that decides whether to retrieve. Maintenance: MIT. It is archived on GitHub. The last commit is 2026-03-28 (Taipei time). The README says it is no longer maintained and is only a reference. The video (AI Star Pick) is an architecture animation, not a screen recording. Music: no narration and no music, only UI sounds.

![Stack, Workflow, and Delivery light up in order, borders draw on, a node diagram connects step by step, and the bottom caption changes. Recreate it with SVG stroke drawing and staged reveal.](../../assets/gifs/v27-pdf-chatbot-motion-graphic.gif)

Stack, Workflow, and Delivery light up in order, borders draw on, a node diagram connects step by step, and the bottom caption changes. Recreate it with SVG stroke drawing and staged reveal.

### [gbrain: YC CEO Garry Tan's open-source agent second brain](https://github.com/garrytan/gbrain)

Garry Tan's opinionated OpenClaw/Hermes agent brain; every fact keeps its source

![GitHub preview for garrytan/gbrain](https://opengraph.githubassets.com/1/garrytan/gbrain)

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · high credibility | 31.9k | [Video 46](https://x.com/imryven/status/2119433356584604119) |

A 27s X video by Ryven (@imryven): motion graphics with GBRAIN / GARRY TAN and a glowing node network (not a screen recording); no full URL on screen. Caption names gbrain (by garrytan). Verified: https://github.com/garrytan/gbrain exists, MIT, "Garry's Opinionated OpenClaw/Hermes Agent Brain", GitHub API 2026-11-09: 31.9k stars / 4.7k forks, not archived, last push 2026-11-09 (Asia/Taipei). SkillSpector scan pending.

![gbrain network](../../assets/gifs/v46-gbrain-network.gif)

GIF: 0:00–0:02.5, gbrain network animation.

### ⚠️ [Altair AI: Claude Second Brain (Obsidian repo list + plain-Markdown variant)](https://github.com/kepano/obsidian-skills) ⚠️

Several Altair AI motion-graphics / concept-animation clips: an Obsidian repo list, a plain-.md + CLAUDE.md map, an overnight note-sorting concept demo, and a same-family clip from Prakhar Saxena (three answer outcomes and people-card fields; none of the clips show working software)

![GitHub preview for kepano/obsidian-skills](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![GitHub preview for AgriciDaniel/claude-obsidian](https://opengraph.githubassets.com/1/AgriciDaniel/claude-obsidian)

![GitHub preview for Astro-Han/karpathy-llm-wiki](https://opengraph.githubassets.com/1/Astro-Han/karpathy-llm-wiki)

![GitHub preview for undefined-ui/second-brain-os](https://opengraph.githubassets.com/1/undefined-ui/second-brain-os)

![GitHub preview for vouchdev/vouch](https://opengraph.githubassets.com/1/vouchdev/vouch)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · concept animation · medium credibility | — | ⚠️ [Video 48](https://www.facebook.com/reel/1666945238466731) ⚠️; [Video 51](https://www.facebook.com/reel/2062559707739569); [X @Flinzu](https://x.com/Flinzu/status/2119892851387769273); [Video 61](https://www.facebook.com/reel/3503498356478626); [Video 77](https://www.facebook.com/reel/1473932208004781); [Video 86](https://www.facebook.com/reel/3002409066786760) |

Motion graphics (not real recordings). **Video 48**: verified caption matches include kepano/obsidian-skills, AgriciDaniel/claude-obsidian, Astro-Han/karpathy-llm-wiki, undefined-ui/second-brain-os, vouchdev/vouch; other names unverified; comment-the-number CTA. **Video 51** variant: plain `.md` + root `CLAUDE.md` index; folders notes/ people/ projects/; cite source or NOT FOUND. Simulated dashboard only; "247 files / 0 hallucinations" unverified; "OPUS 5.5" unverified (same caution as SEQ 0096). No comment-for-link on Video 51. **X @Flinzu / Video 60**: 25s concept animation (no working software). Plain text files around a map: notes / people / projects, plus MEMORY / LEARNINGS / decisions; load the map first; answers should cite files; Claude will not invent reasons you did not write down. Caption points to @Bober_smart’s guide https://x.com/Bober_smart/status/2078784709253841039. On-screen “OPUS 5.5” unverified (same as SEQ 0096). No comment-for-link. **Video 61**: Facebook Reel by Lê Quốc Nghĩa; also concept animation (no working software): raw/→wiki/, root CLAUDE.md as the map; caption includes a setup prompt. Animation shows reading a people file, a weekly-review skill, remember, and a /doctor prompt audit. No comment-for-link.

**Video 77**: ~30s vertical Facebook Reel by Altair AI (2026-11-06; Brian sent [this share link](https://www.facebook.com/share/v/1A4xaosai3/) directly in chat at 21:28 Asia/Taipei on 2026-11-12). The caption calls it a concept demo, not working software. One command: “I'm going to bed. Sort my notes into the brain.” Pipeline roles: Intake / Split / Mapper / Dedupe / Learnings / Citer / Honest (the UI also shows cards for Namer, Pinner, and Morning). Folders: notes / people / projects / decisions (a dated decision log). Mapper writes a CLAUDE.md map that loads at the start of the next session. Five tips from the caption you can use today: one topic per file, named by content; a CLAUDE.md folder map; cite the source file; allow “not in the files”; pin only two files (for example a memory file and a decisions log). The caption also says /brain-mode, /map, and /pin are custom shortcuts in this concept, not built-in Claude Code commands; you can build your own with skills or custom commands (/brain-mode is visible on screen). End figures — 143 files, 37 cited answers, 0 guesses (the UI also says 3 folders · 1 CLAUDE.md, which does not exactly match the four folder names) — are concept-demo numbers, unverified. “Comment 1, 2 or 3” (which helps most: sorting, the map, or citations) is an interaction question with no link reward, so no new ⚠️; the existing ⚠️ stays because of Video 48’s comment-the-number CTA. The footer Follow Altair AI is an ordinary follow CTA. No private information.

**Video 86**: ~25s Facebook Reel by Prakhar Saxena (2026-11-09; 536×670; Brian sent [this reel](https://www.facebook.com/reel/3002409066786760) in chat on 2026-11-13). The caption is the same idea: plain text files around one map, no apps. “Save it” at the end is an ordinary save CTA, not a comment-for-link gate, so no new ⚠️; the existing ⚠️ stays because of Video 48. The pictures belong to the same concept-dashboard family as Video 51 and Flinzu / Video 60 (OPUS 5.5, 247 files, CLAUDE.md as the map, CITED / NOT FOUND), not working software. The center graphic is a vortex (the caption calls it a storm), unlike Flinzu’s orbits and Video 51’s “+ ONE INDEX FILE” plus an Altair follow banner. Existing GIFs already cover this look, so no new GIF was cut. The on-screen “OPUS 5.5” label is unverified, same caution as SEQ 0096.

What this source adds, or states more clearly, versus the earlier ones: three answer outcomes — sourced (open and name one file), never stored (say it was never saved, instead of filling the gap), and new (create a file and add a line to the map); people-card fields are role, what they own, and how to reach them; the root holds long-term memory, lessons, and a decision log of why you decided things (the same MEMORY / LEARNINGS / decisions already noted for Flinzu; the caption stresses the why). The caption includes a five-step prompt to paste into an empty folder (show the layout before creating anything): make notes / people / projects; add root files for memory, lessons, and a decision log; write one map and keep memory and decisions in focus; one topic per file, named in lowercase with hyphens from the contents; answer only from the file the map points to and name it, or say so if nothing covers it. Flinzu’s stored X caption is truncated and does not include this paste-in prompt, so this entry does not claim the wording is identical; the overall setup is the same set as Flinzu / Video 51.

GIF (Video 51): 0:03–0:06. GIF (Video 77): 0:24–0:29.

![Simulated plain-Markdown second-brain dashboard](../../assets/gifs/v51-altair-plain-md-second-brain.gif)

![Concept-demo ending: notes sorted into the brain overnight](../../assets/gifs/v74-altair-overnight-brain-sort.gif)

Keep ⚠️ on the title and the Video 48 link only. Videos 51 / 60 / 61 / 77 / 86 and the Bober_smart guide have no comment-for-link gate.

### [Lamis Mukta (Anthropic): agent memory from CLAUDE.md to Dreaming](https://x.com/David_eficaz/status/2118745007628726684)

This entry has been moved to [Talks (SEQ 0096)](talks.md#seq-0096). The subject is still memory and context, so this short note stays here so the old category-page link keeps working. The full write-up, chapter key points, and timeline are under that entry.

### [Altair AI: Obsidian CEO's open-source Claude + Obsidian tools](https://github.com/kepano/defuddle)

A motion-design board of kepano / official Obsidian open-source Claude + Obsidian tools: skills, Defuddle, Clipper, Help, Importer

![GitHub preview for kepano/defuddle](https://opengraph.githubassets.com/1/kepano/defuddle)

![GitHub preview for obsidianmd/obsidian-clipper](https://opengraph.githubassets.com/1/obsidianmd/obsidian-clipper)

![GitHub preview for obsidianmd/obsidian-help](https://opengraph.githubassets.com/1/obsidianmd/obsidian-help)

![GitHub preview for obsidianmd/obsidian-importer](https://opengraph.githubassets.com/1/obsidianmd/obsidian-importer)

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · high credibility | — (per-repo in body) | [Video 50](https://www.facebook.com/reel/1895633831459873) |

A 25s Facebook Reel by Altair AI (uploaded 2026-11-08): motion graphics (not a real recording), banner "Follow Altair AI". Caption says Obsidian CEO (kepano) open-sourced Claude + Obsidian tools. OPEN SOURCE panel (on-screen / API 2026-11-09): ① [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) (58.0k / API 51.2k) → already in SEQ 0094/0095, cross-link only; ② [kepano/defuddle](https://github.com/kepano/defuddle) (9.0k / API 9.9k, MIT, page → Markdown); ③ [obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) (5.5k / API 5.5k, MIT, official Web Clipper); ④ [obsidianmd/obsidian-help](https://github.com/obsidianmd/obsidian-help) (1.9k / API 2.0k, official help docs); ⑤ [obsidianmd/obsidian-importer](https://github.com/obsidianmd/obsidian-importer) (1.7k / API 1.7k, MIT, Apple Notes/OneNote → Markdown). SkillSpector scan pending.

![Motion-design OPEN SOURCE panel listing obsidian-skills, defuddle, clipper, help, importer](../../assets/gifs/v50-altair-obsidian-open-source.gif)

GIF: 0:01–0:03.5 of the video, OPEN SOURCE tools board (motion graphics).

### ⚠️ [Xiao Kuang Gong (小礦工挖挖礦): TencentDB Agent Memory, a team-level memory hub (comment「團隊記憶」for the link)](https://github.com/TencentCloud/TencentDB-Agent-Memory) ⚠️

Typography cards plus product UI stills for Tencent’s open-source TencentCloud/TencentDB-Agent-Memory: four memory assets (chat memory, skills, wiki, code graph) and an L0-to-L3 distillation path. The repo and most feature blurbs check out; the on-screen 31.2K stars are slightly stale. The caption and end card ask viewers to comment「團隊記憶」for a private-message link, so this is gated bait; the official repo and site are public. The PersonaMem move from 48% to 76% is the official README benchmark table; this entry did not rerun it. Official docs say personal skills are private by default, not all new memories. Source: Video 117.

![GitHub preview of TencentCloud/TencentDB-Agent-Memory](https://opengraph.githubassets.com/1/TencentCloud/TencentDB-Agent-Memory)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · typography explainer · mid-to-high credibility (PersonaMem is an official table, not rerun; “new memories private by default” is broader than the docs) | 31,342 | ⚠️ [Video 117](https://www.facebook.com/reel/3051734151847922) ⚠️ |

An ~83.8s vertical Facebook Reel by 小礦工挖挖礦 (1080×1440, 30 fps; info.json timestamp 1796256017, i.e. 2026-12-03 00:00:17 UTC / 2026-12-03 08:00:17 Asia/Taipei; upload_date 20261203). Brian sent https://www.facebook.com/reel/3051734151847922 in chat at 2026-12-04 18:17 Asia/Taipei, not via LINE, and with no caption of his own. The video is typography plus product UI stills, not a continuous live workflow. A hard-hat Shiba sticker is the uploader’s branding. The caption matches what is on screen. Both the caption and the end card ask viewers to comment「團隊記憶」for a DM link, so the entry is marked ⚠️. The official repo and site can be opened directly.

The caption calls TencentDB Agent Memory a free, open-source team memory hub with 31,200 GitHub stars; it turns conversations, documents, and code into four assets (chat memory, skills, a knowledge wiki, and a code graph); past decisions need not be repeated, working methods can be stored and reused, and you can inspect impact before changing code; new memories are private until shared with the team; Claude Code, Codex, CodeBuddy, and OpenClaw can connect, and most need no plugin; the official PersonaMem benchmark rises from 48% to 76%; the license is MIT.

On-screen cards include a GitHub badge reading Star 31.2k / 31,200 stars; a four-asset diagram (Skill, Wiki, CodeGraph, Chat Memory into a Memory Hub); L0 Conversation → L1 Atom → L2 Scenario → L3 Persona; versioned, editable skills; a wiki built from documents; a code-graph still labeled deepseek-ai/deepseek-harness with 3,839 files, 40,300 nodes, and 226,215 edges (screenshot typography, not measured here); a private-by-default card; a four-step accumulation loop; the four named clients plus “most need no plugin”; PersonaMem 48% off / 76% on; and MIT / Tencent Cloud open source. The GIF skips the comment-bait end card.

Verification (evening of 2026-12-04 Asia/Taipei, GitHub API, default-branch files, and the public site):

The official repo is [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory), not archived, mainly TypeScript, created 2026-04-07. That day it had 31,342 stars, 3,081 forks, 89 watchers, and 861 open issues. The on-screen 31.2K / 31,200 figure is in the right direction but slightly stale. The site [tencentdb-agent-memory.com](https://tencentdb-agent-memory.com/) loaded that day. The GitHub license API reports Other / NOASSERTION, but the LICENSE file on the default branch says TencentDB Agent Memory is licensed under the MIT, Copyright (C) 2026 Tencent, so this entry records MIT. The default branch is `feat/server_team`, not `main`; HEAD that day was b388ad7d (2026-12-02 12:45:29 UTC / 20:45:29 Asia/Taipei). `main` was still at 1907450f (2026-11-24 12:40:13 UTC / 20:40:13 Asia/Taipei), behind the default branch, so verification follows the default branch. Latest push: 2026-12-04 02:13:31 UTC (10:13:31 Asia/Taipei).

The four assets match the default-branch README and README_CN: Chat Memory, Skill, Wiki, and CodeGraph. L0 → L3 is a README phrase for layer-by-layer distillation of raw conversations. Wiki import formats include Markdown, plain text, HTML, Word, Excel, PowerPoint, and PDF. CodeGraph can look up callers / callees and run impact analysis before a change, which matches the “inspect impact first” card. The deepseek-harness file / node / edge counts were not independently checked.

Privacy: the caption and typography say new memories are private by default and are shared with the team only when you choose to share them. The matching README sentence is “Personal Skills are private by default; they can be shared with the team and assigned to other Agents.” That is narrower than the video, so this entry does not read the official docs as saying every new memory, wiki page, or code graph is private by default. Chat Memory separately says session bindings and permissions decide what an agent can read.

Integrations: Claude Code, Codex, CodeBuddy, and OpenClaw are all in the README support table. The same table also lists DeepSeek Harness, WorkBuddy, Hermes, OpenCode, and Pi, which the video does not mention. The README line “Most clients don't require a plugin, hook, or MCP server” matches「多數不用外掛」; you point the agent’s base URL at the proxy and set a user key. Pi is an exception and uses the MemoryCore pi-plugin. This entry did not connect a live client.

PersonaMem: both README files include a Benchmark table of 48% without the product, 76% with it, and +59% relative improvement, described as a test of whether an agent can correctly understand and apply user information after extended interactions. The numbers match the video, but they are the project’s own official table; this entry did not rerun the benchmark and does not treat +59% as independently verified. (76 − 48) / 48 is about 58.3%, which rounds to the table’s +59%.

SkillSpector static scan (2026-12-04 Taipei time, skillspector 2.12.0, `scan --no-llm`, default-branch commit b388ad7d): only two official skill packages were scanned, not the monorepo or MemoryCore/src as one skill.

- `agents/skills/setup-proxy` (SKILL.md and setup-proxy.sh): 36 issues (25 HIGH, 11 MEDIUM); risk score 100, severity CRITICAL, recommendation DO_NOT_INSTALL, max_issue_severity HIGH; coverage 50.0% (1 of 2 components fully inspected, 1 partial). These are pattern hits; DO_NOT_INSTALL is not proof of malware. Most HIGH hits are the setup skill writing `~/.claude/settings.json`, `~/.codex/config.toml`, or credentials.yaml, or probing a local proxy, plus curl probes and npx.
- The OpenClaw setup skill in MemoryCore, scanning only SKILL.md, SKILL-MIGRATION.md, and SKILL-DIAGNOSTIC-EXPORT.md, not the engine source: 3 issues (1 HIGH, 2 MEDIUM); risk score 32, severity MEDIUM, recommendation CAUTION, max_issue_severity HIGH; coverage 66.7% (2 of 3 fully inspected, 1 partial). The single HIGH is a documented `rm` of a `/tmp` backup in the migration notes — a pattern hit, not a demonstrated vulnerability.

Same-uploader explainers such as SEQ 0050, 0071, 0086, 0092, and 0107 are different subjects and should not be merged. SEQ 0009 Hy-Memory is a different Tencent memory engine ([Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory)), not this TencentCloud repo, and should not be merged either.

Interactive recreation: [tencentdb-agent-memory](https://wiki.singularityengine.dev/demos/tencentdb-agent-memory/) (a fact card; it does not install anything or write your assistant settings). Audio: voiceover and a continuous music bed (loudness range about 0.9 LU, true peak about -1.5 dBFS); the track is not named; no verbatim transcript was made. GIF: five typography cards from about 5, 10, 20, 63, and 78 seconds (31.2K stars, four assets, L0–L3, private-by-default, and PersonaMem 48→76); the comment-bait end card is omitted.

![Five typography cards: 31.2K stars, four memory assets, L0 to L3, private by default, and PersonaMem 48 to 76](../../assets/gifs/v106-tencentdb-agent-memory.gif)

### 0199　[G哥AI: RAGFlow, an open-source RAG engine for documents and scanned files with cited answers (infiniflow/ragflow)](https://github.com/infiniflow/ragflow)

A vertical Facebook Reel of about 27 seconds by G哥AI introducing RAGFlow, an open-source engine that combines RAG with agent capabilities. It handles Word, Excel, PDF and scanned files, attaches traceable citations to answers, breaks down complex questions and performs multiple rounds of retrieval, and lets users view and adjust document chunking. It is available as a cloud service or can be self-hosted with Docker.

| Credibility | Stars | Source |
| --- | --- | --- |
| tool showcase · high credibility (features, star count, cloud service and Docker deployment match the official README and GitHub API; the video does not show a complete live question-and-answer session) | 97,498 (2027-01-01) | [Video 155](https://www.facebook.com/reel/1720492949707837) · [RAGFlow on GitHub](https://github.com/infiniflow/ragflow) |

A vertical Facebook video of about 27.4 seconds, [Video 155](https://www.facebook.com/reel/1720492949707837) (1080×1920, 30 fps, AV1), uploaded by G哥AI on 2026-12-31 10:30 Taipei time; at download, the metrics field recorded 2,772 views, while the title field reads 8.2K views · 29 reactions. Brian sent the share link https://www.facebook.com/share/r/1a66vT5ngK/ directly in chat on 2027-01-01. The video is part of a daily open-source tools series.

The caption describes RAGFlow as an open-source RAG engine that accepts Word, Excel, PDF and scanned files and gives answers with citations that can be traced to the original text. It says the project has more than 96,000 GitHub stars, offers a cloud version to try, and can be self-hosted with Docker. It then asks viewers which kind of document they would most like it to read. According to the caption, the music is “Pyro Flow” by Kevin MacLeod (CC BY 4.0). The Chinese narration, transcribed with faster-whisper, also mentions combining RAG and agents, breaking down complex questions, verifying evidence through multiple retrieval rounds, and viewing and manually adjusting document chunks.

On screen:

- About 0–2 s: an opening card about AI giving unreliable answers and getting cited answers by adding documents, followed by the README’s main features and the RAGFlow logo.
- About 3–9 s: the Chinese README and GitHub repository description explain that RAGFlow combines RAG and agents; the 96.3k star count is circled.
- About 10–13 s: a description of support for Word, Excel, PDF and scanned files, followed by a list of files in a dataset.
- About 14–16 s: cited passages with corresponding tables and text, then back to the README’s description of traceable citations.
- About 17–20 s: an explanation of multi-step retrieval, followed by an intelligent retrieval workflow and a log of reasoning and tool calls.
- About 21–24 s: parsed text chunks and charts appear beside the original document; the README says text chunking can be visualized and adjusted manually.
- About 25–27 s: the README’s quick-start and local-deployment sections point to cloud.ragflow.io and Docker; there is no end card.

Verification (2027-01-01 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| RAGFlow is an open-source engine combining RAG and agents | verified | [The official README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) describes RAGFlow as an open-source retrieval-augmented generation engine that fuses RAG with agent capabilities. GitHub and [LICENSE](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/LICENSE) indicate Apache-2.0. The latest release is v1.1.0, from 2026-12-07. |
| More than 96,000 GitHub stars | verified | The video shows 96.3k. The GitHub API returned 97,498 stars and 11,958 forks for [infiniflow/ragflow](https://github.com/infiniflow/ragflow) on 2027-01-01 at 17:05 Taipei time. |
| Supports Word, Excel, PDF and scanned files | verified | [The official README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) lists Word, PowerPoint, Excel, TXT, images, PDFs, scanned copies, structured data, web pages and other sources. |
| Answers include citations; document chunks can be viewed and adjusted | verified | [The official README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) describes visualizing text chunking to allow human intervention, quickly viewing key references, and traceable citations. |
| Complex questions are broken down, with multiple retrieval rounds and evidence checks | verified | The Agentic Retrieval section of [the official README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) describes this behavior and offers Low, Medium, High and Ultra thinking modes. |
| Cloud version and self-hosting with Docker | verified | [RAGFlow Cloud](https://cloud.ragflow.io/) opens (it was not tried while signed in); [the README](https://github.com/infiniflow/ragflow/blob/665a2f20c93d236b875df0ccf9f5102f536be30d/README.md) describes deployment with Docker and from source. Docker deployment recommends at least 4 CPU cores, 16 GB RAM and 50 GB of available disk space. |

The caption only asks viewers which documents they would most like RAGFlow to read, and the video directly shows infiniflow/ragflow and cloud.ragflow.io; this is not comment-for-link bait, so no warning is applied.

SkillSpector 2.12.0 (--no-llm, [infiniflow/ragflow](https://github.com/infiniflow/ragflow) commit 665a2f2): the scan of the whole repository did not finish; it timed out after 120 seconds without a report. Supplementary scans of the plugins, docker and sdk directories: plugins: score 58, HIGH, DO_NOT_INSTALL; 5 hits (HIGH 3, MEDIUM 2), mainly Privilege Escalation (3), Agent Snooping (1), Data Exfiltration (1); 6 of 6 files fully inspected and 0 partially inspected. docker: score 100, CRITICAL, DO_NOT_INSTALL; 46 hits (HIGH 35, MEDIUM 11), mainly Privilege Escalation (35), Tool Misuse (5), MCP Rug Pull (4); 24 of 27 files fully inspected and 3 partially inspected. sdk: score 100, CRITICAL, DO_NOT_INSTALL; 36 hits (CRITICAL 16, HIGH 1, MEDIUM 14, LOW 5), mainly Data Flow (18), Data Exfiltration (11), Dangerous Code Execution (5); 33 of 33 files fully inspected and 0 partially inspected. The remaining directories were not fully scanned. These are only static rule and pattern hits, not confirmed vulnerabilities; DO_NOT_INSTALL is not proof of malware.

Related entries: SEQ 0066, “RAG Design Patterns: diagrams of 7 RAG architectures”, and SEQ 0072, “ai-pdf-chatbot-langchain: a LangGraph PDF question-answering template”. The wiki had no previous entry for RAGFlow, so this is a new entry.

Interactive recreation: [ragflow-document-rag-facts](https://wiki.singularityengine.dev/demos/ragflow-document-rag-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). GIF: 8 frames at about 3.3, 8.3, 10.3, 15.3, 19.3, 21.3, 22.3 and 25.3 seconds, omitting the opening title card. Token usage not provided.

![G哥AI: RAGFlow, an open-source RAG engine for documents and scanned files with cited answers (infiniflow/ragflow)](../../assets/gifs/v143-ragflow-document-rag.gif)
