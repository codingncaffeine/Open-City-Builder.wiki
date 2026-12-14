# Building on Linux

## You need your own copy

The repository holds no game data, art, sound, text, or executable code from the original. To play, you need your own copy of the PC release (version 1.1.641, the current digital edition). The build reads that copy's data folder and never changes it. The Mac edition's data is not supported.

## Dependencies

Needs clang with libc++, SDL3, libepoxy, FreeType, libpng, libjpeg-turbo, libmpg123, the Vulkan headers and glslang
(for the Vulkan renderer's shaders). FFmpeg is optional (the intro movies play when it is installed). The packages:

```bash
# Arch Linux
sudo pacman -S --needed git clang libc++ pkgconf tinyxxd sdl3 libepoxy freetype2 libpng libjpeg-turbo mpg123 vulkan-headers glslang ffmpeg
# Debian 13, Ubuntu 26.04
sudo apt install git clang libc++-dev libc++abi-dev pkg-config xxd libsdl3-dev libepoxy-dev libfreetype-dev libpng-dev libjpeg-dev \
  libmpg123-dev libvulkan-dev glslang-tools libavformat-dev libavcodec-dev libswscale-dev libswresample-dev libavutil-dev
# Fedora
sudo dnf install git clang libcxx-devel libcxxabi-devel pkgconf-pkg-config xxd SDL3-devel libepoxy-devel freetype-devel libpng-devel \
  libjpeg-turbo-devel mpg123-devel vulkan-headers glslang ffmpeg-free-devel
```

Debian 12 and Ubuntu 24.04 have no SDL3 package: install the Debian line without `libsdl3-dev`, then SDL3's build
dependencies and SDL3 from source:

```bash
sudo apt install cmake ninja-build libx11-dev libxext-dev libxrandr-dev libxcursor-dev libxi-dev libxss-dev libxfixes-dev \
  libxtst-dev libxkbcommon-dev libwayland-dev wayland-protocols libdecor-0-dev libegl-dev libgl-dev libdrm-dev libgbm-dev \
  libdbus-1-dev libudev-dev libasound2-dev libpulse-dev libpipewire-0.3-dev
git clone --depth 1 --branch release-3.2.30 https://github.com/libsdl-org/SDL.git && cd SDL
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSDL_TESTS=OFF && cmake --build build && sudo cmake --install build && sudo ldconfig
```

These steps are checked from a clean clone on Arch Linux, Debian 12 and 13, Fedora, and Ubuntu 24.04 and 26.04 by `packaging/test-source-build.sh`: each distribution's packages above, the build, the unit tests and a start of the game.

## Build and run

From the repository root:

```bash
native/scripts/build_linux_game.sh                # incremental; installs bin/open-city-builder-dev
bin/open-city-builder-dev /path/to/game/folder    # the install folder: its .dat files, Fonts/, Regions/ ...
```

The launcher (`bin/open-city-builder`: it finds your copy of the game, keeps the settings and starts the game) needs the
.NET 10 SDK:

```bash
dotnet build -c Release launcher/                 # installs bin/open-city-builder beside the game
bin/open-city-builder
```

`native/scripts/build_linux_game.sh debug` builds with AddressSanitizer.

The folder passed on the command line is the game's install folder. The game reads its `.dat` files, `Fonts/`, `Regions/` and the rules files from it. Your own settings (such as `Graphics Options.sgr`) are kept in a separate user data folder.

## Unit tests

```bash
native/scripts/run_tests.sh                         # every unit test, about three minutes
native/scripts/run_tests.sh sc4_zonedeveloper ...   # some of them
```

Each test is built the way the game is (clang, libc++) with AddressSanitizer, UndefinedBehaviorSanitizer and leak detection. Shared sources compile once and the tests run in parallel; `JOBS=n` sets how many run at once (a quarter of the cores by default). Logs are written to `$TMPDIR/sc4-tests/`. On clang versions whose UndefinedBehaviorSanitizer vptr check needs type information a test does not link (clang 14, 18 and 19 among them), `run_tests.sh` detects this and builds the tests without that one check; clang 21 and newer keep it. See [[Testing]].

## Windows and macOS

- Windows is cross-built from Linux: `packaging/build-windows-release.sh VERSION` (VERSION in numbers, such as 0.1.0) builds the game with llvm-mingw in a
  container and makes the installer and the zip. It needs podman, git and zip.
- macOS is built on a Mac: `packaging/build-macos-release.sh VERSION` makes the universal app (Apple Silicon and Intel)
  and the .dmg; its header lists what to install first. The `macos-release` GitHub workflow runs the same script.
