# MJ InstCreator AI

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) ![skills: 32](https://img.shields.io/badge/skills-32-green.svg)

Skills for Instagram creators that run inside your AI coding host (Claude Code, Codex, OpenCode): research, hooks, scripts, captions, SEO, hashtags, Reels and carousels rendered locally with FFmpeg, editing, analytics of your own exports, and organic growth plans. No runtime to install, no account, nothing uploaded.

## Install

In Claude Code, Codex or OpenCode, open any folder and say:

```text
https://github.com/MJ-Tech-Nexus/mj-instcreator-ai
install skill
```

Your agent follows [AGENTS.md](AGENTS.md): it clones the repository, shows the commands and asks before copying the skills into your host's skills folder. Ask for one skill ("install the SEO skill") or all. Manual steps: [INSTALL.md](INSTALL.md).

Claude Code plugin:

```text
/plugin marketplace add MJ-Tech-Nexus/mj-instcreator-ai
/plugin install mj-instcreator@mj-instcreator-marketplace
```

Media skills need [FFmpeg](https://ffmpeg.org/download.html) (with FFprobe). Text skills need nothing else.

## Try it

```text
Use mj-creator to plan a 30-second Reel about saving money for students.
Write hashtags for my bakery reel.
Make my clip square, add my logo and background music.
Here is my Instagram export: what worked last month?
```

`mj-creator` routes each request to the few skills it needs and loads them one at a time.

## Skills

| Group | Skills |
| --- | --- |
| Entry | `mj-instcreator` (start here), `mj-creator` (orchestrator) |
| Intelligence | `mj-research`, `mj-trends`, `mj-algorithm`, `mj-audience`, `mj-competitor`, `mj-strategy`, `mj-calendar` |
| Writing | `mj-hook`, `mj-script`, `mj-caption`, `mj-keyword`, `mj-seo`, `mj-hashtag`, `mj-localize`, `mj-compliance` |
| Design | `mj-brand`, `mj-storyboard`, `mj-visual`, `mj-thumbnail` |
| Media | `mj-voice`, `mj-audio`, `mj-subtitle`, `mj-video`, `mj-editor`, `mj-carousel`, `mj-repurpose` |
| Growth | `mj-publish`, `mj-analytics`, `mj-growth`, `mj-tester` |

Each skill states its status: **local-tools** (your host runs FFmpeg/FFprobe or your OS voices from tested recipes) or **host-assisted** (your AI host's reasoning under the skill's rules).

## What it does and does not do

| Works | Notes |
| --- | --- |
| Reels from an approved script | Local voice (Windows, macOS, Linux voices or your recording), scene cards, measured subtitle timing, music, loudness, verified with FFprobe |
| Editing | 32 FFmpeg recipes, each executed on test media before release: trim, lossless cut, scene detection, crossfade, fades, speed, reframe, resize, rotate, colour, text, logo, picture-in-picture, green screen, subtitles, music, loudness, denoise, silence detection, audio extraction, frames, covers, compression |
| Instagram guidance | Dated official statements with sources, conflicts and unknowns; platform limits marked official, reported (unverified) or policy |
| SEO and hashtags | Intent, clusters, placement, profile checks, adaptive hashtag count; no invented volumes |
| Analytics | Your own export: rates, medians, baselines, timing, hashtags, experiments; findings labelled measured, official or heuristic |
| Publishing | Upload-ready package for manual posting; the official Content Publishing API is documented but not tested by this project |

Not included: search volumes or live trending hashtags (Instagram does not publish them), automatic transcription, AI background removal, AI image or video generation, voice cloning, automatic posting.

The 5-hashtag cap comes from secondary reports and is unverified; skills treat it as a cautious default you can change.

## Your content stays yours

Built-in guidance is unbranded: your name, handle or logo appear only when you provide them. Skills never post without your explicit request, never approve scripts for you, and never add anyone else's tags or branding.

## Licence

MIT License, Copyright (c) 2026 Manikandan J - PowerofMJ. See [LICENSE](LICENSE). Earlier versions published here remain available under the licences they were released with (Apache-2.0 up to 0.3.0rc1).
