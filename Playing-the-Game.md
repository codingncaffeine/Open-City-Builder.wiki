# Playing the Game

Everything a player needs: what to have, how to install, how the first start finds your game, where your files are, and
what to send when something goes wrong.

## What you need

Your own installed copy of the original PC game, version 1.1.641 (the current digital edition): the GOG edition, the
Steam edition, or a disc install. On Linux it is usually installed through Steam (Proton), Lutris, Heroic, Bottles or plain
Wine; any of these works. Open City Builder only reads that copy and never changes it. The Mac edition's data is not
supported: on a Mac, use the Windows release from Steam or GOG.

## Installing on Linux

The latest pre-release, on the [Releases](https://github.com/codingncaffeine/Open-City-Builder/releases) page, has:

- the AUR package `open-city-builder-bin` (Arch and its relatives),
- a `.deb` for Debian 12 and later and Ubuntu 22.04 and later (`sudo apt install ./open-city-builder_VERSION_amd64.deb`),
- a tarball for other distributions (unpack it anywhere and run `open-city-builder`),
- an AppImage, one file that needs nothing installed, made for the Steam Deck.

To build it yourself instead, see [[Building on Linux]].

## Installing on Windows

Run `open-city-builder-VERSION-windows-x64-setup.exe`. It installs for your user only and needs no administrator rights;
it adds a Start menu entry and an "Open City Builder Folders" entry that opens the launcher window. Or extract the zip
anywhere and run `open-city-builder.exe`. Windows 10 and 11, 64-bit.

## Installing on macOS

Open `open-city-builder-VERSION-macos-universal.dmg` and drag Open City Builder into your Applications folder. It is one universal app:
it runs natively on Apple Silicon (M1 and later) and on Intel Macs, macOS 13 and newer. The app is not notarized, so
the first time, Control-click it and choose Open. Your copy of the game can be in a CrossOver or Whisky bottle, a Steam
library, or any folder you pick.

## Steam Deck

1. In Desktop Mode, download the AppImage and make it executable (right click, Properties, Permissions, "Is executable").
2. Start it once from Desktop Mode; it finds the game in your Steam library, on the internal drive or the SD card.
3. To play in Game Mode, add the AppImage to Steam as a non-Steam game (Steam, Games, "Add a Non-Steam Game to My
   Library").

### Controls in Game Mode

In Desktop Mode the trackpads work as the mouse. In Game Mode, Steam gives the game a gamepad layout, so pick the mouse
template once:

1. Select Open City Builder in your library, without starting it.
2. Select the controller button on the right side, next to the cog.
3. Press **B**. The template list opens.
4. Pick **Keyboard (WASD) and Mouse**.
5. Back out of the settings and play.

With that template:

- the right trackpad is the mouse,
- the right trigger is the left click and the left trigger is the right click,
- the left trackpad is the scroll wheel: it zooms in and out.

## The first start

Start **Open City Builder** from your desktop's menu (or run `open-city-builder`). The launcher looks for your copy:

- in every Steam library, including extra library folders and a Steam Deck's SD card,
- in the Wine prefixes of Wine, Lutris, Heroic, Bottles and PlayOnLinux, and in Heroic's GOG installs,
- on macOS, in CrossOver and Whisky bottles too, and on Windows, in the Steam, GOG and disc install entries.

It only looks in those launchers' own folders, only reads them, and never searches the rest of your disk. Nothing starts until
you pick a copy.

If it finds one copy, select it and press **Play**. If it finds none, press **Browse...** and pick the game's folder, the
one that holds `SimCity_1.dat`. From then on the game starts straight away.

The launcher uses the game's own dialog fonts, read from your copy, so it looks like the game's dialogs.

### Changing the game folder or the save folder

Open the launcher window: right click Open City Builder in your desktop menu and choose **Game and Save Folders**, use the
**Open City Builder Folders** entry in the Windows Start menu, or run `open-city-builder --choose-game`. The launcher opens
with every copy it finds.

The **Saves** row shows where your regions, cities, plug-ins and the game's settings are kept; its tooltip shows the default
folder. **Change...** picks another folder with your system's folder picker and **Default** goes back. The game uses the new
folder from its next start. When the new folder has no regions yet, **Copy My Files There** copies everything from the old
one (files already in the new folder are kept, and the old folder is left as it was).

### Autosaves

With **Auto Save** on in the game's Play Options, the game saves the city you are playing every few minutes of play (not while
the game is paused or a mouse button is held). Each autosave is a file of its own in the `Autosaves` folder of the save
folder, one folder per region, named after the city and the time it was made; the last five of every city are kept. Your own
saves are never written over: leaving a city without saving still leaves it as you last saved it.

To go back to an autosave, open the launcher window and press **Autosaves...**. It lists the autosaves, newest first. Choose
one and press **Restore** twice: the autosave becomes the city's save, and the save it replaces is kept in the same list
(marked as your save), so a restore can be undone the same way. Restore with the game closed. A city renamed or deleted since
the autosave is not restored, since that would put a second city on its region tile.

If the game stops with an error while starting, the launcher window comes back and shows the end of the session log. After a
crash, the next start opens the launcher with a note about it instead of starting the game again.

## Where your files are

The save folder is the default below unless you chose another one in the launcher.

| What | Where |
| --- | --- |
| Saved regions and cities, preferences | `~/.local/share/open-city-builder/SimCity 4/` |
| Your Plugins folder (mods) | `~/.local/share/open-city-builder/SimCity 4/Plugins/` |
| Autosaves (the last five of every city) | `~/.local/share/open-city-builder/SimCity 4/Autosaves/<region>/` |
| Configuration log (hardware, the rules applied, the options) | `~/.local/share/open-city-builder/SimCity 4/<computer name>-config-log.txt` |
| Crash reports (the last 10) | `~/.local/state/open-city-builder/crash-<time>-<pid>.log` |
| Session logs (the last 10) | `~/.local/state/open-city-builder/logs/session-<date>-<time>.log` |
| Open City Builder's own settings (built-in mods, auto save, display mode) | `~/.local/share/open-city-builder/` |
| The launcher's choice of game and save folder | `~/.config/open-city-builder/launcher.json` |

`$XDG_DATA_HOME`, `$XDG_STATE_HOME` and `$XDG_CONFIG_HOME` move these folders when they are set. On a Steam Deck the
home folder is `/home/deck`.

### Windows and macOS

| What | Windows | macOS |
| --- | --- | --- |
| Saved regions and cities, preferences | `Documents\SimCity 4\` | `~/Library/Application Support/Open City Builder/SimCity 4/` |
| Plugins folder | `Documents\SimCity 4\Plugins\` | `~/Library/Application Support/Open City Builder/SimCity 4/Plugins/` |
| Autosaves | `Documents\SimCity 4\Autosaves\<region>\` | `~/Library/Application Support/Open City Builder/SimCity 4/Autosaves/<region>/` |
| Crash reports | `%LOCALAPPDATA%\Open City Builder\crashes\` (with a minidump) | `~/Library/Logs/Open City Builder/` |
| Session logs | `%LOCALAPPDATA%\Open City Builder\logs\` | `~/Library/Logs/Open City Builder/logs/` |
| Open City Builder's own settings (built-in mods, auto save, display mode) | `%APPDATA%\Open City Builder\` | `~/Library/Application Support/Open City Builder/` |
| The launcher's choice of game and save folder | `%APPDATA%\Open City Builder\launcher.json` | `~/Library/Application Support/Open City Builder/launcher.json` |

On Windows the default save folder is the one the PC release uses, so its regions and cities show up as they are.

## Mods

Put mods you download by hand in your Plugins folder (above). The Network Addon Mod installs with its own installer. The
full list of plugin folders and the built-in mods are on the [[Modding]] page.

## Reporting a problem

Open an issue on the repository. In the launcher, **Diagnostics...** saves the session logs, crash reports and the
configuration log in one zip, with your user name, computer name and home folder replaced; attach that zip, and say what you
were doing and which edition of the game you have (GOG, Steam or disc). Without the launcher window, `open-city-builder
--diagnostics FILE.zip` writes the same zip.

The launcher's **Logs Folder** button opens the folder the logs are in; on Linux it is hidden, so in a file manager turn on
hidden files (Ctrl+H in Dolphin) and open `.local/state/open-city-builder`.

A session log starts with the version, the build, the operating system, the processor, the memory and the graphics driver,
and lists any errors the graphics driver reported.

A crash report lists the fault, a backtrace and the game's last actions before the crash.
