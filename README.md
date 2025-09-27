# Self-Driving Car — JavaScript

Small, educational 2D self-driving car simulator using plain ES6 and HTML5 Canvas.  
Demonstrates sensor-based perception (raycasting), polygon collision detection, a simple feed-forward neural network, and live visualization.

## Quick start
1. Open project in VS Code.  
2. Serve files:
   - Recommended: Live Server → Open `index.html`  
   - Or: `py -m http.server 8000` and open `http://localhost:8000`  
3. Open DevTools (F12) for console output.

## Project layout (important files)
- `index.html` — page and canvases  
- `style.css` — layout and canvas styling  
- `main.js` — setup, animation loop, save/load best brain  
- `car.js` — car physics, polygon creation, collision check, draw  
- `controls.js` — KEYS / AI / DUMMY input modes  
- `sensor.js` — raycasting and readings  
- `network.js` — NeuralNetwork (feed-forward + mutate)  
- `visualizer.js` — network drawing on the right canvas  
- `road.js` — road geometry and lane helpers  
- `utils.js` — math helpers: lerp, getIntersection, polysIntersect, color helpers

## How it works (high level)
- Main loop (≈60 FPS) in `main.js`:
  1. Update traffic (DUMMY cars).
  2. Update AI cars:
     - Cast sensor rays and compute readings.
     - Feed readings to NeuralNetwork → get outputs.
     - Map outputs to Controls → apply physics (acceleration, friction, turning).
     - Recompute polygon and run collision check.
  3. Select best car (progress) and render world + network visualizer.

## Core concepts (short)
- Sensors (raycasting)
  - Rays originate from the car position/angle. Each ray is tested for intersection with road borders and other cars using `getIntersection`. Closest hit yields a normalized reading.

- Collision detection (polygons)
  - Each car is a rotated rectangle (4 vertices). `polysIntersect` checks edge pairs for intersections; collision sets `car.damaged = true` and stops movement.

- Neural network & controls
  - Inputs: sensor readings (length = `rayCount`).  
  - Outputs: control signals (forward, left, right, reverse).  
  - Mutation: small random changes to weights used to evolve variants. Best brain persisted via `localStorage` (`save()` / `discard()` in `main.js`).

- Movement math
  - Position updated using angle and speed:
    x -= Math.sin(angle) * speed  
    y -= Math.cos(angle) * speed

## Making the AI avoid collisions (practical)
1. Increase perception: larger `rayCount`, `rayLength`, or wider `raySpread` to detect obstacles earlier.  
2. Emergency/preventive check (deterministic):
   - Simulate the next position/polygon before committing a move.
   - If a collision is predicted, brake or steer instead of moving.
   - Example idea:
```javascript
// in Car (pseudo)
const projectedX = this.x - Math.sin(this.angle) * projectedSpeed;
const projectedY = this.y - Math.cos(this.angle) * projectedSpeed;
const nextPolygon = createPolygonAt(projectedX, projectedY, this.angle);
if (traffic.some(t => polysIntersect(nextPolygon, t.polygon))) {
  this.speed = Math.max(0, this.speed - this.acceleration * 2); // emergency brake
  return; // skip hazardous update
}
```
3. Improve training: run more agents / mutations and penalize collisions when evaluating fitness.

## Controls & utilities
- Arrow keys — manual control when KEYS mode is active.  
- `save()` — save best brain to `localStorage`.  
- `discard()` — remove saved brain.

## License & author
MIT License — built by Tejas (GitHub: KINGTEJAS1018)
