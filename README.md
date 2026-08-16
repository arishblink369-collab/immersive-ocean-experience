# immersive-ocean-experience
An interactive 3D ocean experience built with HTML, CSS, JavaScript and Three.js.
#  Immersive Ocean Experience

An interactive 3D ocean experience built using **HTML, CSS, JavaScript and Three.js**.

This project takes the user on a visual journey from the surface of the ocean into the deep abyss. The experience includes a falling water drop, ocean waves, underwater particles, moving fish, interactive ripple effects, ambient audio and a glowing particle heart.

The complete project is built inside a single `index.html` file.

---

##  Experience Flow

```text
INITIALIZATION
      ↓
   DESCEND
      ↓
 WATER DROP
      ↓
    IMPACT
      ↓
 OCEAN SURFACE
      ↓
   DESCENT
      ↓
    ABYSS
      ↓
  HEART REVEAL
      ↓
   COLLAPSE
      ↓
    REVEAL
      ↓
 FINAL MESSAGE
```

The animation is controlled through different stages in the JavaScript state system, including `DROP`, `IMPACT`, `SURFACE`, `DESCENT`, `ABYSS`, `HEART`, `COLLAPSE` and `REVEAL`.

---

##  Features

* 🌊 Animated 3D ocean
* 💧 Falling water drop
* 🌊 Water impact and ripple effect
* 🌌 Underwater particle environment
* 🐟 Animated underwater fish
* 💚 Particle-based heart
* 🖱️ Mouse interaction
* 🌫️ Dynamic underwater fog
* ✨ Bloom effects
* 🌀 Screen distortion
* 🎧 Procedural ambient audio
* 🎨 Custom GLSL shaders
* 🎬 Multi-stage animation sequence
* 📱 Responsive WebGL canvas

---

##  Project Layout

Everything is contained inside one file:

```text
immersive-ocean-experience/
│
├── index.html
└── README.md
```

`index.html` contains:

```text
HTML
 ├── Loading Screen
 ├── Start Button
 ├── Ocean Canvas
 ├── Main UI
 ├── Navigation
 ├── Final Message
 └── Audio Control

CSS
 ├── Page Layout
 ├── Loader Animation
 ├── UI Animation
 ├── Cursor
 └── Final Message Effects

JavaScript
 ├── Three.js Scene
 ├── Camera
 ├── Renderer
 ├── Audio
 ├── GLSL Shaders
 ├── Ocean
 ├── Particles
 ├── Fish
 ├── Heart
 ├── Animation States
 └── Mouse Interaction
```

---

## 🌊 Ocean & Shaders

The ocean uses a Three.js plane with a custom `ShaderMaterial`.

Procedural noise is used to change the ocean surface over time. Mouse position is also passed into the shader to create an interactive ripple around the cursor.

---

##  Particle System

The underwater environment contains **20,000 particles**.

The particles are created using `BufferGeometry` and a custom shader, allowing the scene to have a large number of moving points without creating thousands of separate mesh objects.

---

##  Underwater Fish

The abyss contains **100 fish** created using `InstancedMesh`.

Each fish has its own position and velocity, and the animation updates their movement during the abyss stage.

---

##  Particle Heart

The heart is created using thousands of points calculated from a mathematical heart shape.

The points are stored in a `BufferGeometry` and displayed using Three.js particles. The heart gradually becomes visible during the `HEART` stage.

---

## Post-Processing

The project uses Three.js post-processing:

* `EffectComposer`
* `RenderPass`
* `UnrealBloomPass`
* `ShaderPass`

These are used for bloom, screen distortion, ripple effects and the final collapse effect.

---

##  Audio

The project uses the browser's **Web Audio API** to generate ambient audio.

The audio system includes:

* Low-frequency ambient sound
* Slowly changing tones
* Underwater sound effects
* Water-drop impact sound
* Enable / mute control

Audio is initialized when the user starts the experience.

---

##  Interaction

The experience responds to mouse input.

Moving the mouse changes the ocean shader position, while clicking can trigger a ripple effect during specific stages of the experience.

---

##  Technologies Used

* HTML5
* CSS3
* JavaScript
* Three.js
* WebGL
* GLSL
* Web Audio API

Three.js and its post-processing modules are loaded through an import map in the HTML file.

---

##  How to Run

### Run Locally

1. Clone or download the repository.
2. Open `index.html`.
3. Click **DESCEND**.
4. Enable audio if required.

A modern browser with WebGL support is recommended.

### GitHub Pages

The project can be deployed using GitHub Pages.

Go to:

```text
Settings
   ↓
Pages
   ↓
Build and deployment
   ↓
Deploy from a branch
   ↓
main
   ↓
/ (root)
```

---

##  Project Goal

The goal of this project was to experiment with **interactive 3D web development** and explore how Three.js, WebGL shaders, particles, animation, audio and user interaction can be combined in a browser.

---

##  Author

**Arish**

Creative Web Development & Interactive 3D Experiments

---

## License

MIT License
