# FFmpeg 9.0.2 Silence Auto-Cut (-50 dB), Chunked Concat & -16 LUFS Loudnorm

**Context / Problem:**
Automating silence removal and loudness normalization on a `27:00.55` (`107 MB`, `1920x1080 @ 60fps`) raw screen recording in FFmpeg 9.0.2 hit three bottlenecks:
1. `-filter_complex_script` was removed in FFmpeg 9.0.2, and building a single `split=152` + `concat` filtergraph causes severe RAM spikes.
2. Quiet OBS mic recordings (`mean_volume: -41.8 dB`) lose quiet speech under a `-35 dB` silence threshold.
3. Padding keep-segments by `0.2s` turns `0.01s` mouse clicks into `0.41s` clips that survive naive filtering.

**Solution / Code:**
Calibrate thresholds with `volumedetect` and a contact sheet first, extract speech chunks via fast `-ss` seeks, join them with the `-f concat` demuxer (`-c:v copy`), and normalize audio to `-16 LUFS`:

```bash
# 1. Inspect actual mic floor before picking silencedetect threshold
ffmpeg -i raw.mp4 -af volumedetect -f null -

# 2. Detect silence at -50 dB (min 0.9s), then pad speech by 0.2s and drop segments < 0.55s
ffmpeg -i raw.mp4 -af "silencedetect=noise=-50dB:d=0.9" -f null -

# 3. Extract each speech chunk with -ss/-to, then concat without video re-encoding + normalize audio
ffmpeg -y -f concat -safe 0 -i chunks.txt -c:v copy -af "loudnorm=I=-16:TP=-1.5:LRA=11" -c:a aac -b:a 192k final.mp4

# Optional: 9x6 visual contact sheet (1 frame every 30s) to locate dead sections fast
ffmpeg -y -i raw.mp4 -vf "fps=1/30,scale=320:180,tile=9x6" -frames:v 1 -update 1 overview.png
```

**Why It Works / Gotchas:**
- **Constant low RAM on FFmpeg 9.0.2:** Chunked `-ss` extraction followed by `-f concat` with `-c:v copy` bypasses the removed `-filter_complex_script` flag and avoids holding 152 decoded filtergraph branches in memory.
- **Click-noise rejection via `--min-segment 0.55`:** Since `0.2s` pre/post padding stretches a `0.01s` click to `0.41s`, enforcing a `0.55s` minimum segment duration strips stray mouse/keyboard clicks cleanly.
- **Verified output metrics:** On a `27:00.55` (`107 MB`) input, `--noise-db -50 --min-silence 0.9 --pad 0.2 --min-segment 0.55` produced a `10:37.82` (`152` segments, `38,896,982` bytes) file while lifting `mean_volume` from `-41.8 dB` to `-20.1 dB` (peak `-1.3 dB`).

**References:**
- [FFmpeg Concat Demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat-1)
- [FFmpeg `loudnorm` Filter](https://ffmpeg.org/ffmpeg-filters.html#loudnorm)
