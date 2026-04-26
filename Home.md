# A lot has changed, the old things still work, but are considered legacy, please wait warmly while the documentation is being updated.
And I cant be moved to write documentation, so this will take some time. Idunno, just use the debug options I added, its not THAT difficult

Quick overview:

Folder structure is flatter: (the block type is now directly in the root). Textures is now a single root folder.

for sand it is now sands[screen].xml, root \<Sands> then \<Sand>. for conveyors its \<Conveyors> then \<Conveyor>.

switchBlocksMod <br/>
⊢ auto <br/>
⊢ ⊢ platforms[screen].xml  <br/>
⊢  ⊢ conveyors[screen].xml  <br/>
⊢ countdown <br/>
⊢ ⊢ platforms[screen].xml <br/>
⊢ ⊢ levers[screen].xml <br/>
⊢ sand <br/>
⊢ ⊢ sands[screen].xml <br/>
⊢ textures <br/>

boolean elements can now be self closing <Something /> to be true, as if a statement that something should be just that, or a fully written element <Something>true</Something>.

\<IsBackground /> places a lever/platform in the background, behind everything else.

Additionally some QoL options have been added to create the blocks.xml, reload the blocks.xml as well as reload all drawables (platforms, levers, sands, conveyors). This requires the map to be open in debug as well as the WS folder structure existing. That is the xnbs in a "bin" folder and the pngs in the parent folder. This is also where the created xmls will be written to.


***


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

### Conveyor Colours
| Type             | Red  | Green | Blue |                          |
| :--------------: | :--: | :---: | :--: | :----------------------: |
| Auto On          | 238  | 110   |   _  | Going left by default    |
| Auto Off         |   _  | 110   | 238  | Going right by default   |
| Basic On         | 238  | 120   |   _  | Going left by default    |
| Basic Off        |   _  | 120   | 238  | Going right by default   |
| Countdown On     | 238  | 130   |   _  | Going left by default    |
| Countdown Off    |   _  | 130   | 238  | Going right by default   |
| Jump On          | 238  | 170   |   _  | Going left by default    |
| Jump Off         |   _  | 170   | 238  | Going right by default   |

_ = a color from 1 to 30, 1 slowest, 30 fastest.
### Conveyor Platforms

Path: `YOUR MAP\switchBlocksMod\conveyors\basic` or `YOUR MAP\switchBlocksMod\conveyors\countdown`
Name same as other plaforms, `platform_.xml`, with _ being the screen.

```
<?xml version="1.0"?>
<Platforms xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Platform>
        <Background>example_background</Background>
        <Scrolling>example_scrolling</Scrolling>
        <Position>
            <X>432</X>
            <Y>104</Y>
        </Position>
        <StartState>on</StartState>
        <IsForeground />
        <Multiplier>3.5</Multiplier>
    </Platform>
</Platforms>
```
\<Multiplier> determines the scroll speed, not influenced by the multiplier set in the blocks.xml.
### Platform texture
The platform requires a background or foreground texture to be set, this texture determines the size used for the platforms scrolling animation. To convey information about the state the platform texture contains both the ON and OFF state in its texture. The texture does this by rendering the left half of the texture should the state be ON and the right half should the state be off. The scrolling texture should be at least as wide as the background/foreground and half as tall (as tall as one of the states). This texture will be looped and the left and right will be next to each other. 

# Still in the progress of rewriting the wiki, so heres the Threshold type colours
(If you've paid attention to the patter you know what they should be)

| Type                 | Red  | Green | Blue | Description                                                 |
| :------------------: | :--: | :---: | :--: |  :--------------------------------------------------------: |    
| On                   | 238  | 124   | 80   | BASIC version, solid when the state is ON                   |
| On Ice               | 238  | 124   | 81   | ICE version, solid when the state is ON                     |
| On Snow              | 238  | 124   | 82   | SNOW version, solid when the state is ON                    |
| On Water             | 238  | 124   | 83   | WATER version, functional when the state is ON              |
| On Sand              | 238  | 124   | 84   | SAND  version, functional when the state is ON              |
| On Slope             | 238  | 124   | 85   | SLOPE version, functional when the state is ON              |
| Off                  | 80   | 124   | 238  | BASIC version, solid when the state is OFF                  |
| Off Ice              | 81   | 124   | 238  | ICE version, solid when the state is OFF                    |
| Off Snow             | 82   | 124   | 238  | SNOW version, solid when the state is OFF                   |
| Off Water            | 83   | 124   | 238  | WATER version, functional when the state is OFF             |
| Off Sand             | 84   | 124   | 238  | SAND version, solid when the state is OFF                   |
| Off Slope            | 85   | 124   | 238  | SLOPE version, functional when the state is OFF             |
| Reset (Time only)    | 238  | 81    | 124  | Resets the amount of time that has passed                   |