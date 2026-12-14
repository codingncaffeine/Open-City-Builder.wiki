# Open City Builder

Open City Builder is a decompilation of a classic 2003 city-building game, rebuilt in C++ so that it runs natively on Linux, Windows and macOS at any window size and is easy to mod. The latest pre-release is on the [Releases](https://github.com/codingncaffeine/Open-City-Builder/releases) page: packages for Linux and the Steam Deck, Windows, and one universal app for Apple Silicon and Intel Macs. The project contains no game data: playing it needs your own copy of the original game.

This wiki holds the technical material. The repository README covers what the project is, its status, and how to build and run it.

## Pages

- [[Playing the Game]]: what you need, installing (including the Steam Deck), the first start, where your files and logs are, and what to send with a bug report.
- [[Building on Linux]]: dependencies, build scripts, running against your game folder.
- [[Architecture]]: how the native game is put together.
- [[Graphics Settings]]: the Graphic Options dialog and the rules file behind it.
- [[Keyboard Map]]: the game's key bindings, grouped by view.
- [[Testing]]: unit tests, scripted runs against saved cities, and the gate that runs when a phase is complete.
- [[Verified Against the PC Build]]: what has been checked against the PC game, and how (identical data, same code, same result).
- [[Identifying Functions]]: how the PC build's unnamed functions were identified and tied to the native code.
- [[Roadmap]]: the phases of the project in plain words.
- [[Modding]]: plug-in folders on each system, the Network Addon Mod, DLL mods and the built-in mods.
