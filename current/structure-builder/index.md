---
layout: default
title: "Structure Builder"
---

# Structure Builder

The Structure Builder is a rechargeable tool for previewing, building, completing, and dismantling multiblocks. It can place Masterful Machinery structures and supported `.nbt` multiblocks from other mods.

## Choose a structure and inspect materials

Hold the tool and **Shift+use** to open its screen. The **Structures** tab has a searchable, categorized gallery. Select a card to open its detail page, with a 3D preview, layer controls, size and block count, and port-tier information. Drag to rotate the preview, Shift-drag to pan, and scroll to zoom.

The detail page has a **Materials** list and, for MM structures, a **Ports** list. The top-level **Store** tab holds the tool's 54-slot storage, the player's inventory, an FE meter, and the selected structure's missing materials. Stackable items in tool storage can reach 512 per slot. When ME use is enabled and the bound network is reachable, its stock is included in material counts.

The top-level **Settings** tab chooses a preferred tier for each port type and direction, and holds the per-tool **Instant build & dismantle**, **Use ME network**, and **Auto-craft missing** options. A structure still clamps a preferred port tier to the range its layout accepts. The tier choices and per-tool options are saved on the tool.

The structure detail page explains movable or optional port requirements. When a required `portType` position is missing, its diagnostics list the fitting registered port tiers so it is easier to choose a replacement.

## Preview and build

Right-click a block while holding the tool to preview the selected structure at that target. The hologram marks planned blocks and obstructions; rotate with **Shift+scroll**. Right-click again to start building when the structure is clear. The server checks that the tool is still carried, the target is within range and loaded, materials and FE are available, placement is allowed, and the positions are unobstructed. A blocked position stops the build before any blocks are placed.

Press **G** (rebindable) to anchor the current target and facing. You can move away and right-click to place the structure at the saved anchor. Press G again to release the anchor. The anchor is saved on the tool and cleared when a build job is accepted; a rejected build keeps it.

The default target range is 64 blocks. Operators can change `tool.buildRange` from 5 to 128 blocks in the server config. Targeting stops at unloaded terrain.

### Placement speed

Server setting `tool.buildMode` selects `SEQUENTIAL` (default), `LAYER_BY_LAYER` (bottom up, with an MM controller placed first), or `INSTANT` (one server tick). `tool.buildBlocksPerTick` controls sequential and layer placement from 1 to 1024 blocks per tick (default 2). The per-tool **Instant build & dismantle** option makes a sequential build or dismantle happen in one tick; an explicit server mode takes precedence. All modes still consume blocks and energy and enforce placement protection. Controller Assemble uses its own speed.

## Complete or dismantle a machine

Right-click an incomplete MM controller with the tool to finish its selected structure, like the controller's Assemble action. To dismantle a formed MM machine, hold the rebindable **F** key (the default), or **Shift+right-click twice** to confirm. With the default binding, off-hand swapping is suppressed while you hold the tool so F can dismantle. Returned blocks go to tool storage, then the player's inventory, then the ground. Normal block-breaking drops and protection checks apply. Dismantling is available for recognized builder structures too; it requires a complete matching structure and does not require an MM controller.

## Energy and materials

The default tool capacity is 1,000,000 FE. Placing a block costs 50 FE and dismantling one costs 25 FE; creative mode is free. It accepts up to 10,000 FE per tick from a charger. These values are configurable under `[tool]` in `mm-common.toml`. Build materials are taken from tool storage, then player inventory, then (if enabled) the linked ME network.

## Applied Energistics 2

Shift+right-click an AE2 network block, including a Wireless Access Point, to bind the tool to that ME network. In Settings, enable **Use ME network** and optionally **Auto-craft missing**. With auto-crafting enabled, one build click requests missing blocks for which the network has patterns and shows progress/status above the hotbar. Requests wait when all suitable crafting CPUs are busy. Once every requested craft succeeds, the build resumes at the saved target without another click. A failed craft needs attention before you try again. Network access follows AE2/FTB team ownership checks. Refunds return to the player, not to ME storage.

## Other mods' multiblocks

The gallery loads `.nbt` structures from `data/<namespace>/structure_builder/structures/`; MM's bundled templates use `data/mm/structure_builder/structures/`. Older `mm_builder_structures/`, `mbtool_structures/`, and `spatial_structures/` folders are no longer read, so move existing files into the new folder. Structures with unavailable blocks are skipped. These structures have no controller or port-tier selection, and block-entity data is ignored; a structure containing blocks with no placeable item cannot be built. The gallery refreshes on login and `/reload`.

Operators (permission level 2) can create and manage gallery categories in the **Categories (Admin)** tab. Assign a selected structure with the category controls; assignments persist across restarts and datapack reloads. The same tab lets operators choose which structure keys may be replaced by Input Gateways or Pattern Ports and set the per-structure limit. These world-level rules replace the structure's JSON or KubeJS settings; **Reset** restores the structure settings. See [Structure Requirements](../structures/structure-requirements/) for the data-pack fields.

KubeJS can modify the non-MM gallery on the server:

```js
MMEvents.builderStructures(event => {
  event.remove('mbtool:woot/woot_tier_1_copper')
  event.removeNamespace('mbtool')
  event.add('pack:my_reactor', 'pack:structures/my_reactor.nbt')
})
```

The first argument to `add` is the gallery structure ID; the second is the resource location of its `.nbt` file. The added file must be available as a datapack resource.

## Generated Mekanism structures

When their required blocks are installed, the gallery includes adjustable **Industrial Turbine**, **Thermoelectric Boiler**, and **Fission Reactor** structures. The boiler needs Mekanism; the turbine and fission reactor also need Mekanism Generators. Select one and open its detail page's **Settings** tab to change its generated layout; the settings are saved on the tool.

* **Industrial Turbine:** size 5–17 (an even selection rounds down to the next odd size), height 5–18, rotor and coil counts (or **Auto**), saturating condensers on/off, and structural glass on/off. Fit two turbine blades on each rotor by hand after building.
* **Thermoelectric Boiler:** size 3–18, height 6–18, superheating layer count and disperser height (or **Auto**), and structural glass on/off.
* **Fission Reactor:** size 3–18, height 4–18, checkerboard/full/sparse fuel layout, optional logic adapter, and structural glass on/off.

The gallery only offers a generated machine when all blocks needed for it are available.

## Structure variants

Datapacks can offer choices for replaceable blocks in an `.nbt` gallery structure. Add a JSON file at `data/<namespace>/structure_builder/variants/<name>.json`. `slot` names the placeholder block in the structure; the categories list gives each choice's translation key and its valid replacement blocks. `structures` may be one structure ID or a list of IDs with `*` wildcards.

```json
{
  "structures": ["mypack:reactor*"],
  "slot": "mypack:empty_modifier",
  "categories": [
    {
      "name": "mypack.variant.cooling",
      "blocks": ["mypack:basic_cooler", "mypack:advanced_cooler"]
    }
  ]
}
```

Translate each category name in the pack's language file. In the structure detail page's **Variants** tab, a player chooses a block and how many slots it uses; the tool saves these choices per structure. **Auto** shares the remaining slots evenly among auto-counted choices; an unassigned category leaves its placeholder blocks in place. The tool checks the same choices for its preview, material list, and build.

## Config screen

Operators can edit server settings from the tool's Config tab. It includes targeting range, placement speed and mode, energy settings, controller assembly speed, port auto I/O, and other server options. Client visual settings are local to each client. See [Common Config](../common-config/) for defaults and ranges.
