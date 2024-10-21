## Notice
You should always look into the ModLoadLog.txt and crashlog.log first, you can find these files inside your JK installation folder.

## Description
These are common errors that can occur while playing with the mod.

### The game becomes laggy when a screen with switch blocks is entered
Apparently reloading (save, exit, enter) works, never had it happen to me so I can't figure out what's going wrong.

### Nothing is showing up in-game
(This was fixed and other bugs that cause this currently not known)

### What is showing up in-game is misplaced/broken
It seems that very large textures do not work correctly. try breaking up the texture into smaller ones.

### "Block Type" is not showing up in-game
Check for the xml of that block type to be correct.

### "Block Type" is not functioning while testing it
(This was fixed and other bugs that cause this currently not known)

### The game crashes with another mod enabled
First check the ModLoadLog and crashlog inside the Jump King folder and make sure it is not this mods fault.

XML: Crashes related to xml should only arise from incorrect xml file usage, e.g. putting letters inside fields expecting numbers.

Harmony: I don't know either man, I just went and stole the Harmony dll from one of phoenixs' mods, and now it works, but I've got no clue what's going on, I just go and blame that shits developed for .net4 5.

If all of those are correct and you are sure it is related to this mod make an issue detailing steps to recreate the problem and include both the ModLoadLog and crashlog.

