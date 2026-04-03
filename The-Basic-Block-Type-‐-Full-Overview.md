The basic block type is, as the name implies, the most basic type of switch block. They are not timed or have any function besides being either solid or not.

# Colours
| Type              | Red  | Green | Blue | Description                                                 |
| :---------------: | :--: | :---: | :--: |  :--------------------------------------------------------: |    
| On                | 238  | 124   | 20   | BASIC version, solid when the state is ON                   |
| On Ice            | 238  | 124   | 21   | ICE version, solid when the state is ON                     |
| On Snow           | 238  | 124   | 22   | SNOW version, solid when the state is ON                    |
| On Water          | 238  | 124   | 23   | WATER version, functional when the state is ON              |
| On Sand           | 238  | 124   | 24   | SAND version, solid when the state is ON                    |
| On Slope          | 238  | 124   | 25   | SLOPE version, functional when the state is ON              |
| Off               | 20   | 124   | 238  | BASIC version, solid when the state is OFF                  |
| Off Ice           | 21   | 124   | 238  | ICE version, solid when the state is OFF                    |
| Off Snow          | 22   | 124   | 238  | SNOW version, solid when the state is OFF                   |
| Off Water         | 23   | 124   | 238  | WATER version, functional when the state is OFF             |
| Off Sand          | 24   | 124   | 238  | SAND version, solid when the state is OFF                   |
| Off Slope         | 25   | 124   | 238  | SLOPE version, functional when the state is OFF             |
| Lever             | 238  | 21    | 124  | Switches the state from ON to OFF and vice versa, not solid |
| Lever On          | 238  | 22    | 124  | Switches the state from OFF to ON, not solid                |
| Lever Off         | 238  | 23    | 124  | Switches the state from ON to OFF, not solid                |
| Lever Solid       | 238  | 24    | 124  | Switches the state from ON to OFF and vice versa, solid     |
| Lever Solid On    | 238  | 25    | 124  | Switches the state from OFF to ON, solid                    |
| Lever Solid Off   | 238  | 26    | 124  | Switches the state from ON to OFF, solid                    |
| Wind Enable       | 238  | 27    | 124  | Enables the wind direction being changed by state*          |

*A single block is enough, only one wind enable block per type can be on the screen. Multiple blocks of different types will not work.

# Other colours
| Type              | Red  | Green | Blue | Description                                                 |
| :---------------: | :--: | :---: | :--: |  :--------------------------------------------------------: | 
| On Move Up        | 238  | 125   | 21   | MOVE UP version, functional when state is ON                |
| On Infinity Jump  | 238  | 125   | 22   | INFINITY JUMP version, functional when state is ON          |
| Off Move Up       | 21   | 125   | 238  | MOVE UP version, functional when state is OFF               |
| Off Infinity Jump | 22   | 125   | 238  | INFINITY JUMP version, functional when state is OFF         |

# Settings
## File Location
`<YOUR_MAP>/switchBlocksMod/blocks.xml`
## Multiplier
When the state switches, platforms rendered play their animation. To change the speed animations are played at define a `Multiplier` tag.
The multiplier can be any integer or float number, with values above 1 speeding up the animation and values below 1 slowing the animation down. The default multiplier is 1.
### Doubling the speed of animations with a `Multiplier` tag.
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Basic>
        <Multiplier>2</Multiplier>
    </Basic>
</Blocks>
```
## LeverSideDisable
Normally a lever works from all sides. To disable a side define a `LeverSideDisable` tag. This feature is limited to the solid lever type.
The tag contains a comma separated list of sides the lever is supposed to be disabled for. These sides are `Up`, `Down`, `Left`, and `Right`.
### Disabling the lever if touched from the bottom, left, and right with a `LeverSideDisable` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Basic>
        <LeverSideDisable>Down, Left, Right</LeverSideDisable>
    </Basic>
</Blocks>
```
## SaveCarriesOver
To make the save not reset when a new level play is started add `SaveCarriesOver`. This will cause state to be like the previous time the map was played.
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Basic>
        <SaveCarriesOver />
    </Basic>
</Blocks>
```

# Rendering
As a normal prop does not interact with states custom rendering is required. The switch blocks mod provides its own way to render platforms and levers. 
## Levers
### File Locations
`<YOUR_MAP>/switchBlocksMod/levers/basic`

`<YOUR_MAP>/switchBlocksMod/levers/basic/textures`
## Creating levers
Levers are created by making a file called `levers1.xml`, the number in the filename responds to the screen the levers are supposed to appear on. As such a file for levers that were to appear on screen 8 should be called `levers8.xml`. Inside this file are the single levers defined. To define a lever the information required are `Texture` and `Position`. The `Texture` has the name of an .xnb file inside the textures folder. The `Position` has the `X` and `Y` of where the lever is supposed to be rendered, both values can be floats and are not required to line up with the position of a lever inside the level's hitbox containing file.
### Creating a lever
```
<?xml version="1.0"?>
<Levers xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Lever>
        <Texture>example_lever_texture</Texture>
        <Position>
            <X>176</X>
            <Y>336</Y>
        </Position>
    </Lever>
</Levers>
```
### Lever texture
As mentioned, a normal prop does not interact with the state in an way. To convey information about the state the lever texture contains both the ON and OFF state in its texture. The texture does this by rendering the left half of the texture should the state be ON and the right half should the state be off.
## Platforms
### File Locations
`<YOUR_MAP>/switchBlocksMod/platforms/basic`

`<YOUR_MAP>/switchBlocksMod/platforms/basic/textures`

## Creating platforms
Platforms are created by making a file called `platforms1.xml`, the number in the filename responds to the screen the platforms are supposed to appear on. As such a file for platforms that were to appear on screen 8 should be called `platforms8.xml`. Inside this file are the single platforms defined. To define a platforms the information required are `Texture`, `Position`, and `StartState`. The `Texture` has the name of an .xnb file inside the textures folder. The `Position` has the `X` and `Y` of where the platform is supposed to be rendered, both values can be floats and are not required to line up with the position of a lever inside the level's hitbox containing file. The `StartState` is either `on`, `off` or `always`, this will ensure the platform renders should the state of the block type be equal to the start state (as the default state is "off" a platform that is visible would use "on", a little confusing, sorry 'bout that). Optionally platforms may define the `Animation` and `AnimationOut` tags. If `Animation` has been defined but `AnimationOut` has not, `Animation` will be used for both. These tags can contain `Style` and `Curve` used for the platforms animation. Styles are `fade`, `top`, `bottom`, `left`, and `right`. By default the fade will be used fading the platform in and out. `top` has the platform grow to its full size from the top, `bottom` from the bottom, etc.
Curves are `none`, `linear`, `easeIn`, `easeOut`, `easeInOut` and `stepped`. `none` will always draw fully. By default the linear will be used. Please look up animation curves for more information, as they will not be described here.
Platforms by default render behind the player, to move them in front add the `IsForeground` tag.
### Creating a platform
```
<?xml version="1.0"?>
<Platforms xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Platform>
        <Texture>example_platform_texture</Texture>
        <Position>
            <X>368</X>
            <Y>296</Y>
        </Position>
        <StartState>on</StartState>
        <Animation>
            <Style>bottom</Style>
            <Curve>easeInOut</Curve>
        </Animation>
        <AnimationOut>
            <Style>left</Style>
        </AnimationOut>
        <IsForeground />
    </Platform>
</Platforms>
```
### Platform texture
As mentioned, a normal prop does not interact with the state in any way. To convey information about the state the platform texture will only be rendered should its start state match the current state. It should be noted that the state of the blocks switches instantly and as such the animation "lags" behind. This should be considered when the animation is slowed down using the `Multiplier` setting, as slowing the animation down could lead to unpleasant gameplay.

### Animated platforms
Animated platforms follow the vanilla animated prop, the main difference is that tags are written using a capitalized first letter.
To change a platform from a static texture image to an animated one add the ´Sprites´ tag to the platform, once it is added the `Cells` tag is required and contains the info as to how the texture is to be split up making it the "frames" of the animation. `FPS` will be overwritten by `Frames`, just like vanilla props.

Different to he vanilla prop is the ability to reset the animation using `ResetWithLever`, which will, as the name implies, reset the animation to the first sprite should a lever be touched.
Animations will pause once the platform is no longer active, should that not be wanted one may add `IgnoreState`.
### Example of `Sprites` usage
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

# Audio
The block can convey information by playing a sound when a certain event occurs. It is optional to provide such an audio file.
### File Location
`<YOUR_MAP>/switchBlocksMod/audio`
### Audio played when the state switches
When the state switches the sound `basicFlip` is played. Requires a platform to be on the screen. (visible or not does not matter)

# Save
The state, whether a lever has been touched, and animation progress are saved to have them persist across sessions. This file is created automatically and should not be included in your steam upload.
### File Location
`<YOUR_MAP>/switchBlocksMod/saves/save_basic.sav`