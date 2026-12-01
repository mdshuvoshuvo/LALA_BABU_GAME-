# LALA BABU GAME

A colorful, original 3D endless-runner built with Three.js.

## Run it
Because the game uses JavaScript modules, serve this folder over HTTP (don't open index.html as a `file://` URL).

```bash
python -m http.server 8000
```
Then visit http://localhost:8000

Internet is required on first load for the Three.js module CDN.

## Controls
- Swipe left/right: change lanes
- Swipe up: jump
- Swipe down: slide
- Desktop: arrow keys or WASD; Space jumps

## Included
- Three-lane 3D runner, procedural city skyline and railway
- Obstacles, trains, buses, barriers and low hurdles
- Gold coins, magnet, jetpack, super sneakers and 2x coins
- Speed ramp, score, persistent best score and coin wallet
- Menu, settings, outfit shop, game-over and restart
- Touch and keyboard controls; synthesized music and sound effects

## Android / iOS packaging
This is a mobile-friendly web game source. To package it as an installable app, place this folder in a Capacitor project and add the Android and/or iOS platform. Native builds require Android Studio (Android) or Xcode (iOS). The game itself is not an already-signed APK/IPA.
