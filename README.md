<div align="center">

# I Love You Portrait

**Turn any photo, video, or live camera feed into typographic ASCII-style art written with "I love you" in 117 languages across native scripts.**

<br />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-18181B?style=flat-square&logo=html5&logoColor=white)
![WebCodecs](https://img.shields.io/badge/WebCodecs_API-0F172A?style=flat-square&logo=googlechrome&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web_Audio-1F2937?style=flat-square&logo=audacity&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

<br />

[![Repo](https://img.shields.io/badge/GitHub-ganeshkaity%2Fi--love--you--portrait-18181B?style=flat-square&logo=github)](https://github.com/ganeshkaity/i-love-you-portrait)
![Languages](https://img.shields.io/badge/Scripts-117_Languages-27272A?style=flat-square)
![Fonts](https://img.shields.io/badge/Bundled_Fonts-43_WOFF2-27272A?style=flat-square)
![Processing](https://img.shields.io/badge/Privacy-100%25_On--Device-166534?style=flat-square)

</div>

---

## Overview

**I Love You Portrait** is a zero-build, single-page creative coding studio that runs completely on-device in the browser. Drop in an image, video, or open your webcam to render real-time portraits made exclusively from multilingual phrases—complete with bundled native script fonts and an offline **Canvas2D + WebCodecs** video exporter (`MP4 H.264 / AAC` and `WebM VP9 / Opus`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Core** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Rendering** | HTML5 Canvas 2D API (Adaptive density, HD Mask, and Mosaic engines) |
| **Video Export** | WebCodecs API (`VideoEncoder` / `AudioEncoder`), `mp4-muxer`, `webm-muxer` |
| **Audio** | Web Audio API & `OfflineAudioContext` resampling |
| **Camera** | MediaDevices API (`getUserMedia`) |
| **Typography** | 43 locally bundled `.woff2` native-script font files (no CDN required) |
| **Dev Server** | Node.js (`npx serve`) or VS Code Live Server |

---

## Features

- **Photo, Video & Live Camera** — Upload via file picker, drag & drop anywhere on the page, or capture directly from your webcam.
- **117 Languages & Native Scripts** — Locally bundled fonts covering Devanagari (Hindi, Marathi, Nepali), Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Punjabi, Odia, Urdu, Arabic, Persian, Hebrew, Japanese, Korean, Chinese (Simplified & Traditional), Thai, Khmer, Lao, Burmese, Sinhala, Armenian, Georgian, Amharic, Greek, Cyrillic, Latin, and more.
- **3 Render Modes**
  - **Adaptive** *(default)* — Luminance-driven density: sparse text in shadows, bold dense text in highlights, with crisp per-pixel color.
  - **HD Mask** — High-throughput per-pixel text mask optimized for smooth HD video playback.
  - **Mosaic** — Phrase-by-phrase colored portrait where words lift and float beneath the cursor.
- **8 Color Themes** — Full Color, Noir (B&W), Color Brush, Rose, Gold, Matrix, Cyan, and Ember.
- **Language Filtering & Custom Mode** — All 117 languages, Compact (short phrases for sharper detail), Indic + EN, Global non-Latin scripts, or custom text.
- **8 Intro Animations** — Radial Ripple, Self-Arranging, Column Rain, Cipher Decode, Spiral Converge, Gravity Settle, Fluid Turbulence, and Flying Settle (with instant Replay).
- **Offline Video Export (No Screen Recording)** — Export directly via **WebCodecs** with locally bundled muxers:
  - Containers & codecs: **MP4 (H.264 / AAC)** *(recommended)*, **MP4 (H.264 video-only)**, or **WebM (VP9 / Opus)**
  - Resolutions: `Match Source`, `720p`, `1080p`
  - Frame rates: `24` / `30` / `60 fps`
  - Bitrates: `6` / `12` / `20 Mbps`
  - Supports intro animation inclusion, video range trimming, and source audio encoding.
- **Interactive Language Inspector** — Hover over any word on the portrait to inspect its language name and phrase in the bottom status strip.
- **100% Private / On-Device** — All media processing, rendering, and encoding happen locally in the browser; nothing is uploaded.

---

## Quick Start

Serve the directory over localhost so all bundled `.woff2` fonts and ES assets load cleanly without `file://` restrictions.

### Using Node.js *(recommended)*

```bash
git clone https://github.com/ganeshkaity/i-love-you-portrait.git
cd i-love-you-portrait
npm start
```

Open **`http://localhost:5173`** in Chrome, Edge, or Opera.

### Alternative (Python)

```bash
python -m http.server 5173
```

*(You can also open `index.html` using the **Live Server** extension in VS Code.)*

---

## Keyboard Shortcuts

| Key | Action |
| :---: | :--- |
| `E` | Open Export Video modal |
| `R` | Replay active intro animation |
| `Space` | Play / Pause video |
| `S` | Save current frame as PNG |
| `H` | Toggle UI visibility |
| `Esc` | Close Export modal |

---

## Project Structure

```text
i-love-you-portrait/
├── index.html                 # Application UI, render engines & WebCodecs exporter
├── phrases.json               # 117 multilingual "I love you" phrase definitions
├── package.json               # Local dev server script (npx serve)
├── fonts/                     # 43 bundled .woff2 native-script fonts + manifest.json
├── vendor/
│   ├── mp4-muxer.min.js       # Client-side MP4 container muxer
│   └── webm-muxer.min.js      # Client-side WebM container muxer
└── README.md
```

---

## Tips for Best Results

- High-contrast close-up portraits on dark backgrounds produce the sharpest ASCII definition.
- Reduce **Text Size** (`5–7 px`) and raise **Shadow Cutoff** (`0.08–0.18`) for dramatic facial contrast.
- Enable subtle **Photo Ghost** (`10–25%`) when using larger text sizes to preserve facial features.
- For **MP4 H.264 / AAC** offline export, use a Chromium-based browser (Chrome, Edge, or Opera) with WebCodecs support.

---

<div align="center">

Made by **[@ganeshkaity](https://github.com/ganeshkaity)**

</div>
