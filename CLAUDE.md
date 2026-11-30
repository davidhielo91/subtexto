# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Subtexto**: Windows desktop app (and CLI) that transcribes video/audio locally with Whisper (`faster-whisper`) and writes `.txt` (with timestamps), `.srt`/`.vtt` subtitles and a plain-text version. UI, docs, log messages and comments are in **Spanish**; keep that language when editing user-facing text and code comments.

## Commands

All run from the repo root with the project venv (`.venv`, created by `instalar.bat`):

```powershell
.\.venv\Scripts\pip install -r requirements-dev.txt      # runtime deps + pytest
.\.venv\Scripts\pip install -r requirements-gpu.txt      # only for NVIDIA (CUDA libs)
.\.venv\Scripts\python -m pytest                          # all tests
.\.venv\Scripts\python -m pytest tests/test_transcribir.py -k nombre_de_prueba   # one test
.\.venv\Scripts\python subtexto.pyw                       # GUI (or Subtexto.bat)
.\.venv\Scripts\python transcribir.py video.mp4 --idioma es --vtt   # CLI (see README for all flags)
powershell -ExecutionPolicy Bypass -File build\construir.ps1        # builds build\salida\Subtexto-Setup.exe
```

No linter is configured. CI (`.github/workflows/pruebas.yml`) runs `pytest` on `windows-latest`, Python 3.12.

## Architecture

- `transcribir.py` — the engine **and** the CLI (`main()`). Pure-logic helpers (time formatting, subtitle line splitting/grouping, `.srt`/`.vtt` text, collision-free filenames, repeated-phrase filter) are what the tests cover; the Whisper model itself is not exercised in tests. Key entry points: `cargar_modelo()` (device selection, GPU→CPU fallback, model download with progress) and `transcribir_video()` (one file → `Resultado`).
- `subtexto.pyw` — CustomTkinter GUI (`App`). Transcription runs in a worker thread (`trabajar`) that never touches widgets: it pushes `(tipo, datos)` tuples onto a `queue.Queue`, and `procesar_cola` drains it on the Tk thread. Follow this pattern for any new UI feedback. `transcribir` is imported lazily inside the thread so the window opens instantly. Only one model is kept loaded at a time (VRAM). Options persist via a JSON config (`leer_config`/`guardar_config`).
- `version.py` — single source of truth for the version: read by the app (update check against GitHub releases), and by `build/construir.ps1` / the Inno Setup installer. To release: bump `__version__` here, build, publish a GitHub release tagged `vX.Y.Z`.
- Stop/cancel: a `threading.Event` (`detener`) is threaded through audio extraction and transcription. If set during transcription, partial output is saved and marked `[INCOMPLETO]`; if set while still reading audio, `Detenido` is raised (nothing to save).
- Long-audio handling: each audio chunk is transcribed independently (no conditioning on previous text) to avoid Whisper repetition loops, and repeated phrases are dropped (`es_repeticion`). Don't "optimize" this away.
- Audio decoding uses system `ffmpeg` if on PATH, otherwise PyAV (bundled with faster-whisper) — the packaged app must work without ffmpeg.
- Output files never overwrite: `rutas_libres()` produces `name (2).txt` etc. Preserve this for any new output type.
- Subtitle formats are defined in `FORMATOS_SUBTITULOS` (`horizontal`: 2 lines × 42 chars; `vertical`: 1 line × 24 chars for Reels/TikTok).
- `build/` — PyInstaller (`subtexto.spec`) + Inno Setup (`instalador.iss`) pipeline. Models and NVIDIA libs are *not* bundled; the installer downloads them with pinned SHA-256 (`generar_descargas.py` produces `descargas.iss`).
- `brand/` and `assets/` — logo/brand assets with generators (`brand/herramientas/`, `assets/generar_icono.py`); `brand/GUIA-DE-MARCA.md` is the brand guide.

## The `web/` directory

`web/` (Astro landing page for subtexto.hieloco.de, deployed to Cloudflare Workers) lives in its **own private repository** and is gitignored here. It sits inside this folder only because its build reads the app version from `../version.py`. Don't commit it to this repo; see `web/PRODUCT.md`, `web/DESIGN.md` and `web/AGENTS.md` before working there (`npm run dev` / `npm run build` / `npm run deploy` from `web/`).
