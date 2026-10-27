The `include/` folder holds the **shared contracts** of the CDH software. These are small header files that define the common vocabulary and rules every other part of the code agrees to follow. None of these files actually does anything on its own, but they describe what a reading looks like, what words we use for measurements and errors, what every sensor and bus must be able to do, and which pin is wired to what.

- **Header Files:** A header file (`.h`) is a file that describes things like types, constants, and function names so that other files can use them by pulling them in (e.g. `#include "status.h"`). Every header here starts with `#pragma once`, which tells the compiler to only read the file once, even if several files include it in order to prevents "already defined" errors.
 
- **Fixed Integers:** Data types like `uint8_t` and `uint32_t` are integers of a guaranteed size (e.g. `uint8_t` is an unsigned 8-bit number and `uint32_t` is an unsigned 32-bit number). These are used whenever possible because memory and radio bandwidth are limited.

# Status 

**File(s):** `include/status.h`

## Description

This is a short list of labels describing the quality of a reading. Every measurement the system takes carries one of these labels, so the rest of the code always knows whether it can trust the number.

| Status | Description |
|---|---|
| `OK` | Value was read correctly and makes physical sense. |
| `STALE` | Value is too old to trust. |
| `OUT_OF_RANGE` | Value was read correctly but does not make physical sense. |
| `BUS_ERROR` | Sensor did not answer or the reading was cut off. |
| `NOT_PRESENT` | Sensor was never found or no reading exists yet. |

## Functions

| Function | Purpose |
|---|---|
| `isUsable()` |  |
| `statusName(Status s)` |  |

## Background

- **Enumeration Class:** An `enum class` is a named list of options. Writing `Status::OK` is much clearer than a bare number like `0`. The `class` part keeps the names in their own group, so `Status::OK` can't be confused with some other `OK`, and a `Status` can't be accidentally mixed up with a regular number. 

- **Reading Quality:** A broken or disconnected sensor rarely announces itself, and often keeps producing a believable-looking number (a frozen value, a zero, or garbage). We can address this by attaching a validity flag to measurements, so decisions are only made on data known to be good. 

- **Inline Functions:** `inline` allows a small function to be written directly in a header file that many files include, without the linker complaining that the function was defined more than once.

## Design Decisions

| Decision | Rationale | Implication |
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

# Parameter ID 

**File(s):** `include/param_id.h`

## Description

This is a master list of every quantity that the greenhouse measures so that the system has a shared vocabulary. Each entry is a short name with a hidden number behind it.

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

## Background

- **Enumeration Class:** An `enum class` is a named list of options. Each value defined in an `enum class` is assigned a number in the background (written in the comments and in the table above). The names are what is read in the code, but the number is what the computer actually stores. Additionally, because numbering starts at 0, adding a variable called `COUNT` to the end of an `enum class` makes it's assigned number equal to the number of entries above it.

## Design Decisions:

| Decision | Rationale | Implication |
|---|---|---|
| Names describe the quantity, not the sensor (`CO2`, not `SCD41`). | If we end up swapping a sensor for a different model, the measurement is still `CO2`. | Logging, telemetry, and decision-making code never need to change when hardware changes. Only the driver changes. |
| Using `COUNT` as the last entry. | This tells the code how many parameters exist, so a future table holding the latest value of each parameter sizes itself automatically, and it works as an "invalid / not set" marker. | Adding a new parameter above `COUNT` automatically grows anything sized by it with no other edits. `sample.h` uses `COUNT` to mean "this reading was never filled in." |
| Using `: uint8_t` to allocate 1 byte per label. | The LoRa radio link has very little bandwidth, so sending a 1-byte number is far cheaper than sending text like `"WATER_TEMP"`. | Keeps future telemetry packets small. |
| Using an `enum class` instead of text names.| A typo in a text name (`"WATER_TMEP"`) compiles fine and fails silently later, while a typo in an `enum` name is a build error. | Catches mistakes at build time instead of during a test. |

## Connections

- `src/drivers/max17048.cpp` labels its two readings `BATT_VOLTAGE` and `BATT_SOC`.
- `test/test_interfaces/test_main.cpp` uses `COUNT` to check empty readings and `WATER_TEMP` for a fake test sensor.
- `sample.h` (every reading has an `id`).

# Sample 

**File(s):** `include/sample.h`

## Description

This outlines the format for all sensor readings such that every sensor hands its results to the rest of the system in this format. Each `Sample` stores the parameter ID of the reading (e.g. `AIR_TEMP`), the value of the reading converted to the relevant units by the driver, the status of the reading (e.g. "OK" or "OUT_OF_RANGE"), and the time that the reading was taken.

## Functions

| Function | Description |
|---|---|
| `makeSample(ParamID id, float value, Status status, uint32_t MET_s)` |  |

## Background

- **Structs:** A `struct` is a bundle of related values kept together under one name, like a row in a spreadsheet with four columns.
- **Default Values:** Any `Sample` created without being filled in starts with the default values defined after the `=` instead of random leftover memory.
- **Floats:** A `float` is a number with a decimal point (like 3.7). The ESP32-S3 chip has built-in hardware for this size of decimal number, so math on it is fast.
- **MET (Mission Elapsed Time):** Time counted from the start of the mission rather than a calendar date and clock time. This is the standard time reference in spaceflight, and `MET_s` is the team's naming convention (i.e. MET in seconds).

## Design Decisions

| Decision | Rationale | Implication |
|---|---|---|
| One format for every reading. | Battery voltage, CO2, pH and water level all look identical to the rest of the system. | Logging, telemetry, and fault-response code can each be written once and work for every sensor, present and future. |
| Quality label travels inside the reading. | This way, a reading saved to the SD card or sent to the ground still says whether it was trustworthy, hours or days later. | This is how the `status.h` system actually reaches every part of the code. |
| Using fail-safe defaults (`id = COUNT`, `status = NOT_PRESENT`) | A reading that was never filled in is clearly marked as invalid and unusable. | An empty slot can never be mistaken for real data. A unit test checks this. |
| Values stored in real units (volts, %, °C), not raw sensor numbers. | Each driver converts its chip's raw output once so that every other part of the cod can use the value directly. | Keeps chip-specific math inside the driver that understands the chip. |
| Using `float` instead of `double`. | The ESP32-S3 handles `float` in hardware, while `double` is done slowly in software. | Faster, smaller code with no real loss of accuracy. |
| Storing time as whole seconds in a `uint32_t`. | The mission is 15 days (~1.3 million seconds) and data goes to the ground every 4 hours (14,400 seconds). Plant conditions change over minutes, so whole seconds are precise enough. | Plenty of room for the mission with no risk of the counter running out. |
| Using mission elapsed time (MET) instead of calendar time (UTC). | MET doesn't depend on a real-time clock being set correctly. | Readings stay correctly ordered even if the clock was never set. |
| Defining `makeSample()` as a plain helper function. | Fills all four fields in a fixed, visible order while keeping `Sample` a simple bundle that can be created in arrays with defaults. | Makes driver code short and consistent. |

## Connections

- `src/drivers/max17048.h` and `src/drivers/max17048.cpp` produces two `Sample`s per read using `makeSample()`.
- `test/test_interfaces/test_main.cpp` checks the default values and that `makeSample()` fills every field.
- `test/test_max17048/test_main.cpp` checks the values, labels, and timestamps in the battery driver's `Sample`s.
- `sensor.h` (sensors deliver their results as `Sample`s), `sample.h` itself builds on `status.h` and `param_id.h`.

# Sensor 

**File(s):** `include/sensor.h`

## Description

This file essentially provides the format for every sensor's "job description." It doesn't read any sensor itself, but instead lists the three things that every sensor driver must be able to do so that all sensors can interface with the software in the exact same way.

## Functions

| Function | Description |
|---|---|
| `name()` |  |
| `begin()` |  |
| `read(out, capacity, MET_s)` |  |

## Background

- **Interfaces:** An interface is a list of things an object must be able to do, without saying how. This is done using a `class` whose functions end in `= 0`. Any class that "fills in" those functions can be used wherever the interface is expected. In this case, the individual sensor driver fills this in (e.g. `class Max17048 : public Sensor`).

- **Virtual Approach:** Looking up which driver's `read()` to run costs about one extra memory step, while a single I2C conversation with a sensor takes thousands of times longer. So, the cost of this extra memory step is tiny compared with the flexibility and testability gained from it.

## Design Decisions

| Decision | Rationale | Implications |
|---|---|---|
| **One job description for every sensor** | Lets a future scheduler keep a simple list of sensors and loop through it: "begin, read, begin, read…" | Adding a new sensor means writing one new driver. The scheduler, logger and telemetry code don't change. |
| **`read()` can return *several* readings** | Many chips measure more than one thing at once: the battery gauge reports voltage *and* charge, and a typical environmental sensor reports temperature, humidity *and* pressure. | One driver per chip, however many quantities it measures. |
| **The caller provides the memory** (no `new` or `malloc` inside drivers) | On a microcontroller, creating and freeing memory over and over can slowly break free memory into unusable pieces ("fragmentation") and fail unpredictably, which is a real risk over a 15-day mission. NASA/JPL's widely used coding rules for critical software ban it after start-up. | All memory use is fixed and known before the program runs. |
| **`capacity` is passed in** | The driver can check there's enough room before writing, instead of overflowing the array. | Prevents a common and dangerous kind of memory bug. |
| **The caller supplies the timestamp (`MET_s`)** | Drivers don't need to know anything about clocks, and all readings taken in one cycle get the same, consistent time. | Keeps drivers simple, and lets tests use any time they want. |
| **`begin()` reports a `Status`** | Start-up can fail (say, a sensor isn't plugged in). The program needs to *know* that, not crash. | Supports running in a "degraded" mode with whatever sensors are working. |
| **`name()` returns text** | Gives logs and debug output a human-readable label like `"max17048"`. | Makes debugging easier. |
| **`name()` is marked `const`** | Promises that asking a sensor its name can't change the sensor. The compiler enforces this. | A small guard against accidental side effects. |

## Connections

- **`src/drivers/max17048.h` / `.cpp`:** the battery gauge driver is the first real sensor to fill in this job description.
- **`src/main.cpp`:** calls the battery driver's `name()`, `begin()` and `read()`. For now it uses the battery driver directly rather than through a general "Sensor" list; that list is planned for the future scheduler.
- **`test/test_interfaces/test_main.cpp`:** defines a pretend temperature sensor (`FakeTempSensor`) and uses it *only* through the `Sensor` job description, proving the description is complete with no real hardware involved.
- **Not yet:** there's no general list of sensors or scheduler yet. The empty `src/services/` and `src/app/` folders are reserved for that.

# I2C Bus

**File(s):** `include/i2c_bus.h`

## Description

text

## Functions

| Function | Description |
|---|---|


## Background

text

## Design Decisions

text

## Connections

text

# Board Pins 

**File(s):** `include/board_pins.h`

## Description

text

## Background

text

## Design Decisions

text

## Connections

text