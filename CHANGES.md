# Changes

## script.js

| Old name                | New name                                 | Description                                                                                                                          |
| ----------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `Ge`                    | `Coordinates`                            | class representing X, Y coordinates                                                                                                  |
| `B`                     | `getCoordinates`                         | converts numbers or Coordinates to Coordinates                                                                                       |
| `Bf`                    | removed (tracker)                        | was a google tracker                                                                                                                 |
| `dg`                    | `runInFullscreen`                        | checks whether the game should run in fullscreen mode, now configurable through `config.runInFullscreen`                             |
| `Xf`                    | `urlData`                                | contains info about the current URL                                                                                                  |
| `th`                    | `getLocalStorageItem`                    | retrieves a JSON item from localStorage, with optional fallback value                                                                |
| `uh`                    | `setLocalStorageItem`                    | saves a JSON item to localStorage                                                                                                    |
| `xi`                    | `createButton`                           | creates a clickable button in the canvas. The second argument contains the name of the event to be fired when the button is clicked. |
| `ve`                    | `muteSound`                              | mutes the complete game sound                                                                                                        |
| `we`                    | `unmuteSound`                            | unmutes the complete game sound                                                                                                      |
| `L`                     | `getLocalizedString`                     | retrieves a localized string from the game's language files                                                                          |
| `Aj`                    | `setMapPinPos`                           | sets the position of the player on the minimap                                                                                       |
| `$n`                    | `PresetLocation`                         | class representing a preset location (dimension, room, warpPoint)                                                                    |
| `Wo`                    | `showText`                               | shows title text for a few seconds in the game                                                                                       |
| `(typeof arg[2] Wo).bA` | `(typeof arg[2] showText).outlinePixels` | sets the outline thickness of the title text                                                                                         |
| `Yo`                    | `openScreen`                             | opens a game screen, e.g. 'stats' for the compass menu                                                                               |
| `ps`                    | `setSoundState`                          | mutes or unmutes the game sound, depending on localStorage setting `KITSUNE_MUTED`                                                   |
| `Lp`                    | `openCompassMenu`                        | opens the compass menu                                                                                                               |
| `mr`                    | `teleportToLocation`                     | teleports the player to a preset location (dimension, room, warpPoint)                                                               |
| `Ph`                    | `resetKeyBinds`                          | resets all key binds to default values                                                                                               |
