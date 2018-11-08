## Launch Order for applications 
The launch order for the applications only requires that the Bridge Application be started last. The Minecraft Client and Servers, the Factorio Clients and the command-line Factorio Server can be started in any order. The Bridge Application will need everything to be started in order for it to make its proper connections.
***
## Minecraft
**Sending and Receiving Items will not work without the respective manager.**
### Recipes
![Recipes](https://i.imgur.com/nNUU32K.png)

### Blocks
* Sender: Used to send items to Factorio. Has a single item slot to send items with. Interacts fully with Hoppers, pipes, tubes, etc. Requires a Sending Manager to be present and loaded to begin sending items. 
* Sending Manager: Handles the actual sending of items. Does not have an inventory. **There only ever needs to be one placed into the world**( This is to be changed, hopefully to a per user basis)
* Receiver: Used to receive items from Factorio. Has 27 item slots. GUI can be access by right click with an Empty Hand. Right clicking the chest with an Item, will lock to receiver to only receive that type of item. Sneak right clicking will clear the lock. Interacts fully with Hoppers, pipes, tubes, etc. Requires a Receiving Manager to be present and loaded to begin receiving items. Insertion Order when multiple chests are present: Chests with Locks -> Newest Placed Chest -> Previously Chests, in Order from Newest to Oldest. 
* Receiving Manager: Handles the actual receiving of items. Does not have an inventory. **There only ever needs to be one placed into the world**( This is to be changed, hopefully to a per user basis)
***
## Factorio
**These chests do not require managers.**
### Chests
* Send Chest: Send items to Minecraft. Only has one slot in its inventory. Fully interacts with inserters. 
* Receive Chest: Receives items from Minecraft. Has 50 slots, but can be limited via in-game GUI. Fully interacts with inserters. Insertion Order when multiple chests are present: First Placed Chest -> Next Available Chest. 
***
## Bridge Application
### Running and Transferring Items
The Bridge Application just needs the Factorio server to be started in order for it to begin transferring items. This means that even if one of the clients is not running, items can still be sent out and received once a respective receive chest is found.
### Item Mapping File
The file called item_mappings, located in the same directory as the Bridge Application executable, can be used to add custom item mappings for items between the games. This file is read each time the Bridge Application is started, meaning that the file can be edited in real time, but the mappings will not be in place until the Bridge is restarted. This also allows for the item mappings to be changed without the need of restarting the Factorio clients and servers.

The file format is very straight forward. Each item mapping should be placed on its own line. Lines can be commented out by place a '#' anywhere in the line, these lines will not be read by the Bridge application. To create a new item mapping, use the following format: minecraft:item_name|metadata=factorio_item_name. Even if the Minecraft item does not contain or use metadata, the metadata field must be included and set to 0. 

Example of item without metadata, mapping iron ingots to iron plates: minecraft:iron_ingot|0=iron-plate

Example of item with metadata, mapping red dye to pipes: minecraft:dye|1=pipe

For a complete list of the item names in Factorio see [HERE](https://wiki.factorio.com/Data.raw).

I have included a command in Minecraft that will give you the name to use. Using `/itemData` while holding the item will print to chat the full item name and metadata. Use the entire name printed to console, as it will be what the Bridge Application is expecting. Example: While holding iron ingots, running `/itemData` will print to chat minecraft:iron_ingots|0.

The above command will also work with modded items in Minecraft, printing out their fully qualified mapping name. I am working toward a command will allow the same in Factorio.





