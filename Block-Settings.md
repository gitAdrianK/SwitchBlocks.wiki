
### Description
Blocks can be customized on what color they use on the level.png. This is done via a blocks.xml file.

### Location
This file is located in the switchBlocksMod folder with the name `blocks.xml`

### File structure
The file may begin with an xml header, but it is not needed. The `Blocks` tag however has to be the last element in the xml file.

You may then add any of the following tags to create a section for that type of block.
- `Auto`
- `Basic`
- `Countdown`
- `Jump`
- `Sand`

Please be aware that not all types have the same blocks available.

Following that is a tag telling us what block of that type is being defined.

And finally the tags `R`, `G`, and `B` represent the color-code.

### Auto
Available tags are:
- `On` - The "On" Platform
- `Off` - The "Off" Platform
- `Duration` - How long a state is maintained for before switching

### Basic
Available tags are:
- `On` - The "On" Platform
- `Off` - The "Off" Platform
- `Lever` - A non-solid lever that can switch the state both ways
- `LeverOn` - A non-solid lever that can switch the state exclusively on
- `LeverOff` - A non-solid lever that can switch the state exclusively off
- `LeverSolid` - A solid lever that can switch the state both ways
- `LeverSolidOn` - A solid lever that can switch the state exclusively on
- `LeverSolidOff` - A solid lever that can switch the state exclusively off

### Countdown
Available tags are:
- `On` - The "On" Platform
- `Off` - The "Off" Platform
- `Lever` - A non-solid lever that can switch the state both ways
- `LeverSolid` - A solid lever that can switch the state both ways
- `Duration` - How long a state is maintained for before switching

### Jump
Available tags are:
- `On` - The "On" Platform
- `Off` - The "Off" Platform

### Sand
Available tags are:
- `On` - The "On" Platform
- `Off` - The "Off" Platform
- `Lever` - A non-solid lever that can switch the state both ways
- `LeverOn` - A non-solid lever that can switch the state exclusively on
- `LeverOff` - A non-solid lever that can switch the state exclusively off
- `LeverSolid` - A solid lever that can switch the state both ways
- `LeverSolidOn` - A solid lever that can switch the state exclusively on
- `LeverSolidOff` - A solid lever that can switch the state exclusively off

### Example
An example file may look like this:
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Auto>
    <On>
      <R>208</R>
      <G>124</G>
      <B>124</B>
    </On>
    <Off>
      <R>124</R>
      <G>124</G>
      <B>208</B>
    </Off>
    <Duration>3</Duration>
  </Auto>
</Blocks>
```
This would set the colors used for the auto on platform to 208, 124, 124 and the auto on platform to 124, 124, 208.

### Be aware of
- The game may crash if a tag is used incorrectly 
- For a type of block to be added to the game it must be functional. E.g.: Including basic platforms w/o at least one lever or each of the lever on/off is not functional
- If the duration is not specified the default duration will be three seconds