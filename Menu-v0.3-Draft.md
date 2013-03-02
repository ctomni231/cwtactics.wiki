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