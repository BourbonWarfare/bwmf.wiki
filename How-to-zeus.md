# Zeus's intent
to be written
# Spawning units to the headless client
### Using POTATO: HC prebuilt units
When to use this: If you want to place a generic group/vehicle in a general place, to be maneuvered later.

How to use this: In the Zeus screen, go to the modules tab and look for the categories labeled like "POTATO HC: East". When you open this category there should be a decent sized list of units/groups you can set down. When you place the module down, a group/unit should be spawned at that location.

Note:  
You can spawn dismounts on vehicles (trucks/helicopters) using the #dismounts option in each side category. You have to click on the vehicles with the module. Group vehicles must be stopped/moving really slow, helicopters/planes will have the units parachute down.

### Using POTATO: HC Create-A-Group
When to use this: If you can't find a prebuilt group that has what you want or want to place a group with specific units.

How to use this: In the Zeus screen, go to the modules tab and look for the category labeled "POTATO HC: Custom". When you open this category look for the "Build-a-Group" module. Place this module where you want your new group to spawn. Once placed you should get a dialog popup. You'll be able to set your faction with the dropdown box at the top. Once you have a faction selected you should be able to select units from the left list. To add units to the group you can double click on the unit name, or select the unit and click the add button. You can remove units from the group by double clicking units in the right list, or selecting them and clicking the remove button. Once you have your group built hit the "Ok" button to spawn the units.

Notes:  
1) Mission makers can add/remove factions to the faction dropdown by adding a variable to the init.sqf file.
```C++
potato_zeusHC_groupFactionWhiteList = ["BLU_F","BLU_G_F","IND_F","rhs_faction_msv"]; // remove CSAT, add Blue Guerrillas 
```
2) Once you place a group, the next time you place the module the dialog will be pre-populated with the previous run's values.

### Using POTATO: HC Spawn-A-Vic
When to use this: If you can't find a prebuilt vehicle.

How to use this: In the Zeus screen, go to the modules tab and look for the category labeled "POTATO HC: Custom". When you open this category look for the "Spawn-a-Vic" module. Place this module where you want your new vehicle to spawn. Once placed you should get a dialog popup. You'll be able to choose your faction by clicking on an entry from the list on the left side. Once you have a faction selected you should be able to select vehicles from the right list. To spawn a vehicle, just double click a vehicle entry, or select your vehicle and hit okay.

Notes:  
1) Mission makers can blacklist factions to the faction dropdown by adding a variable to the init.sqf file.
```C++
potato_zeusHC_vicFactionBlackList = ["BLU_F"]; // remove NATO from the faction list
```
2) Once you place a vic, the next time you place the module the dialog will be pre-populated with the previous run's values.

### Using POTATO: HC garrisoning
When to use this: If you need units it occupy buildings in a town, this module is for you

How to use this: In the Zeus screen, go to the modules tab and look for the category labeled "POTATO HC: Custom". When you open this category look for the "Spawn and Garrison units" module. Place this in the center of the town you want to garrison. When you place the module down, a dialog should popup. From there you can set: the factions of the units to spawn, the radius from the placed module to search for homes, the chance that each home will be occupied (You probably want to set this from 20-40, but it really depends on the size of the town), the minimum units to place in each house, and the maximum units to place in each house. Once you hit "Ok" the garrison script will run, populating one house every .25 seconds.

Note: The maximum number of units to spawn per placed module is defaulted to 100, this can be changed mission side though. You can also change the factions the zeus can place, as well as change the units the script will spawn.  
Mission makers add/configure this in your mission's description.ext file to customize this module:
```C++
class CfgGarrison {
    maxUnits = 70; // change max units spawned per module to 70

    class blu_f {
        units[] = {"B_soldier_F"}; // change it so the NATO faction will only spawn riflemen
    };
    
    class opf_g_f { // add new faction (only works for zeus)
        units[] = {"O_G_Soldier_F","O_G_Soldier_F","O_G_Soldier_SL_F"}; // note: these units are randomly selected, so there's a 1/3 chance to get an SL, 2/3 chance for a rifleman
    };
};
```

### Using POTATO: HC send group to HC
When to use this: If you need to spawn units using the "normal" zeus options or if for some reason the mission maker didn't spawn units on the HC, use this to move units onto the HC.

How to use this: In the Zeus screen, go to the modules tab and look for the category labeled "POTATO HC: Custom". When you open this category look for the "Move all AI to HC" module. Put it down anywhere and it'll move all the units to HC.

Notes:  
1) This method uses [setGroupOwner](https://community.bistudio.com/wiki/setGroupOwner) which does use a decent bit of bandwidth, so if possible use the above HC options.  
2) This will move ALL AI to the headless client, so if the mission maker left units on the server for a specific reason, this may break things.