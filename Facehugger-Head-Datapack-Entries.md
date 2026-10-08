This page explains how to add or override facehugger positioning data through a datapack. These entries control where a facehugger sits while riding a supported host entity.

## What these entries do

Each entry defines everything the facehugger renderer needs for a host entity, in one file:

1. **Head geometry**: the host's head `size`, `position`, and `pivot`.
2. **Offsets**: the `vertical_offset` and `face_offset` expressions that place the facehugger on the face.

All of this is data-driven. There is no hard-coded table in the mod. Every supported vanilla entity ships as a JSON file in the mod's built-in datapack (see [Built-in entries](#built-in-entries)), and you can override any of them or add new hosts, including modded entities.

If a host has no entry, the facehugger is not repositioned while riding it.

> **Upgrading from an older version?** Head geometry and offsets used to be separate, with geometry in code and offsets in `ovomorphosis_head_offsets`. That folder is no longer read. See [Migrating old offset files](#migrating-old-offset-files).

## Datapack folder structure

```text
my_facehug_data/
├─ pack.mcmeta
└─ data/
   └─ <namespace>/
      └─ ovomorphosis_head_data/
         └─ <entry_name>.json
```

Example:

```text
my_facehug_data/
├─ pack.mcmeta
└─ data/
   └─ mypack/
      └─ ovomorphosis_head_data/
         ├─ cow.json
         ├─ villagers.json
         └─ example_beast.json
```

## JSON format

This is the built-in entry for cows and mooshrooms:

```json
{
  "entities": ["minecraft:cow", "minecraft:mooshroom"],
  "size": [8, 8, 6],
  "position": [-4, 16, -14],
  "pivot": [0, 20, -8],
  "vertical_offset": "-size_y / 2",
  "face_offset": "size_z"
}
```

### Fields

| Field | Required | Description |
|---|---:|---|
| `entities` | No | List of entity type IDs this entry applies to. Use this when several entities share the same head, such as cow and mooshroom. |
| `entity` | No | A single entity type ID. Used only if `entities` is absent. |
| `size` | Yes | Head cube size `[x, y, z]`, in model pixels. |
| `position` | Yes | Head cube position `[x, y, z]`, in model pixels. |
| `pivot` | Yes | Head pivot point `[x, y, z]`, in model pixels. |
| `vertical_offset` | Yes | Expression for the Y translation in the host's rotated head space. Controls up/down placement. |
| `face_offset` | Yes | Expression for the Z translation in the host's rotated head space. Controls how far forward the facehugger sits on the face. |

All six data fields are required. An entry that is missing any of them fails to load.

### Choosing which entities an entry applies to

The loader resolves targets in this order:

1. `entities`, if present.
2. `entity`, if present.
3. Otherwise, `minecraft:<file_path>`. For example, `cow.json` with neither field applies to `minecraft:cow`.

The file-name fallback is convenient for single vanilla entities. For modded entities, or for anything readers need to understand at a glance, set `entity` or `entities` explicitly.

### Units

`size`, `position`, and `pivot` are written in **model pixels**, the same units Blockbench shows. You can copy them straight from the host's model. The mod converts them to blocks (1/16) when loading.

That means the **expression variables are in blocks**. For example, with a cow's head (`size` `[8, 8, 6]`), `size_z` is `0.375`. A literal such as `0.2` in an expression means 0.2 blocks, a little over 3 pixels.

## Available expression variables

| Variable | Meaning |
|---|---|
| `size_x` | Host head width. |
| `size_y` | Host head height. |
| `size_z` | Host head depth. |
| `pivot_x` | Host head pivot X. |
| `pivot_y` | Host head pivot Y. |
| `pivot_z` | Host head pivot Z. |
| `parasite_height` | Facehugger bounding-box height. |
| `parasite_width` | Facehugger bounding-box width. |

`position` is required in every entry but is not currently available as an expression variable.

Expressions are strings, not raw JSON numbers. They support numbers, the variables above, `+`, `-`, `*`, `/`, parentheses, and a leading minus:

```json
"-size_y"
```

```json
"size_z + (size_z / 2) + parasite_height"
```

```json
"-size_y - (size_y / 1.9)"
```

## Example entries

### Villager (built-in)

```json
{
  "entities": ["minecraft:villager", "minecraft:wandering_trader", "minecraft:evoker", "minecraft:illusioner", "minecraft:pillager", "minecraft:vindicator", "minecraft:witch", "minecraft:zombie_villager"],
  "size": [8, 10, 8],
  "position": [-4, 24, -4],
  "pivot": [0, 24, 0],
  "vertical_offset": "-size_y / 2",
  "face_offset": "size_z - 0.2"
}
```

All villager-shaped heads share one entry. The facehugger sits 0.2 blocks further back than the plain `size_z` default so it hugs the face instead of floating off the nose.

### Hoglin (built-in, tuned with literals)

```json
{
  "entities": ["minecraft:hoglin", "minecraft:zoglin"],
  "size": [14, 6, 19],
  "position": [-7, 21, -24],
  "pivot": [0, 22, -5],
  "vertical_offset": "-0.8",
  "face_offset": "1.25"
}
```

Hosts with long or angled heads (hoglin, camel, llama, horse, ravager) are tuned with plain numbers instead of expressions. Literals are fine whenever an offset doesn't need to scale with head or facehugger size.

### Tuning a built-in entry

To move the facehugger slightly further forward on cows and mooshrooms, override `data/ovomorphosis/ovomorphosis_head_data/cow.json` with:

```json
{
  "entities": ["minecraft:cow", "minecraft:mooshroom"],
  "size": [8, 8, 6],
  "position": [-4, 16, -14],
  "pivot": [0, 20, -8],
  "vertical_offset": "-size_y / 2",
  "face_offset": "size_z + 0.1"
}
```

Keep the geometry from the built-in entry and change only the offsets.

### Modded entity

```json
{
  "entity": "examplemod:example_beast",
  "size": [10, 9, 8],
  "position": [-5, 18, -12],
  "pivot": [0, 20, -6],
  "vertical_offset": "-size_y / 2",
  "face_offset": "size_z + (parasite_width / 2)"
}
```

Modded hosts need nothing in code. Take the head cube's size, position, and pivot from the entity's model, then tune the offsets.

If the other mod isn't installed, the entry is skipped with a warning and nothing else is affected. This means compatibility entries for optional mods are safe to ship.

## Built-in entries

| File | Entities | `size` | `position` | `pivot` | `vertical_offset` | `face_offset` |
|---|---|---|---|---|---|---|
| `camel.json` | camel | `[7, 8, 19]` | `[-3.5, 22, -24]` | `[0, 23, -9]` | `0.8` | `1.31` |
| `cow.json` | cow, mooshroom | `[8, 8, 6]` | `[-4, 16, -14]` | `[0, 20, -8]` | `-size_y / 2` | `size_z` |
| `dolphin.json` | dolphin | `[2, 2, 4]` | `[-1, 0, -13]` | `[0, 0, -3]` | `-size_y / 2` | `size_z` |
| `donkey.json` | donkey, mule | `[6, 5, 7]` | `[-3, 28, -11]` | `[0, 22, -9]` | `-size_y / 2` | `size_z + 0.2` |
| `fox.json` | fox | `[8, 6, 6]` | `[-4, 3.5, -8]` | `[1, 7.5, -3]` | `-size_y / 2` | `size_z` |
| `goat.json` | goat | `[5, 7, 10]` | `[-3, 16, -14]` | `[-0.5, 10, 0]` | `size_y / 2` | `size_z * 1.4` |
| `hoglin.json` | hoglin, zoglin | `[14, 6, 19]` | `[-7, 21, -24]` | `[0, 22, -5]` | `-0.8` | `1.25` |
| `horse.json` | horse | `[6, 5, 7]` | `[-3, 28, -11]` | `[0, 22, -9]` | `0.05` | `0.95` |
| `llama.json` | llama, trader llama | `[4, 4, 9]` | `[-2, 27, -16]` | `[0, 17, -11]` | `0.4` | `0.3` |
| `panda.json` | panda | `[13, 10, 9]` | `[-6.5, 7.5, -21]` | `[0, 12.5, -17]` | `-size_y / 2` | `size_z - 0.2` |
| `pig.json` | pig | `[8, 8, 8]` | `[-4, 8, -14]` | `[0, 12, -6]` | `-size_y / 2` | `size_z` |
| `piglin.json` | piglin, piglin brute | `[10, 8, 8]` | `[-5, 24, -4]` | `[0, 24, 0]` | `-size_y / 2` | `size_z - 0.2` |
| `player.json` | player | `[8, 8, 8]` | `[-4, 24, -4]` | `[0, 24, 0]` | `-size_y / 2` | `size_z` |
| `polar_bear.json` | polar bear | `[7, 7, 7]` | `[-3.5, 10, -19]` | `[0, 14, -19]` | `-size_y / 2` | `size_z` |
| `ravager.json` | ravager | `[16, 20, 16]` | `[-8, 14, -24]` | `[0, 14, -12.5]` | `0.15` | `1.05` |
| `sheep.json` | sheep | `[6, 6, 8]` | `[-3, 16, -14]` | `[0, 18, -8]` | `-size_y / 2` | `size_z` |
| `sniffer.json` | sniffer | `[13, 18, 11]` | `[-6.5, 5, -31]` | `[0, 12.5, -19.5]` | `-size_y / 2` | `size_z + 0.7` |
| `villager.json` | villager, wandering trader, evoker, illusioner, pillager, vindicator, witch, zombie villager | `[8, 10, 8]` | `[-4, 24, -4]` | `[0, 24, 0]` | `-size_y / 2` | `size_z - 0.2` |
| `wolf.json` | wolf | `[6, 6, 4]` | `[-3, 7.5, -9]` | `[1, 10.5, -7]` | `-size_y / 2` | `size_z` |

## Overriding built-in entries

Built-in entries live in the mod jar under:

```text
data/ovomorphosis/ovomorphosis_head_data/
```

To replace one, put a file at the **same namespace and path** in your datapack, for example `data/ovomorphosis/ovomorphosis_head_data/cow.json`. Your datapack's version replaces the built-in one entirely, so copy the whole entry and change what you need. If a built-in file covers several entities, your override covers whichever entities you list.

You can also target an already-covered entity from a file with a different name. If two files target the same entity, one of them wins and the log shows a `defined more than once, overriding` warning. Which file wins is not guaranteed, so overriding by the same path is the reliable method.

## How the game loads entries

On world load and on `/reload`, the loader reads every JSON file under:

```text
data/<namespace>/ovomorphosis_head_data/*.json
```

For each file, it:

1. Parses the geometry and both offset expressions. A malformed file is skipped and logged as an error.
2. Resolves the target entity IDs (`entities`, then `entity`, then the file name).
3. Looks up each ID in the entity registry. Unknown IDs are skipped with a warning; the file's other entities still load.
4. Stores the entry for each resolved entity.

After loading, the mod logs:

```text
Loaded <count> entity head data entries
```

The count is per entity, not per file. A file that lists three entities adds three.

### Multiplayer

Entries are loaded on the server and sent to each client when it joins and after every `/reload`. On a server, the server's datapacks decide the positioning. Clients don't need their own copy of the datapack.

## Testing workflow

1. Create or edit your JSON file.
2. Put the datapack in the world's `datapacks` folder.
3. Run `/reload`.
4. Check the log for the loaded entry count, and for any warnings or errors naming your file.
5. Spawn the host entity and attach a facehugger.
6. Adjust `vertical_offset` and `face_offset` until the model sits correctly, running `/reload` after each change.

## Tuning tips

- Get the geometry right first. Copy `size`, `position`, and `pivot` from the model exactly, then tune only the offsets.
- Start with simple expressions before adding parasite-size adjustments.
- Use `size_y` for up/down placement and `size_z` for forward/back placement.
- Use `parasite_height` or `parasite_width` when the offset should scale with the facehugger's size.
- Remember that literals are in blocks: `0.0625` is one pixel.

## Troubleshooting

### The entry does not load

Check that the file is in:

```text
data/<namespace>/ovomorphosis_head_data/<entry>.json
```

Then check that all five data fields are present: `size`, `position`, `pivot`, `vertical_offset`, `face_offset`. The vectors must be lists of exactly three numbers.

### The log warns about an unknown entity type

The ID isn't a registered entity. Check the namespace and path, for example `minecraft:cow` or `examplemod:example_beast`. If the ID belongs to a mod that isn't installed, the warning is expected and harmless.

### The log warns that an entity is defined more than once

Two files target the same entity. Remove one of them, or override the built-in entry by its exact path instead. See [Overriding built-in entries](#overriding-built-in-entries).

### My file is in `ovomorphosis_head_offsets` and does nothing

That folder is no longer read. See [Migrating old offset files](#migrating-old-offset-files).

### The facehugger sits inside the head

Increase `face_offset`, for example:

```json
"face_offset": "size_z + parasite_height"
```

### The facehugger is too high or too low

Adjust `vertical_offset`, for example:

```json
"vertical_offset": "-size_y / 2"
```

or:

```json
"vertical_offset": "-size_y"
```

### It works in singleplayer but not on a server

Make sure the datapack is installed on the **server**, not only on your client.

## Migrating old offset files

Older versions read offsets from `ovomorphosis_head_offsets` and kept head geometry in code. To convert an old offset file:

1. Move it to `ovomorphosis_head_data` in the same namespace.
2. Add `size`, `position`, and `pivot`. For vanilla entities, copy them from [Built-in entries](#built-in-entries).
3. Keep your existing `vertical_offset` and `face_offset` as they are. The expression grammar and variables have not changed.

Old offset files for entities without built-in geometry never had a visible effect. They now work once you add the geometry fields.

## Minimal template

```json
{
  "entity": "minecraft:replace_me",
  "size": [8, 8, 8],
  "position": [-4, 24, -4],
  "pivot": [0, 24, 0],
  "vertical_offset": "-size_y / 2",
  "face_offset": "size_z + parasite_height"
}
```
