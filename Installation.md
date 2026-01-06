
# How to Install
Installing TownyCivs can be done with either getting the Release build from the Releases Page https://github.com/EcoRedux/TownyCivs/releases or the development builds on Actions at https://github.com/EcoRedux/TownyCivs/actions

Once downloaded, upload the plugin to the /plugins folder, the same folder where the Towny jar is and open the server. It should create its own folder by the same name if successfully done. Do read logs if there any issues with booting the plugin and check if your version is the minimum required version for both Paper and Towny.


# Folders
Upon the creation of the TownyCivs folder, you will be able to find 3 subfolders within it.
These folders are:

### guis (Likely will be Deprecated)
- Stores GUIs upon loading by the player, makes developers be able to config the GUI to their liking though this might be likely removed as there's a chance I'll either hardcode it or improve it upon proper release.

### storage
- Stores per-town information about each structure and their connecting power line connections and the grid. 
- This will be created if using flatfile and not database

### structures
- Where all the structure configuration files are, sorted to more subfolders for easier sorting. These default ones will provide a more Industrial Revolution experience compared to the Medieval setting of the original Civs plugin. They are configurable using the .conf format which will be showed in detail below.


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

## ```copy_defaults```
- Will copy the default files if toggled to the TownyCivs folder on startup
- ```boolean```
- ```default: true```

## ```storage```
- Where the storage files will be saved to, either as its own file or in a database
- If using db, you uncomment all the configuration related to it to properly connect it to a database like MySQL or MariaDB
- ```string```
- ```default: file```

## ```power_capacity``` 
- This maps Town Levels(0 for Settlement, 8 for Metropolis if using standard Towny config) to Power Capacity limits where continuous power is limited up to that level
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


## toggle_town_points
- This will toggle the Town Point system of TownyCivs where each town level correspond to a specific amount of town points and each Structure correspond to consuming a specific town point, making players decisively pick which structure they should build since the point of toggling town points is to limit the player to a specific amount of structure "slots" within their town levels using this system. Disabling this allows players to build an unlimited(provided the MaxCount of that specific structure) of them instead.
- ```boolean```
- ```default: true```

## town_points
- Maps Town Level to the amount of Town Points of a specific Town. see toggle_town_points for more detail.
- ```Map<String, Double>```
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
- This is the associated CMD that comes with the material of the Inventory Blocker, to have custom textures for it.
- ```String```
- ```default: "townycivs:inventory_blocker"```

## ```MaxPoolCount```
- Maps pool tag names to town level-based structure count limits. Structures with matching tags share these pool limits, allowing you to create categories of structures (like factories, mines, farms) that have collective build limits.
- When a structure has a tag that matches a pool defined here, the town can only build a total number of structures with that tag up to the limit for their current town level.
- Multiple structures can share the same pool tag, and they will all count toward that pool's limit.
- Pool limits are checked when purchasing blueprints, placing structures, and upgrading structures.
- ```Map<String, Map<Integer, Integer>>``` - Outer map: tag name → inner map of (town level → max count)
- ```default: empty (no pool limits)```

### Example Configuration:
```hocon
MaxPoolCount {
    # All structures tagged with "FactoryPool" share this limit
    FactoryPool {
        0: 5      # Settlement can build 5 total factory structures
        1: 10     # Hamlet can build 10
        2: 15     # Village can build 15
        3: 20     # Town can build 20
        4: 25     # Large Town can build 25
        5: 27     # City can build 27
        6: 30     # Large City can build 30
        7: 40     # Metropolis-1 can build 40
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
        0: 4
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

