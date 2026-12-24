# HyperFrames on Windows: Software GPU 8x Speedup & FFmpeg QA Contact Sheets

**Context / Problem:**
When building a deterministic, code-driven video studio on a Windows laptop (Ryzen 7 5800H, 13.9 GB RAM) with HyperFrames (`^0.10.15`) and Headless Chrome, default hardware GPU composition took `1331 ms/frame`. In addition, spawning `npx` inside Node's `spawnSync` failed on Windows `.cmd` shims, and FFmpeg failed when writing a single static PNG contact sheet without `-update 1`.

**Solution / Code:**
Invoke the local HyperFrames CLI directly via `process.execPath` with `--no-browser-gpu --low-memory-mode`, and generate a 4x3 Visual QA contact sheet using FFmpeg's `-update 1` flag:

```javascript
import { spawnSync } from 'node:child_process';
import path from 'node:path';

// 1. Invoke local HyperFrames binary directly via Node (avoids Windows npx .cmd shim errors)
const hfBin = path.resolve('node_modules', 'hyperframes', 'dist', 'cli.js');
spawnSync(
  process.execPath,
  [hfBin, 'render', htmlPath, '--output', outMp4, '--fps', String(fps), '--no-browser-gpu', '--low-memory-mode'],
  { stdio: 'inherit' }
);

// 2. Generate 4x3 Visual QA contact sheet with FFmpeg (-update 1 required for single PNG output)
spawnSync(
  'ffmpeg',
  ['-y', '-i', outMp4, '-vf', 'fps=12/10,scale=480:-1,tile=4x3', '-frames:v', '1', '-update', '1', sheetPath],
  { stdio: 'inherit' }
);
```

**Why It Works / Gotchas:**
- **~8x faster local rendering on Windows:** Disabling Headless Chrome hardware GPU (`--no-browser-gpu --low-memory-mode`) dropped render time from `1331 ms/frame` to `168 ms/frame` on integrated graphics.
- **Offline determinism via local `.woff2` fonts:** Bundling 7 local `.woff2` variable fonts (`Inter`, `Noto Sans Thai`, `JetBrains Mono`) eliminates CDN latency and Thai glyph fallback glitches during headless renders.
- **Dual-aspect single codebase:** Using CSS class overrides (`.aspect-9-16`) across 6 HTML/CSS primitives renders both `16:9` landscape and `9:16` vertical outputs from one `index.html`.
- **Windows `whisper.cpp` path quirk:** When integrating `whisper-cli` for 2–4s phrase beat chunking (`beats.json`), check `Release/whisper-cli.exe` for MSVC Release builds and warn if free RAM drops below `3.5 GB`.

**References:**
- [FFmpeg Image2 Muxer (`-update`)](https://ffmpeg.org/ffmpeg-formats.html#image2-2)
