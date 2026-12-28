<p align="center">
  <img src="docs/images/readme/hero.svg" width="100%" alt="NoMoreShorts opens YouTube Shorts as normal videos: a /shorts/ link becomes a /watch link">
</p>

<p align="center">
  <a href="https://github.com/eRgo35/NoMoreShorts/releases/latest"><img src="https://img.shields.io/github/v/release/eRgo35/NoMoreShorts" alt="Latest release"></a>
  <a href="https://github.com/eRgo35/NoMoreShorts/actions/workflows/ci.yml"><img src="https://github.com/eRgo35/NoMoreShorts/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-FF0033" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#firefox-140-or-later"><b>Firefox</b></a> ·
  <a href="#chromium-chrome-edge-brave-opera"><b>Chromium</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#development">Development</a>
</p>

# NoMoreShorts

Force YouTube to open Shorts as normal videos. Removes the vertical Shorts player by transparently rewriting `https://www.youtube.com/shorts/<id>` into `https://www.youtube.com/watch?v=<id>`.

## Install

### Firefox (140 or later)

Install from the [Firefox Add-ons page](https://addons.mozilla.org/firefox/addon/nomoreshorts/).

The store still has version 1.0. To try the current version, download `NoMoreShorts-v<version>-firefox.zip` from the [latest GitHub release](https://github.com/eRgo35/NoMoreShorts/releases/latest), extract it, open `about:debugging` → **This Firefox** → **Load Temporary Add-on…** and pick `manifest.json`. Firefox removes it when it restarts.

### Chromium (Chrome, Edge, Brave, Opera)

Download `NoMoreShorts-v<version>.zip` from the [latest GitHub release](https://github.com/eRgo35/NoMoreShorts/releases/latest).

1. Extract the zip.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode** in the top-right.
4. Click **Load unpacked** and select the extracted `chrome/` folder.

## How it works

<p align="center">
  <img src="docs/images/readme/how-it-works.svg" width="100%" alt="Opening a Shorts link is caught by a redirect rule before the page loads. Clicking a Short inside YouTube is caught by a content script that sees the address change. Both open the normal video.">
</p>

Manifest V3 with `declarativeNetRequest`. A single static redirect rule in `rules.json` rewrites any `/shorts/<id>` request to `/watch?v=<id>` at the network layer, before YouTube's SPA router handles it. A small service worker (`background.js`) registers an idempotent fallback rule on install.

Query string and hash are dropped on the rewritten URL — YouTube Shorts URLs effectively never carry meaningful parameters.

## Development

Requirements: Node 22+, `rsvg-convert` (from librsvg) for icon generation.

```bash
npm install
npm run lint
npm test
npm run build:icons   # regenerates icons/icon-*.png from icons/source.svg
npm run build         # produces dist/chrome/, dist/firefox/, NoMoreShorts-v<version>.xpi, NoMoreShorts-v<version>.zip
```

To load the build into Firefox for local development: `about:debugging` → **This Firefox** → **Load Temporary Add-on…** → pick `dist/firefox/manifest.json`.

To load into Chromium: `chrome://extensions` with developer mode enabled, **Load unpacked**, pick `dist/chrome/`.

## License

MIT. See [`LICENSE`](LICENSE).
