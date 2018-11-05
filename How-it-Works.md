***
## The Factorio Side
The Factorio side of the project uses only a call to write to file for the sending chest, but requires its own headless server to be run because it makes use of RCON remote calls in order for the receiving chests to function. See below for the reasons behind this and a run down of the Factorio modding API and the methods I use to transfer items.

### Modding API Nuances 
Modding in Factorio is done with a Lua API that allows mods to hook into game functions and create new objects. Unfortunately, the libraries for both IO and HTTP file serving are disable within the API because Factorio is a deterministic game, and allowing mods to read and write independently would create de-syncs between games. 

The only function that Factorio provides for writing out to file is `game.write_file(filename, string to write)`, which writes files, by default, to the script-output folder in Factorio user data directory. 

### Sending Chests
When the mod loads, it creates a global list for both the sending and receiving chests. When items are inserted into the sending chests, the mod waits for the next second before ticking all the sending chests, writing the items to a string, and then writing that string to file using `game.write_file()`, and removing the items from the world.

### Receiving Chests
The receiving chests presented a different issue, because there was no way to create a shared memory space or read in from files in order to input items into the chests. The only reliable way I could find to send items back into the game was using a server setup to run with RCON parameters. The Factorio modding API provides a Lua class called LuaRemote that allows for interfaces to be added and called when a "user" signs into the server using RCON privileges. The mod has a remote interface setup ([found here](https://github.com/Creator256/Transfer-Chest/blob/a60ad1eb2a66860c266719080feb9bbac4729df1/Factorio/control.lua#L86)) that is called by the Bridge Application once it connects to the server. From there, the items are inserted into the receiving chests using the following rules: First Placed and Available -> First Available -> Items rejected. The first placed receiving chest will always be the first inserted into as standard chests cannot be filtered (This is on the todo list, as the Minecraft side does support this feature). 
***
## The Minecraft Side
The Minecraft side of the project was mostly able to be done in its own environment because the Forge API allows full access to all java libraries. The only issues that arose were with the lack of global containers for entities that allowed for quick access like the Factorio.

### Forge Nuances
Because neither Forge nor Minecraft maintain a quickly accessible list of entities, these lists needed to be created manually and manager blocks were created to maintain and control the flow of data.

### Sending Chests and the Sending Manager
The sending chests in Minecraft function almost identically to those in Factorio. The Sender Chests can be placed anywhere in the world, but will not sending anything out of the game unless there a sending manager that is in the world and chunk loaded. There only ever should be one placed in the world. 

The Sending Manager handles all the logic for transferring out of the game. It does this by first looking at all the sending chests in the world that are stored in the current sending chest list. From each chest it grabs the item stack in the chest, and compares it to a temporary list of items to be exported to see if it ready to be exported. If it exists in the list, the item in the list's count is increased by that amount. (Note: There is no limit on how much can be insert at one time because Factorio handles item insertion better than Minecraft) The last step is to take the exporting list and write it to file. From there, the Bridge Application will pick it up. 

### Receiving Chests and the Receiving Manager
Receiving chests in Minecraft function differently behind the scenes then the receiving chests in Factorio. The major reasons for this is because of the need of a manager block and because the API supports reading right from file. There is no special calls needed to any server in order for the chests to receive any items, this is all handled by the Bridge Application and the mod itself. The chests themselves act solely as the receiving chests and do not do any actual work when it comes to inserting items, but more like data containers for both the items and other things that the Receiving Manager uses to determine where to put items.

The Receiving Manager is a block that contains the entity that is used to read in the data from the file and then insert the items into the right places. The receiving manager has access to the list of receiving chests in the world, and as it reads through the file looks at all the chests and attempts to insert the items into the appropriate chests. The insertion order for the chests is the following: Chests Locked to an Item Filter -> The First Empty Chest in the List -> The Next Empty Chest in the List. The last step the manager performs is clearing the data file so items are not repeatedly inserted.
***
## The Bridge Application
