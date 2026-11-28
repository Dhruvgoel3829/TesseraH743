# TesseraH743 bring-up checklist

Work through these steps in order. Nothing here has been confirmed on real
hardware by this repository; tick items only after observing them on the board.
**Remove all propellers before any motor test.**

## 0. Before power

- [ ] Inspect the board for solder bridges, especially around the MCU, the 5 V
      buck (MP9943GQ-Z), USB connector, and the 3.3 V regulator.
- [ ] Confirm the 8 MHz resonator is populated on PH0/PH1.
- [ ] Confirm no shorts between 3V3 and GND, and between VBATT and GND.
- [ ] Identify the SWD pads (PA13/PA14) and a ground point.
- [ ] Have a current-limited bench supply ready (start at ~100 mA).

## 1. First power-up (current limited)

- [ ] Apply power through the current-limited supply. No USB yet.
- [ ] Confirm input current is low (no short, no hot parts).
- [ ] Measure the 5 V buck output and the 3V3 rail.
- [ ] Check MCU is not resetting (NRST high, no excessive current).
- [ ] Verify the regulator does not overheat with no load.

## 2. SWD and MCU

- [ ] Connect an ST-Link or Black Magic probe to SWDIO/SWCLK/GND.
- [ ] Read the chip ID and confirm it is an STM32H743 (2 MB flash).
- [ ] Confirm flash size reads 2048 KB. If it reads 1024 KB, the MCU is a VGT6
      and `FLASH_SIZE_KB` must change.
- [ ] Erase and read back a small region to confirm flash access.

## 3. Bootloader and USB

- [ ] Flash `TesseraH743_bl.hex` (built with `Tools/scripts/build_bootloaders.py
      TesseraH743`).
- [ ] Confirm the bootloader LED (PE9) behaves as expected.
- [ ] Plug in USB-C and confirm the device enumerates.
- [ ] Confirm VBUS detect on PE2 reads correctly.
- [ ] If USB is unreliable, note it: the ceramic resonator makes USB marginal;
      HSI48 + CRS is the fallback to investigate.

## 4. Firmware

- [ ] Flash the copter firmware (USB or SD-card bootloader flashing).
- [ ] Confirm the board boots and the firmware version is reported.
- [ ] Confirm the two LEDs (PE9, PA7) and the buzzer (PA15) respond.

## 5. Sensors

- [ ] IMU1 (BMI270 on SPI1) is detected.
- [ ] IMU2 (BMI270 on SPI4) is detected.
- [ ] Both IMUs report plausible, steady acceleration and gyro values.
- [ ] Tilt the board and confirm each IMU responds.
- [ ] Confirm both IMUs share the same orientation and that `ROTATION_NONE`
      matches the board forward/right/up frame. If not, change both
      `IMU ... ROTATION_*` lines to the same value.
- [ ] Barometer (BMP280 on I2C2, 0x76) is detected and pressure/altitude are
      plausible.
- [ ] If a compass is connected to I2C1, confirm it is detected.

## 6. Storage

- [ ] Insert a microSD card; confirm it mounts.
- [ ] Confirm logging can start and stop and that a log file is written.
- [ ] Confirm the W25Q128 dataflash is detected and usable for logging.
- [ ] Confirm parameter storage survives a power cycle.

## 7. Power sensing

- [ ] With battery monitoring enabled, apply a known voltage to VBATT and check
      the reported voltage (remember the divider is ~4.03:1 and the range is
      about 13.3 V).
- [ ] Set `BATT_CURR_PIN=11` and `BATT_AMP_PERVLT` via MAVLink (no firmware
      change needed) and confirm current reads correctly.

## 8. Motor and servo outputs (NO PROPELLERS)

- [ ] Confirm M1-M10 map to the expected pins and timer channels.
- [ ] Run the motor test at low throttle one motor at a time.
- [ ] Confirm motor order and direction.
- [ ] Confirm DShot/bidirectional DShot works on M1, M3, M5, M7.
- [ ] Confirm servos on PE5/PE6 and the LED strip on PA8.

## 9. RC link

- [ ] Connect the ELRS receiver to USART1 (RX PA10 / TX PA9).
- [ ] Confirm `SERIAL2_PROTOCOL 23` and that RC channels appear in the GCS.
- [ ] Bind and verify failsafe behaviour.

## 10. Before flight

- [ ] Complete accelerometer and compass calibration.
- [ ] Confirm all sensors are healthy and no pre-arm failures remain.
- [ ] Re-check the IMU rotations against the physical mounting.
- [ ] Fly only after every item above has been observed on the real board.
