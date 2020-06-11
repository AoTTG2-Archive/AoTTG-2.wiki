# Use case #1
Cursor and crosshair behaviour when playing the game.

## RCFinal
1. Open the game
2. Press Multiplayer
3. Select EU
4. Create Game
5. Start Server
6. Cursor disappears
7. You can move around as a spectator
8. It says "PRESS 1 TO ENTER GAME"
9. Pressing 1 lets you choose a character
10. Spawning in, the cursor is still hidden, but the crosshair is visible
11. Tabbing out and back in, the camera mode will be bugged; the cursor position is no longer locked
12. Cursor lock resets when camera mode is cycled

## AoTTG-2
1. Open the game
2. Press Multiplayer
3. Select EU (is the default)
4. Create Game
5. Start Server
6. Cursor doesn't disappear
7. You can move around as a spectator with QWEASD, but you can't rotate the camera
8. It doesn't say "PRESS 1 TO ENTER GAME"
9. Opens a menu to let you spawn in as one of three different classes
10. Spawning in, the cursor disappears, but the crosshair is visible
11. Tabbing out and back in, the camera mode will be bugged; the cursor position is no longer locked AND it is visible, while the crosshair has disappeared
12. When cycling camera modes, cursor is visible in ORIGINAL and WOW modes, and is hidden in TPS
13. The crosshair reappears when you open and close the pause menu or when you respawn

## Intended
The cursor should be locked again when the window is in focus

# Use case #2

## RCFinal
1. Open the menu in a multiplayer game
2. Cursor is visible
3. Character doesn't respond to input at all
4. Close the menu
5. Cursor is hidden
6. Character responds to input again
7. Open the menu again
8. Quit
9. Menu works like normal

## AoTTG-2
1. Open the menu in a multiplayer game
2. Cursor is visible
3. Character still responds to input
4. Close the menu
5. Cursor is hidden
6. Character still responds to input
7. Open the menu again
8. Quit
9. Cursor is still locked, so menu is unusable

# Use case #3

## RCFinal
1. Join a server
2. Spawn as a titan
3. The crosshair is invisible

## AoTTG-2
1. Join a server
2. Spawn as a titan
3. The crosshair is visible