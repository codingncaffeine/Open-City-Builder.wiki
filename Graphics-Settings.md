# Graphics Settings

This page describes the Graphic Options dialog and how its choices reach the renderer. The dialog is the original's own, ported as `cSC4VideoPreferencesWinProc`. The machinery behind it is the configuration rule manager, `cSC4ConfigRuleManager` (`native/src/sc4/ConfigRuleManager.cpp`), with the Linux machine information in `native/src/app/NativeConfigInfo.cpp`. F9 opens it in the city view (see [[Keyboard Map]]).

## The dialog

Rows with three choices (Low, Medium, High):

- Visual effects
- Cars and sims
- Shadows
- Texture quality
- City detail
- Building draw speed

Check boxes:

- Clouds and fog
- Waves
- Color cursor
- UI translucency
- Variable speed automata

Other choices:

- Resolution (four choices, offered by the host so they fit the display; the original's fixed list from 800x600 to 1600x1200 does not suit modern windows)
- Display: Windowed, Borderless fullscreen, or Fullscreen with one of the display's modes (in place of the original's Color Quality, since the game always draws in 32-bit color)
- Renderer: Vulkan, OpenGL or Software (see below)
- Effects: Ambient Occlusion, Sharpening, Color Grading and Bloom, each off unless the player ticks it (see below)

The original's choices are stored in the video block of the saved preferences. Accept writes the block, saves the preferences, and has the application apply it. The choices this port added (Display, the Vulkan or OpenGL renderer, Effects) are kept in `display.conf` in the settings folder instead, so the preferences file stays as the original writes it. Some changes only take effect at the next start (renderer, resolution, city detail, UI translucency, color cursor); when one of those changed, a restart notice page appears before the dialog closes. Display and Effects apply as soon as Accept is pressed. Cancel leaves the preferences alone. Default Settings loads the automatic choice described below.

## The rules file

At start the game reads its own rules file from the player's game data, `Graphics Rules.sgr`. That file includes a second one, `Video Cards.sgr`, which names graphics cards by their PCI vendor and device ids. Both are parsed with the game's script command language (see [[Architecture]]). The game's data is never changed and nothing from these files is stored in this repository.

The file defines two kinds of things.

- Option groups. Each group (visual effects, cars and sims, shadows, clouds and fog, waves, cursor, translucency, city detail, texture quality, building variety, building draw speed, and others) has a list of settings, and each setting is a set of render properties with values. For example, the shadow setting sets a shadow quality property and a shadow height threshold, and the city detail setting sets the model size cull (`renderModelThreshold`). The visual effects setting sets particle properties.
- Rules. A rule is a block with conditions and consequences. Conditions test the machine information (flags such as hardware driver, texture compression, and backing store; text such as the card name, matched with wildcards and ignoring case; numbers that must be at least or at most a value). A rule can require all of its conditions or, with a switch, any of them. Consequences are render properties to set and `option` lines that pick the automatic setting of an option group.

## How rules are applied

Rules are read in order and nest. A rule whose conditions hold applies its properties and records its option lines. A full rule that applied ends its level, so its later siblings are skipped; a partial rule does not end the level. A rule that fails skips its nested rules. The effect is a cascade: a standard rule sets a baseline, and partial rules nested in it raise individual groups when the machine has enough memory, CPU speed, or a fast card.

If the rules file cannot be parsed, a small built-in fallback applies instead: software rendering turns off clouds and fog, shadows, decals, and the second texture stage, and hardware rendering keeps all but the second stage, which a card with two texture stages gets back.

## Automatic settings and saved choices

On the first start, and whenever Default Settings is pressed, each option group's automatic setting comes from the rules, decided by the machine information. The game applies each automatic setting by running that setting's property lines against the render properties, which is how, for example, the shadow choice becomes a shadow quality and a height threshold, and the city detail choice becomes a model size cull.

After the first start, the choices the player saved decide. A saved choice is applied the same way as an automatic one, by running that setting's property lines.

The player's own `Graphics Options.sgr` in the user data folder is read after the rules file, so what it says can add to or change what the rules set. This file is optional.

## Machine information

The rules test these values. On Linux they are gathered as follows.

| Information | Source |
|---|---|
| Graphics card name, driver vendor, driver version | the OpenGL renderer, vendor, and version strings; on Vulkan, the device name, the vendor named the way OpenGL drivers name it, and the driver version |
| Card PCI vendor and device ids | the display device under `/sys/class/drm` (the boot display card, else the first card) |
| Video memory | the amdgpu total VRAM figure from `/sys/class/drm`, else the NVIDIA or ATI memory-info OpenGL extensions (on Vulkan, the device's largest local memory heap); when none is available, the system memory is used, as the original counted shared memory in |
| System memory | the operating system's memory totals |
| CPU speed | cpufreq, else `/proc/cpuinfo` |
| Screen size and depth | the screen metrics the application reports |
| Texture units | the OpenGL context's or Vulkan device's limit, capped at 8 |
| Texture compression | whether S3TC (OpenGL) or BC (Vulkan) textures are supported |

The PCI ids let `Video Cards.sgr` name the card, and the rules see that name as the card identity (the vendor and card name joined, or just the OpenGL renderer string when the card is not listed).

Nothing about the machine is sent anywhere. The information is read locally and used only to pick settings.

## What this means for common cards

The rules treat a card as fast when its identity matches the fast-card entry. An AMD or NVIDIA renderer name matches that entry, and such a machine gets the High choices where its memory and CPU speed also pass the thresholds. Other cards, such as Intel graphics or software rasterizers, take the standard hardware path, which mostly lands on Medium or Low depending on memory and CPU speed.

## The renderer choice

The game draws through one of two graphics drivers that behave the same way: Vulkan or OpenGL. Both draw every frame into a picture of their own and then scale it into the window.

- Vulkan is used when nothing was chosen and the computer has a Vulkan device that can run the game (Vulkan 1.1, DXT texture support). If Vulkan cannot start, the game uses OpenGL and the session log says why.
- OpenGL needs version 3.3.
- Software draws with Mesa's CPU renderer through OpenGL, and the game reports itself as unaccelerated, as the original's software driver did, so the rules pick the software settings.

macOS always uses OpenGL.

## Effects

The effects are additions of this port; the original had none of them. Each one is off unless the player ticks it, so the game looks as it always did. They apply to the city view only: windows, panels and text drawn over the city are never changed.

- Ambient Occlusion darkens creases and corners where buildings meet the ground or each other, worked out from the depth of the scene.
- Sharpening brings out detail, less so on edges that already have strong contrast, so it does not add halos.
- Color Grading adds a little contrast, saturation and warmth.
- Bloom lets the brightest parts of the city glow softly.

They work with both renderers. Tools that inject effects from outside the game (ReShade and similar) are not needed for these, though they keep working with the Vulkan renderer.

## Windows and macOS

The Windows and macOS builds read the card's name, driver and video memory from the renderer in use, as Linux does. The PCI ids come only from Linux's `/sys/class/drm`, so on Windows and macOS the rules know the card by its name alone. The macOS build uses OpenGL.
