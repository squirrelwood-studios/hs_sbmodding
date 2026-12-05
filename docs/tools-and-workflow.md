# Tools & Workflow

## Tool map

| Tool | Primary use | Notes |
|------|-------------|-------|
| AssetStudio | Asset dump / lookbook | Dumps already done (`aa_export`, `data_export`). Do not copy dump folders back into the game. |
| UABEA (v8 or Next) | Inspect / edit packed fields, optional texture swap | Open the **game** bundles under `StreamingAssets/aa/StandaloneWindows64/`. Next is the rewrite; v8 is better for replace-in-place. |
| ILSpy | Types and fields | Correct DLL is `BBI.Unity.Game.dll`. Assembly-CSharp is mostly leftover VFX/QA. |
| UnityExplorer (BepInEx5.Mono) | Live inspection | F7 / inspector on a spawned Mackerel part. Confirm class names at runtime. |
| Shipbuilder + ModdedShipLoader | Author & load custom ships | Unity 2020.3.35f1. Output goes to `BepInEx/plugins/ModdedShipLoader/Ships/`. |

## Runtime stack

1. BepInEx 5.4.23.x (win x64) in the game root — launch once to generate folders.
2. ModdedShipLoader (Nexus).
3. UnityExplorer (yukieiji BepInEx5.Mono build).

## Priority Addressable packs

- `blueprints_assets_all_4d1d92f04b7e4d16a5e3d99c275b1db2.bundle`
- `ship-kitbash-cutpoints_87b53140e89722fd6df175d767c756ab.bundle`
- `ship-base-mackerel_15665f0d516c03e8cf24861ba8476a4a.bundle`
- `ship-kitbash-panels` (and related kitbash packs)

Ignore for now: `vfx_*`, `ui-*`, `scenes-*`, `narrative_*`, `ship-skins_*`, `companies_*`, most of the duplicated `data_export`.

## Shipbuilder workflow (stock kitbash)

1. Unity 2020.3.35f1 + ShipbreakerShipbuilder.
2. Copy Managed DLLs → Update game catalog → Update known assets.
3. Work under `Assets/_CustomShips/YourShip/`.
4. Mesh scale ~4 m panels (use Mackerel dump only as lookbook; re-export clean FBX if needed).
5. Material: `Fake/_Lynx/Surface/HDRP/Lit` with your BaseColorMap.
6. Prefab must be Addressable.
7. Cutpoint / salvage / joint / room = **vanilla GUIDs** (from known_assets or GameInspectorWindow).
8. Build → drop into `BepInEx/plugins/ModdedShipLoader/Ships/`.

Success criterion: your texture appears on a part in the bay.

## Important constraints

- Do **not** grow `sharedassets`.
- Do **not** edit `Assembly-CSharp.dll`.
- Do **not** overwrite live game bundles if Addressable CRC will reject the change (work on copies).
