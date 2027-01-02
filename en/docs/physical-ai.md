# Physical AI and hardware

[中文](../../docs/physical-ai.md) | English

[Home](../index.md)

ESP32, robots, and other physical devices

### [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)

Use an ESP32 that costs about $7 to let AI operate a physical iPhone

![esp32-iphone-agent GitHub preview](https://opengraph.githubassets.com/1/onehumanbeing/esp32-iphone-agent)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 4,120 | [Video 1](https://www.facebook.com/reel/2050168028979180) |

Use an ESP32 that costs about $7 to let AI operate a physical iPhone

### [Microduck: four small biped robots chatting (Grok dashboard)](https://github.com/pollen-robotics/microduck)

An open-source small biped robot. The dashboard in the video is post-production.

![Microduck: four small biped robots chatting (Grok dashboard) GitHub preview](https://opengraph.githubassets.com/1/pollen-robotics/microduck)

| Credibility | Stars | Source |
| --- | --- | --- |
| Post-production packaging | 13.2k | Screenshot (DeepRepo.ai) |

The robot is real: Pollen Robotics × Hugging Face's Microduck, 25 cm / 800 g, 15 motors. An RL policy trained with MuJoCo and PPO is exported to ONNX and run on the robot. Preorder $399. The software is Apache-2.0 (the 3D models in microduck_rl are CC BY-NC-SA 4.0). Official abilities are walking, rollers, picking things up, and getting up after a fall. The four voiceprints and the "Grok Robot Brain Engine" digital-twin dashboard have no source and look like post-production packaging. apirrone's Open Duck Mini (4,605 stars, Apache-2.0) looks similar. How the two relate is still unconfirmed.

### [Edge0: run a 35B MoE model on a phone or laptop (stream expert weights from SSD)](https://github.com/Edge0-AI/Edge0) ⚠️

Do not load the whole model into memory. Read an expert's weights from SSD only when they are used, so a 35B MoE model runs in about 3 GB of memory.

![Edge0-AI/Edge0 GitHub preview](https://opengraph.githubassets.com/1/Edge0-AI/Edge0)

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ engagement bait · medium-high credibility | 8.8k | [Video 38](https://www.facebook.com/share/r/1CcD2Vgk2Y/) ⚠️ |

A 38-second video uploaded by GitHunt: a scrolling README plus an AI voiceover, with no live demo. The end says "Comment EDGE and I'll send you the repo link", which is engagement bait. Mechanism: SSD expert offload (peak memory depends on the experts that are active, not the total parameter count). Prerouter (a trained prediction head guesses the next route so reads overlap compute; decode speed up to +59%). Recover-LoRA (an int4 base plus a distilled LoRA adapter that makes up quantization loss). Models: Edge0-35B-A3B-preview (based on Qwen3.6-35B-A3B) and Edge0-8B-A1B-preview. Platforms: Python / MLX, macOS, iOS, Android, Windows (Vulkan). There is an arXiv paper, 2609.18063. README benchmark: the 35B peak memory is about 2.9 GB, and about 15–18 tok/s on a Mac mini M4 Pro with 24 GB. Apache-2.0, created 2026-09-08. Credibility: medium-high. The repo, the paper, and the models are real. The copy says 2.5 GB, which does not match the README's 2.9 GB. Speed also depends on SSD read speed. The claim that a humanoid-robot company is using it has no evidence. Music: low-volume electronic / ambient synth. No GIF clip (it only scrolls the README).

### 0159　Fatih Makes: sending a model to a 3D printer with hand gestures (a Jarvis / Holo Desk demo; Mark 59 is in the paid Academy)

A live-action demo: after a clap wakes Jarvis, hand gestures on a Holo Desk-style UI send a model to a desktop enclosed 3D printer; on-screen typography estimates about 4 hours 20 minutes. The author says it is still a demo. The public code is Mark 57 (FatihMakes/Mark-LVII); Mark 59 is early access in the paid Academy; no public Mark 58 release was found as of 2026-12-02. Source: Video 115.

| Confidence | Stars | Source |
| --- | --- | --- |
| Live-action demo · medium confidence | 2,421 | [Video 115](https://www.instagram.com/reel/DgDDsvoi_Rf/) |

An approximately 25.8-second vertical Instagram Reel from Fatih Makes (account fatihmakes; 1080×1920, 30 fps; info.json timestamp 1795359070, i.e. 2026-11-22 14:51:10 UTC / 2026-11-22 22:51:10 Asia/Taipei; upload_date 20261122). Brian forwarded https://www.instagram.com/reel/DgDDsvoi_Rf/ via LINE at 2026-12-02 01:48 Asia/Taipei with no caption. This is a live-action recording, not a concept animation: the author sits at a desk and uses two-handed gestures on a Holo Desk-style interface (webcam selfie, printer camera, a file list, and an orange model preview), beside an enclosed 3D printer (the look is close to a Bambu Lab machine, with a similar front mark and a small top screen; this entry does not name an exact SKU). There is also an Iron Man helmet in the room. There is no comment-keyword bait. The caption says “Everything you need is in the bio,” that Mark 59 is out in the Academy, and that Mark 58 will go on YouTube soon — ordinary bio / paid-course calls, so this entry is not marked ⚠️. The caption matches the picture and also says it is just a demo with room to improve.

On-screen typography appears one phrase at a time, including “home” (the boot screen reads J.A.R.V.I.S; the sense follows “Welcome”), “Activate,” “Let's go,” “you are ready,” “Alright,” “I got that,” “Understood sir,” “I'll leave,” “in your,” “capable hands,” “to complete it,” “Expected,” “in about,” “4 hours,” and “20 minutes.” Taken together, the assistant welcomes him home after a clap, starts up, takes the job into its “capable hands,” and estimates about 4 hours 20 minutes (almost certainly a print-time estimate; this entry did not time a print). An Academy post on 2026-11-14 also says “Clap to start. Two claps and Jarvis is up, welcoming you home,” which fits the opening; that is their marketing copy, not an independent retest here.

Checked in the early hours of 2026-12-02 Asia/Taipei (GitHub API, the tree, and public pages):

The public code is [FatihMakes/Mark-LVII](https://github.com/FatihMakes/Mark-LVII). That day it had 2,421 stars, 979 forks, and 109 watchers; the repository was created on 2026-03-02, last pushed at 2026-11-11 16:25:15 UTC (2026-11-12 00:25:15 Asia/Taipei), HEAD 752ff618. Those stars are for the public Mark 57 snapshot, not for the unreleased Mark 59. The GitHub license API reports Other / NOASSERTION; the LICENSE file is titled “MARK 56 — JARVIS,” Copyright (c) 2026 FatihMakes, CC BY-NC 4.0 (commercial use is not permitted). The readme is `readme.md` (lowercase) and titles the project MARK LVII (57), a Gemini Live API voice assistant for Windows / macOS / Linux. The README directory listing includes `plugins/printer_control.py` with the note “3D printers, over MQTT,” plus other plugins, but the HEAD tree (121 files) has only `__init__.py` and `_template.py` under `plugins/` — `printer_control.py` and the other named plugin files are absent. This entry therefore does not treat the public tree as the build running in the video. The README roadmap line for LVIII+ lists future items, not a released Mark 58.

As of 2026-12-02, no public GitHub repository named Mark-LVIII, Mark-58, Mark58, jarvis, or Torvis was found (all 404). The YouTube channel [@FatihMakes](https://www.youtube.com/@FatihMakes) posted a 26-second Short, “[Printing models with holo desk](https://www.youtube.com/shorts/fNsCvpZM-gA),” a little earlier the same day (2026-11-22 14:49:47 UTC, about 83 seconds before the Instagram upload). The length and subject match; it is almost certainly the same clip. A later Short from 2026-11-24, “[Creating models with hand gesture and sending them to print with Jarvis](https://www.youtube.com/watch?v=RkKb_sSb3wc),” is a different video and is only a cross-reference. The channel has “Jarvis Mark 57 -- Installation and Torvis” (2026-11-11) and no public “Mark 58 Installation” video was found; the 2026-10-14 Short “It's raining heavy fr -- Torvis MK58” is an earlier, differently titled clip and is not treated as a Mark 58 release. The author said Mark 58 would go to GitHub and YouTube; that public release was not found as of the check date.

The paid page [joinfatihmakes.com](https://joinfatihmakes.com/) (HTTP 200 that day) is titled “FatihMakes Academy | Build Your Own AI Voice Assistant (Jarvis),” a paid membership from $14.99 a month (via Whop). The page claimed 13,188 members, listed a 3D-printer plugin among Torvis plugins, and was marked “Updated November 20, 2026.” An Academy post on 2026-11-14 says Mark 59 is out in the Academy as early access, and that Mark 58 is coming to GitHub and YouTube very soon. A 2026-10-28 post says Torvis 0.6.0 added Gesture Control and Holo Desk plugins (Academy products). Those are marketing pages and posts; this entry did not join the Academy and did not rerun the gesture or print flow.

SkillSpector static scan (2026-12-02 Taipei time, skillspector 2.12.0, `scan --no-llm --recursive`, commit 752ff618): no sub-skills were detected, so the scanner treated the whole desktop assistant as a single skill. 368 issues (16 HIGH, 315 MEDIUM, 37 LOW); risk score 100, severity CRITICAL, recommendation DO_NOT_INSTALL, max_issue_severity HIGH; coverage 95.4% (103 of 108 components fully inspected, 5 partial, status partial). These are pattern hits; DO_NOT_INSTALL is not proof of malware, and scanning a whole app as a skill also inflates the score on ordinary system-control code. Spot checks of several HIGH findings: the `rm -rf ~` hit in `core/cloud.py` is actually `rm -rf ~/jarvis-src` in a remote install command (that folder only); `shell=True` in `actions/open_app.py` and `core/outcome.py` appears in comments about a previous bug the authors say they fixed, not in the current launch line; `GetAsyncKeyState` in `core/hotkey.py` is documented Windows push-to-talk polling, not treated here as a keylogger. This repository is not a Claude skill package.

See also SEQ 0041 (Apex’s JARVIS-style concept UI; a similar theme, not the same project — do not merge). Interactive recreation: [fatihmakes-gesture-print](https://wiki.singularityengine.dev/demos/fatihmakes-gesture-print/) (fact cards comparing the clip, public Mark 57, and the paid Academy; the page does not install anything or talk to a printer). Audio: spoken dialogue and music (loudness range about 10.1 LU); the track is unlabeled. GIF: eight keyframes from about 1.8, 3.5, 14.5, 17.2, 19.2, 22.2, 24.4, and 25.0 s — the J.A.R.V.I.S boot and “home,” “Activate,” the Holo Desk gesture UI, “I got that” with the model card, “Understood sir,” “capable hands,” and the closing “4 hours” / “20 minutes” typography; the top shelf is cropped and the papers on the shelf are not shown in close-up ([v104-fatihmakes-gesture-print.gif](https://wiki.singularityengine.dev/assets/gifs/v104-fatihmakes-gesture-print.gif)).

![After a clap, hand gestures send a model to a 3D printer; closing typography estimates about 4 hours 20 minutes](../../assets/gifs/v104-fatihmakes-gesture-print.gif)

### 0167　⚠️ [Nick Saraev: Magnitude runs large AI models on a normal PC (open-source inference engine; comment “LOCAL” for the link)](https://github.com/magnitudedev/magnitude) ⚠️

A Nick Saraev reel of about 41 seconds introducing Magnitude, an open-source inference engine. It splits a model across the graphics card, RAM, and SSD and loads only the experts that are needed, so large MoE models can run on an everyday computer, and it connects to coding agents such as Claude Code, Codex, and Cline in one click. The caption opens by asking viewers to comment “LOCAL” to get this free tool, so this is gated bait. The GitHub repo and the official site can be opened directly. The mechanism is close to SEQ 0085, Edge0 (streaming expert weights from SSD), but it is a different project, so the two are not merged. Source: Video 123.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · visual explainer · mid credibility (the repo, Apache-2.0, the ~5% experts, and one-click agent connection match the official site and README; “35B on 16 GB RAM” and no lag were not tested) | 16,374 (2026-12-11; 10,455 on screen) | ⚠️ [Video 123](https://www.facebook.com/reel/1166808946278895) ⚠️ |

Nick Saraev uploaded this vertical Facebook video of about 41.3 seconds (1080×1920, 30 fps, AV1; info.json timestamp 1796918580, which is 2026-12-10 16:03:00 UTC and 2026-12-11 00:03:00 Asia/Taipei; upload_date 20261210). Brian sent the [share link](https://www.facebook.com/share/r/1JmW8FDcZM/) in chat, not through LINE. It resolves to video id 1166808946278895, [this reel](https://www.facebook.com/reel/1166808946278895). There is a voiceover (integrated loudness −14.3 LUFS, LRA 1.8 LU, true peak −0.6 dBFS); the track is not named, and no verbatim transcript was made.

The caption opens: “Comment “LOCAL” to get this free tool to run Big AI models on your normal PC.” The end card also shows “comment” over “Local”. That is comment-keyword bait, so this entry is marked ⚠️. The public sources can be opened directly: [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) and [magnitude.dev](https://magnitude.dev).

The caption says you no longer need an expensive computer to run big AI models, because you can now run 35 billion parameter models like Qwen on a normal laptop with 16 GB of RAM; parameters are the numbers a model learned during training, so more parameters usually means a smarter model; it all goes through a free and open source tool called Magnitude, which has already crossed 9,000 stars on GitHub; these models are made of lots of small AI experts, and only a few of them work at any one time; Magnitude spreads the model across your RAM, graphics card and storage, and only pulls in the right expert when it needs it, so a big model runs on your PC without lagging; and with just one click you can connect it to Claude Code, so your coding agent runs on your own model, 100% free.

On screen: an opening card reads “You Can Run AI Models” over an NVIDIA H100 GPU labeled $0; Qwen, DeepSeek, Gemma, and Nemotron are listed, each marked Free. The Magnitude interface is loading Qwen3.6 35B-A3B (“Loading model · 19%”), and an “Available to download” list shows Qwen3.6 27B (Best Quality), Gemma 4 26B-A4B (Fastest), and Gemma 4 12B (Lightweight). The GitHub page shows magnitude.dev, Apache-2.0 license, 10.5k stars, and 779 forks. The large star counter animates from 4,821 to 10,455 with a “Crossed 9,000” badge. A memory-tier diagram reads “Graphics card · the most used parts”. An expert diagram reads “5% of the model, per word”. A device recommendation screen shows Gemma 4 26B-A4B (Q4 QAT) with 100K CONTEXT and a radar chart: INTELLIGENCE 26%, ACCURACY High (Q4), SPEED ~66–88 tok/s, MEMORY Light (17.8 GB), SPECULATION None; the first recommended model is Gemma 4 26B-A4B (Q4 QAT), and items 3 to 6 are different quantizations of Qwen3.6 35B-A3B. The MAGNITUDE SETUP screen, step three “Select harness”, lists Magnitude Harness, Pi, OpenCode, Hermes, Codex, Claude Code, Oh My Pi, and Cline (all Installed) plus OpenClaw (Not installed). Later, Claude Code, Codex, and Cline icons connect to Magnitude.

Checked on 2026-12-11, Taipei time (GitHub API, README, and magnitude.dev/models):

- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) exists and is not archived: Apache-2.0, 16,374 stars, 1,377 forks; created 2026-06-12, last push 2026-12-10 23:03:32 UTC (2026-12-11 07:03:32 Asia/Taipei). Both the GitHub description and the README say it is an open-source inference engine that spreads models across GPU, RAM, and SSD so they run on everyday Macs and PCs. Free and open source: matches.

- Stars: the caption’s “already crossed 9,000” and the on-screen “Crossed 9,000” are true against today’s 16,374, but out of date. The large on-screen numbers 4,821 and 10,455 are frames of the star-counter animation, and the sidebar on the same screen reads 10.5k stars. This entry uses 16,374 as of 2026-12-11.

- ~5% experts: the README says most large open models today are ultra-sparse MoEs, split into hundreds of experts, and only ~5% activate for each token; GPU VRAM holds the shared layers and most-used experts, system RAM holds the next tier, and the NVMe SSD holds the rest, with upcoming experts predicted and prefetched. This matches the on-screen “5% of the model, per word”. It is the project’s own description and was not measured here.

- One click to Claude Code: the README says one click connects Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, and Cline, and anything else works through the OpenAI-compatible API. This matches the on-screen setup list (which also lists Magnitude Harness). No connection was tested here.

- 35B on 16 GB RAM: the screen has a “16 GB of RAM” card and shows Qwen3.6 35B-A3B loading. The official models page lists Qwen3.6 35B-A3B as 35B · 3B active, from 13.9 GB, and Qwen4 35B-A3B from 29.4 GB. The README says VRAM needs to fit at least the active experts; beyond that, the more experts cached in VRAM and RAM the faster it runs, and a faster NVMe SSD (like PCIe 5.0) speeds up anything that spills to disk. The on-screen device recommendation card reads “MEMORY Light (17.8 GB)” and ranks Gemma 4 26B-A4B first, not the 35B Qwen. No official sentence saying a 16 GB RAM laptop runs a 35B model was found. So this is a caption claim, and it was not tested on a 16 GB machine for this entry.

- No lag: a caption claim, not tested. Streaming from SSD is generally slower than keeping everything in memory, and actual speed depends on hardware and model.

- 100% free: the README says Magnitude is 100% free and open source under Apache 2.0, with no token costs, API keys, or internet connection needed once a model is downloaded. This matches the license and the official statement.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-11, Taipei time), run only on the skill file inside the repo, `packages/harness-connections/src/magnitude-skill.md` (2,701 bytes): score 0, LOW, SAFE; 0 issues; coverage 100% (2/2, complete). The whole repo has 6,429 files and is inference-engine code, not a skill package, so it was not scanned in full. This is a rule and pattern scan, not a security guarantee.

See also SEQ 0085 (Edge0: running 35B MoE models on phones and laptops by streaming expert weights from SSD; a similar theme, not the same project — do not merge). Interactive recreation: [magnitude-local-inference-facts](https://wiki.singularityengine.dev/demos/magnitude-local-inference-facts/) (a fact card; it does not comment, download, or install anything). GIF: loading Qwen3.6 35B-A3B at about 5 seconds, the 10,455 star card with “Crossed 9,000” at about 14 seconds, “5% of the model, per word” at about 25 seconds, and Claude Code / Codex / Cline connected to Magnitude at about 37 seconds; the end-card “comment Local” bait is omitted. Token usage: 未提供.

![Loading Qwen3.6 35B-A3B, the star card, the 5% expert diagram, and coding agents connected to Magnitude](../../assets/gifs/v112-magnitude-local-inference.gif)

### 0171　⚠️ [David Ooi: Magnitude runs a 66 GB model on a 24 GB graphics card (open-source inference engine; comment “RUN” for the link and hardware list)](https://github.com/magnitudedev/magnitude) ⚠️

A Chinese-language reel of about 40.7 seconds from David Ooi, with the presenter on camera and bilingual Chinese/English subtitles, about the open-source inference engine Magnitude. A 24 GB graphics card runs a 66 GB model by putting the most-used parts on the GPU, the next tier in RAM, and the rest on the SSD, because big models are now often built from hundreds of small experts and each word uses only a few. The video cites a The Neuron article and Magnitude’s own measurements, and warns that these are “their own numbers”. The caption and the end of the video say to comment “RUN” for the link and the hardware needed, which is gated bait; the GitHub repo and the original The Neuron article are public and can be opened directly. The same tool also appears in SEQ 0167 (Nick Saraev), with a different source and a different presentation, so they are not merged.

| Credibility | Stars | Source |
| --- | --- | --- |
| ⚠️ gated bait · presenter plus a cited article · mid-high credibility (the repo, Apache-2.0, and the 66 GB / 41 tok/s figures match the The Neuron article point by point; the speed is the vendor’s own measurement and was not tested) | 17,328 (2026-12-11) | ⚠️ [Video 127](https://www.facebook.com/reel/1895563678374223) ⚠️ |

David Ooi uploaded this vertical Facebook video of about 40.7 seconds (1080×1920; info.json timestamp 1796977794, which is 2026-12-11 08:29:54 UTC and 2026-12-11 16:29:54 Asia/Taipei; upload_date 20261211; about 3,164 views when fetched). Brian sent [this reel](https://www.facebook.com/reel/1895563678374223) in chat, not through LINE. It has narration (integrated loudness −14.1 LUFS). The content below comes from the on-screen bilingual subtitles; no verbatim transcript was made (the box has no speech-recognition tool), so this is the gist of the subtitles, not a transcript.

Caption: 显卡只有 24GB，也能跑 66GB 的 AI 模型 🖥️ Magnitude（免费开源）; 链接 + 要什么硬体：留言「RUN」📩; 来源：GitHub magnitudedev/magnitude · The Neuron（2026-11-25）; hashtags #AI #本地AI #显卡. In English: “A graphics card with only 24 GB can run a 66 GB AI model, Magnitude (free and open source). For the link and the hardware you need, comment RUN. Source: GitHub magnitudedev/magnitude and The Neuron (2026-11-25).”

Gist of the subtitles, in order:

- Your graphics card has only 24 GB, but you want to run a 66 GB AI model. That used to be impossible; now it works. This free, open-source tool is called Magnitude.
- The most-used parts go on the GPU, the next most-used go in RAM, and the rest sits on the SSD.
- Why does this work? Many big models are now “teams of experts”: hundreds of small experts, and each word uses only a few of them, so the GPU only has to hold the ones called most often and you do not need the whole model on the GPU.
- Citing The Neuron: running the 66 GB Qwen model also gives some number of tokens per second (the subtitle reads “also … per second”; the figure itself, 41, is shown in the article screenshot).
- But note: these are their own numbers, only the output speed, and they leave out the time the model takes to read your input. For the link and the hardware you need, comment RUN.

On screen: the opening is an illustration card comparing a graphics card with a model size. Then the GitHub About panel for magnitudedev/magnitude (“Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.”, Apache-2.0 license). A README card titled “How does it run models bigger than my memory?” (ultra-sparse MoEs, hundreds of experts, about 5% active). A The Neuron screenshot (Nov 25, 2026) highlighting “A 66 GB AI model has no business fitting on a graphics card with 24 GB of memory… 2-bit version of Qwen 3.8 Flash Next… 41 tokens per second on an RTX 3090 with 64 GB of system RAM and a PCIe 4.0 SSD”. A GeForce RTX 3060 product clip. A second article screenshot showing that the decode figures are Magnitude’s own, with a 64K context and speculative decoding, and “You’ll still wait while the model processes your input”. The video ends with the presenter on camera and a “comment RUN” subtitle; there is no separate promo poster.

Checked on 2026-12-11, Taipei time (the original The Neuron article, the GitHub API and README, and Tom Greenwald’s X post; nothing was run on our own hardware):

- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) exists, is not archived, is Apache-2.0, and has 17,328 stars and 1,480 forks; last push 2026-12-11 07:40:03 UTC (2026-12-11 15:40:03 Asia/Taipei). Free and open source: matches. (The 16,374 stars in SEQ 0167 was an earlier number.)
- “A 66 GB model on a 24 GB card”: [The Neuron (Corey Noles, 2026-11-25)](https://www.theneuron.ai/news/magnitude-uses-your-ssd-to-run-ai-models-bigger-than-your-memory/) says Magnitude reports a 2-bit Qwen 3.8 Flash Next (66 GB) at 41 tokens per second on a 24 GB RTX 3090 with 64 GB of system RAM and a PCIe 4.0 SSD. This matches the video point by point, but it is Magnitude’s self-reported number; The Neuron says it had not tested it yet. We did not test it either.
- “Most-used on the GPU, next in RAM, the rest on the SSD”: both The Neuron and the repo README describe it that way (GPU VRAM holds the shared layers and the most-used experts, system RAM the next tier, an NVMe SSD the rest, with prefetching). Matches.
- “Hundreds of experts, each word uses a few”: the README says about 5% of experts are active; The Neuron says Qwen 3.8 Flash Next uses 10 of 512 routed experts per token. Matches.
- The caveat “their own numbers, output speed only”: The Neuron says these are decode figures measured with a 64K context and speculative decoding, and that waiting for the model to read the input is not included. The video’s warning is accurate.
- The number has since been updated by the vendor: on 2026-11-27 Magnitude’s Tom Greenwald [posted on X](https://x.com/tomgreenwald/status/2126387304541339827) that Qwen 3.8 Flash Next (2-bit) on an RTX 3090 with 64 GB of RAM went from 41 to 54 tok/s (+31%). The 41 in the video is the older 25 November number.
- Hardware requirements: a 24 GB card alone cannot hold a 66 GB model; it relies on 64 GB of system RAM and an SSD. The subtitles mention RAM and the SSD, but the full hardware list is held back behind the “RUN” comment. The public information is in The Neuron (RTX 3090, 64 GB RAM, PCIe 4.0 SSD) and the repo README.
- Smooth, everyday use: the video does not say so directly, and The Neuron notes that the wait for the first word is a separate question. Not tested here.
- What the “RUN” reply contains: the caption and subtitles say a link and a hardware list will be sent. We did not comment and did not receive it. The public sources can be opened directly without commenting.

SkillSpector 2.12.0, `scan --no-llm` (2026-12-11 Taipei time; repo commit 4df9fb6): only the skill file inside the repo, `packages/harness-connections/src/magnitude-skill.md` (2,701 bytes), was scanned: score 0, LOW, SAFE; 0 issues; 100% coverage. The whole repo is inference-engine code, not a skill package, so it was not scanned in full. This is a rule and pattern scan, not a security guarantee.

Related but different entries: SEQ 0167 (Nick Saraev on the same tool, comment “LOCAL”, a different presentation and footage) and SEQ 0085 (Edge0, SSD-streamed expert weights, a different project). The sources differ, so they are not merged.

Interactive recreation: [magnitude-66gb-claims-check](https://wiki.singularityengine.dev/demos/magnitude-66gb-claims-check/) (a fact card listing the video’s claims and their verification status; it downloads no model and posts no comment). GIF: about 7 s the GitHub About panel, about 17 s “How does it run models bigger than my memory”, about 29 s The Neuron’s 66 GB / 41-token report, and about 36 s the caveat on the decode figure; the closing “comment RUN” subtitle was skipped. Token usage was not provided.

![The GitHub About panel, the README expert card, The Neuron’s 66 GB report, and the decode caveat](../../assets/gifs/v116-david-ooi-magnitude-66gb.gif)

### 0211　[IEEE Computer Society PSUT Student Chapter: three steps of autonomous drone flight — mapping, A* path planning and AI landing](https://www.facebook.com/reel/2184491508840668/)

A 35-second vertical Facebook animation from IEEE Computer Society PSUT Student Chapter opens with a drone crashing into an obstacle, then shows how a drone builds a map, plans and replans a path with A*, and uses AI to find and land on a moving landing pad. The video also promotes Day 3 of Drones Week at PSUT.

| Credibility | Stars | Source |
| --- | --- | --- |
| Concept animation · event promotion · medium credibility (depth mapping, A* path planning and precision landing are described in public documentation; the footage is an animation showing simplified illustrative code, and no actual implementation was provided) | Not applicable (event promotional animation; the publisher provided no public code repository) | [Video 167](https://www.facebook.com/reel/2184491508840668/) |

A 35-second vertical Facebook video, [Video 167](https://www.facebook.com/reel/2184491508840668/) (1080×1920, 30 fps, AV1), uploaded by IEEE Computer Society PSUT Student Chapter on 2026-12-30 at 22:34 Taipei time. Brian sent https://www.facebook.com/reel/2184491508840668 directly in chat on 2027-01-02.

The post begins with “No pilot. No code. You saw how that ends.” and then describes three steps for letting code be the pilot, followed by event information. Speech transcription did not detect identifiable narration, so this entry is based on the on-screen text and the post caption.

On screen:

- About 0–3 s: the video opens with “No pilot. No code.” as a drone crashes into an upright board and falls to the ground.
- About 3–9 s: the first step, mapping. Lines extend from the drone’s camera to surrounding cardboard boxes, while the upper panel shows a depth image and a gradually forming grid map.
- About 9–14 s: the second step, path planning. The map shows a route around obstacles, and the drone follows it.
- About 14–18 s: the route is blocked, and the drone plans another path.
- About 18–25 s: the third step uses AI. The camera view marks a landing pad labeled H, and the drone follows the moving pad.
- About 25–28 s: the drone descends and lands on the pad.
- About 28–35 s: the ending is a poster for Day 3 of Drones Week, “Coding, Control & AI”.

**The three steps and illustrative code in the video**

The code at the top of the screen is labeled `day3.cpp` and is transcribed below in the order shown. It is simplified illustrative code and cannot be run directly. The video provides no prompts.

1. **Mapping**: The camera measures distance and builds a map.

```cpp
// 1. mapping
depth = camera.depth();
map.add(depth);
```

2. **Path planning**: A* finds the way; if the path is blocked, it plans again.

```cpp
// 2. path planning
path = astar(map, start, goal);
fly.along(path);
if (blocked) replan();
```

3. **AI**: The drone finds the landing pad, follows it and lands on it.

```cpp
// 3. AI
pad = model.find(camera);
fly.follow(pad);
fly.land(pad);
```

**The four topics advertised for the event**

The post and closing poster state that the event is held by IEEE Computer Society and IEEE AESS at PSUT on Tuesday, January 5, 2:00–6:00 PM, in Room 307, PSUT. The post does not specify a time zone. The topics are:

1. **`Flight controllers`**
2. **`Embedded programming`**
3. **`PID implementation`**
4. **`AI for drones`**

Verification (2027-01-02 Taipei time):

| Claim | Result | Details |
| --- | --- | --- |
| The video shows mapping, path planning and AI landing in order | matches video | The three sections of the [original video](https://www.facebook.com/reel/2184491508840668/) match the post caption. The footage is a computer animation. The distances, checked-cell counts and detection confidence values of 0.96 to 0.98 shown on screen are values displayed in the animation, not data from an actual flight test. |
| Depth cameras can be used to build maps of the environment | verified | The [official RTAB-Map website](https://introlab.github.io/rtabmap/) describes a system for real-time localization and mapping using RGB-D or stereo cameras, or lidar. This shows that the technique is feasible; it does not mean the video uses RTAB-Map. |
| A* can find paths on a map | verified | [Red Blob Games’ introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html) explains that A* combines the actual distance traveled from the start with an estimated distance to the goal to find a path. Replanning after a blockage in the video is an additional step; the screen shows only `if (blocked) replan();`. |
| AI finds a moving landing pad, follows it and lands on it | partially matches | The [PX4 precision landing documentation](https://docs.px4.io/main/en/advanced_features/precland) says multicopters can perform precision landings on stationary or moving targets, listing an IR sensor and beacon or an offboard positioning system as sources for the target. This supports the feasibility of landing on a moving target, but the video does not specify the AI model or training data. |
| PSUT will hold Day 3 of Drones Week on January 5 | author’s statement | The event time, location and topics are recorded only from the post and closing poster. No other public event page or registration URL was found. January 5, 2027 is indeed a Tuesday. |

Not marked ⚠️: the closing poster says “Register: link in bio”, directing viewers to the publisher’s profile link to register. It does not ask viewers to comment in exchange for material. The original video is directly viewable; for public technical information, see [RTAB-Map](https://introlab.github.io/rtabmap/), the [introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html) and [PX4 precision landing](https://docs.px4.io/main/en/advanced_features/precland).

SkillSpector: not run. The publisher provided no public repository; RTAB-Map and PX4 are cited only as technical references.

Neither this video nor an entry from this publisher was previously in the wiki, so this is a new entry.

Interactive recreation: [psut-autonomous-drone-three-steps-facts](https://wiki.singularityengine.dev/demos/psut-autonomous-drone-three-steps-facts/) (a fact card that filters the claims by verification result; it does not run the original system or download data). GIF: 9 frames at about 0.5, 2, 5, 8, 12, 15.5, 21, 24 and 26.5 seconds, showing the crash and the three autonomous flight steps; the closing event poster is omitted. Token usage not provided.

![IEEE Computer Society PSUT Student Chapter: three steps of autonomous drone flight — mapping, A* path planning and AI landing](../../assets/gifs/v154-psut-autonomous-drone-three-steps.gif)
