## Description
These are common errors that can occur while playing with the mod.

### Nothing is showing up in-game
Try deleting the save file inside the mod folder.

### "Block Type" is not showing up in-game
Check for the xml of that block type to be correct.

### "Block Type" is not functioning while testing it
Certain block types have its function tied to their render, and since the render does not get registered as long as there is nothing to be rendered (both lever and platform), if you are testing the block with only having a color on the level.png try adding a rudimentary texture too.

### The game crashes with another mod enabled
First check the ModLoadLog and crashlog inside the Jump King folder and make sure it is not this mods fault.

XML: Crashes related to xml should only arise from incorrect xml file usage, e.g. putting letters inside fields expecting numbers.

Harmony: This mod uses Harmony 1.2.0.1, as far as I know it any mod using another Harmony version (this should be the latest release that still supports .net4.5) has to either be loaded after this one or you should ask the other mod maker to update the Harmony version used in their mod.

If all of those are correct and you are sure it is related to this mod make an issue detailing steps to recreate the problem and include both the ModLoadLog and crashlog.

