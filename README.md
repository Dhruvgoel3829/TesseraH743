# TesseraH743

Custom STM32H743 flight controller: **TesseraH743**.

Primary firmware target is [ArduPilot](https://ardupilot.org). PX4 support is a
later, optional goal. The v1 PCB is already fabricated; hardware changes are not
planned, so any hardware issues are worked around in firmware and recorded in
`docs/errata.md`.

> Status: **early bring-up / porting.** The board has not been validated on
> hardware by this repo. A passing ArduPilot hwdef generator run or a successful
> build only means the firmware configuration is internally consistent -- it does
> not mean the board works.

## Board

| Fabricated top | Fabricated bottom |
|---|---|
| ![Fabricated top](images/fabricated_top.jpg) | ![Fabricated bottom](images/fabricated_bottom.jpg) |

| Top layout | Bottom layout |
|---|---|
| ![Top layout](images/board_2d_top.png) | ![Bottom layout](images/board_2d_bottom.png) |

<details>
<summary>Copper layers</summary>

| Top copper | Inner 1 | Inner 2 | Bottom copper |
|---|---|---|---|
| ![Top copper](images/top_copper.png) | ![Inner 1](images/inner1_copper.png) | ![Inner 2](images/inner2_copper.png) | ![Bottom copper](images/bottom_copper.png) |

</details>

## Hardware summary

| Subsystem | Part / interface |
|---|---|
| MCU | STM32H743VIT6, LQFP100, 2 MB flash |
| Clock | 8 MHz Murata ceramic resonator (CSTNE8M00GH5L000R0) on PH0/PH1 |
| IMU1 | BMI270 on SPI1 (CS PC15, INT PB2) |
| IMU2 | BMI270 on SPI4 (CS PE11, INT1 PE15) |
| Barometer | BMP280 on I2C2, address 0x76 |
| Storage | W25Q128 SPI NOR flash on SPI2 + microSD on SDMMC1 |
| USB | USB Type-C (FS, PA11/PA12), VBUS detect PE2 |
| Power | MP9943GQ-Z buck (5 V output); VBATT PC0 (100k:33k), CURR PC1, RSSI PC5 |
| Motor outputs | M1-M10 (see `docs/pinout.md`) |
| Servo / LED strip | PE5, PE6 / PA8 |
| RC input | ELRS on USART1 (SERIAL2), plus spare UARTs |
| CAN | Pins routed, no on-board transceiver |

Battery monitoring is disabled by default: the VBATT divider only reads up to
about 13.3 V (3S) and is normally left unconnected. The ceramic resonator makes
USB tolerance marginal; HSI48 + CRS is the intended fallback.

## Repository layout

```
.
├── README.md
├── LICENSE-HARDWARE.md        CC BY-NC-SA 4.0 (hardware files)
├── LICENSE-FIRMWARE.md        GPL-3.0 (firmware, derived from ArduPilot)
├── hardware/
│   ├── easyeda/               EasyEDA project + schematic PDF
│   └── gerbers/               Gerber export
├── firmware/
│   ├── ardupilot/TesseraH743/ hwdef.dat, hwdef-bl.dat, defaults.parm
│   └── px4/                   PX4 board files (later)
├── docs/                      pinout, bring-up checklist, errata
└── images/
```

## Hardware files

- [Schematic (PDF)](hardware/easyeda/schematic.pdf)
- [Gerbers (ZIP)](hardware/gerbers/Gerber_FC_V1_2026-11-29.zip)

## Building (ArduPilot)

The board definition lives in `firmware/ardupilot/TesseraH743/`. To build, copy it
into an ArduPilot checkout:

```sh
cp -r firmware/ardupilot/TesseraH743 \
  /path/to/ardupilot/libraries/AP_HAL_ChibiOS/hwdef/
cd /path/to/ardupilot
Tools/scripts/build_bootloaders.py TesseraH743
./waf configure --board TesseraH743
./waf copter
```

Validate just the pin map without a compiler:

```sh
python3 libraries/AP_HAL_ChibiOS/hwdef/scripts/chibios_hwdef.py -D /tmp/out \
  --params "$PWD/libraries/AP_HAL_ChibiOS/hwdef/TesseraH743/defaults.parm" \
  libraries/AP_HAL_ChibiOS/hwdef/TesseraH743/hwdef.dat
```

## Licensing

- Hardware design files (`hardware/`, `docs/pinout.md`, images of the board):
  CC BY-NC-SA 4.0, see `LICENSE-HARDWARE.md`.
- Firmware (`firmware/`): GPL-3.0, see `LICENSE-FIRMWARE.md`. Derived from
  ArduPilot, which is GPL-3.0.

## Safety

This is experimental hardware and firmware. Do not fly it until the
`docs/bring-up-checklist.md` steps have been completed on the actual board, with
props removed.
