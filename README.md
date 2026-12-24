# LAST HUMAN — Operation Dead Signal

A browser-playable, first-person sci-fi campaign prototype. In 2045, alien forces have occupied an orbital mothership. ECHO-01 must breach the security wing, secure an assault rifle, defeat the Warden and destroy the command core.

## Play online

https://s44910470-ctrl.github.io/last-human/

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Aim / look |
| Left click | Fire (hold for full-auto rifle) |
| Right click | Aim down sights |
| R | Reload |
| Shift | Sprint |
| C | Crouch |
| Space | Jump |
| 1 | M9 pistol |
| 2 | M4 assault rifle (after armoury pickup) |
| G | Frag grenade |
| F | Interact / pick up |
| Esc | Pause |

## Campaign systems

- First-person view model, tactical sleeve/glove, imported M9 and M4 3D models, recoil, ADS, muzzle flash and reload support.
- Organic alien model plus a rigged, animated heavy creature for the Warden encounter.
- Enemy waves, pursuit/strafe behaviour, ranged acid attacks, boss projectiles, headshot damage, grenades and pickups.
- Mothership security corridor, armoury, reactor access and command chamber.
- Health, armour/shield, ammo, minimap, objective tracking, radio comms and mission results.
- Streaming asset loader with a timeout and procedural fallbacks if a third-party model host is unavailable.

## Run locally

The site loads Three.js from jsDelivr and model assets from their credited hosts, so use an internet-connected browser. For local testing, serve this folder through a web server; do not open the HTML directly as a file URL.

For example, run: python -m http.server 8000

Then open http://localhost:8000.

## Assets and licenses

See CREDITS.md for model sources and attribution. The CC0 models can be reused under their respective source listings. The Blind Stalker model is CC BY 4.0 and must retain its attribution.

## Scope

This is an expanded browser FPS prototype, not a commercial AAA / Call of Duty production. The alien assets are a mix of a static CC0 creature and a separately rigged animated heavy creature; human first-person arms, ship architecture, effects, and much of the gameplay code are procedural. External models are loaded at runtime, not copied into this repository.
