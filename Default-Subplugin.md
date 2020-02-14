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