# Vortex Surf: Tunnel Rush

360° tunnel-surfing racer. Designed by Neil, built with Monty on Meta, Grok, Claude, ChatGPT & Gemini.

Play: enable GitHub Pages for this repository, then open the Pages URL and install from Chrome (Add to Home Screen) for fullscreen offline play.

## v62 polish (local `swarm-polish` branch)

- Removed competing automatic fullscreen patches and the forced launch gate.
- Fullscreen now starts only from an explicit Full screen control.
- Kept the existing scrollable menu layout for small viewports.
- Bumped the service-worker cache to `vortex-surf-v62`.

QA: inline scripts pass `node --check`; Chromium smoke tests passed at 1280×720,
1280×520, 390×844, and 844×390 with no page errors or startup fullscreen warnings.


## Graphics workstream

See `graphics/index.html` for the offline graphics gallery and `graphics/manifest.json` for the complete asset catalogue. The pack includes ten new ship/boss key-art PNGs, the audited embedded art and textures, twelve derived track cards and corrected PWA icons. The corrected icons are integrated into the app manifest and service worker.
