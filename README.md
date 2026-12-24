# LAST HUMAN — Mothership Infiltration

A browser-playable first-person sci-fi shooter prototype. Survive the mothership security deck, fight alien hostiles with your M9 service pistol, and destroy the command core.

## Run locally
Open `index.html` from a local web server (recommended) because the game loads Three.js as an ES module from jsDelivr.

For example, with Python installed:
```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## Controls
- **WASD / Arrow keys** — Move
- **Mouse** — Aim
- **Left click** — Fire
- **R** — Reload
- **Shift** — Sprint
- **Space** — Jump
- **Esc** — Pause / resume
- **F** — Interact

## Publish with GitHub Pages
1. Open this repository's **Settings** tab.
2. Choose **Pages** in the left sidebar.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then click **Save**.
5. Open: https://s44910470-ctrl.github.io/last-human/

The first deployment can take a few minutes. The browser needs an internet connection to load Three.js from jsDelivr.

## Prototype scope
This is a playable prototype using procedural 3D geometry, lighting, a first-person pistol, alien enemies, health/ammo HUD, and a command-core objective. It is not a photorealistic AAA production.
