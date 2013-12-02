![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)
***
# Regression Test
**Author:**   
**JakeSamiRulz (ctomni231)**  
**Tapsi (BlackCat)**  
***

## DISCLAIMER: THIS SECTION IS UNDER CONSTRUCTION AT THE MOMENT. 

# Introduction

The regression tests serve as a way of making sure certain parts of the program work version to version. The point of these tests mostly serve programmers as a way to make sure the system isn't breaking the core features as we move from update to update. Because of this, the list is going to remain small, but it'll ensure that the game is functional as more and more updates are added.

I am going to separate the functionality into three parts. These parts are the framework, hardware, and game functionality. Each part will cover a different part of the system and lay out what should be working. Anything not listed here might be supported, but if not, will need an issue marked in order to be noticed and fixed.

For future reference, any features that you would like to see added to the system would either have to be marked down in an issue, reported to the mailing lists, or listed on the forums. Links to the forums and the mailing list can be found below.

[Custom Wars Tactics Mailing List](http://groups.google.com/group/cwtactics)
[Custom Wars Forums](http://forums.customwars.com/)

Thank you.

***
# Functionality Lists

Each version of the program starting from 0.3.5 and moving into the future will adhere to these lists. (Older versions 0.3.1 are available, but are not guaranteed to work on the systems listed below.) 

### Version Number

As new items are added to the list, there will be a version number appended to the bullet point showing when that functionality will be guaranteed. As long as the version of the game you are running is greater than the version number, the function listed should work.

### Working On... (In Italics)

This is a "just in case" clause for programmers. Any functionality on this list that isn't working as intended will be written in _**bold italics**_. It basically means 2 things...

* The programmers are aware that this item in the list isn't working.
* It only applies to the most current version of the program. 

## How to Use - Users/Modifiers

For any users, this page acts as a contract that shows you exactly what should be working. If by any case something listed inside this contract is not working as expected, please let us know and we'll get to it immediately. (Please do not write a report if the item in the list is written in _**bold italics**_.)

The two best ways to do this is...

* Writing an issue in Github
* [Writing a Report](http://groups.google.com/group/cwtactics)
* [Using the Forums](http://forums.customwars.com/)

## How to Use - Programmers

For us programmers, we must strive really hard to make sure each bullet point is working on this list. If any item is in italics, automatically push it up to the highest priority for fixing. Keeping this contract current and up-to-date will dramatically reduce issues and bug reports.

If by any reason the functionality can't be met, please remove it from the list or append a higher version number to it to show when it will be available. (Probably always a better idea to take it completely off the list to prevent confusion for the users).

## Framework Functionality

This section lists out the current platforms this program will be striving to run in. Custom Wars Tactics is primarily a web based endeavor so at the beginning, expect to see only the web based technologies here. In the future, it'll expand to the desktop with more functionality that will also be listed here. 

* (0.3.5) **Google Chrome** - Web Client - Soft Game Start: Game starts up and is functional
  * (0.3.5) **Windows**
  * (0.3.5) **Linux**
  * (0.3.5) **Android**
  * (0.3.5) **iOS**

* (0.3.5) **Mozilla Firefox** - Web Client - Soft Game Start: Game starts up and is functional
  * (0.3.5) **Windows**
  * (0.3.5) **Linux**
  * (0.3.5) **Android**

* (0.3.5) **Safari** - Web Client - Soft Game Start: Game starts up and is functional
  * (0.3.5) **Windows**
  * (0.3.5) **Macintosh**
  * (0.3.5) **iOS**

* (0.3.5) **Internet Explorer 10+** - Web Client - Soft Game Start: Game starts up and is functional
  * (0.3.5) **Windows**

## Hardware Functionality

* (0.3.5) Touch Gestures
  * (0.3.5) **Windows**
  * (0.3.5) **iOS**
  * (0.3.5) **Android**

* (0.3.5) Keyboard Controls
  * (0.3.5) **Google Chrome**
  * (0.3.5) **Mozilla Firefox**
  * (0.3.5) **Safari**
  * (0.3.5) **Internet Explorer**

* (0.3.5) Mouse Controls
  * (0.3.5) **Google Chrome**
  * (0.3.5) **Mozilla Firefox**
  * (0.3.5) **Safari**
  * (0.3.5) **Internet Explorer**

* (0.3.5) Game Pad Controls
  * (0.3.5) **Google Chrome**

## Game Functionality

There is actually a huge running list of the game functionality located on the following page.

[Logic Breakdown](https://github.com/ctomni231/cwtactics/wiki/Game-Features)

For clarity, this page will compliment the other page and list the features planned for each version. Of all the sections, this one is most likely to get abrupt changes. Features here are subject to change depending on our ability to address bugs and features.

* (0.3.5) Advance Wars Game Play Unit Action Functionality
  * (0.3.5) Wait
  * (0.3.5) Capture
  * (0.3.5) Attack
  * (0.3.5) Move
  * (0.3.5) Load
  * (0.3.5) Unload
  * (0.3.5) Launch - ACAR - Aircraft Carrier = Unloads a unit with full movement
  * (0.3.5) Repair - APCR = Refills all ammo and supplies
  * (0.3.5) Repair - BKBT - Black Boat = Heals 1 HP, refills ammo and supplies
  * (0.3.5) Dive/Hide
  * (0.3.5) Surface/Un-hide
  * (0.4) Load CO
  * (0.4) Build = Make Temporary Buildings

_This section is going to include the game functionality in terms of the menu and the actions that should be available. It is under construction._
