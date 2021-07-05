YUI supports Live Reload, which means that you can edit the files for the UI while the game is running, and YUI will reload them the next time you switch back to the game.

Once you try it, you'll quickly see how much time this saves you! Though it can be a little difficult at first to remember that you don't have to quit the game before making changes!

NOTE: YUI won't restart the game, reload the room, reset your game data, or anything like that. Only the UI will be updated!

## Configuration (Required!)

YUI needs to know where you *source* data files live, in your actual GMS2 project folder. The game doesn't have access to this at runtime, so you have to do a **one time** configuration per project.

1. Find the `__YuiConfiguration__` file in the GMS2 Project, under the `Configure Me! - YUI` folder in the asset browser. This is automatically added when you import the YUI package (TODO: actually make a YUI package :P)

2. Edit the first `#macro` definition by replacing `undefined` with the FULL path to the datafiles folder.<br/>
   For example, on my computer, the data files for the Example Project are located at `D:/Projects/Game Design/YUI/datafiles/`, so I would set the macro to `"D:/Projects/Game Design/YUI/datafiles/"`.

That's it! Live Reload will work automatically as long as the project folder remains in the same place.
