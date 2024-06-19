### Description
Textures are used to display the levers and platforms with. The way these are build can differ based on it being a platform or lever as well as the type.

### Location
This files are located in the respective types `textures` folder

E.g.: `switchBlocksMod\platforms\sand\textures\platform_sand.xnb`

### Texture structure
For all lever types the texture has to be twice the width of the in-game lever, the left and right half are rendered based on state with the on state on the left side and the off state on the right.

`auto`, `basic`, and `countdown` platform textures are exactly the size of the in-game platform.

`sand` platforms textures follow the same rules as the textures for levers, twice as wide, etc. .
The  scrolling texture should be at least twice the height - 1 of the background texture, where the texture begins and ends with the same picture except that the lower half has one row of pixels removed.

### Example
A lever texture twice the width of the in-game lever with its states to the left and right

![lever](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/bfbef471-4a42-4536-b316-246a97c4a128)

A platform texture with the size of the in-game platform

![platform_blue](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/f5691368-de83-4281-93be-ddca0cc39e92)

## I am working on the sand platform, and with the texture too large bug this WILL change, did it this way because it's easy, but now I really should avoid doing it that way.

A sand platform background and a foreground texture twice the width of the in-game platform and as high as the in-game platform.

![background](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/e37ee9f3-fa0f-4e07-9ffc-31dc5bdba9d4)

![foreground](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/8187416c-2bad-4465-9698-b6a2491b7a47)

As mentioned the scrolling image is at least 2x height - 1 tall, the reason is how the image is being looped, for example, in-game you would see the blue pixel move up but eventually turn into the red pixel as the image was looped.

![scrolling](https://github.com/gitAdrianK/SwitchBlocksMod/assets/14051526/36ae9920-a4d1-4d03-bc0d-b3f26b92af69)

Well, really as long as the image is taller than the background it should work but I haven't tested it.

(I know the pictures are very smol, sorry, nothing I can do (I can do something but shhh))
