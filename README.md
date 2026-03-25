# Tilt the Planet - Mod Building Parity

**Brings mod-added buildings in line with Tilt the Planet's Material Realism system.**

RimWorld 1.6 | MIT License

---

## What This Does

[Tilt the Planet! - Realism Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3084956687) dramatically rebalances vanilla building costs and HP through its Material Realism system. But mod-added buildings are left untouched — creating bizarre inconsistencies where a wooden palisade costs more than a stone wall, or a castle fortification has less HP than a basic wall.

This mod patches **structural buildings from 11 mods** to maintain parity with Material Realism's cost and HP curves.

## Affected Mods

| Mod | Buildings Patched |
|-----|-------------------|
| Fortifications - Medieval | Walls, embrasures, gates |
| Fortifications - Neolithic | Palisades, stakes |
| Fortifications - Industrial | Walls, bunker elements |
| Fortification Industrial - Citadel | Heavy fortifications |
| VFE Medieval 2 | Castle walls, palisade, timbered wall, cloth wall |
| VFE Medical | Hospital walls |
| [HRK] Vanilla Expanded Extra Embrasures | Embrasure variants |
| Layered Wall Destruction | Layered wall HP scaling |
| More Vanilla Fences | Fence HP |
| ReBuild: Doors and Corners | Corner pieces, doors |
| Barbs and Moats | Defensive structures |

All patches use `PatchOperationFindMod` guards — if you don't have a mod installed, its patch is safely skipped.

## Requirements

- [RimWorld 1.6](https://store.steampowered.com/app/294100/RimWorld/)
- [Tilt the Planet! - Realism Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3084956687) with Material Realism enabled

## Load Order

Load after Tilt the Planet and after all mods listed above.

## Related Mods

- [State of Nature - Patch](https://github.com/HendersonT/StateOfNature-Patch) — Multiplayer sync patches for 450+ mods
- [State of Nature - Integration](https://github.com/HendersonT/StateOfNature-Integration) — Research consolidation and menu cleanup

## License

MIT — use it, fork it, learn from it, share it. See [LICENSE](LICENSE).
