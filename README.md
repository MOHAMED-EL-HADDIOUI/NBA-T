<p align="center">
  <img src="./icon.svg" alt="NBA-T logo" width="96" height="96" />
</p>

<h1 align="center">NBA-T</h1>

<p align="center">
  <strong>3-on-3 streetball after dark.</strong><br/>
  Arcade street basketball in the spirit of the early-2000s console classics — pick three of thirty ballers, chain tricks, throw down superhuman dunks and race to 21 on ten neon-lit courts.
</p>

<p align="center">
  <img alt="3-on-3" src="https://img.shields.io/badge/format-3--on--3-ff8a1f?style=for-the-badge" />
  <img alt="30 ballers" src="https://img.shields.io/badge/ballers-30-4fc3ff?style=for-the-badge" />
  <img alt="10 courts" src="https://img.shields.io/badge/courts-10-9b5cff?style=for-the-badge" />
  <img alt="Static web build" src="https://img.shields.io/badge/build-static%20export-0b0a12?style=for-the-badge" />
</p>

<p align="center">
  <img src="./docs/screenshot.png" alt="NBA-T splash screen — neon street court at night" width="100%" />
</p>

<p align="center">
  <video src="./docs/brag.mp4" alt="NBA-T launch video" width="100%" controls playsinline muted loop />
</p>

---

## 🏀 About the game

**NBA-T** is a stylized 3D browser basketball game played after dark on neon-lit street courts.

- **30 ballers** — assemble your crew of three from a roster of thirty characters.
- **10 courts** — from chain-link fences to city rooftops, every court has its own mood.
- **Arcade rules** — chain tricks, block, steal, lob, and finish with superhuman dunks. First to **21** wins.
- **Local multiplayer** — keyboard + mouse or gamepad, up to **six players on one screen**.
- **Online play** — share a room code and play with everyone who has the page open (requires a compatible `/ws` server on the same origin).
- **Reactive soundtrack** — synthesized music and UI sounds unlocked on your first click or keypress.

## 🎮 Controls

- **Keyboard + mouse** or **gamepad** — everything in the game is playable.
- **First click / keypress** unlocks the menu music and audio.
- Up to six local players can share one keyboard / set of gamepads.

## 🚀 Run locally

This repository is a **prebuilt static export** — no build step, no dependencies.

Serve the project root over HTTP (module scripts and asset fetches do not work from `file://`):

```bash
python -m http.server 8000
```

Then open **http://localhost:8000** in a modern browser (Chrome, Edge, Firefox, Safari).

> **Online play:** open a WebSocket to `ws(s)://<same host>/ws`. Without a compatible game server behind the same origin, the game shows *"Cannot reach the game server."* — local play works fully without it.

### Debug query params

| Param | Effect |
|---|---|
| `?inspect` | Exposes the app instance as `window.app` |
| `?perf` | Shows the perf-governor overlay |
| `?check` | Enables three.js shader-error checking |

### Resetting your profile

Persistent state lives in `localStorage` under `rimlight.*` keys (`rimlight.profile.v1` holds settings such as volumes). Clear those keys to reset your test profile.

## 🗂️ Project layout

```
index.html            entrypoint (logo, meta, preload)
assets/               minified Vite output — main bundle, CSS, dynamic chunks
img/courts/           10 court backgrounds  (<court-id>.webp)
img/portraits/        30 baller portraits   (<baller-id>.webp)
music/                streamed / chunked soundtrack pieces
icon.svg              neon hoop favicon + README logo
docs/screenshot.png   splash screen capture used in this README
licences.txt          distribution licenses (Preact, three, ws, Archivo, Sedgwick Ave Display)
```

> Asset basenames in `assets/` are content-hashed and must match the ids hardcoded in the main bundle. There are no source maps.

## ⚠️ Known asset gap

`music/` is incomplete: **36 of the 69 mp3 chunks** referenced by the bundle are absent (33 present). Entire songs missing: `pool`, `wolf`, `make-funk`, `territorial`, `serial`, `phonk-ish`, `night-city`; `lemme-see-yo-hands` is missing pieces 04–05. Missing tracks are detected and skipped automatically (no retry loop).

## 📄 License & credits

See [`licences.txt`](./licences.txt) for third-party licenses. In-game credits and music attribution are embedded in the JS bundle metadata.
