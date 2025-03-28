# Welcome to the SwitchBlocksMod wiki!

This wiki contains information for map makers on how to use this mod.

# Type Overviews

### The spring cleaning branch has been pushed to steam, once it has been a ~week or so I'll update the cache/seed/resets documentation as the look of the file has changed, but it's nothing you can't figure out if you need it. I'll also add that there is a v2 sand that solves some of the old problems like being pushed into solid blocks. But it's sand and you'll have to figure out it's oddities yourself.

### Group and Sequence block types increase the system requirements and load times significantly depending on amount of use.

## [Auto](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Auto-Block-Type-%E2%80%90-Full-Overview)
## [Basic](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Basic-Block-Type-%E2%80%90-Full-Overview)
## [Countdown](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Countdown-Block-Type-%E2%80%90-Full-Overview)
## [Group](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Group-Block-Type-%E2%80%90-Full-Overview)
## [Jump](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Jump-Block-Type-%E2%80%90-Full-Overview)
## [Sand](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Sand-Block-Type-%E2%80%90-Full-Overview)
## [Sequence](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Sequence-Block-Type-%E2%80%90-Full-Overview)

### Experimental
An experimental feature might not make it and will be removed as soon as someone reports a problem

## Animated platforms
Platforms become animated should you add this inside the `<Platform>` tag.
If you cant make sense of the tags you should be using it :), I'll write proper documentation when its no longer experimental.
`<ResetWithLever>` is only available for the countdown type, using it with other types will mess with them. `Frames` will overwrite `FPS`, its just like the vanilla prop.
```
<Sprites>
  <Cells>
    <X>2</X>
    <Y>2</Y>
   </Cells>
   <FPS>3</FPS>
   <Frames>
     <float>1.5</frames>
     <float>0.5</frames>
   </Frames>
   <RandomOffset>true</RandomOffset>
   <ResetWithLever>true</ResetWithLever>
</Sprites>
```

### [Deprecated] Content
[Animations](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Animations)
[Audio](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Audio)
[Block settings](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Block-Settings)
[Blocks](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Blocks)
[Errors](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Errors)
[File Structure](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/File-Structure)
[Levers](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Levers)
[Platforms](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Platforms)
[Saves](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Saves)
[Textures](https://github.com/gitAdrianK/SwitchBlocksMod/wiki/Textures)
