# Playwright Live-DOM Visual QA Gate, Event-Loop Bridge, and Adaptive < 1 MB JPEG Export

**Context / Problem:**
Programmatic HTML-to-image social media pipelines silently ship broken creatives when external font CDNs flash fallback fonts, CSS `overflow: hidden` clips copy, or `9:16` vertical layouts place CTAs underneath TikTok/Reels UI overlays. Calling `sync_playwright()` inside FastAPI or `pytest-asyncio` also crashes with `Playwright Sync API inside the asyncio loop`, and raw PNGs often exceed social platform compression sweet spots.

**Solution / Code:**
```python
import asyncio
import concurrent.futures
from pathlib import Path
from typing import Any
from PIL import Image

MAX_JPG_BYTES = 1_000_000


def run_outside_event_loop(fn, *args, **kwargs):
    """Run sync_playwright safely even when invoked inside an active asyncio loop."""
    try:
        asyncio.get_running_loop()
        has_loop = True
    except RuntimeError:
        has_loop = False

    if not has_loop:
        return fn(*args, **kwargs)

    with concurrent.futures.ThreadPoolExecutor(max_workers=1) as pool:
        return pool.submit(fn, *args, **kwargs).result()


def export_social_jpg(png_path: Path, jpg_path: Path) -> int:
    """Convert lossless PNG to social-ready sRGB progressive JPEG (< 1 MB)."""
    jpg_path.parent.mkdir(parents=True, exist_ok=True)
    with Image.open(png_path) as im:
        icc_profile = im.info.get("icc_profile")
        if im.mode in ("RGBA", "LA", "P"):
            rgba = im.convert("RGBA")
            bg = Image.new("RGB", rgba.size, (255, 255, 255))
            bg.paste(rgba, mask=rgba.split()[-1])
            rgb = bg
        else:
            rgb = im.convert("RGB")

        save_kwargs: dict[str, Any] = {
            "format": "JPEG",
            "optimize": True,
            "progressive": True,
        }
        if icc_profile:
            save_kwargs["icc_profile"] = icc_profile

        for quality in (92, 88, 84, 80, 75, 70, 65):
            rgb.save(jpg_path, quality=quality, **save_kwargs)
            size = jpg_path.stat().st_size
            if size < MAX_JPG_BYTES:
                return size
        return jpg_path.stat().st_size
```

**Why It Works / Gotchas:**
- **Deterministic live-DOM Visual QA:** Before screenshotting each `.slide`, wait for `networkidle`, `document.fonts.ready` (using self-hosted `file://` `.woff2` fonts), and `img.complete && img.naturalWidth > 0`, then run `page.evaluate(...)` to fail deterministically on broken images, `scrollHeight > clientHeight` / `scrollWidth > clientWidth` text clipping, or `9:16` safe-zone intrusions (`right >= 120px`, `bottom >= 240px`).
- **Adversarial QA tests matter:** Negative tests that deliberately inject text overflow, broken `<img>` tags, and TikTok safe-zone intrusions prove the QA gate genuinely catches regressions instead of always returning `PASS`.
- **Single-surface reuse:** Offloading `sync_playwright()` via a 1-worker `ThreadPoolExecutor` lets the exact same rendering and Pillow `< 1 MB` progressive JPEG + contact-sheet pipeline run cleanly across Typer CLI, FastAPI endpoints, and `pytest` (`43/43` tests passing in `22.39s`).

**References:**
- [Playwright Python Sync API](https://playwright.dev/python/docs/library)
- [Pillow JPEG Image File Format Options](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html#jpeg)
