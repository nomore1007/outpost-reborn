# Outpost Reborn

A browser-based, turn-based colony strategy prototype inspired by classic space-colony simulations. This is an original project and is not affiliated with or endorsed by Sierra On-Line.

## Play Online

**[Launch Outpost Reborn in your browser](https://nomore1007.github.io/outpost-reborn/)**

The game is hosted with GitHub Pages and runs directly in a modern mobile or desktop browser. No installation is required. On a phone, open the link above and rotate to landscape for the best map and management-panel layout. Your colony autosaves in that browser's local storage; use **Save File** to export a portable backup.

If the link displays a GitHub 404 or Pages setup screen, enable Pages under **Repository Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**. GitHub may take a few minutes to publish the first deployment.

## Play

Open [index.html](./index.html) in a modern browser. No build tools or dependencies are required. For local development, run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Current prototype

- Four selectable planetary expeditions: New Eden, Redoubt, Pelagia, and Cinder, each with a fixed world seed, environmental profile, starting inventory, mission briefing, and scenario-specific charter directive
- Seeded planetary environment: mean temperature, gravity, atmosphere, pressure, surface water, radiation, and solar flux
- Expanded 16 × 10 isometric planetary surface with layered terrain shading, raised facility silhouettes, elevation variation, regional terrain patterns, and resource/structure overlays
- Seeded 160-sector map with plains, rock fields, craters, ridges, ice, basins, mesas, and dustlands, plus local mineral and ice deposits
- Site inspection with suitability checks before construction
- Terrain- and deposit-dependent mining and water extraction
- Solar output and hydroponics production affected by planetary conditions
- Environmental life-support energy demand
- Turn-based resource production, consumption, morale, population growth, and environmental health
- Colony Charter with six founding directives plus a scenario-specific mission objective and a clear expedition victory condition
- Explicit new-expedition confirmation so changing worlds cannot silently overwrite an active browser autosave; export a JSON backup to preserve a colony
- Periodic planetary events: dust storms, solar flares, newly discovered mineral seams and brine pockets, geothermal pulses, and greenhouse blooms
- Temporary event effects, deterministic event resolution from the world seed, and a recent-events history
- Sequential industrial accounting: smelting, component fabrication, and alloy production draw from one shared working inventory, preventing production chains from spending the same inputs twice
- Multi-turn construction projects with resources reserved when ordered
- In-place facility upgrades from level 1 to level 3, adding workforce capacity and scaling applicable production, housing, storage, and radiation protection without occupying another tile
- Manual workforce allocation across power, mining, water, food, research, metal smelting, component fabrication, alloy production, and atmospheric processing
- Metal Smelters convert mined minerals and energy into construction metal
- Storage Depots expand inventory capacity; production above available capacity is discarded with a colony-log warning
- Machine Shops convert metal, minerals, and energy into manufactured components
- Alloy Foundries convert metal, minerals, energy, and components into advanced alloys
- Research Labs and Atmospheric Processors require manufactured components and advanced alloys; Radiation Shield Generators require components but no alloys
- Atmospheric Processors gradually convert the local atmosphere to breathable conditions
- Radiation Shield Generators reduce colony radiation exposure by 25 percentage points each; one generator protects the default New Eden colony from radiation damage
- Research Labs and four technologies that improve production or construction
- JSON save-file export/import, including migration of version 1 through 10 saves
- Browser local-storage autosave, with automatic migration of earlier saves to schema version 10

## Controls

1. Select a building type in the construction queue.
2. Click a map tile to inspect its terrain and deposits.
3. Press **Queue Build** to reserve materials and begin construction. Select **All**, **Resources**, or **Structures** above the map to emphasize the corresponding tiles.
4. Select an existing facility to inspect its level and upgrade cost. Press **Upgrade Site** to reserve materials and improve it in place. Facilities can reach level 3; each upgrade takes two turns. Higher levels increase staffing capacity and applicable output, housing, storage, or shielding.
5. Assign colonists to available jobs in **Workforce Allocation**. Job capacity depends on completed buildings.
6. Build a **Mining Rig** to extract minerals, then a **Metal Smelter** to turn minerals and energy into metal. Build a **Machine Shop** and assign component-fabrication workers to manufacture components.
7. Build an **Alloy Foundry** on rock, crater, or ridge terrain. Assign eight alloy-production workers; each batch consumes 8 metal, 5 minerals, 10 energy, and 2 components to produce 2 advanced alloys.
8. Build **Storage Depots** to increase inventory capacity. The resource panel shows current stock against each storage limit; excess production is lost if storage is full.
9. **Prioritize radiation protection:** build a **Machine Shop**, assign eight component-fabrication workers, and produce three batches (six components). Then build a **Radiation Shield Generator**. It costs 45 metal, 20 minerals, 20 energy, and 6 components, takes three turns, and reduces radiation by 25 percentage points. On default New Eden, one generator lowers radiation from 67% to 42%, below the 45% damage threshold. A second may be needed on more radioactive worlds. The shield no longer requires alloys.
10. Build an **Alloy Foundry** when ready to produce advanced alloys for the Atmospheric Processor and Research Lab. Build an **Atmospheric Processor** and assign atmosphere workers to improve local air quality. These advanced structures still require components and alloys.
11. Build a **Research Lab**, assign researchers, and select a technology in **Research & Development**. Research Labs require manufactured components and alloys.
12. Track the six directives in **Colony Charter**. Fulfill all six to complete the founding charter. Planetary events are recorded in **Planetary Events** and the colony log; some events temporarily alter operating conditions.
13. Press **End Turn** to advance construction, production, environmental conversion, research, and planetary events. Use **Save File** to export a portable JSON save, or **Load File** to import one.

## Roadmap

1. **Planetary simulation**: terrain, deposits, temperature, atmosphere, gravity, and water availability. (Initial implementation complete.)
2. **Technology research, construction queues, and workforce allocation.** (Initial implementation complete.)
3. **Metal smelting, atmospheric processing, radiation shielding, and initial population health simulation.** (Initial implementation complete.)
4. Expand population housing, health, morale, and employment simulation.
5. Expand industrial chains, storage, and logistics. (Initial storage, component manufacturing, and alloy production implementation complete.)
6. Add campaign mode and scenario generation. (Four playable expedition scenarios, scenario-specific directives, and the Colony Charter victory condition are implemented.)
7. Expand the planetary surface and visual presentation. (160-sector isometric map, additional terrain families, elevation variation, and facility silhouettes implemented.)

## Project direction

The game uses discrete turns: issue orders, then advance the simulation. The intended presentation combines an atmospheric planetary colony map with technical management screens. Simulation rules will remain separate from the interface as the project grows.

## License

MIT. See [LICENSE](./LICENSE).
