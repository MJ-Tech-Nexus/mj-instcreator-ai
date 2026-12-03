# Checks

Environment: `ffmpeg -version`, `ffprobe -version` (needed for media work only); voices (see Reel production); free disk space.
Media: `probe` recipe (codec h264/aac, size, frame rate, duration), `measure-loudness`, play the file; checksums for outputs.
Text: caption length and hashtag count against platform-limits.md; no invented metrics; evidence labels present;
no branding the user did not provide; approval hash matches the script that was rendered.
Report: pass/fail per check, with the failing value and the fix. Skipped checks are reported as skipped, never as passed.
