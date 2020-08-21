# Summary
* Create a Custom Maps folder and write its path into CarrionManagerConsole.cfg
* Download one or more custom maps
* Extract the map(s) to the Custom Maps folder
* Install the map via the CMC Map Installer

# Preparation: Create a Custom Maps folder
Create a folder where you will place all downloaded custom maps. Copy its path to your clipboard.

![Click "Copy Path" at the top of Windows Explorer](https://i.imgur.com/8riWSvr.png)

Paste the path in the configuration file CarrionManagerConsole.cfg:
![](https://i.imgur.com/CKB5iJ4.png)
# Download Custom Maps
### Sources
https://carrion-game.fandom.com/wiki/Custom_Levels  
CARRION Modding Discord (Section "Mapping - Releases")

### Download
Download the zipped map anywhere to your computer. Example for Windows users:  
C:\\Users\\[your username]\\Downloads\\  
![Copied CustomMap_Factory to Downloads folder](https://imgur.com/uKth7ij.png)

### Extract
Extract the downloaded zip file to a new folder in your Custom Maps folder:
1. Right click the downloaded zip file
1. Click "Extract all..."
1. Enter the path to your Custom Maps folder
1. Click "Extract"  
![](https://i.imgur.com/gFD5PTd.png)
### File & Folder structure
The end result should look like this:  
![](https://i.imgur.com/IKfZB2V.png)  
The map can also be within one or more folders:  
![](https://i.imgur.com/pDPVriA.png)  

# Installation
Open the Carrion Manager Console.  
If the program doesn't launch and instead shows errors, read the error description carefully and check the [[Configuration and Settings]] page to make sure everything is configured properly.  
Open the Map Installer by navigating with the arrow keys and pressing Enter or open it directly by pressing 2.  
![](https://i.imgur.com/XZtwi5N.png)  

The extracted custom maps will show up under "Available Custom Maps". The map name is the name of the folder containing the "Levels" and "Scripts" folders.  
![](https://i.imgur.com/RsviajK.png)  
Select the map you want to install and press Space or Enter to bring up the confirmation dialog.  
![](https://i.imgur.com/Aruzwtk.png)  
Select "Install" and confirm to install the map.  
![](https://i.imgur.com/cDSkRpt.png)
### Overwriting Files
The program will warn you if installing a map would overwrite files that are already in the game folder. Before overwriting anything, you should go to the game's folder and backup the Levels and Scripts folders, especially if you are unsure whether the potentially overwritten files are from the original game or from a custom level.  
The fact that files already exist can have two reasons:
1. The map is already installed (i.e. you have installed it manually) but it's not marked as installed. Usually you can just overwrite these files.
1. The files are part of the original game. Some of cuni's earlier maps were created before the game was released and therefore these levels have the same name as the original game's levels.
### Restoring Files
Currently the Carrion Manager Console doesn't automatically backup and restore overwritten level and script files. This is planned for future releases.  
If Carrion is installed via Steam, you can restore any overwritten files (from the original game) by [verifying the integrity of game files](https://support.steampowered.com/kb_article.php?ref=2037-QEUH-3335)

# Navigation
[[Home]]  
[[Getting Started]]  
[[Configuration and Settings]]  
[[Feedback]]  