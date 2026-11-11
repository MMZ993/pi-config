---
name: media
description: Extract frames from video with ffmpeg and text/pixel regions from PDFs with pymupdf. Use when a task needs screenshots of a recording, page images, PDF text, or exact PDF coordinates, or when verifying what a media file actually shows.
---

# Media extraction

Low-level recipes for reading video and PDF content precisely. For the higher-level workflow of turning mixed sources into a cited requirements list, use the `capture` skill.

## Prerequisites

- `ffmpeg`/`ffprobe`: installed by the dotfiles ansible `common` role (Fedora gets RPM Fusion free first). Check with `command -v ffmpeg`.
- `uv`: provisioned by mise on every managed machine.
- Course/authenticated media: fetch with the authenticated browser context first, then process the local file.

## Video frames

```bash
# One frame at 8 seconds
ffmpeg -ss 8 -i input.mp4 -frames:v 1 frame-8s.png -y

# Contact sheet: one thumbnail every 5 seconds
ffmpeg -i input.mp4 -vf "fps=1/5,scale=640:-1,tile=5x4" sheet.png -y

# Inspect duration/streams
ffprobe -v error -show_entries format=duration -of default=nw=1 input.mp4
```

`-ss` before `-i` seeks fast (keyframe-accurate); move it after `-i` for frame-exact seeking. Verify a grabbed frame actually shows the expected content (open it, zoom in) before citing it — transcribed text from imagery is a known failure source.

## PDF text and pixel regions

Use the ephemeral uv pattern (no global Python installs):

```bash
uv run --with pymupdf python - <<'EOF'
import fitz
doc = fitz.open("spec.pdf")
page = doc[0]
print(page.get_text())
# pixel-exact coordinates for a search hit, normalized to 0-1 for citation regions
rects = page.search_for("newest first")
for r in rects:
    print(page.number, r.x0/page.rect.width, r.y0/page.rect.height,
          r.width/page.rect.width, r.height/page.rect.height)
# render a page image if a visual check is needed
page.get_pixmap(dpi=150).save("page-0.png")
EOF
```

Search-hit rectangles are the reliable way to build citation regions; eyeballed fractions cut text. Quote the exact characters from the rendered image when a checker validates content.

## Fallback: browser canvas (no ffmpeg needed)

For authenticated or streaming-only media, drive a browser page: load the media in a `<video>` element, set `currentTime`, draw to a `<canvas>` via `drawImage`, and screenshot the canvas. Same technique decodes audio to PCM through Chromium Web Audio. Use only when ffmpeg or a direct file is unavailable; it is slower and less frame-accurate.

## Audio

For transcription/translation use the `speech-to-text` skill instead of ffmpeg audio filters.
