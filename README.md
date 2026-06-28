# Sheep Herder (Extreme Shepherd 3D)

A single-file browser game built with Three.js where you herd sheep back toward the center before they escape the fence. Choose a dog breed, pick a starting level, and keep as many sheep as possible in the pen as speed ramps up.

## Features
- 3D scene rendered with Three.js from a CDN
- Mouse-driven herding with simple physics and particle effects
- Round timer and scoring UI
- Web Audio using local `mp3` files for bark/baa/lost cues

## Run Locally
1. Start a static file server in this folder (recommended):
   - `python3 -m http.server`
2. Open `http://localhost:8000/hearder.html` in your browser.

You can also open `hearder.html` directly, but some browsers may block audio until you interact with the page.

## Controls
- Move the mouse to direct the dog.
- Use the menu to pick a breed and starting level, then click `BEGIN GAME`.

## Scoring
- Each round awards `10 * level * sheep_remaining`.
- A round ends when the timer hits zero.
- The game ends when all sheep are lost.

## Project Structure
- `hearder.html`: game UI, Three.js scene, and game logic
- `Bark.mp3`: dog bark sound
- `Sheep Baa.mp3`: sheep sound
- `Sheep Lost.mp3`: lost sheep sound

## Notes
- The playable area is bounded by the fence (`SCENE_SIZE` in the source).
- If you want to tweak difficulty, adjust `roundTime`, `level` scaling, or sheep speed in `hearder.html`.
