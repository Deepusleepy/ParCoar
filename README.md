# ParCoar

A 3D multi-storey parking guidance simulator.

Cars enter a three-floor, 480-bay garage. A Python server finds the closest free bay by driving distance, computes the route, and sends it to the browser. Overhead boards identify each car and show which way to turn. You can also inspect the route graph or drive a car yourself.

![The garage, all three floors and the ramp](docs/images/garage.webp)

## Run locally

Requires Python 3.11+ and Node 22+.

```bash
# Terminal 1 (routing server)
python3 -m venv backend/.venv
backend/.venv/bin/pip install -r backend/requirements.txt
backend/.venv/bin/python backend/server.py
```

```bash
# Terminal 2 (3D frontend)
cd frontend
npm install
npm run dev
```

Open `http://localhost:5180`.

## Controls

- **C** toggles the controls drawer.
- **M** toggles the route map.
- **P** pauses the simulation.
- Camera buttons switch between orbit, overview, floor views, car follow, POV, and drive modes.
- In drive and POV modes, use **WASD** to drive and click to capture mouse look. Your car gets an assigned bay (shown as YOU on overhead boards), parks when it settles in the bay, and **L** releases the bay and routes to the exit.

![The controls drawer and route map](docs/images/controls.webp)

## How it works

### Garage graph

`backend/generate_lot.py` builds the garage graph and writes `shared/lot.json`. `npm run dev`, `npm run build`, and `npm run preview` copy that file to `frontend/public/lot.json` so the browser and server share the same graph.

The graph has 737 nodes, including 480 identical bays plus junctions, turns, ramps, and entry and exit points. Roads are two-way. Bays are dead ends, so routes can start or end in a bay without cutting through one. Edge costs match actual driving distance (2.6 units per aisle step, and curve length on turns and ramps).

### Routing and state

The Python server runs Dijkstra's algorithm over the 737-node graph and assigns the first free bay finalized by the search. Because there is one road path between any two points, routing does not need congestion weights; the frontend handles queues and spacing between cars.

The browser simulates car movement and bay sensors, then sends state over WebSocket to `ws://127.0.0.1:8765` (override with `VITE_WS_URL`). It checks every 80 ms, sending updates about 12 times a second while cars move and twice a second when idle. Python owns active car tracking, bay reservations, and route calculations, and replies with destination, route, direction, remaining distance, and estimated time. See [`shared/spec.md`](shared/spec.md).

### Frontend

Built with React, TypeScript, Three.js, and React Three Fiber. Parked cars are instanced, floor markings are baked into textures, and shared curve generators keep roads and AI paths aligned. All vehicle models share identical bay eligibility.

## Layout

```text
backend/     Graph generator and WebSocket routing server
frontend/    React, TypeScript, and Three.js simulator
shared/      Generated graph and WebSocket protocol spec
tests/       Backend unit tests and browser movement checks
```

## Checks

```bash
python -m unittest discover -s tests -t . -v
cd frontend && npm run build && npm test
node tests/simcheck/check.mjs   # requires both dev servers running
SIMCHECK_DURATION_MS=60000 node tests/simcheck/check.mjs
```

## License

MIT. Car models are by Quaternius under CC0. See [`frontend/public/models/CREDITS.md`](frontend/public/models/CREDITS.md).
