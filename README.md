# Hardspace: Shipbreaker Modding (hs_sbmodding)

Research notes and documentation for modding **Hardspace: Shipbreaker** — focused on understanding vanilla ships so they can be kitbashed in Shipbuilder using stock meshes, hardpoints, and `StructurePartAsset` GUIDs.

**Game**: Hardspace: Shipbreaker (Unity 2020.3.35f1 Mono)  
**Gameplay code**: `Managed/BBI.Unity.Game.dll` (not Assembly-CSharp)  
**Ships**: Live in Addressables bundles, not the small `sharedassets` files.

## Current goal

Understand vanilla Mackerel (and related) ships well enough to assemble custom content from **stock** assets only. Custom mesh/texture authoring is currently out of scope.

## Documentation

| Document | Description |
|----------|-------------|
| [docs/status-and-plan.md](docs/status-and-plan.md) | Research status, goals, and ordered next steps |
| [docs/key-types.md](docs/key-types.md) | Summaries of core classes (`StructurePart`, `HardPoint`, `ModuleDefinition`, `StructurePartAsset`) |
| [docs/blueprints/](docs/blueprints/) | Notes + extracted JSON for key blueprint assets |
| [docs/tools-and-workflow.md](docs/tools-and-workflow.md) | Tool map (AssetStudio, UABEA, ILSpy, UnityExplorer, Shipbuilder) |
| [docs/mackerel-parts.md](docs/mackerel-parts.md) | Overview of the Mackerel dump structure |

## Quick links

- Priority Addressable packs: `ship-kitbash-cutpoints`, `ship-base-mackerel`, `ship-kitbash-panels`, `blueprints_assets_all`
- Runtime stack: BepInEx 5 + ModdedShipLoader + UnityExplorer
- Do **not** grow `sharedassets` or edit `Assembly-CSharp.dll`

## Status snapshot (2026-09-27)

Asset dumps, blueprint name catalog, and ILSpy type mapping of `BBI.Unity.Game` are done. Runtime stack is installed. Next useful work is field-level notes on the four key blueprint assets + live inspection in Free Play.

## Provenance

Imported from [squirelworks/hs_sbmodding](https://github.com/squirelworks/hs_sbmodding) at 08b8e2d23972e133310d8a1dce17239aba211062 on 2026-12-05. Earlier history lives in the original repository.
