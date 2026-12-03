# Reel production with local tools (host-run)

Requires FFmpeg/FFprobe and a local voice. The host runs each step and checks the result; nothing is uploaded.

1. Inputs: an approved script (see Approval) split into narration lines; target length (any length up to Instagram's limits;
   over 3 minutes is not recommended to new audiences, see platform-limits.md); size 1080x1920 at 30 fps unless the user chose another 9:16 size.
2. Voice per line (choose a voice matching the script language and the user's preferred gender; list voices first):
   - Windows (PowerShell): `Add-Type -AssemblyName System.Speech; $s=New-Object System.Speech.Synthesis.SpeechSynthesizer; $s.GetInstalledVoices().VoiceInfo | Select Name,Culture,Gender`
     then `$s.SelectVoice('NAME'); $s.SetOutputToWaveFile("$PWD\line01.wav"); $s.Speak((Get-Content -Raw line01.txt)); $s.Dispose()`
   - macOS: `say -v '?'` to list; `say -v NAME -o line01.aiff -f line01.txt`
   - Linux: `espeak-ng --voices`; `espeak-ng -v LANG -f line01.txt -w line01.wav` (or Piper if the user installed it)
   - Or the user's own recording. Never clone or imitate a real person's voice.
3. Measure each line with ffprobe (format=duration). Scene length = line length + a short pause. If the total exceeds the
   target, shorten the script (and get fresh approval) rather than speeding speech beyond natural pace.
4. Render one `scene-card` per line with its measured length, then `concat` them; join the voice files the same way.
5. Subtitles: write an .srt whose cues start and end at the measured line boundaries (no guessing); burn with `subtitles` or upload separately.
6. `mux` video and narration; optionally `mix-music` with licensed music; then `loudness` (-14 LUFS).
7. Verify: `probe` shows h264 + aac, the chosen size and frame rate, and duration within 0.1 s of the plan;
   `measure-loudness` near -14 LUFS with true peak <= -1 dBTP (single-pass loudnorm on short clips can land 1-2 LU low:
   if so, run `loudness` once more on the result, as a new file); play it back. Write SHA-256 checksums of every output.
8. Cover: `thumbnail` at a strong frame. Then hand over to mj-publish.

Approval: before rendering, show the final script and its SHA-256, and ask the user to approve it themselves, e.g. by creating
`approval.txt` containing that hash (Claude Code users can type `! sha256sum script.md > approval.txt`). Verify the hash matches.
Never create or edit the approval yourself; any script change needs a new approval.
