## Setup Warning!
### Follow ALL the steps below. Skipping steps could result in errors.

**Pre-setup, to get a better understanding of why you are downloading certain things and doing certain things, I would suggest reading the [How's this work?](https://github.com/Creator256/Transfer-Chest/wiki/How's-this-work).**

**Where you see .X.X.X indicates version numbers of a specific file or folder. These are subject to change in the future, but the start of the file name will remain the same. Example: Release.X.X.X.zip indicates a release for the project. A Release download may read Release.1.0.0.zip, this is the equivalent to Release.X.X.X.zip.**

### Step 1: Downloads
* Factorio, version 0.16.51. Tested on experimental branch as well, both work fine.
* Minecraft, version 1.12.2.
* Forge, version 14.23.5.2768 and above, for Minecraft version 1.12.2. [Link here](https://files.minecraftforge.net/)
* Latest release of this project, label as Release.X.X.X.zip, Found [HERE](https://github.com/Creator256/Transfer-Chest/releases). The zip contains the Minecraft Mod, the Factorio mod, the Bridge Application, and a sample StartServer script for starting a Factorio Server in command line.
* **OPTIONAL:** [Factorio, Non-steam version **VERSION 0.16.51 (alpha, stable)**](https://www.factorio.com/download) (You can download by signing into Steam through the site.) can be run in command-line with the parameters for RCON.
***
***
### Step 2: Installation
In the Release.X.X.X.zip folder, there is a main folder that contains all the files you will need to setup this mod. I would recommend extracting the main folder out of the zip to somewhere accessible, as we will be using copying files and folders out of it. 
***
### Minecraft
1. Using your preferred launcher or vanilla Minecraft, install Forge, and run the game once so Forge is setup properly. (Steps for installing Forge with Vanilla Minecraft can be found [HERE](https://minecraft.gamepedia.com/Mods/Installing_Forge_mods). The steps you are looking for are under the Forge Installer header.)
2. After installing Forge, it is as simple as dragging the FMCBridge-X.X.X.jar file located in "Release X.X.X\Minecraft Mod" folder into the mods folder of the current Minecraft instance you created and installed Forge into. No further installation is needed. 
***
### Factorio
1. To install the Factorio mod, all that is needed is for the mod folder transfer-chest_X.X.X.zip located in "Release X.X.X\Factorio Mod" be moved into the mods located in the user's Factorio\mods directory. This directory can be found at "C:\Users\YOUR USERNAME\AppData\Roaming\Factorio\mods". This is all that needs to be done.
***
### Bridge Application
**Important Note: The Bridge Application must be started AFTER the Factorio Server**
1. The Bridge Application comes pre-compiled as an executable that is ready to be run. It is located in the "Release X.X.X\Bridge Application" folder. 
2. When the Bridge Application is run, it will prompt the user to enter either a "1" for setup of the settings folder, or nothing to continue with the boot process. On first run, or if no settings.json file is present, the application will run the first time setup and prompt user to input some settings. These settings are as follows:

**Minecraft Location:** - This is the root location of the Minecraft Directory.

**Factorio Location:** - This is the root location of the Factorio user data Directory. (Where the mod was installed to.)

**IP Address of the Factorio Server** - The Bridge Application uses this to determine where to makes its RCON connection to. More about this setting and the server is explained below.

**RCON Port Number** - This is the port number that is specified in the StartServer Script. **THIS MUST BE JUST 5 NUMBERS.** More about this setting and the server is explained below.  

**RCON Password** - This is the password used by the server to authenticate the Bridge Application. More about this setting and the server is explained below. 

3. The Bridge Application will then continue its booting, reading the items from the item_mappings.txt file located in the same directory, and then begin transfer items.
***
## The Factorio Server
**The server can be started from both the normal steam located directory or from a separate version of the game if it was downloaded as the non-steam version. If you plan on hosting the server, and connecting from the same machine, the non-steam version is REQUIRED as two versions of the game cannot run on the same system.**

**Running a Factorio Server through the command-line is a **CRUCIAL** part because RCON commands and options are only available at the moment through the command-line.**

