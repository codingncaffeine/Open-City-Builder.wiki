# Verified Against the PC Build

The PC build of the game (the GOG release, version 1.1.641) is the reference for every behavior question in this project. This page lists things that have been checked against it directly, and how. It grows as more checks are made.

Three kinds of check appear below:

- Identical data: a table of numbers the port uses was searched for in the PC program file, and the same bytes were found there.
- Same code: the PC function was read instruction by instruction next to the port's function, and every branch and formula matches.
- Same result: both builds were run on the same input and their output was compared (pictures, saved files).

## Camera and zoom

- Pixels per map cell at each zoom level: 8, 16, 32, 73 and 146. Identical data: the same five numbers appear four times in the PC program file.
- Camera angles: a turn of 22.5 degrees at every zoom, and a tilt of 30, 35, 40, 45 and 45 degrees from the farthest zoom to the closest. Identical data: both tables sit next to each other in the PC program file with the same values.

Together these fix the size every model has on screen at each zoom, so the city is drawn at the PC game's scale.

## Which model a building uses

- The table that picks a model's detail level for each zoom (three rows, chosen by the Graphics Rules' model detail setting). Identical data: the same fifteen numbers are in the PC program file.
- The Graphics Rules setting that chooses the row is read from the same render property and limited to the same range. Same code (the PC model maker's start-up, 0x00494800).
- The model ID for a zoom and rotation, for all six ways a building can list its models: one model, a base ID plus steps for rotation and zoom, a list per zoom and rotation, a list per zoom, buildings made of several placed models with their offsets, and models chosen by orientation. Also the per-zoom visibility mask, night models, and the lit and state variants. Same code (0x00496830 and 0x00496c90).

## Region screen

- The region screen's 3D renderer is set up in the PC build's order and with its settings: graphic system, viewport size, driver, camera, camera control, transparent background, map scale, and the regional terrain view as its first view object. Same code (0x007acc90).
- The map tiles and the terrain view are drawn by the PC build's classes, ported from its functions. Same code (0x007b2770, 0x007b28b0, 0x007ab630 and their neighbors).
- The camera target and the tile positions follow the PC arithmetic, including a subtraction that the decompiler's output leaves out and only the instructions show. Same code (0x007ac1a0, 0x007b3030).
- Same result: the region screen drawn by the new renderer was compared pixel by pixel with the previous build's picture. No map pixel differs by more than a trace; the drifting clouds make up the rest.

## Saved cities

- The PC game opens cities saved by the port, and a whole region the port made from a height picture, and plays them.
- Same result: opening a city and saving it again without playing gives back the same records, and a run repeated on the same city for the same number of days produces the same save file.

## Every PC function accounted for

All 14,711 functions of the PC build that carry no name have been identified and tied to the port's code, or answered with a reason. How that was done is on [[Identifying Functions]].
