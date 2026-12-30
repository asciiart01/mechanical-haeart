# Mechanical Heart 💓⚙️

A **16-second animated ASCII-art mechanical heart**, rendered live in your terminal — pure Python, zero dependencies in the terminal mode.

![Mechanical Heart](README.gif)

## What is this?

`heart.py` is a single, self-contained Python script that plays an animation of a mechanical heart built entirely out of ASCII characters. The whole animation is encoded as character-grid operations (patches over a base drawing), and a small engine inside the script renders it — either as **ANSI color art in your terminal** or in a **native window** (via PySide6, auto-installed on first run).

## Requirements

- Python 3.8+
- No third-party packages needed for terminal mode.
- Window mode will automatically `pip install PySide6` if you let it (or use `--terminal` / `--plain` to skip it).

## Usage

```bash
python heart.py
```

Runs the animation in a window by default, with a terminal fallback.

### Options

| Flag | Description |
|---|---|
| `--terminal` | Play inside the terminal (ANSI color) |
| `--plain` | Disable ANSI escape codes |
| `--once` | Play a single time, then exit (looping is the default) |
| `--speed <float>` | Playback speed multiplier (e.g. `--speed 0.5` for slow motion) |

### Controls

| Key | Action |
|---|---|
| `Space` | Pause / resume |
| `R` | Restart |
| `Q` | Quit |

## How it works

The animation lives entirely in one file:

- **`instructions()`** — a generator of ~865 operations (`draw`, `patch`, `hold`) describing every frame of the heart as character grids.
- **`frames()`** — the interpreter that applies those operations to a live grid, keeping a rolling buffer of recent frames.
- **`fit_terminal()` / `render_frame()`** — adaptive downscaling and ANSI truecolor rendering that rescales the art to fit whatever terminal size you have.
- **`play_window()`** — an optional PySide6 window player with per-glyph alpha masks for smooth rendering.

## Source video

The original 1080×1920 recording is available at [`mechanical_heart.mp4`](mechanical_heart.mp4) (35 MB). The full-resolution GIF ([`Animation.gif`](Animation.gif), 216 MB) is kept alongside it — GitHub caps individual files at 100 MB, so the embedded GIF in this README is the compressed 480px-wide version.

## License

Released under the MIT License — see [LICENSE](LICENSE).