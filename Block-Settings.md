
### Description
Blocks can be customized on what color they use on the level.png. This is done via a blocks.xml file.

### Location
This file is located in the switchBlocksMod folder.

### File structure
The file may begin with an xml header, but it is not needed. The `Blocks` tag however has to be the last element in the xml file.

You may then add any of the following tags to create a section for that type of block.
- `Auto`
- `Basic`
- `Countdown`
- `Sand`
As not all types have the same blocks available refer to their pages specifically.

Following that is a tag telling us what block of that type is being defined.

And finally the tags `R`, `G`, and `B` represent the color-code.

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