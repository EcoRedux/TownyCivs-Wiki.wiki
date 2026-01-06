# Configuring Structure Files
If you haven't already, please read the [.conf format](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#the-conf-format) page first to understand the format that the plugin uses for its structures as it is a different experience than doing yaml for other plugins.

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

AdditionalTaxAmount: 20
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

# ===== UPGRADE SYSTEM TESTING =====
# This defines what structure this can upgrade TO
UpgradePath: "coal_mine_ii"

# These are the requirements needed to perform the upgrade
UpgradeRequirements: [
  # TEST CASE 1: Permission requirement
  {
    Mechanic: permission
    Value: "townycivs.upgrades.mines.coal"
  }
  # TEST CASE 2: Price requirement (higher cost to test balance checking)
  {
    Mechanic: price
    Value: 1000
  }
  # TEST CASE 3: Town level requirement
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
  "minecraft:chest": 1
  "minecraft:blast_furnace": 1
}

```

Now let's get through each configuration key of any structure file.

## ```Id```
- This is the main identifier of your structure, it determines the unique id and sets it apart from other structures which is important for the blueprint shop and placement of the structure.
- ```String```

## ``Name``
- This identifies the name that the players see upon entering the structure boundaries and editing the structure. it is [MiniMessage](https://docs.papermc.io/adventure/minimessage/) compatible.
- ```String```

## ``Description``
- This is the description you will see on the blueprint's lore. it is [MiniMessage](https://docs.papermc.io/adventure/minimessage/) compatible.
- ```List<String>```

## ``Period``
- This is how long a structure takes to do another cycle in ***seconds*** to produce, upkeep or do a mechanic. Every 100 seconds this structure produces 10 coal. Setting this to ``-1`` disables periodic production entirely (useful for structures that only provide passive bonuses or conveyor hubs).
- ```Integer```

## ``Material``
- This is the material or item type that the blueprint takes form to. Format would be ```gunpowder``` and not like ```minecraft:gunpowder``` or ```Material.GUNPOWDER```
- ```String```

## ``ItemModel``
- This is the item model identifier used for resource packs to change textures on the blueprint. Uses the new 1.21+ item model format (e.g., ``"townycivs:coal_mine"``).
- ```String```

## ``MaxCount``
- This is the limit of max structures built/blueprint bought for that structures. if a structure has an upgrade or is an upgrade to a structure, it'll pool the maxcounts of the structures made.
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
- This is the period in ***ticks*** in which the structure's information gets saved to file or in the database.
- ```Integer```

## ```TownUpkeep```
- This is the amount of upkeep that this structure adds to the total upkeep of the Town, **THE DIFFERENCE OF THIS AND THE TOWNUPKEEP MECHANIC IS THAT THIS RELIES ON TOWNY'S PERIOD EVERYDAY(WHICH USUALLY IS EVERY 24 HOURS) AND NOT THE PERIOD OF THE STRUCTURE ITSELF!**
- ```double```

## ```InventorySize```
- The size of the virtual inventory a structure has when opening a container. Ranging from 1-54. Inventory Blockers are responsible for blocking the rest if the amount is not a multiple of 27. Setting this to ``0`` disables the structure's inventory entirely.
- ```Integer```

## ```TownPointPrice```
- The amount of town points a single structure consumes from the total pool of town points mapped to a town level. look at https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#town_points for more information.
- ```Integer```

## ```Tags```
- Additional Tags you can put on a structure for easier sorting, and to help players find the specific structure with the search function. Common tags include: ``Factory``, ``Power``, ``PowerGenerator``, ``PowerConsumer``, ``PowerStorage``, ``Industrial``, ``Processing``, ``Farm``, ``Mine``.
- ```List<String>```

## ```Blocks```
- This is all the required blocks placed inside the structure boundaries for the structure to properly do its mechanics. "minecraft:block" is for the exact block needed and using "tc:material" requires any type of that block like planks, slabs, fences, no matter the type. putting a exclamation mark like "!tc:material" or "!minecraft:block" will set a strict requirement of only having that amount of blocks inside the structure, never exceeding or lacking that amount.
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
    Value: 243.5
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
- Example UpgradeRequirements configuration:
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
    Mechanic: town_upkeep
    Value: 500
  }
  {
    Mechanic: item_upkeep
    Value: {
      RequireAll: true
      Items: [
        {
          Material: "minecraft:iron_ingot"
          Amount: 50
          ConsumeItem: true
        }
        {
          Material: "minecraft:oak_log"
          Amount: 64
          ConsumeItem: true
        }
      ]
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
- This is the upkeep required every ```Period``` cycle for the structure to function. If the upkeep is not met—for example, if the inventory lacks the required items or the town bank lacks funds—the structure will not run its production cycle.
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
    Value: 100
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
    Mechanic: money_production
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
      ChargeRate: 50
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
      Speed: 5.0
      MaxItemsPerTick: 10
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
- This mechanic allows the structure to enforce claiming, invitation, and leveling up towns hooking to Towny. It takes an integer value corresponding to the Town Level it enforces so a ```Value: 8```  corresponds to everything about a Metropolis(if using Towny default configuration). This mechanic is very useful for making "Town Hall" structures where you want them to progress their structures before going to another level, preventing them to progressing their town too fast.
- The structure must have its upkeep satisfied for the administration to be active. If upkeep fails, the town loses access to invite/claim features until upkeep is restored.
#### Parameters
- ```Value: (Integer)``` - The administration level provided (1 = Settlement, 2 = Hamlet, etc.)
- Able to be put in ```Production``` 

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
#### Parameters
- ```Value: Object``` containing:
  - ```Entities: List<ConfigEntity>``` - A list of entity configurations, each with:
    - ```Type: (String)``` - The entity type (e.g., "villager", "cow", "zombie")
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
- This mechanic requires the player to have a certain amount of experience to proceed with the action. The experience is consumed upon successful use.
#### Parameters
- ```Value: (double)``` - The amount of experience required
- Able to be put in ```BuyRequirements```, ```UpgradeRequirements```

---

### Item Filter
- This is a passive configuration mechanic that defines which items a structure accepts or sends via conveyors. It doesn't perform any actions itself but provides configuration data for other systems like ItemTransfer.
#### Parameters
- ```Value: Object``` containing:
  - ```Items: List<ConfigItem>``` - List of item configurations to filter
- Able to be put in ```Production``` (as configuration for conveyor systems)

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
- This mechanic automatically pushes items from the structure's inventory to connected conveyors. Items are queued for animated transfer to destination structures. This is essential for automation and logistics networks.
#### Parameters
- ```Value: Object``` containing:
  - ```Speed: (double)``` - Conveyor belt speed in blocks per second (default: 2.0)
  - ```MaxItemsPerTick: (Integer)``` - Maximum items to transfer per tick (default: 5)
  - ```AutoTransfer: (boolean)``` - Whether to automatically transfer items (default: true)
  - ```SmartTransfer: (boolean)``` - Only transfer items that the destination needs via ItemRequest mechanic (default: false)
  - ```Items: List<ConfigItem>``` - Whitelist of items to transfer (empty = all items)
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: item_transfer
    Value: {
      Speed: 5.0
      MaxItemsPerTick: 10
      AutoTransfer: true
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
    - ```ConsumeItem: (boolean)``` - Whether to consume the item entirely
    - ```ConsumeAmount: (Integer)``` - How many to consume (if ConsumeItem is true)
    - ```DamageAmount: (Integer)``` - Durability damage to apply (for tools)
    - ```ContainerType: (String)``` - The type of virtual container this item must be placed in (CHEST, FURNACE, BLAST_FURNACE, SMOKER, SMITHING, BREWING, ANVIL)
- Able to be put in ```Upkeep```, ```UpgradeRequirements```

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

### Money Production
- This mechanic deposits money directly into the town's bank account every production cycle. Useful for market structures or tax-generating buildings.
#### Parameters
- ```Value: (double)``` - The amount of money to deposit per cycle
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: money_production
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
- This mechanic applies potion effects to players near the structure or the player interacting with it. Useful for buff-providing structures like shrines or hospitals.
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
- This mechanic requires the structure to be connected to the power grid and have sufficient power available. Power is consumed from the town's grid each production cycle. Structures without power connection or insufficient power will not function.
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
- This mechanic generates power and adds it to the town's power grid. The structure must be connected to the power grid via the power tool for the power to be useful. Disconnected generators produce power that is wasted.
#### Parameters
- ```Value: (double)``` - The amount of power generated per cycle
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
- This mechanic allows the structure to store excess power for later use. Batteries charge when generation exceeds consumption and discharge when consumption exceeds generation. Essential for solar-powered towns or backup power systems.
#### Parameters
- ```Value: Object``` containing:
  - ```Capacity: (double)``` - Maximum power storage capacity
  - ```ChargeRate: (double)``` - Power absorbed per tick (default: 10% of capacity if -1)
  - ```DischargeRate: (double)``` - Power released per tick (default: 10% of capacity if -1)
- Can also accept a simple number for just capacity: ```Value: 1000```
- Able to be put in ```Production```

#### Example Configuration
```
Production: [
  {
    Mechanic: power_storage
    Value: {
      Capacity: 15000
      ChargeRate: 100
      DischargeRate: 500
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
- This mechanic requires another structure to exist in the town before proceeding. Useful for creating tech trees or prerequisite chains where one structure depends on another.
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
- Able to be put in ```Upkeep```, ```UpgradeRequirements```

---

### Upgrade
- This internal mechanic handles the actual upgrade process from one structure to another. It checks MaxCount limits and performs the structure transformation.
#### Parameters
- ```Value: (String)``` - The target structure id to upgrade to (usually uses the UpgradePath config key instead)
- This mechanic is typically handled automatically by the upgrade system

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
- ```Value: (Integer)``` - The minimum Y coordinate
- Able to be put in ```PlaceRequirements```

---

### Y Below
- This mechanic requires the structure to be placed below a specific Y coordinate. Useful for underground structures like mines.
#### Parameters
- ```Value: (Integer)``` - The maximum Y coordinate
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

# Item Parameters Reference
Many mechanics use item configurations. Here is the complete list of parameters available for item definitions:

| Parameter | Type | Description |
|-----------|------|-------------|
| `Material` | String | The material identifier (e.g., "minecraft:coal") |
| `Amount` | Integer | Number of items |
| `ItemModel` | String | Custom model identifier for resource packs |
| `CustomName` | String | MiniMessage-formatted display name |
| `ConsumeItem` | boolean | Whether to consume the item entirely |
| `ConsumeAmount` | Integer | How many items to consume |
| `DamageAmount` | Integer | Durability damage to apply to tools |
| `ContainerType` | String | Virtual container type (CHEST, FURNACE, BLAST_FURNACE, SMOKER, SMITHING, BREWING, ANVIL) |

---

# Mechanics Availability Summary

| Mechanic | BuyReq | PlaceReq | UpgradeReq | Upkeep | Production |
|----------|--------|----------|------------|--------|------------|
| administration | | | | | ✓ |
| biome | | ✓ | | | |
| conditional_item_production | | | | | ✓ |
| entity | | | | | ✓ |
| experience | ✓ | | ✓ | | |
| item_filter | | | | | ✓ |
| item_production | | | | | ✓ |
| item_transfer | | | | | ✓ |
| item_upkeep | | | ✓ | ✓ | |
| money_production | | | | | ✓ |
| permission | ✓ | ✓ | ✓ | | |
| potion_effect | | | | | ✓ |
| power_consumption | | | | ✓ | |
| power_generation | | | | | ✓ |
| power_storage | | | | | ✓ |
| price | ✓ | | ✓ | ✓ | |
| structure | ✓ | ✓ | ✓ | | |
| town_level | ✓ | ✓ | ✓ | | |
| town_upkeep | | | ✓ | ✓ | |
| world | | ✓ | | | |
| y_above | | ✓ | | | |
| y_below | | ✓ | | | |

