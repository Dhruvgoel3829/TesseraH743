# TesseraH743 pinout (v1 PCB)

This pin map is fixed by the fabricated v1 board. Every alternate function used
in `firmware/ardupilot/TesseraH743/hwdef.dat` was checked against
`libraries/AP_HAL_ChibiOS/hwdef/scripts/STM32H743xx.py` in the ArduPilot tree.

## MCU and clock

| Item | Value |
|---|---|
| MCU | STM32H743VIT6, LQFP100, 2 MB flash |
| Oscillator | 8 MHz Murata ceramic resonator CSTNE8M00GH5L000R0 on PH0/PH1 |
| Bootloader reserve | first 128 KB sector |
| Parameter storage | sectors 14-15 (`STORAGE_FLASH_PAGE 14`) |

## SPI buses

### SPI1 - IMU1 (BMI270)

| Signal | Pin | AF / label | Notes |
|---|---|---|---|
| SCK | PA5 | SPI1_SCK (AF5) | |
| MISO | PA6 | SPI1_MISO (AF5) | |
| MOSI | PD7 | SPI1_MOSI (AF5) | |
| CS | PC15 | IMU1_CS | GPIO output |
| INT | PB2 | IMU1_EXTI | GPIO input |

### SPI4 - IMU2 (BMI270)

| Signal | Pin | AF / label | Notes |
|---|---|---|---|
| SCK | PE12 | SPI4_SCK (AF5) | |
| MISO | PE13 | SPI4_MISO (AF5) | |
| MOSI | PE14 | SPI4_MOSI (AF5) | |
| CS | PE11 | IMU2_CS | GPIO output |
| INT1 | PE15 | IMU2_EXTI | GPIO input |
| INT2 | -- | tied to GND on the board | |

### SPI2 - W25Q128 dataflash

| Signal | Pin | AF / label | Notes |
|---|---|---|---|
| SCK | PB13 | SPI2_SCK (AF5) | |
| MISO | PB14 | SPI2_MISO (AF5) | |
| MOSI | PB15 | SPI2_MOSI (AF5) | |
| CS | PB12 | FLASH_CS | GPIO output |

### SPI3 - broken out to header

| Signal | Pin | AF / label | Notes |
|---|---|---|---|
| SCK | PB3 | SPI3_SCK (AF6) | |
| MISO | PB4 | SPI3_MISO (AF6) | |
| MOSI | PB5 | SPI3_MOSI (AF6) | |
| CS | PD4 | EXT_CS1 | GPIO output |

## I2C buses

| Bus | Signal | Pin | AF | Notes |
|---|---|---|---|---|
| I2C2 | SCL | PB10 | I2C2_SCL (AF4) | BMP280 at 0x76 |
| I2C2 | SDA | PB11 | I2C2_SDA (AF4) | |
| I2C1 | SCL | PB6 | I2C1_SCL (AF4) | external header |
| I2C1 | SDA | PB7 | I2C1_SDA (AF4) | external header |

`I2C_ORDER I2C2 I2C1`; the barometer is on the first bus.

## ADC

| Function | Pin | ADC1 channel | hwdef define | Notes |
|---|---|---|---|---|
| VBATT | PC0 | 10 | `HAL_BATT_VOLT_PIN 10` | 100k:33k divider, ~13.3 V full scale |
| CURR | PC1 | 11 | not in hwdef | set at runtime via MAVLink (`BATT_CURR_PIN=11`, `BATT_AMP_PERVLT`) |
| RSSI | PC5 | 8 | `BOARD_RSSI_ANA_PIN 8` | |

Battery monitoring defaults to **disabled** (`HAL_BATT_MONITOR_DEFAULT 0`).

## Motor, servo and LED-strip outputs

| Output | Pin | Timer channel | hwdef | Flags |
|---|---|---|---|---|
| M1 | PB0 | TIM3_CH3 | PWM(1) GPIO(50) | BIDIR |
| M2 | PB1 | TIM3_CH4 | PWM(2) GPIO(51) | |
| M3 | PA0 | TIM2_CH1 | PWM(3) GPIO(52) | BIDIR |
| M4 | PA1 | TIM2_CH2 | PWM(4) GPIO(53) | |
| M5 | PA2 | TIM5_CH3 | PWM(5) GPIO(54) | BIDIR |
| M6 | PA3 | TIM5_CH4 | PWM(6) GPIO(55) | |
| M7 | PD12 | TIM4_CH1 | PWM(7) GPIO(56) | BIDIR |
| M8 | PD13 | TIM4_CH2 | PWM(8) GPIO(57) | |
| M9 | PD14 | TIM4_CH3 | PWM(9) GPIO(58) | NODMA |
| M10 | PD15 | TIM4_CH4 | PWM(10) GPIO(59) | NODMA |
| Servo 1 | PE5 | TIM15_CH1 | PWM(11) GPIO(60) | NODMA |
| Servo 2 | PE6 | TIM15_CH2 | PWM(12) GPIO(61) | NODMA |
| LED strip | PA8 | TIM1_CH1 | PWM(13) GPIO(62) | |

## UARTs

`SERIAL_ORDER OTG1 UART7 USART1 USART2 USART3 UART8 UART4 USART6`

| Serial | Peripheral | RX | TX | Notes |
|---|---|---|---|---|
| SERIAL0 | OTG1 (USB) | PA11 (D-) | PA12 (D+) | VBUS detect PE2 |
| SERIAL1 | UART7 | PE7 | PE8 | |
| SERIAL2 | USART1 | PA10 | PA9 | ELRS receiver, `SERIAL2_PROTOCOL 23` |
| SERIAL3 | USART2 | PD6 | PD5 | |
| SERIAL4 | USART3 | PD9 | PD8 | |
| SERIAL5 | UART8 | PE0 | PE1 | NODMA |
| SERIAL6 | UART4 | PB8 | PB9 | NODMA |
| SERIAL7 | USART6 | PC7 | PC6 | |

## SD card (SDMMC1)

| Signal | Pin |
|---|---|
| D0 | PC8 |
| D1 | PC9 |
| D2 | PC10 |
| D3 | PC11 |
| CK | PC12 |
| CMD | PD2 |

## USB, SWD, CAN, misc

| Function | Pin | Notes |
|---|---|---|
| USB D- | PA11 | OTG_FS_DM |
| USB D+ | PA12 | OTG_FS_DP |
| USB VBUS detect | PE2 | `VBUS INPUT` |
| SWDIO | PA13 | |
| SWCLK | PA14 | |
| CAN1 RX | PD0 | no transceiver fitted |
| CAN1 TX | PD1 | no transceiver fitted |
| Buzzer | PA15 | software driven, `HAL_BUZZER_PIN 80` |
| LED1 | PE9 | GPIO(90), LED0 in ArduPilot |
| LED2 | PA7 | GPIO(91), LED1 in ArduPilot |

## DMA notes

`DMA_PRIORITY S*`; `DMA_NOSHARE SPI1* SPI4* TIM3* TIM2* TIM5* TIM4*`.

Generated allocation (from `chibios_hwdef.py`):

- SPI1 RX/TX: DMA1 stream 0 / stream 1
- SPI4 RX/TX: DMA1 stream 2 / stream 3
- SPI2 RX/TX: DMA2 stream 7 / stream 6 (shared with UART TX and TIM1_UP)
- SPI3 RX/TX: same shared streams as SPI2
- TIM2/TIM3/TIM4/TIM5 update and first-channel streams: DMA2 streams 3/2/5/4
- ADC1: DMA1 stream 4

Sharing is resolved by the ChibiOS DMA resolver at runtime; SPI1/SPI4 and the
motor timers are kept non-shared for deterministic IMU and DShot timing.
