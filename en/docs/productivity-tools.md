# Productivity and open-source tools

[中文](../../docs/productivity-tools.md) | English

[Home](../index.md)

Useful tools that are not themselves AI: file conversion, desktop efficiency, small open-source utilities

### [Filee: a local tool that converts a file when you drag it](https://github.com/KnifeLemon/Filee)

Hold a key, drag a file, and pick the output format next to the cursor

![Filee: a local tool that converts a file when you drag it GitHub preview](https://opengraph.githubassets.com/1/KnifeLemon/Filee)

| Credibility | Stars | Source |
| --- | --- | --- |
| — | 19.0k | [Video 20](https://www.facebook.com/reel/1143388538027657) |

KnifeLemon's free open-source converter: hold Ctrl (Option on macOS), drag a file, and a ring menu of only the formats that apply pops up by the cursor. Drop it and the file is converted next to the original. It covers images, PDF, Word, Excel, PowerPoint, HWP, audio and video, ebooks, and archives. It does not need Office or LibreOffice, and it stays offline and does not upload. Windows 10/11, Linux x64/ARM64; macOS is a preview. MIT. The README says 270 formats and the repo blurb says 263. Latest release v2.2.0 (2026-10-28); installer downloads over time are about 552,000. It is not an AI tool. The video (DevPik) is an AI voiceover plus a polished mockup of a scrolling README, with no live demo. Music: light royalty-free synth-pop.

### 0157　AI Post: Concat, an open-source video editor (local captions / background removal / TTS and MCP; the latest installer has no iOS build)

AI Post’s fact-check explainer on Concat, an open-source video editor: free, no sign-in, no watermark, with captions, background removal, text-to-speech, and a built-in MCP server. Official release v0.2.13 no longer ships an iOS or iPadOS installer; 0.2.12 was the last one. The licence is AGPL-3.0-or-later; a separate commercial licence is required to ship a closed-source product. Source: Video 113.

| Credibility | Stars | Source |
| --- | --- | --- |
| Fact-check explainer | 23,540 | [Video 113](https://www.facebook.com/reel/1696357232275399) |

An about 37.4-second vertical Facebook Reel from AI Post (AI郵報; 1080×1920, 30 fps; the info.json timestamp is 1796029229, i.e. 2026-11-30 09:00:29 UTC, 2026-11-30 17:00:29 Asia/Taipei; the upload_date field is 20261130). Brian sent https://www.facebook.com/reel/1696357232275399 in chat at 2026-11-30 22:02 Asia/Taipei, not via LINE, with no note. The video is a fact-check explainer: it records the public GitHub project page for Concat and overlays typography cards and captions. It is not a recording of the author editing, and no private IP or local path appears. On-screen notes say the footage is the GitHub Concat project page and the voiceover is AI-generated; the typography cards also say the motion is illustrative. The closing card asks people to follow AI Post for a daily AI news brief. It does not promise a link or a file in exchange for a comment, so it is not tagged as gated bait.

Checked on 2026-11-30, Taipei time, against the GitHub API and the source files: the official repo is [jub0t/Concat](https://github.com/jub0t/Concat), the site is [concatapp.com](https://concatapp.com), and the licence is AGPL-3.0-or-later. [LICENSING.md](https://github.com/jub0t/Concat/blob/main/LICENSING.md) also offers a commercial licence for anyone who cannot or will not meet the AGPL, for example to ship Concat inside a closed-source product. That day the repo had 23,540 stars and 2,898 forks; it was created on 2026-08-25, last pushed at 2026-11-30 10:58 UTC (18:58 Asia/Taipei), HEAD 21b76dfa. The caption’s “23,000 GitHub stars” matches that count as a rounding.

The latest release is [v0.2.13](https://github.com/jub0t/Concat/releases/tag/v0.2.13) (2026-11-27 09:10 UTC). Its assets cover macOS, Windows, Linux, and Android; there is no iOS or iPadOS `.ipa`. The release notes say, in the original, “iOS and iPadOS: there is no build from this version on. 0.2.12 remains the last one.” Releases 0.2.10 through 0.2.12 did include `Concat-*-ios-arm64.ipa`. The current README says Concat is a free, open-source video editor for macOS, Windows, Linux and Android, and that there are no watermarks, no account, and no paywall; it also lists local auto-captions, background removal, text-to-speech and voice cloning, export up to 4K 60 at 10-bit, and a built-in MCP server (`concat --mcp`) plus JSON-RPC. “No watermark, no account, no subscription,” “up to 4K,” and “it all runs on your computer” are official README wording. This entry did not re-test them by installing the app.

[docs/MCP.md](https://github.com/jub0t/Concat/blob/main/docs/MCP.md) says the agent edits projects of its own and does not edit the project that is open in the window. Live mode is still planned in issue [#337](https://github.com/jub0t/Concat/issues/337). The video shortens this to “an AI agent can operate it and cut directly,” which is directionally right and less precise than the docs. The structured data on concatapp.com still lists iOS in `operatingSystem`, which no longer matches the latest installer or the current README. The GitHub page recorded in the video still shows a Version 0.2.12 badge, a Downloads 937k badge, and a Chinese README that still listed iOS. This entry did not re-verify the all-time download total, and it does not treat the “CI failing” badge from that recording as a current conclusion. A separate check the same day found the latest `ci.yml` run on `main` concluded as failure ([run 46404968825](https://github.com/jub0t/Concat/actions/runs/46404968825)); that is a snapshot, not proof of a vulnerability.

“A viral Chinese post said you can install it on iOS” is the video’s characterisation of a second-hand post; this entry did not independently find that post. “Paid editing features are being caught up with by open source” and “cutting video will more and more be like giving instructions” are the video’s opinions, not figures we can check. The Windows installer is not code-signed yet; see the official release notes and [CODE_SIGNING.md](https://github.com/jub0t/Concat/blob/main/CODE_SIGNING.md). Compare SEQ 0153 (the same uploader’s fact-check style, a different subject; do not merge).

SkillSpector static scan (2026-11-30, Taipei time; skillspector 2.12.0, `scan --no-llm`, commit 21b76dfa): the official agent skill in the repo is `.claude/skills/run-concat` (for building and launching the desktop app during development, not the end-user MCP editing package). Issues 0; risk score 0, severity LOW, recommendation SAFE, max_issue_severity NONE; coverage 100% (1 / 1 component, status complete_with_caveats: two SKILL.md path references point at files that exist at runtime or in the dev layout, and are not proof of a vulnerability). Pattern-only hits are not proof of a vulnerability.

Interactive recreation: [concat-editor-facts](https://wiki.singularityengine.dev/demos/concat-editor-facts/) (a walkthrough of the fact-check cards, not Concat itself; it will not install the app or connect to a local copy).

Music: a voiceover (the video labels it as AI-generated) and a continuous score (loudness range about 1.8 LU); the track is not named. GIF: about 16.0–22.5 s, typography cards from “Can you install it on iOS?” through “version 0.2 / AGPL / be careful with commercial use”; it omits the editor marketing screenshot on the GitHub page and the follow card at the end ([v102-concat-editor-facts.gif](https://wiki.singularityengine.dev/assets/gifs/v102-concat-editor-facts.gif)).

![Typography cards from “Can you install it on iOS?” through version 0.2 / AGPL](../../assets/gifs/v102-concat-editor-facts.gif)
