# Key Gameplay Types (from ILSpy of BBI.Unity.Game.dll)

These are the core classes relevant to ship structure, hardpoints, and modules. Extracted from the decompiled `BBI.Unity.Game` assembly.

## StructurePart

MonoBehaviour attached to ship parts. Holds a reference to a `StructurePartAsset` and manages cutting, joints, highlight, shatter, vitality, etc.

Key serialized fields:
- `m_StructurePartAsset` : `StructurePartAsset`
- `m_BreakableJointFXOffset` : Transform
- `m_MaintainParent` : bool
- `m_ObjectInfoAssetOverride` : `ObjectInfoAsset`

Also exposes ECS entity access via `EntityBlueprintComponent`.

Custom part pattern: mesh + `StructurePart` component + vanilla `StructurePartAsset` GUID.

## StructurePartAsset

ScriptableObject that holds the shared data for a class of structure parts.

Inner `StructurePartData` contains references to:
- Salvage / scrap / grappled / cut action trackers
- Rigidbody, audio, FX, object info, shatterable, cutting targetable, highlight, scanner assets
- Salvageable, scorch, breakable joint, joint setup, vitality, impact damage, migration blueprint

## HardPoint

MonoBehaviour that defines a socket where modules can spawn.

Key fields:
- `m_AssetRef` : `AssetReferenceModuleListAsset` (what can spawn here)
- `m_DisableInFreeMode`, `m_UseGenerationLimit`, `m_GenerationLimit`
- `m_ConsumedHardPoints` : other hardpoints this one disables
- Rotation overrides (`HardPointRotationSettings`, fixed/random min/max)
- Multi-module spawn settings (`m_MinModulesToSpawn` / `m_MaxModulesToSpawn`)
- `m_Bounds`, `m_Offset`, `m_Metric`, `m_Type` (`HardPointTypeAsset`)

Flow: `HardPoint` → `ModuleList` → Addressable prefab that has a `ModuleDefinition`.

## ModuleDefinition

MonoBehaviour on a module prefab.

Key fields:
- `m_ModuleTypes` : list of `ModuleTypeAsset`
- `m_DisableInFreeMode`
- Rotation settings (`Relative` / `Fixed` + random ranges)
- Preview property / seed overrides

## Related types worth knowing

- `ModuleListAsset` / `ModuleEntryDefinition` — lists of modules that can fill a hardpoint
- `RoomContainerDefinition` / `RoomSubVolumeDefinition` — room layout data
- `CuttingTargetableAsset`, `SalvageableComponentAsset`, `BreakableJointComponentAsset`
- `ShipClassAsset`, `ModuleConstructionAsset`

See the full decompiled sources (not committed here) for complete field lists and methods.
