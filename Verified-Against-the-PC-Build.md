# Verified Against the PC Build

The PC build of the game (the GOG release, version 1.1.641) is the reference for every behavior question in this project. This page lists things that have been checked against it directly, and how. It grows as more checks are made.

Three kinds of check appear below:

- Identical data: a table of numbers the port uses was searched for in the PC program file, and the same bytes were found there.
- Same code: the PC function was read instruction by instruction next to the port's function, and every branch and formula matches.
- Same result: both builds were run on the same input and their output was compared (pictures, saved files).

## The Steam and GOG releases

Both releases carry the same game, version 1.1.641, linked on 2010-06-11.

- The program: every section of the Steam copy's program file (code, data, resources) is identical to the GOG copy's, byte for byte. The Steam copy adds one section, Steam's DRM wrapper, which starts first and then runs the same program. Everything on this page checked against the GOG program therefore holds for the Steam program too.
- The game data: all shared files are identical, byte for byte, apart from the graphics rules. The other differences between the installs are installer and launcher files, and how the language files are laid out. The Steam English language file is identical to the GOG one.
- Graphics Rules.sgr differs in two rules. GOG matches the rule for old Radeon cards (slow partial depth copies) against `*ATI*` where Steam matches `*Radeon*`, and GOG adds `AMD*` to the cards that get the higher default settings. With the Steam file, a modern AMD card is not counted as a fast card and starts on lower default settings, and a card whose name contains a number such as 7900 or 9700 can fall under the old Radeon rule. The port reads the rules file from the player's own game folder, so it follows whichever release the player has.

## Camera and zoom

- Pixels per map cell at each zoom level: 8, 16, 32, 73 and 146. Identical data: the same five numbers appear four times in the PC program file.
- Camera angles: a turn of 22.5 degrees at every zoom, and a tilt of 30, 35, 40, 45 and 45 degrees from the farthest zoom to the closest. Identical data: both tables sit next to each other in the PC program file with the same values.

Together these fix the size every model has on screen at each zoom, so the city is drawn at the PC game's scale.

## Which model a building uses

- The table that picks a model's detail level for each zoom (three rows, chosen by the Graphics Rules' model detail setting). Identical data: the same fifteen numbers are in the PC program file.
- The Graphics Rules setting that chooses the row is read from the same render property and limited to the same range. Same code (the PC model maker's start-up, 0x00494800).
- The model ID for a zoom and rotation, for all six ways a building can list its models: one model, a base ID plus steps for rotation and zoom, a list per zoom and rotation, a list per zoom, buildings made of several placed models with their offsets, and models chosen by orientation. Also the per-zoom visibility mask, night models, and the lit and state variants. Same code (0x00496830 and 0x00496c90).

## Region screen

- The region screen's 3D renderer is set up in the PC build's order and with its settings: graphic system, viewport size, driver, camera, camera control, transparent background, map scale, and the regional terrain view as its first view object. Same code (0x007acc90).
- The map tiles and the terrain view are drawn by the PC build's classes, ported from its functions. Same code (0x007b2770, 0x007b28b0, 0x007ab630 and their neighbors).
- The camera target and the tile positions follow the PC arithmetic, including a subtraction that the decompiler's output leaves out and only the instructions show. Same code (0x007ac1a0, 0x007b3030).
- Same result: the region screen drawn by the new renderer was compared pixel by pixel with the previous build's picture. No map pixel differs by more than a trace; the drifting clouds make up the rest.

## Saved cities

- The PC game opens cities saved by the port, and a whole region the port made from a height picture, and plays them.
- Same result: opening a city and saving it again without playing gives back the same records, and a run repeated on the same city for the same number of days produces the same save file.
- Same code: the four functions that write a building's budget settings (PC 0x00691050, 0x00691100, 0x00692d50, 0x006911d0) give the building a property of its own before writing, so the shared building description is never changed. The port does the same, and a reopened city's power plant keeps its funding.

- Same code: the function that writes a save's objects (PC 0x005d3de0) writes them a class at a time, in rounds. An object that is first referenced while other objects are being written goes into a later round, which reopens its class's record and adds to the end of it: the stream open (PC 0x005d2410) moves to the record's end when its last argument is false, and starts at the beginning only for the class table. A record that was already compressed is unpacked before it is added to (PC 0x00971178, 0x0096e6f4). Each object is stored with its size and a checksum of up to its first 250,000 bytes (PC 0x005d2f60). The port does all of this the same way.
- Same code: the police simulator reads both of its jail lists directly into the lists it uses while the city runs and writes them back from those same lists, and the fire and police simulators write their live station lists, so a save always lists the buildings that exist when it is made (PC 0x006e04e0, 0x006e03f0, 0x006f5850, 0x005db3c0, 0x005daff0). A jail is only added to the funded list when its budget item's department exists (0x006e1db0), and a jailbreak keeps a reference to its jail until the jailbreak ends (0x006e1b62).
- Same code: when a crime is read from a save, it keeps the lot it was saved with (PC 0x006a05e0).

### Prop pox

Prop pox is the community's name for props vanishing from a saved city, usually after plugins that change the game's own props were installed. The fix most players use, SC4Fix, replaces one PC function, the object writer at 0x005d3de0, with its own version. Read side by side, the two do every step above the same way. The difference is in how they walk their lists: the PC function looks up the next class and the next object before it writes the current one, and SC4Fix looks them up afterwards.

Open City Builder's writer looks up the next object after each write, keeps every object it is saving referenced until the save has finished (an object cannot be freed and another made at its address mid-save), and numbers objects in the order they are written. A prop's saved data does not depend on its building description, so a plugin that changes a prop cannot change how an already saved prop reads back. A test writes 40 objects of one kind, closes and compresses their record, then adds one more from another object's write, and checks that every object reads back with its values.

The PC game was then run with the trigger players usually describe: a plugin that gives one of the game's own props (exemplar 0x69ad0000, used 118 times in the Rush Hour Tutorial) a time-of-day window, as timed-prop mods do. The city was opened, played at full speed, saved through the game's own Save button, closed and reopened, four times. The plugin was in effect: props of that kind placed during play were saved with its 8:00 to 20:00 window. The prop record was stored compressed in every save. In all four saves every object's stored checksum matched its bytes, every record's objects ran exactly to the record's end, and the object count the save lists for each of its 128 kinds matched the objects in that kind's record. Each save also opened again in the PC game. Prop pox did not appear in these runs, so this page cannot say what causes it in the PC game. Open City Builder's writer differs from the PC function only in the order described above, and the test above covers that path. Same result (both builds run).

## Garbage and terrain

- Recycling centers are ranked and weighted by their current recycling capacity (the center's recycling percentage times funding times its age curve), and a center without power stays in the list with no capacity. Same code (0x006e6da0, which calls 0x006e3720 three times through the simulator's table of functions).
- Garbage goes to waste-to-energy plants before incinerators. What the plants take is counted as "converted to energy" and "incinerated", and at month end each total goes to its own last-month figure and graph. Same code (0x006e3820 and the monthly pass 0x006e7b60).
- When the terrain resets its water depths to the sea level (a new city's terrain, a sea level change, water erosion), the surface water's own depths are reset with it. Same code (the calls to 0x0073d180 from the terrain's Create, SetSeaLevel and DoWaterErosion).

## Network Addon Mod

Open City Builder does what NAM.dll does on Windows itself, from the DLL's published source, when a file named NAM.dll is in the Plugins folder. These checks compare it with the PC game running NAM 50 and the real DLL.

- Crossings: a road, a diagonal road and a one-way road were drawn across each other in the same empty city in both builds. The PC game's save, opened in Open City Builder, holds the same piece, rotation and edge connections on all 27 network cells as Open City Builder's own drawing. Same result (both builds run).
- Missing-DLL advice: NAM 50 advises players whose DLL is not the version it expects. With DLL 1.3.1 the PC game shows no such advice after establishing a city; with 1.4.2 it does. Open City Builder reports the version NAM 50 expects, so the advice stays quiet as it does with 1.3.1. Same result (both builds run).
- Bridge far abutment clearance: with the DLL, a bridge may end one cell from an existing road (the bridge joins the road in a T); without it, the bridge is refused, as in the unpatched PC game. Same code: read from the DLL's source; checked in Open City Builder with and without the DLL.

## Scripted commands

- Every command name and ID the PC build registers for scripts matches the port's: the three command objects (0x005c48e0, 0x005c45a0, 0x005c3fe0), the city (0x0045bd20), the region screen (0x007b1900) and the building simulator (0x0069d240). Same code: each name and ID was read from the PC start-up code.
- The answers of the three command objects (0x005c8b30, 0x005c5380, 0x005c7180) and of the city's seven commands (0x0045c1a0), including which parameters each reads and when it answers with an error status. Same code.
- Placing a building by script (0x0069cd8b) reads the building type and two numbers and hands them on as the PC build does, including where the second number goes. Same code.

## Controls

- The three speed buttons and the pause button are redrawn only when the simulator reports a pause or speed change, or when a speed button is pressed, and the view takes its simulator only after the city has started. Same code (0x007e59b0, its callers 0x007f53c0 and 0x007f1c10, and 0x007ed0f0).
- The Route Query button runs the traffic query command and is enabled when the city is established. Same code (0x007f4690, 0x007ebf30, 0x007edeb0).
- Clicking the 24-hour clock does nothing; the PC build reads that button only for its hover tip. Same code (0x007ea810, and no case for it in 0x007f4690).
- The Game Options dialog saves the preferences when it is accepted, and its Reset Tutorials button asks first and then resets the tutorial cities. Same code (0x0076b110).
- On the region screen, clicking the button of the open panel closes the panel and leaves all three panel buttons unpressed. Same code (0x007abdf0).
- A button or a list box with the keyboard focus passes on the keys it does not use, and the answer of the window it passes them to decides whether the key goes further up, so Escape still reaches the city view. Same code (0x009b16b0, 0x009b1722, 0x009ced39).
- After the Move In dialog of My Sim closes, the keyboard focus goes back to the window that had it before, and Escape then ends the move-in tool. Same code (0x0076e830, 0x00775cc0).
- While the view keeps moving (a held scroll, the U-Drive-It camera) the city's clock stands still until the view settles, then runs on. Seen in the PC build itself: edge-scrolling the Rush Hour Tutorial at full speed held the date for 15 seconds, while 20 seconds without scrolling moved it 10 days. Same code (the view's pause on scroll steps and camera moves, and the model loader's pause per load, 0x0048dae0 and 0x0048e170). The built-in mod City Keeps Running While the View Moves turns this off.
- After a zoom change the model loader starts from the area on screen (the view's ground rectangle and its centre), so the buildings in view get the new zoom's models first. Same code (0x0048f660).
- A held key's auto-repeats reach the windows marked as repeats, and a driving vehicle ignores them. Same code (0x0098b6e0, 0x00566c60).

## Host answers (phase 17)

- A neighbor deal reports each change of its amount, cost or state at once, and the monthly deal pass stamps an active deal with the current date, keeps a suspended or frozen deal until its suspension date plus the suspend (and freeze) days, and renews an expired deal for its old term starting that day. Same code (0x006cf5c0, 0x006cf960, 0x006d0e50).
- While a road is dragged, a lot is placed or a city loads, keyboard input waiting in the queue is thrown away: typed characters and complete key presses go, held keys and lone key releases stay. Same code (0x009da98d, the canvas's 0x0098cdb0).
- With Translucency off in the graphics options, window pictures load from their opaque versions where the game has one. Same code (0x006027c0, the render property preferOpaque).
- Tunnel portals and bridge pieces are lit once when they are laid, from their vertex normals and the city's light. Same code (the network piece's FlipAndLight and the model processor's LightModel).
- Advisor scripts placed as loose .lua files in the data or plug-in folders replace the game's script of the same name; a file that names no existing script is not used. Same code (0x005fc510, 0x005f8bb0).

- The DrawPaths cheat (with the debug switches on) draws every road and track piece's paths as colored lines with arrowheads, and HidePaths removes them. Same code (0x00542f50, 0x00542fc0, the cheat at 0x0050dd40).
- With -NetCommandGenerator:on the game takes commands over TCP, as a plain line or an HTTP POST, and answers with the result. The PC build writes its port number unswapped, so it listens on port 50020. Same code (0x0081e880 to 0x0081f450, 0x0081e7d0).
- Importing Sims reads the families The Sims exported (UserData folders, Export/*.pub), takes each member's name, gender, sign and face, and lists them in MySims.dat. On Linux the game finds The Sims in the Wine prefix's registry, the way the PC build reads the Windows registry. Same code (0x0043b200, 0x0043bc40).

## What the PC build runs, the port runs (phase 18)

The PC build and the port were run through the same scenarios with function coverage on; each function the PC build ran
and the port did not was traced to its caller in the PC code. The ones that were gaps:

- Every random number the game draws comes from the same generator as the PC build's C runtime (seed 1, multiplier
  0x343fd, increment 0x269ec3, results 0 to 32767). Same code (0x009efb9f).
- Ambience scores read their "version 7" line the way the PC build splits it, so the ambience music layer plays. Same code (0x0094606f).
- The configuration log `<computer name>-config-log.txt` is written at start-up with the same sections and lines as the
  PC build's (machine information, rules applied with their options, Graphic Options, render properties), CR LF line ends. Same code (0x007d18e0, 0x007cef40, 0x007d10b0, 0x007ce260, 0x009306de).
- Particles meet the terrain below the altitude of the nearest grid vertex, which is 0 outside the city. Same code (0x005b8dc0, 0x00741420).
- The high-wealth decay of residential buildings reads the diffused pollution values, not the pollution sources. Same code (0x006f7ff0, 0x006e37e0).
- Still effect models flagged for lighting take the time of day's vertex colors. Same code (0x005add50, 0x00803e10).
- Hit track players refresh volume and pan at the end of every patch update. Same code (0x0093b9ae).
- The city-planning advisor computes the same 17 variables the PC build's does. Same code (0x00412530).
- Plugins load in the PC build's order: a folder's files, then its subfolders. Same code (0x0097e92d, 0x0091bd88).
- A lot base texture cell that isn't on a locked lot is drawn by the terrain view using the terrain's own four vertices, including their current lit color. Cells outside the terrain's draw region are only drawn during a view update with reason 8. Same code (0x005e0200, 0x00752940).
- The terrain view's overlay managers 2 and 3 are the dynamic ones, which are left out of the region view picture, and model shadows are added to manager 0. Same code (0x0075c6bc, 0x004918d9).
- The lighting manager gets the season month from the weather simulator, which shifts it by six months in the southern hemisphere, and then subtracts one. Same code (0x007d9df0, 0x00725680).
- Numbers passed in by advisor scripts are converted to a 64-bit integer and the low 32 bits are used, so ids above 0x7fffffff aren't truncated. Same code (0x009eef04, called at 0x00409aad, 0x0040a963, 0x0040b7b4, 0x0040ad66).
- The holiday snow starts on December 25. Same code (0x00593db4, 0x00593dc2).
- Demand isn't exported for a developer unless its last build day is earlier than today. Same code (0x006a913c).
- The funded share of a cost is calculated in single precision, because the PC build sets its floating-point unit to single precision at startup, so 70% of 10 comes out as 7 rather than 6. Same code (0x006a9a20, 0x006ab170, 0x0045236c, 0x008929e0); the PC build's own instructions were also run natively at each precision to confirm it.
- A welding spark on a building site draws one random coordinate along its side and then its height. Same code (0x005cfe20).
- The toolbar's date is written by the language manager in its numeric layout, which is "3/8/19" in English. Same code (0x007ea6e0, 0x00928699); a screenshot of the PC build shows the same text.
- Advisor popups and the budget warning ask whether a dialog is safe right now and whether popup dialogs are turned on. Same code (0x007634b5, 0x007f6396, 0x005f9000, 0x005f9090).
- When a city has loaded, the city view goes behind the other windows of its parent and its flag 0x800 is cleared. Same code (0x007ed0f0).
- A file copy either finishes or fails, and a move fails when another file already has the new name. Same code (0x0091a2f9, 0x0091a225).
- Cities that fit no tile are moved to the Downloads region, a region's cities are loaded, and a city is imported in the PC build's order of steps. Same code (0x004a51c0, 0x004a6330, 0x004a7200).
- A prop is switched on when the last of its four timers allows it and its chance draw passes, and switched off when a timer stops allowing it. A prop without a power timer gets its power bit when it is made. Same code (0x005eca50, 0x006f4013).
- Decals and shadows are drawn with the terrain's own triangles, on land and on water. Same code (0x00735720, 0x00752b48).
- The amount of garbage a burner takes is rounded down, and the landfill's is rounded to the nearest whole number. Same code (0x006e3905, 0x006e39c0, 0x006e3b03).
- During a screen shake the stored picture of the city is copied from its place at rest to the shaken place. Same code (0x007c38d0, 0x007c2ac0, 0x007ca868).
- A picture tiled over the screen is not drawn into the strips that a scroll uncovers, so they keep the old picture until the view is next drawn in full. Same code (0x007c3f80) and same result: both builds were run with the same picture and the same scroll.
- An extended zone street places each cell of a run before its end, and then the end cell once. Same code (0x0072a596).
- Unloading the models outside the view ends by asking the resource manager to free what is no longer used. Same code (0x00492706).
- The three buttons of the day / night menu set the clock's mode. Same code (0x007f5154, 0x007e70c0).
- A deposit tests the sign of the balance before it caps the result at the largest value. Same code (0x00690170).
- Targa and GIF pictures are read the way the PC build's image library reads them, including Targa color maps and a GIF's transparent index. Same code (0x00a09be0, 0x00a09d80, 0x00a0a4a0, 0x00a0a600, 0x00a08160, 0x00a07d30, 0x00a08270, 0x00a07be0, 0x00a076b0).
- The rows of an interlaced GIF are placed by the PC build's own walk over the four passes. A row that this walk puts below the picture is dropped instead of written. Same code (0x00a07be0).
- The models that change every frame are drawn from three sorted lists: the plain ones, nearest first and with their own sort value; then the ones that go behind them; then the ones lit from within, such as traffic lights and headlight beams. The last two lists are drawn farthest first and by depth alone. A model's depth takes half of its box as a positive amount along every axis. Same code (0x007c7830, 0x007c2eb0, 0x007c7510).
- The ambience manager walks the occupants near the camera with its own filter of seven kinds of occupants. Same code (0x004eac8d, 0x004e8300).
- A command of the city view reads its parameters from the first of its two parameter sets: the lot to place, and the flags of the save, region and quit commands. Same code (0x007f1c10, 0x007f53f0).
- After a save at the closest zoom the view is one step further out, and one step in brings it back. Same code (0x005ddec0, 0x007cde60) and same result: the PC build was run, saved at the closest zoom, and its view compared before and after.
- A link in an advisor's message that hands over a tool sends its command to the city view's message filter. Same code (0x0040c8b0, 0x007f3e9a).
- When a save starts, the model maker hears about it before the city does, so the region pictures are drawn with the models meant for the farthest zoom. Same code (0x00494857, 0x0045bd3f, 0x0045b96d).
- Accept and Cancel in the department, ordinance and neighbor deal windows are 180 by 30 pixels, and so is the frame around each of them. Same code (0x007893a5, 0x0077d33f, 0x007818b6).
- A request to close a dialog waits in a queue until that dialog's own loop takes it, even if the request came before the loop started. Same code (0x009da84f, 0x009da88f, 0x008795bd).
- When a followed Sim is on the road, the camera follows their car or walker. A Sim who has just moved in is followed from the start. Same code (0x00435716, 0x0043574b, 0x0042e2ae).

## Every PC function accounted for

All 14,711 functions of the PC build that carry no name have been identified and tied to the port's code, or answered with a reason. How that was done is on [[Identifying Functions]].
