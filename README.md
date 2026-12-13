# HIGH-POWER-UFO
# 🛸 HIGH POWER: UFO Protocol

**HIGH POWER** is a fast-paced, twin-stick arcade space shooter where you pilot the last surviving UFO against the Hive. Featuring 15 distinct levels, 15 massive boss fights, and a deep progression system, the entire game is built in a **single HTML file** with **zero external image or audio assets**. Every sprite, particle, and sound wave is generated procedurally via Canvas 2D and the Web Audio API.

🎮 **[Play the Game Live Here]** *(https://himjyoti2026kumar-sys.github.io/HIGH-POWER-UFO/)*

![Game Banner](https://img.shields.io/badge/Genre-Twin--Stick%20Shooter-cyan?style=for-the-badge) ![Engine](https://img.shields.io/badge/Engine-Canvas2D%20%2B%20WebAudio-orange?style=for-the-badge) ![Assets](https://img.shields.io/badge/External_Assets-ZERO-brightgreen?style=for-the-badge)

---

## 🌟 Key Features

*   **100% Procedural Art:** No PNGs, no JPGs. Every enemy, boss, explosion, and the nebula background are painted pixel-by-pixel using custom Canvas 2D drawing routines.
*   **15 Unique Bosses:** From the spawning sacs of the *Brood Mother* to the poison-gas wake of the *Void Serpent* and the multi-phase *Hive Overmind*.
*   **Deep Combat & Progression:** 
    *   **Clone Matrix:** Deploy AI clones that inherit your build, dodge, and fight alongside you.
    *   **Mimic Core:** Steal boss attack patterns and turn them against the swarm.
    *   **Aegis, Nova, Warp Dash, and Overdrive** abilities.
*   **Dynamic Threat Scaling:** The game adapts. Stage 7 triggers "Hive Overdrive" (3x threat), and Level 11+ triggers "Hive Ascendant" (massive boss buffs).
*   **True Twin-Stick Mobile Support:** Custom virtual joysticks with auto-orientation, portrait locking, and fullscreen API integration for mobile devices.
*   **Custom Art Bay:** Players can drag-and-drop their own images to replace any procedural sprite (including the background nebula) directly in the browser, utilizing custom background-keying algorithms.
*   **Web Audio Synthesis:** All sound effects and the dynamic ambient synth-pad soundtrack are synthesized in real-time using oscillators and noise buffers.

---

## 🕹️ Controls

### PC / Desktop
| Action | Keys |
| :--- | :--- |
| **Move** | `W A S D` or `Arrow Keys` |
| **Aim & Fire** | `Mouse` + `Left Click` (Hold) |
| **Warp Dash** | `Shift` or `Right Click` |
| **Overdrive** | `Q` (Requires 100% Power) |
| **Abilities** | `F` (Shield) · `V` (Nova) · `C` (Mimic) · `E` (Clone) |
| **Pause** | `Esc` or `P` |

### Mobile / Touch
*   **Left Thumb:** Virtual Joystick (Move)
*   **Right Thumb:** Virtual Joystick (Aim & Auto-Fire)
*   **On-Screen Buttons:** Warp, Surge, and unlockable abilities appear dynamically on the right side of the screen.

---

## 👨‍💻 About the Developer

**Himjyoti Kumar**  
*17-year-old Solo Developer | Guwahati, Assam, India*

I built **HIGH POWER** entirely from scratch to push the limits of what a single, dependency-free HTML file can achieve. From designing the 2.5D rendering engine (with dynamic depth-scaling, ground shadows, and rim lighting) to balancing the 15-boss threat curve and writing the custom audio synthesizer, every line of code was hand-crafted. 

---

## ⚙️ Technical Highlights

*   **Zero Dependencies:** No React, no Phaser, no Three.js, no external libraries. Pure Vanilla JS (ES5/ES6 compatible).
*   **Single File Architecture:** The entire game (HTML, CSS, JS, Art, Audio) lives in one `index.html` file (~100KB+ of pure logic).
*   **Custom 2.5D Renderer:** Implements Y-axis depth sorting, parallax dust layers, dynamic ground shadows, and specular rim lighting.
*   **State Machine & Entity Component logic:** Clean separation of player states, boss AI phases, and projectile pooling.

---

## 🚀 How to Run Locally

Because the game uses `localStorage` for saving progress and custom art, it is best run through a local server rather than opening the file directly (which triggers `file://` CORS restrictions in some browsers).

1. Clone this repository or download the `index.html` file.
2. Open your terminal in the folder containing the file.
3. Run a simple local server:
   * **Python 3:** `python -m http.server 8000`
   * **Node.js:** `npx serve`
4. Open your browser and navigate to `http://localhost:8000`.

---

## 📄 License

This project is created for educational and portfolio purposes. 
© 2026 Himjyoti Kumar. All rights reserved.
