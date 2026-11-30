# Roadmap

The project works in numbered phases. Status is as of the latest plan update.

## Done

- 0 Tooling and ground truth: disassembly projects of the PC build (and of the Mac build, used for its function names), the compare tool, and a silent test bed.
- 1 Map the binary: every function found and counted, the libraries recognized, 2,954 class tables recovered.
- 2 Libraries: Lua 5.0.2 builds from `third_party/`; SDL3, libpng, FreeType and mpg123 are linked from the system.
- 3 Framework: the object framework, resources, messaging, and saving run natively.
- 4 Engine: renderer, models, terrain, user interface, input, effects, sound, fonts, and cursors run natively.
- 5 Simulation: every simulator runs on the original's code paths.
- 6 Front end and the rest: everything the player reaches is ported, including the game's own sound engine.
- 6a and 6b: gaps found while playing, and unported code the game reaches, were closed.
- 7 Standalone: the native build is the game; it builds from this repository's sources and needs only the player's data.
- 8 Native Linux: SDL3 and OpenGL 3.3, 64-bit; the original's saved cities load, play, and save back.

## In progress

- 6f Upstream audit: every host answer that returned a placeholder, and every function still in the form it was imported in, compared against the PC build. Fixes so far include demand and census, growth, lots, the camera, the model maker, the Graphic Options rules, the advisors' messages, disaster locations, the mini-map, text wrapping and font widths, drop-down lists, keyboard handling, and image loading.
- 9 Every resolution: any window size and an interface scale work, with the original's Graphic Options dialog. Text is still soft at fractional scales.

## Planned

- 6c Multithreading: measure first, then grid simulators, traffic with identical results, automata, and loading.
- 6d JPEG pictures: read and write JPEG through the system's libjpeg-turbo.
- 6e Tutorial speed: check each tutorial's starting speed and speed buttons against the original.
- 6h The PC build as the reference everywhere: a table pairing every function with its PC counterpart, a lookup tool, a named PC decompile, and a recheck of the remaining functions that were ported from the Mac build alone.
- 6g Retail gaps: the region map's own effects, overlay culling, and the Software renderer choice of the Graphic Options (see [[Graphics Settings]]).
- 10 Release: a Linux tarball and AUR package, a Windows build, a macOS build, and a way to find the player's own copy of the game.
- 11 Modding: see [[Modding]].
- 12 Our own content set: buildings, props, textures, interface, sounds, and music of our own design, so the game can run without the original data.
- 13 Web build: the game in the browser, with our own content or the player's files kept on their machine.
- 14 Bigger maps: opt-in mods only, with 512x512 cities first. Out of the box the game stays as the original shipped.

## Still missing in the playable build

- Driving and personal sims: the mission dialog's text and status panel, chase and coverage missions, the personal-sim balloons and panels.
- Screens: making and importing regions, and a few cheats.
- Display: text is soft at fractional interface scales.
