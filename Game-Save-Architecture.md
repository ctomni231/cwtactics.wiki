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

_This save system saves all the game object locations at the current state in the map. The greatest feature about this type of save is that the size is always going to be small and manageable. Also, it does not take much work to create the save. It is the fastest way of storing a save file._

### _Turn Replay/"Action" Save System_

_This save system saves the starting position of all the objects, then saves all the changes made to the objects during the course of the game by turns. The features that this save system will allow is the addition of asynchronous game play, and the ability to view any save as a replay file. The weakness is that the save architecture will have to be built around this concept. Game saving and loading times will probably take a little bit longer as well._

The goal of this document is to try and make the Action Save System carry the entire structure. It will use the advantages the Object Save System provides to allow it to deal with fitting within tight spaces. Also, I will use the Object Save to increase the speed of the Action Save where possible. The goal is to try and keep as much functionality as possible between all the platforms.
 
## Random Access Memory - Where it all begins...

In order to understand the direction of the game save system, you have to target what all architectures have in common. This journey starts at the memory, but no memory is more important than Random Access Memory. Using this memory as a regulator, I decided to build the entire game save system from the ground up. RAM is used at the catalyst, the framework, that helped me mold this system architecture into the shape it has.

From this point on, we move away from introduction. I'll describe the save system part-by-part and describe how each system will use its memory to make the action system work.

_To be continued..._

