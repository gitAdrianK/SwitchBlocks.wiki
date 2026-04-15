The auto block type is a timed gimmick. They automatically switch from solid to non-solid and vice versa when a certain amount of time has passed.

# Colours
| Type                 | Red  | Green | Blue | Description                                                 |
| :------------------: | :--: | :---: | :--: |  :--------------------------------------------------------: |    
| On                   | 238  | 124   | 10   | BASIC version, solid when the state is ON                   |
| On Ice               | 238  | 124   | 11   | ICE version, solid when the state is ON                     |
| On Snow              | 238  | 124   | 12   | SNOW version, solid when the state is ON                    |
| On Water             | 238  | 124   | 13   | WATER version, functional when the state is ON              |
| On Sand              | 238  | 124   | 14   | SAND  version, functional when the state is ON              |
| On Slope             | 238  | 124   | 15   | SLOPE version, functional when the state is ON              |
| Off                  | 10   | 124   | 238  | BASIC version, solid when the state is OFF                  |
| Off Ice              | 11   | 124   | 238  | ICE version, solid when the state is OFF                    |
| Off Snow             | 12   | 124   | 238  | SNOW version, solid when the state is OFF                   |
| Off Water            | 13   | 124   | 238  | WATER version, functional when the state is OFF             |
| Off Sand             | 14   | 124   | 238  | SAND version, solid when the state is OFF                   |
| Off Slope            | 15   | 124   | 238  | SLOPE version, functional when the state is OFF             |
| Reset (Time only)    | 238  | 11    | 124  | Resets the amount of time that has passed                   |
| Reset (Time + State) | 238  | 12    | 124  | Resets the amount of time that has passed, as well as state |
| Wind Enable          | 238  | 17    | 124  | Enables the wind direction being changed by state*          |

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
    <Auto>
        <Multiplier>2</Multiplier>
    </Auto>
</Blocks>
```
## Duration
To change how long the state is supposed to last define a `Duration` tag containing an integer or float number. Optionally a `DurationOff` tag can be defined, giving the off state its own duration. If `Duration` has been defined but `DurationOff` has not, `Duration` will be used for both. It should be noted that the game only updates every 17ms and as such the duration is limited to a multiple of this value (you can still enter a non-multiple value, the duration will be rounded up to the next 17ms multiple). The default duration is 3 seconds.
### Making the state last 5 seconds with a `Duration` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Auto>
        <Duration>5</Duration>
    </Auto>
</Blocks>
```
### Big Brians Syncing Wisdom
This guide will be based on using Audacity v3.4 or higher. Any sound editing software will work, but it's convenient if you can snap to beats.

1. Select music that has one solid tempo throughout.

2. Determine the exact tempo(bpm) of the song. (There are online tools that can help with this)

3. Create an empty audacity project. Under View -> Toolbars enable Time Signature and Snapping. Set the tempo to the song's bpm. Adjust the time signature if needed. Right click on the timeline and switch to "Beats and Measures".

4. Drag the song into Audacity. MAKE SURE YOU DO THIS ONLY AFTER STEP 3 BECAUSE AUDACITY IS STUPID.

5. Remove any dead space before the song. Then enable Snap, set it to 1/4 and make a cut at the end of the loop. To test if the loop is good, enable looping (L) and then set the looping region to be the entire song.

6. Determine the amount of switches you want to happen during the loop. For doing one switch per bar, simply take the number on the timeline at the end of the song AND SUBTRACT ONE.

Now we'll do some simple math. The values we need are the number of switches, and song length. As an example I'll go with 80 switches and a song of length 166.956 seconds.

1. Divide Song Length by the Amount of Switches. example: 166.956 / 80 = 2.08695

2. Divide by 0.017s and round to the closest integer. 2.08695 / 0.017 = 122.76176, so it rounds up to 123.

3. Multiply that number (example: 123) by 0.017s. example: 123 * 0.017 = 2.091

4. Set this value for the duration of auto blocks in blocks.xml

5. Multiply this value by Amount of Switches to get a target length. example: 2.091 * 80 = 167.28. This should be fairly close to the original song length.

6. Back in Audacity, use Effect -> Pitch and Tempo -> Change Speed and Pitch to set the song to the target length.

7. Export audio as a .wav

8. Add the song to the map. Make sure in values.xml restart is set to true. Use a Reset lever timed with a screen transition to start the sync.

[Try his map!](https://steamcommunity.com/sharedfiles/filedetails/?id=3260377126)
## Warn
To provide feedback and a warning of an incoming switch before it happens a warn sound can be played. The amount of times this sound is played as well as the duration between warnings can be modified using the `Count` and `Duration` tags placed inside a `Warn` Tag. The specified duration is the time between warnings, therefore should the duration be 1 second and the amount 4 times the warnings sounds will play the first time 5 seconds before the switch, and then 3 more times 1 second apart from each other so that the fourth warning will be played 1 second before the switch. The count is an integer number but the duration can be an integer or float. The default amount is 2 and the default duration is 1 second. Should it be wanted that the sound does not play for a certain state use `DisableOn` to disable the sound played when the state is on, and `DisableOff` for the off state.
### Changing the warning to occur once 1.5 seconds before the switch when the state is on
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Auto>
        <Warn>
            <Count>1</Count>
            <Duration>1.5</Duration>
            <DisableOff />
        </Warn>
    </Auto>
</Blocks>
```
## ForceStateSwitch
Under normal circumstances it is never wanted for the player to be inside a block as it turns solid, this creates problems for the game as behaviours do not work as intended. Should the player find themselves inside a solid block they will move with their current velocity until they reach a point where they are no longer in an invalid position. To prevent this the platforms will not switch to solid should a player currently occupy a position that would result in this problem. The switch will be delayed until the player has left and switching is safe to do, this behaviour however can be disabled. (This is NOT recommended and should only be considered if this is actively intended)
### Disabling the safe switching
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Auto>
        <ForceStateSwitch />
    </Auto>
</Blocks>
```
# Rendering
As a normal prop does not interact with states custom rendering is required. The switch blocks mod provides its own way to render platforms and levers. 
## Platforms
### File Locations
`<YOUR_MAP>/switchBlocksMod/platforms/auto`

`<YOUR_MAP>/switchBlocksMod/platforms/auto/textures`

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
When the state switches the sound `autoFlip` is played. The sound is played even when a player is inside a block and safe switching is delaying the actual switch. Requires a platform to be on the screen. (visible or not does not matter)

When a warning is supposed to occur the sound `autoWarn` is played. Requires a platform to be on the screen. (visible or not does not matter)

# Save
The state, whether a switch can occur safely, should a switch occur as soon as it is safe to do so, animation progress, the amount a warning has played, and the last tick a reset block has been touched are saved to have them persist across sessions. This file is created automatically and should not be included in your steam upload.
### File Location
`<YOUR_MAP>/switchBlocksMod/saves/save_auto.sav`