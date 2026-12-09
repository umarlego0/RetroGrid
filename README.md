# 🎨 Pixel ASCII Studio

A single-file, zero-dependency, browser-based **Image, Video & Live Webcam to ASCII Art Studio**. Convert photos, animated videos, and live camera feeds into high-detail Unicode Braille, Half-Block pixel art, Shape-Aware vector ASCII, or classic monochrome and color text art—complete with interactive brush editing, True OLED black cutoff, and multi-format exports.

---

## ✨ Features

### 🖥️ 4 High-Detail Render Engines
- **Standard ASCII:** Classic perceptual luminance mapping (`0.299R + 0.587G + 0.114B`) with multiple built-in density ramps (Standard Detailed, Classic, Simple Blocks, Minimal) plus a live **Custom Character Ramp** input.
- **Braille Unicode (`⣿` — 8× Sub-Pixel Resolution):** Samples a `2×4` sub-pixel grid per character (`U+2800`–`U+28FF`) for razor-sharp stippled detail while remaining 100% copy-pasteable plain text.
- **Unicode Half-Blocks (`▀▄█` — 2× Vertical Pixel Art):** Uses upper/lower half-block characters with independent foreground and background RGB colors to create crisp retro pixel art out of selectable text.
- **Shape-Aware Vector ASCII (`2×2` Directional Matching):** Evaluates 4 sub-cell quadrants per character to match edges, curves, and angles with directional glyphs (`/`, `\`, `|`, `_`, corners, and quadrant blocks).

### 🎨 Color & Aesthetic Modes
- **Color Modes:** Monochrome (B&W), Full True Color, 256-Color (xterm palette), and Retro 16-Color (ANSI palette).
- **True OLED Mode (Pure Black Cutoff):** Forces a true `#000000` background and omits shadow characters/pixels below an adjustable **Black Threshold**, eliminating dark-gray background noise on OLED displays.
- **Floyd-Steinberg Dithering:** Error-diffusion dithering across neighboring cells for smooth gradients in Monochrome, 16-Color, and 256-Color modes.
- **Tone & Edge Controls:** Real-time **Width** (`40–200` chars), **Contrast**, **Brightness**, **Saturation**, and **Sobel Edge Boost** (with optional directional edge-line characters).
- **Dot-Matrix Reveal:** Animated dot-matrix / halftone scanline reveal effect when loading new images or clicking replay.

### 🎥 Live Webcam, Video & Interactive Editing
- **Multi-Source Input:** Drag-and-drop or upload images (`JPG`, `PNG`, `WEBP`, `GIF`) and videos (`MP4`, `WEBM`, `OGG`), or switch on your **Live Webcam** mirror with one-click frame capture.
- **Interactive Brush & Eraser:** Draw custom characters and colors or erase cells directly on a persistent overlay grid—preserved even while tweaking sliders or playing video.
- **Locked, Responsive Canvas:** Auto-fits cleanly inside a non-sliding, mobile-friendly **Pixel Art Studio** Bento UI with touch support.

### 💾 Instant Exports
- **Copy to Clipboard:** One-click plain-text copy (with local `file://` fallback).
- **Download `.txt`:** Clean plain-text ASCII file.
- **Download `.html`:** Standalone styled webpage preserving full RGB/half-block colors and background theme.
- **Download `.png`:** Crisp, high-resolution rendered image export.
- **Export `.webm`:** Real-time animated ASCII video export for loaded videos and webcam recordings.

---

## 🚀 Getting Started

No installation, build tools, Node.js, or internet connection required:

1. Download or clone this repository containing `index.html`.
2. Double-click `index.html` to open it in any modern desktop or mobile browser (Chrome, Edge, Firefox, Safari).
3. Drop an image/video onto the upload card or click **Use Webcam** to start creating.

---

## 🛠️ Tech Stack

- **HTML5 Canvas & Video APIs** — Offscreen area-averaged downsampling, Sobel edge detection, and `MediaRecorder` WebM capture.
- **Vanilla JavaScript (ES6+)** — Zero external libraries or frameworks; runs 100% client-side with zero server uploads.
- **Modern CSS Grid & Flexbox** — Responsive single-screen desktop studio & mobile-friendly Bento card layout.

---

## 🔒 Privacy

Everything runs **100% locally in your browser**. No photos, videos, or webcam frames are ever uploaded to any server.
