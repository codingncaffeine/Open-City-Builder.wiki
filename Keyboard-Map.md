# Keyboard Map

These are the game's own key bindings, read from its shipped key tables. Each table belongs to a view. The native build runs every 3D-view binding through scripted tests (see [[Testing]]); the region, general, and driving tables are covered the same way.

Modifier keys are written before the key. "Once" scroll commands move the view one step, and "stop" entries end a scroll when the key is released.

## City view (3D view)

### Modes and speed

| Key | Action |
|---|---|
| F1 | God mode |
| F2 | Mayor mode |
| F3 | MySim mode |
| F4 | Options panel |
| Ctrl+Break, Ctrl+` | Pause |
| Ctrl+1 | Turtle speed |
| Ctrl+2 | Rhino speed |
| Ctrl+3 | Cheetah speed |
| F5 | Day only |
| F6 | Night only |
| F7 | Night and day |

### Zoom, rotation, and scrolling

| Key | Action |
|---|---|
| +, Numpad+ | Zoom in one level |
| -, Numpad- | Zoom out one level |
| 1 to 6 | Zoom to level 1 to 6 |
| Page Up | Rotate clockwise |
| Page Down | Rotate counterclockwise |
| Home | Rotate building clockwise |
| End | Rotate building counterclockwise |
| Arrow keys | Scroll in that direction while held |
| Ctrl+arrow | Scroll one step |
| Space | Center on cursor |
| G | Toggle grid |
| Ctrl+Shift+C | Toggle terrain contours |
| Num Lock | Hide or show the interface |

### Tools

| Key | Action |
|---|---|
| Escape | Close the open window or release the tool |
| ? | Query tool |
| Alt+? | Traffic query tool |
| B | Demolish |
| V | De-zone |
| Ctrl+F | Dispatch fire |
| Ctrl+P | Dispatch police |

### Zoning

| Key | Action |
|---|---|
| Q | Low-density residential |
| W | Medium-density residential |
| E | High-density residential |
| A | Low-density commercial |
| S | Medium-density commercial |
| D | High-density commercial |
| Z | Agriculture |
| X | Medium-density industrial |
| C | High-density industrial |
| Y | Landfill |

### Transportation and utilities

| Key | Action |
|---|---|
| R | Road tool |
| Alt+R | Street tool |
| Ctrl+R | Avenue tool |
| Shift+R | Highway tool |
| Ctrl+Shift+R | Build bus stop |
| T | Rail tool |
| Ctrl+T | Light rail tool |
| Alt+T | Light rail station |
| Shift+T | Subway tool |
| Shift+Alt+T | Subway station |
| Ctrl+Shift+T | Passenger depot |
| Ctrl+Alt+T | Freight depot |
| M | Build ferry terminal |
| Ctrl+M | Build passenger ferry terminal |
| L | Power lines tool |
| I | Pipes tool |

### Civic buildings

| Key | Action |
|---|---|
| P | Small police station |
| Alt+P | Large police station |
| Shift+P | Jail |
| Ctrl+Shift+P | Police kiosk |
| F | Small fire station |
| Alt+F | Large fire station |
| H | Clinic |
| Alt+H | Hospital |
| K | Elementary school |
| Alt+K | High school |
| Shift+K | College |

### Dialogs, saving, and leaving

| Key | Action |
|---|---|
| F11 | Open the Play Options dialog |
| F9 | Open the Graphic Options dialog |
| F10 | Open the Audio Options dialog |
| Ctrl+S | Save city |
| Ctrl+Alt+S | Quick save |
| F8 | Exit to region |
| F12, Ctrl+Q | Quit |
| Ctrl+Shift+A | Open the photo album |
| Ctrl+Shift+S | Take snapshots |
| Ctrl+Shift+O | Open the obliterate city dialog |
| Ctrl+/, Ctrl+Shift+/ | Toggle expanded tool tips |
| Ctrl+Shift+Alt+F | Full screen refresh |

### Animation

| Key | Action |
|---|---|
| Ctrl+Shift+Alt+P, Ctrl+Shift+Alt+Pause | Pause animation (enabled via a cheat code) |
| Ctrl+Shift+Alt+F11 | Step animation (enabled via a cheat code) |
| Ctrl+Shift+Alt+R | Run the animation recorder |

## Region view

| Key | Action |
|---|---|
| Arrow keys | Scroll while held |
| Ctrl+arrow | Scroll one step (the original's region screen never registers these, so they do nothing there either) |
| Escape | Clear selection |
| F12, Ctrl+Q | Quit |
| Ctrl+Shift+Alt+R | Load a region bitmap |

## General (all views)

| Key | Action |
|---|---|
| Ctrl+X, Ctrl+Shift+Alt+X | Open the cheat code dialog |

## Driving a vehicle (U-Drive-It)

The driving table repeats the day and night, zoom, and rotation keys of the city view, plus these.

| Key | Action |
|---|---|
| Escape | Close the open window or release the tool |
| Num Lock | Hide or show the driving interface |
| Up, W, Numpad 8 | Accelerate |
| Down, S, Numpad 2 | Brake |
| Left, A, Numpad 4 | Turn left |
| Right, D, Numpad 6 | Turn right |
| Shift | Toggle off-road and on-road |
| Home, E, Numpad 9 | Climb |
| End, C, Numpad 3 | Dive |
| Space | Special |
| Mouse buttons | Aim |
| Return | Alternate special |
| . | Power up |
| , | Power down |
