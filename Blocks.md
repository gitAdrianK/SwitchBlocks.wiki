Blocks added and their associated colours (in RGB) are:

Slopes do not work with the on off gimmick, they will always exist when used next to any solid, or potentially solid block. In other words slopes do not connect to non-solid lever blocks, but do for every other type.

When a block becomes solid, while the player is inside, the player will continue moving with the current velocity until the block has been exited. If moving downwards it may happen that Y velocity will not be preserved, as the game can consider you standing on solid ground, and instead only the X velocity remains.
However a block should no longer become solid as long as a player is inside it. For the countdown block this is without problem, for the auto block the duration DOES progress the entire time and as such the behaviour may end up strange if the player is able to stay inside the block for a long duration.

### Auto
- On: 238 124 10
- On Ice: 238 124 11
- On Snow: 238 124 12
- Off: 10 124 238
- Off Ice: 11 124 238
- Off Snow: 12 124 238
- Reset (Time): 238 11 124
- Reset (Time + State): 238 12 124

### Basic
- On: 238 124 20
- On Ice: 238 124 21
- On Snow: 238 124 22
- Off: 20 124 238
- Off Ice: 21 124 238
- Off Snow: 22 124 238
- Lever: 238 21 124
- Lever On: 238 22 124
- Lever Off: 238 23 124
- Lever Solid: 238 24 124
- Lever Solid On: 238 25 124
- Lever Solid Off: 238 26 124

### Countdown
- On: 238 124 30
- On Ice: 238 124 31
- On Snow: 238 124 32
- Off: 30 124 238
- Off Ice: 31 124 238
- Off Snow: 32 124 238
- Lever: 238 31 124
- Lever Solid: 238 34 124

### Group
- A: 238 124 50
- A Ice: 238 124 51
- A Snow: 238 124 52
- B: 50 124 238
- B Ice: 51 124 238
- B Snow: 52 124 238
- C: 124 238 50
- C Ice: 124 238 51
- C Snow: 124 238 52
- D: 50 238 124
- D: 51 238 124
- D: 52 238 124
- Reset: 238 51 124
- Reset Solid: 238 54 124

### Jump (They break the pattern, I know)
- On: 31 31 31
- On Ice: 31 32 31
- On Snow: 31 33 31
- Off: 95 95 95
- Off Ice: 95 96 95
- Off Snow: 95 97 95

### Sand
- On: 238 124 40
- Off: 40 124 238
- Lever: 238 41 124
- Lever On: 238 42 124
- Lever Off: 238 43 124
- Lever Solid: 238 44 124
- Lever Solid On: 238 45 124
- Lever Solid Off: 238 46 124

### Sequence
- A: 238 124 60
- A Ice: 238 124 61
- A Snow: 238 124 62
- B: 60 124 238
- B Ice: 61 124 238
- B Snow: 62 124 238
- C: 124 238 60
- C Ice: 124 238 61
- C Snow: 124 238 62
- D: 60 238 124
- D: 61 238 124
- D: 62 238 124
- Reset: 238 61 124
- Reset Solid: 238 64 124