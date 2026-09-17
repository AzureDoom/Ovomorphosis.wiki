# Datapack Tag Customization

Ovomorphosis uses Minecraft's built-in **datapack tag system** to control a number of behaviors, including:

- Which entities can become standard Xenomorph hosts
- Which entities produce Runners
- Which entities Facehuggers should ignore
- Which entities are resistant to Xenomorph acid
- Which helmets prevent Facehugger attachment
- Which blocks are resistant to acid
- Which blocks Xenomorph AI considers dangerous
- Which blocks Xenomorphs are allowed to break

This allows modpack developers and server owners to add compatibility for other mods **without modifying Ovomorphosis itself**.

Ovomorphosis supports both **Minecraft 1.21.1** and **Minecraft 1.20.1**, but the datapack folder structure differs slightly between the two versions.

---

# Important: 1.21.1 vs 1.20.1 Tag Paths

Minecraft 1.21 changed many datapack directory names from **plural** to **singular**.

The tag IDs themselves did **not** change.

For example:

```text
#ovomorphosis:xenomorph_host
```

is still the same tag on both versions.

Only the folder containing the JSON file changes.

| Registry | Minecraft 1.21.1 | Minecraft 1.20.1 |
| --- | --- | --- |
| Entity Types | `tags/entity_type/` | `tags/entity_types/` |
| Items | `tags/item/` | `tags/items/` |
| Blocks | `tags/block/` | `tags/blocks/` |

Therefore, a datapack written for one Minecraft version may need its folders renamed before it works on the other version.

---

# Creating the Datapack

Place your datapack inside:

```text
world/
└── datapacks/
    └── ovomorphosis_compat/
```

The base structure is:

```text
ovomorphosis_compat/
├── pack.mcmeta
└── data/
    └── ovomorphosis/
```

The contents underneath `data/ovomorphosis/tags/` depend on your Minecraft version.

---

# Minecraft 1.21.1 Folder Structure

Minecraft 1.21.1 uses the newer **singular** tag directories.

```text
ovomorphosis_compat/
├── pack.mcmeta
└── data/
    └── ovomorphosis/
        └── tags/
            ├── entity_type/
            │   ├── acid_resistant_entities.json
            │   ├── facehugger_blacklist.json
            │   ├── runner_host.json
            │   └── xenomorph_host.json
            ├── item/
            │   └── facehugger_blocking_helmets.json
            └── block/
                ├── acid_resistant.json
                ├── danger_blocks.json
                └── weak_blocks.json
```

For example, the Xenomorph host tag is located at:

```text
data/ovomorphosis/tags/entity_type/xenomorph_host.json
```

The blocking helmet tag is:

```text
data/ovomorphosis/tags/item/facehugger_blocking_helmets.json
```

And the weak block tag is:

```text
data/ovomorphosis/tags/block/weak_blocks.json
```

---

# Minecraft 1.20.1 Folder Structure

Minecraft 1.20.1 uses the older **plural** tag directories.

```text
ovomorphosis_compat/
├── pack.mcmeta
└── data/
    └── ovomorphosis/
        └── tags/
            ├── entity_types/
            │   ├── acid_resistant_entities.json
            │   ├── facehugger_blacklist.json
            │   ├── runner_host.json
            │   └── xenomorph_host.json
            ├── items/
            │   └── facehugger_blocking_helmets.json
            └── blocks/
                ├── acid_resistant.json
                ├── danger_blocks.json
                └── weak_blocks.json
```

For example, the Xenomorph host tag is located at:

```text
data/ovomorphosis/tags/entity_types/xenomorph_host.json
```

The blocking helmet tag is:

```text
data/ovomorphosis/tags/items/facehugger_blocking_helmets.json
```

And the weak block tag is:

```text
data/ovomorphosis/tags/blocks/weak_blocks.json
```

---

# Quick Path Comparison

The following table shows every Ovomorphosis compatibility tag covered by this guide.

| Tag | 1.21.1 Path | 1.20.1 Path |
| --- | --- | --- |
| `xenomorph_host` | `tags/entity_type/xenomorph_host.json` | `tags/entity_types/xenomorph_host.json` |
| `runner_host` | `tags/entity_type/runner_host.json` | `tags/entity_types/runner_host.json` |
| `facehugger_blacklist` | `tags/entity_type/facehugger_blacklist.json` | `tags/entity_types/facehugger_blacklist.json` |
| `acid_resistant_entities` | `tags/entity_type/acid_resistant_entities.json` | `tags/entity_types/acid_resistant_entities.json` |
| `facehugger_blocking_helmets` | `tags/item/facehugger_blocking_helmets.json` | `tags/items/facehugger_blocking_helmets.json` |
| `acid_resistant` | `tags/block/acid_resistant.json` | `tags/blocks/acid_resistant.json` |
| `danger_blocks` | `tags/block/danger_blocks.json` | `tags/blocks/danger_blocks.json` |
| `weak_blocks` | `tags/block/weak_blocks.json` | `tags/blocks/weak_blocks.json` |

All paths above are relative to:

```text
data/ovomorphosis/
```

---

# Adding Entities as Xenomorph Hosts

The `xenomorph_host` entity tag determines which entities can act as normal hosts for a Facehugger and produce the standard Xenomorph lifecycle.

## Minecraft 1.21.1

Create:

```text
data/ovomorphosis/tags/entity_type/xenomorph_host.json
```

## Minecraft 1.20.1

Create:

```text
data/ovomorphosis/tags/entity_types/xenomorph_host.json
```

The contents of the file are the same on both versions:

```json
{
  "replace": false,
  "values": [
    "examplemod:scientist",
    "examplemod:soldier",
    "examplemod:colonist"
  ]
}
```

This adds all three entities as standard Xenomorph hosts.

If the other mod is optional, use:

```json
{
  "replace": false,
  "values": [
    {
      "id": "examplemod:scientist",
      "required": false
    }
  ]
}
```

---

# Adding Entities as Runner Hosts

The `runner_host` tag determines which entities should produce a **Runner** instead of a standard Xenomorph.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/entity_type/runner_host.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/entity_types/runner_host.json
```

Example contents:

```json
{
  "replace": false,
  "values": [
    "examplemod:deer",
    "examplemod:boar",
    "examplemod:large_dog"
  ]
}
```

The JSON itself does not need to change between Minecraft versions.

Only the folder location changes.

---

# Facehugger Blacklist

The Facehugger blacklist determines which entities **cannot be used as Facehugger hosts**.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/entity_type/facehugger_blacklist.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/entity_types/facehugger_blacklist.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:robot",
    "examplemod:ghost",
    "examplemod:slime_creature"
  ]
}
```

You can also add an entire entity tag:

```json
{
  "replace": false,
  "values": [
    {
      "id": "#examplemod:robots",
      "required": false
    }
  ]
}
```

---

# Acid Resistant Entities

The `acid_resistant_entities` tag determines which entities should be resistant to Ovomorphosis' Xenomorph acid.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/entity_type/acid_resistant_entities.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/entity_types/acid_resistant_entities.json
```

Example:

```json
{
  "replace": false,
  "values": [
    {
      "id": "examplemod:synthetic",
      "required": false
    },
    {
      "id": "examplemod:armored_robot",
      "required": false
    }
  ]
}
```

---

# Facehugger Blocking Helmets

The `facehugger_blocking_helmets` item tag controls which items prevent Facehugger attachment when worn as a helmet.

This tag is particularly important to place in the correct folder because the folder changed from `items` to `item` in Minecraft 1.21.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/item/facehugger_blocking_helmets.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/items/facehugger_blocking_helmets.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:space_helmet",
    "examplemod:combat_helmet",
    "examplemod:sealed_hazmat_helmet"
  ]
}
```

---

# Acid Resistant Blocks

The `acid_resistant` block tag controls which blocks cannot be destroyed by Ovomorphosis' acid mechanics.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/block/acid_resistant.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/blocks/acid_resistant.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:reinforced_steel",
    "examplemod:titanium_block",
    "examplemod:alien_alloy"
  ]
}
```

Entire block tags can also be included:

```json
{
  "replace": false,
  "values": [
    {
      "id": "#examplemod:reinforced_blocks",
      "required": false
    }
  ]
}
```

---

# Danger Blocks

The `danger_blocks` tag tells Ovomorphosis' AI which blocks should be treated as hazardous while navigating.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/block/danger_blocks.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/blocks/danger_blocks.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:electrified_floor",
    "examplemod:acid_pool",
    "examplemod:industrial_fire"
  ]
}
```

This can be used for modded hazards that Xenomorph AI should avoid when possible.

---

# Weak Blocks

The `weak_blocks` tag determines which blocks Ovomorphosis considers weak enough for Xenomorphs to break through.

## Minecraft 1.21.1

```text
data/ovomorphosis/tags/block/weak_blocks.json
```

## Minecraft 1.20.1

```text
data/ovomorphosis/tags/blocks/weak_blocks.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:thin_metal_panel",
    "examplemod:glass_wall",
    "examplemod:wooden_barricade"
  ]
}
```

You can also reference another block tag:

```json
{
  "replace": false,
  "values": [
    {
      "id": "#examplemod:breakable_panels",
      "required": false
    }
  ]
}
```

> [!WARNING]
> Be careful when adding broad block tags to `weak_blocks`.
>
> A large or overly generic block tag may allow Xenomorphs to destroy significantly more of a player's structure than intended.

---

# Converting a Datapack Between 1.20.1 and 1.21.1

For the Ovomorphosis tags covered in this guide, converting the datapack is generally very simple.

## 1.20.1 → 1.21.1

Rename:

```text
tags/entity_types/
```

to:

```text
tags/entity_type/
```

Rename:

```text
tags/items/
```

to:

```text
tags/item/
```

Rename:

```text
tags/blocks/
```

to:

```text
tags/block/
```

For example:

```text
1.20.1:
data/ovomorphosis/tags/entity_types/xenomorph_host.json

1.21.1:
data/ovomorphosis/tags/entity_type/xenomorph_host.json
```

The contents of `xenomorph_host.json` can remain unchanged.

## 1.21.1 → 1.20.1

Do the reverse:

```text
entity_type → entity_types
item        → items
block       → blocks
```

For example:

```text
1.21.1:
data/ovomorphosis/tags/block/weak_blocks.json

1.20.1:
data/ovomorphosis/tags/blocks/weak_blocks.json
```

---

# Example: Same Compatibility Datapack on Both Versions

Suppose you want to add:

```text
examplemod:marine
```

as a Xenomorph host.

The JSON is identical on both versions:

```json
{
  "replace": false,
  "values": [
    {
      "id": "examplemod:marine",
      "required": false
    }
  ]
}
```

The only difference is where it goes.

### Minecraft 1.21.1

```text
data/
└── ovomorphosis/
    └── tags/
        └── entity_type/
            └── xenomorph_host.json
```

### Minecraft 1.20.1

```text
data/
└── ovomorphosis/
    └── tags/
        └── entity_types/
            └── xenomorph_host.json
```

Both files modify the same tag:

```text
#ovomorphosis:xenomorph_host
```

---

# Common Version Mistake

One of the most common problems when copying a datapack between Ovomorphosis versions is using the correct JSON but the wrong directory name.

For example, this is correct for **1.20.1**:

```text
data/ovomorphosis/tags/entity_types/xenomorph_host.json
```

but will not define the intended entity type tag correctly on **1.21.1**.

For 1.21.1 it must instead be:

```text
data/ovomorphosis/tags/entity_type/xenomorph_host.json
```

Likewise:

```text
1.20.1:
tags/blocks/weak_blocks.json

1.21.1:
tags/block/weak_blocks.json
```

and:

```text
1.20.1:
tags/items/facehugger_blocking_helmets.json

1.21.1:
tags/item/facehugger_blocking_helmets.json
```

If the JSON looks correct but Ovomorphosis appears to completely ignore your additions, **check the tag folder name first**.

---

# Using `replace`

For compatibility datapacks, you should normally use:

```json
"replace": false
```

This adds your values to the entries already provided by Ovomorphosis.

For example:

```json
{
  "replace": false,
  "values": [
    "examplemod:marine"
  ]
}
```

Using:

```json
"replace": true
```

instead causes the datapack to replace definitions from lower-priority datapacks.

Unless you intentionally want to redefine the entire Ovomorphosis tag, leave this set to:

```json
"replace": false
```

---

# Available Ovomorphosis Compatibility Tags

| Tag | Type | Purpose |
| --- | --- | --- |
| `#ovomorphosis:xenomorph_host` | Entity Type | Entities that produce the standard Xenomorph lifecycle |
| `#ovomorphosis:runner_host` | Entity Type | Entities that produce the Runner lifecycle |
| `#ovomorphosis:facehugger_blacklist` | Entity Type | Entities Facehuggers cannot use as hosts |
| `#ovomorphosis:acid_resistant_entities` | Entity Type | Entities resistant to Xenomorph acid |
| `#ovomorphosis:facehugger_blocking_helmets` | Item | Helmets that prevent Facehugger attachment |
| `#ovomorphosis:acid_resistant` | Block | Blocks that resist Xenomorph acid |
| `#ovomorphosis:danger_blocks` | Block | Blocks treated as hazardous by Xenomorph AI |
| `#ovomorphosis:weak_blocks` | Block | Blocks Xenomorphs can break through |

Remember:

```text
Minecraft 1.21.1
entity_type
item
block
```

versus:

```text
Minecraft 1.20.1
entity_types
items
blocks
```

The **tag IDs remain the same** regardless of version.
