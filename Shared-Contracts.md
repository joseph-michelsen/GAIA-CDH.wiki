The `include/` folder holds the **shared contracts** of the CDH software. These are small header files that define the common vocabulary and rules every other part of the code must follow. None of these files actually does anything on its own, but they describe what a reading looks like, what words to use for measurements and errors, what every sensor and bus must be able to do, and which pin is wired to what.

- **Header Files:** A header file (`.h`) is a file that describes things like types, constants, and function names so that other files can use them by pulling them in (e.g. `#include "status.h"`). Every header here starts with `#pragma once`, which tells the compiler to only read the file once, even if several files include it in order to prevents "already defined" errors.
 
- **Fixed Integers:** Data types like `uint8_t` and `uint32_t` are integers of a guaranteed size (e.g. `uint8_t` is an unsigned 8-bit number and `uint32_t` is an unsigned 32-bit number). These are used whenever possible because memory and radio bandwidth are limited.

# Status 

- **File(s):** `include/status.h`
- **One-Sentence:** Is this sensor reading trustworthy?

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

| Function | Purpose | Returns |
|---|---|---|
| `isUsable(Status s)` | Checks whether a reading's status is trustworthy (`OK` is trustworthy, anything else is not). | Returns `true` is the status is `OK` and returns `false` otherwise. |
| `statusName(Status s)` | Turns a label into readable text for printing to the serial monitor or debug screen. | Returns the text of the readings status (e.g. `Status::BUS_ERROR` becomes `"BUS_ERROR"`. |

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

# Parameter ID 

- **File(s):** `include/param_id.h`
- **One-Sentence:** What type of sensor reading is this?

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

# Sample 

- **File(s):** `include/sample.h`
- **One-Sentence:** How should each sensor reading be formatted?

## Description

This outlines the format for all sensor readings such that every sensor hands its results to the rest of the system in this format. Each `Sample` stores the parameter ID of the reading (e.g. `AIR_TEMP`), the value of the reading converted to the relevant units by the driver, the status of the reading (e.g. "OK" or "OUT_OF_RANGE"), and the time that the reading was taken.

## Functions

| Function | Description | Returns |
|---|---|---|
| `makeSample(ParamID id, float value, Status status, uint32_t MET_s)` | Builds a complete reading in one step that contains: reading type `id`, reading value `value`, reading status `status`, and time of reading `MET_s`. This is used by individual drivers to package sensor readings. | A filled-in `Sample` struct. |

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

# Sensor 

- **File(s):** `include/sensor.h`
- **One-Sentence:** What does every sensor need to be able to do?

## Description

This is essentially the job description for all sensor drivers. It doesn't read any sensor itself, but instead lists the three things that every sensor driver must be able to do so that all sensors can interface with the software in the same way.

## Functions

| Function | Description | Returns |
|---|---|---|
| ~Sensor() | A cleanup function that automatically runs when a sensor object is destroyed and makes sure the individual driver's own cleanup runs as well (never called manually). | Nothing. |
| `name()` | Reports the name of the sensor as text for logs or debugging. | Returns the name of the sensor (e.g. `"max17048"`). |
| `begin()` | Finds the sensor's chip and prepares it for use. This is called once at start-up and can be called again to retry if a sensor was not detected. | Returns `Status::OK` is the sensor is ready, or a label explaining what went wrong such as `NOT_PRESENT`. |
| `read(out, capacity, MET_s)` | Points to an array of `capacity` number of `Sample` structs (e.g. `capacity = 3` for the temperature/pressure/humidity sensor, so each of the three readings has its own `Sample` struct) called `out` in memory and stamps each `Sample` struct with the `MET_s` time. | Returns the number of readings it successfully wrote (e.g. 0 if it couldn't write any). |

## Background

- **Interfaces:** An interface is a list of things an object must be able to do, without saying how. This is done using a `class` whose functions end in `= 0`. Any class that "fills in" those functions can be used wherever the interface is expected. In this case, the individual sensor driver fills this in (e.g. `class Max17048 : public Sensor`).

- **Virtual Approach:** Looking up which driver's `read()` to run costs about one extra memory step, while a single I2C conversation with a sensor takes thousands of times longer. So, the cost of this extra memory step is tiny compared with the flexibility and testability gained from it.

## Design Decisions

| Decision | Rationale | Implications |
|---|---|---|
| One job description for every sensor. | Lets a future scheduler keep a simple list of sensors and loop through it. | Adding a new sensor means writing one new driver. The scheduler, logger and telemetry code don't change. |
| `read()` can return several readings. | Many chips measure more than one thing at once, such as the battery gauge that reports voltage and charge, and a typical environmental sensor reports temperature, humidity and pressure. | This ensures that there is one driver per chip, no matter many quantities it measures. |
| The caller provides the memory (no `new` or `malloc` inside drivers). | On a microcontroller, creating and freeing memory over and over can slowly break free memory into unusable pieces and fail unpredictably, which is a real risk over a 15-day mission. NASA/JPL's widely used coding rules for critical software ban it after start-up. | All memory use is fixed and known before the program runs. |
| `capacity` is passed in. | The driver can check that there's enough room before writing, instead of overflowing the array. | This prevents a common and dangerous kind of memory bug. |
| The caller supplies the timestamp (`MET_s`). | Drivers don't need to know anything about clocks, and all readings taken in one cycle get the same, consistent time. | Keeps drivers simple, and lets tests use any time they want. |
| `begin()` reports a `Status`. | Start-up can fail, and the program needs to know that but not crash. | Supports running in a degraded mode with whatever sensors are working. |
| `name()` returns text. | Gives logs and debug output a human-readable label like `"max17048"`. | Makes debugging easier. |
| `name()` is marked `const`. | Promises that asking a sensor its name can't change the sensor. The compiler enforces this. | A small guard against accidental side effects. |

# I2C Bus

- **File(s):** `include/i2c_bus.h`
- **One-Sentence:** What does every I2C bus need to be able to do?

## Description

This is essentially the job description for talking to chips on an I2C bus. It does not say how the wires are physically driven, but lists three abilities that any I2C bus device must have. It's like the shape of a wall outlet. A lamp (i.e. sensor driver) only needs a standard plug, and doesn't care if the electricity comes from the power grid (i.e. real hardware) or a generator (i.e. simulated bus for testing).

- **Example:** Reading the battery voltage is `readRegs(0x36, 0x02, buf, 2)` which is equivalent to requesting the battery gauge (address `0x36`) to send `2` bytes of data from the voltage register (register `0x02`).

## Functions

| Function | Description | Returns |
|---|---|---|
| `~I2CBus()` | A cleanup function that automatically runs when a sensor object is destroyed and makes sure the individual bus's own cleanup runs as well (never called manually). | Nothing. |
| `probe(uint8_t addr)` | Asks if a device is present at the address `addr`. No data is sent or received. | Returns `true` if the device answers and `false` if it does not. |
| `readRegs(uint8_t addr, uin8_t reg, uint8* out, size_t len)` | Asks the device at address `addr` for `len` bytes of data starting at register `reg` and stores them in the caller's array `out`. | Returns `Status::OK` if all bytes were received and `Status::BUS_ERROR` otherwise. |
| `writeRegs(uint8_t addr, uin8_t reg, const uint8* data, size_t len)` | Sends `len` bytes from the caller's array `data` to the device at address `addr` to be stored starting at register `reg`. The caller's data is not changed. | Returns `Status::OK` if the device accepted the bytes and `Status::BUS_ERROR` otherwise. |

## Background

- **I2C:** Inter-Integrated Circuit (I2C) is a simple bus protocol that allows for one controller to talk to many devices over just two shared wires: SDA (data) and SCL (clock). Every device is connected but only answers to its own address (e.g. battery gauge is `0x36`).

- **Registers:** Most sensor chips work like a row of numbered mailboxes, where each mailbox (i.e. register) holds one piece of information.

- **Acknowledge (ACK):** After a controller sends an address, the device at that address briefly pulls the data line low (i.e. `0`) to tell the controller it is there, and no answer means there is no device detected at that address. This is what `probe()` checks.

- **Interfaces:** An interface is a list of things an object must be able to do, without saying how. This is done using a `class` whose functions end in `= 0`. Any class that "fills in" those functions can be used wherever the interface is expected. In this case, the individual sensor driver fills this in (e.g. `class Max17048 : public Sensor`).

## Design Decisions

| Decision | Rationale | Implications |
|---|---|---|
| Drivers talk to this job description, not directly to Arduino's I2C library. | The battery driver only knows that is has an I2C bus. On the board it's handed the real bus, but in tests it's handed a pretend bus whose registers are just an array on a laptop. | This is what makes driver testing without hardware possible, since tests can simulate a disconnected wire, an impossible voltage, or a missing chip, which is slow or risky to do with real hardware. |
| Only three abilities (check, read, write). | These three abilities are all most I2C sensors need, and a small job description is easy to fill in and easy to fake for testing. | Keeps both the real bus and the pretend test bus short and simple. |
| Built around address and register number | Matches how most I2C sensor chips are organized so driver code reads naturally. | New drivers can be written quickly by following the chip's datasheet register list. |
| Reads and writes report a `Status`, not just true/false. | This way a failure becomes `BUS_ERROR` which goes straight into the reading's status with no translation. | Connects bus-level problems directly to the data-quality system in `status.h`. |
| `probe()` is just true/false. | It asks a true/false question and moves no data. | Used for the start-up scan that lists every chip found on the bus, which is the fastest way to tell a wiring problem from a software problem. |
| `const` on the data being written. | This ensures that the bus won't change the caller's data while sending it, and the compiler enforces this. | A small guard against accidental bugs. |
| One bus object per physical bus. | The ESP32-S3 has two separate I2C controllers and pins are already reserved for a second bus, so this way each bus gets its own object. | A driver works the same whichever bus it's plugged into. |
| Hardware can change without touching drivers. | If we ever move to a different microcontroller, only the one class that fills in this job description changes. | Protects the code investment in sensor drivers. |

# Board Pins 

- **File(s):** `include/board_pins.h`
- **One-Sentence:** Which board pin does what?

## Description

This is the wiring map that the entire software will use, and assigns every used microcontroller pin a readable name (e.g. `PWM_OE`) instead of relying on a raw pin number (e.g. `14`). It's like a contacts list on a phone so you can all a contact by name instead of entering the number manually, and the contact name stays the same even if you change the number associated with it.

## Pinout (as of 10/28/2026)

| Name | Pin | Purpose | Board Name |
|---|---|---|---|
| `I2C0_SDA`, `I2C0_SCL` | 3, 4 | The primary sensor bus. The built-in battery gauge and the STEMMA QT connector are on this bus. | SDA, SCL |
| `I2C1_SDA`, `I2C1_SCL` | 5, 6 | The secondary sensor bus. This is reserved for potential later use. | D5, D6 |
| `SPI_MOSI`, `SPI_SCK`, `SPI_MISO` | 35, 36, 37 | The SPI bus for data-heavy devices. The camera, LoRa radio, SD card, and the screen on the development board are on this bus. | MO, SCK, MI |
| `STEMMA_POWER` | 7 | A power switch for the sensor connector. On means sensors get power, off means they draw nothing. | Internal (no header pin). |
| `PWM_OE` | 14 | An on/off switch for the actuator outputs so all actuators can be shut off at once. | A4 |

## Background

- **GPIO:** General Purpose Input/Output (GPIO) refers to the numbered pins on the ESP32-S3 board.

- **SPI:** Serial Peripheral Interface (SPI) is another protocol that allows the microcontroller to talk to devices, but is faster than I2C. It uses separate wires to send (MOSI) and receive (MISO) plus a clock (SCK). Several devices can share those wires, but unlike I2C each device also requires its own "chip-select" pin which the microcontroller uses to tell each device apart (similar to the address system of I2C but requires an additional physical wire per device).

- **Constant Expressions:** A `constexpr` marks a value as a fixed constant known while the program is being built so it can't change while the program runs.

- **Namespaces:** A `namespace` is a labeled group of names (e.g. writing `pins::PWM_OE` means "the `PWM_OE` that belongs to the `pins` group").

## Design Decisions

| Decision | Rationale | Implication |
|---|---|---|
| All pins are in one file. | This ensures that rewiring becomes a one-line change, and it's easy to see the whole pin plan at a glance. | Hardware changes stay out of the rest of the code. |
| Wrapped in `namespace pins`. | Arduino already defines common names like `SDA` and `SCL` so grouping ours under `pins::` guarantees they can never collide. | Avoids confusing name clashes with the Arduino framework. |
| Pins are reserved for a second I²C bus. | A second bus lets two chips with the same address coexist and stops one misbehaving sensor from blocking the others. | Leaves room to grow as more sensors are added. |
| A software-controlled sensor power switch (`STEMMA_POWER`). | The sensor connector only gets power when this pin is on. Turning it off during sleep cuts the sensors' power draw entirely. | Directly supports the ability to minimize power use through the use of a sleep-wake cycle. It's also why `main.cpp` turns it on first thing at start-up. |
| One file makes a uniqueness test easy. | A unit test checks the whole list and fails if two jobs are ever given the same pin. | Catches pin conflicts before anything is soldered. |

# Storage 

- **File(s):** `include/storage.h`
- **One-Sentence:** How to store readings and files.

## Description

This serves to outline how data can be saved so it's still there after the power goes off, and lists six abilities any storage object must have, without saying what the storage physically is. For our current CDH design, the job is done by the SD card driver (`SdCard`) using the microSD card on the Adalogger FeatherWing. In the laptop tests, it's done by a pretend storage that keeps its "files" in an array in memory (e.g. the data logger saving one CSV row is `storage.append("/day_000.csv", rowBytes, rowLength)`).

| Rule | Meaning |
|---|---|
| "OK" means it's saved. | When `append()` or `writeFile()` returns `OK`, the data is already on the card, not waiting in a buffer. A power loss one instant later loses nothing. |
| Flat and absolute paths. | Every path starts with `/`, has no folders, and is at most 31 characters (e.g. `/day_000.csv`, `/mission.txt`). |
| Never reads half a file. | If a file is bigger than the caller's buffer, `readFile()` reads nothing and returns `OUT_OF_RANGE`. |
| Problems use the existing `Status` words. | `OK` = done; `NOT_PRESENT` = no card, or no such file; `BUS_ERROR` = the card failed; `OUT_OF_RANGE` = the request doesn't fit (bad path, buffer too small, card full). |

It's like a filing cabinet with a strict set of rules for using it. The services that need to keep records (the data logger, the mission clock) only know the rules (i.e. "put this page at the back of that folder" or "replace that folder's contents") but they don't know or care whether the cabinet is an SD card, the ESP32's own flash memory, or a pretend cabinet used in a test.

## Background

- **Files and Paths:** A file is a named chunk of saved data. Its path is its full name, starting with `/` (for example `/mission.txt`). Folders would add more `/` characters (`/logs/day1.csv`), but this contract doesn't use folders.
- **Bytes and Text:** All of these functions move bytes (`uint8_t`). Text like a CSV row is just bytes, one per character, so the same functions work for text now and for a more compact binary format if the team ever wants one.
- **Appending vs. Replacing:** Appending adds to the end of a file and keeps everything already there, which is how a log grows. Replacing (`writeFile`) throws away the old contents and saves new ones, which is how a small settings file like the mission start time is updated.
- **Buffering:** Storage libraries usually don't write to the card the instant you ask. They collect data in memory (i.e. a buffer) and write it later, because writing to an SD card is slow. Data waiting in a buffer is lost if the power goes off before it's written. This is the most important thing to understand about this file.
- **Interface:** Same idea as `sensor.h` and `i2c_bus.h` (i.e. a list of required abilities that other classes fill in).
- **Reference as Output:** `readFile` needs to give back two things: whether it worked (the `Status`) and how many bytes it read. The `&` lets the function write the byte count straight into a variable the caller owns.

## Functions

| Function | Rationale | Returns |
|---|---|---|
| `~Storage()` | The cleanup function (a.k.a. a destructor). It runs automatically when a storage object is destroyed and makes sure the specific storage's own cleanup runs too. You never call it by hand. | Returns nothing. |
| `begin()` | Gets the storage ready to use. On the board, this mounts (opens) the SD card. | Returns `OK` if ready, `NOT_PRESENT` if there's no card or it can't be read. |
| `exists(const char* path)` | Asks "is there a file with this name?" | Returns `true` if the file exists, otherwise `false`. |
| `append(const char* path, const uint8_t* data, size_t len)` | Adds `len` bytes from `data` to the end of the file, creating the file first if it doesn't exist. Used by the data logger for each batch of CSV rows. | Returns `OK` once the bytes are saved, or a `Status` explaining the problem. |
| `writeFile(const char* path, const uint8_t* data, size_t len)` | Replaces the whole file with these `len` bytes. Meant for small files. Used by the mission clock to save the mission start time. | Returns `OK` once the bytes are saved, or a `Status` explaining the problem. |
| `readFile(const char* path, uint8_t* out, size_t capacity, size_t& got)` | Reads the whole file into the caller's array `out`, which has room for `capacity` bytes, and sets `got` to the number of bytes read. Used by the mission clock to load the start time after a reboot. | Returns `OK`, `NOT_PRESENT` if the file doesn't exist, or `OUT_OF_RANGE` if it's too big for `out` (then `got` is 0). |
| `freeBytes(uint64_t& bytes)` | Reports how much space is left, by setting `bytes`. For health telemetry ("card nearly full"). | Returns `OK`, or `NOT_PRESENT` if there's no card. |
| `isValidPath(const char* path)` | Checks a path follows the rules: starts with `/`, no folders, not empty, at most 31 characters. Every storage class calls it before touching a file. | Returns `true` if the path is allowed, otherwise `false`. |

## Design Decisions

| Decision | Why | How it fits the bigger picture |
|---|---|---|
| Services talk to this job description, not directly to the SD card library. | Arduino's `SD` library only exists on the board. If the data logger used it directly, the logger could never be tested on a laptop. | Same pattern as `i2c_bus.h`, where the data logger and mission clock are fully testable without hardware, including "card pulled out" and "card full" situations. |
| "OK means it's saved" is part of the contract. | The greenhouse must run for 15 days with nobody around, and power problems are exactly when data matters most. If data could sit in a buffer, a power cut would silently lose the latest readings. | Writing this rule into the contract means the services never have to think about buffering, and anyone writing a new storage class knows they must honor it. (The SD card driver does it by closing the file after every write.) |
| No folders, 31-character paths. | Folders would need a "make folder" function and add new ways to fail. One file per mission day in one place is plenty for a 15-day mission. | Keeps the contract and every storage class small. |
| Reuses the `Status` words instead of new error codes. | `NOT_PRESENT`, `BUS_ERROR` and `OUT_OF_RANGE` already mean "not there," "hardware failed" and "doesn't fit." | One error vocabulary across sensors, buses and storage. |
| `isValidPath()` is shared in the header. | If each storage class checked paths its own way, a path might work in a test but fail on the board. | Every storage (real or simulated) applies exactly the same rules, like `isUsable()` gives everyone one definition of "trustworthy." |
| `readFile()` won't read half a file. | A cut-off file could look valid but be wrong, for example a mission start time missing its last digits. | The mission clock can never load a corrupted start time without being told. |
| Moves bytes, not text. | CSV text is just bytes, so it works today, and a compact binary format would work too. | The log format can change without changing the contract. |
| `freeBytes()` included from the start. | A full card stops all logging. Knowing how much space is left lets the system report it before that happens. | Ready for health telemetry alongside battery and electronics temperature. |
| Storage can change without touching the services. | If the team adds a second copy of the mission start time in the ESP32's own flash memory, that's a new class that follows this contract. | The data logger and mission clock stay exactly as they are. |