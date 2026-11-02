The `src/drivers/` folder holds the **drivers** that use the rules and formats described in the shared contracts to actually communicates with each individual piece of hardware. In this way, shared contracts are like the job descriptions while the drivers are the employees hired to do specific jobs. In the driver layer of the software architecture, there are currently five types of drivers: bus access, sensor drivers, actuation drivers, the camera driver, and the radio driver.

| Driver | Type | Job |
|---|---|---|
| `ArduinoI2CBus` | Bus Access | Moves bytes over the real I2C wires. |
| `MAX17048` | Sensor Driver | Turns the battery gauge chip's raw bytes into battery readings. |
| `BME680` | Sensor Driver | Reads air temperature [C], humidity [%RH], and pressure [Pa]. |
| `SCD30` | Sensor Driver | Reads CO2 concentration [ppm]. |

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

# Battery Gauge (MAX18048)

- **File(s):** `src/drivers/max17048.h` and `src/drivers/max17048.cpp`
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
| `MAX17048(I2CBus& bus)` | Creates the driver and records which bus to talk through. | Returns a new battery driver. |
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

# Temperature, Pressure, & Humidity (BME680)

- **File(s):** `src/drivers/bme680.h` and `src/drivers/bme680.cpp`
- **One-Sentence:** The air temperature, pressure, and humidity sensor (BME680).

## Description

The driver for the Bosch BME680 environmental sensor on the Adafruit BME680 board, which plugs into the Feather's STEMMA QT port. Every time it's asked, it reports three readings about the air inside the greenhouse.
 
| Slot | Reading | Unit |
|---|---|---|
| `out[0]` | `ParamID::AIR_TEMP`, air temperature | degrees Celsius (°C) |
| `out[1]` | `ParamID::HUMIDITY`, relative humidity | percent relative humidity (%RH) |
| `out[2]` | `ParamID::PRESSURE`, barometric pressure | pascals (Pa) |
 
It follows the same pattern as the battery gauge driver (check the chip, read raw numbers, convert them, sanity-check them, label them honestly), with two extra jobs: it must load the chip's own calibration before any reading means anything, and it must tell the chip to take a measurement and wait for it, instead of just reading a value that's always there.

## Background

- **BME680 Chip:** The BME680 contains four sensors in one tiny package: temperature, humidity, pressure, and a heated gas sensor for volatile organic compounds (VOCs). This driver uses the first three, and the gas sensor is left off.
- **Raw Readings:** The chip reports large whole numbers called ADC counts (an analog-to-digital converter turns a voltage into a number), and unlike the battery gauge, there's no simple conversion factor to multiply by to turn them into °C or Pa. Every BME680 is slightly different, so Bosch measures each chip at the factory and stores about 20 calibration coefficients inside it. Bosch's formulas combine the raw counts with those coefficients to produce real units, which is called compensation.
- **Temperature First:** Humidity and pressure sensors drift with temperature, so their formulas need the temperature. The temperature formula produces an intermediate value Bosch calls `t_fine`, which is passed straight into the pressure formula.
- **Forced ModeL:** The BME680 normally sits in sleep mode where it draws almost no power, so writing "forced mode" into one of its registers tells it to take one measurement, after which it goes back to sleep on its own. The driver has to wait for the measurement to finish before reading the results.
- **Oversampling:** The chip can take a measurement several times and average the results (×1, ×2, ×4, ×8 or ×16). More samples give less noise but take longer and use more power.
- **Status Byte and New Data Bit:** The first results register holds a status byte. Its top bit (bit 7) turns on when a fresh measurement is ready. The driver checks it before trusting the numbers.
- **20-Bit Values:** Temperature and pressure are 20-bit numbers spread over three registers: 8 bits + 8 bits + the top 4 bits of a third. The driver stitches them together with shifts: `(msb << 12) | (lsb << 4) | (xlsb >> 4)`. Humidity is a plain 16-bit number.
- **One Register Writes:** On I2C the BME680 expects writes as register/value pairs, and sending several values in one go doesn't fill consecutive registers like it does on many chips. However, reads do run through consecutive registers.
- **Configurable Address:** Adafruit's board answers at `0x77` by default, but connecting its SDO pin to ground changes it to `0x76`, so the constructor takes the address as an optional input.
- **Function Pointers:** `using DelayFn = void (*)(uint32_t ms);` names the type "a function that takes a number of milliseconds and returns nothing." The driver stores one and calls it whenever it needs to wait. On the board it's Arduino's `delay()`, but in the laptop tests it's a fake that only records how long it was asked to wait.

## Functions
 
| Function | Purpose | Returns |
|---|---|---|
| `BME680(I2CBus& bus, DelayFn delayMs, uint8_t address = 0x77)` | Creates the driver and records which bus to use, how to wait, and the chip's address. Doesn't touch the chip yet. | Returns a new BME680 driver. |
| `name()` | Reports the driver's name for logs. | Returns the text `"BME680"`. |
| `begin()` | Checks the chip's ID, resets it, reads its calibration and writes the measurement settings. | Returns `Status::OK` if everything worked, `NOT_PRESENT` if no BME680 answered, and `BUS_ERROR` if it answered but a later step failed. |
| `read(Sample* out, size_t capacity, uint32_t MET_s)` | Takes one measurement and writes three readings (temperature, humidity, pressure) into the caller's array, stamped with time `MET_s`. Sets the chip up again first if needed. Needs room for at least 3. | Returns the number of readings written (`3` normally, or `0` if the array was missing or too small). |
| `writeReg(uint8_t reg, uint8_t value)` | Writes one value to one register. | Returns the bus's `Status`. |
| `readCalibration()` | Reads the chip's two blocks of calibration bytes and unpacks them into the `cal_` coefficients. | Returns `OK`, or the bus's error. |
| `configure()` | Writes the oversampling and filter settings, leaving the chip asleep. | Returns `OK`, or the first write that failed. |
| `stillConfigured()` | Reads back the humidity setting to check the chip still remembers its configuration. | Returns `true` if the settings are still there. |
| `fillAll(Sample* out, Status status, uint32_t MET_s)` | Writes all three readings with value 0 and the same failure label. Used when there's no data. | Returns nothing. |
| `compensateTemperature(uint32_t adc, float& t_fine)` | Bosch's formula converting raw temperature to °C. Also hands back `t_fine` for the pressure formula. | Returns temperature in °C. |
| `compensatePressure(uint32_t adc, float t_fine)` | Bosch's formula converting raw pressure to Pa, corrected for temperature. | Returns pressure in Pa. |
| `compensateHumidity(uint16_t adc, float tempC)` | Bosch's formula converting raw humidity to %RH, corrected for temperature and clamped to 0–100. | Returns humidity in %RH. |

## Constants and Settings
 
| Constant | Value | Meaning |
|---|---|---|
| `kDefaultAddress` | `0x77` | I2C address. |
| `kSampleCount` | 3 | Readings per `read()`. |
| `kChipId` | `0x61` | Value the chip-ID register must hold. |
| `kRegChipId` | `0xD0` | Chip-ID register. |
| `kRegSoftReset` / `kSoftResetCmd` | `0xE0` / `0xB6` | Reset register and the "reset" command. |
| `kRegCtrlHum` | `0x72` | Humidity oversampling setting. | 
| `kRegCtrlMeas` | `0x74` | Temperature and pressure oversampling, and the mode (sleep/forced). |
| `kRegConfig` | `0x75` | Filter setting. |
| `kRegField` | `0x1D` | First results register (status, pressure, temperature, humidity). |
| `kRegCalib1` / `kRegCalib2` | `0x8A` (23 bytes) / `0xE1` (14 bytes) | Where the calibration coefficients live. |
| `kOsTemp` / `kOsPres` / `kOsHum` | ×2 / ×1 / ×16 | Oversampling for each measurement. |
| `kFilterOff` | off | The chip's smoothing filter. |
| `kMeasureMs` | 43 ms | Wait after starting a measurement. |
| `kResetMs` | 10 ms | Wait after a reset. |
| `kPollMs` / `kPollTries` | 10 ms / 5 | How often and how many times to check for "new data". |
| `kMinTempC` / `kMaxTempC` | −40 / 85 °C | Believable temperatures. |
| `kMinPressurePa` / `kMaxPressurePa` | 30 000 / 110 000 Pa | Believable pressures (300–1100 hPa). |
| Calibration byte positions | `kIdxT1Lsb`, `kIdxH1H2Lsb`, … | Where each coefficient sits inside the 37 calibration bytes. |
 
## Design Decisions
 
| Decision | Rationale | Implication |
|---|---|---|
| Using Bosch's formulas and register layout. | The compensation math is long and easy to get subtly wrong. Copying the manufacturer's reference avoids inventing anything. | Readings can be defended at a review as "the manufacturer's algorithm." |
| Custom driver instead of Bosch's or Adafruit's library. | Those libraries talk to Arduino's `Wire` directly, so they wouldn't fit the `sensor.h` and `i2c_bus.h` contracts, and couldn't be tested on a laptop. | Same structure and testability as every other driver. |
| Using forced mode (one measurement, then sleep). | The chip only draws measurement current for about 43 ms per reading and sleeps the rest of the time. | Minimizes power consumption. |
| Gas sensor left off. | Its heater uses far more power than the other three measurements combined. Adafruit also notes the gas reading needs a long burn-in and Bosch's closed-source library to become an air-quality number. There's no `ParamID` for gas yet anyway. | Keeps power low and the driver simple. Easy to add later if the team wants VOC data. |
| Wait function passed in (`DelayFn`) instead of calling Arduino's `delay()`. | The driver needs to wait, but including Arduino would stop it compiling on a laptop. | Keeps the driver hardware-free and testable, while tests can even check how long it waited. |
| Address passed in, defaulting to `0x77`. | The board can be strapped to `0x76`, for example to fit two BME680s on one bus. | No code change needed if the wiring changes. |
| Soft reset in `begin()`. | Settings left over from before a reboot can't cause surprises. | The chip always starts from a known state. |
| Checks the chip still remembers its settings before every reading (`stillConfigured()`). | If the sensor loses power (e.g. when sensor power is switched off to save energy), it forgets its settings. Without this check, humidity would quietly stop being measured but still be labelled `OK`. | Recovers automatically. |
| Retries `begin()` inside `read()` after any failure. | A reconnected cable or a power blip is picked up on the next reading with no reboot. | Same self-recovery as the battery gauge driver. |
| Reads all result bytes in one burst. | Status, pressure, temperature and humidity are guaranteed to come from the same measurement. | No mixing of old and new values. |
| Gives up after 5 checks for "new data". | A stuck chip can't trap the program in an endless wait, and worst case is about 93 ms (43 + 5 × 10). | Bounded timing similar to the I2C retries. |
| Writes registers one at a time (`writeReg()`). | The BME680 expects register/value pairs on I2C writes. | Prevents settings silently landing in the wrong registers. |
| A bad temperature marks all three readings `OUT_OF_RANGE`. | Pressure and humidity are both corrected using the temperature, so they can't be trusted if temperature is wrong. | Bad data doesn't sneak through on a technicality. |
| Humidity is clamped to 0–100 % instead of flagged. | That's what Bosch's reference driver does (small overshoots near 0 or 100 % are normal for the formula). | Matches the manufacturer's behavior. |
| Sanity limits from the data sheet's operating range. | Readings outside the sensor's specified range can't be trusted. | Sourced and defensible thresholds. |
| Pressure reported in Pa. | Pascals are the SI unit, matching volts and °C elsewhere. |  |
| Always writes 3 readings even on failure (`fillAll()`). | All three are always accounted for, with a label explaining why there's no value. | Missing data is visible and never silently absent. |
| `kSampleCount` is public. | Callers can size their arrays without hard-coding 3 (e.g. `Sample env[BME680::kSampleCount];`. | If the driver ever adds a reading, callers adjust automatically. |

# CO2 (SCD30)

- **File(s):** `src/drivers/scd30.h` and `src/drivers/scd30.cpp`
- **One-Sentence:** The CO2 concentration sensor (SCD-30).

## Description

The driver for the Sensirion SCD30 CO2 sensor on the Adafruit SCD-30 board, which plugs into the STEMMA QT chain. Every time it's asked, it reports one reading.
 
| Slot | Reading | Unit |
|---|---|---|
| `out[0]` | `ParamID::CO2`, carbon dioxide concentration | parts per million (ppm) |
 
It follows the same pattern as the other sensor drivers (check the sensor, read, sanity-check, label honestly), but the SCD30 is a different kind of chip. 

1. It works by commands, not registers, so the driver sends it 2-byte commands and every 2-byte value comes with a checksum. 
2. It measures on its own schedule, so the sensor runs continuously, taking a measurement every 2 seconds. The driver asks "is a new one ready?" and then fetches it. 
3. It needs to know the air pressure to report CO2 correctly. The driver can be fed the BME680's pressure reading.

## Background
 
- **NDIR Measurements:** The sensor uses non-dispersive infrared (NDIR) by shining infrared light through a small chamber of air. CO2 molecules absorb one particular infrared wavelength, so the less light that reaches the detector, the more CO2 there is.
- **Pressure:** NDIR effectively counts CO2 molecules in the chamber, so at lower pressure the same air has fewer molecules in the same space. The sensor is calibrated for sea-level pressure, so it needs to measure the current pressure to accommodate. The sensor accepts the ambient pressure as an argument to its "start measuring" command, so it can correct the reading itself.
- **Commands Instead of Registers:** The BME680 is like a row of numbered mailboxes, but the SCD30 is more like a vending machine. You press a 2-byte button (a command, such as `0x0202` for "is data ready?"), wait briefly, then collect the answer.
- **No Repeated Start:** The register-style read used by the other drivers keeps hold of the bus between "which register" and "send me the data" (a.k.a. a repeated start). The SCD30 doesn't support that, so the command and the answer must be two separate transactions, each ending with a STOP. That's why this driver uses the bus's plain `write()` and `read()` functions instead of `readRegs()`.
- **Checksums (CRC-8):** Every 2-byte value sent in either direction is followed by a 1-byte checksum, calculated from the two bytes. The receiver recalculates it, and if it doesn't match, the data was corrupted on the wires. Sensirion uses CRC-8 with polynomial `0x31` and start value `0xFF`.
- **Words:** Sensirion calls each 2-byte value a word, and on the wire every word is 3 bytes (2 data bytes plus its checksum).
- **Floating-Point Values:** The measurement reply contains three 32-bit floating-point numbers (CO2, temperature, humidity), each sent as two words, most significant first. The driver puts the 32 bits back together and reinterprets them as a `float`, the same IEEE-754 format the ESP32 uses.
- **Continuous Measurement:** Once started, the SCD30 measures by itself at a fixed interval (2–1800 seconds). Command `0x0202` answers `1` when a fresh measurement is waiting.
- **Non-Volatile Settings:** The measurement interval and the self-calibration setting are saved inside the sensor and survive power loss. After power returns, the sensor even resumes measuring on its own.
- **Clock Stretching:** While the SCD30 prepares an answer, it holds the I2C clock line low to say "wait." Normally that lasts up to 12 ms, but up to 150 ms can happen about once a day during internal calibration. The controller must be willing to wait, and if it gives up first, that transfer fails.

## Functions
 
| Function call | Purpose | Returns |
|---|---|---|
| `SCD30(I2CBus& bus, DelayFn delayMs)` | Creates the driver and records which bus to use and how to wait. Doesn't touch the sensor yet. | Returns a new SCD30 driver. |
| `name()` | Reports the driver's name for logs. | Returns the text `"SCD30"`. |
| `begin()` | Asks for the firmware version to confirm the sensor is there, makes sure the interval is 2 s and self-calibration is off, then starts continuous measurement. | Returns `OK` if measuring started, `NOT_PRESENT` if no valid reply, and `BUS_ERROR` if a later step failed. |
| `read(Sample* out, size_t capacity, uint32_t MET_s)` | Waits (up to ~2.75 s) for the next measurement, reads it, and writes one CO2 reading stamped with `MET_s`. Sets the sensor up again first if needed. | Returns `1` normally, or `0` if the array was missing or too small. |
| `setAmbientPressure(float pressurePa)` | Converts pascals to millibar and, if it changed by 2 mbar or more, restarts measurement with the new value. Outside the supported 700–1200 mbar, compensation is switched off. | Returns `OK`, or the bus's error. |
| `crc8(const uint8_t* data, size_t len)` | Calculates Sensirion's checksum. | Returns the 1-byte checksum. |
| `sendCommand(uint16_t command)` | Sends a 2-byte command. | Returns the bus's `Status`. |
| `sendCommand(uint16_t command, uint16_t argument)` | Sends a command plus a 2-byte argument and its checksum (5 bytes). | Returns the bus's `Status`. |
| `query(uint16_t command, uint16_t* words, size_t count)` | Sends a command, waits 10 ms, reads `count` words in a separate transaction, and checks every checksum. | Returns `OK`, or `BUS_ERROR` on a failed transfer or a bad checksum. |
| `startMeasuring()` | Sends "start continuous measurement" with the current pressure setting. | Returns the bus's `Status`. |

## Constants and Settings

| Constant | Value | Meaning |
|---|---|---|
| `kAddress` | `0x61` | I2C address (fixed). |
| `kSampleCount` | 1 | Readings per `read()`. | 
| `kCmdStartContinuous` | `0x0010` | Start measuring (argument = pressure in mbar, 0 = off). |
| `kCmdMeasurementInterval` | `0x4600` | Get/set interval in seconds. |
| `kCmdDataReady` | `0x0202` | "Is a new measurement ready?" |
| `kCmdReadMeasurement` | `0x0300` | Read CO2, temperature, humidity. |
| `kCmdAutoCalibration` | `0x5306` | Get/set automatic self-calibration. |
| `kCmdFirmwareVersion` | `0xD100` | Read firmware version. |
| CRC-8 settings | poly `0x31`, start `0xFF` | Checksum on every word. |
| `kIntervalS` | 2 s | Measurement interval. |
| `kAscOff` | 0 | Self-calibration off. |
| `kCommandDelayMs` | 10 ms | Wait between a command and its reply. |
| `kPollMs` / `kPollTries` | 100 ms / 25 | How often and how many times to ask "data ready?". |
| `kMinPressureMbar` / `kMaxPressureMbar` | 700 / 1200 mbar | Pressures the sensor can compensate for. |
| `kPressureStepMbar` | 2 mbar | Smallest pressure change worth sending. |
| `kMinCo2Ppm` / `kMaxCo2Ppm` | 0 / 40 000 ppm | Believable readings. |

## Design Decisions
 
| Decision | Rationale | Implication |
|---|---|---|
| Added plain `write()` and `read()` to `i2c_bus.h`. | The SCD30 has no registers and doesn't allow a repeated start, so `readRegs()` can't talk to it. This was the known limitation of the original bus contract. | Any future command-style sensor (i.e. most Sensirion parts) can use the same two functions. Existing drivers are unchanged. |
| Only CO2 is reported (not the SCD30's own temperature and humidity). | The BME680 already provides `AIR_TEMP` and `HUMIDITY`. Two sources for one `ParamID` would conflict once a state table stores the latest value of each. | **Decide: If the team prefers the SCD30's humidity, or wants both, they need separate `ParamID`s.** |
| Pressure compensation fed from the BME680. | The sensor corrects itself if told the real pressure. | The two sensors work together, as `main.cpp` passes the BME680's pressure in each cycle. |
| Pressure resent only when it changes by ≥ 2 mbar. | The BME680 reading wobbles slightly, and each change restarts the measurement. A 1 mbar error is only about 0.1 % of the CO₂ reading. | Avoids restarting the sensor every cycle for no benefit. |
| Automatic self-calibration (ASC) turned off. | ASC assumes the sensor regularly sees fresh outdoor air at about 400 ppm, and adjusts itself to match. A sealed greenhouse never sees outdoor air, so ASC would slowly correct the sensor in the wrong direction (Adafruit's guide lists those same requirements: fresh air and 7 readings at least 18 hours apart). | Protects calibration over the mission. Forced recalibration against a known reference remains an option before deployment. |
| Non-volatile settings written only when different. | Interval and ASC are stored in the sensor's permanent memory. Reading first and writing only if needed avoids rewriting that memory on every boot. | A cautious habit for long-life hardware. |
| Firmware-version query as the identity check. | The SCD30 has no chip-ID register. A reply with a valid checksum from address `0x61` is the best available proof it's an SCD30. | Same goal as the other drivers' identity checks. |
| Every checksum verified (any mismatch = `BUS_ERROR`). | Corrupted data is thrown away rather than turned into a wrong CO2 value. | Ensures nothing ever acts on bad data. |
| Exactly 0 ppm reported as `NOT_PRESENT`. | Adafruit notes the first reading after start-up is normally 0 while the sensor warms up. Real air is never 0 ppm, and `NOT_PRESENT` means "no data received yet." | A warm-up zero can't be mistaken for a real reading. |
| Not-a-number and outside 0–40,000 ppm = `OUT_OF_RANGE`. | 40,000 ppm is the top of the sensor's range, so a reading above it or a garbage float can't be trusted. | Sourced thresholds, same as the other drivers. |
| Waits at most ~2.75 s for data. | A sensor that stopped measuring can't trap the program forever. After giving up, the driver runs `begin()` again next time, which restarts measuring. | Bounded timing and self-recovery. |
| A 10 ms wait between every command and reply. | Gives the sensor time to prepare its answer, so it doesn't need to stretch the clock as long. | Matches Sensirion's reference driver and reduces clock-stretching trouble on the ESP32. |
| 2 s measurement interval. | The sensor's default, and it matches the 2 s test loop. | **Decide: Sensirion lists about 19 mA average at a 2 s interval, but a longer interval should use less energy, which matters for the power budget.** |

# Real Time Clock (PCF8523)

- **File(s):** `src/drivers/pcf8523.h` and `src/drivers/pcf8523.cpp`
- **One-Sentence:** 

## Description



## Background



## Functions



## Constants and Settings



## Design Decisions



# Local Storage (SD Card)

- **File(s):** `src/drivers/sd_card.h` and `src/drivers/sd_card.cpp`
- **One-Sentence:** 

## Description



## Background



## Functions



## Constants and Settings



## Design Decisions

