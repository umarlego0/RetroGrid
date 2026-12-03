# 🎨 ASCII Studio — Image, GIF & Video to ASCII Converter

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=for-the-badge)

A lightweight, single-file web application that converts static images, animated GIFs, and video files into crisp, real-time ASCII art directly inside your browser. Built with vanilla HTML, CSS, and JavaScript—no frameworks, no build steps, and no server uploads required.

---

## ✨ Features

* **🖼️ Multi-Format Media Support:** Drag and drop or upload standard images (`.png`, `.jpg`, `.jpeg`, `.webp`), animated `.gif` files, and HTML5-supported video formats (`.mp4`, `.webm`, `.ogg`).
* **🎬 Real-Time Frame-by-Frame Rendering:** Converts videos and GIFs into live, playable ASCII animations synced smoothly to your browser's refresh rate.
* **🔒 100% Client-Side & Private:** All pixel sampling and character mapping happen locally in your browser's memory. Your files are never uploaded to any external server.
* **📦 Single-File Portability:** Everything is packed into a single `.html` file. Double-click to run it offline anywhere, or host it effortlessly on GitHub Pages.
* **⚡ Fast Canvas Processing:** Uses an off-screen HTML5 `<canvas>` to downscale and read pixel brightness values at high frame rates with minimal CPU overhead.

---

## 🛠️ How It Works

Under the hood, the converter bridges visual media and monospace typography in four steps:

1. **Media Ingestion:** Loaded images, GIFs, or `<video>` elements are drawn onto a hidden HTML5 `<canvas>` element.
2. **Downsampling:** The canvas scales the media down to a manageable character grid so the output fits cleanly on screen without lagging.
3. **Luminance Calculation:** Using `getImageData()`, the script reads the Red, Green, and Blue (RGB) values of every pixel and calculates its perceived brightness.
4. **Character Mapping:** Each brightness value (from `0` to `255`) is mapped to a density-sorted ASCII character ramp (from dense characters like `@` and `#` for dark areas, down to `.` and spaces for bright highlights), then rendered inside a `<pre>` or text container.

---

## 🚀 Getting Started

### Run Locally
Because this project has zero external dependencies, you don't need Node.js, Python, or a local server to run it:

1. Download or clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)[Your-Username]/[Your-Repo-Name].git
