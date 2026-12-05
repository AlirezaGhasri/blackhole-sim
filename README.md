# Relativistic Black Hole Ray Tracer

An interactive, real-time 3D black hole simulation running directly in your web browser via **WebGL2**. Fly freely around a spinning black hole in first person, watch nearby spiral galaxies warp into Einstein rings, and explore how extreme gravity bends light and slows down time.

### **[Launch Live Simulation](https://alirezaghasri.github.io/blackhole-sim/)**
*(Replace `blackhole-sim` with your exact repository name if different.)*

![Black Hole Ray Tracer Preview](preview.png)

---

## Key Features
* **Real-Time Gravitational Lensing:** Traces light rays through curved spacetime using 4th-order Runge-Kutta (RK4) geodesic integration.
* **Volumetric Accretion Disk:** Procedurally generated, swirling plasma with relativistic Doppler beaming and blackbody color temperature.
* **Lensed Galaxies & Starfield:** Three procedural 3D spiral galaxies and a multi-layered starfield that distort into gravitational arcs and Einstein rings as you orbit.
* **Customizable Ray Palettes:** Switch live between Realistic Blackbody, Quasar Cyan/Violet, Crimson Nova, Emerald Plasma, or a Custom Color Picker.
* **Adaptive Hardware Tuning:** Automatically detects your GPU and system tier at startup to balance visual quality and smooth frame rates.

---

## Controls & Help

| Input | Action |
| :--- | :--- |
| **W / A / S / D** | Fly forward, left, backward, and right |
| **Space / E** | Move vertically up |
| **Shift / Q** | Move vertically down |
| **Mouse Drag** or **FPS Mouse** | Look around in 360 degrees |
| **Mouse Scroll** | Increase or decrease flight speed |
| **Auto-Orbit** | Hands-free cinematic orbit around the black hole |
| **R** | Reset camera to starting position |
| **H** | Hide / show all menus for clean screenshots |

**Troubleshooting:**
* **Low FPS?** Lower the **Res Scale** and **Ray Steps** sliders in the top-right panel.
* **Blank screen or WebGL2 error?** Make sure **Hardware Acceleration** is enabled in your browser settings, and try opening the link in Chrome, Edge, or Firefox.

---

## The Physics Behind It (No Physics Degree Required)

A black hole is a region of space where gravity is so strong that it curves the fabric of spacetime itself. Because light always follows the straightest possible path through spacetime, extreme curvature forces light to bend like a lens.

* **Why does the glowing ring wrap over the top and bottom?**
  The accretion disk is actually flat, like Saturn's rings. You are seeing the *back* of the disk behind the black hole: gravity bends light coming from the far side up and over the top (and down underneath the bottom) directly toward your eyes.
* **Why is one side brighter and bluer than the other?**
  This is **Relativistic Doppler Beaming**. The superheated gas orbits the black hole at a huge fraction of the speed of light. Gas whipping *toward* you has its light waves compressed (appearing brighter and shifted toward blue/white), while gas moving *away* from you has its light stretched (appearing dimmer and redder).
* **What is the dark circle in the center?**
  That is the **black hole shadow**, bordered by the **photon sphere**—a razor-thin region where light can actually orbit the black hole in circles before escaping or falling past the **event horizon** (the point of no return).
* **What is the "Time Dilation ($\gamma^{-1}$)" number in the HUD?**
  According to Einstein's General Relativity, strong gravity slows down time. Far away from the black hole, $\gamma^{-1}$ is close to `1.0000` (normal time). As you fly closer to the event horizon, that number drops toward `0`—meaning your clock ticks much slower than a clock far away in space.

---

## Rendering Pipeline

Because everything runs on your GPU inside a single HTML file, no external textures or servers are needed. Every frame passes through four stages:

1. **Hardware Auto-Detection (JavaScript):** Inspects the WebGL2 GPU renderer, CPU thread count, and screen resolution to pick a safe starting profile (`LOW`, `MEDIUM`, or `HIGH`).
2. **Geodesic Ray Marching (Pass 1 — Fragment Shader):** Fires one virtual light ray per pixel and bends it step-by-step using RK4 integration of the Schwarzschild null geodesic equation ($\ddot{\mathbf{r}} = -\frac{3}{2} R_s h^2 \mathbf{r} / r^5$) plus a Kerr frame-dragging term. Along the path, it accumulates volumetric plasma from the accretion disk and samples the procedural galaxies/starfield if the ray escapes.
3. **Separable Bloom Glow (Passes 2 & 3):** Extracts the brightest pixels from the accretion disk and photon ring, then blurs them horizontally and vertically at half resolution.
4. **Filmic Composite (Pass 4):** Combines the sharp ray-traced scene with the soft bloom glow, applies ACES filmic tone mapping (preventing bright plasma from clipping to flat white), and outputs the final frame.
