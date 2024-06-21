### Description
Textures are used to display the levers and platforms with. The way these are build can differ based on it being a platform or lever as well as the type.

### Location
This files are located in the respective types `textures` folder

E.g.: `switchBlocksMod\platforms\sand\textures\platform_sand.xnb`

### Texture structure
For all lever types the texture has to be twice the width of the in-game lever, the left and right half are rendered based on state with the on state on the left side and the off state on the right.

`auto`, `basic`, and `countdown` platform textures are exactly the size of the in-game platform.

`sand` platforms foreground and background textures follow the same rules as the textures for levers, twice as wide.
The scrolling texture should be at least the height of the foreground/background texture, the texture is an image with the top and bottom connecting smoothly. It is required to have at least one of the foreground or background texture set.

### Example
A lever texture twice the width of the in-game lever with its states to the left and right

![lever](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/bfbef471-4a42-4536-b316-246a97c4a128)

A platform texture with the size of the in-game platform

![platform_blue](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/f5691368-de83-4281-93be-ddca0cc39e92)

A sand platform background and a foreground texture twice the width of the in-game platform and as high as the in-game platform.

![background](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/e37ee9f3-fa0f-4e07-9ffc-31dc5bdba9d4)

![foreground](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/8187416c-2bad-4465-9698-b6a2491b7a47)

As mentioned before the texture should connect smoothly, the red and blue line where added to clarify that these two parts will be next to each other. 

![scrolling](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/6c701236-ed39-40cd-957d-76908958433d)

Well, really as long as the image is taller than the background it should work but I haven't tested it.

(I know the pictures are very smol, sorry, nothing I can do (I can do something but shhh))
