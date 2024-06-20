### Description
Certain blocks have a duration modifier that can be modified, certain blocks have a solid lever that can have its sides turned off. This is done via a blocks.xml file.

### Location
This file is located in the switchBlocksMod folder with the name `blocks.xml`

### File structure
The file may begin with an xml header, but it is not needed. The `Blocks` tag however has to be the last element in the xml file.

You may then add any of the available block types as tag.

All block types can have the `Multiplier` tag that modifies the speed the animation associated with that type of block are played. The default multiplier is 1.0 making the animation take half a second to complete.

The block types:
- `Auto`
- `Countdown`

are blocks associated with a timed gimmick, these can additionally have the tag `Duration`.
The `Duration` tag contains a float number. I am not preventing you from hurting yourself, so please insert a sensible number. Because the game takes 17ms per frame, realtime durations will be exactly 2% larger than the values you set. However a small error does accumulate after a long time, be it because of general imprecision or float point numbers in PCs not being perfect. Keep this in mind if you want to sync anything.

The block types:
- `Basic`
- `Countdown`
- `Sand`

are blocks associated with a lever controlled gimmick, these can additionally have the tag `LeverSideDisable`.
The `LeverSideDisable` tag contains a comma separated list of directions you want to disable the lever from. This feature only works with solid levers, non-solid levers cannot have their side disabled.

The sides are:
- `Up`
- `Down`
- `Left`
- `Right`

### Example
An example file may look like this:
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Auto>
        <Duration>10</Duration>
        <Multiplier>2</Multiplier>
    </Auto>
    <Basic>
        <Multiplier>0.5</Multiplier>
        <LeverSideDisable>Down, Right</LeverSideDisable>
    </Basic>
    <Countdown>
        <Duration>5</Duration>
    </Countdown>
</Blocks>

```
This would set the duration of the auto block to 10 seconds and the countdown block to 5 seconds.

The animation speed multiplier of the auto block to 2 (animation takes 0.25 seconds to complete), and the basic block multiplier to 0.5. (animation takes 1 second to complete)

Disable the solid lever of the basic block from working if approached from down or right.

### Be aware of
- The game may crash if a tag is used incorrectly 
- If the duration is not specified the default duration will be three seconds
- While in code just deltaTime is added and one would assume the animations take one second to complete, deltaTime in Jump King is twice as large.