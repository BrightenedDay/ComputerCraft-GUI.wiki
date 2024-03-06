To create buttons that do things, you have to first make your function.
```lua
-- Turns off computer
function turnOff()
    os.shutdown()
end
```
Now you need to register it to the gui.
You can do this by using gui.func(functionId[string], function)
```lua
-- Turns off computer
function turnOff()
    os.shutdown()
end

-- register it to the gui
gui.func("customIdHere", turnOff)
```
Done!

The **customIdHere** thing can be anything you want, just remember to put " " on it to make it a string.

Just remember that the functionId (**"customIdHere"**) has to be the same on the button for it to work. Or else it will give an error.

Now we use the **customIdHere** to indicate we want to call this function.
```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

-- Create a button
local myButton = gui.createButton(menuId, "Turn off computer", colors.lime, colors.green, "customIdHere", 2, 2)

-- Turns off computer
function turnOff()
    os.shutdown()
end

-- register it to the gui
gui.func("customIdHere", turnOff)

-- Start gui
gui.start()
```
---

You can also register the function first before making the button, if you want.

```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

-- Turns off computer
function turnOff()
    os.shutdown()
end

-- register it to the gui
gui.func("customIdHere", turnOff)

-- Create a button
local myButton = gui.createButton(menuId, "Turn off computer", colors.lime, colors.green, "customIdHere", 2, 2)

-- Start gui
gui.start()
```
But i prefer the first one. (:
