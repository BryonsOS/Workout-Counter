# Workout Counter

A fast, mobile-first workout counter web app for tracking sets or rounds.

## Features

- Big one-tap counter button
- Sets / rounds mode toggle
- Undo
- Hold-to-reset protection
- Rest timer with quick presets
- Vibration feedback
- Optional keep-screen-awake support
- Installable PWA
- Offline support via service worker

## Run locally

Because this is a PWA, serve it from a local web server instead of opening the file directly.

Example:

```bash
cd workout-counter
python3 -m http.server 4173
```

Then open:

`http://localhost:4173/`

## Install

On supported browsers, use the in-app **Install app** button or the browser install prompt.

## Files

- `index.html` — app UI, styles, and logic
- `manifest.webmanifest` — install metadata
- `sw.js` — offline cache/service worker
- `icons/icon.svg` — app icon

## Next nice upgrades

- Session history / workout log
- Custom rest durations
- Better icon set (PNG sizes for broader device support)
- Deploy to GitHub Pages or Netlify
