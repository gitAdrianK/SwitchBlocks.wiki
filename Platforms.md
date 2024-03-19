
### Description
Platforms are used to either stand on or in the case of sand invert the behavior of the vanilla sand block

### Location
Platforms are located inside the `platforms` folder which contains additional folders to further differentiate the type of platform that is being defined
These subfolders are:
- auto
- basic
- countdown
- sand

Inside each of these folders one further folder called `textures` exists.

E.g.: `switchBlocksMod\platforms\basic\textures`

### Defining Platforms
Platforms are defined by a platforms{screennumber}.xml file, as the name implies platforms are defined by what screen they appear on, counting starts from one.

### File structure
The file may begin with an xml header, but it is not needed. The `Platforms` tag however has to be the last element in the xml file.

You may then add any amount of `Platform` tags inside of it.

A non-sand type `Platform` tag then requires three more tags
- `Texture`
- `Position`
- `StartState`

Sand requires a fourth tag called `Size`. This is the size of the in-game platform.

The `Position` and `Size` tag then contain `X` and `Y`

### Example
Path to file
`switchBlocksMod\platforms\sand`

File
`platforms2.xml`

```
<?xml version="1.0"?>
<Platforms xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <Platform>
        <Texture>platform_sand</Texture>
        <Position>
            <X>368</X>
            <Y>120</Y>
        </Position>
        <Size>
            <X>32</X>
            <Y>8</Y>
        </Size>
        <StartState>on</StartState>
    </Platform>
    <Platform>
        <Texture>platform_sand</Texture>
        <Position>
            <X>432</X>
            <Y>120</Y>
        </Position>
        <Size>
            <X>32</X>
            <Y>8</Y>
        </Size>
        <StartState>off</StartState>
    </Platform>
</Platforms>
```

This would define two platforms for the sand type on screen two at respective positions and sizes with textures found in the `textures` folder

### Be aware of
Make sure you are not creating softlocks

Placing a platform on the ground and standing inside of it as it becomes solid will make you glitch into solid platforms, therefore it is recommended to keep a players height worth of free space around platforms that could cause the player to be inside while state switching. (Unless its wanted behaviour)

Certain blocks do not function unless a platform is created