# Key

All of these commands will be explained in detail and the arguments will be listed in the following way:  
`<argument_name>` - This is a required argument that you must provide  
`[argument_name]` - This is an optional argument that you do not need to provide  

Here are some common argument names:  
`<player>` or `[player]` - The name of a player  
`<entity>` or `[entity]` - The name of a player or the UUID of an entity  

When you see the command listed as:  
Command: `/something` | `/somethingelse`  
It means that you can use /something _or_ /somethingelse to perform that action

The permission will be listed as  
Permission: `estools.node` (Default: `VALUE`)  
The `estools.node` is the permission node that is required to execute the command.
The (Default `VALUE`) option specifies who can execute the command by default. A lack of permission specified (Permission: ``) means that there is no permission  
`OP`: This means that only operators can use this command by default  
`TRUE`: This means that everyone can execute the command by default  

# Commands

### EsTools
Command: `/estools`  
Permission: `` (Default: `TRUE`)  
Displays plugin info, including the version number.

***

### Gamemode Creative
Command: `/gmc [player]`  
Permission: `estools.gm` (Default: `OP`)  
Sets the gamemode of the specified player to creative. If no player is specified then it changes the gamemode of the executor.

***

### Gamemode Survival
Command: `/gms [player]`  
Permission: `estools.gm` (Default: `OP`)  
Sets the gamemode of the specified player to survival. If no player is specified then it changes the gamemode of the executor.

***

### Gamemode Adventure
Command: `/gma [player]`  
Permission: `estools.gm` (Default: `OP`)  
Sets the gamemode of the specified player to adventure. If no player is specified then it changes the gamemode of the executor.

***

### Gamemode Spectator
Command: `/gmsp [player]`  
Permission: `estools.gm` (Default: `OP`)  
Sets the gamemode of the specified player to spectator. If no player is specified then it changes the gamemode of the executor.

***

### Fly
Command: `/fly [player]`  
Permission: `estools.fly` (Default: `OP`)  
Allows the specified player to fly. If no player is specified then it allow the executor to fly.

***

### Set Health
Command: `/sethealth <amount> [entity]`  
Permission: `estools.sethealth` (Default: `OP`)  
Sets the health of the specified entity to the specified amount (1 = half a heart, 20 = 10 hearts). If no entity is specified then it changes the health of the executor.

***

### Set Max Health
Command: `/setmaxhealth <amount> [entity]`  
Permission: `estools.setmaxhealth` (Default: `OP`)  
Sets the maximum health of the specified entity to the specified amount (1 = half a heart, 20 = 10 hearts). If no entity is specified then it changes the maximum health of the executor.

***

### Heal
Command: `/heal [entity]`  
Permission: `estools.heal` (Default: `OP`)  
Sets the specified entity's health to its max value. If no entity is specified it applies to the executor.

***

### Set Hunger
Command: `/sethunger <amount> [player]`  
Permission: `estools.sethunger` (Default: `OP`)  
Sets the hunger level of the specified player to the specified amount. If no player is specified then it changes the hunger level of the executor.

***

### Set Saturation
Command: `/setsaturation <amount> [player]`  
Permission: `estools.setsaturation` (Default: `OP`)  
Sets the saturation level of the specified player to the specified amount (1 = half a heart, 20 = 10 hearts). If no player is specified then it changes the saturation of the executor.

***

### Feed
Command: `/feed [player]`  
Permission: `estools.feed` (Default: `OP`)  
Sets the hunger and saturation level of the specified player to its maximum value. If no player is specified it applies to the executor.

***

### Suicide
Command: `/suicide`  
Permission: `estools.suicide` (Default: `TRUE`)  
Sets the health of the executor to 0, killing them. This bypasses all armor and effects.

***

### Infinite Blocks
Command: `/infinite`  
Permission: `estools.infinite` (Default: `OP`)  
Stops block consumption upon block placement for the executor, effectively giving them infinite blocks.

***

### Power Pickaxe
Command: `/powerpick` | `/pp`  
Permission: `estools.powerpick` (Default: `OP`)  
Gives the executor of the command a pickaxe that breaks all blocks instantly and is unbreakable.

***

### Power Axe
Command: `/poweraxe` | `/pa`  
Permission: `estools.powerpick` (Default: `OP`)  
Gives the executor of the command an axe that breaks all blocks instantly and is unbreakable.

***

### Power Sword
Command: `/powersword` | `/ps`  
Permission: `estools.powerpick` (Default: `OP`)  
Gives the executor of the command a sword that kills anything in one hit (except entities/players that are invincible) and is unbreakable.

***

### Power Shovel
Command: `/powershovel` | `/psh`  
Permission: `estools.powerpick` (Default: `OP`)  
Gives the executor of the command a shovel that breaks all blocks instantly and is unbreakable.

***

### Power Hoe
Command: `/powerhoe` | `/ph`  
Permission: `estools.powerpick` (Default: `OP`)  
Gives the executor of the command a hoe that breaks all blocks instantly and is unbreakable.

***

### Set Unbreakable
Command: `/setunbreakable`  
Permission: `estools.setunbreakable` (Default: `OP`)  
Makes the item that the executor is holding unbreakable.

***

### Hide Flags
Command: `/hideflags`  
Permission: `estools.hideflags` (Default: `OP`)  
Makes the item that the executor is holding not display item tags, these tags include enchantments and other item metadata that is usually displayed to the player.

***

### Day
Command: `/day` | `/sun`  
Permission: `estools.time` (Default: `OP`)  
Changes the current world time to daytime.

***

### Night
Command: `/night` | `/moon`  
Permission: `estools.time` (Default: `OP`)  
Changes the current world time to nighttime.

***

### Walk Speed
Command: `/walkspeed <speed> [player]`  
Permission: `estools.walkspeed` (Default: `OP`)  
Changes the movement speed on land of the specified player to the specified value. If no player is specified, it will change the executors speed.

***

### Fly Speed
Command: `/flyspeed <speed> [player]`  
Permission: `estools.fly` (Default: `OP`)  
Changes the movement speed while flying of the specified player to the specified value. If no player is specified, it will change the executors speed.

***

### Smite
Command: `/smite <entity>`  
Permission: `estools.smite` (Default: `OP`)  
Strikes the specified entity or player will lightning.

***

### Sudo
Command: `/sudo <player> <command>`  
Permission: `estools.sudo` (Default: `OP`)  
Forces the specified player to execute the specified command.

***

### Inventory See
Command: `/invsee <player>`  
Permission: `estools.invsee` (Default: `OP`)  
Opens the specified player's inventory for you to look at and edit at will.

***

### Teleport Here
Command: `/tphere <player>`  
Permission: `estools.tp` (Default: `OP`)  
Teleports the specified player to your position.

***

### Teleport All
Command: `/tpall [player]`  
Permission: `estools.tp` (Default: `OP`)  
Teleports all players in the server to the specified player. If no argument is provided it will teleport all players to the executor.

***

### H
Command: `/h <item> [amount]`  
Permission: `estools.give` (Default: `OP`)  
Replaces the executor's currently selected slot with the specified amount of the specified item. Amount defaults to 1.

***

### Item
Command: `/i <item> [amount]`  
Permission: `estools.give` (Default: `OP`)  
Gives the executor the specified amount of the specified item. Amount defaults to 1.

***

### Enchant
Command: `/ench <enchantment name> [level] [player]`  
Permission: `estools.ench` (Default: `OP`)  
Enchants the specified player's held item with the specified enchantment of the specified level. Player defaults to the executor. Level defaults to 1.

***

### Effect
Command: `/eff <effect name> [level] [duration] [player]`  
Permission: `estools.effect` (Default: `OP`)  
Gives the specified player the specified effect for the specified duration at the specified level. Player defaults to the executor. Duration is in seconds and defaults to 30. Level defaults to 1.

***

### Safe Teleport
Command: `/safetp`  
Permission: `estools.safetp` (Default: `OP`)  
Toggles the safe teleport feature for everyone in the server. Safe teleport removes all fall distance upon teleportation that is triggered by a command or plugin. It can also be changed in the config.

***

### Back
Command: `/back`  
Permission: `estools.back` (Default: `OP`)  
Teleports the executor to their last position before they were either teleported or they died.

***

### Creative Chest
Command: `/cchest`  
Permission: `estools.cchest.creative` (Default: `TRUE`) `Access in creative`  
Permission: `estools.cchest.survival` (Default: `OP`) `Access in survival`  
Opens a GUI that allows the executor to place items in it and when the items are left clicked they can be taken out but they are also instantly replaced. This GUI functions a lot like the creative inventory. Right click items to remove them. The contents of these inventory saves to files with one file per player.

***

### Edit Sign
Command: `/editsign <line number> <text>`  
Permission: `estools.editsign` (Default: `OP`)  
Sets the text on the sign that the executor is looking at, at the specified line, to the specified text. If the executor isn't looking at a sign then it will display an error.

***

### Get Info
Command: `/getinfo <entity>`  
Permission: `estools.getinfo` (Default: `OP`)  
Gets information on the specified entity.

***

### God
Command: `/god [entity] [duration]`  
Permission: `estools.god` (Default: `OP`)  
Toggles god mode on the specified entity for the specified amount of time. Entity defaults to the executor. Duration defaults to infinity, duration cannot be specified unless entity is specified. God mode stops the entity from taking any damage.

***

### Music
Command: `/music [disc name]`  
Permission: `estools.music` (Default: `TRUE`)  
Plays the specified music disc for the executor. If disc name isn't specified then it will chose a random disc.

***

### Rename
Command: `/rename <name>`  
Permission: `estools.rename` (Default: `OP`)  
Renames the executors held item to the name specified.

***

### Set Stack
Command: `/setstack <amount>`  
Permission: `estools.setstack` (Default: `OP`)  
Changes the amount of items in the executors held item stack to the specified amount.

***

### Clear Inventory
Command: `/ci [player]`  
Permission: `estools.clearinv` (Default: `OP`)  
Clears the specified player's inventory, this is just an alias of the built-in `/clear` command. Player defaults to the executor.

***