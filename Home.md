# Configuration
`configs/batstore/store.cfg` is another KeyValues based system.                                                    
But offers alot more room for designing categories and items in different ways.                                
**Do not have two of the same name for any Category or Item. It will cause side effects with saving/loading.**

### Formatting
```
"Item Name"
{
	// Item Settings
}
"Category Name"
{
	"Item Name A"
	{
		// Item Settings
	}
	"Item Name B"
	{
		// Item Settings
	}
}
```

### Item Settings
- `"cost"` Is the main price of an item, this is required to be a value more than zero, otherwise the item will be treated as a category instead.

- `"desc"` The description of the item shown while viewing the item.

- `"plugin"` The subplugin that's called when the item is "used" or "activated".

- `"sell"` The sell price of an item, when left omitted, it will be 3/4 of the cost of the item.

- `"admin"` The admin flag requirement to buy the item (eg. "abc", "z", etc.)

- `"hidden"` If the item is hidden, can be used for giving select people an item via editing text files generated. If omitted, there is a 16% chance per a map that the item will be hidden (gives a sense of an actual store).

- `"slot"` If the item has a slot, if a client equips a different item that has the same slot, the previous item with that slot is unequipped. **This should only be used with the same plugin and item type as it is not called when the item is unequipped.**

- `"trade"` If the item can be traded with other users (currently trading does not exist and this key has no effects).

# Subplugins
This store uses a subplugin based system for item uses.

### The Forward
```sourcepawn
public ItemResult BatStore_Item(int client, bool equipped, KeyValues item, int index, const char[] name, int &count)
```
- `client` Client index will always be valid as this is called when the client selects the menu item

- `equipped` If the client has the item "equipped", this can be used with toggle on/off items

- `item` The KeyValues handle of the item, can be used for checking item settings. You are allowed to move the position but **do not close the Handle!** You can set values but if you know what your doing (probably not). Note, don't save the Handle as it can be changed, store any values needed if your going to do timer/frame based activities.

- `name` The name of the item

- `count` The amount the client has, this shouldn't really be changed as the return value can handle this.

- `return` An ItemResult enum which determines the end result of the item.

### ItemResult Enum
- `Item_None` Does nothing to the item

- `Item_Used` Removes one instance of the item in the client's inventory

- `Item_On` Makes the item considered "equipped"

- `Item_Off` Makes the item not considered "equipped"

# Default Subplugin
The default subplugin is based on a module system with each type of item in different files (eg. batstore/trails.sp)    
It is also only optional for each file, meaning you can leave out files and the subplugin will still compile.      
`"type"` setting determines which item is going to be used.

## Any Game Modules
### Command
`"command`" Executes a server command or a player command

- `"command"` The command line to run there are some strings that can be replaced such as:
   - `{clientid}` Replaces with the client's id number
   - `{userid}` Replaces with the client's userid number
   - `{steamid}` Replaces with the client's steamid (AuthId_Steam2)
   - `{name}` Replaces with the client's username

- `"fail"` If defined, if any part of the command output matches this string it'll consider as a fail and the item won't be used up

- `"success"` If defined, if any part of the command output doesn't match this string it'll consider as a fail and the item won't be used up

- `"client"` If to use a client command instead of the server running the command (`"fail"` and `"success"` aren't available with this)
   - `0` [ServerCommand](https://www.sourcemod.net/new-api/console/ServerCommand "ServerCommand • console • SourceMod Scripting API Reference") / [ServerCommandEx](https://www.sourcemod.net/new-api/console/ServerCommandEx "ServerCommandEx • console • SourceMod Scripting API Reference")
   - `1` [ClientCommand](https://www.sourcemod.net/new-api/console/ClientCommand "ClientCommand • console • SourceMod Scripting API Reference")
   - `2` [FakeClientCommand](https://www.sourcemod.net/new-api/console/FakeClientCommand "FakeClientCommand • console • SourceMod Scripting API Reference")
   - `3` [FakeClientCommandEx](https://www.sourcemod.net/new-api/console/FakeClientCommandEx "FakeClientCommandEx • console • SourceMod Scripting API Reference")

### Trails
`"trail"` Attachs a trail to a client (automatically hides if cloaked in TF2).                   
Note this precaches automatically but doesn't add to the downloads table.

- `"material"` Material path of trail (`materials/.../file.vmt`)

- `"color"` The color of the trail (`255 255 255 255` `red green blue alpha`)

- `"width"` The width of the trail

### tVip
`"tvip"` An item that communicates with the [tVip plugin](https://github.com/Totenfluch/tVip "Totenfluch/tVip: Plugin for Sourcemod that allows to manage VIPs more easily with a database and ingame menu").                  
This item does require the plugin installed in order to use it.

- `"duration"` Duration of VIP in minutes

### Voting
`"voting"` Starts a vote with a yes/no, if successful, it runs a server command.

- `"title"` The title of the vote

- `"command"` The command line that runs if the vote is successful

- `"once"` If this item can only be used once per a map

- `"maptime"` How much to extend the map if the vote was successful

## TF2-Only Modules
### Freak Fortress 2
`"freak_fortress_2"` Specific natives for [Freak Fortress 2](https://github.com/50DKP/FF2-Official "50DKP/FF2-Official: Freak Fortress 2 is a one versus all mod for Team Fortress 2. It is the successor to the Vs. Saxton Hale plugin.")                    
This item does require the plugin installed in order to use it.

- `"points"` How much queue points given to the player

- `"unlock"` Unlocks the given boss from being blocked off (goes by boss's filename)

- `"select"` Selects the given boss as the current selection (goes by boss's filename) (Only available on [Unofficial Freak Fortress](https://github.com/Batfoxkid/FreakFortressBat "Batfoxkid/FreakFortressBat: An unofficial edit of Freak Fortress 2 made for anyone to improve their server and bosses."))