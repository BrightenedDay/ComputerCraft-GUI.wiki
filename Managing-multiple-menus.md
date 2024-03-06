This gui script supports multiple menus with different gui elements in each.

This is how create you create multiple menus:
```lua
local gui = require("gui")

-- Create first menu
local myMenu1 = gui.createMenu()

-- Create second menu
local myMenu2 = gui.createMenu()

-- Start gui
gui.start()
```
Simple right?

Now to switch to the other menu, you use gui.switch(menu id goes here).
```lua
-- Create first menu
local myMenu1 = gui.createMenu()

-- Create second menu
local myMenu2 = gui.createMenu()

gui.switch(myMenu2)
```

You get menu id from taking the return value from the createMenu() function.
Like this:
```lua
local myMenu1 = gui.createMenu()
```
This is only the id, if you want the menu table, you need to use includeObj(true)
```lua
-- Make returns include the obj as well
gui.includeObj(true)

local myMenuId, myMenuObj = gui.createMenu()
```