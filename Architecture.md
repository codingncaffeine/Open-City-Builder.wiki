# Architecture

## Origin

The game code is a C++20 decompilation of the PC release, version 1.1.641, and that build is the reference for how the game behaves. Functions are compared against its disassembly. Where reading the code cannot settle a question, the original function is run in a small test harness and its output becomes the expected value of a unit test.

The first version of the tree was imported from an earlier decompilation of the Mac release ([DeSCAi4](https://github.com/CadenKalez/DeSCAi4), GPLv3), which is why the project is licensed GPLv3 and why some comments still give Mac addresses. Much of that import turned out to differ from the PC game, through decompilation errors and through behavior only the Mac build has, so it is being checked and corrected function by function against the PC build. Its README is kept as `native/UPSTREAM-README.md`.

An earlier route, a byte-exact rewrite of the PC release that a loader swapped into the original program, was retired in favor of playability. Its sources remain under `src/`, `hook/`, and `tools/`; the compare and inventory tools are still used.

## Source layout

- `native/src/sc4`, `gz`, `rz`, `s3d`, `lua`, `audio`, `sc4audio`, `html`, `render`: the decompiled game, one class per file. Functions carry the original's address in a comment: the PC build's where the function has been checked against it, the Mac build's where it has not been checked yet. The original's object layouts, quirks, and bugs are kept. Where the port departs from the original, the comment says why.
- `native/src/app`: the native host. It stands in where the original reached into its platform layer, wires the decompiled systems together, and runs the game loop.
- `native/src/platform`: small shims for Linux.
- `native/scripts`: build scripts and unit tests.
- `third_party/`: the open-source libraries the original was built with (STLport 4.6, Lua 5.0.2), each under its own license.

Class names follow the original where the binary keeps them (`cSC4...`, `cSTE...`, `cGZ...`, `cRZ...`), as do message and command ids and GZCOM class and interface ids.

## GZCOM

The original is organized around GZCOM, a component object model: classes are created by id through a framework object, and they expose numbered interfaces that other classes query. The native game keeps this. The framework (object creation, resources, messaging, saving) runs natively, so the decompiled systems find each other the same way they do in the original.

## Host seams

Many decompiled classes do not reach into other systems directly. They ask a host through an interface, named `I<Something>Host` (for example `IAutomatonHost`, `IVehicleHost`, `IPedestrianHost`, `ITrafficAutomatonHost`, `ITankHost`). The original wired these to concrete systems at run time. In the native game, `native/src/app` supplies the implementations (files named `Native*.cpp`).

Early in the port, many seams were answered by generated placeholders that returned 0, null, or false. Phase 6f is an audit of those answers: every host override that returned a placeholder is compared against the original's code, and the ones that mattered are replaced with real logic. The audit has already fixed, among others, the demand and census host, growth, lot data, vehicle and pedestrian options, camera follow, the model maker, and the configuration rule manager behind the Graphic Options (see [[Graphics Settings]]).

## Platform layer

- SDL3 provides the window, input, and audio device.
- OpenGL 3.3 draws everything, loaded through libepoxy.
- FreeType renders the game's fonts, libpng reads and writes PNG, libmpg123 decodes MP3 audio, and FFmpeg (optional) plays the intro movies.
- The game's own sound engine, with its reverb and filters, runs on top of the audio device.
- Lua 5.0.2 is built from `third_party/`, since the game's scripts expect that version.

The window can be any size and the interface can be scaled; the original's Graphic Options dialog offers resolution choices that fit the display.

## Script parser

The game reads several text files with a small command language (the `nSCRes` namespace): a file parser feeds lines to a command parser, which dispatches to registered commands, some of which open blocks that end with `end`. The Graphic Options rules file is one such file. Its parser (`native/src/sc4/ConfigRuleManager.cpp`) defines the rule, option group, vendor, and property commands on top of this machinery. See [[Graphics Settings]].

## Saved cities

The native build loads the original's saved cities, plays them, and saves them back. Load and save round trips are part of the test runs. See [[Testing]].
