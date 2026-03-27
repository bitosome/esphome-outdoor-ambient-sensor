# ESP32-S3 SuperMini Notes

This README summarizes the files currently present in this directory.

## Parsed Files

### `esp32.txt`

- Product description for an `ESP32-S3 SuperMini` development board.
- States the chip is `ESP32S3FH4R2`, a 32-bit RISC-V ESP32-S3 with Wi-Fi and Bluetooth 5.
- Lists up to `160 MHz`, `802.11 b/g/n` on 2.4 GHz, Bluetooth 5 LE, deep sleep around `43 uA`, and support for `I2C`, `SPI`, and `UART`.
- Describes `11` digital GPIOs usable for PWM and `4` analog GPIOs usable as ADC inputs.
- Mentions onboard RGB or blue LED sharing `GPIO48`.
- Notes external power can be connected to rear `B+` and `B-` pads with `3.3V` to `6V`, and that USB can charge a connected battery.
- Includes Chinese getting-started notes for Arduino and MicroPython plus boot and reset troubleshooting.

### `dimension.jpg`

- A dimension drawing of the module.
- Shows an overall footprint of about `23.50 mm x 18.00 mm`.
- Shows a `20.32 mm` header span.
- Confirms the USB-C connector is on the left side and the antenna area is on the right side.
- Shows `BAT+` and `BAT-` pads near the USB side.

### `esp32s31.png`

- Another top-view board rendering with the same mechanical outline as `dimension.jpg`.
- Confirms the compact layout and the same top-side pad arrangement.

### `esp32s3foot1.jpg`

- Full front and back pinout drawing for the SuperMini.
- Front side exposes `TX`, `RX`, `GND`, `GPIO1` through `GPIO7`, plus `5V`, `GND`, `3V3`, and `GPIO8` through `GPIO13`.
- Back side exposes additional GPIOs, `BAT+`, `BAT-`, and an `A BOOST` pad.
- Explicitly marks the onboard WS2812 RGB LED data line as `GPIO48`.
- Confirms the board has both `BOOT` and `RESET` buttons.

## Relevant Hardware Details For This Project

- Preferred board identifier for ESPHome: `esp32-s3-fh4r2`
- Practical I2C pins for this build: `GPIO01` for SDA and `GPIO02` for SCL
- Practical ADC pin for battery sensing in this build: `GPIO04`
- Sensor power rail: `3V3`
- External regulated supply input: `5V` and `GND`
- Onboard RGB LED is available on `GPIO48`, but it is not used in the first sensor config

## Notes And Ambiguities

- The text explicitly mentions `4M flash` and the chip name `ESP32S3FH4R2`. The chip suffix implies `4 MB flash` and `2 MB PSRAM`, but the text itself does not describe the PSRAM in detail.
- Two board size figures appear in the source material: `22.52 x 18 mm` in the text and about `23.50 x 18.00 mm` in the dimension drawing. Treat the drawing as the more useful physical outline for enclosure work.
