To create a gui element, you need a menu.

You can create different gui elements like buttons and labels.
Here are the different gui elements you can make:

# Gui Elements

Labels
```lua
-- Create a label
local myLabel = gui.createLabel(menuId, visible[boolean], text[string], textColor[color], backgroundColor[color], Position x[number], Position Y[number])
```
---
Buttons
```lua
-- Create a button
local myButton = gui.createButton(menuId, text[string], backgroundColor[color], pressedBackgroundColor[color], function[functionId], hasBorder[boolean], Position x[number], Position Y[number])
-- functionId is explained in another page.
```

```lua
-- Create a button with custom text color (otherwise is default color [black])
local myButtonWithColor = gui.createButtonTxtCol(menuId, text[string], textColor[color], backgroundColor[color], pressedBackgroundColor[color], function[functionId], hasBorder[boolean], Position x[number], Position Y[number])
```
---
Panels
```lua
-- Create a panel
local myPanel = gui.createPanel(menuId, backgroundColor[color], Start Position x[number], Start Position Y[number], End Position x[number], End Position Y[number])
```

```lua
-- Create a panel from a position and expand it from the center
local myPanelFromCenter = gui.createPanelFromCenter(menuId, backgroundColor[color], Position x[number], Position Y[number], Left[number], Right[number], Up[number], Down[number])
```
---
Textbox
```lua
-- Create a textbox
local myTextbox = gui.createTextbox(menuId, Maximum length[number], backgroundColor[color], textColor[color], placeholderText[string], placeholderTextColor[color], hasBorder[boolean], Position x[number], Position Y[number])
```

# Menu Id

As you can see, every gui element requires a menu id, which is just this thing: (AKA the first return variable from .createMenu())
```lua
local myMenuId = gui.createMenu()
```
The gui element will appear in the specified menu.

# Here's the tutorial!

```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

local myLabel = gui.createLabel(myMenu, true, "I like water", colors.black, colors.blue, 2, 4)

-- Start gui
gui.start()
```
Also by using **-1** in the position (Both X and Y work).
You can have the gui element in the center of that positon, like this:
```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

-- Create label in the center of the screen.
local myLabelCenter = gui.createLabel(myMenu, true, "I like water", colors.black, colors.blue, -1, -1)

-- Create label in the center of X coordinate on the screen.
local myLabel1 = gui.createLabel(myMenu, true, "Up here!", colors.black, colors.blue, -1, 2)

-- Create label in the center of Y coordinate on the screen.
local myLabel2 = gui.createLabel(myMenu, true, "Over here!", colors.black, colors.blue, 2, -1)

-- Start gui
gui.start()
```

# Creating buttons that do something

Explained on this page:

[Creating buttons that do something](https://github.com/BrightenedDay/ComputerCraft-GUI/wiki/Creating-buttons-that-do-something)
