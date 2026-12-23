# Usage
New to TownyCivs? Start here. This page explains how to **play** with the plugin: getting the tools, building your first structure, and using power and conveyors.

Want to change structures or make your own? That's in [Configuring Structure Files](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Configuring-Structure-Files). Installing the plugin is in [Installation](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation).

## On this page
- [What is TownyCivs?](#what-is-townycivs)
- [Who can do what](#who-can-do-what)
- [The tools](#the-tools)
- [The tutorial](#the-tutorial)
- [Your first structure](#your-first-structure)
- [Managing a structure](#managing-a-structure)
- [The Town Hall](#the-town-hall)
- [Power](#power)
- [Conveyors](#conveyors)
- [Commands](#commands)
- [Trying the plugin on your own server](#trying-the-plugin-on-your-own-server)
- [Something isn't working](#something-isnt-working)

# What is TownyCivs?
TownyCivs adds working buildings to [Towny](https://github.com/TownyAdvanced/Towny). Your town buys a blueprint, builds the structure, and it then does a job by itself: farms grow food, mines dig ore, factories turn items into other items, generators make power.

It always works the same way:

1. **Buy** a blueprint with the town's money.
2. **Place** it inside your town.
3. **Build** it with the blocks it asks for. The design is up to you, only the blocks count.
4. **Supply** it with what it needs, like tools, fuel or power.
5. **Collect** what it makes from its chest.

You need to be in a town for all of this. Blueprints are paid from the **town bank**, so put some money in first with `/t deposit <amount>`.

# Who can do what

| Role | Buy blueprints | Place structures | Manage structures, power and conveyors |
|------|:---:|:---:|:---:|
| Mayor | ✓ | ✓ | ✓ |
| Assistant | ✓ | ✓ | ✓ |
| Architect | ✓ | ✓ | |
| Manager | | | ✓ |

`architect` and `manager` are town ranks that TownyCivs adds to Towny. The mayor gives them out:
```
/t rank add <player> architect
/t rank add <player> manager
```
A player can have both.

# The tools
All four are crafted from two items. The order doesn't matter.

| Tool | Recipe | What it's for |
|------|--------|---------------|
| **Town Administration** | Book + Paper | Opens the blueprint shop |
| **Structure Edit Tool** | Paper + Wooden Shovel | Opens the menu of a structure |
| **Power Line Tool** | Redstone Torch + Copper Ingot | Connects power lines |
| **Conveyor Belt Tool** | Minecart + Powered Rail | Connects conveyor belts |

# The tutorial
When you create a town, a 14 step tutorial starts for the mayor. It walks you through claiming land, making the tools, building a Wheat Farm and building a Surveyor's Desk.

While it's running, the mayor can only use a few commands, such as `/t claim`, `/t deposit`, `/t spawn` and `/townycivs`. Other commands unlock when it's finished.

| Command | What it does |
|---------|--------------|
| `/townycivs tutorial status` | Shows your current step |
| `/townycivs tutorial skip` | Skips it and unlocks all commands (mayor only) |
| `/townycivs tutorial start` | Starts it again from the beginning (mayor only) |

# Your first structure
We'll build a **Wheat Farm**. It's the cheapest one, and you'll need it later to upgrade your mines. The numbers here are the default ones, your server may have changed them.

### 1. Buy the blueprint
1. Hold the **Town Administration** tool and click.
2. Pick a category, or open any category and use the spyglass to search for `wheat`.
3. Click the Wheat Farm. The blueprint goes into your inventory and the town bank pays 50.

If you can't buy something, click it and the chat tells you what's missing. It may need a permission, more money, a higher town level or another structure first. Each structure also has a maximum amount per town.

### 2. Place it
1. Hold the blueprint and **right-click** the ground. You'll see an outline of the area:

| Outline | Meaning |
|---------|---------|
| Green | It fits here |
| Red | It can't go here. Part of it is outside your town or overlaps another structure |
| Yellow | The other structure that is in the way |

2. Right-click somewhere else to move it.
3. **Left-click** a block to place it.

Changed your mind? Drop the blueprint to cancel the preview, then pick it up again.

### 3. Build it
A new structure starts in **edit mode**. It's switched off, and you can build inside it.

1. Hold the **Structure Edit Tool**, stand inside the area and click. The structure's menu opens.
2. Look at **Remaining build requirements** to see which blocks are missing. The Wheat Farm needs 6 farmland, 6 wheat, 4 powered rails and a chest or barrel.
3. Place those blocks anywhere inside the area. You can add any other blocks you like.
4. Open the menu again and click **Edit mode**. When it says **Inactive**, the structure is switched on.

If it stays Active, something is still missing. Some blocks say "exactly", and for those you can't place more than the number shown.

### 4. Supply it
Open the chest inside the structure and add what it needs. For the Wheat Farm:
- a wooden hoe, which wears down and has to be replaced
- at least 10 bone meal, it uses 1 each time

### 5. Collect
Every 20 seconds the farm puts 5 wheat in the chest. It also costs the town 1 money each time. Done, you have a working structure!

> Once edit mode is off, nobody in your town can break or place blocks inside the structure. Turn edit mode on when you want to change the building. It doesn't produce while you do.

# Managing a structure
Stand inside a structure, hold the **Structure Edit Tool** and click to open its menu. You can also find all of your town's structures with `/townycivs structures`.

| Button | What it does |
|--------|--------------|
| **Edit mode** | Switches between building (Active, switched off) and running (Inactive, switched on) |
| **Remaining build requirements** | Shows which blocks are placed and which are missing |
| **Status** | Shows if it's running, and how long until the next production |
| **Structure Input/Output** | Left-click for what it needs, right-click for what it makes |
| **Upgrade** | Left-click for the requirements, right-click to upgrade. Only shown if there is an upgrade |
| **Title Display** | Turns the name that pops up when you walk in on or off |
| **Delete** | Removes the structure |

**Careful with Delete:** it happens right away, and you don't get the blueprint or money back. The blocks stay.

**Special slots:** some structures want an item in a certain block, like a furnace or smithing table, instead of the chest. **Structure Input/Output** tells you which one. Right-click that block inside the structure to put the item in.

**Choosing a recipe:** some structures, like the Sawmill or Electric Furnace, have several recipes. They make everything they have the items for. To make only one thing, right-click **Structure Input/Output** and click that recipe. Click it again to go back to all of them.

# The Town Hall
The first Town Hall is the **Surveyor's Desk** (500, category Administration). Your town needs one to grow:
- Without a working Town Hall, you can't invite or add residents.
- You can claim your first 4 plots without one. After that you need it to claim more.

Keep **1 paper** in its chest. It isn't used up, it just has to stay there. If you take it out, the Town Hall stops working until you put it back.

As your town levels up, upgrade the Town Hall too. A Town Hall that's too low for your town level lowers how much land you can claim.

# Power
Some structures, like the Electric Furnace, and all conveyor belts need power.

You need:
- something that **makes** power: Solar Panel, Wind Turbine or Coal Generator
- at least one **Utility Pole**, because everything connects through poles
- something that **uses** power
- usually a **Power Capacitor** or Battery Bank. Machines take their power in one big gulp, and most generators can't deliver that much at once without one

```text
Generator ---- Utility Pole ---- Utility Pole ---- Machine
                    |
                 Battery
```

### Connecting power lines
1. Hold the **Power Line Tool** and right-click the **lightning rod** on the first structure.
2. Right-click the lightning rod on the second structure.

Good to know:
- One end must always be a Utility Pole.
- Lines can be 50 blocks long and cost 1 copper ingot per block.
- Between two poles you have to connect **every** rod. Utility Poles have 2 rods, so that's 2 lines. With only one line, no power goes through.
- A pole can hold as many lines as you want. On other structures, each rod holds one line.
- To remove a line, connect the same two rods again. To cancel a line you started, Shift + right-click.

Sparks along the line show where power is flowing.

### Poles outside your town
Utility Poles can also stand in the wilderness, so you can run a line to a far away place or another town. They aren't protected out there. If someone breaks the lightning rod, the line is gone.

### Sharing power with your nation
Towns in the same nation can connect their poles to each other. After that, they share all generators and batteries. If a town leaves the nation, its lines to the other towns are destroyed.

### Checking your power
- `/t powergrid` shows how much power is made, used and stored, and which town is sending power to whom. Click **(view more)** for details about a town.
- `/t powerhistory` opens a book with the totals of the past days.

No money is taken for shared power. If your town wants to charge for it, use these numbers and agree on a price.

A full battery that never drains is normal. It means your generators make enough, and batteries only help when they don't.

# Conveyors
Conveyors move items from one structure to another, for example from a mine to a warehouse. Both structures must belong to your town.

### Building a belt
1. **Lay rails** from inside the first structure to inside the second. Normal and powered rails both work. Use normal rails for corners. Turn on edit mode to place rails inside a structure, and turn it off again afterwards.
2. With the **Conveyor Belt Tool**, right-click a rail inside the structure that **sends**.
3. Right-click a rail inside the structure that **receives**. The belt is now connected.
4. **Give it power.** Attach a lightning rod to the side or bottom of the block **under** one of the rails. Then use the **Power Line Tool** to connect a Utility Pole to that rod.

Items start moving once the belt has power.

### Controlling a belt

| With the Conveyor Belt Tool | What happens |
|-----------------------------|--------------|
| Right-click the belt's lightning rod | Goes faster, and uses more power |
| Left-click the belt's lightning rod | Goes slower, and uses less power |
| Left-click a rail | Removes the belt. The items on it drop |
| Shift + right-click | Cancels a belt you started |

Good to know:
- A belt can be up to 100 blocks long.
- Two belts can't use the same rails.
- Give each structure only one outgoing belt.
- If the structure at the end is full, the belt waits until there's space.
- Not every structure can send items. If nothing comes out, that structure probably isn't set up for it.
- The rails and the blocks under them can't be broken, except while your town is at war.

# Commands
`/toco` works as a short form of `/townycivs`.

### For players

| Command | What it does |
|---------|--------------|
| `/townycivs` | Opens the main menu |
| `/townycivs structures` | Lists your town's structures |
| `/townycivs help` | Shows the tool recipes |
| `/townycivs tutorial status` / `skip` / `start` | See [The tutorial](#the-tutorial) |
| `/t powergrid [town]` | Shows your power grid |
| `/t powerhistory [town] [pages]` | Shows the power totals of past days |

### For admins

| Command | What it does | Permission |
|---------|--------------|------------|
| `/townycivs give <tool> [player]` | Gives a tool: `ADMIN_TOOL`, `STRUCTURE_TOOL`, `POWER_TOOL` or `CONVEYOR_TOOL` | `townycivs.admin.give` |
| `/townycivs status` | Shows if the plugin is running and which structures failed to load | `townycivs.admin.status` |
| `/townycivs reload` | Reloads the configs | `townycivs.admin.reload` |
| `/townycivs serialize` / `deserialize` | Copies a custom item for use in a config | `townycivs.admin.serialize` / `townycivs.admin.deserialize` |
| `/townycivs scheduler start` / `stop` / `restart` | Turns all structures on or off | `townycivs.admin.scheduler` |

# Trying the plugin on your own server
For server owners and developers who want to see everything working quickly. Follow [Installation](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Installation) first.

1. Create a town with `/t new <name>` and run `/townycivs tutorial skip`.
2. Give the town money with `/ta town <name> deposit 50000`.
3. Give yourself the tools with `/townycivs give ADMIN_TOOL`, then the other three.
4. Build a [Wheat Farm](#your-first-structure) to see how a basic structure works.
5. Build a Coal Generator, a Utility Pole, a Power Capacitor and an Electric Furnace to try [power](#power).
6. Connect the Wheat Farm to a Warehouse to try [conveyors](#conveyors).

### Permissions your players need
As an operator you can do everything, but normal players can't until you give them these with your permission plugin:

| Permission | What it's for |
|------------|---------------|
| `townycivs.commands.common.mainmenu` | `/townycivs`, the structure list and the recipes |
| `townycivs.builds.*` | Buying blueprints. Each structure has its own, so you can also unlock them one by one |
| `townycivs.upgrades.*` | Upgrading structures |

The exact permission of a structure is in its config file, for example `townycivs.builds.farms.wheat`. Giving them out one by one works well for ranks or a tech tree. If your permission plugin doesn't support `.*`, add them one by one.

The town roles in [Who can do what](#who-can-do-what) are set up in Towny automatically.

### Updating the plugin
Stop the server, replace the jar, then start it again. Don't swap the jar while the server is running and don't use a plugin reloader, because that causes errors.

Ready to change things? Go to [Configuring Structure Files](https://github.com/EcoRedux/TownyCivs-Wiki/wiki/Configuring-Structure-Files).

# Something isn't working

| Problem | Try this |
|---------|----------|
| "Command Locked" | You're in the tutorial. Finish it or use `/townycivs tutorial skip`. |
| `/townycivs` says no permission | Ask an admin for `townycivs.commands.common.mainmenu`. |
| Clicking with a tool does nothing | You may not have the right [role](#who-can-do-what). |
| I can't buy a blueprint | Click it and read the chat to see what's missing. The money has to be in the **town bank**, not in your own balance. |
| The outline is red | Move it so it's fully inside your town and not touching another structure. |
| I can't break or place blocks | The structure is switched on. Turn on edit mode. |
| Edit mode won't turn off | Blocks are missing, or there are too many of an "exactly" block. Check **Remaining build requirements**. |
| It doesn't make anything | Check **Status** in its menu. Usually a tool or fuel is missing, or the town bank is empty. |
| "No structure at clicked location" | Stand **inside** the area when you use the Structure Edit Tool. |
| A machine says it's not connected | Check that every line is there. Between two poles you need to connect all rods. |
| "Insufficient power" | Add a battery or more generators. |
| The belt doesn't move | It has no power, or the structure at the end is full. |
| I can't invite or claim | Your Town Hall is missing, or there's no paper in its chest. |