# Roadmap

The project works in numbered phases. Status is as of the latest plan update.

## Done

- 0 Tooling and ground truth: disassembly projects of the PC build, the compare tool, and a silent test bed.
- 1 Map the binary: every function found and counted, the libraries recognized, 2,954 class tables recovered.
- 2 Libraries: Lua 5.0.2 builds from `third_party/`; SDL3, libpng, libjpeg-turbo, FreeType and mpg123 are linked from the system.
- 3 Framework: the object framework, resources, messaging, and saving run natively.
- 4 Engine: renderer, models, terrain, user interface, input, effects, sound, fonts, and cursors run natively.
- 5 Simulation: every simulator runs on the original's code paths.
- 6 Front end and the rest: everything the player reaches is ported, including the game's own sound engine.
- 6a and 6b: gaps found while playing, and unported code the game reaches, were closed.
- 7 Standalone: the native build is the game; it builds from this repository's sources and needs only the player's data.
- 8 Native Linux: SDL3 and OpenGL 3.3, 64-bit; the original's saved cities load, play, and save back.
- 6f Upstream audit: every host answer that returned a placeholder, and every function still in the form it was imported in, was compared against the PC build. Fixes include demand and census, growth, lots, the camera, the model maker, the Graphic Options rules, the advisors' messages, disaster locations, the mini-map, text wrapping and font widths, drop-down lists, keyboard handling, and image loading.
- 6g Retail gaps: overlay culling, the Software renderer choice of the Graphic Options (see [[Graphics Settings]]), zoning modifiers, preview textures, the region airport, and saves the PC game opens.
- 6h The PC build as the reference: every port function is paired with its PC counterpart and checked against it. Built: the pairing table (about 7,800 port functions paired, checked against a hand-confirmed set and against functions that share unique strings and IDs), a lookup tool, a PC decompile with the recovered names applied, and a report that compares each paired function's constants with the PC version. Fixes from it so far: the park manager now runs (park budgets, run-down parks when funding is low, zoo escapes), earthquakes play their rumble sounds, the day and night clock and right-drag scrolling use the game's own tuning values, two more tuning values are now read from the game data, so mods that change them take effect, and a new city's power grid gets the right ID. Audits of the comparison report and of every place the port kept an odd behavior on purpose then found more: vehicles and other moving objects are relit as they travel, pulled-over vehicles slow down, the Credits button in Game Options opens the credits, construction sites show their top girders, helicopters show their still rotors, lot slope and land-fill checks use the PC formulas, pollution spreads around buildings that list no radius, My Sim balloons and trips behave as on the PC, the Utility advisor gives one message per neighbor deal, playlists find songs next to them, and several smaller fixes to sound, terrain, the budget window and dialogs. The last round: the saved region thumbnail no longer shows smoke and clouds, the city-edge cliff walls show the PC's smooth rock layers instead of dark bands, buses and trains wait 5 seconds at stations, My Sims age once a year, the WhereRUFrom and HelloMyNameIs cheats rename the city and mayor, the catalog menus open with the PC's first selection, a new sea level redraws the water and mini map, and screen shake and flashes follow the Visual Effects setting. The PC game opens the port's saves and a whole region the port made from a height picture. A coverage report tracks where every port function stands. The closing round read the last open audit findings against the PC code by hand: terrain shading and cliffs use the PC's surface normals, the bulldozer shows its cells the PC way (green on open ground, glowing red through whatever hides them), the number of smoke and effect particles adapts to the Graphics Rules' particle target, effects pause while the view scrolls, a missing model shows the placeholder of the right zoom, roads keep the drag's direction around a corner, a road drag continues after an edge scroll, old saves get their default tax rate, and about twenty smaller fixes.
- 6i Graphics Rules reach the renderer: the renderer reads its settings from the same live values the Graphics Rules and the Graphic Options set, as the PC build does: how long changed screen areas are collected before they are redrawn (by card), whether parts of the stored city picture may be copied (off for early Radeons), and up to which zoom the city is kept as a stored picture. That last limit now has the PC's value, so the two closest zooms also draw from the stored picture and only moving things are redrawn each frame.
- 6c Multithreading: runs can be repeated exactly (the same city and days give the same save file), which is how this work is checked. Measured on the largest test city, each simulator costs well under 1 ms per simulated day, and the PC build already cuts its long passes into short time slices; the port had been running some of those whole. Built: the game's background model loader (a zoom or rotation change loads the area around the view first instead of the whole city), saves that compress their records on worker threads with the same file as before, a save that puts the view back through that loader, and the PC build's time slicing for traffic's map passes, the water pass and the daily lot pass (the longest traffic step went from 13 ms to 4 ms). Read from the PC build on the way: the city view takes the keyboard focus when a city opens, overloaded stations count toward the congestion of their cells, and the traffic advisor's station counts and utilization are live. Running simulators in parallel was measured and not built: they are not where the time goes.
- 6j Traffic record of a loaded city: a city loaded from a file used to save its traffic record as it had been read, so each save put the traffic cycle, its statistics and the stations' traffic back to the values of the load, and the advisors showed no congestion until the next cycle. The record is now read and written field by field from the running simulator. Checked on three of the shipped cities (opening, saving and opening again gives the same values) and in the PC game, which opens and plays the saved city.
- 6l The unnamed PC functions: all 14,711 functions of the PC build that carry no name are identified and tied to the native code, or answered with a reason (library code the system replaces, compiler-made code, code nothing can reach). How it was done is on [[Identifying Functions]].
- 6o The gaps that work found: every PC feature the port lacked was ported from the PC code with a scripted check. Among them: terrain selection, building queries, code plug-ins loaded at start and picked up while the game runs, an orderly shutdown, the log file switch, and the region screen's own 3D renderer with its terrain view and tiled map canvas.
- 6d JPEG pictures: JPEG is read and written through the system's libjpeg-turbo, so the Animation Recorder's default output works and JPEG height pictures build regions. Found on the way: every frame the recorder saved had been black, because the capture frame drew an opaque box over the city; it is see-through now, as on the PC.

## In progress

- 9 Every resolution: any window size and an interface scale work, with the original's Graphic Options dialog. Text is still soft at fractional scales.

## Planned

- 6m Scripted commands: the about 70 named commands the original registers for its scripts and test harness (click a button, place a zone, load a city, set the mayor's name).
- 6n Every control works as in the original: every button, toggle, slider, list, hotkey and tool, pressed in both builds and compared.
- 6e Tutorial speed: check each tutorial's starting speed and speed buttons against the original.
- 10 Release: a Linux tarball and AUR package, a Windows build, a macOS build, and a way to find the player's own copy of the game.
- 11 Modding: see [[Modding]].
- 12 Our own content set: buildings, props, textures, interface, sounds, and music of our own design, so the game can run without the original data.
- 13 Web build: the game in the browser, with our own content or the player's files kept on their machine.
- 14 Bigger maps: opt-in mods only, with 512x512 cities first. Out of the box the game stays as the original shipped.

## Still missing in the playable build

- Driving and personal sims: the mission dialog's text and status panel, chase and coverage missions, the personal-sim balloons and panels.
- Screens: making and importing regions, and a few cheats.
- Display: text is soft at fractional interface scales.
