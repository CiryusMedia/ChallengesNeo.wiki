This plugin supports custom interface textures through [custom model data](https://minecraft.wiki/w/Data_component_format#custom_model_data). For a template/vanilla version of this pack, see [CiryusMedia/ChallengesNeoResourepack](https://github.com/CiryusMedia/ChallengesNeoResourcePack)

**Not every cool desinged inventory will work, as every line filler item uses the same texture to fill each row!**

# UIs ready for custom models

## General

### Default filler item _(unused)_

Description: `Used to fill unused slots of a ui with items. This item could e.g. be invisible, to allow for a seemless interface.`

Item: `Gray stained glass pane`

Custom model data: `1`

### Default line filler item _(unused)_

Description: `Used to fill a line of 9 items with the same color of the ui border, to allow for a seemless interface. It is placed in the first slot of each row.`

Item: `Gray stained glass pane`

Custom model data: `3`

### Exit item

Description: `Used to go back in a ui menu or close it entirely`

Item: `Barrier`

Custom model data: `1`

## Challenge UIs

### Filler item

Description: `Used to fill unused slots of a ui with items. This item could e.g. be invisible, to allow for a seemless interface.`

Item: `Red stained glass pane`

Custom model data: `1`

### Line filler item

Description: `Used to fill a line of 9 items with the same color of the ui border, to allow for a seemless interface. It is placed in the first slot of each row.`

Item: `Red stained glass pane`

Custom model data: `3`

### Random challenges item

Description: `Used to go back in a ui menu or close it entirely`

Item: `Light weighted pressure plate`

Custom model data: `None (yet)` will be `1`

## Timer UIs

### Filler item

Description: `Used to fill unused slots of a ui with items. This item could e.g. be invisible, to allow for a seemless interface.`

Item: `Yellow stained glass pane`

Custom model data: `1`

### Line filler item

Description: `Used to fill a line of 9 items with the same color of the ui border, to allow for a seemless interface. It is placed in the first slot of each row.`

Item: `Yellow stained glass pane`

Custom model data: `3`

### Check time item _(unused)_

Description: `Hovering over this item lets you check what the timer's current time ist`

Item: `Clock`

Custom model data: `none`

### Color inventory item

Description: `Opens the color-changing inventory when clicked (executes /timer color)`

Item: `Lime wool`

Custom model data: `1`

### Start timer item

Description: `Starts the timer when clicked (executes /timer resume)`

Item: `Emerald`

Custom model data: `1`

### Stop timer item

Description: `Stops the timer when clicked (executes /timer pause)`

Item: `Redstone`

Custom model data: `1`

### Reset timer item

Description: `Resets the timer to 0 (executes /timer reset)`

Item: `Tnt`

Custom model data: `1`

### Timer visible item

Description: `Shows that the timer is visible when running. Sets the timer to invisible when running if clicked (executes /timer display running)`

Item: `Lime dye`

Custom model data: `1`

### Timer invisible item

Description: `Shows that the timer is invisible when running. Sets the timer to visible when running if clicked (executes /timer display running)`

Item: `Gray dye`

Custom model data: `1`

### Timer color items

Description: `The items that, when clicked, change the color to their associated chatcolor for when the timer is running or paused. See the color doc for further information which color is associated with which wool block`

Items: `Wool blocks:`

```
- Black

- Blue

- Green

- Cyan

- Red

- Purple

- Yellow

- Light gray

- Gray

- Lime

- Magenta

- White
```

Custom model data: `none` will be `1` for every item