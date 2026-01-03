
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
CustomModelData: 7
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
- This is how long a structure takes to do another cycle in ***seconds*** to produce, upkeep or do a mechanic. Every 100 seconds this structure produces 10 coal.
- ```Integer```

## ``Material``
- This is the material or item type that the blueprint takes form to. Format would be ```gunpowder``` and not like ```minecraft:gunpowder``` or ```Material.GUNPOWDER```
- ```String```

## ``CustomModelData``
- This is the CMD identifier used for resource packs to change textures on the blueprint.
- ```Integer``` will soon be ```String``` for component based CMD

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
- The size of the virtual inventory a structure has when opening a container. Ranging from 1-54. Inventory Blockers are responsible for blocking the rest if the amount is not a multiple of 27.
- ```Integer```

## ```TownPointPrice```
- The amount of town points a single structure consumes from the total pool of town points mapped to a town level. look at https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation#town_points for more information.
- ```Integer```

## ```Tags```
- Additional Tags you can put on a structure for easier sorting, and to help players find the specific structure with the search function.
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
    Value: 1000
  }
  {
    Mechanic: entity
    Value: {
      Type: "minecraft:villager"
      Amount: 1
    }
  }
]
```

## Mechanics
Here will be listing all the Mechanics of a structure, what they do, parameters, differences and which configuration keys they are able to put on.

### Administration
- This mechanic allows the structure to enforce claiming, invitation, and leveling up towns hooking to Towny. It takes an integer value corresponding to the Town Level it enforces so a ```Value: 8```  corresponds to everything about a Metropolis(if using Towny default configuration). This mechanic is very useful for making "Town Hall" structures where you want them to progress their structures before going to another level, preventing them to progressing their town too fast.
### Parameters
- ```Value: (Integer)```
- Able to be put in ```Production``` 

### Biome
- This mechanic restricts the player from placing structures in specific biomes, hence the name. It can take multiple entries or a single depending on what's needed for the structure. There is a toggle for a whitelist which is false by default.
#### Parameters
- ```Value: List<String>```, This is where you put the list of biomes you want to include or exclude for example:
```
      List: [
        "minecraft:desert",
        "minecraft:plains",
        "namespaced:key"
      ]
```
- ```Whitelist: (boolean)```, toggling this ```true``` would create a whitelist of biomes while by default ```false``` makes it a blacklist of biomes.
- Able to be put in ```PlaceRequirements```

### ConditionalItemProduction 
#### Difference from ItemProduction
- The difference between ConditionalItemProduction and ItemProduction is that while ItemProduction creates an item every cycle that succeeds if it satisfies the upkeep, ConditionalItemProduction does an Input -> Output system with a priority parameter. This is useful for structures that have specific Input-Output like ones that input a type of log that outputs planks(Sawmill), furnaces and more.
#### Parameters





