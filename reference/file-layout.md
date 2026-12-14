---
layout: default
title: "File Layout"
---

# File Layout

## Config-generated blocks

Masterful Machinery reads generated controller, port, and extra-block definitions from the instance config folder:

```text
.minecraft/config/mm/
├─ controllers/
│  └─ my_controller.json
├─ ports/
│  └─ my_item_port.json
└─ extras/
   └─ my_circuit.json
```

The config loaders recursively scan those folders and load files ending in `.json`.
`config/mm/working_effects.json` is an optional per-controller override for working sounds and particles; it is not a generated block definition.

## Datapack data

Structures and processes are datapack content:

```text
<datapack>/
├─ pack.mcmeta
└─ data/
   └─ mypack/
      └─ mm/
         ├─ structures/
         │  └─ my_structure.json
         └─ processes/
            └─ my_recipe.json
```

The runtime ids are derived from the datapack namespace and path. For example:

```text
data/mypack/mm/structures/coke_oven.json
```

becomes:

```text
mypack:coke_oven
```

and:

```text
data/mypack/mm/processes/coke_oven/charcoal.json
```

becomes:

```text
mypack:coke_oven/charcoal
```

Structure Builder gallery structures use `data/<namespace>/structure_builder/structures/**/*.nbt`, including bundled templates under `data/mm/structure_builder/structures/`. Variant rules for those structures use `data/<namespace>/structure_builder/variants/*.json`. The older `mm_builder_structures`, `mbtool_structures`, and `spatial_structures` paths are no longer read; move existing files into the new folder.

## KubeJS alternative

If KubeJS is installed, the source exposes the `MMEvents` event group:

```js
MMEvents.registerControllers(event => {}) // startup
MMEvents.registerPorts(event => {})       // startup
MMEvents.registerExtraBlocks(event => {}) // startup
MMEvents.createStructures(event => {})    // server
MMEvents.createProcesses(event => {})     // server
MMEvents.builderStructures(event => {})   // server
MMEvents.recipeStarted(event => {})       // server
MMEvents.recipeFinished(event => {})      // server
```

Controllers and ports are startup content. Structures and process recipes are server content.
