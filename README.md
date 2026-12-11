# Outpost Reborn

A browser-based, turn-based colony strategy prototype inspired by classic space-colony simulations. This is an original project and is not affiliated with or endorsed by Sierra On-Line.

## Play

Open [index.html](./index.html) in a modern browser. No build tools or dependencies are required. For local development, run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Current prototype

- Seeded planetary environment: mean temperature, gravity, atmosphere, pressure, surface water, radiation, and solar flux
- Procedurally generated 10 × 6 terrain map with local mineral and ice deposits
- Site inspection with suitability checks before construction
- Terrain- and deposit-dependent mining and water extraction
- Solar output and hydroponics production affected by planetary conditions
- Environmental life-support energy demand
- Turn-based resource production, consumption, morale, and population growth
- JSON save-file export/import, including migration of version 1 saves
- Browser local-storage autosave

## Controls

1. Select a building type in the construction queue.
2. Click a map tile to inspect its terrain and deposits.
3. Press **Build Here** when the site assessment approves the location.
4. Press **End Turn** to resolve production and consumption.
5. Use **Save File** to export a portable JSON save, or **Load File** to import one.

## Roadmap

1. **Planetary simulation**: terrain, deposits, temperature, atmosphere, gravity, and water availability. (Initial implementation complete.)
2. Add technology research and construction queues.
3. Add population housing, health, morale, and employment.
4. Add atmospheric processing, radiation shielding, and planetary hazards.
5. Add deeper industrial chains, storage limits, and logistics.
6. Add campaign mode and scenario generation.

## Project direction

The game uses discrete turns: issue orders, then advance the simulation. The intended presentation combines an atmospheric planetary colony map with technical management screens. Simulation rules will remain separate from the interface as the project grows.

## License

MIT. See [LICENSE](./LICENSE).
