# HoloCore v3.1 – Hand Gesture Controlled 3D Particle Visualizer

HoloCore v3.1 is an interactive **hand gesture controlled 3D particle visualization system** built using **Three.js, WebGL shaders, and MediaPipe Hands**.

The system renders **65,000 particles** in real time and morphs them into different geometric and mathematical structures based on detected hand gestures.

The project demonstrates how **computer vision and real-time 3D graphics** can be combined to create futuristic gesture-based interfaces in the browser.

---

# Demo

The application uses your webcam to detect hand gestures and transform particle structures instantly.

Allow camera access when prompted.

---

# Features

• Real-time hand gesture recognition using MediaPipe  
• 65,000 GPU accelerated particles rendered with WebGL  
• Smooth particle morphing between complex shapes  
• Multiple gesture-based visualizations  
• Dynamic glow and bloom visual effects  
• Mouse-based rotation and zoom controls  
• Gesture stabilization for accurate recognition  
• Futuristic UI design with Tailwind CSS

---

# Gesture Controls

| Gesture | Visualization |
|-------|-------|
| 👌 OK | Sphere |
| 🖐 Open Hand | Galaxy |
| 🖖 Four Fingers | Tesseract |
| 🤟 Spider-Man | Hourglass |
| ✌️ Two Fingers | Saturn |
| ☝️ One Finger | Black Hole |
| 🤘 Rock | Vortex |
| 🤙 Shaka | Torus Knot |
| 👆 L Gesture | DNA Helix |
| ✊ Fist | Particle Implosion Effect |

---

# Technologies Used

- **Three.js** – 3D rendering engine
- **WebGL / GLSL** – custom particle shaders
- **MediaPipe Hands** – hand tracking and gesture detection
- **Tailwind CSS** – UI styling
- **JavaScript (ES6)** – application logic

---

# How It Works

1. Webcam input is captured using MediaPipe.
2. MediaPipe detects hand landmarks and finger positions.
3. Gestures are classified based on finger combinations.
4. Each gesture maps to a specific particle structure.
5. Custom GPU shaders smoothly morph particles into the new shape.

---

# Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/holocore.git
