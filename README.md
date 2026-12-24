# LAST HUMAN — Operation Dead Signal

**Build 06 · Airlock 09 Breach**

A browser-playable sci-fi action-shooter prototype with a third-person over-the-shoulder camera. The opening encounter is staged as a wide mothership airlock firefight: ECHO-01 and Bravo squad push through the chamber toward the security wing.

## Play online

https://s44910470-ctrl.github.io/last-human/

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Aim / look |
| Left click | Fire |
| Right click | Aim / tighter shoulder camera |
| R | Reload |
| Shift | Sprint |
| C | Crouch |
| Space | Jump |
| 1 | M9 pistol |
| 2 | M4 assault rifle |
| G | Frag grenade |
| F | Interact / pick up |
| Esc | Pause |

## Build 06 changes

- Rebuilt the opening as **Airlock 09**, with a wide industrial chamber, blast-door portal, overhead structure, practical amber lighting, cold door spill, floor detail, smoke sheets and intermittent sparks.
- Switched from first-person to a **third-person over-the-shoulder camera**, with a closer aim mode.
- Added a CC0 detailed armored cyborg operator model, a procedural tactical fallback, two squadmate clones, a downed trooper, ally muzzle flashes and tracer fire.
- Added world-space weapon flash and lighting for the player, while retaining the combat loop, alien waves, boss encounter, pickups, HUD, minimap and command-core objective.
- Kept a streaming loader and procedural fallbacks for external 3D assets.

## Important scope note

This is a more cinematic third-person browser FPS prototype, **not a photorealistic Call of Duty / AAA production**. The CC0 operator model is a static mesh; the character's movement is represented with procedural bob and lean, not a full skeletal run, cover, reload or hit-reaction animation set. Squadmates are visual support clones with simple firing behavior, not a complete squad-command AI. The ship set and many effects are procedural Three.js geometry/materials. External models load at runtime, so the browser needs an internet connection.

## Run locally

Serve this folder over HTTP (do not open the HTML as a `file://` URL). With Python installed:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Asset credits

See [CREDITS.md](CREDITS.md). Assets are loaded from their publishers' hosts and are not copied into this repository. Check the linked source pages for current terms before redistributing model files.
