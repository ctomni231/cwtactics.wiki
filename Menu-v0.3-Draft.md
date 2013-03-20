The new menu shows an elegant way to show only information if needed on the screen. Anyway the system has some pitfalls. 


### Screen Size

The biggest pitfall is the screen size. Smaller devices are not able to place the menu in the screen while focussing it on the selected tile. The original series solves this by showing the menu in the upper right or left corner. To use that idea we doing this.

```
dw = device.width
if device.retina then dw /= 2

if dw < 480 then
  if pos in the right half of the screen then
    place menu on the left side
  else
    place menu on the right side
else 
  if pos in the bottom half of the screen then
    if pos in the right half of the screen then
      place menu bottom left in relation to the selected tile 
    else
      place menu bottom right in relation to the selected tile
  else
    if pos in the right half of the screen then
      place menu upper left in relation to the selected tile 
    else
      place menu upper right in relation to the selected tile
```

### Touch Devices

The new menu is fancy. Not fancy enough in my opinion, but it concentrates the information in a nice looking panel. At the moment the font size looking good so far for me. I tested it on some devices and desktop computers. Anyway the menu entries are small and this makes touching them on devices like iPad and iPod very difficult. Here is a solution idea from me and JSR.

```
"incoming drag event";
evType;

if state is MENU or SUB_MENU then
  if evType is DRAG_UP then
    decrease menu index ( amount in relation to the drag distance )
  else if evType is DRAG_DOWN then
    increase menu index ( amount in relation to the drag distance )
else ...
```

### Touch Devices - Smaller than Tablets
**_By: JakeSamiRulz_**
***

The hardest part of any design is to create an interface that'll cater to the smallest of devices. However, taking the extra step to cater to those very small devices will allow easier navigation for larger devices. So, this design amendment will focus directly on how to better use for smaller devices.

***
### **_Large Menu Boxes_**

This is very important to the design method. It doesn't matter if the menu takes up the entire screen. The bigger the menu option buttons are, the less chances that a mistake will be made when selecting an option.

![Big Menu Buttons](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/bigMenu_zpsc82a72da.png)

***
### **_Selection - Double Tap_**

Single Tap for select might sound good because actions can be reverted with undo. I completely disagree with this for this game. People want exact control behind the buttons they select. For menu options, I am fully behind a double tap method for selecting actions. Below is a revised data flow for menu selection.

![Menu Data Flow](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/menuDataFlow_zpsba28f6e8.png)

In order to make sure that users know exactly what they are selecting. I believe the first tap should activate a highlight. Up and down cursor arrows can also help out with selecting the correct actions. The click-and-drag functionality can still work underneath this system.

![Option Select](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/optionSelect_zpsa2a82f08.png)

***
### **_Top Bar Information_**

People need to see information where their hands won't be covering the screen. Therefore, all important information should always be at the top of the screen. This includes not only the gold and CO power statistics, but also includes the information for the unit statistics and terrain information as well. When the menu is open, putting this information on the top will allow it to be a lot easier to read for users.

![Information Bar](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/infoBar_zps8c383bf8.png)

***
### **_Final Deliberation_**

It comes down to these two simple rules when designing an interface for the users. 

  * Messages that need to be read should be located at the top of the screen. 
  * Objects that you need to interact with should be at the bottom of the screen. 

The less travelling your hand has to do, the better it is for visibility, and for actually reading the data on the screen. Mistakes are common on touch screen devices, so bigger buttons help negate that effect. Make menu options as clear to the user as possible so mistakes will be small. Especially for the smaller touch screen devices. Finally, data should always be visible to the eye, and the hand is most likely to come from the bottom, so always place information on the top to allow users to always be able to glance at it.

***

