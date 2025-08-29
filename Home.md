# Welcome to the SwitchBlocksMod wiki!

This wiki contains information for map makers on how to use this mod.

# Type Overviews

### Group and Sequence block types increase the system requirements and load times significantly depending on amount of use.

## [Auto](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Auto-Block-Type-%E2%80%90-Full-Overview)
## [Basic](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Basic-Block-Type-%E2%80%90-Full-Overview)
## [Countdown](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Countdown-Block-Type-%E2%80%90-Full-Overview)
## [Group](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Group-Block-Type-%E2%80%90-Full-Overview)
## [Jump](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Jump-Block-Type-%E2%80%90-Full-Overview)
## [Sand](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Sand-Block-Type-%E2%80%90-Full-Overview)
## [Sequence](https://github.com/gitAdrianK/SwitchBlocks/wiki/The-Sequence-Block-Type-%E2%80%90-Full-Overview)

## Experimental
An experimental feature might not make it and may be removed.
Should the feature be used without hitches it will be added to the documentation. 

### Start state always
To ignore state and instead always draw.
```
<StartState>always</StartState>
```
btw, case is ignored for enum values, so "always" and "Always" work the same.

### Animated platforms
Platforms become animated should you add this inside the `<Platform>` tag.
If you cant make sense of the tags you should be using it :), I'll write proper documentation when its no longer experimental.
`Frames` will overwrite `FPS`, its just like the vanilla prop. `ResetWithLever` for the animation to reset when a lever is activated. `ÌgnoreState` for the animation to not pause should the platform be off
```
<Sprites>
  <Cells>
    <X>2</X>
    <Y>2</Y>
   </Cells>
   <FPS>3</FPS>
   <Frames>
     <float>1.5</float>
     <float>0.5</float>
   </Frames>
   <RandomOffset>true</RandomOffset>
   <ResetWithLever>true</ResetWithLever>
   <IgnoreState>true</IgnoreState>
</Sprites>
```
