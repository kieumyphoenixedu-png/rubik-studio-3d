# 🧩 Rubik Studio 3D

**Free interactive 3D Rubik’s Cube solver & trainer for 11 twisty puzzles — runs directly in your browser on Web & Mobile (zero installation).**

🌐 **Live App:** [https://rubik-studio-3d.pages.dev/](https://rubik-studio-3d.pages.dev/)

![Rubik Studio 3D Preview](public/og-cover.png)

---

## ✨ Highlights / Tính năng nổi bật

- **11 Interactive 3D Twisty Puzzles:**
  - Cubes: `2×2`, `3×3`, `4×4`, `5×5`
  - Variants: `Pyraminx`, `Skewb`, `Ivy Cube`, `Dino Cube`, `Megaminx`, `Kilominx`, `Kilominx Void`
- **Dual 3×3 Solve Modes:**
  - ⚡ **Fast Solve (Kociemba):** Optimal ~20-move solutions.
  - 🎓 **Layer-by-Layer Trainer:** 6 structured stages with clear Vietnamese & English explanations for every single move.
- **Smart Browser Camera Scanner:**
  - Scan 6 faces on phone camera or laptop webcam (auto mirror-aware turn directions).
  - Supports **Carbon-Fiber Rim Cubes** (`Carbon Rim` mode) and even cubes (`2×2`, `4×4`).
  - Free-paint 3D/2D color editor with 40-step **Undo (`Ctrl+Z`)**.
- **7 Custom Procedural 3D Materials:**
  - Brushed Alloy *(default)* · Speedcube UV · Cyber Carbon *(polygon-contour glowing neon)* · Gem Cut · Classic 1980 · Toy Brick *(3D molded studs on all variants)* · Clear Acrylic.
- **Hands-On Real-Cube UX:**
  - Sculpted 3D ribbon chevron arrows (twin chevrons for 180° double turns).
  - 1-finger swipe-to-turn on all 11 puzzles.
  - Selectable speed presets (`🐢 0.4×` hands-on pace up to `2.0×`) + bilingual `VI / EN` voice step reader.

---

## 🔗 Quick Puzzle Links

| Puzzle | Tiếng Việt | English |
| :--- | :--- | :--- |
| **3×3 Cube** | [Giải Rubik 3×3 Online](https://rubik-studio-3d.pages.dev/giai-rubik-3x3/) | [3×3 3D Solver](https://rubik-studio-3d.pages.dev/en/3x3-solver/) |
| **4×4 Revenge** | [Giải Rubik 4×4 Online](https://rubik-studio-3d.pages.dev/giai-rubik-4x4/) | [4×4 3D Solver](https://rubik-studio-3d.pages.dev/en/4x4-solver/) |
| **Pyraminx** | [Giải Pyraminx 3D](https://rubik-studio-3d.pages.dev/giai-pyraminx/) | [Pyraminx 3D Solver](https://rubik-studio-3d.pages.dev/en/pyraminx-solver/) |
| **Skewb** | [Giải Skewb 3D](https://rubik-studio-3d.pages.dev/giai-skewb/) | [Skewb 3D Solver](https://rubik-studio-3d.pages.dev/en/skewb-solver/) |
| **Megaminx** | [Giải Megaminx 12 Mặt](https://rubik-studio-3d.pages.dev/giai-megaminx/) | [Megaminx 3D Solver](https://rubik-studio-3d.pages.dev/en/megaminx-solver/) |
| **Camera Scan** | [Quét Camera Giải Rubik](https://rubik-studio-3d.pages.dev/quet-camera-rubik/) | [Camera Cube Scanner](https://rubik-studio-3d.pages.dev/en/camera-solver/) |

---

## 🛠️ Tech Stack

- **Frontend:** React 19 + TypeScript + Vite 8
- **3D Engine:** Three.js (`MeshPhysicalMaterial`, procedural PBR textures, zero-flicker atomic pivot turns)
- **Hosting:** Cloudflare Pages (`https://rubik-studio-3d.pages.dev`)

## 🚀 Local Development

```bash
npm install
npm run dev
npm run build
```

## 📩 Contact / Licensing & Acquisition

Interested in licensing, custom branding, partnerships, or acquiring **Rubik Studio 3D**?  
📧 Email: **nguyenayres88@gmail.com**

---

## 📄 License

MIT License — free for personal and educational use.
