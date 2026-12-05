# HS:SB Research Status & Plan

**Status (2026-09-27):** research map is in place. Custom mesh/texture is **out of scope** (only used as a thought experiment). BepInEx 5 + ModdedShipLoader already installed. UnityExplorer downloaded; not confirmed in-session.

| Item | State |
|---|---|
| AssetStudio `aa_export` / `data_export` | Done |
| Blueprint *names* from tree | Done |
| UABEA panel + HardPoint walk | Done (`SP_Mat_Panel_Ext`, `ML_Props_StandingTerminalDoubleDoor1WayCover`) |
| ILSpy `Assembly-CSharp` | Discarded (wrong DLL) |
| ILSpy `BBI.Unity.Game` + `.Data` | Done — types mapped |
| BepInEx 5 + ModdedShipLoader | Installed |
| UnityExplorer in Free Play | Downloaded; confirm F7/inspector on a Mackerel part |
| Custom mesh / new Addressable art | Not this week |

Game: `D:\SteamLibrary\steamapps\common\Hardspace Shipbreaker`  
Unity: `2020.3.35f1` (Mono). Ships live in Addressables, not tiny `sharedassets`.  
Gameplay DLL: `Managed\BBI.Unity.Game.dll` (not Assembly-CSharp).

Dump already done:

- `aa_export` — working tree
- `data_export` — same Addressables plus `sharedassets0` / `resources` / `globalgamemanagers` / `level0`
- Catalog of names: `tree.txt` / `tree - no files.txt`

Do not copy dump folders back into the game.

## Goal

Understand vanilla ships well enough to kitbash in Shipbuilder using **stock** meshes, hardpoints, and `StructurePartAsset` GUIDs.

Not this week: authoring new meshes/textures, new salvage rules, new room types, editing DLLs, growing `sharedassets`.

## Remaining useful work

- Open the four blueprint JSONs if you want field-level notes (`BP_Clamp_CutPoint`, `BP_Mat_Panel_Ext_Aluminum`, `JOINT_Panel_Ext`, `Cockpit_DynamicRoomContainerAsset`)
- In UABEA, dump MonoBehaviours on those Mackerel PathIDs (not more GameObject headers)
- Boot the game with UnityExplorer and click `StructurePart` / `HardPoint` on a spawned Mackerel
- In Shipbuilder, assemble from known vanilla assets only

## Do this, in order

### 1. Read four blueprint JSONs

Folder: `aa_export\blueprints_assets_all_4d1d92f04b7e4d16a5e3d99c275b1db2.bundle_export\CAB-*\`

Open:

- `BP_Clamp_CutPoint @7894597012954839037.json`
- `BP_Mat_Panel_Ext_Aluminum @-65928950451737369.json` (or `BP_Mat_Panel_Ext`)
- `JOINT_Panel_Ext @5243838655144838603.json`
- `Cockpit_DynamicRoomContainerAsset @-494139184082965693.json`

Write down field names. `@number` = PathID in that bundle.

Skip `INFO_*`, `WEEKLYSHIP_*`, `T_FX_*`, `TriggerableSpeechControlAsset`, `Weaver`, `VO`.

### 2. UABEA drill

Open the **game** bundles, not the dump:

`...\Shipbreaker_Data\StreamingAssets\aa\StandaloneWindows64\`

- `blueprints_assets_all_4d1d92f04b7e4d16a5e3d99c275b1db2.bundle`
- `ship-kitbash-cutpoints_assets_all_87b53140e89722fd6df175d767c756ab.bundle`
- `ship-base-mackerel_assets_all_15665f0d516c03e8cf24861ba8476a4a.bundle`

Find the same objects by name / PathID. Optional: replace one Texture2D on a **copy** of a bundle. Do not overwrite game files if Addressable CRC rejects the save.

### 3. ILSpy — DONE (corrected)

Exported `BBI.Unity.Game.dll` (and tiny `BBI.Unity.Game.Data`). Types read: `StructurePart` / `StructurePartAsset`, `HardPoint`, `ModuleListAsset`, `ModuleEntryDefinition`, `ModuleDefinition`, `RoomContainerDefinition`, `RoomSubVolumeDefinition`, `CuttingTargetableAsset`, `SalvageableComponentAsset`, `ModuleConstructionAsset`, `ShipClassAsset`.

Custom part = mesh + `StructurePart` + vanilla `StructurePartAsset`. Sockets = `HardPoint` → `ModuleList` → Addressable prefab with `ModuleDefinition`.

### 4. Runtime stack

- BepInEx **5.4.23.x win x64** in game root, launch once
- ModdedShipLoader (Nexus)
- UnityExplorer **BepInEx5.Mono** (yukieiji) — click a Mackerel cutpoint in Free Play and confirm class names

### 5. Shipbuilder — the actual deliverable

- Unity **2020.3.35f1** + ShipbreakerShipbuilder
- Copy Managed DLLs → Update game catalog → Update known assets
- Work under `Assets/_CustomShips/YourShip/`
- Mesh at ~4 m panel scale (Mackerel dump as lookbook only; re-export clean FBX)
- Material: `Fake/_Lynx/Surface/HDRP/Lit`, BaseColorMap = your PNG
- Prefab Addressable
- Cutpoint / salvage / joint / room = **vanilla GUIDs** from known_assets / GameInspectorWindow
- `Shipbreaker/Build` → `BepInEx\plugins\ModdedShipLoader\Ships\`

Success = your texture on a part in the bay.

## Packs to ignore this week

`vfx_*`, `ui-*`, `scenes-*`, `narrative_*`, `ship-skins_*`, `companies_*`, most of `data_export` duplication.

## Tools map

| Tool | Use |
|---|---|
| AssetStudio dump | Lookbook (done) |
| UABEA | Packed fields / optional texture swap |
| ILSpy | Types and fields |
| UnityExplorer | Live instances |
| Shipbuilder + ModdedShipLoader | New meshes/prefabs |

UABEA vs UABEANext: v8 for replace-in-place; Next is the rewrite. Either is fine for reading.

## Done when

- Notes exist for those four blueprint assets + matching ILSpy fields
- BepInEx 5 + ModdedShipLoader + Explorer boot the game
- One Addressable custom prefab builds and loads in Free Play
