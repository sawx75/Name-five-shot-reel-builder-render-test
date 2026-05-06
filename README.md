# 5-Shot Reel Builder — Render Mobile Test

This is a separate low-resolution cloud test version. It does not replace the locked v3 version.

## Render-safe changes

- Exports 540x960 instead of 1080x1920
- Uses 1.8-second chosen moments
- Uses 0.25-second crossfades
- Uses 24 fps
- Uses ultrafast FFmpeg preset
- Uses CRF 30 for smaller files
- Keeps fade up from black, crossfades, music, preview, and download

## Run locally

```bash
cd five_shot_reel_builder_render_mobile_test
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## Render commands

Build Command:

```bash
pip install -r requirements.txt
```

Start Command:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

## Music

Put your music file here:

```text
music/Cake Crumbs.mp3
```
