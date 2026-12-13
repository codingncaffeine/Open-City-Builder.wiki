# Modding

Open City Builder reads the same plugin files as the original game, and it also has built-in versions of popular mods that you switch on in the game.

## Plugin folders

Plugin files (`.dat`, `.SC4Lot`, `.SC4Desc`, `.SC4Model` and the other database files) load from three folders, in this order:

1. `Plugins` in the game folder, the installed copy the launcher found or you picked. For the Steam edition that is `steamapps/common/SimCity 4 Deluxe/Plugins` in your Steam library; for the GOG edition, `Plugins` in its install folder.
2. `~/SimCity 4/Plugins`, only if it exists. Mod installers written in Java, such as the Network Addon Mod's, install here on Linux when you keep their default location.
3. `~/.local/share/open-city-builder/SimCity 4/Plugins` (or `$XDG_DATA_HOME/open-city-builder/SimCity 4/Plugins`), your own Plugins folder. It loads last, so its files win over the other two.

Put mods you download by hand in the third folder. It is always writable, Steam's "verify integrity of game files" never touches it, and it keeps your mods apart from the game's own files. On a Steam Deck it is `/home/deck/.local/share/open-city-builder/SimCity 4/Plugins`, the same for the AppImage and for any other Linux install.

Open City Builder never creates the second folder.

### Windows and macOS

- Windows: `Plugins` in the game folder, then `Documents\SimCity 4\Plugins`, the folder the original game uses, so an existing mod collection loads as it is.
- macOS: `Plugins` in the game folder, then `~/Library/Application Support/Open City Builder/SimCity 4/Plugins`.

## DLL mods

Windows DLL mods are not loaded as code. The game carries the behavior of the popular ones itself, and switches it on when
you put the DLL file where its instructions say, at the top level of a Plugins folder, the same as on Windows: `NAM.dll`
(the Network Addon Mod), `SC4SIM.dll` with its `SC4SIM.ini` (the Colossus Addon Mod), `memo.submenus.dll`,
`memo.transparent-texture-fix.dll`, `memo.lua-sandbox.dll`, `SC4QueryUIHooks.dll`, `_SC4LuaExtensions.dll` and
`CustomBudgetDepartments.dll`. Other DLLs are ignored. Without any of these files the game plays as the retail one.

## The Network Addon Mod

Install the Network Addon Mod with its own installer, from its authors' site, and keep the default install location. The game finds it on the next start. Open City Builder does not include any of its files.

## Built-in mods

The Mods button in Play Options opens a list of the built-in mods by category: Fixes, City, Transportation and Cheats. Each one is off until you tick it, and mods with an amount have a slider. Auto Save, also in Play Options, saves the city every 5 to 60 minutes while the game runs.

The typed cheat codes of the original keep working.

## Planned

- More built-in mods; see [[Roadmap]].
- Import your own buildings and props from open formats, and a mod manager.
- Developer tools carried over from earlier phases: a lot editor, a property view, a Lua console, and debug displays.

Related plans: phase 12 makes replacing or adding buildings, props and textures easy, from a model, a picture and a
short text file, with every step documented. Bigger maps (512x512 cities) are already a built-in mod.

The text-based rules the game already reads, such as the Graphic Options rules, are described in [[Graphics Settings]]. See the [[Roadmap]] for the order of the work.
