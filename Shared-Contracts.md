The `include/` folder holds the **shared contracts** of the CDH software. These are small header files that define the common vocabulary and rules every other part of the code agrees to follow. None of these files actually *does* anything on its own, but they describe what a reading looks like, what words we use for measurements and errors, what every sensor and bus must be able to do, and which pin is wired to what.

# Background

- **Header Files:** A header file (`.h`) is a file that describes things like types, constants, and function names so that other files can use them by pulling them in (e.g. `#include "status.h"`). Every header here starts with `#pragma once`, which tells the compiler to only read the file once, even if several files include it in order to prevents "already defined" errors.
 
- **Fixed Integers:** Data types like `uint8_t` and `uint32_t` are integers of a guaranteed size (e.g. `uint8_t` is an unsigned 8-bit number and `uint32_t` is an unsigned 32-bit number). These are used whenever possible because memory and radio bandwidth are limited.
 
- **Interfaces:** An interface is a list of things an object must be able to do, without saying how. In C++ this is done using a `class` whose functions end in `= 0`. Any class that "fills in" those functions can be used wherever the interface is expected. `sensor.h` and `i2c_bus.h` are both interfaces.

# Status (`include/status.h`)

## Description

This is a short list of labels describing the quality of a reading. Every measurement the system takes carries one of these labels, so the rest of the code always knows whether it can trust the number.

| Status | Description |
|---|---|
| `OK` | Value was read correctly and makes physical sense. |
| `STALE` | Value is too old to trust. |
| `OUT_OF_RANGE` | Value was read correctly but does not make physical sense. |
| `BUS_ERROR` | Sensor did not answer or the reading was cut off. |
| `NOT_PRESENT` | Sensor was never found or no reading exists yet. |

--- 

| Function | Purpose |
|---|---|
| `isUsable()` |  |
| `statusName(Status s)` |  |

## Background

- **Reading Quality:** A broken or disconnected sensor rarely announces itself, and often keeps producing a believable-looking number (a frozen value, a zero, or garbage). We can address this by attaching a validity flag to measurements, so decisions are only made on data known to be good. 

- **Enumeration Class:** An `enum class` is a named list of options. Writing `Status::OK` is much clearer than a bare number like `0`. The `class` part keeps the names in their own group, so `Status::OK` can't be confused with some other `OK`, and a `Status` can't be accidentally mixed up with a regular number. 

- **Inline Functions:** `inline` allows a small function to be written directly in a header file that many files include, without the linker complaining that the function was defined more than once.

## Design Decisions

| Decision | Why | How it fits the bigger picture |
|---|---|---|
| Five specific labels instead of a simple good/bad flag. | Different failures need different responses. `NOT_PRESENT` usually means an assembly or wiring problem. `BUS_ERROR` means something that was working has stopped. `OUT_OF_RANGE` means the sensor answered with nonsense. | When fault-response logic is written later, it can react appropriately (e.g. retry, ignore, or raise an alarm) and the ground station can see what went wrong. |
| Each label has a clear owner. | Drivers know about the wires, so they set `OUT_OF_RANGE`, `BUS_ERROR` and `NOT_PRESENT`. Only the state table (the part that keeps the latest value of everything) knows how old a value is, so only it sets `STALE`. | Clear ownership means two parts of the code never fight over the same label. |
| `isUsable()` returns true only for data with the `OK` label. | With nobody around to double-check, it is safer to throw out a questionable reading than to act on it. For example, acting on an old CO2 value could trigger the wrong actuator. | Gives the whole codebase a single definition of "trustworthy" so that if the rule ever changes, it changes in one place. |
| `NOT_PRESENT` is the default label (used in `sample.h`) | This is a fail-safe default so that a reading that was never filled in can never be mistaken for a good one. | Prevents a whole class of bugs where an empty slot is treated as real data. |
| `statusName()` turns labels into text. | Humans reading serial output or the debug screen need words, not numbers. | Makes bench testing and debugging faster. |
| `statusName()`'s `switch` has no `default:` case. | The project builds with warnings treated as errors, so if someone adds a new label and forgets to give it a name here, the compiler refuses to build. A `default:` would silently hide that mistake. | Uses the compiler as an automatic checklist that keeps the code consistent as it grows. |
| There's still a final `return "UNKNOWN_STATUS"` | An `enum class` variable can technically hold a value outside its list, so the compiler requires a fallback return. | Keeps the build warning-free without weakening the check above. |
| Using `: uint8_t` to allocate 1 byte per label. | The label travels with every reading, including into storage and over the radio. | Keeps the cost of quality-tracking tiny. |
 
## Connections
 
- `src/drivers/arduino_i2c_bus.cpp` returns `Status::OK` or `Status::BUS_ERROR` from every read and write.
- `src/drivers/max17048.cpp` labels battery readings `OK`, `OUT_OF_RANGE`, `BUS_ERROR` or `NOT_PRESENT`.
- `src/main.cpp` uses `statusName()` to print labels to the serial monitor and the debug screen.
- `test/test_interfaces/test_main.cpp` checks that only `OK` counts as usable.
- `test/test_max17048/test_main.cpp` checks that the battery driver applies the right label in each scenario.
- `sample.h` (every reading has a `status`), `sensor.h`, and `i2c_bus.h` (bus reads and writes report success or failure as a `Status`).

# Parameter ID (`include/param_id.h`)

## Description

This is a master list of every quantity that the greenhouse measures. Each entry is a short name with a hidden number behind it. It's the system's shared vocabulary: when any part of the code says "this reading is `CO2`," everyone means the same thing.

| Parameter | Number | Description |
|---|---|---|
| `AIR_TEMP` | 0 |  |
| `HUNIDITY` | 1 |  |
| `PRESSURE` | 2 |  |
| `CO2` | 3 |  |
| `O2` | 4 |  |
| `LIGHT` | 5 |  |
| `WATER_TEMP` | 6 |  |
| `WATER_LEVEL` | 7 |  |
| `PH` | 8 |  |
| `ELECTRONICS_TEMP` | 9 |  |
| `BATT_SOC` | 10 |  |
| `BATT_VOLTAGE` | 11 |  |
| `COUNT` | 12 |  |