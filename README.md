# filllight.me

An on-screen fill light for video calls. Open it on a spare monitor, tablet, or a window beside your call and drag to set the light.

- **Left ↔ right:** brightness (8% → 100%)
- **Down ↔ up:** color temperature, warm 2500 K → cool 7500 K (center is 5000 K)

Click anywhere to jump there, or drag. Arrow keys nudge (hold Shift for bigger steps). **F** or double-click toggles fullscreen. The controls fade out after a couple of seconds so only the light is on screen, the screen is kept awake where the browser supports it, and your last setting is remembered.

## How it works

It's one static `index.html` with no build step. Color temperature is converted to RGB with Tanner Helland's blackbody curve fit, then scaled by brightness.

## Deploying

Served by GitHub Pages straight from the root of the `develop` branch. Push to `develop` and it's live.

## Local

```sh
python3 -m http.server
```
