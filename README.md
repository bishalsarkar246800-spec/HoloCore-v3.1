<div align="center">

# HoloCore v3.1

**Real-time hand gesture controlled 3D particle visualizer rendering 65,000 GPU-accelerated particles in the browser.**  
*Built with Three.js, WebGL UnrealBloom post-processing, MediaPipe Hands, and Tailwind CSS.*

[![Three.js](https://img.shields.io/badge/Three.js-0.146-000000?style=flat&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-65k%20Particles-990000?style=flat&logo=webgl&logoColor=white)](#tech-stack--architecture)
[![MediaPipe](https://img.shields.io/badge/Vision-MediaPipe%20Hands-0097A7?style=flat)](#tech-stack--architecture)
[![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind%20CSS-38B2AC?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat)](LICENSE)

</div>

---

## Overview & Key Features

**HoloCore v3.1** combines browser-based computer vision (**MediaPipe Hands**) with GPU-accelerated **Three.js / WebGL** rendering to morph **65,000 particles** into mathematical and cosmic 3D structures controlled live from your webcam.

- **65,000 GPU-Accelerated Particles:** Smooth real-time morphing across 10 distinct geometric and astronomical formations.
- **Post-Processing Glow & Bloom:** Uses Three.js `EffectComposer`, `RenderPass`, and `UnrealBloomPass` for high-contrast holographic visuals.
- **Real-Time Webcam Hand Tracking:** MediaPipe Hands landmark detection with gesture stabilization to prevent jitter.
- **Interactive Camera & Fallback Controls:** Supports mouse rotation/zoom alongside gesture transformations.
- **Zero-Build Single-File App:** Runs directly in any modern WebGL-capable browser via CDN dependencies.

### Gesture Controls

| Gesture | 3D Visualization |
| :--- | :--- |
| OK | Sphere |
| Open Hand | Galaxy |
| Four Fingers | Tesseract |
| Spider-Man | Hourglass |
| Two Fingers | Saturn |
| One Finger | Black Hole |
| Rock | Vortex |
| Shaka | Torus Knot |
| L Gesture | DNA Helix |
| Fist | Particle Implosion Effect |

---

## Tech Stack & Architecture

| Component | Technology |
| :--- | :--- |
| **3D Engine & Shaders** | `three@0.146.0`, `EffectComposer`, `RenderPass`, `ShaderPass`, `UnrealBloomPass` |
| **Computer Vision** | `@mediapipe/hands`, `@mediapipe/camera_utils`, `@mediapipe/drawing_utils` |
| **UI & Icons** | Tailwind CSS (CDN), Lucide Icons |

---

## Project Structure

```text
HoloCore-v3.1/
├── index.html          # Complete Three.js + MediaPipe Hands WebGL application
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

---

## Getting Started / Local Setup

> **Note:** Browsers require a secure context (`localhost` or `HTTPS`) to grant webcam access for MediaPipe Hands. Serve the file with a local HTTP server rather than opening `file://` directly.

```bash
git clone https://github.com/bishalsarkar246800-spec/HoloCore-v3.1.git
cd HoloCore-v3.1

# Start a lightweight local HTTP server
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080) and allow camera access when prompted.

---

## License

Licensed under the [MIT License](LICENSE).

---

## Author

**Bishal Sarkar**  
GitHub: [@bishalsarkar246800-spec](https://github.com/bishalsarkar246800-spec)
