# Testing

Where the original's behavior is in doubt, the original is the reference. [[Verified Against the PC Build]] lists what has been checked against it directly. The tests exist to catch both wrong values and memory faults in ported code.

## Unit tests

Every ported piece has a unit test. `native/scripts/run_tests.sh` builds and runs them all (about three minutes); naming tests on the command line runs only those. Each test is built the way the game is (clang, libc++) with:

- AddressSanitizer
- UndefinedBehaviorSanitizer
- leak detection

A leak therefore fails a test like a wrong value does. Shared sources compile once, the tests run in parallel, and logs go to `$TMPDIR/sc4-tests/`. On clang versions whose UndefinedBehaviorSanitizer vptr check needs type information a test does not link (clang 14, 18 and 19 among them), `run_tests.sh` detects this and builds the tests without that one check; clang 21 and newer keep it.

## Fault plants

Some tests are paired with a planted fault: a deliberately broken copy of the code that the test must reject. A test that passes on the plant cannot see the fault it was written for, so it is fixed or dropped.

## Scripted kits

A kit is a scripted run of the real game. It starts the native build against a copy of the game data, sends it input (clicks, keys, commands), lets the simulation run for a number of days, and checks what the game shows or saves. Many kits load the original's own saved cities and compare the result with what the original produced or with values read from the original's code. Examples of what kits check:

- every key binding in the 3D view, the region view, and the driving mode (see [[Keyboard Map]])
- the Graphic Options rules: which settings a given machine receives
- growth, demand, traffic, ferries, missions, and neighbor deals on saved cities
- loading a city, saving it, and loading it again

Kits that start the game run on a private display with an isolated session bus and without sound output.

## The gate

When a phase is complete, one gate script runs everything: all unit tests, all fault plants, and every kit in the kit list. It takes about half an hour and its exit code is the verdict. Work is pushed only after the gate passes. Failures the gate finds are fixed in the code, not rerun until they pass.

CI builds the project with a modern compiler on each push.
