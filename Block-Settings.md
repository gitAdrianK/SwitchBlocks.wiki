# This does seem to work reliably with a similar problem as the blocks. For now assume you cannot modify the duration

### Description
Certain blocks have a duration modifier that can be modified. This is done via a blocks.xml file.

### Location
This file is located in the switchBlocksMod folder with the name `blocks.xml`

### File structure
The file may begin with an xml header, but it is not needed. The `Blocks` tag however has to be the last element in the xml file.

You may then add any of the following tags to create a section for that type of block.
- `Auto`
- `Countdown`

Following that is a tag telling us the duration.

### Example
An example file may look like this:
```
<?xml version="1.0"?>
<Blocks xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Auto>
        <Duration>
            10
        </Duration>
    </Auto>
    <Countdown>
        <Duration>
            5
        </Duration>
    </Countdown>
</Blocks>

```
This would set the colors used for the auto on platform to 208, 124, 124 and the auto on platform to 124, 124, 208.

### Be aware of
- The game may crash if a tag is used incorrectly 
- If the duration is not specified the default duration will be three seconds