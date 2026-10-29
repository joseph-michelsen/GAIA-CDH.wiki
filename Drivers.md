The `src/drivers/` folder holds the **drivers** that use the rules and formats described in the shared contracts to actually communicates with each individual piece of hardware. In this way, shared contracts are like the job descriptions while the drivers are the employees hired to do specific jobs. In the driver layer of the software architecture, there are currently five types of drivers: bus access, sensor drivers, actuation drivers, the camera driver, and the radio driver.

| Driver | Type | Job |
|---|---|---|
| `ArduinoI2CBus` | Bus Access |  |
| `Max17048` | Sensor Driver |  |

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

# Battery Monitor (MAX17048)

- **File(s):** `max17048.h` and `max17048.cpp`
- **One-Sentence:** 

## Description

text

## Background

text

## Functions

text

## Design Decisions

text

## Dependencies

text