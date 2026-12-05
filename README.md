# Kerr General Relativistic Black Hole Ray Tracer

An interactive, real-time 3D spinning black hole simulation powered by **exact Kerr-Schild General Relativity** and **WebGL2**. Explore curved spacetime in first person on a laptop or phone, watch nearby spiral galaxies stretch into Einstein rings, and see how extreme gravity bends light and slows down time.

### Run the Simulation (No Local Setup Required)

* **Web App (Instant Browser Launch):** **[Launch Live on GitHub Pages](https://alirezaghasri.github.io/blackhole-sim/)**
* **Phone / No Local System (Google Colab):** Tap the badge below to launch the touch-friendly notebook directly in Google Colab—just tap **Play** on the cell, no PC or installation needed.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AlirezaGhasri/blackhole-sim/blob/main/Kerr_Black_Hole_Simulation.ipynb)

*(If your notebook is hosted on Google Drive instead of this repository, replace the badge URL above with your Google Colab share link.)*

![Kerr Black Hole Ray Tracer Preview](preview.png)
![Kerr Black Hole Ray Tracer Preview](preview.png)
![Kerr Black Hole Ray Tracer Preview](preview.png)
![Kerr Black Hole Ray Tracer Preview](preview.png)
---

## Key Features

* **Exact Kerr-Schild Geodesic Integration:** Traces light rays backward in time through spinning Kerr spacetime ($G = c = M = 1$) using 4th-order Runge-Kutta (RK4) integration of Hamilton's equations—producing a perfectly symmetric circular shadow at $a = 0$ and the true D-shaped frame-dragged shadow as spin approaches $a/M \to \pm 0.99$.
* **Relativistic Accretion Disk:** Analytically intersects the equatorial midplane to resolve crisp primary, secondary, and higher-order photon rings with zero stepping artifacts. The inner disk edge dynamically tracks the exact **ISCO radius** $r_{\text{ISCO}}(a)$, shaded with a Novikov-Thorne thermal profile and exact relativistic frequency shift $g$.
* **Deep-Space Skybox & Lensed Galaxies:** Three procedural 3D spiral galaxies, a dusty Milky Way plane, and multi-scale spectral stars that distort into gravitational arcs and Einstein rings as you orbit.
* **Phone & Low-Spec Friendly:** Automatically detects mobile, integrated, or discrete GPUs at startup to tune resolution scale and ray-marching steps, with full multi-touch orbit and pinch-to-zoom controls in Google Colab.
* **Custom Optics & Soundtrack:** Switch live between Planck Blackbody, Quasar Cyan/Violet, Crimson Nova, Emerald Plasma, or a Custom Tint, with HDR bloom glow and optional background music support.

---

## Running on Your Phone via Google Colab

If you do not have a desktop computer or local coding environment, use the **Open in Colab** badge at the top of this page:

1. Tap **Open in Colab** on your phone (or any browser).
2. Tap the **Play** button on the simulation form (keep the runtime on standard **CPU**—the WebGL2 ray tracer runs on your phone's GPU, so you will not hit Colab GPU quota limits).
3. Drag with **one finger** to orbit the black hole, **pinch with two fingers** to zoom closer to the event horizon, and tap **Controls** in the top-right corner to adjust spin, colors, or bloom.

---

## Controls & Help

### Phone / Touch Controls (Colab & Mobile)

| Gesture / Button | Action |
| :--- | :--- |
| **1-Finger Drag** | Orbit around the black hole (or look around in Free Flight mode) |
| **2-Finger Pinch** | Zoom closer to or farther from the event horizon |
| **Controls Button** | Open or collapse the physics & palette menu |
| **Auto-Orbit** | Hands-free cinematic orbit |
| **Save PNG** | Download a clean snapshot of the viewport |

### Desktop Controls (PC / Laptop)

| Input | Action |
| :--- | :--- |
| **W / A / S / D** | Fly forward, left, backward, and right |
| **Space / E** | Move vertically up |
| **Shift / Q** | Move vertically down |
| **Mouse Drag** or **FPS Mouse** | Look around in 360 degrees |
| **Mouse Scroll** | Adjust flight speed (or zoom in Orbit mode) |
| **R** | Reset camera to starting position |
| **H** | Hide / show all menus for clean screenshots |

**Troubleshooting:**
* **Low FPS on a phone or older laptop?** Open the controls menu and lower **Res Scale** (e.g., `0.50`) and **Ray Steps** (e.g., `120–150`).
* **Blank screen or WebGL2 error?** Enable **Hardware / Graphics Acceleration** in your browser settings (`chrome://settings/system` or `edge://settings/system`) and reload.

---

## The Physics Behind It (No Physics Degree Required)

A black hole packs so much mass into a small region that it warps the fabric of spacetime itself. Because light always travels along the straightest possible path through curved spacetime (a *null geodesic*), gravity bends light rays like an invisible glass lens.

* **Why does the glowing disk wrap over the top and bottom?**
  The accretion disk is actually flat like Saturn's rings. You are seeing the *back* of the disk behind the black hole: gravity bends light from the far side up and over the top (and down underneath the bottom) directly toward your camera.
* **Why is one side brighter and bluer than the other?**
  This is **Relativistic Doppler Beaming**. Superheated plasma orbits at a substantial fraction of the speed of light. Gas whipping *toward* you has its light waves compressed (appearing hotter, bluer, and much brighter), while gas moving *away* from you has its light stretched (appearing dimmer and redder).
* **What changes when you drag the Spin ($a/M$) slider?**
  At `Spin = 0.00` (a non-rotating Schwarzschild black hole), the shadow is a perfect circle and the closest stable orbit (**ISCO**) sits at $6\,M$. As you spin the black hole up toward `+0.99`, spacetime itself gets dragged around with it (*frame-dragging*): the event horizon shrinks, the accretion disk pulls dramatically closer to the hole, and the shadow flattens slightly on the approaching side into a D-shape.
* **What is the "Lapse ($\alpha$)" number in the HUD?**
  Strong gravity slows down time. Far from the black hole, $\alpha$ is close to `1.0000` (normal clock rate). As you fly toward the event horizon, $\alpha$ drops toward `0`—meaning time runs noticeably slower at your ship than for an observer far away.

---

## Rendering Pipeline

Every frame executes directly on the device's GPU with zero external textures:

1. **Hardware Auto-Detection (JavaScript):** Reads the WebGL2 renderer, thread count, and viewport size at startup to pick a safe starting profile (`MOBILE`, `LOW`, `MEDIUM`, or `HIGH`) and checks for 16-bit floating-point HDR framebuffer support (`RGBA16F` with automatic `RGBA8` fallback).
2. **Curved-Spacetime Ray Initialization & Geodesic Integration (Pass 1 — Fragment Shader):** Orthonormalizes the camera triad against the curved spatial Kerr-Schild metric $\gamma_{ij} = \delta_{ij} + 2H l_i l_j$ and integrates exact null geodesics via RK4, analytically intersecting the $z = 0$ equatorial accretion disk and sampling the procedural galaxies/starfield on escape.
3. **Separable Bloom Glow (Passes 2 & 3):** Extracts high-luminance plasma from the disk and photon ring and applies horizontal and vertical Gaussian blur passes at half resolution.
4. **ACES Filmic Composite (Pass 4):** Merges the sharp ray-traced HDR scene with the bloom halo, applies ACES filmic tone mapping and subtle lens vignette, and gamma-corrects to display sRGB.
