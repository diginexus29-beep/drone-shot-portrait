<h1 align="center">🚁 Drone Shot Portrait</h1>
<p align="center"><b>A cinematic, drone-style animated portrait with real-time water ripples on touch.</b></p>
<p align="center">
  <a href="https://diginexus29-beep.github.io/drone-shot-portrait/"><img src="https://img.shields.io/badge/▶%20Live%20Demo-Open-7c3aed?style=for-the-badge" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/HTML5-Canvas-e34f26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5 Canvas" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-f7df1e?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

---

## ✨ What it does
- **Drone camera move**: the camera starts close on the face, then rises, orbits and pulls back to reveal the full photo, in a smooth loop.
- **Recording HUD**: a blinking REC dot plus live altitude and speed readouts, like real drone footage.
- **Water touch effect**: tap, click or drag on the photo to send water ripples across it (height-field wave simulation with light shimmer on the crests).
- **Responsive**: full-screen on phones, centered cinematic frame on desktop.
- **Zero dependencies**: one HTML file and one photo. No frameworks or build step.

## 🚀 Run it locally
```bash
git clone https://github.com/diginexus29-beep/drone-shot-portrait.git
cd drone-shot-portrait
python -m http.server 8000
# open http://localhost:8000
```

## 🎛️ Customise
| Setting | Where | What it changes |
|---|---|---|
| `PHOTO` | `index.html` | Your photo file name |
| `FACE` | `index.html` | Where the face sits in the photo (0–1) |
| `PERIOD` | `index.html` | Seconds for one full fly-out and back |
| Name / role text | `index.html` | The caption at the bottom |

## 🧠 How the water works
Each frame the page:
1. draws the photo with the drone camera transform on an off-screen canvas,
2. updates a 2D wave height-field (`new = avg(neighbours) − previous`, with damping),
3. shifts every pixel by the wave slope and adds a highlight, which makes it look like light bending through water.

---
<p align="center">Built by <a href="https://www.linkedin.com/in/farhin-israili-938b07443"><b>Farhin Israili</b></a> · AI Engineer & Application Developer · Dubai</p>
