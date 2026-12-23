# How to Install
### What you need

| Requirement | Version |
|-------------|---------|
| [Paper](https://papermc.io/) or Folia | 26.3 or newer |
| Java | 25 or newer |
| [Towny](https://github.com/TownyAdvanced/Towny) | 0.103.3.0 or newer |
| Economy | Whatever Towny uses on your server, usually Vault with an economy plugin. Structures are paid from the town bank |

### Steps
1. Download the plugin, either a Release build from https://github.com/EcoRedux/TownyCivs/releases or a development build from https://github.com/EcoRedux/TownyCivs/actions
2. Stop the server and put the jar in the `/plugins` folder, the same folder where the Towny jar is.
3. Start the server. It creates a `TownyCivs` folder and prints `TownyCivs started` in the console. If it doesn't, read the log for errors and check your versions.
4. Give your players the permissions listed in [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage#permissions-your-players-need). Without them, only operators can use `/townycivs` and buy blueprints.

The first start also adds the `architect` and `manager` town ranks to Towny. If they don't work right away, restart the server once.

### Updating
Stop the server, replace the old jar with the new one, and start it again. Don't replace the jar while the server is running and don't use a plugin reloader, that causes errors. Your configs are kept, see [Folders](#folders) for how to get new default files.

### Where to go next
- [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage) - learn how to play with the plugin
- [Configuring Structure Files](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Configuring-Structure-Files) - change structures or make your own


# Folders
Upon the creation of the TownyCivs folder, you will be able to find 3 subfolders within it.
These folders are:

### guis (Likely will be Deprecated)
- Stores GUIs upon loading by the player, makes developers be able to config the GUI to their liking though this might be likely removed as there's a chance I'll either hardcode it or improve it upon proper release.
- Files here are never overwritten by an update. If a new version changes a menu, delete the old file and it will be created again.

### storage
- Stores one file per town with its structures, their inventories, power lines and conveyor belts.
- Make a backup of this folder before updating or changing a lot of structures.
- The history shown by `/t powerhistory` isn't stored here, Towny saves it together with the town.

### structures
- Where all the structure configuration files are, sorted to more subfolders for easier sorting. These default ones will provide a more Industrial Revolution experience compared to the Medieval setting of the original Civs plugin. They are configurable using the .conf format which will be showed in detail below. See [Configuring Structure Files](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Configuring-Structure-Files) for every key.


# The .conf format
Most of TownyCivs' configurable files are in the form of .conf files, which uses HOCON designed for easier editing and reading, which means for you the developer a more flexible and powerful configuration system, although less supported than the yaml(yml) format that most minecraft plugins support. 

To get started on understanding how to do the HOCON format you can use this guide for learning it.
https://docs.spongepowered.org/stable/en/server/getting-started/configuration/hocon.html

If you're familiar with configuring [BlueMap](https://github.com/BlueMap-Minecraft/BlueMap), then you can understand TownyCivs' formatting for structures, general config and more.

## Comparison of formats (HOCON, YAML, JSON)

### HOCON

```
foo {
  bar = "hello"
  count = 3

  enabled = true

  items = [1, 2, 3]

  nested {
    value = 42
  }
}
```

### YAML

```
foo:
  bar: "hello"
  count: 3
  enabled: true
  items:
    - 1
    - 2
    - 3
  nested:
    value: 42
```

### JSON
```
{
  "foo": {
    "bar": "hello",
    "count": 3,
    "enabled": true,
    "items": [1, 2, 3],
    "nested": {
      "value": 42
    }
  }
}
```


# settings.conf
The main configuration of the plugin comes from settings.conf and lets you configure the plugin-wide settings needed to get this plugin to your desired state. Below will explain every part of the configuration file starting from the first line.

After changing something, run `/townycivs reload` or restart the server.

> **Don't delete sections from this file.** Change the values instead. If a part is missing, the plugin can fail to load the config. The only section you can leave out is `conveyor`. To start over, delete the whole file and a new one is created.

## ```copy_defaults```
- Will copy the default structure files to the TownyCivs folder on startup if they are missing. Files you changed are not overwritten.
- If you delete a default structure, it comes back while this is on. Set it to `false` if you want to remove default structures.
- ```boolean```
- ```default: true```

## ```storage```
- Only `file` works right now, everything is saved in the `storage` folder. Setting this to `db` and filling in the `db_` options does nothing yet.
- ```string```
- ```default: file```

## ```debug```
- Prints more details in the console for one part of the plugin. Useful when something doesn't work, but turn it off again afterwards because it can print a lot.
- ```Map<String, boolean>```
- ```default:```
```
debug {
    conveyor: false      # items on conveyor belts
    power: false         # power system
    production: false    # what structures produce
}
```

## ```conveyor```
- How fast conveyor belts can go and how much power they use.
- Power per second = `base_power_draw` + (speed - `min_speed`) x `power_per_speed_unit`
- If this section is missing in an older file, these defaults are used. Add it to change them.
- ```Map<String, Double>```
- ```default:```
```
conveyor {
    default_speed: 2.0          # blocks per second for a new belt
    min_speed: 1.0
    max_speed: 6.0
    speed_step: 0.5             # change per click with the Conveyor Belt Tool
    base_power_draw: 1.0        # power per second at min_speed
    power_per_speed_unit: 0.75  # extra power per second for each block per second above that
}
```

## ```power_capacity``` 
- This maps Town Levels(0 for Ruins, 1 for Settlement, up to 8 for Metropolis if using standard Towny config) to how much power a town can generate. Batteries don't count towards it.
- The limit is per **tick**, and there are 20 ticks in a second. Level 1 with `150.0` can generate up to 3000 per second.
- **Changing these numbers has no effect right now.** The plugin always uses the default values below.
- ```Map<Integer, Double>```
 
- ```default:``` 
```
power_capacity {
    0: 0.0
    1: 150.0
    2: 250.0
    3: 500.0
    4: 1000.0
    5: 2000.0
    6: 4000.0
    7: 7500.0
    8: 15000.0
}
```


## ```toggle_town_points```
- This is meant to turn the Town Point system on or off, but **it has no effect right now**. Town points are always on.
- To play without town points, set `TownPointPrice: 0` in your structure files, or give every level a very high number in `town_points`.
- ```boolean```
- ```default: false```

## ```town_points```
- Maps Town Level to the amount of Town Points of a specific Town. Every structure uses up the points in its `TownPointPrice`, so players have to pick which structures they want at their town level. The points come on top of the `MaxCount` of each structure.
- They are checked when a player turns off edit mode of a structure, not when buying the blueprint.
- The names must match the town level names in Towny's config, with `_` instead of spaces. If you renamed the levels in Towny, change them here too. Use whole numbers.
- ```Map<String, Integer>```
- ```default:``` 
```
town_points {
    Ruins: 0
    Settlement: 10
    Hamlet: 20
    Village: 60
    Town: 100
    Large_Town: 140
    City: 200
    Large_City: 240
    Metropolis: 280
}
```

## ```block_database```
- Uses a Wildcard system to genericize blocks in the ```tc:material``` format so you don't have to manually type out which blocks the structure needs incase it want to accept any type of x block like planks and slabs. You can add additional tags incase you want to support more custom blocks for your server or any newer updates
- `*` matches any text, and you can list several blocks with a space between them. For example `sand: "sand red_sand"` lets you use `"tc:sand"` in a structure's `Blocks`.
- ```Map<String, String>```
- ```default:```
```
block_database {
  # --- Original ---
  wall: "*_wall"
  fence: "*_fence"
  fence_gate: "*_fence_gate"
  planks: "*_planks"
  wool: "*_wool"
  container: "chest barrel trapped_chest"
  sand: "sand red_sand"
  sign: "*_sign"
  lightning_rod: "*_lightning_rod lightning_rod"

  # --- Expanded Building Blocks ---
  log: "*_log"
  stripped_logs: "stripped_*_log"
  stem: "*_stem"
  wood: "*_wood"
  leaves: "*_leaves"
  sapling: "*_sapling"

  slab: "*_slab"
  stairs: "*_stairs"

  door: "*_door"
  trapdoor: "*_trapdoor"
  button: "*_button"
  pressure_plate: "*_pressure_plate"

  # --- Decor & Colors ---
  bed: "*_bed"
  carpet: "*_carpet"
  banner: "*_banner"
  concrete: "*_concrete"
  concrete_powder: "*_concrete_powder"
  stained_glass: "*_stained_glass"
  stained_glass_pane: "*_stained_glass_pane"
  terracotta: "*_terracotta"
  glazed_terracotta: "*_glazed_terracotta"
  shulker_box: "*_shulker_box"
  candle: "*_candle"

  # --- Nature & Resources ---
  ore: "*_ore"
  mushroom: "*_mushroom"
  coral: "*_coral"
}
```

## ```inventory_blocker_material```
- This is the material used in structure containers on their virtual inventories to as a limiter for slots.
- ```String```
- ```default: "minecraft:white_stained_glass_pane"```

## ```inventory_blocker_item_model```
- This is the text put in the `custom_model_data` strings of the Inventory Blocker, to have custom textures for it with a resource pack.
- ```String```
- ```default: "townycivs:inventory_blocker"```

## ```tools```
- The look of the four tools. You can change the item, the name and the texture.
- `model` is the `item_model` of the tool, for resource packs. This is different from `ItemModel` in structure files, which uses `custom_model_data`.
- Tools that players already have stop working if you change `material` or `model`, they need to craft new ones.
- ```default:```
```
tools {
  town_admin_tool {
    material: "minecraft:enchanted_book"
    model: "townycivs:town_admin_tool"
    name: "<gold><bold>Town Administration"
  }
  structure_edit_tool {
    material: "minecraft:paper"
    model: "townycivs:structure_edit_tool"
    name: "<gold><bold>Structure Edit Tool"
  }
  power_tool {
    material: "minecraft:redstone_torch"
    model: "townycivs:power_tool"
    name: "<yellow><bold>Power Line Tool"
  }
  conveyor_tool {
    material: "minecraft:minecart"
    model: "townycivs:conveyor_tool"
    name: "<aqua><bold>Conveyor Belt Tool"
  }
}
```

## ```MaxPoolCount```
- Maps pool tag names to town level-based structure count limits. Structures with matching tags share these pool limits, allowing you to create categories of structures (like factories, mines, farms) that have collective build limits.
- When a structure has a tag that matches a pool defined here, the town can only build a total number of structures with that tag up to the limit for their current town level.
- Multiple structures can share the same pool tag, and they will all count toward that pool's limit.
- Pool limits are checked when purchasing blueprints, placing structures, and upgrading structures.
- ```Map<String, Map<Integer, Integer>>``` - Outer map: tag name → inner map of (town level → max count)
- If a town level isn't listed, the closest lower level is used. The tag has to be spelled exactly the same as in the structure file.
- ```default:``` only `FactoryPool`, with the numbers below

### Example Configuration:
```hocon
MaxPoolCount {
    # All structures tagged with "FactoryPool" share this limit
    FactoryPool {
        0: 5      # Ruins
        1: 10     # Settlement
        2: 15     # Hamlet
        3: 20     # Village
        4: 25     # Town
        5: 27     # Large Town
        6: 30     # City
        7: 40     # Large City
        8: 50     # Metropolis can build 50
    }
    
    # All structures tagged with "MinePool" share this limit
    MinePool {
        0: 3
        1: 6
        2: 10
        3: 15
        4: 20
        5: 25
        6: 30
        7: 35
        8: 40
    }
    
    # You can create as many pool categories as needed
    FarmPool {
        0: 0 
        1: 8
        2: 12
        3: 16
        4: 20
        5: 24
        6: 28
        7: 32
        8: 36
    }
}
```