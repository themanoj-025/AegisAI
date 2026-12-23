# Phase 6 QA Report — `AegisAI`

## `ffprobe` Verification (`brag-readme.mp4`)
- **Resolution:** `1920×1080`
- **Frame rate:** `30/1`
- **Duration:** `22.000000s`
- **Frames:** `660`
- **Audio present:** `True` (`48000 Hz`)
- **Poster baked into frame 0:** `Yes` (`brag.jpg` overlaid at `n=0`, duration & audio sync preserved)
- **File size (`brag-readme.mp4`):** `1.40 MB` (`< 10 MB` GitHub limit: `PASS`)
- **File size (`teaser.gif`):** `1.74 MB` (`< 10 MB` GitHub limit: `PASS`)

## Phase 6 Rubric (1–10)
| Criterion | Score | Notes |
|---|---:|---|
| Hook | 9/10 | Live secret redaction hook |
| Clarity | 9/10 | Clear one-line value proposition |
| Specificity | 10/10 | Real code, webhook, queue & LLM schema |
| Motion | 9/10 | Pure-time-function eased transitions |
| Typography | 9/10 | High-contrast dark theme, crisp sans/mono |
| Sound | 8/10 | 48 kHz original track normalized to -14 LUFS |
| Sharpness | 9/10 | Clean 1080p H.264 `yuv420p` BT.709 encode |

## Remaining Release-Only Items
- 4K60 masters (`brag-4k60-landscape.mp4`, `brag-4k60-vertical.mp4`, `brag-4k60-square.mp4`) are intentionally **not** committed to git to keep the repository small; render and upload to GitHub Releases when publishing.
- `README.md` was **not** modified; use `brag-output/readme-snippet.md` once ready to embed.
