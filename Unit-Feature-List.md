![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)
***
# Unit Object Features
**Author: JakeSamiRulz (ctomni231)**
***
## Introduction

This is a feature list for unit actions that are planned for the release of Custom Wars Tactics. The goal of this page is to write a full list of actions which units can perform in the game. These actions will also be included in the customization part allowing these attributes to be appended onto different units as the become available. (However, this list will not go into detail on how attaching these elements to custom units is achieved.)

This list is primarily for the designers to know what features are currently available and/or planned for Custom Wars Tactics. I am hoping to have similar lists for properties and CO's. As of now, the unit feature list is a work in progress to figure out how to properly organize the other two lists.

## Progress Key

* **Done** => Included and functional in Custom Wars Tactics
* **Done (W)** => Included and functional only in the web version of CWT
* **Done (D)** => Included and functional only in the desktop version of CWT
* **Working** => This states a feature as a work in progress for CWT
* **54%** => This states the feature as a work in progress by percentage
* **N/A** => This states a feature as not available within CWT
* **Denied** => This states a feature never available within CWT

## Feature List - Actions

|Progress|Unit Action|Game Unit|Description|
|------|------|:------:|:--------|
|Done|Wait|INFR|A unit turns a darker shade and is not able to perform any more actions.|
|Done|Move|INFR|A unit can move from one position of the board map to another. _This movement pattern only moves the unit after a wait (or equivalent action) is performed._|
|Done|Attack|INFR|A unit can deal damage to an enemy unit on the map. Causes "wait". _Enemy units within one space of attacking unit able to perform a counterattack will do so._|
|Working|Capture|INFR|**A unit must be sitting on any non-allied property to perform this command.** A unit is able to reduce capture points on a non-allied property equal to that unit's HP. Causes "wait". _Completely reducing a non-allied property to zero capture points results in ownership._|
|Done|Load|APCR|An allied unit is able to reside in the same spot as another allied unit, as long as the allied unit is able to accept its load type and has capacity for that unit.|
|Done|Unload|APCR|An allied unit containing allied units is able to deploy a loaded unit into any surrounding space that unit is able to move on. _Implementing this would be equivalent to "Loaded Unit - Move (1 space)". Causes "Wait"._ 
|Working|Launch|ACAR|An allied unit containing allied units is able to deploy a loaded unit into any surrounding space that unit is able to move on. The major difference between this and unload is that a unit is able to move all its spaces. _Implementing this would be equivalent to "Loaded Unit - Move". Causes "Wait"._ 
|Working|Launch|INFR|**A unit must be sitting on an allied SILO (or equivalent) to perform this command.** A unit is capable of launching a missile from the Missile Silo (or equivalent). Causes "wait".|
|Working|Join|INFR| An allied unit may occupy the same space as another unit if the allied unit has less than 10 HP and is the same type of unit. This action adds both stats of the unit to one unit permanently. If total HP of both units is greater than 10, the remaining value over 10 is given to funds by [(Cost of unit / 100) * HP Surplus]. Causes "wait". _Loaded units can't be joined._ |
