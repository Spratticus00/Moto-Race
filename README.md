# Moto Race

An original landscape motorbike stunt game for the browser: 32 tracks in eight worlds, twelve bikes, a track maker, ghost challenges, flips, loops, wheelies and a ghost of your best run. It installs as an app (PWA) and works offline after the first visit.

## Controls

| | Phone | Keyboard |
|---|---|---|
| Gas / brake | Right and left buttons | Up / Down |
| Lean | Lean buttons, or tilt steering | Left / Right |
| Retry / pause | Buttons at the top right | R / Esc |

Tilt steering needs HTTPS and motion access.

## Run it

There is no build step. Serve the folder and open it:

    python3 -m http.server 8000

## Publish it with GitHub Pages

Settings > Pages > Deploy from a branch > `main` > `/ (root)`.

## Files

- `index.html`: the whole game (tracks, bikes and physics are in the `sim` script)
- `manifest.webmanifest`, `icons/`: install details
- `sw.js`: offline support
