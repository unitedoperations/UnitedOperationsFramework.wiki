# Part 1. Setting up mission using United Operations Framework

### Open 3D editor, choose a map you want your mission to take place on and save it under temporary name.
![image](http://imgur.com/N2YMzb2.jpg)

# Part 3. Setting 3den settings
### After you made the new mission, a few 3den specific setting need to be set for the mission to function properly in multiplayer.

### To set the settings, press this button.
![image](https://raw.githubusercontent.com/unitedoperations/UnitedOperationsFramework/Pictures/BasicSettingsHighlight.jpg)

### By pressing this button the following settings are set
### In the Respawn Rulesets noone of the checkboxes should be ticked.
![image](https://raw.githubusercontent.com/unitedoperations/UnitedOperationsFramework/Pictures/BasicSettingsDetail.png)

### In the Olsen Framework these settings are done by the Description.ext.
### Now the basic multiplayer settings are set for the framework to function properly.

# Part 3. Enabling the UOF

### First enable the framework by ticking the checkbox "Enable UO Framework".
### With enabling the framework you allow all the modules and settings to run.
### After enabling the framework you need to choose the mission type. At this point the Mission Type is just cosmetic.
### Now you need to set the Team Names and their Type. Name stands for the name of the Team and it will be displayed at the end of the mission in the End Screen. For the Type there are 3 Options Player, AI and both. If the type is Player then AI units will be ignored in any counting and in the endconditions. If the type is AI then player units will be ignored in any counting and in the endconditions. For COTVTs set the type to both
### If the Team Name is empty then the team will not be created and shown in the End Screen. It is recommended to only give names to teams which have units on the map.
![image](https://raw.githubusercontent.com/unitedoperations/UnitedOperationsFramework/Pictures/FrameworkSettings.jpg)

### Now you need to setup the JIP Settings. If you hover over the options you will see a detailed explanation for the settings.
### Afterwards you set the debug options. When developing the mission you should enable the Debug Enabled option. The detailed debug option will list alot more debug information but is mostly only used by developers and people with alot of experience.
### The force terrain grid option will make the terrain use a higher detail lod at long ranges.
![image](https://raw.githubusercontent.com/unitedoperations/UnitedOperationsFramework/Pictures/Collected/JipSettings.jpg)
### Now you have set the minimum required information for a mission to work.