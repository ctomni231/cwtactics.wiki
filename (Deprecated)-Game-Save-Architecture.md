![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)
***
# Guideline to Game Save Data and Server Data Transfer
**Author: JakeSamiRulz (ctomni231)**
***
## Introduction

The main purpose of this document is to serve as the complete architecture plan for data transfer between all three platforms of the program. All data transfer in Custom Wars Tactics is based on the data stored in game save files. This document will focus on showing the architecture behind the game save files, laying out the plan on how the save file data would be transferred in the system, and showing the role that game saves will play in both replays and asynchronous play.

This document will try to focus on each different architecture separately. It will attempt to show valid workarounds and solutions to the problems of mobile online play. The primary goal of writing this document, is to show how game saves can be used to accomplish asynchronous game play and replay system without sacrificing too much memory and speed.

## Acknowledgements

I personally want to thank BlackCat, Urusan, mgb2625, I Blame Video Games, DarthAttix, and the various other members who helped me expand my knowledge on this topic. I want to personally thank all of you for your time and emphasis on guiding this document. All of your input has been greatly considered and put heavy weight on the writing style and direction of this document.

## The Custom Wars Tactics Mainframe - A brief overview...

In the Custom Wars Tactics mainframe, we have 3 concurrent systems that will need to interact with each other to create a seamless experience.

* Java Client (Windows, Linux, Mac OS)
* JavaScript/HTML5 "Web" Client (iOS, Android, Chrome[PC], Firefox[PC], Internet Explorer[PC])
* Perl Server

Each system in Custom Wars Tactics is based around the Web Client, which generate and accept commands for the movement of objects within Custom Wars Tactics. This system allows us the greatest amount of flexibility and security as we are able to target multiple platforms easily with one code base. The weakness is that, in order to get that much flexibility, the memory capacity of storage while working in HTML5/JS is extremely limited.

The places in where this is most apparent is in the architecture of the Android phone. The memory capacity is only 5MB and RAM capacity is only 5MB. In order to keep the program multi-platform, this document will tackle the important issue of working with memory underneath these tight constraints.   

## Turn Replay/Action Save vs. Snapshot/Object Position Save

The two proposed save systems for the project was the Object Position Save System, and the Action Save System. Each system has a different way of dealing with save files. I'll go over both types briefly below.

### _Snapshot/"Object" Position Save System_

_This save system saves all the game object locations for the current state in the map. The greatest feature about this type of save is that the size is always going to be small and manageable. Also, it does not take much work to create the save, and is the fastest way of storing a save file._

### _Turn Replay/"Action" Save System_

_This save system saves the starting position of all the objects, then saves all the action changes made to the objects during the course of the game. The features that this save system will allow is the addition of asynchronous game play, and the ability to view any save as a replay file. The weakness is that the save architecture will have to be built around this concept. Game saving and loading times will probably take a little bit longer as well._

The goal of this document is to try and make the Action Save System carry the entire structure. It will use the advantages the Object Save System provides to allow it to deal with fitting within tight spaces. Also, I will use the Object Save to increase the speed of the Action Save where possible. The goal is to try and keep as much functionality as possible between all the platforms.
 
## Random Access Memory - Where it all begins...

In order to understand the direction of the game save system, you have to target what all architectures have in common. This journey starts at the memory, but no memory is more important than Random Access Memory. Using this memory as a regulator, I decided to build the entire game save system from the ground up. RAM is used at the catalyst (or framework) that helped me mold this system architecture into the shape it has.

From this point on, we move away from introduction. I'll describe the save system part-by-part and describe how each system will use its memory to make the action save system viable.

## Game Save Architecture - Building Blocks

The gave save is split into 4 parts. I will list and explain the parts in greater detail below... 
_(All syntax stated is guideline syntax, and may not represent the syntax of the final product.)_

### _Version Number_

The version exists just in case we decide to change how save files are done in the future.

`version:0`

### _The Key_

The key is the beginning of the save file. The key responsibility is to take all the object types used on the map and attach a number key to each object. ("BYTE NUMBER":"TAG")
* `0:PLIN 1:FRST 2:BASE 3:APRT 4:CITY 5:INFT 6:MECH`

Each object term represents an array of terms, and the position is the number in the list. However, this can be shortened into a smaller list. (Useful for compression and saving). ("TAG")
* `PLIN FRST BASE APRT CITY INFT MECH`

The map data can then be shortened to bytes. This will allow 255 different object types per map. That should be enough for a wide variety of maps,without sacrificing memory. The 4-letter characters are also able to be compressed if more space is needed.

### _Object Save_

**MAP**

In the middle of the save document, we will have the map save data. Maps are saved first with the length and width, followed by the data in left-to-right, top-to-bottom order. 

* `length:10 width:10` 
* `00000001001001000100010001001000011100010010001...`

The data would be compressed into byte code to save more memory. Terrain and property data can be saved within the map data. Properties and units are stored differently.

_Normal Property_
* `[BASE: X=0, Y=0, OWNER=1, CAPT=20]`

_Invention Property_
* `[CANN: X=1, Y=1, OWNER=1, HP=99]`

_Normal Unit_
* `[APCR: X=0, Y=0, OWNER=1, HP=10, FUEL=99]`

_Loaded Unit: Units which share the same X & Y are loaded into above_
* `[INFT: X=0, Y=0, OWNER=1, HP=10, FUEL=99]`

**GAME RULES**

This section saves the game rules in action format. In the future, the plan is that this same section will be used to store CO rules, player data, weather, force skills, campaign, and any other rules stated at the beginning of the game.

* `[P1 current funds: 3500]`
* `[P2 current funds: 4000]`
* `[P1 power meter: 2.3]`
* `[Weather: Clear]`
* `[Unit Ban: INFT]`
* `[Daily Funds: 1000]`

### _Action Save_

This section of the list stores all actions done to the objects. It uses the data above as a starting point and logs all the actions in an ordered list as denoted by the "action threshold".

**ACTION THRESHOLD**

This is used to limit the amount of actions allowed within a save file. This method will allow us to choose exactly how many action items are allowed inside a save file. It can be unlimited or none.

_This denotes that a save file can have unlimited actions_
* `action:true`

_This denotes that a save file can have no action list_
* `action:false`

**ACTION LIST**

This is the list of action items. As you can see it is optional to the processor whether it would be stored.

* `[P1: Attack X:10, Y:5]`
* `[P1: End Turn]`
* `[P2: CO Power Activate]`

## Game Save Architecture - Example File

* `version:0`
* `0:PLIN 1:FRST 2:BASE 3:APRT 4:CITY 5:INFT 6:MECH`
* `length:10 width:10`
* `00000001001001000100010001001000011100010010001...`
* `[BASE: X=0, Y=0, OWNER=1, CAPT=20]`
* `[CANN: X=1, Y=1, OWNER=1, HP=99]`
* `[APCR: X=0, Y=0, OWNER=1, HP=10, FUEL=99]`
* `[INFT: X=0, Y=0, OWNER=1, HP=10, FUEL=99]`
* `[P1 current funds: 3500]`
* `[P2 current funds: 4000]`
* `[P1 power meter: 2.3]`
* `[Weather: Clear]`
* `[Unit Ban: INFT]`
* `[Daily Funds: 1000]`
* `action:true`
* `[P1: Attack X:10, Y:5]`
* `[P1: End Turn]`
* `[P2: CO Power Activate]`

## Game Save Architecture - Handling the Save

This save format offers a lot more flexibility than many other save file formats allow. In order to fully take advantage of this though, each platform has to handle save data differently depending on whether it is online or offline, and what platform it is.

### _Action Queue - RAM_

What all platforms will have in common is an action queue. The action queue is located in RAM and holds a list of actions performed on the map. The number of actions an action queue is allowed to hold is fully dependent on the platform it is on. (The number of actions allowed is controlled by the programmers). It follows a similar convention to the "action list" in a save file.

* `[P1: Attack X:10, Y:5]`
* `[P1: End Turn]`
* `[P2: CO Power Activate]`

The action queue's main job is to handle how action data is passed throughout the system. The data is fed to the system in a FIFO (First in, First out) method. (The first data in the list is also first data popped out of the list). Data is popped out of the list on controlled intervals in the program, or when the "action queue" is full. When data is popped out of the list, the action queue has 3 main places where it will try to apply it's action data.

**MAP SAVE FILE**

The first place it can apply it is the map save file. Depending on the "action threshold", it will change how the action queue handles the data.

* `action:true`
For unlimited actions, the "action queue" will append any data to the end of the save file. 

* `action:false`
For no actions, only the position data is saved. Every popped action will change the positions and data on the top part of the save file. (Making it act like an "Object Save").

**PERL SERVER**

The second place the "action queue" will apply the data is to the Perl Server. Data popped from the action queue will attempt to be pushed to the server action by action. The server will then append those actions to the end of a save file located on the server. (It acts similar to unlimited actions on a MAP SAVE FILE above).

**TEMPORARY ACTIONS**

In case any of the above systems fail, (either by disconnect or by a premature exit,) the action queue will save all data into a temporary file on the system. The file will just contain one full action list of the actions stored in the "action queue".

A combination of the temporary action save and the object locations can be used to create a partial history. This functionality will probably not get used, but it is a small way to be able to see the enemy turn prior to the turn currently being played.

When the game is re-started, the action queue will load from the "Temporary actions" in memory. It will then attempt to either apply them to the save file, or the server. All of this will be done before the game is allowed to continue.

## Action Queue - Data Flow Architecture

There are 4 major architecture data flow points within the program. The image below gives a basic picture overview of how data is handled between all 4 different architectures (Java Client Online, Java Client Offline, Web Client Online, Web Client Offline).

![Asynchronous Data Flow](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/DataFlow2_zpsc46e86b9.png)

### _Java Client Offline_

* This includes all desktop clients on Windows, Mac, and Linux. 
* It also handles any case where games will be hosted via LAN between two Java Clients. 

* Action Queue data is stored on the Client within a local save file. 
* Game save data on Java Client is saved as an "Action Save". 

### _Java Client Online_

* This includes all desktop clients on Windows, Mac, and Linux. 
* This handles instances where the Java Client interacts with the Perl Server.

* Action Queue data is stored on the Client within a local save file.
* Game Save data on Perl Client is saved as an "Action Save".

### _Web Client Offline_

* This includes all web systems (iOS, Android, Chrome, Firefox, IE)
* This handles player vs. player on AJAX, and local games on the web client.

* Action Queue data is stored on the Client within a local save file.
* Game Save data is saved on Client as "Object Save". No actions are stored.

### _Web Client Online_

* This includes all web systems (iOS, Android, Chrome, Firefox, IE)
* This handles all instances where Web Client interacts with Perl Server.

* Action Queue data is stored on the Client within a local save file.
* Game Save data on Perl Client is saved as an "Action Save".

## Server Architecture Handling

This covers all aspects of dealing with server games peer-to-peer. It will briefly cover how most events will be handled and which architecture will be responsible for handling them.

### _Disconnect, Error, and Quit Handling_

This covers very briefly how to handle a disconnect, error, or premature quit for each system in the middle of data transfer. 

* Any turn currently in progress will continue until the turn ends.
* Data in "Action Queue" will be quickly transferred to a data file ("Temporary Actions").
* In the worst case, the user will have to replay all actions that were not saved on disk.

### _Re-connect Handling_

All re-connect handling is done by... 

* Loading the game directly from the data source. 
* Then, loading all the actions to the action queue from the temporary action save file.
* Each client will have a temporary action save file with pre-determined size.

* Server save files take precedence over all other save files. 
* Hosts have full precedence over all client save files.

### _Timed Game Handling_

Timed games are handled on the respective client. Any issues with the timed game sessions will be treated similar to normal games.

* The moment time is up, all game actions should be disabled with the exception of End Turn and Menu Options.

### _Spectator Handling_

Spectators will be able to achieve two functions. They can host games others can join, and can also look at games that others are playing. Spectator games will only be present within the Perl Server, and can't be done on LAN or AJAX played games.

* This system is only handled by the Perl Server and Java Client. (The Web Client is not required to have this functionality.)
* Fog of War games can't be watched by spectators, but everyone will have visibility options in replay saves.
* Spectators can start games and watch players within those games, but can't interrupt the game in any way.

## Replays and Asynchronous Play

This section will very briefly describe which systems are designed to handle replays and asynchronous play. Each client will step through a save file action list in order to give the illusion of real-time enemy actions. This same system will be used to create replays within the clients. Below is the support list and limitations on which features are supported... 

### _Java Client Offline_

* This includes all desktop clients on Windows, Mac, and Linux. 
* It also handles any case where games will be hosted via LAN between two Java Clients. 

* Replay data will be taken from any game save on the Java Client.
* Asynchronous Play is **only** featured on LAN games between two or more clients.

### _Java Client Online_

* This includes all desktop clients on Windows, Mac, and Linux. 
* This handles instances where the Java Client interacts with the Perl Server.

* Replay data will be taken from any game save on the Perl Client.
* Asynchronous Play is **only** featured on games between two or more clients. 

### _Web Client Offline_

* This includes all web systems (iOS, Android, Chrome, Firefox, IE)
* This handles player vs. player on AJAX, and local games on the web client.

* There is **no** replay data available for Web Client offline.
* There is **no** asynchronous data available for Web Client offline.
* Game saves will **not** use "action save" system.

### _Web Client Online_

* This includes all web systems (iOS, Android, Chrome, Firefox, IE)
* This handles all instances where Web Client interacts with Perl Server.

* Replay data will be taken from any game save on the Perl Client.
* Asynchronous Play is **only** featured on games between two or more clients. 
* "Actions" from Perl server for both replays and asynchronous play are stored in local "Action Queue".
  * Progress will be slower than watching it on a normal client due to limitations.

## Conclusion

This concludes the server handling for basic server interaction between all the systems we have currently. This idea was created to use as little memory time stamp as possible, but still allow plenty of flexibility in the future for features we may add to the system. The most important thing to note is that this system can be very lightweight in comparison to many other systems mostly sue to the fact that the "tag" system was a great success.

I hope that the document here gives a lot of insight on the plan for the architecture. Any system similar or close bound to this will be certain to have a clear advantage of dealing with handling saves over all these different architectures. Feel free to edit or add any additions to the code base that may help this system become better

I thank everyone who took the time to look through and read this essay of Game Save Architecture. I hope it'll give enough information that will allow us to build the rest of the server system with relative ease.

**JakeSamiRulz (ctomni231) - Custom Wars Programming Team Lead**