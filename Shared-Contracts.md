# Board Pins (`include/board_pins.h`)

> **File:** `include/board_pins.h` · **Layer:** Shared config · **Lines:** 17

**In one sentence:** the single source of truth for which ESP32-S3 GPIO pin does what, so no other file contains a "magic number" pin.

---

## Background you need

The ESP32-S3 has numbered **GPIOs**. The Feather board prints friendlier labels (SDA, A4, D5…) on its headers, and the ESP32 Arduino core maps those labels to GPIO numbers in a per-board file (`pins_arduino.h`) [1].

`constexpr` means "a constant known at compile time" [2].

---

## Walkthrough: what each pin is physically

GPIO-to-label mapping is from the ESP32 Arduino core's board definitions for both Feather variants (identical for these pins) [1].

| Constant | GPIO | Feather label | Notes |
|---|---|---|---|
| `I2C0_SDA` / `I2C0_SCL` | 3 / 4 | SDA / SCL | Board's main I²C: STEMMA QT port **and** on-board MAX17048 |
| `I2C1_SDA` / `I2C1_SCL` | 5 / 6 | D5 / D6 | Reserved for a second I²C bus |
| `SPI_MOSI` / `SPI_SCK` / `SPI_MISO` | 35 / 36 / 37 | MO / SCK / MI | Shared SPI bus (camera, LoRa, SD card, and the TFT on the dev board) |
| `STEMMA_POWER` | 7 | *(internal)* | Switches power to the I²C/STEMMA rail (`TFT_I2C_POWER` on the Reverse TFT, which also powers the screen) [3] |
| `PWM_OE` | 14 | **A4** | Output-enable for a PWM/actuator driver |

---

## Why it's built this way

- **`constexpr` instead of `#define`.** It is **typed** (`uint8_t`), obeys scope, shows up in the debugger, and avoids text-substitution surprises.
- **Inside `namespace pins`.** This avoids name collisions: the Arduino core *already* defines global `SDA`, `SCL`, `MOSI`… Writing `pins::I2C0_SDA` can never clash with those.
- **One file for all pins.** Rewiring means editing one line, and a unit test can check the whole set. `test_pins_are_unique` in [Unit Tests](Unit-Tests) fails if two functions are ever assigned the same GPIO, a classic integration bug.
- **Plans for two I²C buses.** This splits devices with address conflicts, isolates slow or noisy devices, and limits the blast radius if one bus hangs.

---

## Connections
- **Used by:** [Main Program](Main-Program) (`STEMMA_POWER`, `I2C0_SDA/SCL`), [Unit Tests](Unit-Tests).
- **Related:** chip-select (CS) pins for SPI devices will need to be added here.

---

## Questions you might get

**Q: Why turn on `STEMMA_POWER` in software?**
On the Adafruit ESP32-S3 Feathers, GPIO 7 gates power to the I²C/STEMMA connector [3]. Driving it HIGH powers external I²C sensors, and driving it LOW cuts them off completely during sleep. That's a direct lever for the CDH power goal.

**Q: How many analog inputs do you have?**
The Feather labels six pins A0–A5, but several digital header pins (D5, D6, D9–D13) are also ADC-capable [3]. The budget is tighter than it looks, though: `PWM_OE` takes A4, I2C1 takes D5/D6, and SPI chip-selects still need homes. Meanwhile, the CDH scope calls for **8 analog sensor inputs** plus as much pin headroom as possible. An external I²C ADC would free GPIOs and give more predictable accuracy, since the ESP32's built-in ADC needs calibration and is nonlinear near the ends of its range [4]. Be ready to discuss this. It's probably the most important pin question.

---

## Known gaps
- **`PWM_OE` uses A4, one of the labeled analog pins**, for a purely digital job. Decide deliberately whether an analog-labeled pin is the right place for it.
- **No SPI chip-select, LoRa reset/IRQ, or SD card CS pins yet.** Four SPI devices share one bus on the dev board (TFT, LoRa, SD, camera), so each needs its own CS. That will be the next big pin-planning task.
- The `I2C1` pins aren't used by any code yet.

---

### Sources
1. Espressif, arduino-esp32 board variants: `adafruit_feather_esp32s3` and `adafruit_feather_esp32s3_reversetft` `pins_arduino.h`. <https://github.com/espressif/arduino-esp32/tree/master/variants>
2. cppreference, "constexpr specifier." <https://en.cppreference.com/w/cpp/language/constexpr>
3. Adafruit, "Adafruit ESP32-S3 Feather: Pinouts." <https://learn.adafruit.com/adafruit-esp32-s3-feather/pinouts>; and "ESP32-S3 Reverse TFT Feather: Pinouts." <https://learn.adafruit.com/esp32-s3-reverse-tft-feather/pinouts>
4. Espressif, *ESP-IDF Programming Guide (ESP32-S3)*, "ADC Calibration Driver." <https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/adc_calibration.html>

# I2C Bus Interface (`include/i2c_bus.h`)

> **File:** `include/i2c_bus.h` · **Layer:** Interfaces · **Lines:** 13

**In one sentence:** a minimal contract for "talk to a chip on an I²C bus." Drivers depend on *this* instead of on Arduino's `Wire` library, which is what makes them testable on a laptop.

---

## Background you need

**I²C** is a two-wire bus (SDA = data, SCL = clock). Every chip on it has a 7-bit **address** (the MAX17048 is `0x36`). Most sensors expose numbered **registers**, and the standard transaction is:

- **Read:** `START → addr+W → register# → REPEATED START → addr+R → data bytes… → STOP`
- **Write:** `START → addr+W → register# → data bytes… → STOP`

After each byte the receiver pulls SDA low to **ACK** ("I got it"). No ACK after the address means no device at that address [1].

---

## Walkthrough

```cpp
class I2CBus {
public:
    virtual ~I2CBus() {}
    virtual bool   probe(uint8_t addr) = 0;                                  // is anyone at addr?
    virtual Status readRegs (uint8_t addr, uint8_t reg, uint8_t* out, size_t len) = 0;
    virtual Status writeRegs(uint8_t addr, uint8_t reg, const uint8_t* data, size_t len) = 0;
};
```

That's the whole bus: detect, read registers, write registers.

---

## Why it's built this way

- **Dependency inversion makes testing possible.** The [MAX17048 Driver](MAX17048-Driver) holds an `I2CBus&`, not a `TwoWire&`. On the board, it gets an [ArduinoI2CBus](ArduinoI2CBus-Driver). In tests, it gets a `FakeI2CBus` whose "registers" are just an array. The test can then simulate a dead wire, an impossible voltage, or a missing battery, all of which are hard to do safely on real hardware.
- **Register-oriented API.** It matches how most I²C sensors work, so drivers read naturally: `readRegs(0x36, 0x02, buf, 2)` = "read 2 bytes of VCELL."
- **Returns `Status`, not `bool`.** Read and write failures flow straight into a sample's quality flag (`BUS_ERROR`) with no translation.
- **`const uint8_t* data` on write.** This promises the bus won't modify the caller's data, and the compiler enforces it.
- **`probe` returns `bool`.** It's a yes/no question with no data, used by the bus scan in [Main Program](Main-Program).
- **One object per physical bus.** The ESP32-S3 has two I²C controllers [2], and the [Board Pins](Board-Pins) file already reserves pins for bus 0 and bus 1. Each bus becomes its own `I2CBus` instance, so a driver doesn't care which bus it's on.

---

## Connections
- **Includes:** [Status](Status).
- **Implemented by:** [ArduinoI2CBus Driver](ArduinoI2CBus-Driver) (real hardware); `FakeI2CBus` in [Unit Tests](Unit-Tests).
- **Used by:** [MAX17048 Driver](MAX17048-Driver); every future I²C sensor driver.

---

## Questions you might get

**Q: Why not just use the Arduino `Wire` library directly in drivers?**
Then a driver could only run where `Wire` exists, which means on the board. Wrapping it behind three functions costs almost nothing and makes every driver host-testable and portable. If the team ever moves to the STM32U5 fallback MCU, only the bus implementation changes.

**Q: Does every I²C sensor fit this register model?**
No. Some sensors (several Sensirion parts, for example) use **16-bit command words** and no register pointer. The interface may need a raw `write(addr, bytes)` / `read(addr, bytes)` pair when those sensors are chosen. It's good to say this proactively.

---

## Known gaps
- No raw (command-based) read/write, as above.
- No bus-recovery hook (toggling SCL to free a stuck slave). That's worth adding before long unattended runs.

---

### Sources
1. NXP, *UM10204: I²C-bus specification and user manual*, Rev. 7, 2021. <https://www.nxp.com/docs/en/user-guide/UM10204.pdf>
2. Espressif, *Arduino-ESP32 I2C API documentation*. <https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html>

# ParamID (`include/param_id.h`)

> **File:** `include/param_id.h` · **Layer:** Shared types · **Lines:** 19

**In one sentence:** a numbered list of every physical quantity the greenhouse measures. It is the system's vocabulary for *what* a reading is.

---

## Background you need

An **`enum class`** (a "scoped enumeration," C++11) is a set of named integer constants [1]. Compared with an old-style `enum` or `#define`s it is:
- **Scoped:** you must write `ParamID::CO2`, so there's no clash with another `CO2` symbol.
- **Strongly typed:** it won't silently convert to `int`, so you can't accidentally pass a `ParamID` where a `Status` is expected.

`: uint8_t` fixes the storage size at **1 byte**.

---

## Walkthrough

```cpp
enum class ParamID : uint8_t {
    AIR_TEMP, HUMIDITY, PRESSURE, CO2, O2, LIGHT,         // 0–5  habitat atmosphere
    WATER_TEMP, WATER_LEVEL, PH,                          // 6–8  hydroponics
    ELECTRONICS_TEMP, BATT_SOC, BATT_VOLTAGE,             // 9–11 health telemetry
    COUNT                                                 // 12   sentinel, not a real parameter
};
```

Values are assigned automatically from 0 in order.

### The `COUNT` sentinel
`COUNT` is a common C/C++ idiom. Because it's last, its numeric value **equals the number of real parameters** (12). That gives two benefits:
1. **Sizing arrays:** a future state table can be `Sample latest[static_cast<size_t>(ParamID::COUNT)];` and grows automatically when a parameter is added.
2. **"Invalid" marker:** [Sample](Sample) uses `COUNT` as the default `id`, meaning "this sample was never filled in."

---

## Why it's built this way

- **Traceable to the RFP.** The list is the RFP's data definitions plus team additions:

| RFP category | ParamIDs |
|---|---|
| Science data | `O2`, `CO2`, `AIR_TEMP`, `WATER_TEMP`, `WATER_LEVEL` |
| Telemetry ("power source, temperatures of sensitive electronics") | `BATT_SOC`, `BATT_VOLTAGE`, `ELECTRONICS_TEMP` |
| Team-added for DR 1.0 / DR 2.0 | `HUMIDITY`, `PRESSURE` (also useful to detect a seal leak), `LIGHT`, `PH` |

- **IDs describe the *quantity*, not the *sensor*.** If the team swaps a CO₂ sensor for another model, `ParamID::CO2` doesn't change, and neither does any logging or telemetry code.
- **1 byte each.** Telemetry over LoRa is bandwidth-limited, and an ID costs one byte per reading instead of a text label like `"water_temp"`.
- **Naming convention:** `ParamID` is the team's agreed name for this enum.

---

## Connections
- **Used by:** [Sample](Sample) (field `id`), [MAX17048 Driver](MAX17048-Driver) (`BATT_VOLTAGE`, `BATT_SOC`), [Unit Tests](Unit-Tests).
- **Will be used by:** the planned state table and telemetry packer.

---

## Questions you might get

**Q: Why not a string name for each parameter?**
Strings cost RAM, flash and radio bandwidth, and a typo compiles fine. An enum is 1 byte, and a typo is a compile error.

**Q: Where are the images?**
Images aren't a single number, so they don't fit the `Sample` model. They'll need their own path (camera driver → file on SD → chunked radio transfer). This is a good open item to acknowledge.

**Q: What happens when you add a parameter?**
Add it **above `COUNT`**. Everything sized by `COUNT` grows automatically. See the gap below about ordering.

---

## Known gaps
- **Numeric values are implicit.** If IDs are ever sent over the radio or written to SD as numbers, inserting a new entry in the middle **renumbers everything after it**, and the ground station would decode old data wrongly. Two safe options: assign explicit values (`CO2 = 3,`) or adopt an "append only, never reorder" rule.
- No light-level or image entry for the camera yet. `LIGHT` exists, but which sensor feeds it is still TBD.

---

### Sources
1. cppreference, "Enumeration declaration (scoped enumerations)." <https://en.cppreference.com/w/cpp/language/enum>
2. GAIA Lunar Greenhouse RFP (project files): "Science data" and "Telemetry data" definitions, DR 1.0, DR 2.0.

# Sample (`include/sample.h`)

> **File:** `include/sample.h` · **Layer:** Shared types · **Lines:** 22

**In one sentence:** the single data structure for *one reading of one parameter at one time*. It's the "currency" every part of the CDH software trades in.

---

## Background you need

A **`struct`** groups related fields. Fields written as `float value = 0.0;` use **default member initializers** (C++11): any `Sample` you declare starts with those values instead of random memory garbage.

**MET (Mission Elapsed Time)** is time measured from a mission-defined start (e.g. power-on after deployment), the standard time reference in spaceflight operations. `MET_s` is the team's naming convention: MET in seconds.

---

## Walkthrough

```cpp
struct Sample {
    ParamID  id     = ParamID::COUNT;       // WHAT   (COUNT = "never set")
    float    value  = 0.0;                  // HOW MUCH, in engineering units (V, %, °C…)
    Status   status = Status::NOT_PRESENT;  // CAN I TRUST IT
    uint32_t MET_s  = 0;                    // WHEN
};

inline Sample makeSample(ParamID id, float value, Status status, uint32_t MET_s);
```

`makeSample` is a convenience function that fills all four fields in one line. That's how drivers produce readings:
```cpp
out[0] = makeSample(ParamID::BATT_VOLTAGE, volts, sv, MET_s);
```

---

## Why it's built this way

- **Defaults are fail-safe.** An unfilled `Sample` is `id = COUNT` (invalid) with `status = NOT_PRESENT` (unusable). It can never be mistaken for real data. [Unit Tests](Unit-Tests) checks this (`test_default_sample_is_empty`).
- **`float`, not `double`.** The ESP32-S3 has a hardware **single-precision** floating-point unit, while `double` math runs in slower software emulation [1]. Sensor precision (a few significant digits) doesn't need `double` anyway.
- **Values are in engineering units, not raw counts.** The driver does the conversion once (e.g. raw → volts). Every consumer can then use the number directly, and the unit is a property of the `ParamID`.
- **`uint32_t` seconds for time.** 2³² s ≈ **136 years**, versus the 15-day mission (1.3 million s, DR 5.0) or the 4-hour transmit period (14,400 s, DR 10.0). Whole seconds are plenty of resolution for environmental data. MET is used instead of calendar time because MET keeps working even if the real-time clock is lost or never set.
- **A free function instead of a constructor.** Keeping `Sample` a plain aggregate means arrays like `Sample s[2];` just work with defaults, and `makeSample(...)` makes the field order explicit at the call site.

---

## Connections
- **Includes:** [ParamID](ParamID), [Status](Status).
- **Produced by:** every driver through the [Sensor Interface](Sensor-Interface) (`read()` fills a `Sample` array).
- **Consumed by:** [Main Program](Main-Program) now; the state table, SD logger and telemetry packer later.

---

## Questions you might get

**Q: How big is a Sample?**
**16 bytes** (measured), not the 10 bytes of the fields themselves. The compiler inserts padding so the 4-byte `float` and `uint32_t` start at 4-byte-aligned addresses. Reordering the fields to `value, MET_s, id, status` drops it to **12 bytes** (also measured). This matters only if thousands are stored in RAM or the struct is sent raw. See below.

**Q: Will you send `Sample`s directly over the radio?**
It's better not to `memcpy` the struct into a packet, because padding and byte order are compiler-dependent. A telemetry packer should serialize fields explicitly, which also allows compression (e.g. one `MET_s` per packet instead of per value).

**Q: Why seconds and not milliseconds?**
Environmental parameters change over minutes. Milliseconds would overflow a `uint32_t` in ~49.7 days, which is more than 15 but leaves little margin.

---

## Known gaps
- `float value = 0.0;` uses a `double` literal. `0.0f` is the cleaner spelling (harmless here because it's converted at compile time).
- There's no unit field; units are implied by `ParamID`. Document the unit for each ID (e.g. in a table on the [ParamID](ParamID) page) before telemetry is designed.

---

### Sources
1. Espressif, *ESP32-S3 Technical Reference Manual*, "Processor": single-precision FPU. <https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf>
2. cppreference, "Default member initializer." <https://en.cppreference.com/w/cpp/language/data_members#Member_initialization>

# Sensor Interface (`include/sensor.h`)

> **File:** `include/sensor.h` · **Layer:** Interfaces · **Lines:** 14

**In one sentence:** the contract every sensor driver must follow. It defines three functions (*name, start up, read*), so the rest of the system can treat a battery gauge, a CO₂ sensor, or a pH probe identically.

---

## Background you need

- A **pure virtual function** (`virtual … = 0;`) has no body. Any class containing one is **abstract**: you can't create a `Sensor` directly, only a class that *derives* from it and fills in every function [1].
- **Polymorphism:** code holding a `Sensor&` (reference) or `Sensor*` calls the right driver's `read()` at runtime, through a small lookup table called the *vtable*.
- A **virtual destructor** ensures that deleting a driver through a `Sensor*` runs the driver's own cleanup [2].

This is C++'s version of what other languages call an *interface*.

---

## Walkthrough

```cpp
class Sensor {
public:
    virtual ~Sensor() {}
    virtual const char* name() const = 0;          // "max17048": for logs and debugging
    virtual Status begin() = 0;                    // detect + configure the device
    virtual size_t read(Sample* out,               // caller's array to fill
                        size_t capacity,           // how many slots it has
                        uint32_t MET_s) = 0;       // timestamp to stamp on each sample
};                                                 // returns: # of samples written
```

---

## Why it's built this way

- **One interface for every sensor.** A future scheduler can hold `Sensor* sensors[]` and loop `begin()` / `read()` over all of them. Adding a sensor means writing a driver, not editing the scheduler. This is the *open/closed principle*: open for extension, closed for modification.
- **`read()` fills an array instead of returning one value.** Many chips measure several things at once: the MAX17048 gives voltage *and* charge, and a typical environmental sensor gives temperature, humidity and pressure. Returning a count lets one driver produce 1 *or* many samples.
- **The caller owns the memory** (`Sample* out, size_t capacity`). The driver never calls `new`/`malloc`, so memory use is fixed at compile time and can't fragment over a 15-day run. This follows JPL "Power of Ten" Rule 3 [3]. `capacity` lets the driver refuse to overflow the buffer.
- **The caller supplies the timestamp (`MET_s`).** Drivers don't need to know about clocks. All samples read in one cycle share one consistent time, and tests can pass any time they like.
- **`begin()` returns `Status`.** Start-up can fail (sensor unplugged), and the caller needs to know without crashing.
- **`name()` is `const`.** Asking a sensor its name can't change it, and the compiler enforces that.

---

## Connections
- **Includes:** [Sample](Sample), [Status](Status).
- **Implemented by:** [MAX17048 Driver](MAX17048-Driver); `FakeTempSensor` in [Unit Tests](Unit-Tests).
- **Will be used by:** the planned scheduler / state table in `src/services/`.

---

## Questions you might get

**Q: Isn't virtual dispatch too slow or big for a microcontroller?**
A virtual call costs one extra memory lookup, nanoseconds on a 240 MHz ESP32-S3, and each class has one small vtable in flash. Sensors are read every few seconds over a 100 kHz bus where a single transaction takes far longer. The cost is negligible compared with the testability and modularity it buys.

**Q: How do you know the interface actually works without hardware?**
`test_fake_sensor_through_interface` in [Unit Tests](Unit-Tests) builds a fake sensor and calls it *only* through a `Sensor&`.

**Q: What about actuators or the camera?**
They aren't sensors in this sense (they don't produce scalar `Sample`s). Expect separate `Actuator` and camera interfaces following the same style.

---

## Known gaps
- No `sleep()`/`powerDown()` hook yet. Duty cycling for power (a core CDH design goal) will likely need one.
- No way to ask a driver *which* `ParamID`s it produces or the minimum `capacity` it needs. The MAX17048 needs 2 and returns 0 if given less, which is easy to miss.

---

### Sources
1. cppreference, "Abstract class." <https://en.cppreference.com/w/cpp/language/abstract_class>
2. ISO C++ FAQ, "When should my destructor be virtual?" <https://isocpp.org/wiki/faq/virtual-functions#virtual-dtors>
3. G. J. Holzmann, "The Power of Ten: Rules for Developing Safety Critical Code," *IEEE Computer*, 2006. <https://spinroot.com/gerard/pdf/P10.pdf>

# Status (`include/status.h`)

> **File:** `include/status.h` · **Layer:** Shared types · **Lines:** 27

**In one sentence:** a 1-byte quality flag attached to every reading that answers *"can I trust this number?"*

---

## Background you need

In space systems, a sensor value without a validity flag is dangerous. A frozen, disconnected or saturated sensor can still produce a plausible-looking number. Flight software therefore carries **data-quality flags** alongside measurements, so decisions are only made on validated data. The pattern is common in spacecraft telemetry (often called "limit checking" and "validity bits").

Like [ParamID](ParamID), this is an `enum class … : uint8_t`.

---

## Walkthrough

| Value | Meaning | Who sets it |
|---|---|---|
| `OK` | Value read successfully and is in the plausible range | Driver |
| `STALE` | Value is too old to trust | **State table only** (future service), never a driver |
| `OUT_OF_RANGE` | Read worked, but the value is physically impossible | Driver |
| `BUS_ERROR` | Device didn't respond or timed out | Driver |
| `NOT_PRESENT` | Device not detected / no data yet (also the default) | Driver |

Two helper functions:

```cpp
inline bool isUsable(Status s) { return s == Status::OK; }
```
This is a single place that defines "trustworthy." If the rule ever changes, it changes here and nowhere else.

```cpp
inline const char* statusName(Status s) { switch (s) { case ...: return "OK"; ... }
                                          return "UNKNOWN_STATUS"; }
```
This turns a status into text for serial logs and the debug screen.

---

## Why it's built this way

- **Ownership rules are written down.** Only drivers know about bus errors, and only the state table knows about time, so `STALE` belongs to the state table. Clear ownership prevents two parts of the code from fighting over the same flag.
- **`isUsable` is strict (only `OK`).** For an unattended system (DR 5.0), it's safer to throw away a questionable reading than to act on it. An actuator decision based on a `STALE` CO₂ value could vent the habitat for no reason.
- **The `switch` has no `default:` on purpose.** With `-Wall -Werror` (see [Build Configuration](Build-Configuration)), GCC's `-Wswitch` warning makes it a **build error** if someone adds a new `Status` and forgets to add it here [1]. I confirmed this by compiling a test enum with a missing case, and the build failed as expected. A `default:` would silently hide the omission.
- **The final `return "UNKNOWN_STATUS"` is still needed.** In C++, an `enum class` variable can hold values outside its named list (e.g. via `static_cast`), so the compiler requires a return path after the switch. Without it, `-Wreturn-type` would fail the build.
- **`inline` in a header.** These are tiny functions used everywhere. `inline` allows the definition to live in the header without "multiple definition" link errors [2].

---

## Connections
- **Used by:** [Sample](Sample), [I2C Bus Interface](I2C-Bus-Interface) (return type of reads/writes), [Sensor Interface](Sensor-Interface), [ArduinoI2CBus Driver](ArduinoI2CBus-Driver), [MAX17048 Driver](MAX17048-Driver), [Main Program](Main-Program), [Unit Tests](Unit-Tests).

---

## Questions you might get

**Q: Why not return error codes or throw exceptions?**
Exceptions are commonly disabled on embedded targets (code size and unpredictable timing). A status value travels *with the data*, which an exception can't do. A reading logged to SD six hours ago still says whether it was good.

**Q: Why is `NOT_PRESENT` the default and not `OK`?**
Fail-safe default: data that was never filled in can never be mistaken for valid data.

**Q: What's the difference between `BUS_ERROR` and `NOT_PRESENT`?**
`NOT_PRESENT` means the device was never confirmed to exist (or failed its identity check). `BUS_ERROR` means it was working and then stopped responding. The difference matters for fault response: one is a wiring or assembly problem, the other is something failing mid-mission.

---

## Known gaps
- `STALE` is defined but nothing sets it yet, because the state table service doesn't exist yet.
- There's no "degraded but usable" level (e.g. sensor still warming up). That's fine for now, but be ready to say it was considered.

---

### Sources
1. GCC Manual, `-Wswitch` (enabled by `-Wall`). <https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html>
2. cppreference, "inline specifier." <https://en.cppreference.com/w/cpp/language/inline>