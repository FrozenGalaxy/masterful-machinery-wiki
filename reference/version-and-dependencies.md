---
layout: default
title: "Version and Dependencies"
---

# Version and Dependencies

Values below were read from the upstream source.

The feature documentation was checked against upstream source commit `776a3e0a`, release `0.1.36.9`. Since release `0.1.36.4`, the reviewed changes add movable and optional port slots; update the Structure Builder with an ME-aware materials view, automatic builds after successful auto-crafting, adjustable Mekanism structures, and datapack-defined structure variants; and fix Round Robin selection for NBT-bearing inputs. JEI tooltip/count display fixes and the release-build workflow were also reviewed. Earlier reviewed changes include flex display and cost fixes, the energy overflow fix, per-player GeckoLib animation controls, the Structure Builder gallery path migration, safer recipe pauses and output preflight, persistent output priorities, the AE2 Pattern Port, server performance optimizations, controller blocker reasons, disabled Mystical Agriculture seeds in JEI, Structure Builder helper rules, and the dismantle key's `F` default.

| Property | Value |
|---|---|
| `mod_version` | `3-1.20.1-0.1.36.9` |
| `mc_version` | `1.20.1` |
| `jei_version` | `15.49.0.188` |
| `mekanism_version` | `1.20.1-10.4.16.80` |
| `kubejs_version` | `2001.6.5-build.16` |
| `rhino_version` | `2001.2.3-build.10` |
| `architectury_version` | `9.2.14` |
| `create_version` | `6.0.6-150` |
| `flywheel_version` | `1.0.4` |
| `botania_version` | `1.20.1-450-FORGE` |

The release build also compiles against GeckoLib `4.8.4`; GeckoLib remains optional at runtime and the declared supported range starts at `4.4`. Mystical Agriculture is also optional; MM reads its crop data only when installed for flex recipe essence, crux, and tier templates.

## Notes

* Main mod id: `mm`.
* Minecraft target: `1.20.1`.
* Loader target: Forge.
* JEI, Jade, Applied Energistics 2, Applied Mekanistics, KubeJS, Create, Mekanism, PneumaticCraft, Botania, GeckoLib, and Mystical Agriculture integration code is present in the source. Optional integrations activate only when their companion mod is loaded; AE2 is required for the Pattern Port.


## Project links

* [Official CurseForge](https://www.curseforge.com/minecraft/mc-mods/masterful-machinery-fork)
* [Latest third-party release / JAR](https://github.com/FrozenGalaxy/MasterfulMachinery/releases/latest)
* [Third-party source and build workflow](https://github.com/FrozenGalaxy/MasterfulMachinery)
* [Original upstream source](https://github.com/BOLTMAGIC/MasterfulMachinery)
