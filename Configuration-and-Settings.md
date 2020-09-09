All settings are specified and stored in CarrionManagerConsole.cfg which is in the same location as the executable program.

# Settings
* **LaunchMethod**: If Carrion is installed via Steam, enter \"Steam\", otherwise \"Directly\"
    * Carrion Manager Console has only been tested with Steam. If you have installed the game with another platform (e.g. GOG) and the "Directly" launch method doesn't work, then please report this issue. Check the [[Feedback]] page for contact information.
* **SteamPath**: The full path to steam.exe
    * Only required if LaunchMethod = Steam
* **GamePath**: The full path to the folder containing carrion.exe (i.e. where Carrion is installed)
* **CustomMapsPath**: The full path to the folder containing all your extracted custom maps
    * Check out [[Download and Install Custom Maps]] for details on how to set up this folder.
* **AppDataPath**: The full path to the folder containing Carrion's saves folder and settings.json
* **MappingTools**:   Whether to display mapping tools (only needed by mappers).
* **ManageSaves**: Whether saves should automatically be backed up and loaded when you launch a map.
    * "true" or "false"

# Formatting
Settings are saved in this format: key=value  
Quotation marks before and after the value but not within the value will be ignored.  
Spaces before and after the equals sign will be ignored.  
Capitalization for e.g. "Steam", "Directly", "true" or "false" doesn't matter.  