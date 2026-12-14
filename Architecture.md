# Architecture

## Origin

The game code is a C++20 decompilation of the PC release, version 1.1.641, and that build is the reference for how the game behaves. Functions are compared against its disassembly. Where reading the code cannot settle a question, the original function is run in a small test harness and its output becomes the expected value of a unit test.

The project got off the ground with the help of [DeSCAi4](https://github.com/CadenKalez/DeSCAi4) by CadenKalez and contributors (GPLv3); their README is kept as `native/UPSTREAM-README.md`.

## Checking against the PC build

The PC executable keeps no class or function names, so the names come from a second build of the same source that kept its symbols. `tools/names/run.sh` pairs the two builds' functions by the strings and IDs they use, by their call graphs, by their class tables, and by constructors of paired classes, then pairs the calls that sit between paired calls. The pairs are kept in a locked table: a new pass only adds pairs, and where it disagrees with a kept pair the case is listed for a person to settle. Each change to the pairing is checked against pairs confirmed by hand, against every function that a unique string or ID ties to one function on each side, and against a hold-out of known pairs.

With the table, `tools/win.sh NAME` shows the PC version of a port function, and `tools/names/win-named.sh` writes a decompile of the PC build with the recovered names applied. `tools/names/compare.py` lists, for each paired function, the IDs and values the PC version uses that the port does not, so differences can be read by hand, most likely first. The pairing data and the decompile stay local and are never committed.

## Source layout

- `native/src/sc4`, `gz`, `rz`, `s3d`, `lua`, `audio`, `sc4audio`, `sndsys`, `html`, `render`: the decompiled game, one class per file. Functions carry the original's address in a comment. The original's object layouts, quirks, and bugs are kept. Where the port departs from the original, the comment says why.
- `native/src/app`: the native host. It stands in where the original reached into its platform layer, wires the decompiled systems together, and runs the game loop.
- `native/src/platform`: the operating system layer for Linux, Windows and macOS (file paths, system information, crash reports).
- `native/scripts`: build scripts and unit tests.
- `third_party/`: the open-source libraries the original was built with (STLport 4.6, Lua 5.0.2), each under its own license.

Class names follow the original where the binary keeps them (`cSC4...`, `cSTE...`, `cGZ...`, `cRZ...`), as do message and command ids and GZCOM class and interface ids.

## GZCOM

The original is organized around GZCOM, a component object model: classes are created by id through a framework object, and they expose numbered interfaces that other classes query. The native game keeps this. The framework (object creation, resources, messaging, saving) runs natively, so the decompiled systems find each other the same way they do in the original.

## Host seams

Many decompiled classes do not reach into other systems directly. They ask a host through an interface, named `I<Something>Host` (for example `IAutomatonHost`, `IVehicleHost`, `IPedestrianHost`, `ITrafficAutomatonHost`, `ITankHost`). The original wired these to concrete systems at run time. In the native game, `native/src/app` supplies the implementations (files named `Native*.cpp`).

Early in the port, many seams were answered by generated placeholders that returned 0, null, or false. Phase 6f audited those answers: every host override that returned a placeholder was compared against the original's code, and the ones that mattered were replaced with real logic. Among the fixes were the demand and census host, growth, lot data, vehicle and pedestrian options, camera follow, the model maker, and the configuration rule manager behind the Graphic Options (see [[Graphics Settings]]). Phases 17 and 18 later wired every remaining host answer from the PC code.

## Platform layer

- SDL3 provides the window, input, and audio device.
- Vulkan 1.1 or OpenGL 3.3 (loaded through libepoxy) draws everything, chosen in Graphic Options; macOS uses OpenGL. See [[Graphics Settings]].
- FreeType renders the game's fonts, libpng reads and writes PNG, libjpeg-turbo reads and writes JPEG, libmpg123 decodes MP3 audio, and FFmpeg (optional) plays the intro movies.
- The game's own sound engine, with its reverb and filters, runs on top of the audio device.
- Lua 5.0.2 is built from `third_party/`, since the game's scripts expect that version.

The window can be any size and the interface can be scaled; the original's Graphic Options dialog offers resolution choices that fit the display.

## Script parser

The game reads several text files with a small command language (the `nSCRes` namespace): a file parser feeds lines to a command parser, which dispatches to registered commands, some of which open blocks that end with `end`. The Graphic Options rules file is one such file. Its parser (`native/src/sc4/ConfigRuleManager.cpp`) defines the rule, option group, vendor, and property commands on top of this machinery. See [[Graphics Settings]].

## Saved cities

The native build loads the original's saved cities, plays them, and saves them back. Load and save round trips are part of the test runs. See [[Testing]].
