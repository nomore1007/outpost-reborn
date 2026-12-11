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
- Multi-turn construction projects with resources reserved when ordered
- Manual workforce allocation across power, mining, water, food, research, metal smelting, component fabrication, alloy production, and atmospheric processing
- Metal Smelters convert mined minerals and energy into construction metal
- Storage Depots expand inventory capacity; production above available capacity is discarded with a colony-log warning
- Machine Shops convert metal, minerals, and energy into manufactured components
- Alloy Foundries convert metal, minerals, energy, and components into advanced alloys
- Research Labs, Atmospheric Processors, and Radiation Shield Generators require manufactured components and advanced alloys
- Atmospheric Processors gradually convert the local atmosphere to breathable conditions
- Radiation Shield Generators reduce colony radiation exposure; population health responds to environmental hazards
- Research Lab and four technologies that improve production or construction
- JSON save-file export/import, including migration of version 1 through 5 saves
- Browser local-storage autosave

## Controls

1. Select a building type in the construction queue.
2. Click a map tile to inspect its terrain and deposits.
3. Press **Queue Build** to reserve materials and begin construction.
4. Assign colonists to available jobs in **Workforce Allocation**. Job capacity depends on completed buildings.
5. Build a **Mining Rig** to extract minerals, then a **Metal Smelter** to turn minerals and energy into metal.
6. Build a **Metal Smelter** to convert minerals into metal. Build a **Machine Shop** and assign component-fabrication workers to manufacture components.
7. Build an **Alloy Foundry** on rock, crater, or ridge terrain. Assign eight alloy-production workers; each batch consumes 8 metal, 5 minerals, 10 energy, and 2 components to produce 2 advanced alloys.
8. Build **Storage Depots** to increase inventory capacity. The resource panel shows current stock against each storage limit; excess production is lost if storage is full.
9. Build an **Atmospheric Processor** and assign atmosphere workers to improve local air quality. Build **Radiation Shield Generators** to reduce radiation exposure. These advanced structures require manufactured components.
10. Build a **Research Lab**, assign researchers, and select a technology in **Research & Development**. Research Labs also require manufactured components.
11. Press **End Turn** to advance construction, production, environmental conversion, and research.
12. Use **Save File** to export a portable JSON save, or **Load File** to import one.

## Roadmap

1. **Planetary simulation**: terrain, deposits, temperature, atmosphere, gravity, and water availability. (Initial implementation complete.)
2. **Technology research, construction queues, and workforce allocation.** (Initial implementation complete.)
3. **Metal smelting, atmospheric processing, radiation shielding, and initial population health simulation.** (Initial implementation complete.)
4. Expand population housing, health, morale, and employment simulation.
5. Expand industrial chains, storage, and logistics. (Initial storage, component manufacturing, and alloy production implementation complete.)
6. Add campaign mode and scenario generation.

## Project direction

The game uses discrete turns: issue orders, then advance the simulation. The intended presentation combines an atmospheric planetary colony map with technical management screens. Simulation rules will remain separate from the interface as the project grows.

## License

MIT. See [LICENSE](./LICENSE).
