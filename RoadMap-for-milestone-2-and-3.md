# Milestone 2 + 3 Release Plan

| |  |
|------:|:--------|
| **Moderators** | JakeSamiRulez, BlackCat |
| **Version** | 24.11.12 |
| **Release Date** | first quarter of 2013 |
| **Notes** | This is the release plan for milestone two and three. We decide when we have enough features for milestone two and release it directly after that. The left features and tasks will be for milestone three. |

----

Engine Base
-----------

Any background stuff. This things only interesting for people who like to code some engine plugins or an own game client.

|Task|Description|Status|
|:---|:----------|:----:|
|Object tags|All objects should be able to hold tags, a tag defines what abilities an object can have|0%|
|Platform dependent controller setup|The available input types will be initialized by a special factory... in the end no libraries for unusable input methods should be loaded|0%|
|Outsource signals to single methods|Overall due the tag engine there will be only 3 or 4 different event types... these should be solvable in single addXyzEventListener functions|0%|
|Action process data holder|Template object to hold data from the active action process|0%|
|Menu process data holder|Template object to hold data from the active menu process|0%|
|Set unloading range to 1|N/A|0%|
|Factory recognizes players gold limit|A player can only build units that the can pay for|0%|

Mod Support
-----------

Important for all peoples who wants to create maps and mods for custom wars tactics. 

|Task|Description|Status|
|:---|:----------|:----:|
|Replacer API|API that allows to replace every part of the program. Maybe this should be limited to a set of safe objects like `game` |0%| 
|Mod Object|The active game modification is available as javascript object... this allows easy editing of game stuff |75%|
|Tag Scripts in Maps|Map creators should be able to place tag scripts ( _that creates tag objects_ ) in their map files ( _Depends on Tag Engine_ )|0%|

Game Features
-------------

Here you find all game features for the upcoming release.

|Task|Description|Status|
|:---|:----------|:----:|
|Sile Regeneration|A silo marked with the tag `RELOADABLE` will regenerate itself after a period of time from type `EMPTY_SILO` to `SILO` | 0% |
|COs|Every player will have a commander that gives him some abilities to his or enemy objects ( _day to day_ )|0%|

Tag Engine
----------

This engine provides the support for evented values in the game. Idea and specification from JSR, implementation for Custom Wars Tactics from BlackCat.

|Task|Description|Status|
|:---|:----------|:----:|
|Tag Controller|A tag controller is an holder object that holds a number of tag types|0%|
|Tag|A tag defines a type and a value that objects can be connected to|0%|
|Global Tags|A tag can be placed for the active game and all connected objects will be affected by the active tags |0%|
|**Tag API**| |**0%**|
|Nth Day|The tag only activates in a given period of time ( _every nth day_ )|0%|
|OwnerTarget|Controls which players are affected by the tag ( _ENEMY,OWN,ALLIED,ALL_ )|0%|
|TypeTarget|Controls which type of object is affected by the tag ( _UNIT,CO,PROPERTY_ )|0%|
|Value|Value of the tag|0%|
|Modifier|Controls how the tag modifies the tagged value ( _ADD,MULTIPLY,SET,CUTSET_ )|0%|
|Action|Invokes a special game action ( _ROCKETFIRE,TURNEND,PLAYERLOOSE_ )|0%|
|ActionTarget|Any data that is needed for the action ( _only if Action is set_ )|0%|

----

Client Base
-----------

|Task|Description|Status|
|:---|:----------|:----:|
|Input controllers can only be activated|It is not needed to activate/deactivate those input libraries at runtime|0%|
|Slide Menu for Tables and Phones|The slide menu is a slider element that allows to slide with the finger through the menu elements, perfect for touch based devices ( _see sliderJs_ )|0%|
|Hold long to popup information box|Show the tile information as tooltip bubble in front if the user holds action for a short time|0%|
|Visual End Turn|The client should show visually that the turn has ended|0%|
|Destroy Animation|Show explosion if an object will be destroyed|0%|
|Silo Animation|Show launch and fly animation for the rocket silo|0%|
|Animation Controller|Animations should be more flexible with more timers and image movers in a controller rather than the screen drawer|0%|
|Unloading animation|Render move animation for unloading units|0%|
|Refactor screen model|The image model should be flatten to prevent two level lookups for single images in every draw step. As result the client should save all types in a screen matrix as cache. Type `MECH` of the own player will be `MECH_RED` in the cache.|0%|
|Refactor status icons for units|Make a better an more understandable rendering. Maybe use the cache matrix of the screen for it too|0%|
|Use icons for tile information box|N/A|0%|
|Tile Info Box Position|Tile information box reacts on cursor change|0%|

Network Mode
---------------

|Task|Description|Status|
|:---|:----------|:----:|
|Beta Ajax Mode|Beta version of the ajax based html network mode for the html web client|25%|
|Alpha Websocket Mode|Alpha version of a web socket pased network mode|0%|

Image Loader
------------

|Task|Description|Status|
|:---|:----------|:----:|
|Loading Process|Images needs to be loaded first, secondly cutted into slices and colored at last|70%|
|Load from mod file|As property in the active modification object|10%|
|Sprite setup|Controls how the graphic animated is ( _or not_ )|0%|
|Type setup|Controls what kind of type the sprite is|0%|
|Colored setup|Is the sprite colored ( _or not_ )|0%|