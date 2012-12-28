# RoadMap

| |  |
|------:|:--------|
| **Moderators** | JakeSamiRulez, BlackCat |
| **Version** | 28.12.12 |
| **Next Release Date** | Milestone 2 => First quarter of 2013 |
| **Notes** | ... |

----

Milestone 2
-----------

|Improvements & Bugfixes|Status|
|:----------|:----:|
|Outsource signals to single methods... due the tag engine there will be only 3 or 4 different event types... these should be solvable in single addXyzEventListener functions|100%|
|Template object to hold data from the active action process|100%|
|Template object to hold data from the active menu process|100%|
|API that allows to replace every part of the program. Maybe this should be limited to a set of safe objects like `game` |REJECTED| 
|Animations should be more flexible with more timers and image movers in a controller rather than the screen drawer|100%|
|Check capture property command, a player looses all his stuff after his HQTR is captured by an other player|0%|
|Implement all weapon sheets with correct values (brute force allowed :P)|0%|
||**ON FINISH**|

|Improvements & Bugfixes (WebClient)|Status|
|:----------|:----:|
|Images needs to be loaded first, secondly cutted into slices and colored at last|100%|
|Load from mod file as property in the active modification object|100%|
|Sprite setup controls how the graphic animated is ( _or not_ )|100%|
|Type setup controls what kind of type the sprite is|100%|
|Colored setup is the sprite colored ( _or not_ )|100%|
|Refactor screen model... the image model should be flatten to prevent two level lookups for single images in every draw step. As result the client should save all types in a screen matrix as cache. Type `MECH` of the own player will be `MECH_RED` in the cache.|100%|
||**FINISHED**|

|GUI Features (WebClient)|Status|
|:----------|:----:|
|A slide menu is a slider element that allows to slide with the finger through the menu elements, perfect for touch based devices ( _see sliderJs_ )|0%|
|Hold long to popup information box that shows the tile information as tooltip bubble in front if the user holds action for a short time|0%|
|The client should show visually that the turn has ended|0%|
|Show explosion if an object will be destroyed|0%|
|Show launch and fly animation for the rocket silo|0%|
|Render move animation for unloading units|0%|
|Refactor status icons for units|25%|
|Use icons for tile information box|0%|
|Tile info box position that reacts on cursor change|0%|
||**STARTED**|

|Game Features|Status|
|:----------|:----:|
|Platform dependent controller setup. The available input types will be initialized by a special factory... in the end no libraries for unusable input methods should be loaded|100%|
|Set unloading range to 1|100%|
|Factory recognizes players gold limit while buying an unit|0%|
|The active game modification is available as javascript object... this allows easy editing of game stuff |100%|
|A silo marked with the tag `RELOADABLE` will regenerate itself after a period of time from type `EMPTY_SILO` to `SILO` | 0% |
||**STARTED**|

Milestone 3
-----------

|Game Features|Status|
|:----------|:----:|
|Map creators should be able to place tag scripts ( _that creates tag objects_ ) in their map files ( _Depends on Tag Engine_ )|0%|
|Every player will have a commander that gives him some abilities to his or enemy objects ( _day to day_ )|0%|
||**PLANNED**|

|Network Features|Status|
|:----------|:----:|
|Ajax Mode as a beta version of the ajax based html network mode for the html web client|25%|
|Alpha Websocket Mode as an alpha version of a web socket pased network mode|0%|
||**PLANNED**|

|Tag API|Status|
|:----------|:----:|
|A tag controller is an holder object that holds a number of tag types|0%|
|A tag defines a type and a value that objects can be connected to|0%|
|A tag can be placed for the active game and all connected objects will be affected by the active tags |0%|
|The tag only activates in a given period of time ( _every nth day_ )|0%|
|Controls which players are affected by the tag ( _ENEMY,OWN,ALLIED,ALL_ )|0%|
|Controls which type of object is affected by the tag ( _UNIT,CO,PROPERTY_ )|0%|
|Value of the tag|0%|
|Controls how the tag modifies the tagged value ( _ADD,MULTIPLY,SET,CUTSET_ )|0%|
|Invokes a special game action ( _ROCKETFIRE,TURNEND,PLAYERLOOSE_ )|0%|
|Any data that is needed for the action ( _only if Action is set_ )|0%|
||**PLANNED**|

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