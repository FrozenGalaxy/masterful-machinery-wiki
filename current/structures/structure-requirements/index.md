---
layout: default
title: "Structure Requirements"
---

# Structure Requirements

Structure `key` entries define which block or port can occupy each non-space character in `layout`. Each example below is one entry in the root `key` object.

## Exact block

```json
"A": {
  "block": "minecraft:glass"
}
```

This requires the block at every `A` position to be glass.

## Specific port

```json
"A": {
  "port": "mm:my_port",
  "input": true
}
```

`port` uses the base port id from `config/mm/ports`, without the generated `_input` or `_output` suffix. The optional `input` flag selects an input (`true`) or output (`false`); omit it to accept either variant.

Add `"anywhere": true` to let this port requirement match any candidate port position in the structure instead of only its layout position:

```json
"I": { "port": "mm:my_port", "input": true, "anywhere": true }
```

## Port type

```json
"I": {
  "portType": "mm:item",
  "input": true,
  "minTier": 1,
  "maxTier": 3
}
```

This matches an item port in the selected tier range. `input` is optional. Tier bounds are optional; the defaults are tier `1` and no upper limit. A port's tier rank comes from its config. `"anywhere": true` applies the same flexible-position behavior as for a specific port.

## Movable or optional ports

Mark any non-port key with `"allowPort": true` to make its layout positions slots where matching structure ports may be placed. The port key's own type, direction, tier, and other requirements still apply. If a port moves onto one of these slots, its original port position must contain a block accepted by an `allowPort` key.

Use `"minPorts"` and `"maxPorts"` on a `port` or `portType` key to set how many matching ports the structure takes:

```json
{
  "layout": [["IICGG"]],
  "key": {
    "I": {
      "portType": "mm:item",
      "input": true,
      "minPorts": 1,
      "maxPorts": 3
    },
    "C": { "block": "mm:my_controller" },
    "G": { "block": "minecraft:glass", "allowPort": true }
  }
}
```

In this example, the structure accepts one to three item input ports. An item port may take a `G` position, while the block accepted by `G` fills any `I` position left empty. `minPorts` defaults to the number of ports drawn in the layout, or `0` when the port key has a valid `"replaceWith"` value. `maxPorts` defaults to the drawn count, but never below the minimum. A negative `maxPorts` means no upper limit.

A port key's `"replaceWith"` names a one-character, non-port key in the same structure. Its block fills each drawn position where that port is omitted. This makes the port optional without needing an `allowPort` slot:

```json
"F": { "portType": "mm:fluid", "input": true, "replaceWith": "B" },
"B": { "block": "minecraft:iron_block" }
```

Here, every `F` position without a fluid input must contain an iron block. Set `minPorts` if at least one of these ports must be present. Port slot behavior is enabled when the structure has an `allowPort` key or a valid `replaceWith` key.

## Block tag

```json
"A": {
  "tag": "minecraft:wool"
}
```

This matches any block in the vanilla `minecraft:wool` block tag. Structure `tag` requirements match block tags, not item tags.

## Blockstate properties

The `properties` modifier narrows a base block, tag, or state-list requirement. Property values are strings and must be valid for the matched block state.

```json
"A": {
  "block": "minecraft:oak_log",
  "properties": [
    { "property": "axis", "value": "x" }
  ]
}
```

Directional properties rotate with the structure where supported.

## Named state lists

Define reusable alternatives under the structure root's `stateLists` object. Each named state maps to a normal structure-piece requirement; `defaultIgnored` optionally allows blocks not matching any listed state.

```json
{
  "stateLists": {
    "casings": {
      "basic": { "block": "minecraft:bricks" },
      "reinforced": { "tag": "minecraft:wool" },
      "defaultIgnored": false
    }
  },
  "key": {
    "A": { "stateList": "casings", "nameTranslationKey": "block.example.casings" }
  }
}
```

`nameTranslationKey` is optional and changes the displayed name for the state-list requirement. The recognized state names can be used by state-aware integrations and tools.

## Input Gateway and Pattern Port helpers

An Input Gateway or Pattern Port can stand in for a non-port structure key when that key sets `allowHelper` to `true`. The default is `false`; port requirements can never be replaced by helpers.

```json
{
  "maxHelpers": 2,
  "layout": [["AAA", "ACA", "AAA"]],
  "key": {
    "A": { "block": "minecraft:bricks", "allowHelper": true },
    "C": { "block": "mm:my_controller" }
  }
}
```

`maxHelpers` limits how many helper blocks may replace structure blocks at once. It defaults to `-1` (no limit); `0` disallows helpers even when a key allows them. See [Ports](../../ports/) for where the gateway and Pattern Port can be placed.

Operators can override the allowed key characters and helper limit per structure in the Structure Builder's **Categories (Admin)** tab. A saved admin rule replaces that structure's JSON or KubeJS helper settings; use **Reset** to return to the structure settings.
