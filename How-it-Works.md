## The Factorio Side
The Factorio side of the overall mod uses only a call to write to file for the sending chest, but requires its own headless server to be run because it makes use of RCON remote calls. See below for the reasons behind this and a run down of the Factorio modding API and the methods I use to transfer items.

### Modding API Nuances 
Modding in Factorio is done with a Lua API that allows mods to hook into game functions and create new objects. Unfortunately, the libraries for both IO and HTTP file serving are disable within the API because Factorio is a deterministic game, and allowing mods to read and write independently would create de-syncs between games. 

The only function that Factorio provides for writing out to file is `game.write_file(filename, string to write)`, which writes files, by default, to the script-output folder in Factorio user data directory. 

### Sending Chests
When the mod loads, it creates a global list for both the sending and receiving chests. When items are inserted into the sending chests, the mod waits for the next second before ticking all the sending chests, writing the items to a string, and then writing that string to file using `game.write_file()`, and removing the items from the world.

### Receiving Chests
The receiving chests presented a different issue, because there was no way to create a shared memory space or read in from files in order to input items into the chests. The only reliable way I could find to send items back into the game was using a server setup to run with RCON parameters. The Factorio modding API provides a Lua class called LuaRemote that allows for interfaces to be added and called when a "user" signs into the server using RCON privileges. The mod has a remote interface setup ([found here](https://github.com/Creator256/Transfer-Chest/blob/a60ad1eb2a66860c266719080feb9bbac4729df1/Factorio/control.lua#L86)) that is called by the Bridge Application once it connects to the server. From there, the items are inserted into the receiving chests using the following rules: First Placed and Available -> First Available -> Items rejected. The first placed receiving chest will always be the first inserted into as standard chests cannot be filtered (This is on the todo list, as the Minecraft side does support this feature). 

