
### Description
The mod can play audio when switching the state or as auditorial feedback for blocks with timed gimmicks.

Including sound files is optional and not including one will just result in no sound playing.  

### Location 
The possible sound files are to be placed inside the `audio` folder and are called:

- autoFlip.xnb
- autoWarn.xnb
- basicFlip.xnb
- countdownFlip.xnb
- countdownWarn.xnb
- jumpFlip.xnb
- sandFlip.xnb


### autoFlip
Plays when the state of the auto blocks is flipped.

### autoWarn
Plays before the auto block switches state to warn the player.

### basicFlip
Plays when the state of the basic blocks is flipped.

### countdownFlip
Plays when the state of the countdown blocks is flipped.

### countdownWarn
Plays before the countdown block switches state to warn the player.

### jumpFlip
Plays when the state of the jump blocks is flipped. (Please be aware that this can get very overwhelming as it will potentially play very often)

### sandFlip
Plays when the state of the sand blocks is flipped.


### blink sounds replaced with warn sounds.
These sounds will play every second before the state switches, depending on how often the sounds is supposed to be played will start playing n seconds before the switch. I.e. If the sound is supposed to be played is 3 times it will start 3 seconds before the actual switch, playing at 3 seconds before the switch, 2 seconds before the switch and 1 second before the switch for a total of the desired 3 plays.
The default amount the sounds is played is 2.