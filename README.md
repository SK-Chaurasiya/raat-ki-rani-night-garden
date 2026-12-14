<!--
=====================================================================
 REPOSITORY: raat-ki-rani-night-garden
 LIVE DEMO:  https://raat-ki-rani-night.netlify.app
 STUDIO:     https://thewhdstudio.com
 STACK:      Static HTML + CSS + Bundled React 19 & Three.js (No build step)
=====================================================================
-->

# Raat Ki Rani · A Night Garden

![Raat Ki Rani · A Night Garden Preview](./preview.png)

An interactive 3D nocturnal botanical garden built with **Three.js**, **React**, and **procedural Web Audio**, following six night-blooming flowers from golden hour into the night[cite: 15, 25, 27].

### Live Demo & Studio Links
* **Live Experience:** [https://raat-ki-rani-night.netlify.app](https://raat-ki-rani-night.netlify.app)[cite: 24]
* **Studio Showcase:** [https://thewhdstudio.com](https://thewhdstudio.com)[cite: 25]

---

### Core Features & Architecture
* **Scroll-Driven Time Progression (`1000vh`):** Maps vertical scroll depth across a `1000vh` scroll track (`#sc`) into continuous shifts in lighting, sky/fog tones, HUD clock time (`#clock`), and botanical bloom progression from golden hour toward night[cite: 25, 27, 29].
* **Six Nocturnal Botanical Stages:** Features chapter navigation dots (`#nav`), camera focus transitions, and glassmorphic botanical lore cards (`.card.L`, `.card.R`, and `.mid` overlays with fact grids and notes)[cite: 25, 29].
* **Procedural Web Audio Soundscape (`#snd`):** Synthesizes an ambient night soundscape in real time using the browser's Web Audio API—no external audio files required—paired with an animated equalizer indicator (`#snd.on .eq`)[cite: 25, 29].
* **Adaptive Quality & Resilience:** Supports quality states (`data-quality`, `data-swgl`, `data-fx="lite"`), a WebGL fallback notice (`#webgl-fallback`), GPU context-loss banner (`.context-banner`), and `prefers-reduced-motion` rules[cite: 25, 29].
* **Responsive HUD & Safe-Area Support:** Tailored for desktop, ultrawide, tablet, mobile portrait, and landscape viewports with `env(safe-area-inset-*)` and touch-friendly controls[cite: 29].

---

### Repository Structure
* `index.html` — Entry document with SEO metadata, Open Graph/Twitter card tags pointing to `./preview.png`, SVG favicon, Google Fonts (`Cormorant Garamond` and `Jost`), `<noscript>` fallback, and WHD Studio badge[cite: 27, 30]
* `style.css` — Visual tokens, dark color scheme, fixed `100dvh` canvas styling (`#c`), HUD/card layouts, and responsive media queries[cite: 29]
* `app.js` — Self-contained production bundle (`"use strict"` IIFE) containing bundled React 19.3.1, ReactDOM, and Three.js logic[cite: 25]
* `preview.png` — Visual preview used for social link cards and repository documentation[cite: 27, 30]
* `README.md` — Project overview, live preview link, and deployment guide

---

### Running & Deploying
No build step, bundler, or package installation is required:

1. Clone or download the repository files into a single folder (`index.html`, `style.css`, `app.js`, `preview.png`, `README.md`)[cite: 25, 27, 30].
2. Serve the folder using any static web server (such as VS Code Live Server, `npx serve .`, or `python -m http.server`) so browser ES/WebGL/Audio APIs run over HTTP/HTTPS.
3. For static hosting (such as Netlify), publish the root folder `.` with no build command required[cite: 24, 28].

---

### Notes & Attribution
* **Bundle Note:** `app.js` is a compiled production bundle; keep unminified source files in a separate `src/` directory if making structural code edits[cite: 25].
* **Created By:** [WHD Studio](https://thewhdstudio.com)[cite: 25, 28]
