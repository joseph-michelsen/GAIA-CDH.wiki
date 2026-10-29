The `src/drivers/` folder holds the **drivers** that use the rules and formats described in the shared contracts to actually communicates with each individual piece of hardware. In this way, shared contracts are like the job descriptions while the drivers are the employees hired to do specific jobs. In the driver layer of the software architecture, there are currently five types of drivers: bus access, sensor drivers, actuation drivers, the camera driver, and the radio driver.

| Driver | Type | Job |
|---|---|---|
| `ArduinoI2CBus` | Bus Access | Moves bytes over the real I2C wires. |
| `Max17048` | Sensor Driver | Turns the battery gauge chip's raw bytes into battery readings. |

- **Header and Source Pairs:** Each driver is split into two files. The header file (i.e. `.h`) is like a menu that outlines the functions of the driver and what it stores, while the source file (i.e. `.cpp`) is like a kitchen that contains the actual code that runs. 

- **Following a Contract:** A line such as `class Max17048 : public Sensor` means that `Max17048` agrees to do the jobs described by `class Sensor` in the `sensor.h` file. Each function that fills in a required function is marked `override`.

- **References:** A line like `I2CBus& bus` is a reference to a bus that already exists somewhere else, which allows for **dependency injection** where all drivers are handed what it needs instead of creating them. Sensor drivers are handed the I2C bus when they are created. By doing setting it up this way, drivers are simply handed a bus but that bus can either be the physical wires when the actual sensor is connected, or a simulated bus for a fake sensor during tests.

- **Member Variables:** Variables that end in an underscore like `name_` are defined to exist only as long as the driver that created them exists, such as what bus the driver is using or whether the sensor was found.

# Arduino I2C Bus 

- **File(s):** `src/drivers/arduino_i2c_bus.h` and `src/drivers/arduino_i2c_bus.cpp`)
- **One-Sentence:** The real I2C bus.

## Description

This is the driver that physically sends and receives bytes on the I2C wires. It fills in the three abilities outlined in `i2c_bus.h` (check address, read registers, write registers) using Arduino's built-in `Wire` library. It also adds a retry feature for brief glitches and a timeout feature so a broken sensor can't freeze the program.

## Background

- **Arduino Wire Library:** This is the standard Arduino tool for I2C, and this driver uses:

| `Wire` Function | Description |
|---|---|
| `begin(sda, scl, hz)` | Start the I2C hardware on pins `sda` and `scl` at speed `hz`. |
| `setTimeOut(ms)` | Give up on any single conversation that takes longer than `ms` [ms]. |
| `beginTransmission(addr)` | Start preparing a message for the device at `addr`. |
| `write(byte)` | Add a byte to the message. |
| `endTransmission()` | Send the message, and return `0` if it worked and another number if it didn't. |
| `requestFrom(addr, n)` | Ask the device at `addr` for `n` bytes and return how many were actually receieved. |
| `read()` | Take the next received byte. |

- **Two-Wire:** `TwoWire` is the type of Arduino's I2C objects. The ESP32-S3 has two I2C controllers, available as `Wire` and `Wire1`.

## Functions

| Function | Purpose | Returns |
|---|---|---|
| `ArduinoI2CBus(TwoWire& wire)` | Creates the bus driver and records which I2C controller (`Wire` or `Wire1`) it will drive, but doesn't touch the hardware. | Returns a new bus driver. |
| `begin(uint8_t sda, uint8_t scl, uint32_t hz, uint16_t timeout_ms)` | Starts the I2C hardware on pins `sda` and `scl` at speed `hz` [bps] and sets the timeout [ms]. | Returns `true` if the hardware started, otherwise `false`. |
| `probe(uint8_t addr)` | Calls out address `addr` with no data and listens for an ACK (used for start-up scan). | Returns `true` if a device answered, otherwise `false`. |
| `readRegs(uint8_t addr, uint8_t reg, uint8_t* out, size_t len)` | Reads `len` bytes from the device at `addr`, starting at register `reg`, into the caller's array `out`. Tries up to 3 times. | Returns `Status::OK` if all bytes arrived, or `Status::BUS_ERROR` if the request was invalid or all 3 tries failed. |
| `writeRegs(uint8_t addr, uint8_t reg, const uint8_t* data, size_t len)` | Writes `len` bytes from the caller's array `data` to the device at `addr`, starting at register `reg`. Tries up to 3 times. | Returns `Status::OK` if the device accepted the bytes, or `Status::BUS_ERROR` if all 3 tries failed. |
 
## Constants and Settings
 
| Value | Set In | Meaning |
|---|---|---|
| `kMaxAttempts = 3` | `arduino_i2c_bus.h` | How many times to try a read or write before giving up. | 
| 2 ms | `arduino_i2c_bus.cpp` | Amount of time to pause between attempts. |
| 32 bytes | `arduino_i2c_bus.cpp` | Largest single read allowed. |
| 100 000 Hz | `main.cpp` | Bus speed. |
| 50 ms | `main.cpp` | Timeout for each conversation. |

## Design Decisions

| Decision | Rationale | Implication |
|---|---|---|
| Wraps Arduino's `Wire` library behind the `i2c_bus.h` contract. | Sensor drivers never touch `Wire` directly. Only this one class does. | Every sensor driver can be tested on a laptop, and switching hardware means changing only this class. |
| Stores which controller it uses (i.e. `TwoWire& wire_`) instead of always using `Wire`. | The ESP32-S3 has two I2C controllers. | The same code can run bus 0 (`Wire`) and bus 1 (`Wire1`) as two separate objects. |
| `explicit` constructor. | Prevents silently converting a `Wire` object into a bus driver somewhere unintentionally. | A small guard against confusing bugs. |
| Repeated START between "which register" and "send data". | Many chips expect it, and it keeps the bus held for the whole conversation. | Reliable reads from the widest range of sensors. |
| Up to 3 attempts with a 2 ms pause. | I2C glitches are often momentary, so a retry usually succeeds, and a fixed limit means a dead chip can't trap the program in an endless loop. | Recovers from small hiccups automatically. |
| A timeout on every conversation. | A faulty chip can hold the clock wire low indefinitely, so without a timeout the whole microcontroller would hang waiting. | A broken sensor costs a fraction of a second per attempt, not the whole mission. |
| Safety checks before reading. | Bad requests are rejected before they reach the hardware or overflow memory. | Turns programming mistakes into a `BUS_ERROR` instead of corrupted memory. |
| Every failure becomes `Status::BUS_ERROR`. | The rest of the system only needs to know the bus failed. | Bus problems flow straight into each reading's quality label. |
| `begin()` is separate from the constructor and returns `true`/`false`. | The driver object is created before the program starts running, but the hardware should only be started at a controlled moment in `setup()`, after the sensor power pin is switched on. | Start-up order is explicit and a failure can be reported instead of crashing. |

## Dependencies 

- `i2c_bus.h` is the contract that this driver fills in.
- `Wire.h` is the library that actually drives the I2C hardware, and brings in the rest of the Arduino core which supplies `delay()`.
- `arduino_i2c_bus.cpp` depends only on its own header `arduino_i2c_bus.h`.

# Battery Monitor

- **File(s):** `max17048.h` and `max17048.cpp`
- **One-Sentence:** The battery gauge (MAX17048).

## Description

This is the driver for the MAX17048 battery gauge that is built into the ESP32-S3 Feather MCU. It outputs the battery voltage `BATT_VOLTAGE` [V] and the battery state of charge `BATT_SOC` [%].

## Background

- **Battery Gauge:** Measuring a lithium battery's voltage is easy, but voltage alone is a poor guide to how much energy is left. The MAX17048 runs a built-in battery model to estimate the state of charge (SOC) as a percentage.

- **Registers:** Each is 16 bits (2 bytes), with the more significant byte sent first.

| Register | Address | Step Interval | Holds |
|---|---|---|---|
| VCELL | `0x02` | 78.125 microvolts. | Battery voltage. |
| SOC | `0x04` | 1/256 of a percent. | State of charge. |
| VERSION` | `0x08` | N/A | A version code starting `0x001_`, used to confirm the chip's identity. |
 
- **Conversion:** Chips report whole-number "counts" not volts. The datasheet says how much each count is worth, and the driver multiplies.

- **Masking:** `version & 0xFFF0` keeps the first three hex digits and blanks out the last one, which lets the identity check accept any production version `0x0010` through `0x001F`.

## Functions

| Function | Purpose | Returns |
|---|---|---|
| `Max17048(I2CBus& bus)` | Creates the driver and records which bus to talk through. | Returns a new battery driver. |
| `name()` | Reports the driver's name for logs. | Returns text `"max17048"`. |
| `begin()` | Reads the VERSION register, checks it matches a MAX17048, and remembers the answer in `present_`. | Returns `Status::OK` if the device is confirmed, otherwise `Status::NOT_PRESENT`. |
| `read(Sample* out, size_t capacity, uint32_t MET_s)` | Reads voltage and charge, converts them to volts and percent, sanity-checks them, and writes two readings into the caller's array, stamped with time `MET_s`. Needs room for at least 2. | Returns the number of readings written (`2` normally, or `0` if the array was missing or too small). |
| `readWord(uint8_t reg, uint16_t& value)` | Reads one 2-byte register through the bus and combines the bytes into a single 16-bit number. | Returns the bus's `Status`. The number goes into `value` only if the read succeeded. |

## Constants and Settings
 
| Constant | Value | Meaning |
|---|---|---|
| `kAddress` | `0x36` | The chip's I2C address. |
| `kRegVcell` | `0x02` | Voltage register. | 
| `kRegSoc` | `0x04` | State-of-charge register. | 
| `kRegVersion` | `0x08` | Version register. |
| `kVoltsPerBit` | 78.125 µV | Volts per count of VCELL |
| `kPercentPerBit` | 1/256 % | Percent per count of SOC |
| `kMinVolts` | 2.5 V | Lowest believable voltage. |
| `kMaxVolts` | 4.5 V | Highest believable voltage. |
| `kMaxPercent` | 110 % | Highest believable charge. |
| Version check | `(version & 0xFFF0) == 0x0010` | Accepts versions `0x0010`–`0x001F` |
 
## Design Decisions
 
| Decision | Why | How it fits the bigger picture |
|---|---|---|
| Handed a bus (`I2CBus& bus_`) instead of using Arduino directly. | The driver contains all the knowledge about the chip and none about the wires. | It compiles and runs on a laptop so tests can feed it any register values, including broken ones. |
| Identity check in `begin()`. | Another chip could, in principle, answer at the same address, so checking VERSION confirms it's the right chip before trusting its numbers. | Prevents confidently reporting nonsense from the wrong device. |
| Remembering whether the chip was found (`present_`). | Avoids rechecking identity on every read when everything is fine. | Keeps normal reads short. |
| Retries `begin()` inside `read()` if the chip wasn't found. | A loose connector reseated later is picked up automatically with no reboot. | Self-recovery without anyone present. |
| Always writes 2 readings, even when the chip is missing. | Both readings are always accounted for, and the label explains why a value can't be used. | Missing data is visible in logs and telemetry. |
| Voltage and charge get separate labels. | If one register read fails the other reading is still reported honestly. | One problem doesn't throw away good data. |
| Sanity limits based on the data sheet. | The chip runs off the battery and only works between 2.5 and 4.5 V, so a reading outside that range must be corrupted data, not a real battery state. | A sourced threshold rather than a guess. |
| Conversions happen once in the driver. | Everyone else receives volts and percent directly. | Chip-specific math lives only where the chip is understood. |
| Reports both voltage and charge. | Charge is a model estimate, while voltage is a direct measurement, so having both lets the ground station cross-check the model, and low voltage is a more conservative trigger for power saving. | Allows for a built-in power state cross-check. |
| `readWord()` is private. | It's an internal helper, so nothing outside the driver should read raw registers. | Keeps the driver's public face limited to the `sensor.h` contract. |
| Constants kept private to the `.cpp` file (anonymous namespace). | Many future drivers will have their own `kAddress`, `kRegVersion` and so on. | No name clashes between drivers. |

## Dependencies

- `sensor.h` is the contract that this driver fills in.
- `i2c_bus.h` is the contract for the bus that it's handed. 
- `<stdint.h>` for fixed-size number types like `uint16_t` and `<stddef.h>` for `size_t`.
- `max17048.cpp` depends only on its own header `max17048.h`.