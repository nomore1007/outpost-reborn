# Outpost Reborn

A browser-based, turn-based colony strategy prototype inspired by the broad design ideas of classic space-colony simulations. This is an original project and is not affiliated with or endorsed by Sierra On-Line.

## Play

Open [index.html](./index.html) in a modern browser. No build tools or dependencies are required. For local development, run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Current prototype

- Procedural 10 × 6 planetary surface
- Discrete turns with resource production and consumption
- Habitat, solar array, mining rig, hydroponics, and water extractor
- Construction costs and basic terrain restrictions
- JSON save-file export/import
- Browser local-storage autosave
- Responsive sci-fi colony dashboard

## Controls

1. Select a building type in the construction queue.
2. Click a map tile to select it.
3. Press **Build Here** to construct the selected building.
4. Press **End Turn** to resolve production and consumption.
5. Use **Save File** to export a portable JSON save, or **Load File** to import one.

## Roadmap

1. Add a proper isometric surface renderer and terrain overlays.
2. Add technology research and construction queues.
3. Add population housing, health, morale, and employment simulation.
4. Add atmosphere, temperature, radiation, and planetary hazards.
5. Add deeper industrial chains, storage limits, and logistics.
6. Add campaign mode and scenario generation.

## Project direction

The game uses discrete turns: issue orders, then advance the simulation. The intended presentation combines an atmospheric planetary colony map with technical management screens. The simulation rules will remain separate from the interface as the project grows.

## License

MIT. See [LICENSE](./LICENSE).
