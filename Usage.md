## Launch Order for applications 
The launch order for the applications only requires that the Bridge Application be started last. The Minecraft Client and Servers, the Factorio Clients and the command-line Factorio Server can be started in any order. The Bridge Application will need everything to be started in order for it to make its proper connections.
***
## Minecraft
### Recipes
![Recipes](https://i.imgur.com/nNUU32K.png)

### Blocks
* Sender: Used to send items to Factorio. Has a single item slot to send items with. Interacts fully with Hoppers, pipes, tubes, etc. Requires a Sending Manager to be present and loaded to begin sending items. 
* Sending Manager: Handles the actual sending of items. Does not have an inventory. **There only ever needs to be one placed into the world**( This is to be changed, hopefully to a per user basis)
* Receiver: Used to receive items from Factorio. Has 27 item slots. GUI can be access by right click with an Empty Hand. Right clicking the chest with an Item, will lock to receiver to only receive that type of item. Sneak right clicking will clear the lock. Interacts fully with Hoppers, pipes, tubes, etc. Requires a Receiving Manager to be present and loaded to begin receiving items. Insertion Order when multiple chests are preset: Chests with Locks -> Newest Placed Chest -> Previously Chests, in Order from Newest to Oldest. 
* Receiving Manager: Handles the actual receiving of items. Does not have an inventory. **There only ever needs to be one placed into the world**( This is to be changed, hopefully to a per user basis)

