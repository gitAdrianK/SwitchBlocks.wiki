The countdown block type is a timed gimmick. They automatically switch from solid to non-solid and vice versa when a certain amount of time has passed. However unlike the auto type block this timer is not constantly going, it only begins after a lever has been touched, starting from when it has been left.

# Colours
| Type             | Red  | Green | Blue | Description                                              |
| :--------------: | :--: | :---: | :--: |  :-----------------------------------------------------: |    
| On               | 238  | 124   | 30   | BASIC version, solid when the state is ON                |
| On Ice           | 238  | 124   | 31   | ICE version, solid when the state is ON                  |
| On Snow          | 238  | 124   | 32   | SNOW version, solid when the state is ON                 |
| On Water         | 238  | 124   | 33   | WATER version, functional when the state is ON           |
| On Sand          | 238  | 124   | 34   | SAND version, solid when the state is ON                 |
| On Slope         | 238  | 124   | 35   | SLOPE version, functional when the state is ON           |
| Off              | 30   | 124   | 238  | BASIC version, solid when the state is OFF               |
| Off Ice          | 31   | 124   | 238  | ICE version, solid when the state is OFF                 |
| Off Snow         | 32   | 124   | 238  | SNOW version, solid when the state is OFF                |
| Off Water        | 33   | 124   | 238  | WATER version, functional when the state is OFF          |
| Off Sand         | 34   | 124   | 238  | SAND version, solid when the state is OFF                |
| Off Slope        | 35   | 124   | 238  | SLOPE version, functional when the state is OFF          |
| Lever            | 238  | 31    | 124  | Switches the state from OFF to ON, not solid             |
| Single Use       | 238  | 32    | 124  | Single use lever, the time will start immediately        |
| Lever Solid      | 238  | 34    | 124  | Switches the state from OFF to ON, solid                 |
| Single Use Solid | 238  | 35    | 124  | Single use lever, the time will start immediately, solid | 
| Wind Enable      | 238  | 37    | 124  | Enables the wind direction being changed by state*       |

*A single block is enough, only one wind enable block per type can be on the screen. Multiple blocks of different types will not work.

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
    <Countdown>
        <Multiplier>2</Multiplier>
    </Countdown>
</Blocks>
```
## Duration
To change how long the state is supposed to last define a `Duration` tag containing an integer or float number. It should be noted that the game only updates every 17ms and as such the duration is limited to a multiple of this value (you can still enter a non-multiple value, the duration will be rounded up to the next 17ms multiple). The default duration is 3 seconds.
### Making the state last 5 seconds with a `Duration` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Countdown>
        <Duration>5</Duration>
    </Countdown>
</Blocks>
```
## Warn
To provide feedback and a warning of an incoming switch before it happens a warn sound can be played. The amount of times this sound is played as well as the duration between warnings can be modified using the `Count` and `Duration` tags placed inside a `Warn` tag. The specified duration is the time between warnings, therefore should the duration be 1 second and the amount 4 times the warnings sounds will play the first time 5 seconds before the switch, and then 3 more times 1 second apart from each other so that the fourth warning will be played 1 second before the switch. The count is an integer number but the duration can be an integer or float. The default amount is 2 and the default duration is 1 second.
### Changing the warning to occur once 1.5 seconds before the switch
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Countdown>
        <Warn>
            <Count>1</Count>
            <Duration>1.5</Duration>
        </Warn>
    </Countdown>
</Blocks>
```
## ForceStateSwitch
Under normal circumstances it is never wanted for the player to be inside a block as it turns solid, this creates problems for the game as behaviours do not work as intended. Should the player find themselves inside a solid block they will move with their current velocity until they reach a point where they are no longer in an invalid position. To prevent this the platforms will not switch to solid should a player currently occupy a position that would result in this problem. The switch will be delayed until the player has left and switching is safe to do, this behaviour however can be disabled. (This is NOT recommended and should only be considered if this is actively intended)
### Disabling the safe switching
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Countdown>
        <ForceStateSwitch />
    </Countdown>
</Blocks>
```
## SingleUseReset
To change single use levers to be able to be used more than once add the `SingleUseReset` tag. This will effectively turn them into normal levers but with one important difference, the timer will not wait until the player has left the lever block, it will start from the moment touched and only when the timer has passed a new one can be started.
### Turning single use levers into multi use
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Countdown>
        <SingleUseReset />
    </Countdown>
</Blocks>
```
# Rendering
As a normal prop does not interact with states custom rendering is required. The switch blocks mod provides its own way to render platforms and levers.
## Levers
### File Locations
`<YOUR_MAP>/switchBlocksMod/levers/countdown`

`<YOUR_MAP>/switchBlocksMod/levers/countdown/textures`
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
`<YOUR_MAP>/switchBlocksMod/platforms/countdown`

`<YOUR_MAP>/switchBlocksMod/platforms/countdown/textures`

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
When the state switches the sound `countdownFlip` is played. The sound is played when the actual switch happens and can be delayed should a player be inside the block at the start of the countdown running out. Requires a platform to be on the screen. (visible or not does not matter)

When a warning is supposed to occur the sound `countdownWarn` is played. Requires a platform to be on the screen. (visible or not does not matter)

# Save
The state, whether a lever has been touched, whether a switch can occur safely, should a switch occur as soon as it is safe to do so, animation progress, the amount a warning has played, and the last tick a lever block has been touched are saved to have them persist across sessions. This file is created automatically and should not be included in your steam upload.
### File Location
`<YOUR_MAP>/switchBlocksMod/saves/save_countdown.sav`

# Seed
Single use levers use a group id system. To have consistent ids across sessions a file is created containing hitbox position and the associated id. While this file, like the save, is created automatically, it should be included in your steam upload. The file gets created in the [OnLevelStart] step. Modifying this file allows for various effects like setting multiple groups of single use blocks to use the same id syncing them up, making them share their "single-useness". However do not use the 0 as an id as this is used internally as "is not part of a group". Despite its `.sav` file ending it can be opened like any text/`.xml` file. Position is stored in a single integer. `X` and `Y` can never be a three digit number. `Screen` can never be a four digit number. As such the integers form is `0...00SSSXXYY`. While it might be awkward compared to using a more coherent representation like a Vector3, this is an optimization that significantly improves load times (~80% speedup).
### File Location
`<YOUR_MAP>/switchBlocksMod/saves/seeds_group.sav`
### Example of the groups being created
Note that the groups are:
- On screen 16, X 42, Y 13 (164213)
- On screen 16, X 48, Y 13 (164813)
```
<?xml version="1.0" encoding="utf-8"?>
<SeedsCountdown>
  <_seeds>
    <_seed>
      <_position>164213</_position>
      <_id>1</_id>
    </_seed>
    <_seed>
      <_position>164813</_position>
      <_id>2</_id>
    </_seed>
  </_seeds>
</SeedsCountdown>
```
