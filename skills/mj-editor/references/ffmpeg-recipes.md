# FFmpeg recipes (each one executed on test media before release)

Rules: never overwrite (`-n`); write to a new file; keep inputs unchanged; verify every output with the `probe` recipe; replace IN, IN2, OUT, LOGO, BG, MUSIC with real paths. For text, put the words in a UTF-8 file (TEXT) and copy a .ttf you are licensed to use into the working folder (FONT) - this avoids quoting and path-escaping problems on Windows. Keep SUBS (.srt) in the working folder too. Numbers shown are examples: change them to fit the request.

## probe
Inspect any media (codec, size, frame rate, duration)

```sh
ffprobe -v error -show_entries stream=codec_type,codec_name,width,height,r_frame_rate,sample_rate,channels:format=duration -of json IN
```

## trim
Trim with re-encode (frame-accurate): START seconds, LEN seconds

```sh
ffmpeg -n -ss 1 -i IN -t 2 -c:v libx264 -pix_fmt yuv420p -c:a aac OUT
```

## cut-copy
Lossless fast cut (cuts on keyframes)

```sh
ffmpeg -n -ss 1 -i IN -t 2 -c copy OUT
```

## detect-scenes
Find scene cuts (read pts_time values from the log; 0.3 = sensitivity)

```sh
ffmpeg -hide_banner -i IN -vf "select=gt(scene\,0.3),showinfo" -an -f null -
```

## crossfade
Join two clips with a 0.5 s crossfade (offset = first clip length - 0.5)

```sh
ffmpeg -n -i IN -i IN2 -filter_complex "[0:v][1:v]xfade=transition=fade:duration=0.5:offset=3.5,format=yuv420p[v];[0:a][1:a]acrossfade=d=0.5[a]" -map "[v]" -map "[a]" -c:v libx264 -c:a aac OUT
```

## concat
Join same-format clips without re-encoding (list.txt lines: file 'a.mp4')

```sh
ffmpeg -n -f concat -safe 0 -i list.txt -c copy OUT
```

## fade
Fade video and audio in and out (st = length - 0.5)

```sh
ffmpeg -n -i IN -vf "fade=t=in:st=0:d=0.5,fade=t=out:st=3.5:d=0.5" -af "afade=t=in:d=0.5,afade=t=out:st=3.5:d=0.5" -c:v libx264 -pix_fmt yuv420p -c:a aac OUT
```

## speed
Change speed (1.5x here; atempo accepts 0.5-2.0 per stage)

```sh
ffmpeg -n -i IN -filter_complex "[0:v]setpts=PTS/1.5[v];[0:a]atempo=1.5[a]" -map "[v]" -map "[a]" -c:v libx264 -c:a aac OUT
```

## reframe-fit
Reframe to 9:16 keeping everything (pads)

```sh
ffmpeg -n -i IN -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:color=black,setsar=1" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## reframe-fill
Reframe to 9:16 filling the frame (crops the centre); use 1080:1080 or 1080:1350 for 1:1 or 4:5

```sh
ffmpeg -n -i IN -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## resize
Resize keeping aspect (720 wide)

```sh
ffmpeg -n -i IN -vf "scale=720:-2" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## rotate
Rotate 90 degrees clockwise (transpose=2 for counter-clockwise)

```sh
ffmpeg -n -i IN -vf "transpose=1" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## color
Colour correction: brightness, contrast, saturation, gamma

```sh
ffmpeg -n -i IN -vf "eq=brightness=0.03:contrast=1.08:saturation=1.12:gamma=1.0" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## text
Timed on-screen text from a file (TEXT) with a font file in the working folder (FONT)

```sh
ffmpeg -n -i IN -vf "drawtext=fontfile=FONT:textfile=TEXT:expansion=none:fontsize=64:fontcolor=white:box=1:boxcolor=black@0.55:boxborderw=24:x=(w-text_w)/2:y=h*0.72:enable=between(t\,0.5\,3)" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## logo
Logo or watermark image in the top-right corner

```sh
ffmpeg -n -i IN -i LOGO -filter_complex "[1:v]scale=160:-1[l];[0:v][l]overlay=W-w-40:40" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## pip
Picture-in-picture: IN2 at a third of the width, bottom-right

```sh
ffmpeg -n -i IN -i IN2 -filter_complex "[1:v]scale=iw/3:-2[p];[0:v][p]overlay=W-w-40:H-h-40:shortest=1" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## green-screen
Replace a green background (IN) with BG

```sh
ffmpeg -n -i IN -i BG -filter_complex "[1:v][0:v]scale2ref[bg][fg];[fg]chromakey=0x00FF00:0.15:0.05[k];[bg][k]overlay=shortest=1,format=yuv420p" -c:v libx264 -c:a copy OUT
```

## subtitles
Burn an .srt into the video (keep SUBS in the working folder to avoid path escaping)

```sh
ffmpeg -n -i IN -vf "subtitles=SUBS:force_style='Fontsize=14,Outline=2,MarginV=60'" -c:v libx264 -pix_fmt yuv420p -c:a copy OUT
```

## replace-audio
Replace the soundtrack with MUSIC (or a voice recording)

```sh
ffmpeg -n -i IN -i MUSIC -map 0:v -map 1:a -c:v copy -c:a aac -shortest OUT
```

## mix-music
Mix music under the existing voice at 15 % volume

```sh
ffmpeg -n -i IN -i MUSIC -filter_complex "[1:a]volume=0.15[m];[0:a][m]amix=inputs=2:duration=first:normalize=0[a]" -map 0:v -map "[a]" -c:v copy -c:a aac OUT
```

## loudness
Normalise loudness for mobile (-14 LUFS, -1.5 dBTP)

```sh
ffmpeg -n -i IN -af "loudnorm=I=-14:TP=-1.5:LRA=11" -c:v copy -c:a aac -ar 48000 OUT
```

## measure-loudness
Measure integrated loudness and true peak (read the Summary block)

```sh
ffmpeg -hide_banner -i IN -af ebur128=peak=true -f null -
```

## denoise
Reduce steady background noise in the audio

```sh
ffmpeg -n -i IN -af "afftdn=nf=-25" -c:v copy -c:a aac OUT
```

## detect-silence
Find pauses (for cutting dead air; then trim or cut-copy around them)

```sh
ffmpeg -hide_banner -i IN -af silencedetect=noise=-35dB:d=0.4 -f null -
```

## extract-audio
Extract the audio track

```sh
ffmpeg -n -i IN -vn -c:a aac -b:a 160k OUT
```

## frames
Export one frame per second as JPEG (OUT is a pattern)

```sh
ffmpeg -n -i IN -vf fps=1 -q:v 3 OUT
```

## thumbnail
Cover image from the frame at 1 s

```sh
ffmpeg -n -ss 1 -i IN -frames:v 1 -q:v 2 OUT
```

## compress
Smaller file for upload (raise crf for smaller, lower for better)

```sh
ffmpeg -n -i IN -c:v libx264 -crf 26 -preset medium -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart OUT
```

## convert
Convert container/format (e.g. MOV to MP4)

```sh
ffmpeg -n -i IN -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart OUT
```

## slide
Render a carousel slide (1080x1350) from text with a font file

```sh
ffmpeg -n -f lavfi -i color=c=0x111827:s=1080x1350 -vf "drawtext=fontfile=FONT:textfile=TEXT:expansion=none:fontsize=72:fontcolor=white:x=(w-text_w)/2:y=(h-text_h)/2" -frames:v 1 OUT
```

## scene-card
Render a 9:16 Reel scene of D seconds with centred text (one per narration line)

```sh
ffmpeg -n -f lavfi -i color=c=0xF8FAFC:s=1080x1920:d=2.5:r=30 -vf "drawtext=fontfile=FONT:textfile=TEXT:expansion=none:fontsize=68:fontcolor=0x0F172A:x=(w-text_w)/2:y=(h-text_h)/2,format=yuv420p" -c:v libx264 OUT
```

## mux
Combine silent scenes video with narration audio, Reel-ready

```sh
ffmpeg -n -i IN -i MUSIC -map 0:v -map 1:a -c:v copy -c:a aac -ar 48000 -ac 2 -shortest -movflags +faststart OUT
```

## Checksums
Windows: `Get-FileHash -Algorithm SHA256 FILE`; macOS: `shasum -a 256 FILE`; Linux: `sha256sum FILE`.
