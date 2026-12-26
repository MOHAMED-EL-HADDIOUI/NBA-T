# AGENTS.md

NBA-T (renamed from RIMLIGHT) is a 3-on-3 streetball browser game, but this repo is a **prebuilt static export**, not source. There is no package.json, build step, tests, lint, or git history; `assets/` is minified Vite output with content-hashed filenames.

## Layout and wiring

- Entrypoint: `index.html` loads `assets/index-7IR6YfCS.js` + `assets/index-D04asImT.css`.
- Main bundle dynamically imports sibling chunks by exact hashed name: `base-*`, `data-*` (move/animation data), `acts-*`, court worlds (`assets/<court-id>-<hash>.js`), and prop modules. Renaming or replacing a chunk requires updating every importer; there are no source maps.
- The neon wordmark and splash logo share one geometry source: glyph rings in the bundle (`Eqt`), assembled by `Iqt` with two light tubes. Glyphs exist for `N B A T R M L G H` and `-` (`1`/`2` in the sequence are tube placeholders). Changing the name again needs new rings in `Eqt` plus regenerated splash paths and `viewBox` in `index.html`; `.title-word`/`.menu-word` widths in `assets/index-D04asImT.css` are tuned to the current aspect ratio.
- Courts (`img/courts/<id>.webp`, 10) and ballers (`img/portraits/<id>.webp`, 30) are loaded dynamically from ids in the bundle, so asset basenames must match in-code ids.
- `<meta name="rimlight:home">` is still read at runtime for share/invite links: when present, invites link to that URL + `#<room>`; when removed, invites fall back to room-code text. It currently points at the original `claude.ai/artifact/...` URL. Internal identifiers (`rimlight.*` localStorage keys, `rimlight-*` cache names, the meta selector) were deliberately kept after the rename; don't change them without a migration.
- Persistent state is in `localStorage` under `rimlight.*` keys (`rimlight.profile.v1` holds `settings.volumes`, also read by the inline preload script in `index.html`; others include `rimlight.room`, `rimlight.ui.v1`, `rimlight.faces.v1`, `rimlight.hud.*`). Clear these to reset a test profile.
- `licences.txt` is the distribution license file (three, preact, ws, Archivo, Sedgwick Ave Display). In-game credits/music attribution come from metadata embedded in the JS bundle, not from this file.

## Running and checking

- Serve the repo root over HTTP (e.g. `python3 -m http.server 8000`); module scripts and asset fetches will not work from `file://`.
- No automated checks exist. Debug query params in the main bundle: `?inspect` exposes the app instance as `window.app`, `?perf` shows the perf-governor overlay, `?check` enables three.js shader-error checking.
- Online play opens a WebSocket to `ws(s)://<same host>/ws`. Static hosting alone supports local play; online shows "Cannot reach the game server." unless a compatible `/ws` server is behind the same origin.
- Menu music is unlocked by the first click/keypress; headless checks need that interaction before audio plays.

## Performance notes

- Quality tiers live in `WC` in the bundle (low/medium/high/ultra) and are chosen by GPU-string heuristics in `_Q`; auto mode also adapts `gfx.dynamicScale`. `high` intentionally uses a 2048 shadow map (not 4096) for RAM/CPU; keep shadow/MSAA/bloom costs in mind before raising a tier.
- Audio is not streamed: it is synthesized into decoded WebAudio buffers in the `t8t` bank (menu holds ~4 MB after first gesture, ~2.7 MB of that is the eager UI click bank; a match legitimately needs ~100 MB while active). `d8t` no longer opens the AudioContext in its constructor: `unlock()` opens it on the first pointer/key gesture, while `ktt(this.bank)` still preloads UI sounds up front so the first click is audible. Do not re-add an eager `open()` or the old 900 ms `_M(..., "menu")` preload — that synthesizes ~18 MB of unused backing-track buffers at startup. `keep()`/`request()` in `t8t` bound cached states per kind; `d8t.leaveCourt()` (called from `quit()`) drops match-only owners (`crowd`, `common`, `court:*`, `tones:*`, `air:*`, `rig:*`, non-menu `intro:*`/`tune:*`) so returning to the menu restores the ~4 MB baseline. Increasing retention speeds re-entry but holds tens of MB; dropping more trades RAM for worker re-synthesis CPU.
- The main `frame` loop caps non-match frames (splash/menu/locker/etc.) to roughly 30 fps with a 30 ms gate; gameplay still honors the user `frameRate` setting. The menu 3D background is the main idle CPU/GPU cost, so don't remove this cap without checking it.
- The HUD rehearsal builds a large hidden `.hud-heap` measurement sheet (~3,500 nodes/58 canvases); the outer `rehearse` `finally` removes it, and `q$t.letter()` caches by crew/athlete-name signature so repeat matches with the same names skip the rebuild entirely (0 clones on match 2 in testing). Different rosters/custom names still rebuild. The old boot-time `app.faces` preload of 30 portraits was dead and was removed — portraits load on demand through `portrait()`/`DK()`.
- Music pieces that return HTTP 404/410 are marked permanently lost (`t.lost=Infinity` in `Omt.fetch`) so the incomplete `music/` folder does not retry missing tracks every few seconds; transient errors keep the existing backoff.

## Known asset gap

- `music/` is incomplete: 36 of the 69 mp3 chunks referenced in `assets/index-7IR6YfCS.js` are absent (33 present). Entire songs missing: pool, wolf, make-funk, territorial, serial, phonk-ish, night-city; `lemme-see-yo-hands` is missing pieces 04–05.
- `_recovered_partial/lemme-see-yo-hands-04.d2a9ea.mp3.partial` is a truncated copy (~208 KB; the bundle declares 413,257 bytes for that piece). Nothing in the page loads it — keep it, it is recovery material, not dead output.
- Song piece paths, credits, BPM, and byte sizes are hardcoded in the music bill inside `assets/index-7IR6YfCS.js`; the inline preload in `index.html` also hardcodes `music/lemme-see-yo-hands-02.6d504d.mp3`.
