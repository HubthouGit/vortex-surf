# Vortex Surf — Graphics Workstream

## Contents

- `generated/` — 10 full-resolution AI-generated key-art PNGs: four ships and six bosses.
- `source/` — 20 assets extracted from the game's embedded graphics: eight cinematic images, two sprites and ten tunnel textures.
- `assets/` — web-friendly copies, twelve derived track cards and three PWA icon variants.
- `index.html` — offline gallery with embedded thumbnails.
- `manifest.json` — asset catalogue, source and integration notes.

## Game mapping

Ships: Apex Razor, Solar Manta, Phantom Fang, Void Reaper.
Bosses: Cinder Maw, Void Sentry, Crimson Hydra, Solar Tyrant, Null Emperor, Horizon Warden.
Tracks: the twelve BIOMES entries in `index.html`, using their actual palette and texture index.

## Integration status

The corrected icon set is referenced by the root `manifest.json` and cached by `sw.js`.
The new key art and derived track cards are review assets; the live gameplay renderer still uses its original embedded artwork. This avoids replacing tileable textures or canvas-drawn bosses without visual and runtime verification.

## Verification

- Gallery browser check: 45 cards, 0 broken images, 0 page errors.
- Game browser check: clean load, no startup fullscreen overlay, no page errors.
- Manifest JSON, service-worker syntax, SVG XML and diff whitespace checks pass.

## Rebuild

The gallery is self-contained and works without a network connection. The ZIP contains the complete graphics pack.
