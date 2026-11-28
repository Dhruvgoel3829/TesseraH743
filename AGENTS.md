# AGENTS.md -- instructions for AI agents working on this repo

Project: custom STM32H743 flight controller (**TesseraH743**).
Primary firmware target: **ArduPilot**. PX4 compatibility is a nice-to-have, later.
The PCB (v1) is **already fabricated**. Do not propose hardware redesigns; work around
hardware in firmware or document errata.

**Starting state: nothing exists yet.** No repo files, no hwdef, no docs. You create everything
from scratch, and you verify every pin yourself (section 5) instead of trusting this file blindly.

## 0. Rules (read first)
1. **Never guess part numbers or pin assignments.** If a fact is under "Open questions", stop and ask the human.
2. **Do not change the pin map** in section 3. It matches the fabricated board.
3. **Validate every hwdef change** with ArduPilot's generator (section 5) before saying it works.
4. **Never claim hardware is tested.** Say "generator passes" or "builds", not "works", until the human confirms on a real board.
5. Keep licenses separate: hardware files = CC BY-NC-SA 4.0; `firmware/` = GPL-3.0 (derived from ArduPilot).
6. Do not commit secrets, personal email addresses, or build artifacts (`build/`, `*.apj`, `*.bin`).
7. Small commits, one concern each, clear messages.
8. `hardware/bom.csv` may come from a different board revision (it lists ICM-42688-P and DPS310, but the
   fabricated board uses BMI270 and BMP280). **Do not take part numbers from the BOM file.** Use section 2/3.

## 1. Repo structure to create
```
.
├── README.md
├── AGENTS.md
├── LICENSE-HARDWARE.md        CC BY-NC-SA 4.0 text
├── LICENSE-FIRMWARE.md        GPL-3.0 text
├── hardware/
│   ├── easyeda/               exported project file
│   ├── schematic.pdf
│   ├── gerbers/
│   ├── bom.csv
│   └── pick-and-place.csv
├── firmware/
│   ├── ardupilot/TesseraH743/ hwdef.dat, hwdef-bl.dat, defaults.parm
│   └── px4/                   (later) board files
├── docs/
│   ├── pinout.md              full pin table (section 3)
│   ├── bring-up-checklist.md
│   └── errata.md
└── images/
```

## 2. Hardware facts
- MCU: STM32H743 in LQFP100, 8 MHz Murata ceramic resonator (CSTNE8M00GH5L000R0) on PH0/PH1.
- IMUs: 2x **BMI270** (SPI). Barometer: **BMP280** (I2C, address 0x76).
- Storage: W25Q128 SPI flash + microSD (SDMMC1). USB Type-C.
- Buck regulator: **LMR14030SDDA** (human-stated).

### Resolved
- MCU: STM32H743**VIT6** (2 MB flash), `FLASH_SIZE_KB 2048`.
- Final board name: **TesseraH743**.
- Both IMUs are mounted in the same exact orientation and must use the same rotation.
- Current-sense pin/scale: configured at runtime via MAVLink (`BATT_CURR_PIN=11`,
  `BATT_AMP_PERVLT`), not in the hwdef.

### Open questions (ask the human; do not assume)
- Real `APJ_BOARD_ID` (9999 is a placeholder).

## 3. Pin map (fabricated board)
| Function | Pins |
|---|---|
| IMU1 SPI1 | SCK PA5, MISO PA6, MOSI PD7, CS PC15, INT PB2 |
| IMU2 SPI4 | SCK PE12, MISO PE13, MOSI PE14, CS PE11, INT1 PE15 (INT2 tied to GND) |
| Flash SPI2 (W25Q128) | CS PB12, SCK PB13, MISO PB14, MOSI PB15 |
| SPI3 (broken out) | SCK PB3, MISO PB4, MOSI PB5, CS PD4 |
| Baro I2C2 (BMP280, 0x76) | SCL PB10, SDA PB11 |
| External I2C1 | SCL PB6, SDA PB7 |
| Motors M1-M10 | PA3, PA2, PA1, PA0, PB0, PB1, PD12, PD13, PD14, PD15 |
| Servos / LED strip | PE5, PE6 / PA8 |
| UART1 (ELRS receiver) | RX PA10, TX PA9 |
| UART2 | RX PD6, TX PD5 |
| UART3 | RX PD9, TX PD8 |
| UART4 | RX PB8, TX PB9 |
| UART6 | RX PC7, TX PC6 |
| UART7 | RX PE7, TX PE8 |
| UART8 | RX PE0, TX PE1 |
| SD (SDMMC1) | D0-D3 PC8-PC11, CK PC12, CMD PD2 |
| USB | D- PA11, D+ PA12, detect PE2 |
| CAN pins (no transceiver on board) | RX PD0, TX PD1 |
| SWD | SWDIO PA13, SWCLK PA14 |
| ADC | VBATT PC0 (100k:33k divider), CURR PC1, RSSI PC5 |
| Misc | buzzer PA15, LED1 PE9, LED2 PA7 |

Caveats: battery divider only reads ~13.3 V (3S); VBATT is normally unconnected, so the battery monitor should
default to **disabled**. USB tolerance with the ceramic resonator is marginal; HSI48 + CRS is the firmware fallback.

## 4. Tasks, in order
### Phase 1 -- scaffold
1. Create the folder structure and a `.gitignore` (build outputs, `*.apj`, `*.bin`, editor files).
2. Add both license files. Write the README from the project description the human provides.

### Phase 2 -- ArduPilot port (create from scratch)
1. Get a reference: shallow/sparse-clone ArduPilot (`git clone --depth 1 --filter=blob:none --sparse ...`, then
   `git sparse-checkout set libraries/AP_HAL_ChibiOS/hwdef`). Use `MatekH743` (hwdef.dat and hwdef-bl.dat) and
   `MatekH743-bdshot` as templates; this board's motor/UART pins closely follow them.
2. **Verify every pin's alternate function** against `scripts/STM32H743xx.py` (section 5) before writing anything.
3. Write `hwdef.dat`:
   - MCU `STM32H7xx STM32H743xx`, `OSCILLATOR_HZ 8000000`, `FLASH_SIZE_KB` per the resolved MCU, `FLASH_RESERVE_START_KB 128`,
     `STM32_ST_USE_TIMER 12`, `define CH_CFG_ST_RESOLUTION 16`, `STORAGE_FLASH_PAGE 14`, `define HAL_STORAGE_SIZE 32768`.
   - IMUs: `SPIDEV bmi270_1 SPI1 DEVID1 IMU1_CS MODE3 1*MHZ 10*MHZ`, `SPIDEV bmi270_2 SPI4 ...`, and
     `IMU BMI270 SPI:bmi270_1 ROTATION_NONE` (same for 2). Set rotations only after the human confirms orientation.
   - Baro: `BARO BMP280 I2C:0:0x76` with `I2C_ORDER I2C2 I2C1`. Dataflash: `SPIDEV dataflash SPI2 ...` (check Matek-class
     boards with dataflash for the exact line).
   - Motors: follow the `MatekH743-bdshot` timer pattern (TIM2/TIM5 for PA0-PA3, TIM3 for PB0/PB1, TIM4 for PD12-PD15,
     TIM15 for PE5/PE6, TIM1 for PA8), `BIDIR` on the first channel of each pair, `NODMA` on channels beyond the DMA budget.
   - SERIAL_ORDER: `OTG1 UART7 USART1 USART2 USART3 UART8 UART4 USART6`; UART4 and UART8 `NODMA`.
   - Battery monitor disabled by default; add VBUS detect on PE2; buzzer PA15; LEDs PE9, PA7.
4. Write `hwdef-bl.dat` (bootloader: USB + UART7, CS pins held high, SD flashing) and `defaults.parm`
   (`SERIAL2_PROTOCOL 23` for ELRS on UART1).
5. Validate (section 5), build the bootloader, then build copter. Report firmware size vs available flash.

### Phase 3 -- docs
`docs/pinout.md` from section 3; `docs/bring-up-checklist.md` (current-limited power-up, rails, SWD, flash, sensors, SD,
motors without props, ELRS); `docs/errata.md` for anything found later.

### Phase 4 -- PX4 (later, only if asked)
Create a board directory modeled on an existing H7 board; check `timer_config.cpp`, `spi.cpp`, `board_config.h`.
Note PX4 may not support iBUS.

## 5. Validation commands
Check an alternate function directly:
```
grep -n '"PA5:' libraries/AP_HAL_ChibiOS/hwdef/scripts/STM32H743xx.py
```
Generator (fast, no compiler needed). Create an empty `defaults.parm` first and pass it as an **absolute** path:
```
python3 libraries/AP_HAL_ChibiOS/hwdef/scripts/chibios_hwdef.py -D /tmp/out \
  --params $PWD/libraries/AP_HAL_ChibiOS/hwdef/TesseraH743/defaults.parm \
  libraries/AP_HAL_ChibiOS/hwdef/TesseraH743/hwdef.dat
```
- A missing-bootloader error at the end is expected until `build_bootloaders.py` has run.
- The generator rejects invalid functions (e.g. `Unknown pin function PD4:USART2_TX`).
- Full flow: `Tools/scripts/build_bootloaders.py TesseraH743`, `./waf configure --board TesseraH743`, `./waf copter`.
- Copy the board folder into an ArduPilot checkout's `libraries/AP_HAL_ChibiOS/hwdef/` to build.

## 6. Definition of done for any change
- Generator passes with no new warnings; summarize DMA allocation changes.
- Docs updated if pins, parts, or defaults changed.
- Commit message states what was verified and what was not.
