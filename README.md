# Spectre Overwatch
Browser gunship game (18+). `npm install`, then `npm run dev` to play locally or `npm run build` for one self-contained `dist/index.html`.
Mouse/WASD aim, left button or Space fire, wheel zooms in and out, right button or Z quick zoom, 1/2/3 guns, R reload, T camera, N ambient sound, F flares, P pause.
See ARCHITECTURE.md for modules and contracts. Missions: src/missions. Balance: src/missions/tuning.js, src/units/types.js, src/core/constants.js.
Tests (need Playwright): tools/clickthrough.mjs, tools/autoplay.mjs, tools/shot.mjs. Sounds to WAV: tools/render-audio.mjs.
Voices: `node tools/lines.mjs > lines.json`, then `python3 tools/voices.py lines.json <modeldir> <cachedir>` re-records all radio lines (Kokoro-82M, Apache-2.0). Change the cast in `CAST`. Run it again after editing radio text.

Seven missions, in play order: Salt Line, Green Ferry, Black Torch, Dust Lantern, Cold Anvil, Glass Canyon, Neon Tide (src/missions/*.js, plan in MISSIONS_PLAN.md). Terrains: src/world/{coast,jungle,refinery,desert,snow,city,miami}.js.
After changing terrain run `node tools/bakemap.mjs dist`. Difficulty batches: `RUNS=8 node tools/autoplay.mjs dist <id> rookie`.
