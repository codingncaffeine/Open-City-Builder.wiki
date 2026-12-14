# Identifying Functions

The PC build of the game has 14,711 functions that carry no name in any symbol source: 2.51 MB of code. This page describes how each of them was identified and tied to the native code, which tools were written for it and why, what did not work, and how the count moved. The work ran from 2026-11-30 to 2026-12-07 and ended with all 14,711 answered. Every count here is a count of PC functions, and the percentages below are steps along the way, not the current state.

## What an answer is

Each of the 14,711 functions has one row in a ledger (`re/names/win-ledger.tsv`, built by `tools/names/win_ledger.py`). A row is open until it has one of these answers:

- wired: the native code has a function for it, named by file and line.
- covered: the native code has no function of its own for it, but carries its code inside another function (an inlined helper, or a function the port merged into its caller). The covering function is named.
- ported: the native code had nothing for it, so it was written from the PC code during this work.
- compiler: code the compiler made, such as an adjustor thunk, a deleting destructor, or the tail of a catch block.
- replaced: library or platform code the port answers with a system library or its own layer (image codecs, FreeType, Win32 threads, the DirectX driver). Each such rule names what the port uses instead.
- unreached: nothing in the game can call it. Proven by walking the program from its entry point.
- not-needed: Windows-only or developer-only code, with a written reason. Every one of these is listed in `native/docs/NOT-PORTED.md` in the repository.

The ledger refuses some answers outright. An answer that names a function the port does not define is refused, and so is a rule that would cover a function already paired with native code, or an answer given to a function that has a name. These refusals were planted on purpose and checked each time the ledger was rebuilt (`win_ledger.py --check`).

## The structure pass

The first tools read only the program's structure, not the code inside the functions.

- Class tables. A function that sits in a slot of a class's virtual table belongs to that class. Its method name usually comes from the same slot in a base or sibling table. The port's own class layouts were dumped with clang (`-fdump-vtable-layouts`, about 2,900 classes) and aligned with the PC tables by their named slots. On functions whose names were hidden for the test, the alignment was right 1,451 times and wrong 7.
- Constructors and destructors. A function that stores a class table into its own object is that class's constructor or destructor.
- Owners. Each function was given an owner class from the table that holds it, the table it stores, or the one class whose methods are its only callers. MSVC keeps a source file's functions together, so named neighbors on both sides also count. 10,790 of the 14,711 got an owner this way.
- Reach. A walk from the entry point through calls, jumps, taken addresses and the tables that reached code stores found 176 unnamed functions nothing can reach.
- Library areas. 38 address runs held no named function at all: an image library with its codecs, a font engine, a video codec, an FTP and HTTP client, a crash reporter and others. Each was identified from its strings, imports and instruction mix and answered by one rule.

After the first two days, 4,391 functions were answered (29.8%). Most of them were compiler-made thunks and library code.

## Matching by content

Next came tools that compare a PC function with the native functions that have no PC partner yet: strings, rare constants, the named functions it calls and in what order, argument sizes, and the shape of the body (instructions, branches, loops, returns). Each matcher was first run on pairs that were already known, with their names hidden, and was only allowed to write answers where it scored 98.5% or better on that hold-out.

- `win_likely.py` searches the whole native code base through inverted indexes. Its most reliable signal turned out to be agreement in both directions: when the best native candidate also prefers the same PC function back, the top choice was right 93 to 100% of the time.
- `win_nn.py` finds the nearest neighbors of a function among normalized decompiles. Where the three nearest functions are all library or compiler code and the closest is very close, the function gets the same answer (98.7% on the hold-out).
- `win_lib.py` is a classifier for library and compiler code, trained on rows already read by hand.
- `win_inherit.py`: a function that is only used by unreached, replaced or not-needed code takes that answer.

These brought the count to about half. Then matching stalled, and the measurements showed why. The open functions were spread over almost a thousand classes, a third of them had no owner, many were called only by other open functions, and almost half of the hand-read answers so far were "covered": code the port carries inside another function. No matcher can produce that answer, because the port has no function of its own to match against.

## Reading in bulk

From then on, the main method was reading. The open functions were cut in address order into packets of about 40. A packet is usually one or two source files of the original. Each packet was a self-contained page: every function's decompile with known functions shown by their native names, its callers and callees, and the native files of that area with their definitions that had no PC partner yet. Each packet also hid about six functions whose answers were already known, shown as open. The answers given to those hidden rows scored the reader, and a packet whose hidden rows came back wrong was not taken. The hidden rows caught real mistakes, and also found four errors in the older name map. In one case the old map had a function named as a lighting query that is in fact the function that restores static textures. Another was a destructor that had been named as the city's save function.

Later rounds used smaller sheets for the same purpose:

- Confirm sheets: one PC function beside its best native candidate, for a yes, a no or another answer. When the candidate had an overload, both overloads had to be read before a yes, after two wrong pairings were found that way.
- Reached sheets: the open functions the original actually ran in recorded play, shown under the native function of their caller.
- Table sheets: unnamed class tables answered slot by slot with their named neighbors.
- File sheets: every open function of one source file beside the native file.

Once every row had an answer from some pass, the rows written by the weaker passes were read a second time. Those audits corrected a number of earlier pairings.

## Evidence from running both builds

Two recorders compare what the two builds do at run time. One runs inside the original PC game and records which functions run and from where they are called. The other is a coverage build of the native game. Both played the same things: loading saved cities, laying roads, zoning, bulldozing, growth, the region screen.

From these recordings:

- On 2026-12-05, 1,053 of the 3,405 functions still open had been seen running in the original. Those were read first, since the player can reach them.
- The call sites of the original's virtual calls tie unnamed functions to their named callers.
- The frontier report lists functions the original ran whose caller also ran in the native game, while the function itself did not. That list pointed at code the port lacked, which went onto the gap list described below.

## Registration names

The original registers many things by name at run time: classes with the object system, commands with the command server, scripts with the Lua host. Comparing every name the PC game registers with the names the native game registers found a whole missing layer: the scripted command layer, about 70 named commands that scripts and the original's test harness call. It is now a planned phase of its own.

## Porting what was missing

Rows that turned out to have no native code at all were collected into a gap list (`re/names/reached-missing.tsv`). Each item on it was then ported from the PC code through its real code path, with a unit test and a scripted run that checks the behavior in the game: terrain selection, building queries, plug-in loading and watching the plug-in folders, orderly shutdown, the log file switch, and finally the region screen's own 3D renderer with its terrain view and tiled map canvas.

## What went wrong and was changed

- Matchers that rewrote their whole answer set on every pass lost chained answers between rounds. Answers from reading were made permanent, and the matching cycle was no longer rerun between reading rounds.
- Pairing a function only because of who calls it proved unreliable: the caller is shared by many functions. A caller-only match now needs content evidence too.
- Some class tables had been given the wrong class from a single misleading slot. Table classes are now taken from the table's own destructor or the constructor that stores it.
- A forwarding-thunk rule was dropped after half of its matches turned out to be real one-line methods.
- The decompiler's pseudocode leaves out some floating-point instructions. In one case it hid a subtraction of the scroll position, and the port had copied the omission. Where a function's arithmetic matters, its instructions are read as well as the pseudocode.
- Several native functions had been ported from a reading that the PC code contradicts, such as the order of a vector's components. The PC build decides every such question.

## The count over time

How the share of answered functions grew day by day until every one was answered:

| Date | Answered | Share |
| --- | ---: | ---: |
| 2026-11-30 | 4,391 | 29.8% |
| 2026-12-01 | 9,654 | 65.6% |
| 2026-12-05 | 11,913 | 81.0% |
| 2026-12-06 (morning) | 13,284 | 90.3% |
| 2026-12-06 (evening) | 14,588 | 99.2% |
| 2026-12-07 | 14,711 | 100% |

The last 123 rows were the gap list: code the port lacked. Those rows were answered by porting the code.

## The tools

All of them are in `tools/names/`; their data is in `re/names/`. The main ones, in the order they are run: `win_owner.py`, `win_tables.py`, `win_reach.py`, `win_small.py` (body shapes of small functions), `win_lib.py`, `win_inherit.py`, `win_likely.py`, `win_nn.py`, `packet.py` (packets with hidden controls), `win_confirm.py` and `win_reached.py` (the sheets), `win_hand.py` (answers read by hand), and `win_ledger.py`, which builds the ledger and refuses invalid answers. `windows_side.py` measures how many PC functions are still unnamed.
