these docs are constantly under construction! if you have something you feel should be added, dont hesitate to open a feature request on github :3 (just the bug tracker)

# Lua Changes
- `require`, `load`, `loadfile`, and `dofile` have all been disabled
- A new function `loadLib` has been added: it takes 1 parameter (path name relative to the m3we scripts folder, ex: "testScript.lua") and returns the object that the lua file returns
- `print` prints to the Minecraft chat (this shows the message only to yourself, not everyone else)
- A new function `explore` has been added: it takes 1 parameter (any object), and displays all the properties of that object in chat

# Datastore API
The Datastore API is super simple: it's an empty table that can be read from or written to by any script. It is global and per-world, and there is a limitation: it can only contain strings, numbers, booleans, and other tables, and the keys can only be strings or numbers. (Also any references to the table will be lost when putting a table into the Datastore - just be careful of that)

If you would like to edit the Datastore table outside of Minecraft, look inside your save (.minecraft/saves/your save/m3we_datastore.dat). it'll be an nbt file :3

### How to use:
Just use it like a regular Lua table lol

Out of courtesy to other m3we creators, consider creating a table inside the Datastore table to manage all your resources in, to avoid conflicts. A good name for this table is your Minecraft username :3 

ex:
```
Datastore.kyfex_uwu = {}
Datastore.kyfex_uwu.globalValue = "owo"
```

# Property API
The Property API is a simple way to manage blockstates. It only has 2 functions: Properties.get and Properties.set and they each do what you would expect.

### How to use:
- Properties.get(state, nameOfProperty)  
EX: `Properties.get(state, "facing")`

Returns the state's value of the property specified or nil, if no property is found.

- Properties.set({world, pos, state}, nameOfProperty, value)  
EX: `Properties.set({world, pos, state}, "facing", "north")`

Sets the property specified on a block to the value specified. Pass in a table: {the world this block is in, the position of this block, and the current state of this block}, the name of the property you want to change, and the value you want to change it to. This returns nil. (This function needs a change, it should return a boolean and you shouldn't have to give it the state. Expect this function changing sometime in the future)

# Create API
The Create API is your go-to whenever you need to create a new Minecraft object. Each of these methods creates and returns a different object with the specified properties.

### How to use:
- Create.itemStack({properties})  
EX: `Create.itemStack({ item="diamond", count=10 })`

Creates a new ItemStack with the item and count specified. Count is optional, and defaults to 1.

- Create.blockPos(x, y, z)  
EX: `Create.blockPos(100,50,70)`

Creates a block position (useful if you want to add a block to the world.)

- Create.blockState(blockStateData)  
EX: `Create.blockState({block="oak_log", properties={ axis="x" }})`

Creates a block state (useful if you want to add a block to the world.)

# Registry API
The Registry API registers things that need to be used on both the client and the server.

### How to use:

- Registry.registerGui(guiName, guiBehavior)  
EX: `Registry.registerGui("test-gui",{properties})`

Registers a GUI to be used later. The guiBehavior parameter is a table, with the following properties:
 - "register" - a table with the following properties:
    - "slots" - how many slots this custom GUI has
    - "hasPlayerInventory" - whether or not this GUI renders the player's inventory. If you use `Gui.playerInventory(x,y)` then this should be set to true. A boolean
 - "onClient" - a function that takes 1 parameter: the GUI object. This function is in charge of rendering the GUI on the client, and runs every frame. It should be written as follows:
```lua
onClient = function(gui)
  Gui.registerContext(gui)

  (code goes here)

end
```
 - "onServer" - a function that takes 1 parameter: the GUI object. This function is in charge of handling things on the server side, and only runs whenever the GUI gets updated. (when an item is moved or a button is pressed) It should be written as follows:
```lua
onServer = function(gui)
  Gui.registerContext(gui)

  (code goes here)

end
```
 - "onClose" - a function that takes 2 parameters: this GUI object and the player who is closing the inventory. This function runs when the GUI is closed. It should be written as follows:
```lua
onClose = function(gui, player)
  Gui.registerContext(gui)

  (code goes here)

end
```
If onClient, onServer, or onClose are not defined, nothing bad will happen. Just make sure there is a register value with a slots property, even if the value of slots is 0. (actually i have no idea what im saying brb gotta check what happens here)

- Registry.getGui(guiName)  
EX: `Registry.getGui("test-gui")`

Returns the GUI of the specified name, or nil if there isn't one. I don't actually think this function has a use case

# GUI API

The GUI API is the API that manages everything about GUIs: client-side, server-side, rendering, the whole thing.

### How to use

- Gui.registerContext(gui)  
EX: `Gui.registerContext(gui)`

This function should be run at the beginning of any GUI behavior defined in `Registry.registerGui` with the `gui` parameter. See `Registry.registerGui` for specifics

- Gui.openGui(player, guiName, {state, world, pos})  
EX: `Gui.openGui(player, "test-gui", {state, world, pos})`

Opens the specified GUI for the specified player by the specified block. State actually does nothing but i didnt change it yet so still pass in a state

- Gui.setBounds(width, height)  
EX: `Gui.setBounds(176, 216)`

Sets the width and height of this GUI.

- Gui.rect(x, y, width, height)  
EX: `Gui.rect(0, 0, 176, 126)`

Draws a GUI rectangle with the specified properties.

- Gui.slot(x, y, slotIndex)  
EX: `Gui.slot(20, 20, 0)`

Draws the GUI slot with the specified index at the specified position. Starts at 0 (tell me if i should change this)

- Gui.text(textToDraw, x, y)  
EX: `Gui.text("Test GUI", 8, 6)`

Draws the specified text at the specified position.

- Gui.playerInventory(x, y)
EX: `Gui.playerInventory(0, 118)`

Draws the player's inventory at the specified position.

- Gui.getSlot(slotIndex, slotType)  
EX: `Gui.getSlot(0, "inventory")` or `Gui.getSlot(5, "player")`

Gets the specified slot from either the GUI slots or the player slots.

- Gui.doInWorld(toDo)  
EX: `Gui.doInWorld(function(world, pos) ... end)`

Executes the function in the specified world at the specified position.