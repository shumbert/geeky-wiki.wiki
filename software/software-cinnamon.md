Settings
--------
System settings > Windows > Behaviour > Windows focus mode: sloppy


Shortcuts
---------
Show the window selection screen: Ctrl+Alt+Down
Show the workspace selection screen: Ctrl+Alt+Up
Show desktop: Super+D
Close window: Alt+F4
Activate window menu: Alt+Space
Toggle Maximization state: Alt+F10
Resize window: Alt+F8

Tile: Super+Top/Bottom/Left/Rigt
Snap: Ctrl+Super+Top/Bottom/Left/Rigt

Move window to left workspace: Shift+Ctrl+Alt+Left
Move window to right workspace: Shift+Ctrl+Alt+Right

Move window to left monitor: Shift+Super+Left
Move window to right monitor: Shift+Super+Right 

Switch to left workspace: Ctrl+Alt+Left

Take screenshot of area: Shift+Print
Copy a screenshort of an area to clipboard: Ctrl+Shift+Print

Launch terminal: Ctrl+Alt+T
Custom shortcuts to start other stuff

You can resize windows with Alt+Right click

To export your keyboard shortcut keys, you should do:

dconf dump /org/cinnamon/desktop/keybindings/ >keybindings-backup.dconf

To later import it (for example) on another computer, do:

dconf load /org/cinnamon/desktop/keybindings/ <keybindings-backup.dconf




Themes
------
CBlack (from https://cinnamon-spices.linuxmint.com/themes/view/CBlack)
Mint-Y icons:
- download https://github.com/linuxmint/mint-y-icons
- cp usr/share/icons/* to ~/.icons/
- select Mint-Y Orange

Terminal
--------



a snapped window will be considered part of the screen real estate, and maximized windows will avoid snapped windows.  Tiled windows (unmodified) are treated just as before – they are ‘stuck’ to the screen edge, but don’t receive any special treatment.
