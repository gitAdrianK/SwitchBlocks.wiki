## Description
These are common errors that can occur while playing with the mod.

### Nothing is showing up in-game
Try deleting the save file inside the mod folder.

### "Block Type" is not showing up in-game
Check for the xml of that block type to be correct.

### "Block Type" is not functioning while testing it
Certain block types have its function tied to their render, and since the render does not get registered as long as there is nothing to be rendered (both lever and platform), if you are testing the block with only having a color on the level.png try adding a rudimentary texture too. (Though the function of a block is mostly detached from their render)

### The game crashes with another mod enabled
First check the ModLoadLog and crashlog inside the Jump King folder and make sure it is not this mods fault.

XML: Crashes related to xml should only arise from incorrect xml file usage, e.g. putting letters inside fields expecting numbers.

Harmony: I don't know either man, I just went and stole the Harmony dll from one of phoenixs' mods, and now it works, but I've got no clue whats going on, I just go and blame that shits developed for .net45.

If all of those are correct and you are sure it is related to this mod make an issue detailing steps to recreate the problem and include both the ModLoadLog and crashlog.

