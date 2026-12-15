# Consider Window

A MUSHclient plugin for Aardwolf: the mobs in the room, rated by `consider`, clickable to attack.

### Install

It has the same plugin ID as the old Consider Window, so your settings carry over, and only one of the two can be loaded.

1. File > Plugins, select `Aardwolf_Consider_Window`, click Remove.
2. Click Add and choose this new plugin.

<a href="https://zipline.arcylix.net/u/VthUG4.png"><img src="https://zipline.arcylix.net/u/VthUG4.png" alt="Consider window" width="400"></a>

### Using it

- Click a mob to attack it. Right-click it for more choices.
- The buttons turn the plugin and each automatic consider on or off, choose which mobs "Attack all" skips, and set its level range.
- Drag the corner to resize, the title to move, and use the mouse wheel to scroll.
- Right-click the window for bring to front, send to back, default command and other settings.
- If the window is off screen, type `conw reset` to put it in the top left corner. A window left outside a smaller
  screen is also pulled back into view when it pops up.
- To change the font or text size, right-click the window, or type `conw font` (`conw font 11`, `conw font Consolas 10`,
  `conw font default`). Dina is a bitmap font and only looks right at small sizes.
- "Attack all" says why when it sends nothing.
- `conw update` downloads a newer version, after backing up the current file (once an update address is set).
- If you already use numbers as aliases, add a prefix: `conw prefix cw` makes mob 3 `cw3`. `conw prefix none` removes it.
- Type `0` for "Attack all" (`cw0` with the prefix `cw`).
- The Max button (or `conwall options MaxRoomCount <n>`) limits how many mobs Attack all takes; `conwall 3` or `0 3` limits it once.
- `conw help` opens a help window that explains every command, the marks in the list and the mouse. The old commands work as before, except `conw chng`, which is gone.

### Keywords from Search and Destroy

If `SnDdb.db` is in the MUSHclient folder, keywords saved there are used first. Right-click a mob and pick
**Change keyword...**, or type `conw kw <num> <keyword>` (`conw kw <num> -` forgets it). Changes go to the same
table Search and Destroy reads, shared by all characters unless this character already has its own entry.
The database is only written when you change a keyword, and is never created. Forgetting a shared keyword asks
first. Search and Destroy picks a change up the next time it builds its target list, not for a list already made.
An area must already be known to Search and Destroy before a keyword can be saved for it.

The old `Name_Cleanup.lua` is built into the plugin. `Aardwolf_Consider_Miniwin.lua` was a copy of the old
script and is not needed.

### What changed from 2.19

- Themed window with buttons, scrolling, resizing and Window Dock support.
- `2.guard` now counts every mob that answers to that keyword, not only mobs with the same full name.
- Right-clicking a mob no longer attacks it.
- A number with no mob behind it is sent to the game instead of being swallowed.
- Turning automatic consider off now turns it off.
- A lost end marker no longer stops consider from working.
- Room tags are turned on again after a reconnect.
