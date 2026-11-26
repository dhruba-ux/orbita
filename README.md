[README.md](https://github.com/user-attachments/files/35469869/README.md)
# ORBITA — Rotating Astrolabe Strategy Board Game

**ORBITA** is an original, browser-based abstract strategy board game played on a 3-ring concentric astrolabe. Built as a zero-build, single-file HTML5 Canvas application, it combines simple rules with shifting board geometry, drag-to-spin controls, synthesized Web Audio effects, and a tactical AI opponent.

> **Live Demo:** `https://<your-username>.github.io/orbita/` *(replace with your GitHub Pages or Netlify URL once deployed)*

## How to Play

Every turn consists of two steps:

1. **Place** one of your stones (**Sol** in gold or **Luna** in cyan) on any empty wedge of the 3-ring, 8-sector board (24 spaces total).

2. **Spin** any one ring (**Inner**, **Middle**, or **Outer**) by 1 notch clockwise (`CW`) or counter-clockwise (`CCW`).

### Winning Conditions

Be the first player to form either pattern:

* **Radial Ray:** 3 of your stones aligned along the same spoke across all three rings (Inner + Middle + Outer).

* **Orbital Arc:** 4 of your stones side-by-side along any single ring.

### Momentum Rule

You cannot immediately reverse the exact ring and direction your opponent just spun. Spinning a ring can also accidentally complete your opponent's winning line, so every rotation requires defensive awareness.

## Features

* **Two Game Modes:** Play solo against the built-in AI (**Casual** or **Tactician** difficulty) or pass-and-play locally in **2 Players** mode.

* **Tactile Controls:** Click/tap wedges to place stones, drag any ring directly on the canvas to spin it, use the side rotation buttons, or play with keyboard shortcuts (`1`–`3` + `←`/`→` to spin, `Z` to undo, `R` for a new game, `M` to mute).

* **Procedural Canvas Rendering:** High-DPI (`devicePixelRatio`-scaled) astrolabe graphics with smooth exponential ring-rotation easing, pop-in stone animations, and glowing victory alignments.

* **Synthesized Sound Engine:** Real-time Web Audio API chimes for stone placement, mechanical ring turns, and victory chords with no external audio files.

* **Responsive Layout:** Adapts cleanly across desktop, tablet, and mobile viewports.

## Technical Highlights

* **Polar-Coordinate Hit-Testing:** Maps pointer coordinates `(x, y)` to `(ring, sector)` indices using radial distance and normalized `atan2` angles, supporting both tap placement and angular drag gestures.

* **Ring Rotation Architecture:** Rotates the underlying ring arrays immediately while applying an inverse angular offset (`animOffsets[r]`) that decays smoothly to `0`, keeping logical win detection and hit-testing exact during animations.

* **Tactician AI Lookahead:** Evaluates all legal `(place, spin)` combinations (up to 144 per turn), prioritizes immediate placement or post-spin wins, avoids self-defeating spins, and checks whether the opponent has a 1-turn forced win on the resulting board.

* **Zero-Dependency Deployment:** Runs directly in any modern browser from a single `index.html` file (styled with Tailwind CSS via CDN).

## Running Locally & Deploying

### Run Locally

1. Download or clone the repository.

2. Open `index.html` (or `orbita.html`) directly in any modern web browser—no build step or server required.

### Deploy on GitHub Pages

1. Create a new public GitHub repository (e.g., `orbita`).

2. Rename `orbita.html` to `index.html` and upload `index.html` and `README.md`.

3. Open **Settings → Pages**, set **Source** to **Deploy from a branch**, choose `main` (`/ (root)`), and click **Save**.

4. Your playable game will be live at `https://<your-username>.github.io/orbita/`.
