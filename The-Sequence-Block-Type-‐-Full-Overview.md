# This block type significantly increases system requirements

The sequence block type is an advanced block that creates a group depending on same colour neighbours inside the hitbox file. Unlike the group type only one group will be active until this one is touched activating the next one and deactivating the previous one, unless a duration is specified in which case it will only activate the next one as the others will disable after the duration has passed.
# Colours
The mod provides four different colours that create a group if placed next to each other on the hitbox file. This is according to the [four colour theorem](https://en.wikipedia.org/wiki/Four_color_theorem) and allows for any combination of groups. If you however find an example that requires five you may report your findings to the nearest academy.
| Type            | Red | Green | Blue | Description                                                           |
| :-------------: | :-: | :---: | :--: |  :------------------------------------------------------------------: |    
| A               | 238 | 124   | 60   | BASIC version, groups with all neighbouring A type blocks             |
| A Ice           | 238 | 124   | 61   | ICE version, groups with all neighbouring A type blocks               |
| A Snow          | 238 | 124   | 62   | SNOW version, groups with all neighbouring A type blocks              |
| A Slope         | 238 | 124   | 65   | SLOPE version, groups with all neighbouring A type blocks             |
| B               | 60  | 124   | 238  | BASIC version, groups with all neighbouring B type blocks             |
| B Ice           | 61  | 124   | 238  | ICE version, groups with all neighbouring B type blocks               |
| B Snow          | 62  | 124   | 238  | SNOW version, groups with all neighbouring B type blocks              |
| B Slope         | 65  | 124   | 238  | SLOPE version, groups with all neighbouring B type blocks             |
| C               | 124 | 238   | 60   | BASIC version, groups with all neighbouring C type blocks             |
| C Ice           | 124 | 238   | 61   | ICE version, groups with all neighbouring C type blocks               |
| C Snow          | 124 | 238   | 62   | SNOW version, groups with all neighbouring C type blocks              |
| C Slope         | 124 | 238   | 65   | SLOPE version, groups with all neighbouring C type blocks             |
| D               | 60  | 238   | 124  | BASIC version, groups with all neighbouring D type blocks             |
| D Ice           | 61  | 238   | 124  | ICE version, groups with all neighbouring D type blocks               |
| D Snow          | 62  | 238   | 124  | SNOW version, groups with all neighbouring D type blocks              |
| D Slope         | 65  | 238   | 124  | SLOPE version, groups with all neighbouring D type blocks             |
| Reset           | 238 | 61    | 124  | Resets group 1* to be solid and all others to be non-solid, non solid |
| Reset Solid     | 238 | 64    | 124  | Resets group 1* to be solid and all others to be non-solid, solid     |

*The default group reset to is 1, but custom reset ids may be specified.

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
    <Sequence>
        <Multiplier>2</Multiplier>
    </Sequence>
</Blocks>
```
## Duration
To change how long the state is supposed to last define a `Duration` tag containing an integer or float number. It should be noted that the game only updates every 17ms and as such the duration is limited to a multiple of this value (you can still enter a non-multiple value, the duration will be rounded up to the next 17ms multiple). The default duration is 3 seconds.
### Making the state last 5 seconds with a `Duration` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Sequence>
        <Duration>5</Duration>
    </Sequence>
</Blocks>
```
## LeverSideDisable
Normally a lever works from all sides. To disable a side define a `LeverSideDisable` tag. This feature is limited to the solid lever type.
The tag contains a comma separated list of sides the lever is supposed to be disabled for. These sides are `Up`, `Down`, `Left`, and `Right`.
### Disabling the lever if touched from the bottom, left, and right with a `LeverSideDisable` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Sequence>
        <LeverSideDisable>Down, Left, Right</LeverSideDisable>
    </Sequence>
</Blocks>
```
## PlatformSideDisable
Normally a platform works from all sides. To disable a side define a `PlatformSideDisable` tag.
The tag contains a comma separated list of sides the platform is supposed to be disabled for. These sides are `Up`, `Down`, `Left`, and `Right`.
### Disabling the platform if touched from the bottom, left, and right with a `PlatformSideDisable` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Sequence>
        <PlatformSideDisable>Down, Left, Right</PlatformSideDisable>
    </Sequence>
</Blocks>
```
## DisableOnLeaving
Normally the only way to disable a platform is to touch the next one or have a specified duration pass, if however it is wanted that the platform disables itself if left regardless of the next platform being touched the tag `DisableOnLeaving` can be used. Does NOT work if a duration has been specified!
### Making a platform disable itself if left with a `DisableOnLeaving` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Sequence>
        <DisableOnLeaving />
    </Sequence>
</Blocks>
```
## DefaultActive
These block groups will be the default active ones on new game start. Reset blocks without any specific group ids will reset to these too.
The default if not specified is resetting to group 1.
### Settings default active groups to be 1 and 5 with a `DefaultActive` tag
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Sequence>
        <DefaultActive>1, 5</DefaultActive>
    </Sequence>
</Blocks>
```
# Rendering
As a normal prop does not interact with states custom rendering is required. The switch blocks mod provides its own way to render platforms and levers. 
## Platforms
### File Locations
`<YOUR_MAP>/switchBlocksMod/platforms/sequence`

`<YOUR_MAP>/switchBlocksMod/platforms/sequence/textures`

## Creating platforms
Platforms are created by making a file called `platforms1.xml`, the number in the filename responds to the screen the platforms are supposed to appear on. As such a file for platforms that were to appear on screen 8 should be called `platforms8.xml`. Inside this file are the single platforms defined. To define a platforms the information required are `Texture` and `Position`. The `Texture` has the name of an .xnb file inside the textures folder. The `Position` has the `X` and `Y` of where the platform is supposed to be rendered, both values can be floats and are not required to line up with the position of a lever inside the level's hitbox containing file. Should the position of the platform line up with a hitbox position it will be linked to the group, however as mentioned it is not required for the position of a platform to line up with the hitbox file position, in this case the platform will not know to what group it belongs, a `Link` tag is required containing hitbox position of a group block. The `Link` has the `X`, `Y` and `Screen` of where the platform is supposed to be linked to in hitbox coordinates (This is the screen position divided by 8). Optionally platforms may define the `Animation` and `AnimationOut` tags. If `Animation` has been defined but `AnimationOut` has not, `Animation` will be used for both. This tag can contain `Style` and `Curve` used for the platforms animation. Styles are `fade`, `top`, `bottom`, `left`, and `right`. By default the fade will be used fading the platform in and out. `top` has the platform grow to its full size from the top, `bottom` from the bottom, etc.
Curves are `none`, `linear`, `easeIn`, `easeOut`, `easeInOut` and `stepped`. `none` will always draw fully. By default the linear will be used. Please look up animation curves for more information, as they will not be described here.
Platforms by default render behind the player, to move them in front add the `IsForeground` tag.
### Creating a platform
```
<?xml version="1.0"?>
<Platforms xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Platform>
        <Texture>example_platform_texture</Texture>
        <Position>
            <X>300</X>
            <Y>180</Y>
        </Position>
        <Link>
            <Screen>9</Screen>
            <X>19</X>
            <Y>25</Y>
        </Link>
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
When the state switches the sound `sequenceFlip` is played. Requires a platform to be on the screen. (visible or not does not matter)

# Save
The groups, each with its own state, animation progress, and tick activated as well as whether a reset has been touched, are saved to have them persist across sessions. This file is created automatically and should not be included in your steam upload.
### File Location
`<YOUR_MAP>/switchBlocksMod/saves/save_sequence.sav`

# Seed
To have consistent groups across sessions a file is created containing hitbox position and the associated group number. While this file, like the save, is created automatically, it should be included in your steam upload. The file gets created in the [OnLevelStart] step. Modifying this file allows for various effects like setting multiple groups to use the same group number syncing them up despite not being neighbours or even of the same colour. However do not use the 0 as a group number as this is used internally as "is not part of a group". Despite its `.sav` file ending it can be opened like any text/`.xml` file. Position stored in a single integer. `X` and `Y` can never be a three digit number. `Screen` can never be a four digit number. As such the integers form is `0...00SSSXXYY`. While it might be awkward compared to using a more coherent representation like a Vector3, this is an optimization that significantly improves load times (~80% speedup).  Counting begins from 0. Unlike the cache_group the sequence you, the map maker, want the blocks to appear in does not appear out of thin air, you will need to modify this file and set group numbers manually. You should also make sure that the group numbers are sequential as, e.g. touching the group 8 will activate group 9 and deactivate group 7, should there be no group 9 and it only continues at group 10 you will be left without a way to activate it ending the sequence early, leaving the rest unreachable.
### File Location
The automatically created file is located inside: (assuming standart WS folder structure)

`<YOUR_MAP>/bin/switchBlocksMod/saves/seeds_sequence.sav`

as well as:

`<YOUR_MAP>/switchBlocksMod/saves/seeds_sequence.sav`

to include it with the upload.
### Example of the groups being created
Note that the groups are:
- On screen 20, X 4, Y 26 (200426)
- On screen 20, X 10, Y 26 (201026)
```
<?xml version="1.0" encoding="utf-8"?>
<SeedsSequence>
  <_seeds>
    <_seed>
      <_position>200426</_position>
      <_id>1</_id>
    </_seed>
    <_seed>
      <_position>201026</_position>
      <_id>2</_id>
    </_seed>
    <_seed>
  </_seeds>
</SeedsGroup>
```

# Resets
To limit which groups a lever is able to reset a file is created containing hitbox position and the group numbers the lever can reset. While this file, like the save, is created automatically, it should be included in your steam upload. The file gets created in the [OnLevelStart] step. It uses the same coordinate format as the seed. The `<_id>` lists all group ids this reset block can reset, however `0` once again is used to indicate that there is no restriction and all groups will be reset to the default 1 or groups specified in a `DefaultActive` tag. Adding more `<_id>X</_id>` (where X is the group id) limits the reset to those groups, therefore `<_id>8</_id>` would reset only group 8. In the list of resets the first `<_id>X</_id>` will be activated while all other following `<_id>X</_id>` will be disabled.
### Example for multiple ids
Note that the reset:
- On screen 20, X 04, Y 39 (200439) can reset groups with the id 1, 2, and 3. 1 will be activated while 2 and 3 will be deactivated
```
<ResetsSequence>
  <_resets>
    <_reset>
      <_position>200439</_position>
      <_id>1</_id>
      <_id>2</_id>
      <_id>3</_id>
    </_reset>
  </_resets>
</ResetsSequence>
```
### File Location
The automatically created file is located inside: (assuming standart WS folder structure)

`<YOUR_MAP>/bin/switchBlocksMod/saves/resets_sequence.sav`

as well as:

`<YOUR_MAP>/switchBlocksMod/saves/resets_sequence.sav`

to include it with the upload.
# Legacy files
Cache is the old legacy file that held group information, when the Mod moved away from using an XmlSerializer in favour of LINQ the files created changed name and structure, but remained more or less the same in terms of how information is conveyed, while the mod can handle these legacy files it is recommended to use the new system as it creates smaller files with an easier to read structure.