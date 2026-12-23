# Configuring Structure Files
If you haven't already, please read the [.conf format](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#the-conf-format) page first to understand the format that the plugin uses for its structures as it is a different experience than doing yaml for other plugins.

This page is for **changing and making structures**. If you want to learn how to play with the plugin, go to [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage) first.

## On this page
- [Quick start](#quick-start) - make your first structure
- [Parts of a Structure File](#parts-of-a-structure-file) - every key explained
- [The Mechanic System](#the-mechanic-system) - requirements, upkeep and production
- [Mechanics](#mechanics) - every mechanic and its parameters
- [Configuring Power](#configuring-power) - generators, poles, batteries and consumers
- [Configuring Conveyors](#configuring-conveyors) - structures that send and receive items
- [Item Parameters Reference](#item-parameters-reference)
- [Mechanics Availability Summary](#mechanics-availability-summary)
- [Troubleshooting](#troubleshooting)

# Quick start
1. Create a new file ending in `.conf` inside `plugins/TownyCivs/structures/`. You can use any subfolder you like, folders are only for keeping things tidy.
2. Paste this in. It is a small structure that makes 5 bread every 60 seconds and costs the town 2 money each time:
```
Id: bakery
Name: "<gold>Bakery</gold>"
Material: bread
AreaRadius: 3x3x3
Period: 60
MaxCount: 2
InventorySize: 9
ItemModel: "townycivs:bakery"
Tags: ["Factory"]

Description: [
  "<gray>Bakes bread for the town.</gray>"
]

BuyRequirements: [
  { Mechanic: price, Value: 500 }
]

Upkeep: [
  { Mechanic: town_upkeep, Value: 2 }
]

Production: [
  {
    Mechanic: item_production
    Value: {
      Items: [
        { Material: "minecraft:bread", Amount: 5 }
      ]
    }
  }
]

Blocks: {
  "minecraft:furnace": 1
  "tc:planks": 20
  "!tc:container": 1
}
```
3. Run `/townycivs reload`, or restart the server.
4. Check the console. You want to see `Loaded structure <your file>.conf`. If something is wrong, it tells you the file name and the reason.
5. Open the Town Administration tool in game, buy the blueprint and place it.

> **Required keys:** `Id`, `Name`, `Material` and `AreaRadius`. If one is missing or invalid, the whole file is rejected. Always set `MaxCount`, `ItemModel` and `Period` too, because the blueprint shop and blueprint items rely on them.

# Parts of a Structure File
In order to properly modify and create your own structure, you must first understand the parts of a structure file that goes on inside. 
An example structure config file would be this.

```
Id: coal_mine

Name: <dark_gray><bold>Coal Mine</bold></dark_gray>

Period: 100

Material: coal
MaxCount: 2
AreaRadius: 5x6x5
SaveEachNTicks: 1

TownUpkeep: 0
InventorySize: 5
TownPointPrice: 2
ItemModel: "townycivs:coal_mine"
Tags: [
  "Factory"
]

Description: [
  "<dark_gray><italic>⛏ An Established Industrial Concern</italic></dark_gray>"
  "<gray><bold>━━━━━━━━━━━━━━━━━━━━</bold></gray>"
  "<gray>Supplies coal essential for steam engines,</gray>"
  "<gray>foundries, and the machinery of modern warfare.</gray>"
  "<gray><bold>━━━━━━━━━━━━━━━━━━━━</bold></gray>"
  "<gradient:#ffd700:#ffcc00><bold>⚒ UPGRADE</bold></gradient> <gradient:#ffff66:#ffeb3b>➤ Advanced Coal Mine</gradient>"
  "<gray><bold>━━━━━━━━━━━━━━━━━━━━</bold></gray>"
  "<gradient:#ffd700:#ffcc00><bold>⚙ REQUIREMENTS</bold></gradient>"
  "<gray>• <gold>£1000 💰</gold> • <gold>Town Level [II] 🏛</gold></gray>"
  "<dark_red><bold>• Licensed Authority ⚠</bold></dark_red>"
]


BuyRequirements: [
  {
    Mechanic: permission
    Value: "townycivs.builds.mines.coal"
  }
  {
    Mechanic: price
    Value: 500
  }
]

Production: [
  {
    Mechanic: item_production
    Value: {
      Items: [
        {
          Material: "minecraft:coal"
          Amount: 10
        }
      ]
    }
  }
]

Upkeep: [
  {
    Mechanic: town_upkeep
    Value: 1
  }
  {
    # Pickaxe requirement - RequireAll: false means ANY ONE pickaxe works (OR logic)
    Mechanic: item_upkeep
    Value: {
      RequireAll: false
      Items: [
        {
          Material: "minecraft:wooden_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 20
        }
        {
          Material: "minecraft:stone_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 15
        }
        {
          Material: "minecraft:iron_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 10
        }
        {
          Material: "minecraft:diamond_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 5
        }
        {
          Material: "minecraft:netherite_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 5
        }
        {
          Material: "minecraft:golden_pickaxe"
          Amount: 1
          ConsumeItem: false
          DamageAmount: 5
        }
      ]
    }
  }
]

# ===== UPGRADE =====
# This defines what structure this can upgrade TO
UpgradePath: "coal_mine_ii"

# These are the requirements needed to perform the upgrade
UpgradeRequirements: [
  # Permission needed to upgrade
  {
    Mechanic: permission
    Value: "townycivs.upgrades.mines.coal"
  }
  # Price of the upgrade, paid from the town bank
  {
    Mechanic: price
    Value: 1000
  }
  # Minimum town level
  {
    Mechanic: town_level
    Value: 2
  }
  {
      Mechanic: structure
      Value: "wheat_farm"
  }
]

Blocks: {
  "tc:planks": 150,
  "tc:stairs": 100
  "minecraft:cobblestone": 60
  "minecraft:coal_block": 25
  "minecraft:bricks": 15
  "tc:fence": 10
  "tc:door": 4
  "minecraft:glass": 2
  "!tc:container": 1
  "minecraft:blast_furnace": 1
}

```

Now let's get through each configuration key of any structure file.

## ```Id```
- This is the main identifier of your structure, it determines the unique id and sets it apart from other structures which is important for the blueprint shop and placement of the structure. Use lowercase with underscores (``coal_mine``) and never reuse an id.
- ```String```

## ``Name``
- This identifies the name that the players see upon entering the structure boundaries and editing the structure. it is [MiniMessage](https://docs.papermc.io/adventure/minimessage/) compatible.
- ```String```

## ``Description``
- This is the description you will see on the blueprint's lore. it is [MiniMessage](https://docs.papermc.io/adventure/minimessage/) compatible.
- You can use these placeholders: ``%tickrate%`` (the Period), ``%maxcount%``, ``%tags%``, ``%toco_lore_tickrate%``, ``%toco_lore_production%``, ``%toco_lore_production_list%`` (one line per item in ``item_production``, every item needs an ``Amount``), ``%toco_lore_banned_biomes%`` and ``%toco_lore_banned_biomes_list%``.
- ```List<String>```

## ``Period``
- This is how long a structure takes to do another cycle in ***seconds*** to produce, upkeep or do a mechanic. The example above produces 10 coal every 100 seconds.
- Setting this to ``-1`` stops the structure from ever running a cycle. That means no upkeep, no production, no ``item_transfer``, no ``potion_effect`` and no ``administration``. Only power generation keeps going, and the structure can still receive items from a conveyor. If you want a conveyor hub or a passive bonus, use a low number like ``1`` instead.
- ```Integer```

## ``Material``
- This is the material or item type that the blueprint takes form to. Format would be ```gunpowder``` and not like ```minecraft:gunpowder``` or ```Material.GUNPOWDER```
- ```String```

## ``ItemModel``
- This is the item model identifier used for resource packs to change textures on the blueprint. Always write it as text in quotes (e.g., ``"townycivs:coal_mine"``).
- **For resource pack makers:** this value is written to the item's ``custom_model_data`` **strings**, not to the ``item_model`` component. In your pack, edit the item definition of the ``Material`` and select on ``minecraft:custom_model_data``.
- Structures that share the same ``Material`` must each have a different ``ItemModel``, because this is how the plugin tells their blueprints apart.
- ```String```

## ``MaxCount``
- This is the limit of max structures built/blueprint bought for that structures. if a structure has an upgrade or is an upgrade to a structure, it'll pool the maxcounts of the structures made (this needs ``UpgradeFrom`` on the upgraded structure). Always set this key.
-  ```Integer```

## ``Buyable``
- This toggles the structure being buyable in the blueprint shop/administration tool. Useful for structures that are upgrade only or given upon special means.
- ``boolean``
- ``default: true``

## ``UpgradeFrom``
- This is the id of the structure the current structure upgrades from. This is used for pooling MaxCount and upgrade checks for the previous structure. You must input the structure id of the previous level structure for it.
- ```String```

## ```AreaRadius```
- this is the radius of the boundary from the center of the structure, this determines the borders/boundaries and the size in which the structure takes. It is in a format of ```XxZxY```, for example ```2x3x4``` would be 2 on the X direction which is Width, 3 on the Z direction which is Depth and 4 on the Y direction which is Height.
- ```Area.class```


## ```UpgradePath```
- This is where the structure would be upgraded to provided that they have the necessary requirements given by UpgradeRequirements. If they do not have an upgrade path, the button for the region GUI does not appear. Use the upgraded structure's id as the parameter, for an ```Id: example_structure``` it has the corresponding ```UpgradePath: advanced_example_structure``` or ```UpgradePath: example_structure_II```
- ```String```

## ```SaveEachNTicks```
- How many ***cycles*** (not game ticks) pass between saves of the structure. ``1`` saves after every cycle, ``5`` saves after every fifth cycle. With ``Period: 100`` and ``SaveEachNTicks: 3`` it saves every 300 seconds.
- ```Integer```
- ``default: 1``

## ```TownUpkeep```
- This is the amount of upkeep that this structure adds to the total upkeep of the Town, **THE DIFFERENCE OF THIS AND THE TOWNUPKEEP MECHANIC IS THAT THIS RELIES ON TOWNY'S PERIOD EVERYDAY(WHICH USUALLY IS EVERY 24 HOURS) AND NOT THE PERIOD OF THE STRUCTURE ITSELF!**
- ```double```

## ```InventorySize```
- The size of the virtual inventory a structure has when opening a container. Ranging from 1-54. Inventory Blockers are responsible for blocking the rest if the amount is not 27 or 54.
- Every container block (chest, trapped chest or barrel) inside the structure gets its own inventory of this size. Use ``"!tc:container": 1`` in ``Blocks`` if you want exactly one.
- ``0`` does **not** turn the inventory off, it currently gives a full 27 slot inventory. For a structure without storage, like a utility pole, just don't ask for a container in ``Blocks``.
- ```Integer```

## ```TownPointPrice```
- The amount of town points a single structure consumes from the total pool of town points mapped to a town level. look at https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#town_points for more information.
- ```Integer```

## ```Tags```
- Additional Tags you can put on a structure for easier sorting, and to help players find the specific structure with the search function.
- ```List<String>```
- The blueprint category menu shows structures whose name, id or tags contain the category word. The default categories are ``Valuables``, ``Factory``, ``Farms``, ``Artisan``, ``Industrial``, ``Infrastructure``, ``Offensive``, ``Defensive`` and ``Administration``. Give your structure at least one of these, spelled the same (``Farms``, not ``Farm``), or players will only find it by searching. You can change the categories in ``plugins/TownyCivs/guis/Categories.conf``.

Some tags also change how the structure behaves:

| Tag | What it does |
|-----|--------------|
| `PowerConnector` | Makes it a **utility pole**. Poles are what everything else is wired to. Case sensitive. |
| `PowerStorage` | Treats it as a battery for wiring. Use it together with the `power_storage` mechanic. Case sensitive. |
| `Power`, `PowerGenerator`, `PowerConsumer` | Mark it as a power structure. Structures with a power mechanic don't need these, but they help searching. |
| `Wilderness` | Can also be placed on unclaimed land, never in another town's claims. Out there it follows Towny's wilderness rules, so it isn't protected like town land. |
| Any tag listed under `MaxPoolCount` in `settings.conf` | Shares one build limit with every other structure that has the tag, see below. |

#### Pool limits
Pool tags limit a whole group of structures instead of one. In ``settings.conf``:
```
MaxPoolCount {
  MinePool {
    0: 3   # town level: max structures with this tag
    1: 6
    2: 10
  }
}
```
Now every structure with ``"MinePool"`` in its ``Tags`` counts towards the same limit. A level that isn't listed uses the closest lower one.

## ```Blocks```
- This is all the required blocks placed inside the structure boundaries for the structure to properly do its mechanics. "minecraft:block" is for the exact block needed and using "tc:material" requires any type of that block like planks, slabs, fences, no matter the type. putting a exclamation mark like "!tc:material" or "!minecraft:block" will set a strict requirement of only having that amount of blocks inside the structure, never exceeding or lacking that amount.
- The ``tc:`` groups come from ``block_database`` in ``settings.conf``, and you can add your own there. Some of the defaults are ``tc:planks``, ``tc:stairs``, ``tc:slab``, ``tc:fence``, ``tc:wall``, ``tc:door``, ``tc:log``, ``tc:wool``, ``tc:container`` and ``tc:lightning_rod`` (includes the copper variants).
- Anything that uses power needs at least one ``"tc:lightning_rod"``, because that is where power lines attach.
- ```Map<String, Integer>```


_**BuyRequirements, PlaceRequirements, UpgradeRequirements, Upkeep and Production will be explained below at the Mechanic System.**_


# The Mechanic System
TownyCivs relies on a Mechanic system for its structures as its main functionality of production, upkeep and requirements. This makes it very flexible regarding how structures behave and do because of the amount of mechanics you can mix and match within a single structure. Each mechanic can have its own parameters and where they can be used on the config like Upkeep, Production or Requirements. Below will show first what each Configuration that relies on Mechanics does first. 

## Configuration Keys that relies on Mechanics
### ```BuyRequirements```
- This is the requirements that allow a blueprint of a structure to be bought using the Administration Tool upon clicking. If the player does not satisfy the requirements and or has ```Buyable: false```, it will not appear on the Available section of the blueprint shop. You can setup as much buy requirements as you would like per each structure.
- Example BuyRequirements configuration with all mechanics available for it:
```
BuyRequirements: [
  {
    Mechanic: permission
    Value: "townycivs.builds.mines.coal"
  }
  {
    Mechanic: price
    Value: 500
  }
  {
    Mechanic: town_level
    Value: 4
  }
  {
    Mechanic: experience
    Value: 250
  }
  {
    Mechanic: structure
    Value: "example_structure_needed_id"
  }
]
```

### ```PlaceRequirements```
- This is the requirements to place the structure directly on the world itself after buying the blueprint from the shop. If the player does not satisfy the requirements, the structure does not get placed and they will get a warning on what the requirements are needed.
- Example PlaceRequirements configuration with all mechanics available for it:
```
PlaceRequirements: [
  {
    Mechanic: biome
    Value: {
      List: [
        "minecraft:desert"
      ]
      Whitelist: true # Making this false turns it into a blacklist
    }
  }
  {
     Mechanic: town_level
     Value: 3
  }
  {
    Mechanic: permission
    Value: "townycivs.builds.mines.coal"
  }
  {
    Mechanic: y_below
    Value: 100
  }
  {
    Mechanic: y_above
    Value: 63
  }
  {
    Mechanic: world
    Value: "example_world"
  }
  {
    Mechanic: structure
    Value: "example_structure_needed_id"
  }
]
```
### ```UpgradeRequirements```
- This is the list of requirements needed to upgrade the structure to the one defined in ```UpgradePath```. If the player does not satisfy these requirements, the upgrade button in the menu will not function. If there is no upgrade path for the structure, the button does not appear for the region GUI of the structure.
- ``item_upkeep`` and ``town_upkeep`` are not supported here. They are skipped with an "Unknown mechanic" warning, so the upgrade would not cost those items. Use ``price`` for money.
- Example UpgradeRequirements configuration with all mechanics available for it:
```
UpgradeRequirements: [
  {
    Mechanic: permission
    Value: "townycivs.upgrades.mines.coal.ii"
  }
  {
    Mechanic: price
    Value: 1000
  }
  {
    Mechanic: town_level
    Value: 3
  }
  {
    Mechanic: experience
    Value: 150
  }
  {
    Mechanic: structure
    Value: "blacksmith"
  }
]
```

### ```Upkeep```
- This is the upkeep required every ```Period``` cycle for the structure to function. If the upkeep is not met—for example, if the inventory lacks the required items or the town bank lacks funds—the structure will not run its production cycle and nothing is consumed.
- Two things still happen when upkeep fails: ``item_transfer`` keeps sending items that are already in the inventory, and ``power_generation`` keeps making power.
- Note: This is different from `TownUpkeep`, as this runs on the structure's specific time period (e.g., every 100 seconds).
- Example Upkeep configuration:
```
Upkeep: [
  {
    Mechanic: town_upkeep
    Value: 50
  }
  {
    Mechanic: price
    Value: 10
  }
  {
    Mechanic: item_upkeep
    Value: {
      RequireAll: true
      Items: [
        {
          Material: "minecraft:coal"
          Amount: 1
          ConsumeItem: true
        }
      ]
    }
  }
  {
    Mechanic: power_consumption
    Value: 25
  }
]
```
### ```Production```
- This determines what the structure produces every ```Period``` cycle, provided that all ```Upkeep``` requirements have been met. The produced items are deposited into the structure's virtual inventory(Except for electricity which goes into the grid and Administration which allows important Towny actions to be done per Town Level.).
- Example Production configuration:

``` 
Production: [
  {
    Mechanic: item_production
    Value: {
      Items: [
        {
          Material: "minecraft:bread"
          Amount: 5
        }
      ]
    }
  }
  {
    Mechanic: money
    Value: 100.0
  }
  {
    Mechanic: administration
    Value: 1
  }
  {
    Mechanic: conditional_item_production
    Value: {
      Recipes: [
        {
          Priority: 50
          Input: { Material: "minecraft:iron_ore", Amount: 1, ConsumeItem: true }
          Output: { Material: "minecraft:iron_ingot", Amount: 2 }
        }
      ]
    }
  }
  {
    Mechanic: power_generation
    Value: 50
  }
  {
    Mechanic: power_storage
    Value: {
      Capacity: 1000
      ChargeRate: 5
      DischargeRate: 50
    }
  }
  {
    Mechanic: entity
    Value: {
      Entities: [
        {
          Type: "villager"
          Amount: 1
        }
      ]
    }
  }
  {
    Mechanic: potion_effect
    Value: {
      PotionEffects: [
        {
          Type: "SPEED"
          Duration: 600
          Amplifier: 1
        }
      ]
    }
  }
  {
    Mechanic: item_transfer
    Value: {
      AutoTransfer: true
      SmartTransfer: true
      Items: []
    }
  }
]
```

---

## Mechanics
Here will be listing all the Mechanics of a structure, what they do, parameters, differences and which configuration keys they are able to put on.

---

### Administration
- This mechanic makes the structure a "Town Hall". A town needs an active one to invite or add residents, and to claim more land once it has 4 plots.
- The structure must have its upkeep satisfied for the administration to be active. If upkeep fails or the structure is removed, the town loses access to invite/claim features until upkeep is restored.
- Any level unlocks inviting and claiming. How much a town can claim depends on which town hall it has built. If the hall is behind the town's Towny level, the claim limit is reduced. It does not stop the town from leveling up, the town only gets a warning.
- The claim limit looks for these exact structure ids, so keep them if you make your own town halls:

| Towny level | Structure id |
|-------------|--------------|
| 1 Settlement | `surveyors_desk` |
| 2 Hamlet | `land_office` |
| 3 Village | `constables_station` |
| 4 Town | `municipal_building` |
| 5 Large Town | `district_council` |
| 6 City | `city_hall` |
| 7 Large City | `civic_centre` |
| 8 Metropolis | `ministry_of_industry` |

#### Parameters
- ```Value: (Integer)``` - The administration level provided (1 = Settlement, 2 = Hamlet, etc.)
- Able to be put in ```Production``` 

Use a short ``Period`` like ``1`` so the hall activates quickly after a restart or after upkeep is refilled.

---

### Biome
- This mechanic restricts the player from placing structures in specific biomes, hence the name. It can take multiple entries or a single depending on what's needed for the structure. There is a toggle for a whitelist which is false by default.
#### Parameters
- ```Value: Object``` containing:
  - ```List: List<String>``` - This is where you put the list of biomes you want to include or exclude for example:
```
      List: [
        "minecraft:desert",
        "minecraft:plains",
        "namespaced:key"
      ]
```
  - ```Whitelist: (boolean)``` - toggling this ```true``` would create a whitelist of biomes while by default ```false``` makes it a blacklist of biomes.
- Able to be put in ```PlaceRequirements```

---

### Conditional Item Production 
- This mechanic produces different outputs based on what input items are present in the structure's inventory. Instead of producing the same items every cycle, it checks what input materials are available and converts them to outputs based on defined recipes.
#### Difference from ItemProduction
- The difference between ConditionalItemProduction and ItemProduction is that while ItemProduction creates an item every cycle that succeeds if it satisfies the upkeep, ConditionalItemProduction does an Input -> Output system with a priority parameter. This is useful for structures that have specific Input-Output like ones that input a type of log that outputs planks(Sawmill), furnaces and more.
- If a specific recipe is selected via the structure menu, only that recipe will be processed. Otherwise, all matching recipes are processed in priority order.
#### Parameters
- ```Value: Object``` containing:
  - ```Recipes: List<Recipe>``` - A list of recipe objects, each containing:
    - ```Input: ConfigItem``` - The input item configuration (see Item Parameters below)
    - ```Output: ConfigItem``` - The output item configuration (see Item Parameters below)
    - ```Priority: (Integer)``` - Optional priority value (higher = processed first when no specific recipe is selected)
- Inputs are only taken from the structure's normal container. ``ContainerType`` is ignored here, so stick to one container (``"!tc:container": 1``).
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: conditional_item_production
    Value: {
      Recipes: [
        {
          Priority: 50
          Input: { Material: "minecraft:oak_log", Amount: 1, ConsumeItem: true }
          Output: { Material: "minecraft:oak_planks", Amount: 4 }
        }
        {
          Priority: 50
          Input: { Material: "minecraft:birch_log", Amount: 1, ConsumeItem: true }
          Output: { Material: "minecraft:birch_planks", Amount: 4 }
        }
        {
          Priority: 40
          Input: { Material: "minecraft:wooden_axe", Amount: 1, ConsumeItem: false, DamageAmount: 10 }
          Output: { Material: "minecraft:oak_planks", Amount: 3 }
        }
      ]
    }
  }
]
```

---

### Entity
- This mechanic spawns entities at the structure's center location when production runs. Useful for structures that produce livestock, spawn guards, or summon creatures.
- Entities only spawn while a player is within 15 blocks of the center. Upkeep is still used if nobody is there.
#### Parameters
- ```Value: Object``` containing:
  - ```Entities: List<ConfigEntity>``` - A list of entity configurations, each with:
    - ```Type: (String)``` - The entity type (e.g., "villager", "cow", "zombie"), or ``"infinitevehicles:<id>"`` for a vehicle from the InfiniteVehicles plugin
    - ```Amount: (Integer)``` - Number of entities to spawn (default: 1)
    - ```CustomName: (String)``` - Optional MiniMessage-formatted custom name
    - ```CustomNameVisible: (boolean)``` - Whether the name is always visible (default: false)
    - ```Glowing: (boolean)``` - Whether the entity glows (default: false)
    - ```Invulnerable: (boolean)``` - Whether the entity can be damaged (default: false)
    - ```Silent: (boolean)``` - Whether the entity makes sounds (default: false)
    - ```Gravity: (boolean)``` - Whether gravity affects the entity (default: true)
    - ```Persistent: (boolean)``` - Whether the entity persists (default: false)
    - ```Health: (double)``` - Initial health (-1 = default)
    - ```MaxHealth: (double)``` - Maximum health (-1 = default)
    - ```AI: (boolean)``` - Whether the entity has AI (default: true)
    - ```Collidable: (boolean)``` - Whether the entity can collide (default: true)
    - ```CanPickupItems: (boolean)``` - Whether the entity can pick up items (default: false)
    - ```Baby: (boolean)``` - For ageable entities, spawn as baby (default: false)
    - ```AgeLock: (boolean)``` - Prevent aging (default: false)
    - ```Helmet/Chestplate/Leggings/Boots/MainHand/OffHand: (String)``` - Equipment material names
    - ```PotionEffects: List<String>``` - Format: "EFFECT_TYPE:DURATION:AMPLIFIER"
    - ```Tags: List<String>``` - Scoreboard tags to add
    - ```Aware: (boolean)``` - Mob awareness (default: true)
    - ```Aggressive: (boolean)``` - Mob aggression (default: false)
    - ```Profession: (String)``` - Villager profession
    - ```VillagerType: (String)``` - Villager biome type
    - ```VillagerLevel: (Integer)``` - Villager level (default: 1)
    - ```Color: (String)``` - For colored entities (sheep, wolf collars)
    - ```Tamed: (boolean)``` - For tameable entities (default: false)
  - Only for ``infinitevehicles:`` types:
    - ```FuelLevel: (float)``` - Fuel to add when it spawns
    - ```FullFuel: (boolean)``` - Spawn with a full tank (default: false)
    - ```VehicleDisplayName: (String)``` - MiniMessage-formatted name
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: entity
    Value: {
      Entities: [
        {
          Type: "villager"
          Amount: 1
          CustomName: "<green>Town Merchant</green>"
          CustomNameVisible: true
          Profession: "FARMER"
          VillagerLevel: 3
          Persistent: true
        }
      ]
    }
  }
]
```

---

### Experience
- This mechanic requires the player to have a certain amount of experience to proceed with the action. The experience is consumed upon successful use, and the player drops levels if needed.
#### Parameters
- ```Value: (double)``` - The amount of experience **points** required, not levels. For reference, level 10 is 160 points and level 30 is 1395 points.
- Able to be put in ```BuyRequirements```, ```UpgradeRequirements```

---

### Item Filter
- ``item_filter`` loads without errors but currently does nothing. To choose which items a structure sends, use ``Items`` in [Item Transfer](#item-transfer).

---

### Item Production
- This mechanic produces items and deposits them into the structure's virtual inventory every production cycle. This is the most common production mechanic for resource-generating structures.
#### Parameters
- ```Value: Object``` containing:
  - ```Items: List<ConfigItem>``` - A list of items to produce, each with:
    - ```Material: (String)``` - The material to produce (e.g., "minecraft:coal")
    - ```Amount: (Integer)``` - Amount to produce per cycle
    - ```ItemModel: (String)``` - Optional custom model identifier
    - ```CustomName: (String)``` - Optional MiniMessage-formatted name
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: item_production
    Value: {
      Items: [
        {
          Material: "minecraft:coal"
          Amount: 10
        }
        {
          Material: "minecraft:diamond"
          Amount: 1
          CustomName: "<aqua>Refined Diamond</aqua>"
        }
      ]
    }
  }
]
```

---

### Item Transfer
- This mechanic automatically pushes items from the structure's inventory to a connected conveyor. A structure without it can receive items but never sends any. See [Configuring Conveyors](#configuring-conveyors) for a full example.
- It sends **one item per cycle**, so ``Period`` controls how fast it sends. ``Period: 1`` is one item per second.
- It works even when the structure's upkeep fails.
#### Parameters
- ```Value: Object``` containing:
  - ```AutoTransfer: (boolean)``` - Whether to automatically transfer items (default: true)
  - ```SmartTransfer: (boolean)``` - Only send an item if the destination has space and holds fewer than 128 of it (default: false)
  - ```Items: List<ConfigItem>``` - Whitelist of items to transfer (empty = all items)
- Able to be put in ```Production```

You may see ``Speed`` and ``MaxItemsPerTick`` in older files. They no longer do anything and can be deleted. Belt speed is set in ``settings.conf``.

> **Tip:** if a structure needs input items, whitelist only its outputs. With an empty ``Items`` list a smelter would send its own ore away.

#### Example Configuration
```
Production: [
  {
    Mechanic: item_transfer
    Value: {
      SmartTransfer: true
      Items: [
        { Material: "minecraft:iron_ingot" }
        { Material: "minecraft:copper_ingot" }
        { Material: "minecraft:gold_ingot" }
      ]
    }
  }
]
```

---

### Item Upkeep
- This mechanic requires specific items in the structure's inventory for it to function. Items can be consumed or damaged each cycle. This is commonly used for tool durability and fuel consumption.
#### Parameters
- ```Value: Object``` containing:
  - ```RequireAll: (boolean)``` - If true, ALL items are required. If false, ANY ONE item satisfies the requirement (OR logic). Default: true
  - ```Items: List<ConfigItem>``` - A list of items required, each with:
    - ```Material: (String)``` - The material required (e.g., "minecraft:iron_pickaxe")
    - ```Amount: (Integer)``` - Amount required
    - ```ConsumeItem: (boolean)``` - Whether the item is used up (default: false, it only has to be there)
    - ```ConsumeAmount: (Integer)``` - How many to consume (if ConsumeItem is true). Uses ``Amount`` if left out
    - ```DamageAmount: (Integer)``` - Durability damage to apply (for tools). Tools always take damage, if this is left out they take ``Amount``
    - ```ContainerType: (String)``` - The type of virtual container this item must be placed in (CHEST, FURNACE, BLAST_FURNACE, SMOKER, SMITHING, BREWING, ANVIL, HOPPER, DROPPER, DISPENSER, WORKBENCH). Default: CHEST
- Able to be put in ```Upkeep```

#### Example Configuration
```
Upkeep: [
  {
    Mechanic: item_upkeep
    Value: {
      RequireAll: false
      Items: [
        { Material: "minecraft:wooden_pickaxe", Amount: 1, ConsumeItem: false, DamageAmount: 20 }
        { Material: "minecraft:stone_pickaxe", Amount: 1, ConsumeItem: false, DamageAmount: 15 }
        { Material: "minecraft:iron_pickaxe", Amount: 1, ConsumeItem: false, DamageAmount: 10 }
        { Material: "minecraft:diamond_pickaxe", Amount: 1, ConsumeItem: false, DamageAmount: 5 }
      ]
    }
  }
]
```

---

### Money
- The mechanic name is ``money``. This mechanic deposits money directly into the town's bank account every production cycle. Useful for market structures or tax-generating buildings.
#### Parameters
- ```Value: (double)``` - The amount of money to deposit per cycle. If the deposit would go over the town's bank cap, the structure pauses that cycle
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: money
    Value: 100.0
  }
]
```

---

### Permission
- This mechanic requires the player to have a specific permission node to use the structure. This is commonly used for rank-based structure access.
#### Parameters
- ```Value: (String)``` - The permission node required (e.g., "townycivs.builds.mines.coal")
- Able to be put in ```BuyRequirements```, ```PlaceRequirements```, ```UpgradeRequirements```

---

### Potion Effect
- This mechanic applies potion effects to every player within 10 blocks of the center each cycle, including visitors. Useful for buff-providing structures like shrines or hospitals.
#### Parameters
- ```Value: Object``` containing:
  - ```PotionEffects: List<PotionEffect>``` - A list of potion effects to apply, each with:
    - ```Type: (String)``` - The effect type (SPEED, SLOWNESS, REGENERATION, STRENGTH, etc.)
    - ```Duration: (Integer)``` - Duration in ticks (20 ticks = 1 second, default: 600)
    - ```Amplifier: (Integer)``` - Effect level - 1 (0 = Level I, 1 = Level II, default: 0)
    - ```Ambient: (boolean)``` - Reduces particle visibility like beacon effects (default: false)
    - ```Particles: (boolean)``` - Show particles (default: true)
    - ```Icon: (boolean)``` - Show icon in inventory (default: true)
- Able to be put in ```Production```

Make ``Duration`` longer than ``Period`` so the effect never runs out. ``Period`` is in seconds and ``Duration`` in ticks, so ``Period: 20`` needs more than ``400``.

#### Example Configuration
```
Production: [
  {
    Mechanic: potion_effect
    Value: {
      PotionEffects: [
        {
          Type: "SPEED"
          Duration: 1200
          Amplifier: 1
          Ambient: true
          Particles: false
        }
        {
          Type: "REGENERATION"
          Duration: 600
          Amplifier: 0
        }
      ]
    }
  }
]
```

---

### Power Consumption
- This mechanic makes the structure need power to run. It has to be wired to a generator or a charged battery, and the grid must have enough power available at that moment. Otherwise the cycle is skipped.
- The whole ``Value`` is taken **at once** each cycle, not spread out. This is why most consumers need a battery on the grid, see [Will my grid have enough power?](#will-my-grid-have-enough-power).
#### Parameters
- ```Value: (double)``` - The amount of power consumed per cycle
- Able to be put in ```Upkeep```

#### Example Configuration
```
Upkeep: [
  {
    Mechanic: power_consumption
    Value: 25
  }
]
```

---

### Power Generation
- This mechanic generates power and adds it to the town's power grid.
- ``Value`` is power **per second**, no matter what ``Period`` is. A generator with ``Value: 100`` makes 100 every second with ``Period: 1`` and with ``Period: 100``.
- It always runs. Fuel and money in ``Upkeep`` are still used up each cycle, but running out of them does **not** stop the power at the moment. The generator also counts towards the grid when it isn't wired, but consumers only work if their own wires lead to a generator or charged battery.
#### Parameters
- ```Value: (double)``` - The amount of power generated per second
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: power_generation
    Value: 100
  }
]
```

---

### Power Storage
- This mechanic allows the structure to store excess power for later use. Batteries charge when generation exceeds consumption and discharge when consumption exceeds generation. Essential for backup power, and for consumers that take a lot at once.
#### Parameters
- ```Value: Object``` containing:
  - ```Capacity: (double)``` - Maximum power storage capacity
  - ```ChargeRate: (double)``` - Most power it can absorb per **tick** (default: 10% of capacity)
  - ```DischargeRate: (double)``` - Most power it can release per **tick** (default: 10% of capacity)
- There are 20 ticks in a second, so multiply by 20 to compare with generators. ``ChargeRate: 2`` is 40 per second.
- ``Value`` must be a block with ``Capacity`` in it. The short form ``Value: 1000`` does not work.
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: power_storage
    Value: {
      Capacity: 15000
      ChargeRate: 10
      DischargeRate: 100
    }
  }
]
```

---

### Price
- This mechanic requires the town to have sufficient funds in their bank account. The money is withdrawn when the action succeeds (buying, upgrading, or as upkeep).
#### Parameters
- ```Value: (double)``` - The amount of money required/withdrawn
- Able to be put in ```BuyRequirements```, ```UpgradeRequirements```, ```Upkeep```

---

### Structure
- This mechanic requires another structure to exist in the **same town** before proceeding. An upgraded version also counts, so a town with ``coal_mine_ii`` still meets a ``coal_mine`` requirement. Useful for creating tech trees or prerequisite chains where one structure depends on another.
#### Parameters
- ```Value: (String)``` - The structure id that must exist in the town
- Able to be put in ```BuyRequirements```, ```PlaceRequirements```, ```UpgradeRequirements```

#### Example Configuration
```
PlaceRequirements: [
  {
    Mechanic: structure
    Value: "warehouse"
  }
]
```

---

### Town Level
- This mechanic requires the town to be at or above a specific level to proceed. Town levels are based on Towny's configuration (Settlement, Hamlet, Village, Town, etc.).
#### Parameters
- ```Value: (Integer)``` - The minimum town level required
- Able to be put in ```BuyRequirements```, ```PlaceRequirements```, ```UpgradeRequirements```

---

### Town Upkeep
- This mechanic withdraws money from the town's bank account every production cycle. This is different from the `TownUpkeep` config key which runs on Towny's daily cycle—this runs on the structure's specific Period.
#### Parameters
- ```Value: (double)``` - The amount of money withdrawn per cycle
- Able to be put in ```Upkeep```

---

### Upgrade
- You don't add this one yourself. Upgrades are set up with the ``UpgradePath`` and ``UpgradeRequirements`` keys on the old structure, and ``UpgradeFrom`` on the new one.

#### Example Configuration
```
# in coal_mine.conf
UpgradePath: "coal_mine_ii"
UpgradeRequirements: [
  { Mechanic: price, Value: 1000 }
]
```
```
# in coal_mine_ii.conf
UpgradeFrom: "coal_mine"
Buyable: false   # can only be reached by upgrading
```

---

### World
- This mechanic restricts structure placement to a specific world. Useful for dimension-specific structures.
#### Parameters
- ```Value: (String)``` - The world name where the structure can be placed
- Able to be put in ```PlaceRequirements```

#### Example Configuration
```
PlaceRequirements: [
  {
    Mechanic: world
    Value: "world_nether"
  }
]
```

---

### Y Above
- This mechanic requires the structure to be placed above a specific Y coordinate. Useful for surface-only or sky structures.
#### Parameters
- ```Value: (Integer)``` - The center of the structure must be higher than this Y
- Able to be put in ```PlaceRequirements```

---

### Y Below
- This mechanic requires the structure to be placed below a specific Y coordinate. Useful for underground structures like mines.
#### Parameters
- ```Value: (Integer)``` - The center of the structure must be lower than this Y
- Able to be put in ```PlaceRequirements```

#### Example Configuration
```
PlaceRequirements: [
  {
    Mechanic: y_below
    Value: 60
  }
  {
    Mechanic: y_above
    Value: 0
  }
]
```

---

# Configuring Power
How to set up generators, poles, batteries and consumers in their structure files. How players connect the wires in game is in [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage#power).

## How it fits together
Every power system has up to four kinds of structures:

| Part | What makes it one | Job |
|------|-------------------|-----|
| **Generator** | `power_generation` in `Production` | Makes power |
| **Utility pole** | `"PowerConnector"` in `Tags` | Everything is wired to it |
| **Battery** | `power_storage` in `Production` and `"PowerStorage"` in `Tags` | Saves extra power and gives it back |
| **Consumer** | `power_consumption` in `Upkeep` | Uses power |

```text
Generator ---- Utility pole ---- Utility pole ---- Consumer
                    |                  |
                 Battery         Conveyor belt
```

All four need at least one lightning rod in `Blocks`. How many you ask for matters:
- On generators, batteries and consumers, each rod holds **one** power line.
- On poles, a rod holds any number of lines. But between two poles, **all** rods have to be connected before power flows, so a pole with 2 rods needs 2 lines to the next pole.

## Units
This is the part that is easiest to get wrong, because not every value uses the same time:

| Setting | Counted per |
|---------|-------------|
| `power_generation` `Value` | second |
| `power_consumption` `Value` | cycle (`Period`), taken all at once |
| `power_storage` `ChargeRate` and `DischargeRate` | tick (20 per second) |
| Conveyor power use | second |

`/t powergrid` shows everything per second, in W, which is handy for testing your numbers.

## Setting it up in the configs
These are only the parts that matter for power. Add the rest of the keys (`Name`, `Material`, `AreaRadius` and so on) like in any other structure.

**Generator**
```
Id: coal_generator
Period: 20
InventorySize: 9
Tags: ["Power", "PowerGenerator", "Industrial"]

Production: [
  { Mechanic: power_generation, Value: 100 }   # 100 per second
]

Upkeep: [
  {
    Mechanic: item_upkeep
    Value: {
      Items: [
        { Material: "minecraft:coal", Amount: 1, ConsumeItem: true }   # 1 coal every 20 seconds
      ]
    }
  }
]

Blocks: {
  "minecraft:furnace": 1
  "tc:lightning_rod": 1
  "!tc:container": 1
}
```

**Utility pole**
```
Id: utility_pole
Period: 1
Tags: ["Power", "PowerConnector", "Infrastructure", "Wilderness"]

Blocks: {
  "tc:lightning_rod": 2
  "tc:fence": 8
}
```
The `Wilderness` tag lets players run poles between towns. Leave it out if poles should only stand inside claims.

**Battery**
```
Id: power_capacitor
Period: 1
Tags: ["Power", "PowerStorage", "Infrastructure"]

Production: [
  {
    Mechanic: power_storage
    Value: {
      Capacity: 5000
      ChargeRate: 10       # up to 200 per second
      DischargeRate: 100   # up to 100 in a single tick
    }
  }
]

Blocks: {
  "minecraft:redstone_block": 4
  "tc:lightning_rod": 1
}
```

**Consumer**
```
Id: electric_furnace
Period: 1
InventorySize: 18
Tags: ["Factory", "PowerConsumer"]

Upkeep: [
  { Mechanic: power_consumption, Value: 25 }   # 25 every cycle
]

Production: [
  {
    Mechanic: conditional_item_production
    Value: {
      Recipes: [
        {
          Input: { Material: "minecraft:raw_iron", Amount: 1, ConsumeItem: true }
          Output: { Material: "minecraft:iron_ingot", Amount: 2 }
        }
      ]
    }
  }
]

Blocks: {
  "minecraft:blast_furnace": 1
  "tc:lightning_rod": 1
  "!tc:container": 1
}
```

## Will my grid have enough power?
Two checks. Both must be fine.

**1. Enough in one moment.** A consumer takes its full `Value` in a single tick, so this has to be true when it runs:
```text
(all generators per second / 20) + all battery DischargeRates  >=  consumer Value
```
**2. Enough over time.** Otherwise the batteries slowly run empty:
```text
all generators per second  >  each consumer's Value / Period, added together, plus conveyors
```

**Example:** one coal generator (100 per second) and two electric furnaces (25 per cycle, `Period: 1`).
- *Without a battery:* the generator gives 100 / 20 = 5 per tick. A furnace needs 25 at once, so **it never runs**, even though 100 per second sounds like plenty.
- *With the battery above:* 5 + 100 = 105 available at once, and the furnaces need 50. They run.
- *Over time:* the furnaces use 50 per second and the generator makes 100, so the battery stays charged.

If you don't want players to need a battery, keep a consumer's `Value` at or below the generator output divided by 20.

Also check `ChargeRate`. The battery can't save more than that per tick, so a very low number wastes generator power. With `ChargeRate: 2` it only refills by about 40 per second, no matter how many generators there are.

Batteries only drain when consumption is higher than generation. A full battery that never goes down just means the generators are keeping up.

## Generation limit per town level
A town can only generate a certain amount of power, depending on its town level:

| Town level | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| Most per second | 0 | 3000 | 5000 | 10000 | 20000 | 40000 | 80000 | 150000 | 300000 |

Generators above the limit are wasted. These are the default limits, you can change them in `settings.conf` with [`power_capacity`](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#power_capacity).

---

# Configuring Conveyors
How to make a structure send or receive items, and how to change belt speed. How players build a belt in game is in [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage#conveyors).

## What the structures need
- **Sender:** the [`item_transfer`](#item-transfer) mechanic in `Production`, a container, and a rail inside its borders.
- **Receiver:** a container and a rail inside its borders. It needs no special mechanic.

Put the rail and the container in `Blocks`, so players can't forget them.

A low `Period` on the sender matters most, because it sends one item per cycle.

**A mine that sends its ore**
```
Id: iron_drill
Period: 1
InventorySize: 27

Production: [
  {
    Mechanic: item_production
    Value: {
      Items: [
        { Material: "minecraft:raw_iron", Amount: 1 }
      ]
    }
  }
  {
    Mechanic: item_transfer
    Value: {
      Items: [
        { Material: "minecraft:raw_iron" }
      ]
    }
  }
]

Blocks: {
  "!tc:container": 1
  "minecraft:rail": 1
}
```

## Speed and power use
Set in `settings.conf` for the whole server:
```
conveyor {
  default_speed: 2.0          # blocks per second for a new belt
  min_speed: 1.0
  max_speed: 6.0
  speed_step: 0.5             # change per click with the tool
  base_power_draw: 1.0        # power per second at min_speed
  power_per_speed_unit: 0.75  # extra power per second for each block per second above that
}
```
Power per second = `base_power_draw` + (speed - `min_speed`) x `power_per_speed_unit`. With the defaults a new belt uses 1.75 per second and the fastest uses 4.75. Belts take their power evenly, so unlike most consumers they run fine without a battery.

If your `settings.conf` is from an older version and has no `conveyor` section, the defaults above are used. Add the section to change them.

---


# Item Parameters Reference
Many mechanics use item configurations. Here is the complete list of parameters available for item definitions:

| Parameter | Type | Description |
|-----------|------|-------------|
| `Material` | String | The material identifier (e.g., "minecraft:coal"), or a custom item as `"base64:..."` |
| `Amount` | Integer | Number of items (default: 1) |
| `ItemModel` | String | Text for the item's `custom_model_data` strings. When used on an input, only items with this model are accepted |
| `CustomName` | String | MiniMessage-formatted display name |
| `ConsumeItem` | boolean | Whether the item is used up (default: false) |
| `ConsumeAmount` | Integer | How many items to consume (default: same as `Amount`) |
| `DamageAmount` | Integer | Durability damage to apply to tools |
| `ContainerType` | String | Only for `item_upkeep`. Virtual container type (CHEST, FURNACE, BLAST_FURNACE, SMOKER, SMITHING, BREWING, ANVIL, HOPPER, DROPPER, DISPENSER, WORKBENCH). Default: CHEST |

## Using items from other plugins
Any item can be used as a ``Material``, including custom items with names, enchants or data from other plugins:
1. Hold the item and run ``/townycivs serialize``.
2. Click the message to copy the text.
3. Put it in the config with ``base64:`` in front:
```
Items: [
  { Material: "base64:PASTE_THE_TEXT_HERE", Amount: 1, ConsumeItem: true }
]
```
To test a copied item, empty your hand and run ``/townycivs deserialize``. The item keeps its own name and model, so ``CustomName`` and ``ItemModel`` are ignored for it.

---

# Mechanics Availability Summary

| Mechanic | BuyReq | PlaceReq | UpgradeReq | Upkeep | Production |
|----------|--------|----------|------------|--------|------------|
| administration | | | | | ✓ |
| biome | | ✓ | | | |
| conditional_item_production | | | | | ✓ |
| entity | | | | | ✓ |
| experience | ✓ | | ✓ | | |
| item_filter (does nothing yet) | | | | | ✓ |
| item_production | | | | | ✓ |
| item_transfer | | | | | ✓ |
| item_upkeep | | | | ✓ | |
| money | | | | | ✓ |
| permission | ✓ | ✓ | ✓ | | |
| potion_effect | | | | | ✓ |
| power_consumption | | | | ✓ | |
| power_generation | | | | | ✓ |
| power_storage | | | | | ✓ |
| price | ✓ | | ✓ | ✓ | |
| structure | ✓ | ✓ | ✓ | | |
| town_level | ✓ | ✓ | ✓ | | |
| town_upkeep | | | | ✓ | |
| world | | ✓ | | | |
| y_above | | ✓ | | | |
| y_below | | ✓ | | | |

---

# Troubleshooting
Problems with structure files. For problems while playing, see [Usage](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Usage#something-isnt-working).

| Problem | Check this |
|---------|------------|
| Structure isn't in the blueprint shop | Look in the console for the file name. A `Rejecting structure file` or `Unable to read structure file` line tells you why. |
| It loaded, but isn't in any category | None of its tags match a category. See [Tags](#tags). |
| It's in the shop but can't be bought | A buy requirement, `MaxCount` or a pool limit isn't met. |
| Part of the structure does nothing | Look for `Unknown mechanic` or `Failed to parse config for mechanic` in the console. Usually it's a typo, or the mechanic is in a section that doesn't support it. See the [summary table](#mechanics-availability-summary). |
| It never produces | `Period` is `-1`, or it asks for upkeep the player can't give. |
| "Insufficient power", but `/t powergrid` shows plenty | The consumer takes its power all at once. Add a battery or lower its `Value`. See [Will my grid have enough power?](#will-my-grid-have-enough-power) |
| Battery never drains | Generators are making more than is used. That's normal. |
| Battery charges very slowly | `ChargeRate` is per tick and probably too low. |
| A structure doesn't send items on its belt | It has no `item_transfer`, its `Items` whitelist doesn't include the item, or the container is empty. |

For more detail in the console, turn on `conveyor`, `power` or `production` under `debug` in `settings.conf`.