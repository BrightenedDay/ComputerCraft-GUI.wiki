To create a menu and start the gui.
```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

-- Start gui
gui.start()
```

The gui.start() function yields the code.
So in case you want to call other functions, you can use parallel.waitForAll()

Like this:
```lua
local gui = require("gui")

-- Create a menu
local myMenu = gui.createMenu()

function myFunction()
    print("Hello world!")
end

-- Start gui using parallel.waitForAll()
parallel.waitForAll(gui.start, myFunction)
```
But in most cases, you'll probably wont use it.