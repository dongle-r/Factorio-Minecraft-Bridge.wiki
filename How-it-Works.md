***
## The Factorio Side
The Factorio side of the project uses only a call to write to file for the sending chest, but requires its own headless server to be run because it makes use of RCON remote calls in order for the receiving chests to function. See below for the reasons behind this and a run down of the Factorio modding API and the methods I use to transfer items.

### Modding API Nuances 
Modding in Factorio is done with a Lua API that allows mods to hook into game functions and create new objects. Unfortunately, the libraries for both I/O and HTTP file serving are disable within the API because Factorio is a deterministic game, and allowing mods to read and write independently would create de-syncs between games. 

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
The Bridge Application (I'll refer to it as the Bridge), is an intermediate piece of software written in C# that allows the two games to "communicate" with each other. The reason for the Bridge is because Factorio lacks the proper methods for I/O and writing the RCON connections and transferring within the Minecraft mod would mean a performance hit on the Minecraft side of things.
### Main Functions
The Bridge serves to main purposes, the first is data gathering and distributing, the second is item remapping and handling.

When the Bridge is first started up, it asks for a couple of pieces of information: The Minecraft directory where the mod is running, the Factorio Server directory, an RCON address, RCON port, and RCON password. These choices are saved in a settings.json file stored in the same directory as the Bridge executable.

### Reading Data into the Bridge
The Minecraft directory is used to read and write the toFactorio.dat and fromFactorio.dat. The toFactorio file is generated by the Sending Manager and the fromFactorio file is generated by the Bridge and read by the Receiving Manager. The files are prone to read write collisions so I have done my best to check if the files are in use before attempting to read and write, it has no affect on the state of the game and will simply try again if it collides. The Bridge will read in the data each second from the files into a List of item pairs that hold the item names a string and amount of item it received. The Bridge will then remap the item names to the mapping determined by the item_mappings file and return the new ItemList ready to be sent out to Factorio. The Bridge does almost the same thing when reading the data in from the toMC.dat file in the Factorio directory. The only place it differs is that it will consolidate and limit the item stacks to 64 as it makes inserting items into Minecraft easier when the file is to be read.

### Sending Data from the Bridge
Sending Data from the Bridge is straight forward from Minecraft. Because all of the data is already read in and processed into its correct names and format, all that needs to be done is to simply write lines to the fromFactorio.dat file for the Minecraft mod to read and process. 

Sending data to Factorio is a bit more of a challenge. The inability to read from any file means that we must use RCON connections to the server to issue remote.call commands that insert items directly into the receiving chests. To do the RCON connection, a library called [CoreRCON](https://github.com/ScottKaye/CoreRCON) is used for ease. Once the RCON connection is established, the ItemList for Factorio items is read and a string is generated to be sent out to the server. The string generation and sending can be found [Here in code](https://github.com/Creator256/Transfer-Chest/blob/109ebb270e424813b5ce419969b496a6cca20359/Bridge/Factorio_MC_Bridge/Factorio_MC_Bridge/Program.cs#L121). Factorio receives this command with the item name and count to insert, and finds the chest to insert it into.

### Item Remapping
The Bridge is responsible for mapping the item names and metadata of Minecraft to an opposing item name in Factorio. An item mappings file is maintained that contains all the mappings between items names. When the Bridge launches, it reads from that file, storing the names in a Dual Dictionary, that allows for item names to be called as each other keys for easier mapping. At run time, remapping an item is as simple as doing `items[i].name = mappings.facotrio[items[i].name]` and `items[i].name = mappings.minecraft[items[i].name]`.

An example mapping inside the item_mappings file is: `minecraft:iron_ingot|0=iron-plate` where the Minecraft item_name|metadata is mapped to the Factorio item_name. Because of the way the items are mapped, and to account for metadata, all Minecraft names must have attached metadata, even if it is 0.

The major upside to using the Bridge application is that if an item is needed to be remapped or switch out for another item, the bridge is the only application that has to be restarted. Minecraft and Factorio can continued to be played and when the Bridge application is restarted, the items are remapped and sent over with the new item instead.

Please check the [FAQ Page](https://github.com/Creator256/Factorio-Minecraft-Bridge/wiki/FAQ) for common errors and issues that you may have.
***