# Building on Linux

## You need your own copy

The repository holds no game data, art, sound, text, or executable code from the original. To play, you need your own copy of the PC release (version 1.1.641, the current digital edition). The build reads that copy's data folder and never changes it.

## Dependencies

- clang with libc++
- SDL3 (window, input, audio)
- libepoxy (OpenGL loading)
- the Vulkan headers, and glslang (`glslangValidator`) for the Vulkan renderer's shaders
- FreeType
- libpng
- libjpeg (libjpeg-turbo)
- libmpg123
- FFmpeg, optional: the intro movies play when it is installed

## Build and run

From the repository root:

```bash
native/scripts/build_linux_game.sh          # incremental; installs bin/open-city-builder
bin/open-city-builder /path/to/game/folder   # the install folder: its .dat files, Fonts/, Regions/ ...
```

`native/scripts/build_linux_game.sh debug` builds with AddressSanitizer.

The folder passed on the command line is the game's install folder. The game reads its `.dat` files, `Fonts/`, `Regions/` and the rules files from it. Your own settings (such as `Graphics Options.sgr`) are kept in a separate user data folder.

## Unit tests

```bash
native/scripts/run_tests.sh                         # every unit test, about three minutes
native/scripts/run_tests.sh sc4_zonedeveloper ...   # some of them
```

Each test is built the way the game is (clang, libc++) with AddressSanitizer, UndefinedBehaviorSanitizer and leak detection. Shared sources compile once and the tests run in parallel; `JOBS=n` sets how many run at once (a quarter of the cores by default). Logs are written to `$TMPDIR/sc4-tests/`. See [[Testing]].

## Windows and macOS

- Windows is cross-built from Linux: `packaging/build-windows-release.sh VERSION` builds the game with llvm-mingw in a
  container and makes the installer and the zip. It needs podman only.
- macOS is built on a Mac: `packaging/build-macos-release.sh VERSION` makes the universal app (Apple Silicon and Intel)
  and the .dmg; its header lists what to install first. The `macos-release` GitHub workflow runs the same script.
