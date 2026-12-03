# Instructions for AI agents

This repository is **MJ InstCreator AI**: 32 skills for Instagram creators (Reels, carousels, captions, SEO, hashtags, FFmpeg editing, analytics, organic growth). It contains only skill files and their references. There is no runtime to install and nothing to compile.

## When the user asks to install

Requests such as "install skill", "install all skills", "install MJ InstCreator AI", "install the SEO skill", "update skills" or "uninstall skills" mean you should follow these steps. Show the exact commands and ask before changing anything.

1. **Get the files.** Clone to a stable folder, or update it if it exists:
   `git clone https://github.com/MJ-Tech-Nexus/mj-instcreator-ai.git ~/.mj-instcreator/src` (Windows: `%USERPROFILE%\.mj-instcreator\src`); update with `git -C <that folder> pull --ff-only`.
2. **Pick the skills folder for the host you are running in** (user-wide, or the project folder if the user prefers):

   | Host | User-wide | This project only |
   | --- | --- | --- |
   | Claude Code | `~/.claude/skills` | `.claude/skills` |
   | Codex | `~/.agents/skills` | `.agents/skills` |
   | OpenCode | `~/.config/opencode/skills` | `.opencode/skills` |

3. **Copy the skill folders** (`skills/mj-*`; for one skill copy just that folder, e.g. `skills/mj-seo`). Never overwrite an existing folder without asking: if `mj-seo` already exists there, ask whether to replace it.
   - macOS/Linux: `mkdir -p DEST && cp -R <src>/skills/mj-* DEST/`
   - Windows PowerShell: `New-Item -ItemType Directory -Force DEST | Out-Null; Copy-Item -Recurse <src>\skills\mj-* DEST\`
4. **Check prerequisites only for media work:** `ffmpeg -version` and `ffprobe -version`. If missing, tell the user how to install FFmpeg for their OS; do not install system software without permission. Text skills need nothing else.
5. **Verify:** list `DEST` and confirm each copied folder has a `SKILL.md`. Tell the user that new skills may appear only after restarting the host or starting a new session.
6. **Report** the installed skills and one example: "Use mj-creator to plan a 30-second Reel about <topic>."

Update: pull, then copy again (asking before replacing folders the user may have edited). Uninstall: delete only the `mj-*` folders you installed, after the user confirms.

Claude Code users can instead install the plugin: `/plugin marketplace add MJ-Tech-Nexus/mj-instcreator-ai`, then `/plugin install mj-instcreator@mj-instcreator-marketplace`.

## Limits to state honestly
- A URL alone cannot make a host install anything; you run these steps with the user's permission.
- Web chat products without local tools can use the skill text but cannot run FFmpeg.
- Each skill says whether it is **local-tools** (needs FFmpeg/FFprobe or OS voices) or **host-assisted** (your reasoning only). Do not claim more.

## Contributing
Edit `skills/<name>/SKILL.md`; keep each skill self-contained (its references live in its own `references/` folder). Keep `skills/index.json` in step.
