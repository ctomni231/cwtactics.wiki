# RoadMap

| |  |
|------:|:--------|
| **Moderators** | JakeSamiRulez, BlackCat |
| **Version** | 28.12.12 |
| **Release Date** | first quarter of 2013 |
| **Notes** | ... |

----

Milestone 2
-----------

|Task|Description|Status|
|:---|:----------|:----:|
|Outsource signals to single methods|Overall due the tag engine there will be only 3 or 4 different event types... these should be solvable in single addXyzEventListener functions|100%|
|Action process data holder|Template object to hold data from the active action process|100%|
|Menu process data holder|Template object to hold data from the active menu process|100%|
|Replacer API|API that allows to replace every part of the program. Maybe this should be limited to a set of safe objects like `game` |REJECTED| 
|| **Sum: Improvements & Bugfixes** | **FINISHED**|

|Task|Description|Status|
|:---|:----------|:----:|
|Loading Process|Images needs to be loaded first, secondly cutted into slices and colored at last|100%|
|Load from mod file|As property in the active modification object|100%|
|Sprite setup|Controls how the graphic animated is ( _or not_ )|100%|
|Type setup|Controls what kind of type the sprite is|100%|
|Colored setup|Is the sprite colored ( _or not_ )|100%|
|Refactor screen model|The image model should be flatten to prevent two level lookups for single images in every draw step. As result the client should save all types in a screen matrix as cache. Type `MECH` of the own player will be `MECH_RED` in the cache.|100%|
|| **Sum: Improvements & Bugfixes (WebClient)** | **FINISHED**|

|Task|Description|Status|
|:---|:----------|:----:|
|Slide Menu for Tables and Phones|The slide menu is a slider element that allows to slide with the finger through the menu elements, perfect for touch based devices ( _see sliderJs_ )|0%|
|Hold long to popup information box|Show the tile information as tooltip bubble in front if the user holds action for a short time|0%|
|Visual End Turn|The client should show visually that the turn has ended|0%|
|Destroy Animation|Show explosion if an object will be destroyed|0%|
|Silo Animation|Show launch and fly animation for the rocket silo|0%|
|Animation Controller|Animations should be more flexible with more timers and image movers in a controller rather than the screen drawer|75%|
|Unloading animation|Render move animation for unloading units|0%|
|Refactor status icons for units|Make a better an more understandable rendering. Maybe use the cache matrix of the screen for it too|0%|
|Use icons for tile information box|N/A|0%|
|Tile Info Box Position|Tile information box reacts on cursor change|0%|
|| **Sum: GUI Features (WebClient)** |**STARTED**|

|Task|Description|Status|
|:---|:----------|:----:|
|Platform dependent controller setup|The available input types will be initialized by a special factory... in the end no libraries for unusable input methods should be loaded|100%|
|Set unloading range to 1|N/A|100%|
|Factory recognizes players gold limit|A player can only build units that the can pay for|0%|
|Mod Object|The active game modification is available as javascript object... this allows easy editing of game stuff |100%|
|Sile Regeneration|A silo marked with the tag `RELOADABLE` will regenerate itself after a period of time from type `EMPTY_SILO` to `SILO` | 0% |
|| **Sum: Game Features** |**STARTED**|

Milestone 3
-----------

|Task|Description|Status|
|:---|:----------|:----:|
|Tag Scripts in Maps|Map creators should be able to place tag scripts ( _that creates tag objects_ ) in their map files ( _Depends on Tag Engine_ )|0%|
|COs|Every player will have a commander that gives him some abilities to his or enemy objects ( _day to day_ )|0%|
|| **Sum: Game Features** |**PLANNED**|

|Task|Description|Status|
|:---|:----------|:----:|
|Beta Ajax Mode|Beta version of the ajax based html network mode for the html web client|25%|
|Alpha Websocket Mode|Alpha version of a web socket pased network mode|0%|
|| **Sum: Network Features** |**PLANNED**|

|Task|Description|Status|
|:---|:----------|:----:|
|Tag Controller|A tag controller is an holder object that holds a number of tag types|0%|
|Tag|A tag defines a type and a value that objects can be connected to|0%|
|Global Tags|A tag can be placed for the active game and all connected objects will be affected by the active tags |0%|
|Nth Day|The tag only activates in a given period of time ( _every nth day_ )|0%|
|OwnerTarget|Controls which players are affected by the tag ( _ENEMY,OWN,ALLIED,ALL_ )|0%|
|TypeTarget|Controls which type of object is affected by the tag ( _UNIT,CO,PROPERTY_ )|0%|
|Value|Value of the tag|0%|
|Modifier|Controls how the tag modifies the tagged value ( _ADD,MULTIPLY,SET,CUTSET_ )|0%|
|Action|Invokes a special game action ( _ROCKETFIRE,TURNEND,PLAYERLOOSE_ )|0%|
|ActionTarget|Any data that is needed for the action ( _only if Action is set_ )|0%|
|| **Sum: Tag API** |**PLANNED**|

Milestone 4
-----------

|Task|Description|Status|
|:---|:----------|:----:|
| | |

Milestone 5
-----------

|Task|Description|Status|
|:---|:----------|:----:|
| | |

Final 1.0
---------

|Task|Description|Status|
|:---|:----------|:----:|
| | | 