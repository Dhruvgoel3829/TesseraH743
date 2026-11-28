# TesseraH743 errata and known limitations

Track issues found on the fabricated v1 board here. Firmware workarounds are
preferred over hardware changes.

## Open / unconfirmed

### Battery voltage divider is 3S-limited
The VBATT divider is 100k:33k (about 4.03:1), so the ADC saturates around
13.3 V. This is adequate for 3S but not for higher cell counts. VBATT is
normally left unconnected, so battery monitoring is disabled by default
(`HAL_BATT_MONITOR_DEFAULT 0`). `HAL_BATT_VOLT_SCALE` is set to 4.03.

### Current-sensor scale (deferred to MAVLink)
The current-sense pin is PC1 (ADC1 channel 11). It is intentionally left disabled
in the hwdef. The pin and scale are configured at runtime via MAVLink using
`BATT_CURR_PIN=11` and `BATT_AMP_PERVLT`, so no firmware change is required.

### Placeholder board ID
`APJ_BOARD_ID` is `9999` (placeholder). Assign a real ID and add it to
ArduPilot's `Tools/AP_Bootloader/board_types.txt` before any public release. The
board name `TesseraH743` is final.

### IMU orientation
Both BMI270s are mounted in the same exact orientation, so the two
`IMU ... ROTATION_*` lines must always stay identical. They currently use
`ROTATION_NONE` (axes assumed aligned with the board forward/right/up frame);
confirm this on the real board during bring-up.

### BMI270 interrupt lines unused
PB2 (IMU1) and PE15 (IMU2 INT1) are wired and declared, but the ArduPilot BMI270
driver polls the sensor rather than using the interrupt lines. The pins are
reserved so they are not reused.

### USB timing with ceramic resonator
The 8 MHz ceramic resonator makes USB full-speed timing marginal. If USB
enumeration is unreliable, investigate HSI48 + CRS as the clock source for USB.
This has not been tested on hardware.

### No CAN transceiver
CAN1 is routed to PD0/PD1 but there is no on-board transceiver. CAN is only
usable with an external transceiver.

### BOM does not match the fabricated board
The available BOM lists ICM-42688-P and DPS310, while the fabricated board uses
BMI270 and BMP280. Do not take part numbers from the BOM file. The hwdef follows
the fabricated board.

## Resolved

_None yet._
