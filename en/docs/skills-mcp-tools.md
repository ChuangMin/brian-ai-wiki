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
