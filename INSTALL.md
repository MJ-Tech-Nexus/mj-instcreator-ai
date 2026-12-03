# Install

The easiest way: in Claude Code, Codex or OpenCode say `https://github.com/MJ-Tech-Nexus/mj-instcreator-ai` and `install skill`. Your agent follows [AGENTS.md](AGENTS.md).

## Manual

```sh
git clone https://github.com/MJ-Tech-Nexus/mj-instcreator-ai.git
```

Copy the folders you want from `skills/` (all `mj-*`, or a single one such as `skills/mj-seo`) into your host's skills folder:

| Host | User-wide | This project only |
| --- | --- | --- |
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| Codex | `~/.agents/skills` | `.agents/skills` |
| OpenCode | `~/.config/opencode/skills` | `.opencode/skills` |

macOS/Linux: `mkdir -p ~/.claude/skills && cp -R mj-instcreator-ai/skills/mj-* ~/.claude/skills/`

Windows PowerShell: `New-Item -ItemType Directory -Force $HOME\.claude\skills | Out-Null; Copy-Item -Recurse mj-instcreator-ai\skills\mj-* $HOME\.claude\skills\`

Restart the host (or start a new session) so it picks up the skills.

## Claude Code plugin

```text
/plugin marketplace add MJ-Tech-Nexus/mj-instcreator-ai
/plugin install mj-instcreator@mj-instcreator-marketplace
```

## Prerequisites

- Media skills: FFmpeg with FFprobe (`ffmpeg -version`). Windows: `winget install Gyan.FFmpeg`; macOS: `brew install ffmpeg`; Debian/Ubuntu: `sudo apt install ffmpeg`.
- Voice-over: your OS voices (Windows SAPI voices, macOS `say`, Linux `espeak-ng`) or your own recording.
- Text skills: nothing else.

## Update and remove

Update: `git pull`, then copy again. Remove: delete the `mj-*` folders from your skills folder.
