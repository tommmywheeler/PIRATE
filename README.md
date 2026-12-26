# Sunken Sands

A 3D sea pirate adventure drawn like an inked comic. It runs in the browser with three.js and has no build step.

Play it at https://tommmywheeler.github.io/PIRATE/

Sail your ship, fight with cannons, board other ships, dig up treasure and look after your crew. It works with a keyboard and mouse, touch or an Xbox controller. Your game saves in your browser.

## Play it locally

```
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly will not work, because browsers block modules loaded from a file.

## Deploying

GitHub Pages serves the `main` branch (Settings > Pages > Deploy from a branch > `main`), so every push to `main` updates the live game after a minute or two.

## Files

- `index.html` is the page, the menus and the styles.
- `game.js` is the whole game.
- `three.module.min.js` is three.js 0.170.0 (MIT licence, in `three.LICENSE.txt`).
- The Barlow Semi Condensed and Grenze Gotisch typefaces are built into `index.html` (Open Font License, in `fonts.LICENSE.txt`).
