# ❄️ Christmas Globe — Interactive 3D & Hand-Tracking AR

A single-file, zero-server interactive 3D Christmas Snow Globe powered by **WebGPU / WebGL2 (Three.js)** and **on-device MediaPipe hand tracking**. Works on both desktop and mobile browsers — no install required.

🌐 **Live Demo:** https://kevin81132.github.io/christmas-globe/

---

## ✨ Modes & Features

### 1. Studio Mode (Desktop & Mobile)
- **Classic Village Snow Globe**: Handcrafted snow-dusted pine tree, cozy glowing log cabin, animated miniature holiday train, handcrafted snowman, luminous white-and-gold reindeer, gift boxes, warm streetlamps, and a still Milky Way + Aurora Borealis night sky.
- **Particle Tree Forest Toggle (`Particle Tree` button / `T`)**: Morph the globe interior into a 56,000-particle (`30,000` on mobile) pure-GPU hollow-shell icy-silver Christmas tree forest with 5 particle trees, concentric mirror-ice rings, metallic ornaments, and pure-particle 3D 5-pointed stars.
- **Interactive Effects**:
  - **Light the Tree (`L`)**: Drag the floating golden star to the treetop (or tap the button) to launch a rising golden light spiral, treetop starburst, and festive lights.
  - **Snowstorm (`S`)**: Swirl snowfall inside the globe and summon a shimmering crystal snowflake constellation.
  - **Fireworks (`B`)**: Launch multi-color chrysanthemum fireworks with festive audio cues.
  - **Greetings**: Create a personalized Merry Christmas card with a shareable link & QR code.

### 2. Camera AR Mode (Desktop & Mobile)
- Places a compact **bottom-right live Camera PiP** with a real-time 21-point golden hand skeleton overlay while keeping the starry Aurora backdrop around the 3D globe.
- Smoothly tracks your hand to summon, move, scale, and rotate the globe, pick up the star, shake for a snowstorm, or make a two-hand heart.

### 3. Palm Magic Mode ✨ *(Mobile Only)*
- **Full-screen live rear-camera AR** (with a one-tap front/rear camera flip button) that summons a **22,000-particle sculpted 3D Christmas tree** hovering directly above your hand — no glass sphere, no base.
- **Hand Gesture Choreography**:
  1. **Closed fist**: Gathers particles into a glowing golden energy orb with orbiting stardust rings right above your hand.
  2. **Open palm**: Erupts bottom-to-top into a 11-tier sculpted emerald pine particle tree with frosted snow tips, ruby/gold baubles, a blazing 5.4-turn golden spiral light ribbon, and a radiant 5-pointed star topper.
  3. **Keep palm open / wave**: Disperses outer particles outward into twinkling 4-point stars (`✦`), fine fairy dust, and subtle golden bokeh across your live camera view.
  4. **Close fist again**: Pulls the dispersed sparkles smoothly back into a glowing miniature tree (hold fist to condense back into the golden orb).
  5. **Pinch (or tap `Magic Pulse`)**: Fires a blazing golden light wave up the spiral ribbon and toggles stardust dispersion.

### 4. Cinema Mode
- Automated cinematic holiday sequence with camera choreography, music box audio, snowfall, and lighting ceremony.

---

## 🎮 Quick Controls

| Action | Desktop | Mobile / Hand AR |
| --- | --- | --- |
| Rotate / Zoom | Drag / Scroll | Drag / Pinch-zoom / Move & twist palm |
| Snowstorm + Snowflake | `S` or **Snowstorm** | Shake hand or tap **Snowstorm** |
| Light the Tree / Magic Pulse | `L` or **Light the Tree** | Drag/pinch star or tap **Magic Pulse** |
| Fireworks | `B` or **Fireworks** | Tap **Fireworks** |
| Particle Tree Forest | `T` or **Particle Tree** | Tap **Particle Tree** |
| Wishing Meteors | `V` or press & hold | Peace sign (`✌️`) or press & hold |
| Hide UI / Fullscreen / Mute | `H` / `F` / `M` | Double-tap screen / Toolbar icons |
| Reset | `R` | Tap Reset icon |

---

## 📱 Sharing on WhatsApp & WeChat

Because Camera AR and Hand Tracking require **HTTPS**, always share the **web link** rather than sending `index.html` as a file attachment:
- **WhatsApp**: Tap the link directly — opens with full 3D & Camera AR support.
- **WeChat**: Tap the link for 3D Studio & Particle Tree; for **Camera AR / Palm Magic**, tap **`···` → Open in Browser (Safari / Chrome)** for full camera & WebGPU support.

---

## 🚀 Running Locally

Everything (Three.js WebGPU/WebGL2 renderer, shaders, audio synthesizer, and MediaPipe hand-tracking assets) is bundled inside [`index.html`](./index.html). Serve it over HTTP/HTTPS (do not open via `file://` if using Camera AR):

```bash
python3 -m http.server 8000
# Open http://127.0.0.1:8000/
```

---

## 🛠️ Architecture Highlights

- **Single-file bundle**: Zero external runtime CDN dependencies — loads fast and works offline once cached.
- **GPU-first hand tracking**: Runs MediaPipe `HandLandmarker` inside a dedicated Web Worker with GPU delegate + automatic CPU fallback and optical-flow motion bridging.
- **Mobile-optimized rendering**: Pure-GPU `StaticDrawUsage` instanced particle fields, 4× MSAA, adaptive 4-mip bloom, hardware-composited `<video>` AR backdrop (zero per-frame video texture uploads), and automatic pixel-budget scaling.
