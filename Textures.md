### Description
Textures are used to display the levers and platforms with. The way these are build can differ based on it being a platform or lever as well as the type.

### Location
This files are located in the respective types `textures folder`

E.g.: `switchBlocksMod\platforms\sand\textures\platform_sand.xnb`

### Texture structure
For all lever types the texture as to be twice the width of the in-game lever, the left and right half are rendered based on state with the on state on the left side and the off state on the right.

`auto`, `basic`, and `countdown` platforms textures are exactly the size of the in-game platform, should the current state if the type not be equal to the defined start state the texture simply fades out and vice versa.

The texture for the `sand` type platform is build with a scrolling texture in mind, as such a sand platform texture is twice the width of the in-game platform and may have any height equal or larger its platforms in-game height.

The left half is a non scrolling overlay starting from the top left with the on and off state positioned right below each other. As this does not scroll the sections are equal to the in-game size.

The right half is the scrolling texture. To create a smooth scrolling effect begin making the texture by creating a top part, duplicating it and positioning it at the bottom, cutting off the last line of pixels, fill the middle part with any fitting texture design.

### Example
A lever texture twice the width of the in-game lever with its states to the left and right

![lever](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/bfbef471-4a42-4536-b316-246a97c4a128)

A platform texture with the size of the in-game platform

![platform_blue](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/f5691368-de83-4281-93be-ddca0cc39e92)

A sand platform texture twice the width of the in-game lever and variable height. The left contains the overlays for on and off state and the right a smooth scrolling texture

![platform_sand](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/bba05038-93b9-44ff-ad1f-e3677897084a)
