# Crystal Quest — 3D robot adventure

## Run
Extract the ZIP, open the folder in VS Code, and launch index.html with Live Server. Internet is required for the pinned Three.js CDN module. Alternatively run `python -m http.server 8000` in the folder and open http://localhost:8000. Do not double-click the HTML file. A WebGL-capable browser is required.

## Play
WASD or arrows move, Space jumps, P pauses, M mutes. Touch controls are also included. Collect all crystals and reach the portal. Avoid drones and jump over low laser barriers. Five stages increase crystal count and drone speed; advancing restores 25 energy. Each hit costs 15 energy. No time limit.

## Student project
1. HTML: identify the HUD, overlay and controls.
2. CSS: change the palette and layout.
3. JavaScript: change speed and jump strength in update().
4. Arrays and objects: modify levels and add a sixth stage.
5. Three.js: study mesh(), box(), robot(), and build(). Create your own robot.
6. Collision: explain why the distance and height checks are both necessary.
7. Sound: modify the crystal collection tone.
8. Challenge: add a collectible energy pack, a best-time leaderboard, and a new drone pattern.

Models are original procedural geometry, not imported photorealistic assets. Audio is synthesized. Syntax checked; live WebGL and sound not verified.
