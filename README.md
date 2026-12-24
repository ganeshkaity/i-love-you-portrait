# I Love You Portrait · 117 Languages

Turn any **photo**, **video**, or **live camera feed** into ASCII-style art composed entirely of **“I love you”** in **117 languages** (each rendered in its own native script).

## Quick Start

Run a local server (recommended so all 36 bundled multilingual `.woff2` fonts load properly):

```bash
cd i-love-you-potrait
npm start
```

Open **http://localhost:5173** in your browser.

*(No Node.js? You can also open `index.html` with VS Code **Live Server**, or run `python -m http.server 5173` inside this folder.)*

## Features

- **Photo, Video & Live Camera** — Upload via button or drag & drop anywhere on the page, or switch to your webcam.
- **117 Languages (Bundled Native Fonts)** — Includes Hindi, Bengali, Marathi, Nepali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Punjabi, Odia, Urdu, Arabic, Persian, Hebrew, Japanese, Korean, Chinese (Simplified & Traditional), Thai, Khmer, Lao, Burmese, Sinhala, Armenian, Georgian, Amharic, Greek, Russian, French, Spanish, and dozens more.
- **3 Render Styles**:
  - **Adaptive** (default) — True ASCII-style luminance density: thin, sparse text in shadows and bold, dense, softly glowing text in highlights, with crisp per-pixel colors and intact native scripts.
  - **HD Mask** — GPU-accelerated per-pixel text mask for buttery 60 fps HD video playback.
  - **Mosaic** — Classic phrase-by-phrase colored word portrait where words lift and float beneath your cursor.
- **Color Themes** — Full Color, Noir (B&W), Color Brush (B&W that bursts into color under your cursor), Rose, Gold, Matrix, Cyan, and Ember.
- **Language Filters & Custom Mode** — All 117 languages, Compact (short phrases for sharper ASCII detail), Indic + EN, Global non-Latin scripts, or your own custom phrase(s).
- **Offline Video Export Modal (No Screen Recording)** — Click **Export Video** (`E`) to open the export sheet with format selection (**MP4 H.264 / AAC** recommended, MP4 H.264 video-only, or WebM VP9 / Opus), resolution (`Match Source`, `720p`, `1080p`), frame rate (`24`/`30`/`60 fps`), bitrate (`6`/`12`/`20 Mbps`), photo/demo duration, intro inclusion, and source audio decoding/encoding via **Canvas2D + WebCodecs** with locally bundled `mp4-muxer` and `webm-muxer`.
- **Interactive Language Inspector** — Hover over any word on the portrait to read its language name and phrase in the bottom status strip.
- **8 Intro Animations** (selectable in **Inspector** + **Replay** button):
  - **Radial Ripple**, **Self-Arranging**, **Column Rain**, **Cipher Decode**, **Spiral Converge**, **Gravity Settle**, **Fluid Turbulence**, and **Flying Settle**.
- **Keyboard Shortcuts**:
  - `E` — Open export modal
  - `R` — Replay current intro animation
  - `Space` — Play / Pause video
  - `S` — Save current frame as PNG
  - `H` — Hide / show all UI

## Tips for Best Results

- High-contrast close-up portraits or subjects on a dark background look sharpest.
- Lower **Text Size** (`5–7 px`) and nudge **Shadow Cutoff** up (`0.08–0.18`) for dramatic ASCII clarity.
- Try **Photo Ghost** (`10–25%`) when using larger text sizes so facial features remain unmistakable.
