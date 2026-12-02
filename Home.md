# Start Options

Add these to the command line when you start `re3`, `reVC` or `reLCS`.\
On Steam, put them in the game's Launch Options.

| Option | What it does | Example |
|---|---|---|
| `-loadsave SLOT` | Skips the intro and menus, and loads that save slot | `-loadsave 1` |
| `-cheat TEXT` | Enters a cheat as soon as you can play. Give it more than once for more cheats | `-cheat gunsgunsguns` |
| `-spawncar MODEL` | Puts you in that car on the nearest road | `-spawncar kuruma` |
| `-teleport X,Y[,Z]` | Puts you at those coordinates, or on the ground with only X and Y | `-teleport 400,-900` |
| `-time HH:MM` | Sets the clock | `-time 23:00` |

The options work together, such as `-loadsave 1 -teleport 400,-900 -spawncar infernus -time 21:00`.

# Debug Menu

Press **Ctrl+M** in the game to open and close it.

| Key | What it does |
|---|---|
| Up and Down | Select an entry. Hold Shift to move 5 at a time |
| Left and Right | Change a value, or run a command |
| Enter | Open a section |
| Backspace | Go back |
| Page Up and Page Down | Scroll. Hold Shift to scroll 5 at a time |

With the mouse, the left button raises a value and the right button lowers it.

The sections are:

* **Cheats**, every cheat in the game
* **Spawn**, cars and other vehicles in front of you
* **Time & Weather**, the clock and the weather
* **Game**, such as teleporting to the map waypoint, fixing your car or starting any mission
* **Cam**, camera modes and settings
* **Render**, graphics options, many of them not in the normal menu
* **Debug** and **Debug Render**, tools for developers

Some entries can break your game or your save, so be careful before you save after using them.

# Debug Camera

Press **Ctrl+B** to fly the camera freely, and again to go back.

| Key | What it does |
|---|---|
| Left mouse button and move | Look around |
| W and S | Fly forward and back |
| A and D, or Left and Right | Move sideways |
| Up and Down | Move up and down |
| Enter | Teleport the player to the camera |
