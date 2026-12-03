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
