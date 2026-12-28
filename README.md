# 3D Cinema Intro Generator — NSX STUDIO

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_App-e11d2a?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nsxstudio.github.io/3d-cinema-intro/)
[![Zero Backend](https://img.shields.io/badge/100%25_Private-Client--Side_WebGL-00c45a?style=for-the-badge)](https://github.com/nsxstudio/3d-cinema-intro)
[![Single File](https://img.shields.io/badge/Architecture-Single_HTML_File-1f2430?style=for-the-badge)](index.html)

Turn your personal photos and music into a **36.5-second 3D widescreen (`2.39:1`) cinema title intro** directly inside your browser—with zero servers, zero watermarks, and zero uploads leaving your device.

**[Launch 3D Cinema Intro Generator](https://nsxstudio.github.io/3d-cinema-intro/)**

---

## Preview

| Classic Red Theme | Doomsday Green Theme |
| :---: | :---: |
| ![Classic Red Preview](preview1.jpg) | ![Doomsday Green Preview](preview2.jpg) |

---

## Features

* **Two Theatrical Themes:**
  * **Classic Red:** Warm comic-book page flips, crimson radial studio lighting, and a diagonal specular metallic sheen sweep.
  * **Doomsday Green:** Obsidian-and-emerald carved architectural relief backdrop, silver brushed-steel lettering, and moody emerald mist.
* **Custom 3D Typography (`A–Z` & `0–9`):**
  * Supports any **3–9 character Main Title** and optional **0–9 character Subtitle** (e.g., `2026 RECAP`, `ALEX STUDIO`, or your brand name) rendered with a custom condensed 3D extruded vector typeface.
* **Seamless 4-Act Camera Choreography (`36.5s`):**
  1. **Act 1 (`0:00 – 0:06`):** Full-bleed comic panel page flips with Ben-Day halftone dot ink shading.
  2. **Act 2 (`0:06 – 0:15`):** Layered 3D parallax photo montage with rim lighting, floating script lines, and light flares.
  3. **Act 3 (`0:15 – 0:24`):** Continuous, zero-cut backward camera pullback emerging from inside the carved photo-lined steel letters onto the brushed-metal monolith face.
  4. **Act 4 (`0:24 – 0:36.5`):** Rigid horizontal bar-opening subtitle reveal, progressive interior color fill, and metallic sheen lockup.
* **Built-In Video-to-Audio Extractor:**
  * Upload an `MP3`/`M4A`/`WAV` audio file **or extract audio directly from any `MP4`/`MOV`/`WebM` video** offline in your browser, complete with automatic leading-silence trimming, smart fade-out, and an instant audio preview player.
* **Deterministic HD MP4 Export (`WebCodecs` + `mp4-muxer`):**
  * Renders every frame deterministically at `1280×720` (`30 fps`, `7.5 Mbps` H.264 + `48 kHz` AAC stereo) with baked `2.39:1` cinema letterbox bars and automatic `MediaRecorder` fallback for older browsers.
* **100% Local & Private:**
  * All photo resizing, `IndexedDB` caching, WebGL rendering, and MP4 muxing run locally on your device. Includes one-tap mobile sharing via the Web Share API.

---

## How to Use

1. Open **[nsxstudio.github.io/3d-cinema-intro](https://nsxstudio.github.io/3d-cinema-intro/)** in Chrome (Android or Desktop).
2. Choose **Classic Red** or **Doomsday Green**.
3. Enter your **Main Title** (`3–9` characters) and optional **Subtitle** (`0–9` characters).
4. Select **10 to 25 photos** (EXIF orientation is corrected automatically).
5. *(Optional)* Tap **Select Audio** to pick an audio track or **extract audio from a video** (`36–37s` works best; longer tracks auto-trim with a smooth fade-out).
6. Tap **Generate Intro**, keep the tab open while frames render, and download or share your `.mp4`.

---

## Tech Stack

* **3D Engine:** [Three.js](https://threejs.org/) (`WebGLRenderer`, custom `MeshPhysicalMaterial` brushed-steel sheen shaders, clipping planes, and `PMREMGenerator` environment lighting)
* **Video & Audio Encoding:** Browser `WebCodecs` (`VideoEncoder` & `AudioEncoder`), `OfflineAudioContext`, and [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer)
* **Storage:** Browser `IndexedDB` & `localStorage` for instant session recovery
* **Architecture:** Zero-dependency build—everything lives in a single `index.html` file ready for GitHub Pages.

---

## Run Locally

No `npm install` or build step required:

```bash
git clone [https://github.com/nsxstudio/3d-cinema-intro.git](https://github.com/nsxstudio/3d-cinema-intro.git)
cd 3d-cinema-intro
# Serve with any static server, e.g.:
npx serve .
```

Then open `http://localhost:3000` in Chrome.

---

## Author

Built by **NSX STUDIO** — if you enjoyed creating your intro, consider giving this repository a **Star**!
