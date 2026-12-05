# Mackerel Parts Dump Overview

AssetStudio text dumps of Mackerel ship components (lookbook only).

## Directory structure

| Folder | File count | Description |
|--------|------------|-------------|
| `Airlock` | 34 | Airlock-related objects |
| `CutPoint` | 34 | Cut-point frames and structural cutpoints |
| `Hardpoint` | 17 | Hardpoint definitions |
| `SM_Panel_4xBx4` | 1 | Example panel mesh |
| `SubVolume` | 1 | Sub-volume |
| `VOL_Room` | 1 | Room volume |
| `Vol_Opening` | 1 | Opening volume |
| `Yank Plate` | 1 | Yank plate |

Filenames follow the pattern `Name-CAB-<hash>-<PathID>.txt`.

These dumps were used to map part names and PathIDs. For field-level data, open the corresponding objects in UABEA on the live Addressable bundles (`ship-base-mackerel`, `ship-kitbash-cutpoints`, etc.).

The large tree dump and catalog JSON were removed from the local artifacts to save space; the per-object text files and the four key blueprint JSONs remain the useful artifacts.
