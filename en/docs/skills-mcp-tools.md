# Skills / MCP / tools

[中文](../../docs/skills-mcp-tools.md) | English

[Home](../index.md)

Shared agent building blocks: MCP, skills, methodology skills, speech, and extraction models

### [earshot](https://github.com/Leonxlnx/earshot)

A tool that lets an agent handle speech locally

![earshot GitHub preview](https://opengraph.githubassets.com/1/Leonxlnx/earshot)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 3,290 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Lets an agent process speech on the local machine

### [axuse](https://github.com/ctoldigital/axuse)

An MCP tool that drives the browser through the accessibility tree

![axuse GitHub preview](https://opengraph.githubassets.com/1/ctoldigital/axuse)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 648 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Operates the browser through the accessibility tree, over MCP

### [imozuru](https://github.com/MaryCache/imozuru)

A Claude Code skill that follows citations back to the original paper

![imozuru GitHub preview](https://opengraph.githubassets.com/1/MaryCache/imozuru)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 1,385 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

A Claude Code skill that traces citations back to the original literature

### [audio-studio-mcp](https://github.com/kanaworksai-hue/audio-studio-mcp)

An MCP tool that generates music and sound effects locally

![audio-studio-mcp GitHub preview](https://opengraph.githubassets.com/1/kanaworksai-hue/audio-studio-mcp)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 541 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Generates music and sound effects locally

### [Cloudflare Clairic extraction model](https://blog.cloudflare.com/clairic-extraction-model/)

A Cloudflare model that extracts typed fields in one forward pass

| Credibility | Stars | Source |
| --- | --- | --- |
| — | — | Screenshot (Marc.AI) |

Workers AI preview model @cf/cloudflare/clairic, 2026-10-19. Give it text (up to 4 images) and a field schema, and one forward pass returns typed values. It does not generate tokens. It also returns a confidence score, a null probability, and character positions. $0.10 per million input tokens. Output is not charged. Open weights were previewed. Multi-step math and prediction are still weak.

### [Superpowers](https://github.com/obra/superpowers)

A skill methodology that makes a coding agent clarify the need, write a plan, and use TDD before it edits

![Superpowers GitHub preview](https://opengraph.githubassets.com/1/obra/superpowers)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 309.7k | Brian's recommendation list 2026-10-31 |

Jesse Vincent's (obra) agentic skills framework. When an agent starts, it brainstorms and asks until the need is clear, confirms the design in pieces, then writes an implementation plan a newcomer could follow. It stresses red-green TDD, YAGNI, and DRY, and finishes with subagent-driven-development that assigns work item by item and reviews the result. Skills trigger on their own. It supports Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI, Grok Build, and others. Install on Claude Code with `/plugin install superpowers@claude-plugins-official`, and on Cursor with `/add-plugin superpowers`. MIT. By default it loads the site logo to count versions. Turn that off with `SUPERPOWERS_DISABLE_TELEMETRY`.

### [Matt Pocock Skills (Skills For Real Engineers)](https://github.com/mattpocock/skills)

Small engineering skills Matt Pocock uses every day, built around aligning first then coding

![GitHub preview for Matt Pocock Skills (Skills For Real Engineers)](https://opengraph.githubassets.com/1/mattpocock/skills)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 319.2k | Brian recommendation list 2026-10-31; [Video 47](https://www.facebook.com/reel/1815732602882824) |

TypeScript educator Matt Pocock published the skill set from his own `.agents` directory: small, composable, and not a full process takeover (unlike GSD, BMAD, Spec-Kit). Signature skills `/grill-me` and `/grill-with-docs` make the agent interrogate your requirements first, build a shared ubiquitous language, and write hard decisions as ADRs. Install: Claude Code `claude plugin install mattpocock-skills@claude-plugins-official`; other agents `npx skills@latest add mattpocock/skills`; MIT.

### [Ponytail](https://github.com/DietrichGebert/ponytail)

A skill that makes an agent write less code, like a senior engineer, and reuse what already exists

![Ponytail GitHub preview](https://opengraph.githubassets.com/1/DietrichGebert/ponytail)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 181.2k | Brian's recommendation list 2026-10-31 |

DietrichGebert's "lazy senior engineer" skill. Write only the code the task needs. Prefer components that already exist in the repo. Do not cut validation, error handling, security, or accessibility. It includes /ponytail-review (it also reviews files affected outside the diff) and /ponytail-audit. The README's own test of Ponytail 5 on 39 Claude Code tasks: code −53%, time −41%, cost −26%, tokens −45%, and 98% of high-risk logic has tests (68% with no skill). Those numbers are the author's own test. Install on Claude Code with `/plugin marketplace add DietrichGebert/ponytail` and then `/plugin install ponytail@ponytail`. Other agents can drop it into AGENTS.md. MIT. The author says to install only from this repo or npm `@dietrichgebert/ponytail`. Builds that ship .exe or .dll files are fakes.

### [CLI-Anything: give every piece of software a command line](https://github.com/HKUDS/CLI-Anything)

Automatically generate a command line for professional software, so an AI agent can operate it without clicking the screen

![CLI-Anything: give every piece of software a command line GitHub preview](https://opengraph.githubassets.com/1/HKUDS/CLI-Anything)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 57.9k | [Video 26](https://www.facebook.com/reel/1857279712725267) |

An open-source project from HKUDS at the University of Hong Kong (repo blurb: Making ALL Software Agent-Native). It generates a CLI for professional software so an agent uses commands instead of screenshots and clicks. In Claude Code, `/cli-anything <software path or GitHub URL>` runs seven stages: analyze the code, design the CLI, implement it, plan tests, write tests, write test docs, and publish to PyPI. It calls the real software (LibreOffice to PDF, Blender to render) and emits structured JSON. The copy claims 2,000+ tests. CLI-Hub (https://clianything.cc/ ) lets an agent search and install community CLIs (SKILL.md). The video shows a FreeCAD Curiosity-style rover, a Blender orbital relay drone, and a Slay the Spire 2 CLI. The Slay the Spire on screen looks like the first game, not the second, and the demo frames are the polished shots from the README. It is the same direction as this wiki's blender-skills and Spider Walker: give the agent a testable interface to 3D software. Python, Apache-2.0, created 2026-03-08, 5.2k forks. The video is a Traditional Chinese AI voiceover by 小礦工挖挖礦. Music: none.

### [archify: turn an idea or code into an interactive architecture diagram](https://github.com/tt-a1i/archify)

Let an AI agent turn an idea, a plan, or code into an interactive diagram

![archify: turn an idea or code into an interactive architecture diagram GitHub preview](https://opengraph.githubassets.com/1/tt-a1i/archify)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 92.0k | Brian's recommendation list 2026-10-31 |

A skill for Claude Code, Codex, and similar agents. It turns an idea, a plan, or a whole codebase into an interactive diagram. Apache-2.0, created 2026-04-15. Site: https://archify.si . From a written recommendation by Brian. No video. Music: not applicable (no video).

### [diagram-design: an editorial-quality diagram skill](https://github.com/cathrynlavery/diagram-design)

Let an AI agent draw magazine-grade HTML and SVG diagrams

![diagram-design: an editorial-quality diagram skill GitHub preview](https://opengraph.githubassets.com/1/cathrynlavery/diagram-design)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 63.4k | Brian's recommendation list 2026-10-31 |

A diagram skill for Claude Code, Codex, Copilot, Cursor, and similar agents. It produces a standalone HTML file with embedded SVG at editorial quality. MIT. Site: https://diagramdesign.dev . The Chinese fork patrick-xin/diagram-design-zh (https://github.com/patrick-xin/diagram-design-zh , 48 stars) includes CJK typesetting. From a written recommendation by Brian. No video. Music: not applicable (no video).

### [PPT Master: a document or a topic becomes an editable native PPTX (an AI skill pack)](https://github.com/hugohe3/ppt-master)

Give it a PDF, Word, text, or only a topic. The AI makes a real PowerPoint whose text boxes, shapes, and charts can still be edited. It is not a picture.

![hugohe3/ppt-master GitHub preview](https://opengraph.githubassets.com/1/hugohe3/ppt-master)

![hugohe3/ppt-master-examples GitHub preview](https://opengraph.githubassets.com/1/hugohe3/ppt-master-examples)

| Credibility | Stars | Source |
| --- | --- | --- |
| High credibility | 71.6k | [Video 39](https://www.facebook.com/reel/1051071164608370) |

A 1:28 video uploaded by 小礦工挖挖礦. The picture is a recording of the official example site, not a live generation. A skill pack for Claude Code, Cursor, and Codex CLI. Before it generates, it confirms template, aspect ratio, page count, and other specs (only a fast mode skips that). Charts are editable shapes by default. A parameter can switch them to native charts. It adds transitions and animation, and writes the speaker script into the notes. Images come from AI generation or open libraries, and the slide marks the source. It can also apply a company template and keep the original design. The official example site has 72 decks and 1,012 pages, in Chinese, Japanese, Korean, and German. Example repo: https://github.com/hugohe3/ppt-master-examples (22 stars). Requirements: Python 3.10–3.14 and one AI coding assistant. The author says not to expect the first pass to be perfect. You still edit it. Forks worth a look: academic-ppt-master (paper to PPTX) and ppt-master-plus. MIT, created 2025-12-10, last push 2026-10-30. Credibility: high. The star count matches the GitHub API. The end of the video only asks which deck you want to make first. That is a light prompt to comment, not engagement bait. Music: light, playful electronic music (casual-game style). No GIF clip.

### [VibeVoice: Microsoft's open-source speech AI (long-audio ASR, speaker diarization, and realtime TTS)](https://github.com/microsoft/VibeVoice)

Take a recording up to about an hour and emit a transcript of who spoke, at what time, and what they said. It also has realtime speech synthesis that can run in Colab.

![microsoft/VibeVoice GitHub preview](https://opengraph.githubassets.com/1/microsoft/VibeVoice)

| Credibility | Stars | Source |
| --- | --- | --- |
| High credibility | 55.1k | [Video 40](https://www.facebook.com/watch/?v=2181912112534967) |

A 59-second video uploaded by AI懶人報, with an AI Mandarin voiceover. VibeVoice-ASR does not need the long recording cut up first. One pass handles up to about an hour, and it does speaker diarization and timestamps together (who spoke, from which second to which second, and what they said). It supports 50+ languages and hotwords to improve proper nouns (the voiceover says WhyVoice; the correct name is VibeVoice). There is also realtime TTS, with a Colab T4 quickstart notebook. The demo clip is the official demo of Jimmy Fallon and Lady Gaga, with subtitles marking speaker 0 and speaker 1. What used to be ASR plus a separate diarization tool is now one model. MIT, created 2025-08-25, last push 2026-10-08. The video shows 54.9k stars. Credibility: high. It is Microsoft's official repo, and the video matches the README. The end only asks you to follow. There is no funnel. Music: ukulele plus light percussion.

![VibeVoice official demo: a Jimmy Fallon clip, with each line labeled speaker 1 or speaker 0 and subtitled](../../assets/gifs/v40-vibevoice-diarization.gif)

GIF: 0:22.5–0:26 of the video, a speaker-diarization demo.

### ⚠️ [Android phone AI agent (wireless ADB debugging plus Claude Code MCP) | the preview is the alternative mobile-mcp, not the video's repo](https://www.facebook.com/reel/1628595922149351)

It claims "some GitHub repo plus Opus 5.5" can turn any Android phone into a hands-free agent, but the account in the video does not exist. Underneath it is only wireless ADB plus screenshot, tap, and type.

Alternative preview (not the repo in the video): ⚠️ [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp)

![Alternative mobile-next/mobile-mcp GitHub preview (not the video's repo)](https://opengraph.githubassets.com/1/mobile-next/mobile-mcp)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · claim unverified · low credibility | — (alternative mobile-mcp: 10.2k) | ⚠️ [Video 43](https://www.facebook.com/reel/1628595922149351) |

A 17-second video uploaded by Tauhid IQ, with no narration. The top half is a GitHub page titled "dkrv-dev / Reverse Engineer Phone" (the page shows 17k stars and 2.1k forks). About says "Turn any Android phone into an agent that uses its own apps over Wi-Fi. Say one sentence. Claude taps the rest." The README lists tools/phone.py --probe, tools/agent.sh, and claude mcp add phone tools/venv/bin/python tools/mcp.py. The bottom half is a Windows cmd.exe log, plus a real phone on a desk playing fast, opening Telegram and then the ChatGPT page on the Play Store. The English steps: phone and laptop on the same Wi-Fi, turn on wireless debugging in developer options, paste the repo and a screenshot of About phone plus a prompt into Claude Code, Opus "finds a vulnerability" (it is really ADB over the network), probe model, version, and installed apps and save a restore point, write an agent with only 3 tools (see the screen, tap, type), add it to Claude Code as MCP, press Allow once, and say "open Telegram and install ChatGPT". It also claims 40 brands, 300+ models, and no root. The ending says "Find GitHub repo + full prompt below" and does not give a repo. Check: ⚠️ https://github.com/dkrv-dev returns 404 (the account does not exist), and a GitHub API search does not find this repo. A GitHub repo name also cannot contain a space, so the page is likely a fake screen or has been deleted. Opus 5.5 is only the model named in the copy. This entry does not judge that. Credibility: low. The repo cannot be found, the numbers cannot be checked, and the "repo and full prompt below" line plus the exaggerated tone is engagement bait. The technique itself is real and ordinary: adb connect over Wi-Fi, then screenshot, tap, and type. That is the standard way to operate a phone. A usable alternative (not the repo in the video): mobile-next/mobile-mcp (⚠️ https://github.com/mobile-next/mobile-mcp), 10,198 stars, Apache-2.0, an MCP server for emulators and real devices, and it can attach to Claude Code, Codex, and Cursor. Music: phonk / electronic.

![The bottom half of the video: a cmd.exe log plus a phone on the desk opening Telegram and the Play Store by itself](../../assets/gifs/v43-android-adb-agent.gif)

GIF: 0:02–0:06 of the video, the terminal log and the phone operating itself (sped up).

### ⚠️ [Scrapling: a Python web-scraping framework (stealth browser + MCP)](https://github.com/D4Vinci/Scrapling) ⚠️

A Python scraping framework with stealth browser, proxy rotation, CSS/XPath, Markdown output for AI agents, and MCP

![GitHub preview for D4Vinci/Scrapling](https://opengraph.githubassets.com/1/D4Vinci/Scrapling)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · medium credibility | 100.2k | ⚠️ [Video 45](https://www.facebook.com/reel/2088263658998884) ⚠️ |

A 1:26 Traditional Chinese Facebook Reel by 小礦工挖挖礦. Footage is slide/motion-design styled as a GitHub UI (not a real screen recording), showing about 97.1k stars and 10.2k forks. Introduces Scrapling: fast requests, stealth browser, CSS/XPath, whole-site crawls (throttling, pause/resume, proxy rotation), JSON/CSV export, one-line Markdown for AI, and an MCP server for Claude/Cursor-class agents. Cloudflare-bypass claim unverified. Verified repo: ⚠️ [https://github.com/D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) ⚠️ , BSD-3-Clause, created 2024-10-13, GitHub API 2026-11-09: 100.2k stars / 10.5k forks, not archived, last push 2026-11-09 (Asia/Taipei). Docs: ⚠️ [https://scrapling.readthedocs.io/en/latest/](https://scrapling.readthedocs.io/en/latest/) ⚠️ . CTA asks viewers to comment 「爬蟲」 for a DM link (engagement bait); the repo itself is public. SkillSpector scan pending (no clone; URL mode blocked by SSRF).

### [Altair AI: five public agent skill / config repos](https://github.com/addyosmani/agent-skills)

Motion-design board of five public skill/config repos: Matt Pocock, Addy Osmani, Cloudflare, Obsidian CEO, Google

![GitHub preview for addyosmani/agent-skills](https://opengraph.githubassets.com/1/addyosmani/agent-skills)

![GitHub preview for cloudflare/security-audit-skill](https://opengraph.githubassets.com/1/cloudflare/security-audit-skill)

![GitHub preview for kepano/obsidian-skills](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![GitHub preview for google/elephant-goldfish-model](https://opengraph.githubassets.com/1/google/elephant-goldfish-model)

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation · high credibility | — | [Video 47](https://www.facebook.com/reel/1815732602882824) |

A 21s Facebook Reel by Altair AI: motion-design skill board (not a real recording), banner "Follow Altair AI". Five repos (on-screen / caption vs API 2026-11-09): ① [mattpocock/skills](https://github.com/mattpocock/skills) (295.8K / 318K / API 319.2k) → already SEQ 0058, source only; ② [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (86.9K / 92K / API 114.3k, MIT); ③ [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (63.9K / API 67.5k, MIT); ④ [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) (58.0K / 51K / API 51.2k, MIT; cross-ref Video 48); ⑤ [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (13.4K / 14.8K / API 15.9k, Apache-2.0). SkillSpector scan pending.

![Altair AI skill board](../../assets/gifs/v47-altair-skill-board.gif)

GIF: 0:00–0:02 of the video, Altair AI skill board (motion graphics).

### [Cangjie Skill 2.0 (cangjie-skill): distill long videos/courses/podcasts into Agent Skills](https://github.com/kangarooking/cangjie-skill)

Distills text from long videos, courses, podcasts, and books into callable Agent Skills (steps, frameworks, safety boundaries); pair with the video-downloader skill for download + transcription first

![GitHub preview for kangarooking/cangjie-skill](https://opengraph.githubassets.com/1/kangarooking/cangjie-skill)

![GitHub preview for kangarooking/kangarooking-skills](https://opengraph.githubassets.com/1/kangarooking/kangarooking-skills)

| Credibility | Stars | Source |
| --- | --- | --- |
| claim unverified · medium credibility | 12.5k | [Video 53](https://www.facebook.com/reel/1308612614774010) |

3:15 Facebook Reel by 一人公司研究所 (source: Bilibili AI袋鼠帝 / kangarooking). Tool: kangarooking/cangjie-skill (on-screen “倉頡 SKILL 2.0”; README badge 2.5.0) plus companion [video-downloader](https://github.com/kangarooking/kangarooking-skills/tree/main/video-downloader). Pipeline: video link → download → extract audio → speech-to-text → cangjie-skill distills **text** into reusable Agent Skills. This is text distillation, **not** multimodal frame/visual analysis — the Facebook caption’s multimodal claim is wrong. Demo stack: Longcat-2.0 + Claude Code. Claims (stock footage only, **unverified**): Andrew Ng 2026 course 26 videos / 4h+ → ~25 skills in ~1h; 4 YouTube videos 80+ min → 8 skills. No engagement bait; no install commands shown. GitHub API 2026-11-10 (Asia/Taipei): MIT, 12,523 stars / 1,481 forks, created 2026-04-16, last push 2026-10-02 11:17 Asia/Taipei; parent kangarooking-skills 715 stars, no license field, last push 2026-11-04. Cross-links: SEQ 0095, 0057, 0058, 0094. SkillSpector pending (no clone this batch).

![Cangjie skill distillation board](../../assets/gifs/v53-cangjie-skill-distill.gif)

### ⚠️ [Broch Builds: 10 new Claude Code / Codex skills](https://github.com/heydamir/unslop) ⚠️

A short list of design/animation skill repos; the end asks you to comment SKILLS for a 320-item list

![GitHub preview for heydamir/unslop](https://opengraph.githubassets.com/1/heydamir/unslop)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · medium credibility | 14.2k | ⚠️ [Video 63](https://www.facebook.com/reel/1439815074924674) ⚠️ |

~12s Facebook Reel by Broch Builds (2026-11-11). Caption: comment SKILLS to receive a “320-item list ranked by GitHub stars, with install commands” — engagement bait. Repos named on screen, checked via GitHub API 2026-11-11 (Asia/Taipei): present — ⚠️ [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) ⚠️ (2,345★, MIT, last push 2026-11-09 14:00 Asia/Taipei); ⚠️ [elvarofficial/teardown](https://github.com/elvarofficial/teardown) ⚠️ (3,076, MIT, 2026-10-31 22:01); ⚠️ [t3dotgg/tstack](https://github.com/t3dotgg/tstack) ⚠️ (3,469, MIT, 2026-11-11 19:33); ⚠️ [heydamir/unslop](https://github.com/heydamir/unslop) ⚠️ (14,232, CC-BY-4.0, 2026-11-09 05:18; on-screen “#1, +13,630” delta **unverified**). On-screen path mromdev/claude-animated-shorts is 404; the one-letter typo that exists is ⚠️ [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) ⚠️ (2,867, MIT, 2026-11-01 13:57). benjitaylor/stageshow and haydenchetty/floorplan are 404; no substitutes guessed. #4 Earshot, #3 Rea-Video, #2 PixelFX had no repo path (Earshot is already SEQ 0011; owners not guessed). SkillSpector pending. GIF: 0:00–0:10.

![Skill-list / repo-board clip](../../assets/gifs/v61-broch-10-skills.gif)

### [AI懶人報: Anthropic official legal plugins (triage-nda / review-contract / legal-risk-assessment / claude-for-legal)](https://github.com/anthropics/knowledge-work-plugins)

A walkthrough of Anthropic’s official legal plugins: the legal folder in knowledge-work-plugins, and the practice-area plugins in claude-for-legal. The defaults follow US law and US practice; Taiwan matters should still be reviewed by a lawyer.

| Credibility | Stars | Source |
| --- | --- | --- |
| high credibility | 35,612 / 9,992 | [Video 89](https://www.facebook.com/reel/2280311616036852) |

~95s vertical Facebook Reel by AI懶人報 (2026-11-13; 360×640; Brian sent [this reel](https://www.facebook.com/reel/2280311616036852) in chat on 2026-11-13). The caption covers four pieces: triage-nda sorts an NDA into green / yellow / red; review-contract first asks which side you are on, then flags clauses and offers rewrite language for red and yellow items; legal-risk-assessment scores severity times likelihood; claude-for-legal has 12 practice-area plugins, and the commercial one can list contracts with cancellation notice due in 90 days. It also says you need a paid Claude plan (desktop Cowork or Claude Code). The caption notes that these plugins are written against US law and US practice by default, so Taiwan legal questions and documents to sign still need a lawyer. The risk memo and renewal-list segments are marked as illustrations. The closing “follow @ai.lanrenbao” is an ordinary follow CTA, not a comment-for-link gate, so this entry is not marked as engagement bait.

Verification (2026-11-13, Asia/Taipei):

- Both official repos exist, and both are licensed [Apache 2.0](https://github.com/anthropics/knowledge-work-plugins): [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) and [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)
- knowledge-work-plugins is officially a plugin set for knowledge workers, intended mainly for Claude Cowork and also compatible with Claude Code; the legal folder is present. GitHub API that day: 35,612 stars (the on-screen 34.6k is stale); last push 10:09 Asia/Taipei on 2026-11-13; scanned commit 02717ef
- The legal/skills directory contains folders named triage-nda, review-contract, and legal-risk-assessment, so those three names are real; it also has brief, compliance-check, legal-response, meeting-briefing, signature-request, and vendor-check. The skill table in legal/README still uses older names such as contract-review and nda-triage, which do not fully match the current folder names
- That README’s disclaimer says the plugin assists legal workflows but does not provide legal advice, and that AI analysis should be reviewed by a qualified lawyer before it is relied on for legal decisions. Default playbook examples reflect US legal positions and jurisdictions such as Delaware, New York, and California; if you operate under other legal systems (the README gives the EU and UK as examples), you must customize the playbook before relying on the analysis
- claude-for-legal is officially a suite of plugins for legal workflows. GitHub API that day: 9,992 stars (the on-screen “over 9,800” / 9.9k is close). The scanned commit is 4a6c651 (the tip of main in the shallow clone; the repo’s updated_at is newer and may reflect other activity)
- marketplace.json lists 13 plugins: 12 first-party practice-area plugins (commercial-legal, privacy-legal, product-legal, corporate-legal, employment-legal, regulatory-legal, ai-governance-legal, litigation-legal, law-student, legal-clinic, legal-builder-hub, ip-legal), plus the partner plugin cocounsel-legal maintained by Thomson Reuters. The caption’s “12 practice-area plugins” matches the first-party count
- The official README says they can be installed as Claude Cowork or Claude Code plugins, or deployed through the Claude Managed Agents API
- commercial-legal does include a renewal-tracker skill whose default window is cancel-by deadlines in the next 90 days (red 0–13 days, orange 14–44, yellow 45–89), matching the on-screen command text. That segment is marked as an illustration, so this entry treats the on-screen list as a demo and does not treat the dates in the clip as a real matter
- The official README also stresses that every output is a draft for attorney review — not legal advice, not a legal conclusion, and not a substitute for a lawyer
- On “you need a paid Claude plan”: the official Cowork product page says “Claude Cowork is now just Claude,” rolling out to Pro, Max, and Ultra, with more plans to follow. The plugin docs name Cowork or Claude Code as the intended surfaces (claude-for-legal also supports the Managed Agents API). This entry did not check every Claude plan tier for installability

SkillSpector static scan (2026-11-13, Asia/Taipei, skillspector 2.12.0, --no-llm):

- A scan of the entire knowledge-work-plugins repo (the marketplace contains many plugins) hit the 300-second timeout and produced no complete JSON. The legal plugin pack alone was scanned instead: 1 issue (1 HIGH, in README.md, rule Anti-Refusal Statement); risk score 20, severity LOW, recommendation SAFE, max_issue_severity HIGH; coverage 100% (14 / 14 components, status complete)
- The whole claude-for-legal repo: 233 issues (22 HIGH, 207 MEDIUM, 4 LOW); risk score 100, severity CRITICAL, recommendation DO_NOT_INSTALL, max_issue_severity HIGH; coverage 98.7% (311 / 315 components, status partial)
- This is a rule- and pattern-based scan, not a confirmed product compromise; many hits are in skill-instruction wording and MCP config files

Music: not labeled.

![NDA checklist with green and yellow lights](../../assets/gifs/v84-legal-plugins.gif)

### [labring/sealos-skills: agent skills for deploying apps, databases, and object storage on Sealos Cloud](https://github.com/labring/sealos-skills)

labring’s Sealos Cloud agent skill pack (v2.0.0). The interactive entry is use-sealos; the other two skills are for Brain’s managed sandbox. GitHub did not detect a license file; package.json and several manifests say MIT. The official product page still lists the older eight skills.

| Credibility | Stars | Source |
| --- | --- | --- |
| high credibility | 84 | [GitHub (2026-11-14)](https://github.com/labring/sealos-skills) |

At 22:04 Asia/Taipei on 2026-11-14, Brian first sent [a README.zh-TW.md link](https://github.com/labring/sealos-skills/blob/main/readmes/README.zh-TW.md) from his computer (it 404s; the current tree has no `readmes/` or `README.zh-TW.md`), then sent the [repository itself](https://github.com/labring/sealos-skills). He later said he may use it as a reference when writing his own skills. This entry follows current `main` at v2.0.0 (last push 2026-09-28 08:36 UTC, 2026-09-28 16:36 Asia/Taipei; commit `a8e45c97`). labring is the official Sealos organization, and the repo homepage points at [sealos.io/sealos-skills](https://sealos.io/sealos-skills).

Checked on 2026-11-14 (Taipei time): the GitHub API reports 84 stars, 21 forks, and the repo is not archived. The `license` field is empty, `GET /license` returns Not Found, and there is no `LICENSE` or `COPYING` file at the repo root. `package.json` and several host manifests (for example `.claude-plugin/plugin.json` and the Claude / Codex / Cursor / Qoder manifests under `plugins/sealos`) say `license: MIT`. This entry records that as a statement in those files, not as a confirmed MIT grant with a full license text that GitHub has detected.

The README describes an agent plugin for deploying and operating apps on Sealos Cloud. The same `use-sealos` skill can be installed into Claude Code, Codex, Cursor, Qoder, CodeBuddy, Gemini CLI, Qwen Code, DeepSeek Harness, skills.sh, OpenClaw, and similar hosts. The usual prompt is “deploy X to Sealos” or 「帮我把 X 部署到 Sealos」. Version 2.0 folded the previous eight skills into three; the old implementation is kept on the `codex/backup-before-next-20260928` branch. The three names under `skills/` are symlinks to `plugins/sealos/skills/`, which is the only implementation source:

- `use-sealos` is the interactive entry: sign-in, choosing a deploy path, databases, object storage, public HTTPS, and post-deploy checks. Details live in `references/` (deploy / build / databases / platform / operate / recipes) and in `scripts/sealos-api.py` (OAuth2 device flow and the Template API, standard library only) plus `wait-app.sh`.
- `sealos-deploy` is only for Brain managed mode (`SEALAI_DEPLOY_MODE=managed`), through an MCP-gated handshake (`template_ready` / `deployment_completed`).
- `k8s-kaniko-job` builds an image with an in-cluster Kaniko Job and pushes it to GHCR when that sandbox has no Docker daemon. Interactive deploys use docker buildx instead.

The README says all three deploy paths go through the Sealos Template API: the template store (it claims 200+ one-click templates, about 3 minutes), a generated template from an official Docker image (about 5–10 minutes), or a linux/amd64 image built from project source. Official [App Store docs](https://sealos.io/docs/guides/app-store/) confirm that a template store exists and that templates come from the application repository. The “200+” figure and the minute estimates are README numbers; this entry did not count the store or time the paths. The `use-sealos` description lists PostgreSQL, MySQL, MongoDB, Redis, and Kafka, plus S3-compatible object storage and public HTTPS. Sealos’s [overview](https://sealos.io/docs/overview/intro/) and [databases product page](https://sealos.io/products/databases/) confirm managed PostgreSQL, MySQL, MongoDB, and Redis, and built-in S3-compatible object storage. That product page also lists Milvus, which the skill does not mention. Kafka is not on that managed-database list; it appears as a messaging component in some App Store templates, so this entry does not treat the skill text as evidence of a standalone official Kafka product. The official product page (checked the same day) still says “eight root skills” and lists sealos-deploy, sealos-database, sealos-s3, sealos-canvas, sealos-app-builder, cloud-native-readiness, dockerfile-skill, and docker-to-sealos, which does not match the three skills on current `main`. The page has not caught up with 2.0.

What is worth copying when you write your own skills (from the actual files; this is not a how-to for using Sealos):

- Keep the implementation in `plugins/sealos/skills/`, and put only symlinks in the root `skills/` directory for skills.sh and generic installers.
- Each `SKILL.md` wraps YAML frontmatter in `---` with `name`, a folded `description`, and an `allowed-tools` Bash allowlist. The body then sections the decision tree, routing, and execution rules, and longer platform detail goes in `references/` to be loaded on demand.
- One repo ships to several hosts with separate manifests: `.claude-plugin/marketplace.json` and root `marketplace.json` point at `./plugins/sealos`; Claude’s plugin manifests are `.claude-plugin/plugin.json` and `plugins/sealos/.claude-plugin/plugin.json`; Codex uses `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, and `plugins/sealos/.codex-plugin/plugin.json`; Cursor uses `.cursor-plugin/marketplace.json` and `plugins/sealos/.cursor-plugin/plugin.json`. There are also `.qoder-plugin` and `.codebuddy-plugin`, plus `gemini-extension.json` / `qwen-extension.json` (both set `contextFileName` to `CLAUDE.md` and say slash commands are not claimed).
- `AGENTS.md` is project instruction for agents editing this repo: how the three skills are split, which manifest each host should read, the validation commands, and runtime safety (for example, require explicit confirmation before deleting resources). `CLAUDE.md` is a short pointer for context-only hosts such as Gemini and Qwen: follow `use-sealos`, do not invent a parallel workflow, and do not claim `/sealos` in that file.
- Tests: `package.json`’s `npm test` runs `node --test test.js test-host-coverage.js`. `test.js` checks that DeepSeek Harness `index.js` registers `use-sealos` from the packaged `SKILL.md` and strips the frontmatter. `test-host-coverage.js` checks that Gemini / Qwen load only `CLAUDE.md`, that the OpenClaw / CodeBuddy pointers are intact, that the `skills/` symlinks resolve, that Brain’s two sibling skill names exist, and that the README documents the install commands. `AGENTS.md` also lists Python unittests for the use-sealos and Kaniko scripts, and `scripts/validate-host-distribution.py` when host manifests change.

SkillSpector static scan (2026-11-14 Taipei time, skillspector 2.12.0, `--no-llm`) recursively scanned the three skills under `plugins/sealos/skills`. Combined result: risk score 100, severity CRITICAL, recommendation DO_NOT_INSTALL; analysis status complete_with_caveats; per-skill component coverage 100% (use-sealos 10/10, k8s-kaniko-job 3/3, sealos-deploy 1/1). By skill: k8s-kaniko-job 11 findings (1 CRITICAL, 5 HIGH, 5 MEDIUM), recommendation DO_NOT_INSTALL; sealos-deploy risk 34, MEDIUM, recommendation CAUTION, 3 finding types / 6 records (5 HIGH, 1 MEDIUM); use-sealos 10 finding types / 100 records (1 CRITICAL, 98 HIGH, 1 MEDIUM), recommendation DO_NOT_INSTALL. This is a rules-and-pattern scan, not a confirmed product vulnerability. Both CRITICAL hits are scripts turning environment variables into an HTTP request and calling `urlopen`, which matches a deploy flow that talks to OAuth, the Template API, or the GitHub API. Most HIGH hits in use-sealos are the words kubeconfig / KUBECONFIG in docs and scripts (Credential Access), plus `sealos-api.py` using env / network / file_write while the frontmatter only declares a Bash tool allowlist. There is also `curl -k` in `wait-app.sh` (TLS verification skipped). sealos-deploy’s “Never ask the user” hit Autonomous Decision Making, which matches the managed-mode control-plane flow. Assess the pack yourself before installing, especially because it can write `~/.sealos/kubeconfig`, call kubectl, and make outbound HTTP requests.

There is no video, so there is no GIF, and no interactive demo was added. Cross-links: SEQ 0057 (Superpowers) and 0058 (Matt Pocock Skills), as other skill-pack layouts.

### ⚠️ [Isaac Wong (@isaac.startup): 7 daily Claude Code commands (/grill-me and others; comment Claude to join the community)](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/) ⚠️

A promotional graphic lists seven daily commands; commenting "Claude" is required to join the community, and a free course is teased

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ Engagement bait | — | ⚠️ [Facebook post (2026-11-15)](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/) ⚠️ |

A static graphic post by Isaac Wong (@isaac.startup) in the Facebook group "台灣 Claude Taiwan" (⚠️ [group post](https://www.facebook.com/groups/1317626560441303/posts/1436491405221484/); Brian sent the short link ⚠️ [share/p/14sjB2JYxbi](https://www.facebook.com/share/p/14sjB2JYxbi/) via LINE at 01:43 Asia/Taipei on 2026-11-15). The same author's Threads account is ⚠️ [@isaac.startup](https://www.threads.com/@isaac.startup). The post says that in 2025 he spent six hours a day in ChatGPT saving prompts, and that in 2026 he opens Claude Code instead and turns repeat work into slash commands. That personal anecdote is unverified. It then lists seven commands he says he uses every day, and the artwork promotes an upcoming free Claude course (claimed to cover 2026–2027 techniques). Joining the community requires commenting "Claude", so this entry is marked ⚠️ engagement bait. The post is a still promotional graphic, not a recorded walkthrough.

The seven commands and what can be sourced:

1. `/grill-me` ("think it through before you start"): this comes from Matt Pocock's public skills, see SEQ 0058 (⚠️ [mattpocock/skills](https://github.com/mattpocock/skills), `/grill-me` and `/grill-with-docs`).
2. `/造假檢測` ("review yourself before you write"): the poster says it checks stance, first-hand experience, and contradictions before writing. It is a personal command; no matching public repo was found.
3. `/last30days` ("find what was hot"): the graphic says you enter a topic and it looks up the last 30 days of popular discussion on platforms such as X and Reddit. The public name matches ⚠️ [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (GitHub API on 2026-11-15, Taipei time: 67,648 stars, 5,948 forks, MIT). The post does not include that URL, so this entry only treats it as the likely repo, not as confirmed to be the copy he installed. SkillSpector 2026-11-15 CRITICAL / DO_NOT_INSTALL (pattern-only, partial). The scan flagged cookie and credential-helper patterns (for example credential paths, and a data flow that sends environment variables into a network request). That is a rules-and-pattern scan, not confirmed proof of a vulnerability or an exploit. The repo's own README also says you need your own API keys and browser sessions to unlock some platforms. Review it before installing.
4. `/bullet-viral-post` ("write high-engagement posts"): the graphic calls this "my own Skill" that drafts Threads posts in a brand voice and then revises from replies. It is a personal command; no matching public repo was found.
5. `fable-mode` ("make a decision quickly"; the graphic has no slash): the name is generic and crowded; this entry cannot map it to a single public skill.
6. `/content-repurpose` ("turn one long piece into several formats"): likewise a common name that cannot be mapped to a single public skill.
7. `/eli5` ("explain it in the simplest way"): a generic label, not a unique public package.

No GIF was made for this entry, and the public site does not carry the promotional artwork. No interactive demo was added (this is a command list, not a workflow that suits a recreation). Soundtrack: not applicable (no video).

### 0154　Altair AI: a 7-course path through Anthropic Academy (a concept animation, not a class recording)

A light-colored concept dashboard walks through seven official Anthropic courses in order: Claude 101, AI Fluency, Claude Code 101, Claude Code in Action, Agent Skills, Subagents, and MCP. All seven course pages opened on 2026-11-23, and the sign-up button reads “Register | FREE”. The official catalog has more courses than these seven. The theater seat counts and the on-screen progress are labeled as simulated. The clip also quotes Dario Amodei’s May 2025 Axios remarks; that is a citation, not a forecast checked here. Source: Video 110.

| Credibility | Stars | Source |
| --- | --- | --- |
| concept animation | — | [Video 110](https://www.facebook.com/reel/2207522713309878) |

An approximately 49.7-second vertical Reel by Altair AI (1080×1468; 2026-11-22 19:44 Asia/Taipei). The short link is https://www.facebook.com/share/r/1BqmjKZUom/ . The picture is a stylized CLAUDE CODE / ACADEMY concept dashboard, not a recording of a class or of the official site. The bottom Follow banner is an ordinary follow prompt, and the caption already lists the seven course links, so this entry is not marked as gated bait. It has a music bed and no narration; no track title is given.

The center of the frame is a seven-wedge theater (labeled 15 rows, 98 seats per row, 1,470 seats). A footer already says “PROGRESS, SEATS, LOG: SIMULATED”, so those figures and the filling wedges are illustrative. The header shows COST $0, AT RISK ≤50%, and HORIZON 1–5y. The suggested path is basics → fluency → cli → agentic → skills → delegation → mcp. The command-line snippets on screen are decoration and should not be treated as a current official cookbook.

Checked on 2026-11-23, Taipei time: all seven course pages returned HTTP 200, and the titles and official descriptions broadly match the on-screen cards: [Claude 101](https://anthropic.skilljar.com/claude-101), [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) (the official copy includes “ethically”, which the Facebook caption omits), [Claude Code 101](https://anthropic.skilljar.com/claude-code-101), [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action), [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills), [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents), and [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol). Each page’s button reads “Register | FREE”. The pages’ JSON-LD sets `isAccessibleForFree` to false, which should be read as a sign-in requirement, not as confirmed paid access. The Skilljar catalog, titled Anthropic Courses and attributed to Anthropic Education, also includes Claude Platform 101, Introduction to Claude Cowork, certification exams, and other tracks; the video picks seven courses and suggests an order. That is not the full official catalog, and it is not an official required path. [anthropic.com/learn](https://www.anthropic.com/learn) redirects to [academy.claude.com](https://academy.claude.com/) (Claude Academy, which says “Free courses”); anthropic.com/academy returned 404 on this check.

The dashboard also quotes Axios, May 2025. That checks out: the 2025-05-28 Axios piece “[Behind the Curtain: A white-collar bloodbath](https://www.axios.com/2025/05/28/ai-jobs-white-collar-unemployment-anthropic)” by Jim VandeHei and Mike Allen reports Dario Amodei saying AI could wipe out half of all entry-level white-collar jobs and push unemployment to 10–20% within one to five years. This entry records that citation; it does not treat the figures as a forecast verified here. The header tiles ≤50% and 1–5y simply turn the same quote into gauges. See also SEQ 0094. SEQ 0139 is a different list of seven Claude Code commands and is gated bait; do not merge the two. SkillSpector does not apply.

Interactive recreation: [anthropic-academy-path](https://wiki.singularityengine.dev/demos/anthropic-academy-path/) (step through the seven-course suggested path and open the official pages; progress is illustrative; the demo does not register you). GIF: roughly 19–25.5 s, as the path moves from 2/7 to 3/7, with the Follow banner cropped out ([v99-anthropic-academy-path.gif](https://wiki.singularityengine.dev/assets/gifs/v99-anthropic-academy-path.gif)).

![Anthropic Academy concept dashboard, path moving from 2/7 to 3/7](../../assets/gifs/v99-anthropic-academy-path.gif)

### 0155　AI懶人報: Leon Lin's Cook (a visual loop skill that sets a numeric bar against reference images)

Leon Lin, the author of taste-skill, open-sourced Cook: use reference images as the target, write the bar as a number, and let the model keep revising overnight. The official README uses the same calibration example as the video (a self-score of 90 versus a user estimate of 60–70, so subtract about 25). Figures such as Athenaion’s roughly 45 hours are author-reported. The on-screen 114.6k stars for taste-skill are stale (the API returned 121,123 on 2026-11-25). Source: Video 111.

| Credibility | Stars | Source |
| --- | --- | --- |
| high | 828 (2026-11-25) | [Video 111](https://www.facebook.com/reel/1877078416807783) |

An approximately 50.6-second vertical Reel by AI懶人報 (1080×1920; 2026-11-24 20:31 Asia/Taipei). Brian sent https://www.facebook.com/reel/1877078416807783 in chat at 2026-11-25 08:38 Asia/Taipei, with no note. The picture is a flip-chart explainer, not a live coding session and not a talk. The end card points to the AI懶人報 YouTube channel and says「追蹤！」; the caption also says to follow @ai.lanrenbao. That is an ordinary follow prompt, so this entry is not marked as gated bait. There is a continuous soundtrack; no track title is given, and no verbatim narration was transcribed.

The caption says this ancient Greek city was written in code by Claude Code itself, and that Leon Lin open-sourced as Cook the practice of pushing a model until it matches. The three steps are: (1) give the target as images, not a long written description; (2) write the bar as a number (99.9% likeness; if the model rates itself 90 and you say only 60–70, subtract the gap on later rounds); (3) give it time (you sleep, it revises all night and sends a still after every round). Usage: in Claude Code type `/cook`, paste the references, answer the intake once, and let it run. Search GitHub for Leonxlnx/cook. Credits: Leon Lin (@LexnLin), Athenaion, Shanshui, Alpine Lake, and GitHub.

On screen: an Athenaion city still titled「不是遊戲」,「Leon Lin 用 Claude Code 做的」,「是 Claude Code 自己寫程式」, and「跑了大約 45 小時」. A GitHub-style card then shows taste-skill as Public at 114.6k stars and 298 watching, and calls the author someone who open-sourced it「不到九個月」. The next card says「能跑 ≠ 做完」and that the method became Cook. Step 1 is「直接丟圖」, labeled as one of nine references. Step 2 circles 99.9% and adds「他也說：大概做不到」. The calibration card crosses out the model’s「我 90 分」, contrasts it with a user estimate of 60–70, then subtracts 25 each later round; scoring is done by a new agent that has not seen the process. Step 3 is「給它時間」: you sleep, it revises, and it sends a still after every round. A Shanshui ink-wash sequence says ten references became ten moving landscapes,「連配樂都是程式寫的」. The caption also lists Alpine Lake; this cut mainly shows Athenaion and Shanshui.

Checked on 2026-11-25, Taipei time: [Leonxlnx/cook](https://github.com/Leonxlnx/cook) is MIT (Copyright (c) 2026 Leon Lin), with 828 stars and 62 forks. It was created at 2026-10-31 21:48 UTC (2026-11-01 05:48 Asia/Taipei); HEAD is b23cac6. The official install command is `npx skills add Leonxlnx/cook`; invoke `/cook` in Claude Code or `$cook` in Codex. The README’s Cook Loop matches the video: a single intake (defaults allowed), references as the bar, a numeric bar (for example 99.9%), a user estimate that calibrates inflated self-scores, an overnight loop, stills after every round, no final render before approval, and fresh-context critics. `references/target-and-bar.md` says 99.9% is probably not reachable, and that is the point; the calibration example is also “if you said 90% and the user says 60 to 70%, log an offset of about minus 25”.

The same README’s “Made with this — Athenaion” figures are author-reported, not measured here: about 45 hours; 55 subagents, up to 12 in parallel; about 45,000 lines of JavaScript; about 11 million output tokens; an API-equivalent cost of about $1.8k–$2.3k (it ran on a Max plan); 4K on an integrated AMD Radeon 780M; “built by Claude Opus 5.5 to match 9 AI-generated reference images. No external assets.” The related post is [x.com/LexnLin/status/2111582260818239777](https://x.com/LexnLin/status/2111582260818239777); the repo is [Leonxlnx/athenaion](https://github.com/Leonxlnx/athenaion). Related demo repos checked the same day: [athenaion](https://github.com/Leonxlnx/athenaion), 735 stars, 92 forks, MIT; [shanshui](https://github.com/Leonxlnx/shanshui), 71 stars, 11 forks, MIT, described as ten code-drawn, animated ink-wash landscapes with a synthesized soundtrack; [procedural-alpine-lake](https://github.com/Leonxlnx/procedural-alpine-lake), 70 stars, 16 forks, no SPDX license listed on GitHub, described as a fully code-rendered alpine-lake film, also with a synthesized soundtrack. The author’s demo hub is [leonlin.de/demos](https://leonlin.de/demos).

The on-screen taste-skill card of 114.6k stars and 298 watching is stale: the API on the same day returned 121,123 stars and 8,129 forks (MIT, created 2026-02-19). The line「開源不到九個月」is slightly short: from 2026-02-19 to the video’s upload on 2026-11-24 is about nine months and five days. See SEQ 0030 for taste-skill (115.7k stars recorded on 2026-11-15). SEQ 0141 is a different clip that puts taste-skill and other design repos into a HUD; it is not Cook, so do not merge the two. The same author also has SEQ 0011 earshot. The same uploader also appears in SEQ 0087 and 0131.

A SkillSpector static scan (2026-11-25, Taipei time; skillspector 2.12.0, `--no-llm`) of Leonxlnx/cook at HEAD b23cac6 found 5 issues (2 HIGH, 3 MEDIUM), risk score 55, severity HIGH, recommendation DO_NOT_INSTALL, max_issue_severity HIGH, and 92.3% coverage (12 of 13 components fully inspected, 1 partial; status partial). Both HIGH hits are AE1 on `scripts/side-by-side.mjs` (SKILL.md invokes `node <skill>/scripts/side-by-side.mjs`; the scanner said the referenced artifact was not completely inspected and also hit a static parse limit). The three MEDIUM hits are an unpinned `npx skills add Leonxlnx/cook` in the README (RP1) and “without asking” wording in intake.md and templates/ROUNDS.md (EA2; this matches the designed overnight loop after a single intake). This is a pattern scan, not a confirmed product vulnerability; DO_NOT_INSTALL is the scanner’s pattern-based recommendation, not proof of malware.

Interactive recreation: [cook-loop](https://wiki.singularityengine.dev/demos/cook-loop/) (step through the loop and the calibration example; scores and Athenaion figures are illustrative or author-reported; the demo does not install the skill and does not redraw those two works). GIF: roughly 8.9–14.0 s, from「你叫 AI 做畫面」to「能跑 ≠ 做完／開源成 Cook」, typography and a sketch labeled「示意」only, with no Athenaion or Shanshui artwork ([v100-leon-cook-loop.gif](https://wiki.singularityengine.dev/assets/gifs/v100-leon-cook-loop.gif)).

![Flip-chart cards moving from asking an AI for a scene to “running is not done” and open-sourcing Cook](../../assets/gifs/v100-leon-cook-loop.gif)

### 0158　Altair AI: a concept HUD of nine official or lab agent-skill repos (the caption is a different six-repo Obsidian list)

A dark concept dashboard names nine official or lab agent-skill / plugin repositories in sequence, and ends on “9 repos → 1,200+ skills,” “300k+ stars,” and “100+ plugins on top.” This is an Altair concept HUD, not a product recording. The Facebook caption is a different six-repo Obsidian list and does not match the picture, so do not merge this clip with 0095 or 0097. The 281.9K badge on anthropics/skills does not match that day’s API figure; the NVIDIA and awslabs cards also flashed inflated star counts. Source: Video 114.

| Confidence | Stars | Source |
| --- | --- | --- |
| Concept animation · medium confidence (caption does not match the picture) | — | [Video 114](https://www.facebook.com/reel/2358156251641958) |

An approximately 20.3-second vertical Facebook Reel from Altair AI (1436×1952, 30 fps; info.json timestamp 1796037546, i.e. 2026-11-30 11:19:06 UTC / 2026-11-30 19:19:06 Asia/Taipei; upload_date 20261130). Brian forwarded https://www.facebook.com/share/r/1RYHR384md/ via LINE at 2026-12-01 18:59 Asia/Taipei with no caption; it resolves to https://www.facebook.com/reel/2358156251641958 . This entry follows the picture, not the Facebook caption. The frame is a stylized dark “CLAUDE CODE · agent skills” concept dashboard titled “9 GitHub repos · no prompts by hand,” not a live product or terminal recording. The bottom banner “Follow Altair AI for more AI tips and tricks” is an ordinary follow prompt, not gated bait, so it is not marked ⚠️. There is music and no voice-over (loudness range about 0.7 LU); the track is unlabeled. The running “PROMPTS NOT WRITTEN / skills loaded” counter (55, 230, 426, … up to about 1,200, with repos 1/9 through 9/9) is HUD typography, not a GitHub repository count. The pipeline, session log, files, plugins, orchestrator, and shipped panels are simulated.

The Facebook caption does not match the picture: it claims Obsidian’s CEO and team put second-brain tools on GitHub and lists kepano/obsidian-skills, kepano/defuddle, obsidianmd/obsidian-clipper, obsidianmd/jsoncanvas, obsidianmd/obsidian-sample-plugin, and kepano/obsidian-minimal. That list is close to SEQ 0097 and SEQ 0095, but this video never shows those Obsidian repos, so this entry only cross-references them and does not merge.

Checked on the evening of 2026-12-01, Asia/Taipei, against the GitHub API and each default-branch HEAD:

1. [anthropics/skills](https://github.com/anthropics/skills): on-screen 281.9K, “how Claude makes Word, PDF, PowerPoint, Excel.” API 203,005 stars, 23,760 forks, HEAD e4bb5d96. The API lists no repo-level SPDX license; the README says many skills (including docx / pdf / pptx / xlsx) are Apache 2.0, which matches the on-screen claim. 281.9K is far from that day’s star count and is treated as a HUD error. 20 SKILL.md files in the tree.

2. [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins): 37.3K, “turns Claude into a sales, legal, finance specialist.” API 37,450 stars, 4,171 forks, Apache-2.0, HEAD 0f946530 (close to 37.3K). Top-level sales, legal, and finance folders are present. See SEQ 0131 for the legal plugins. 252 SKILL.md files.

3. [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills): about 35K on the card (35.6K on the closing bar), “faster React, web design reviews like a senior.” API 35,272 stars, 3,078 forks (close to 35K; 35.6K is slightly high). The API lists no SPDX license (already noted in SEQ 0141), HEAD 5a37a632. web-design-guidelines and react-best-practices are present (9 SKILL.md files). See also SEQ 0031.

4. [huggingface/skills](https://github.com/huggingface/skills): 11.4K, “train and ship AI models” / “fine-tune · push to Hub.” API 11,440 stars, 809 forks, Apache-2.0, HEAD aafb3adf, matching the badge. The README includes hf-cli, a vision trainer, and TRL training. 20 SKILL.md files.

5. [openai/plugins](https://github.com/openai/plugins): 8.4K, “62 ready Codex plugins, from Figma to Notion.” API 8,488 stars, 1,130 forks, matching 8.4K. The API lists no SPDX license, HEAD 981b02c0. This is not [openai/skills](https://github.com/openai/skills), and not the archived plugins-quickstart repo. The tree has 62 folders under plugins/, and the README highlights figma and notion. The tree also has 541 SKILL.md files inside those plugins; that is not the “62 plugins” count.

6. [NVIDIA/skills](https://github.com/NVIDIA/skills): the card flashes 6.2K with “500+ skills from NVIDIA own product repos,” then the closing bar shows 4.2K. API 4,250 stars, 577 forks, matching 4.2K; 6.2K is treated as a HUD error. Apache-2.0 (the README also marks CC-BY-4.0), HEAD b3d4dff4. 649 SKILL.md files that day, so “500+” holds as a file-count lower bound; do not read 500+ as a plugin count.

7. [cloudflare/skills](https://github.com/cloudflare/skills): 3.5K, “builds and ships on Workers,” with a wrangler deploy cue. API 3,554 stars, 374 forks, Apache-2.0, HEAD ff191de7, close to 3.5K. This is not cloudflare/security-audit-skill from SEQ 0094. The README does include wrangler and workers-* skills (24 SKILL.md files).

8. [microsoft/skills](https://github.com/microsoft/skills): 3.3K, “175 skills + AGENTS.md templates for Azure.” API 3,286 stars, 378 forks, MIT, HEAD 47eb3888, close to 3.3K. The README does advertise 175 skills and AGENTS.md templates; the tree that day had 215 SKILL.md files, so 175 is treated as the project’s own stated figure, not a count audited here.

9. [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator): the card flashes 3.7K, then later 1.7K; the closing bar is 1.7K / 1.8K. On-screen: “one boss agent runs Claude Code, Codex, Kiro.” API 1,792 stars, 358 forks, Apache-2.0, HEAD 26b4ae61, matching 1.7K / 1.8K; 3.7K is treated as a HUD error. The official description is a local supervisor that coordinates those CLIs. 66 SKILL.md files.

The closing card’s “300k+ stars” holds against that day’s API total of 308,537. “1,200+ skills” holds as a file-count lower bound (1,796 SKILL.md files across the nine HEADs); the HUD figure of 1,208 SKILLS and the running counter are simulated, not an official total. “100+ plugins on top” and “no prompts by hand” / “0 prompts” are concept-animation claims; this entry only independently counted 62 plugin folders in openai/plugins and did not add the nine repos up to 100+ official plugins.

See also SEQ 0094 (a different five-repo skill board; do not merge it with this nine-repo HUD), 0154, 0141, and 0133 (another caption/picture mismatch from the same uploader). The Obsidian list in the caption is covered by 0095 and 0097.

A SkillSpector static scan (evening of 2026-12-01, Asia/Taipei; skillspector 2.12.0, `scan --no-llm --recursive`) was run only on the four smaller repos. The scanner warned “--recursive specified but no sub-skills detected” and treated each repository as a single skill, so hits include CI workflows and README install snippets and the scores are inflated. huggingface/skills at aafb3adf: 137 issues (21 HIGH, 94 MEDIUM, 22 LOW), risk 100, CRITICAL, DO_NOT_INSTALL, 89.9% coverage (partial). cloudflare/skills at ff191de7: 134 issues (8 HIGH, 126 MEDIUM), also risk 100 / CRITICAL / DO_NOT_INSTALL, 97.7% coverage (partial). vercel-labs/agent-skills at 5a37a632: 56 issues (30 HIGH, 23 MEDIUM, 3 LOW), risk 100, CRITICAL, DO_NOT_INSTALL, 85.5% coverage (454 of 531 fully inspected, 77 partial; status partial). On anthropics/skills at e4bb5d96 the recursive scan only detected template-skill under template/ (0 issues, risk 0, LOW) and did not treat the example skills under skills/ as sub-skills, so that result is not a clean bill of health for the whole repository. The five larger repos were not scanned (openai/plugins 7,845 files, NVIDIA/skills 13,072, microsoft/skills 3,880, knowledge-work-plugins 1,861, awslabs/cli-agent-orchestrator 3,877), following SEQ 0141, with no automatic retry. These are pattern hits, not confirmed product vulnerabilities; DO_NOT_INSTALL is the scanner’s pattern-based recommendation, not proof of malware.

Interactive recreation: [nine-official-skill-repos](https://wiki.singularityengine.dev/demos/nine-official-skill-repos/) (nine tappable fact cards; stars and licenses are a 2026-12-01 snapshot, the page does not go online or install anything). GIF: four keyframes from about 14.5–19.9 s, from the Microsoft 175-skills card through the AWS CLI Agent Orchestrator card to the closing “9 repos → 1,200+ skills,” with the Follow banner cropped ([v103-nine-official-skill-repos.gif](https://wiki.singularityengine.dev/assets/gifs/v103-nine-official-skill-repos.gif)).

![Concept HUD moving from the Microsoft skills card to the closing 9 repos → 1,200+ skills card](../../assets/gifs/v103-nine-official-skill-repos.gif)

### ⚠️ [AI Post (AI郵報): five public agent-skill repos and Skill Shot 29 (comment「Skill」for the course link)](https://github.com/mattpocock/skills) ⚠️

Typography over an X post video covering the same five public agent-skill repos as SEQ 0094, then a promo for the Skill Shot 29 live class on 12/22. All five repos check out, but the on-screen 540k stars and “largest one 310k” are stale. The caption and end card ask viewers to comment「Skill」for a private-message course link, so this is gated bait; the public course page can be opened directly. The claim that an 11/29 recap video reached 300k views in a week was not verified. Source: Video 118.

![GitHub preview of mattpocock/skills](https://opengraph.githubassets.com/1/mattpocock/skills)

![GitHub preview of addyosmani/agent-skills](https://opengraph.githubassets.com/1/addyosmani/agent-skills)

![GitHub preview of cloudflare/security-audit-skill](https://opengraph.githubassets.com/1/cloudflare/security-audit-skill)

![GitHub preview of kepano/obsidian-skills](https://opengraph.githubassets.com/1/kepano/obsidian-skills)

![GitHub preview of google/elephant-goldfish-model](https://opengraph.githubassets.com/1/google/elephant-goldfish-model)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · typography explainer · mid credibility (the five repos match an existing entry; star counts are stale; the 11/29 view count is unverified) | — (per-repo in body) | ⚠️ [Video 118](https://www.facebook.com/reel/1149756874361724) ⚠️ |

An ~31.6s vertical Facebook Reel by AI郵報 (1080×1920, 30 fps; info.json timestamp 1796542229, i.e. 2026-12-06 07:30:29 UTC / 2026-12-06 15:30:29 Asia/Taipei; upload_date 20261206). Brian sent [this share link](https://www.facebook.com/share/r/1Cq635Jse4/) in chat at 2026-12-07 00:02 Asia/Taipei, not via LINE, and with no caption of his own; it resolves to https://www.facebook.com/reel/1149756874361724 . The first half is typography over an X post video (on-screen credit: X post video; AI-generated voiceover), not a live workflow recorded by this uploader. The background is a stylized Agent Skills graph and star board. The second half is a short viewpoint animation, then screenshots of AI郵報 Academy’s Skill Shot 29 page and an early-bird countdown. The caption matches what is on screen. Both the caption and the end card ask viewers to comment「Skill」for a DM course link, so the entry is marked ⚠️. The public course page can be opened directly: [Skill Shot 29](https://academy.aiposthub.com/p/skill-shot-29-agent-skills-workflow).

The caption says Google, Cloudflare, and a former Chrome engineer published AI work skills as agent-followable workflows; Skill Shot 29 is a live class at 20:00 on 12/22, with 維元 walking through grill-me, pstack, and OpenSpec, and an early-bird window until 12:00 on 12/15.

On-screen cards include Google and Cloudflare publishing AI methods; a “write tests first” line; five skill repos totaling 540k stars, the largest at 310k; an 11/29 recap said to have passed 300k views in a week; a viewpoint card about writing methods down as skills instead of repeating them; the Skill Shot 29 course page (a “310k-star project,” a 314.4k Stars mock folder, and grill-me / pstack / OpenSpec); then an early-bird countdown to 12:00 on 12/15 and the comment-「Skill」CTA. The GIF skips the course poster and the bait end card.

The background graph names the same five repos as [SEQ 0094](skills-mcp-tools.md). The star board shows MAT 307.2K, ADY 113.9K, CFL 65.9K, OBS 50.0K, and DGL 13.4K, with a header of 5 REPOS and 548.4k STARS, matching [mattpocock/skills](https://github.com/mattpocock/skills) (grill-me is visible), [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills), and [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model). Job counts, tok/s, and coverage on the HUD are animation, not product telemetry.

Verification (early 2026-12-07 Asia/Taipei, GitHub API and the public course page): all five repos exist and are not archived.

- [mattpocock/skills](https://github.com/mattpocock/skills): 341,013 stars, 28,939 forks, MIT, default branch main at c31e1691 (pushed 2026-12-06 13:30:16 UTC / 21:30:16 Asia/Taipei).
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills): 122,993 stars, 12,786 forks, MIT.
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill): 82,699 stars, 5,637 forks, MIT.
- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills): 56,674 stars, 3,995 forks, MIT.
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model): 25,430 stars, 1,885 forks, Apache-2.0.

The five-repo total is 628,809 stars, about 629k, higher than the on-screen “540k” and the 548.4k header, so those figures are stale. The largest repo is mattpocock/skills at 341,013, also higher than the typography “310k,” the 307.2K board, and the course page’s 314.4k Stars. The course graphic places 314.4k Stars next to grill-me / pstack / openspec folders, which can look like a total for those three tools; 314.4k is only in the ballpark of an older mattpocock/skills count, not the sum of the three. grill-me is a skill inside mattpocock/skills (it hands off to the sibling grilling skill); pstack is [backnotprop/pstack](https://github.com/backnotprop/pstack) (6,175 stars that day, MIT); OpenSpec is [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) (76,529 stars that day, MIT, site [openspec.dev](https://openspec.dev/)).

The “11/29 recap passed 300k views in a week” line appears in the caption and typography, but no URL is given, so the source and the count are unverified.

The public course page confirms the live session is Tuesday 2026-12-22, 20:00–21:30 GMT+8, with a matching title, and lists a regular price of NT$800. The caption and typography also give an early-bird cutoff of 12:00 on 12/15; the extracted course-page body did not show an early-bird price or that 12/15 field, so the early-bird terms should be read from the live page. The instructor is listed as 維元 (“資料科學家的工作日常”). This entry does not repeat the course page’s personal-history list.

SkillSpector static scan (2026-12-07 Taipei time, skillspector 2.12.0, `scan --no-llm`): only official skill packages were scanned, not the five repos or the full pstack skills directory as one skill.

- `skills/productivity/grill-me` in mattpocock/skills (commit c31e1691) is a short handoff to grilling: 0 issues; risk score 0, severity LOW, recommendation SAFE; coverage 100% (2 of 2 components fully inspected).
- The sibling `skills/productivity/grilling` is the actual skill: 1 issue (MEDIUM EA2, a pattern match on wording about not asking the user for facts the agent can look up); risk score 8, severity LOW, recommendation SAFE; coverage 100% (2 of 2 fully inspected). Pattern-only, not a demonstrated vulnerability.
- `skills/openspec` in Fission-AI/OpenSpec (commit 7413e414, SKILL.md plus two reference files): 0 issues; risk score 0, severity LOW, recommendation SAFE; coverage 100% (3 of 3 fully inspected, status complete_with_caveats).
- backnotprop/pstack has about 60 official skills and was not scanned as a set.

The five repos are already in SEQ 0094 (Altair’s five-repo board) and SEQ 0058 (mattpocock/skills); grill-me also appears in SEQ 0139. This is an AI郵報 typography recap plus a class promo, and should not be merged with 0094, 0058, or 0139. Same-uploader entries 0153 and 0157 are different subjects and should not be merged either.

Interactive recreation: [aipost-five-skill-repos](https://wiki.singularityengine.dev/demos/aipost-five-skill-repos/) (a fact card; it does not sign you up or comment for a link). Audio: voiceover and music (loudness range about 2.7 LU, true peak about -1.8 dBFS); the video itself labels the voiceover as AI-generated; the track is not named; no verbatim transcript was made. GIF: four typography cards from about 5, 8, 10, and 14 seconds; the course poster and comment-bait end card are omitted.

![Four typography cards: write tests first, five repos at 540k stars, the largest at 310k, and the 11/29 recap claim](../../assets/gifs/v107-aipost-five-skill-repos.gif)

### 0165　Pinoyfreecoder: icm-architect, folder structure as agent architecture (RinDig/icm-architect)

A Pinoyfreecoder reel of about 41 seconds. The picture is a scroll through the GitHub README of [RinDig/icm-architect](https://github.com/RinDig/icm-architect), and the top of the frame shows the repo URL. It is an agent skill, based on ICM (Interpretable Context Methodology), that organizes a process into folders and Markdown, with Build and Restructure modes. The caption says six workspace patterns, but the README and references/forms.md list five forms. The caption says “GitHub link is in the comments,” while the public URL is already on screen. This is not comment-for-link bait, so it is not marked ⚠️. Source: Video 121.

![GitHub preview of RinDig/icm-architect](https://opengraph.githubassets.com/1/RinDig/icm-architect)

| Credibility | Stars | Source |
| --- | --- | --- |
| Visual explainer · mid-to-high credibility (the public GitHub page can be opened directly; the two modes and MIT check out; the caption’s “six workspace patterns” does not match the five forms in the README and SKILL.md) | 10,854 (2026-12-10) | [Video 121](https://www.facebook.com/reel/1155388507376191) |

Pinoyfreecoder uploaded this vertical Facebook video of about 41.2 seconds (1080×1920, 30 fps; info.json timestamp 1796710501, which is 2026-12-08 06:15:01 UTC and 2026-12-08 14:15:01 Asia/Taipei; upload_date 20261208). Brian sent the [share link](https://www.facebook.com/share/r/1JkkD6kh9b/) in chat, not through LINE. It resolves to video id 1155388507376191, [this reel](https://www.facebook.com/reel/1155388507376191). There is sound (integrated loudness −14.1 LUFS, LRA 2.0 LU); the track is not named, and no verbatim transcript was made.

The whole video is a scroll of the GitHub README. A fixed title at the top reads https://github.com/RinDig/icm-architect. A fixed “Follow @pinoyfreecoder” sits at the bottom; that is an ordinary follow.

The caption says AI agents do not always need another framework, and sometimes need a better way to organize information. It introduces the open-source agent skill icm-architect, which turns ideas, processes, and messy existing folders into structured workspaces an agent can understand and navigate. It says the idea is ICM, using folder structures, numbered steps, and Markdown instead of heavy orchestration code. It lists Build mode, Restructure mode, six workspace patterns (pipelines, knowledge libraries, record collections, and system maps), clear folder responsibilities, a walk test, and environments such as Claude Code, Codex, and Gemini CLI. It says this is an agent skill, not a standalone AI application, and that it is MIT-licensed. It ends with “GitHub link is in the comments.”

Checked on 2026-12-10, Taipei time:

- [RinDig/icm-architect](https://github.com/RinDig/icm-architect): exists, not archived, MIT, 10,854 stars, 1,038 forks. Sparse checkout HEAD 8bc2f56. SKILL.md is at the repo root.
- The two modes check out. In the README, Build extracts the structure already present in how you describe the work, picks a form, and scaffolds the smallest workspace that carries it. Restructure audits an existing folder, classifies files as catalog / contract / factory / product / dead, proposes a migration map for approval, then migrates and validates.
- The pattern count does not match. The caption says six workspace patterns. The README names three primitives (sequence, shelf, catalog) and five forms: Pipeline, Record library, Knowledge bundle, Context map, and System map. SKILL.md says “the five forms in depth.” [references/forms.md](https://github.com/RinDig/icm-architect/blob/main/references/forms.md) has those same five sections. The examples in the caption match four of them, but “six” does not match five.
- The walk test checks out: an agent with no memory must orient, act, and report status from the files alone.
- Compatible environments: the README install table lists Codex, Gemini CLI, Hermes Agent, Claude Code, Claude apps, and Cursor, GitHub Copilot, and other Agent Skills clients. The three named in the caption match that direction.
- MIT checks out.
- “GitHub link is in the comments” says the link was posted in the comments. It does not ask viewers to comment a keyword to receive a private link. The public URL is already shown at the top of the video, so this entry is not marked ⚠️.
- The README links the paper [Interpretable Context Methodology: Folder Structure as Agent Architecture](https://arxiv.org/abs/2603.16021) (Van Clief & McDermott). This entry did not re-read the full paper.

SkillSpector 2.12.0, `scan --no-llm`, on this skill repo without `.git` (2026-12-10, Taipei time): risk score 14, severity LOW, recommendation CAUTION; 2 issues, both MEDIUM. LP3 is at SKILL.md line 1 (no declared permissions). EA2 is near SKILL.md line 53, where the text is the Build-mode question list used to extract structure from dialogue. These are rule and pattern hits, not proof of a vulnerability or of malware. Coverage 100% (25 of 25 components fully inspected, status partial).

Interactive recreation: [icm-architect-facts](https://wiki.singularityengine.dev/demos/icm-architect-facts/) (a fact card comparing the two modes, the caption’s six patterns with the repo’s five forms, and the public GitHub URL; it does not install anything). Audio: there is sound; the track is not named. GIF: README opening at about 1 second, Install and the forms at about 25 seconds, and What it does at about 29 seconds.

![icm-architect GitHub README: opening, Install, and What it does](../../assets/gifs/v110-icm-architect.gif)

### 0166　⚠️ [Artem Novitckii: seven Claude animation skills (teardown, anatomy, factory-skill, TinyCharts, SeeCode, anima, machine-skill; comment “ANIMATE” for the link)](https://novitckii.com/resources/claude-3d-animation-skills/) ⚠️

An Artem Novitckii reel of about 60 seconds introducing seven Claude skills that turn one sentence into an interactive animation. The repo paths on screen match the public resource page. The caption and end card ask viewers to comment “ANIMATE” to receive the 7 skills and install steps, so this is gated bait. The public resource page can be opened directly. Source: Video 122.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · visual explainer · mid-to-high credibility (six GitHub repos and the TinyCharts site all check out; the caption lists 6 named skills plus 1 bonus, 7 in total) | — (per repo in the body) | ⚠️ [Video 122](https://www.facebook.com/reel/3319980734862320) ⚠️ |

Artem Novitckii uploaded this vertical Facebook video of about 59.7 seconds (1080×1920, 30 fps; info.json timestamp 1796758411, which is 2026-12-08 19:33:31 UTC and 2026-12-09 03:33:31 Asia/Taipei; upload_date 20261208). Brian sent the [share link](https://www.facebook.com/share/r/14xok69n1k1/) in chat, not through LINE. It resolves to video id 3319980734862320, [this reel](https://www.facebook.com/reel/3319980734862320). There is a voiceover (integrated loudness −14.1 LUFS, LRA 3.1 LU, true peak −0.8 dBFS); the track is not named, and no verbatim transcript was made.

The caption opens: “Comment “ANIMATE” and I’ll send you all 7 skills + the install steps for each.” The end card shows a comment box reading ANIMATE. That is comment-keyword bait, so this entry is marked ⚠️. The public page can be opened directly: [7 Claude skills for 3D animations](https://novitckii.com/resources/claude-3d-animation-skills/). It says “From the reel: you commented ANIMATE,” and lists the 7 skills and install steps.

The caption says one sentence becomes an interactive 3D animation, with no Blender and no After Effects, just one prompt in Claude Code. It lists Teardown, Anatomy, Factory Skill, TinyCharts, SeeCode, Anima, and bonus Machine Skill.

Checked on 2026-12-11, Taipei time:

- [elvarofficial/teardown](https://github.com/elvarofficial/teardown): 4,949 stars, 726 forks, MIT.
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy): 31,076 stars, 2,675 forks, MIT.
- [AirsupHQ/factory-skill](https://github.com/AirsupHQ/factory-skill): 217 stars, 34 forks. GitHub’s license field is NOASSERTION; the LICENSE text is the MIT License.
- [TinyCharts](https://april-zhu.com/tinycharts): the site says Free skill, and shows Get Pro · $34.90. The resource page says 6 MIT-licensed GitHub repos plus TinyCharts (free, or Pro for $34.90).
- [Aryanutkarsh/SeeCode](https://github.com/Aryanutkarsh/SeeCode): 1,143 stars, 89 forks, MIT.
- [Garinmckayl/anima](https://github.com/Garinmckayl/anima): 409 stars, 40 forks, MIT.
- [AirsupHQ/machine-skill](https://github.com/AirsupHQ/machine-skill): 839 stars, 113 forks, MIT.

The count of seven: the caption numbers 1 through 6 and adds a bonus, for 7, matching the resource page.

SeeCode MP4 export: the on-screen export menu shows MP4 (video), and the resource page says export to MP4. No file was exported for this entry.

Anima “a real study cited on every point”: the resource page says “a citation pinned to every number,” which matches the direction. The citations were not checked one by one.

No Blender and no After Effects: a caption claim, not tested by installing and running the skills.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-11, Taipei time), on each skill package. SeeCode was scanned only at `skills/seecode`. TinyCharts was the skill folder from the official `tinycharts.tar.gz`:

- teardown: score 19, LOW, CAUTION; 6 issues, all MEDIUM (RP1 ×5, LP3 ×1). Coverage 70.0% (7/10, partial).
- anatomy: score 60, HIGH, DO_NOT_INSTALL; 14 issues (1 HIGH AS1; 13 MEDIUM). Coverage 100% (9/9).
- factory-skill: score 12, LOW, SAFE; 6 issues, all MEDIUM RP1. Coverage 100% (8/8).
- SeeCode `skills/seecode`: score 10, LOW, CAUTION; 2 issues (MEDIUM LP3, LOW EA3). Coverage 83.9% (151/180, partial).
- anima: score 31, MEDIUM, CAUTION; 6 issues, all MEDIUM. Coverage 100% (11/11).
- machine-skill: score 16, LOW, SAFE; 8 issues (6 MEDIUM, 2 LOW). Coverage 100% (9/9).
- TinyCharts: score 63, HIGH, DO_NOT_INSTALL; 9 issues (6 HIGH AE1, referenced artifact was not completely inspected; MEDIUM LP3 and AST4). Coverage 81.6% (31/38, partial).

These are rule and pattern hits. DO_NOT_INSTALL is not proof of malware.

Interactive recreation: [seven-claude-animation-skills-facts](https://wiki.singularityengine.dev/demos/seven-claude-animation-skills-facts/) (a fact card; it does not comment or install anything). GIF: teardown at about 8 seconds, anatomy at about 16 seconds, factory-skill at about 28 seconds, TinyCharts at about 38 seconds; the end-card comment bait is omitted.

![teardown, anatomy, factory-skill, and TinyCharts](../../assets/gifs/v111-seven-claude-animation-skills.gif)

### 0173　[Tech by aly: MCP Market’s Agent Skills directory (a marketplace to browse, install, and sell Claude and Codex skills)](https://mcpmarket.com/tools/skills)

A screen-recording reel of about 15.3 seconds from Tech by aly about the website MCP Market (mcpmarket.com) and its Agent Skills directory: a marketplace where you find, install, and sell skills and MCP tools for agents such as Claude, Codex, and ChatGPT. The screen goes through the home page (“Discover The Best Claude Skills”), the “Browse All Agent Skills” card wall, a search for “agent skill”, and finally the Background Coding Agent detail page. It ends with a mascot and a “FOLLOW FOR MORE” card. The caption is an ordinary follow request (“Follow for more amazing websites”) with no comment-for-link, and the website link is public, so it is not marked ⚠️.

| Credibility | Stars | Source |
| --- | --- | --- |
| a site tour · the site and the screen match · the “388k” on the cards is the star count of the open-source project they are packaged from, not of each skill · mid-high credibility | 388k on screen; openclaw/openclaw is now 396,024 (2026-12-12) | [Video 129](https://www.facebook.com/reel/1472989091460832) |

Tech by aly uploaded this vertical Facebook video of about 15.3 seconds (1080×1920, AV1; info.json timestamp 1795191653, which is 2026-11-20 16:20:53 UTC and 2026-11-21 00:20:53 Asia/Taipei; upload_date 20261120; about 11,083 views when fetched). Brian sent a share link (https://www.facebook.com/share/r/1KuhPFQmLM/) in chat, not through LINE; it resolves to video id 1472989091460832, which is [this reel](https://www.facebook.com/reel/1472989091460832). It has an audio track (integrated loudness −14.2 LUFS), no subtitles, and no transcript was made (the box has no speech-recognition tool).

Caption: “Looking for amazing AI tools and agent skills? MCP Market is a marketplace where you can discover skills and tools to enhance your AI agents and explore new possibilities with AI.” Website: mcpmarket.com. “Follow for more amazing websites and useful tech tools!” Tags #MCPMarket #AITools #ArtificialIntelligence #AgentSkills.

On screen: a browser (tab “Agent Skills Directory & Marketplace”, address mcpmarket.com/tools/skills). The home page headline “Discover The Best Claude Skills” with a top banner “NEW MCP Market Hub — Manage the skills and tools your agents use”. Then the “Browse All Agent Skills” card wall at mcpmarket.com/tools/skills/all, scrolled with the mouse hovering over cards; each card has a skill name, a one-line description, and a star figure of 388k. Recognizable cards include Background Coding Agent, Agent Skill Creator, Sherpa ONNX Local Text-to-Speech, OpenClaw Channel Configurator, and Shipguard Pro (tagged PREMIUM, $10.99). Then a search for “agent skill” with category buttons (Developer Tools, Data Science & ML, AI Development, Productivity & Workflow), and finally the Background Coding Agent page (by openclaw) with About and Key Features, including “387,936 GitHub stars”.

Checked on 2026-12-12, Taipei time (public mcpmarket.com pages, the GitHub API, and search results; fetching the site directly with curl is blocked, so a web reader was used):

- The [MCP Market Agent Skills directory](https://mcpmarket.com/tools/skills) exists, and its title and subtitle match the video: discover, install, and sell skills for Claude.ai, Claude Code, Codex, and ChatGPT, with an Official Skills row (Firecrawl, Shopify, Figma, Supabase, Stripe, and others). True.
- The caption’s “discover skills and tools to enhance agents”: true; the site has both an MCP Servers and an Agent Skills entry point.
- The “388k” on the cards: it is not each skill’s own star count. The [Background Coding Agent page](https://mcpmarket.com/tools/skills/background-coding-agent) says 387,936 GitHub stars and is by openclaw; the source is [openclaw/openclaw](https://github.com/openclaw/openclaw) (MIT, not archived, 396,024 stars today), with the skill under that repo’s skills/ folder. So several skill cards from the same repo show the same figure of about 388k, which can make it look as if each skill has 388,000 stars.
- The description of Background Coding Agent: the page says it launches and supervises Claude Code, Codex, and OpenCode for long-running coding jobs in isolated background sessions, using isolated Git worktrees and notifications. The matching skill in the repo is skills/coding-agent, whose SKILL.md describes delegating coding work to Codex, Claude Code, or OpenCode as background workers. Matches.
- Shipguard Pro tagged PREMIUM at $10.99: partly. The on-screen price is from around 2026-11-20; the seller page (a search-result excerpt) now lists $19.99, and a third-party marketplace lists $9.99. Prices change. We did not log in or buy, and did not inspect the skill.
- The total number of skills on the site: the screen has a small total-skills counter, but the text is too small to read reliably, so it is not used.
- Whether the skills are safe or good: the video does not assess this. It is a marketplace where anyone can list a skill (the page has “Sell Skills”), and no uniform review information was found.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-12 Taipei time; openclaw/openclaw commit 994f0d3; rules and patterns only, not a security guarantee). Only the three skill folders that appear in the video and have source in that repo were scanned, not the whole repo or the whole marketplace:

- skills/coding-agent (Background Coding Agent): score 0, LOW, SAFE; 0 issues; 100% coverage (1 file).
- skills/sherpa-onnx-tts (Sherpa ONNX Local Text-to-Speech): score 13, LOW, CAUTION; 2 MEDIUM (MCP Least Privilege and Rogue Agent patterns); 50% coverage (1 of 2 files).
- skills/skill-creator (Agent Skill Creator): score 41, MEDIUM, CAUTION; 3 hits (HIGH 2, MEDIUM 1; Privilege Escalation and MCP Least Privilege patterns); 100% coverage.
- The hundreds of thousands of other skills on the site were not scanned. A hit is a pattern, not proof of malice.

Related entries: SEQ 0158 (a concept animation about nine official skill repos) and SEQ 0136 (labring/sealos-skills) also cover agent skills, but this one is about the MCP Market marketplace site itself, with a different source and content, so they are not merged.

Interactive recreation: [mcpmarket-skills-claims-check](https://wiki.singularityengine.dev/demos/mcpmarket-skills-claims-check/) (a fact card listing the video’s claims and their verification status; it does not connect to the marketplace or install any skill). GIF: about 1 s the home page “Discover The Best Claude Skills”, about 4 s the “Browse All Agent Skills” card wall, about 8 s the search for “agent skill”, and about 12.5 s the Background Coding Agent page; the closing mascot “FOLLOW FOR MORE” card was skipped. Token usage was not provided.

![The MCP Market home page, skill card wall, search results, and the Background Coding Agent page](../../assets/gifs/v118-mcpmarket-agent-skills.gif)

### 0174　⚠️ [UTech: AITMPL (Claude Code Templates), 1,000+ ready-to-install skills, agents, hooks, and MCP components (comment “temp” for the link)](https://www.aitmpl.com) ⚠️

A screen-recording reel of about 26 seconds from UTech about the website AITMPL (aitmpl.com, the open-source project davila7/claude-code-templates): a catalog of components for Claude Code, including skills, agents, commands, settings, hooks, MCPs, and plugins. Each component has a copyable CLI command, or you can copy a whole prompt and give it to an AI coding agent. The screen is a browser tour of aitmpl.com: the home-page numbers, a search for “frontend”, the Frontend Design skill page (install command and a terminal demo), and the Mods page. The caption ends with “Comment ‘temp’ and I’ll DM you the link”, which is gated bait, so it is marked ⚠️. The website and the GitHub repo are public, and the entry links them directly, so no comment is needed.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · a site tour · high credibility (the site, the MIT repo, the install command, and the figures match; the caption’s “1,000+” is an understatement; the counters on screen are out of date) | 34,964 (2026-12-12) | ⚠️ [Video 130](https://www.facebook.com/reel/2443501919517274) ⚠️ |

UTech uploaded this vertical Facebook video of about 26.2 seconds (1080×1920, AV1; info.json timestamp 1797005729, which is 2026-12-11 16:15:29 UTC and 2026-12-12 00:15:29 Asia/Taipei; upload_date 20261211; about 2,764 views when fetched). Brian sent a share link (https://www.facebook.com/share/r/1Jc9RQPviY/) in chat, not through LINE; it resolves to video id 2443501919517274, which is [this reel](https://www.facebook.com/reel/2443501919517274). It has an audio track (integrated loudness −14.3 LUFS), no subtitles, and no transcript was made (the box has no speech-recognition tool).

Caption: “AITMPL has 1,000+ ready-to-use components designed to extend and customize your AI coding workflow.” It lists Skills, Agents, Commands, Settings, Hooks, MCPs, Plugins, “and a lot more”. “You can copy the CLI command or the entire prompt and use it with your AI coding agent.” It ends with: Comment “temp” and I’ll DM you the link. Tags #ClaudeCode #AICoding #AITools and others.

On screen: Chrome open at aitmpl.com. The home page “AI Templates” shows 1,592,426 Downloads, 272 Component PRs, and 239,968 npm Installs. The sidebar categories and counts are Skills 886, Agents 422, Commands 288, Settings 72, Hooks 62, MCPs 184, Mods 27, and Plugins 34. A search for “frontend” returns 13 components (Frontend Design, Artifacts Builder, Cc Skill Frontend Patterns, Frontend Dev Guidelines, and others). The page aitmpl.com/component/skill/creative-design/frontend-design shows the install command `npx claude-code-templates@latest --skill creative-design/frontend-design`, with a terminal demo below: after installing, Claude Code is told “Use the frontend-design skill on this project”, and the output shows “Installed to: .claude/skills/frontend-design/SKILL.md” and “Total files downloaded: 2”. The last screen is aitmpl.com/mods/: Mods (BETA), function-hooks plugins, which need CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1. The video ends with a “Follow For More” card.

Checked on 2026-12-12, Taipei time ([aitmpl.com](https://www.aitmpl.com), the GitHub API and README for [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), and public npm data):

- The site and the open-source project: aitmpl.com exists; the GitHub repo davila7/claude-code-templates is not archived, MIT, with 34,964 stars and 4,364 forks, last pushed 2026-12-12 03:11 UTC (2026-12-12 11:11 Asia/Taipei), described as “Open-source registry and CLI for Claude Code components”. Free and open source: matches.
- “1,000+ ready-to-use components”: true but an understatement. The sidebar categories on screen add up to about 1,975 (886 + 422 + 288 + 72 + 62 + 184 + 27 + 34); today the site’s title says 2,130+, the page text says 2,135+ components, and the README says more than 1,980.
- Component types (Skills, Agents, Commands, Settings, Hooks, MCPs, Plugins): match the site’s categories, plus Mods (shown later in the video) and loops.
- “Copy the CLI command or the whole prompt”: each component page shows its install command, and the README’s example `npx claude-code-templates@latest --skill creative-design/frontend-design` is identical to the one on screen. The npm package claude-code-templates is at 1.33.1, MIT. Matches.
- The counters on screen are out of date: the video’s 1,592,426 Downloads and 239,968 npm Installs are 1,798,813 and 306,467 on the site today (the sum of public npm download counts is also 306,467), and the 272 Component PRs are now 858 merged PRs. They were the numbers at recording time, not current ones.
- Mods being BETA: the page says it is an early feature for Claude Code 2.1.259+ with CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1. Not tested here.
- Component quality and safety: the video does not assess this. The site says every component is a plain file you can read before installing, but the catalog is community-contributed and this entry does not vouch for every component.
- What the “temp” comment returns: we did not comment and did not receive it. The public sources can be opened directly without commenting.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-12 Taipei time; repo commit 358f57a; rules and patterns only, not a security guarantee). The repo holds about 7,400 component files and is not a single skill package, so it was not scanned in full. Only the skill installed in the video and another skill from the site’s same collection were scanned:

- cli-tool/components/skills/creative-design/frontend-design (the skill shown in the video): score 13, LOW, SAFE; 1 HIGH hit (an Anti-Refusal pattern at SKILL.md line 69, which on reading is a UI-copy sentence about error messages not apologizing, so it looks like a false positive); 100% coverage (2 files).
- cli-tool/components/skills/development/senior-frontend (senior-frontend from the same site collection, not shown in the video): score 0, LOW, SAFE; 0 issues; 100% coverage (6 files).
- The thousands of other components were not scanned. A hit is a pattern, not proof of malice.

Related entries: SEQ 0154 (the Anthropic learning path), SEQ 0173 (the MCP Market skills marketplace), and SEQ 0158 (nine official skill repos) also cover where to find agent skills; this one is about the AITMPL / Claude Code Templates catalog and CLI, with a different source and content, so they are not merged.

Interactive recreation: [aitmpl-claude-code-templates-facts](https://wiki.singularityengine.dev/demos/aitmpl-claude-code-templates-facts/) (a fact card listing the video’s claims and their verification status; it installs no component and posts no comment). GIF: about 2 s the home page and stats, about 6 s the “frontend” search results, about 16 s the Frontend Design page, and about 22 s the Mods page; the closing “Follow For More” card was skipped. Token usage was not provided.

![The AITMPL home page, the frontend search, the Frontend Design skill page, and the Mods page](../../assets/gifs/v119-aitmpl-claude-code-templates.gif)

### 0187　[Jonny (@Jonnyhlkw): Grok University, the catalog of free SpaceXSI courses, articles, and recorded webinars at learn.grok.com (22 items)](https://learn.grok.com/)

A long X post by Jonny（X最真诚的人, @Jonnyhlkw） with 4 screenshots. The post says Musk’s team has opened a free AI university called Grok University, quietly launched by the SpaceXSI team in December, with 22 official AI agent resources that need no tuition and no student ID and can be opened right away, split into 3 paths: AI Fluency with 3 items, Grok Bot with 12, and Grok Build with 7. It lists the names, short descriptions, and links of 9 of them and points to the full catalog at learn.grok.com for the rest. The post links public pages directly, with no comment-for-link request, so it is not marked ⚠️.

| Credibility | Stars | Source |
| --- | --- | --- |
| course catalog roundup · credibility high (the site name, SpaceXSI, the free wording, the 22 items and the 3/12/7 split, the listed course names, and the badges all match learn.grok.com; “quietly launched in December” matches third-party accounts of a beta launch on December 7; “open and start learning” is mostly true, but course pages say you must sign in to save progress, and third-party reports say some webinar recordings require registration) | n/a (no linked repo) | [X post](https://x.com/Jonnyhlkw/status/2137556680930201984) |

An X post by Jonny (@Jonnyhlkw), posted 2026-12-28 14:30 UTC, which is 2026-12-28 22:30 Taipei time; about 75,382 views, 1,574 likes, and 1,928 bookmarks when fetched. Brian pasted this text directly in chat at 2026-12-29 08:15 Taipei time, without a link and not through LINE; an X search found the original, whose text matches what Brian pasted, and the original carries the full URLs. The post has 4 screenshots and no video, so no GIF was made. It is not a talk.

Items listed in the post, with resolved links:

- AI Fluency: [AI Foundations](https://learn.grok.com/courses/ai-foundations) (eLearning), [AI Adoption Maturity Model](https://learn.grok.com/courses/ai-adoption-maturity-model) (Article), [AI Durable Skills Framework](https://learn.grok.com/courses/ai-durable-skills-framework) (Article).
- Grok Bot: [Introduction to Grok Bot](https://learn.grok.com/courses/introduction-to-grok-bot) (eLearning, badge), [Grok Bot for Marketing](https://learn.grok.com/courses/grok-bot-for-marketing) (eLearning, badge), [Grok Bot Best Practices](https://learn.grok.com/learn/article/grok-bot-best-practices) (Article), [Getting Started With Grok Bot in 5 Steps](https://learn.grok.com/learn/article/getting-started-with-grok-bot-in-5-steps) (Article), [Meet Grok Bot: Your Team of AI Agents](https://learn.grok.com/courses/meet-grok-bot-your-team-of-ai-agents) (Recorded webinar).
- Grok Build: [Getting Started With Grok Build](https://learn.grok.com/courses/getting-started-with-grok-build) (eLearning, badge), [Coding Agents](https://learn.grok.com/courses/coding-agents) (eLearning), [Directing Agents](https://learn.grok.com/courses/directing-agents) (eLearning, badge), [Rules, Skills, and MCPs](https://learn.grok.com/courses/rules-skills-and-mcps) (Recorded webinar), [Model Selection and Token Efficiency](https://learn.grok.com/courses/model-selection-token-efficiency) (Recorded webinar).

The 22 items in the full catalog [learn.grok.com/catalog](https://learn.grok.com/catalog) (2026-12-29, Taipei time):

| Path | Items | Titles |
| --- | --- | --- |
| AI Fluency | 3 | AI Foundations, AI Adoption Maturity Model, AI Durable Skills Framework |
| Grok Bot | 12 | Introduction to Grok Bot, Grok Bot for Marketing, Grok Bot Best Practices, Getting Started With Grok Bot in 5 Steps, Meet Grok Bot: Your Team of AI Agents, Grok Bot for Admins, Grok Bot for Customer Support, Grok Bot for Enterprise Teams, Grok Bot for Financial Services, Grok Bot for GTM, Ship Code at Scale with Grok Bot and Cursor, SpaceXSI for Higher Education |
| Grok Build | 7 | Getting Started With Grok Build, Coding Agents, Directing Agents, Rules, Skills, and MCPs, Model Selection and Token Efficiency, Cloud Agents and Automations, Grok Build for Admins |

Checked on 2026-12-29, Taipei time (the learn.grok.com home page, catalog, and item pages):

- “Called Grok University”: verified. The home page heading reads “Welcome to Grok University”, and the navigation bar also says Grok University.

- “Launched by the SpaceXSI team”: verified. The home page says “Free courses, articles, and webinars on Grok Bot and Grok Build, from the SpaceXSI team.”, and the footer says © 2026 SpaceX Super Intelligence LLC.

- “Musk’s team”: partly verifiable. The site is under the Grok brand, but the operator named on the pages is SpaceXSI, and the post gives no other basis.

- “Quietly launched in December”: verified (third party). A third-party write-up notes that @agrimsingh posted on 2026-12-07 “we quietly launched Grok University in beta”, with a link to learn.grok.com; another report says the catalog had 21 items on December 7 and was updated to 22 by December 28.

- “22 items” and the 3 paths 3/12/7: verified. The catalog shows 22 Items, and the filters read AI Fluency (3), Grok Bot (12), and Grok Build (7).

- “No tuition”: verified. The home page says Free courses, articles, and webinars; the item pages checked show no price.

- “No student ID, open and start learning”: partly verifiable. The home page, catalog, and item pages open without signing in, and article pages can be read directly; but course pages say “Sign in to save your progress”, and third-party reports say some webinar recordings require registration. The site does not mention student IDs.

- “Interactive courses with official badges”: verified. The pages for Introduction to Grok Bot, Grok Bot for Marketing, Getting Started With Grok Build, and Directing Agents say “Earns the course badge … Pass the quiz to earn it.”; AI Foundations and Coding Agents do not have this line.

- Item descriptions: verified. AI Foundations covers how a model produces a response, hallucinations, token costs, and context; AI Adoption Maturity Model says “5 levels of working with AI”; Grok Bot Best Practices says “20 practical tips”; Getting Started With Grok Bot in 5 Steps lists 5 steps. All match the post’s descriptions.

- The post’s article links use the /learn/article/ path, while the catalog uses /courses/; both paths open.

SkillSpector: not run. There is no linked repo or skill package.

Related entries: SEQ 0154, “Altair AI: Anthropic Academy’s seven free courses learning path”, is also a free-course roundup, but the platform and content differ, so nothing is merged. The wiki has no other learn.grok.com or Grok University entry.

Interactive recreation: [grok-university-catalog-facts](https://wiki.singularityengine.dev/demos/grok-university-catalog-facts/) (a fact card that lets you browse the 22-item catalog by path and lists the post’s claims and the check results; it connects to no external service). GIF: none; the post has only text and screenshots, no video. Token usage was not provided.

### 0196　⚠️ [Techinsixty: 0toAI, an interactive ten-stage AI engineering roadmap of 273 official free resources (⚠️ comment “Ai” for the link)](https://0toai.app/) ⚠️

A vertical Facebook Reel of about 15.7 seconds by Techinsixty introducing the free website 0toAI, which organizes 273 AI engineering learning resources with a 3D shelf, ten learning stages, a system-building view and a connection graph. The site opens directly at https://0toai.app/, but this Reel’s caption requires commenting “Ai” to receive the link, so a warning is applied.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · tool showcase · high credibility (the official site lists 273 resources and ten stages; it is free and requires no account; the claim that it helps users build production-ready systems is promotional) | Not applicable (no repository linked for the site itself) | [Video 152](https://www.facebook.com/reel/1125138360583989) · [0toAI website](https://0toai.app/) |

A vertical Facebook video of about 15.7 seconds, [Video 152](https://www.facebook.com/reel/1125138360583989) (1080×1920, 30 fps, AV1), uploaded by Techinsixty on 2026-12-30 23:11 Taipei time; 20,592 views were recorded at download, and the title field reads 3.7K views · 447 reactions. Brian sent the share link https://www.facebook.com/share/r/1FW3Vm4b31/ directly in chat on 2027-01-01. This is a third-party account’s introduction; [the X post by 0toAI’s creator NO1ennn (@N01ennn)](https://x.com/N01ennn/status/2137742272170959164) was published on 2026-12-29 10:47 Taipei time, before this Reel, and a prompt on the official site points to the same X account. Audio: faster-whisper with voice detection recognized no speech, so this entry relies on the caption and the visuals.

First line of the caption: Comment " Ai " for link. It then lists ten learning stages; LLMs, prompt engineering, RAG, MCP, AI agents and fine-tuning; an interactive knowledge graph; resources from major companies; 24 open projects and AI system blueprints; search by topic, company and stage; and completely free use with no paid subscription.

On screen:

- The video is vertical, with a horizontal recording of the website in the middle and a fixed caption above: “Someone has organized 273 AI learning resources into one free platform.”
- About 0–3 s: the home page shows hanging badges for nine AI companies, then opens Anthropic’s course list.
- About 3–6 s: a ten-step learning checklist and 3D platforms, showing progress and checked items.
- About 6–8 s: “The shelf” arranges resources by company, with a row of books below.
- About 8–11 s: the Builders page lists developers, followed by Build a system, which assembles AI systems such as a research agent from components.
- About 11–15 s: the “Everything, connected” graph can be filtered by company and topic and shows a learning path.
- About 15–15.7 s: the video returns to the home page; there is no end card.

Verification (2027-01-01 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| 273 resources and ten learning stages | verified | The static list on [the 0toAI website](https://0toai.app/) contains 273 items in ten stages: Models, Prompting & Context, RAG & Memory, Tools & MCP, Agents, Coding Agents, Evals, Fine-Tuning & Training, Inference & Production, and Safety. |
| Resources come from OpenAI, Anthropic, Google, NVIDIA, Microsoft and Hugging Face | verified | The official list includes these companies (Google is labelled Google DeepMind), plus Meta, DeepSeek and Mistral AI, for nine in total. The site notes that it is not affiliated with or endorsed by them; not all 273 external links were opened individually. |
| Search by topic, company and learning stage | verified | The site’s search section says it searches titles, descriptions, companies, topics, types and step names. |
| Interactive knowledge graph, 24 open projects and system blueprints | verified | Both the site and the Reel show an “Everything, connected” graph. The site says users can take a ready blueprint or build their own from 24 open projects, and the site’s code includes a list of open-source projects for assembling systems. |
| Completely free, no paid subscription required | verified | The publicly loaded site says all 273 resources are free, and a prompt in the site’s code says it is free with no account and offers a skippable follow request. [The creator’s post](https://x.com/N01ennn/status/2137742272170959164) also says no account or email is required and progress is stored on the user’s own device; these details are the creator’s own statements. |
| Helps users go from beginner to building production-ready AI systems | author’s statement | This describes the learning outcome in the Reel; learning results were not tested. |

⚠️ Engagement bait: the first line of the caption is Comment “Ai” for link, requiring a comment keyword to receive the link. The public website is [0toAI](https://0toai.app/) and opens without commenting.

SkillSpector: not run. 0toAI is a website, and this Reel does not provide a GitHub repository for 0toAI itself.

Related entries: SEQ 0154, “Altair AI: Anthropic Academy’s seven free courses learning path”, and SEQ 0187, “Grok University”, also collect free AI learning resources, but differ in source and scope. The wiki had no previous entry for 0toAI, so this is a new entry.

Interactive recreation: [zero-to-ai-roadmap-facts](https://wiki.singularityengine.dev/demos/zero-to-ai-roadmap-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). GIF: cropped to the website, 8 frames at about 0.5, 2.5, 3.5, 5.5, 6.5, 9.5, 11.5 and 12.5 seconds; the Builders page is omitted. Token usage not provided.

![⚠️ Techinsixty: 0toAI, an interactive ten-stage AI engineering roadmap of 273 official free resources (⚠️ comment “Ai” for the link)](../../assets/gifs/v141-0toai-interactive-roadmap.gif)
