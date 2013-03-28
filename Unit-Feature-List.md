![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)
***
# Unit Object Features
**Author: JakeSamiRulz (ctomni231)**
***
## Introduction

This is a feature list for unit actions that are planned for the release of Custom Wars Tactics. The goal of this page is to write a full list of actions which units can perform in the game. These actions will also be included in the customization part allowing these attributes to be appended onto different units as the become available. (However, this list will not go into detail on how attaching these elements to custom units is achieved.)

This list is primarily for the designers to know what features are currently available and/or planned for Custom Wars Tactics. I am hoping to have similar lists for properties and CO's. As of now, the unit feature list is a work in progress to figure out how to properly organize the other two lists.

## Feature List - Original Advance Wars Actions

|Progress|Unit Action|Game Unit|Description|
|------|------|:------:|:--------|
|100%|Wait|INFR|A unit turns a darker shade and is not able to perform any more actions.|
|100%|Move|INFR|A unit can move from one position of the board map to another. _This movement pattern only moves the unit after a wait (or equivalent action) is performed._|
|100%|Fire|INFR|A unit can deal damage to an enemy unit on the map. Causes "wait". _Enemy units within one space of attacking unit able to perform a counterattack will do so._|
|100%|Capture|INFR|**A unit must be sitting on any non-allied property to perform this command.** A unit is able to reduce capture points on a non-allied property equal to that unit's HP. Causes "wait". _Completely reducing a non-allied property to zero capture points results in ownership._|
|100%|Load|APCR|An allied unit is able to reside in the same spot as another allied unit, as long as the allied unit is able to accept its load type and has capacity for that unit.|
|100%|Unload|APCR|An allied unit containing allied units is able to deploy a loaded unit into any surrounding space that unit is able to move on. _Implementing this would be equivalent to "Loaded Unit - Move (1 space)". Causes "Wait"._ 
|0%|Ambush|ACAR|An allied unit containing allied units is able to deploy a loaded unit into any surrounding space that unit is able to move on. The major difference between this and unload is that a unit is able to move all its spaces and perform actions. _Implementing this would be equivalent to "Loaded Unit - Move". Causes "Wait"._ 
|100%|Launch|INFR|**A unit must be sitting on a non-enemy SILO (or equivalent) to perform this command.** A unit is capable of launching a missile from the Missile Silo (or equivalent). Causes "wait".|
|100%|Join|INFR| An allied unit may occupy the same space as another unit if the allied unit has less than 10 HP and is the same type of unit. This action adds both stats of the unit to one unit permanently. If total HP of both units is greater than 10, the remaining value over 10 is given to funds by [(Cost of unit / 100) * HP Surplus]. Causes "wait". _Loaded units can't be joined._ |
|0%|Create|ACAR|An allied unit is able to create a unit in an unoccupied load slot. The unit built inside must be one that can be loaded into the unit normally. Building a unit causes the unit inside to invoke the "wait" command. Causes "wait". _This allowed Aircraft carriers to build seaplanes in AWDoR/AWDC._|
|0%|Build|APCR|An allied unit is able to build temporary buildings depending on the terrain type it is currently on. The APC must remain on the spot and select build until all the capture points are filled. Failure to remain on the spot (either by death or movement) causes the building to be destroyed if capture points are not at max. Causes "wait". _This is normally on the APCR and costs materials. It allowed the APC to build a Temporary Airport if sitting on a PLIN tile, and a Temporary Seaport if sitting on a SHOA tile._|
|100%|Supply|APCR|An allied unit refills all surrounding allied units with 100% fuel and ammo. Causes "wait".|
|0%|Repair|BKBT|An allied unit chooses one other allied unit surrounding it. It restores 1 HP and performs a "supply" command on that unit. Causes "wait".|
|0%|Command|INFR|**A unit must be sitting on an allied HQTR, BASE, or equivalent to perform this command.** A unit will load a CO causing a CO Zone to appear surrounding the unit.|

## Feature List - Custom Wars Actions (Optional)

|Progress|Unit Action|Game Unit|Description|
|------|------|:------:|:--------|
|100%|Send Unit to Player|INFR|Changes the ownership of the unit to the player selected. Causes "wait".|

## Feature List - Automatic Custom Wars Actions (Optional)

|Progress|Unit Action|Game Unit|Description|
|------|------|:------:|:--------|
|0%|Auto-capture|INFR| An automatic ability that causes a unit already capturing a building to continue capturing it at the begging of the turn. It will capture it according to its HP. This action disables the capture command only for the turn (if the unit does not move), but allows the unit to perform all other actions.|
|0%|Retreat|ARTY|An automatic ability that causes a unit to move to an unoccupied space away from an enemy unit if HP drops dramatically. Causes "wait".|
|0%|Flank|TANK|A "move" ability that allows a unit to pass through an enemy unit if the space opposite that unit is unoccupied. Enemy units perform a first strike attack on passing units (if able), and allied units are allowed a very weak counterattack. Allied units can be destroyed when performing this move. _If you get TRAPPED! while performing flank, it moves you back to the last unoccupied space you moved to._|
|0%|Assist|INFR|An automatic ability that allows Infantry units to call in support for Indirects to attack enemy units. In order for the attack to occur, the enemy unit must be in the Infantries vision range and the Indirects firing range. This will deplete the Indirects ammo, but does not disable the indirect from moving. _The idea for this mod is that indirects can only move but not fire, however, infantry can cause these units to fire as much as they want._| 