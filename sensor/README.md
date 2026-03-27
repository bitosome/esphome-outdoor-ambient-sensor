# BH1750 Light Sensor Module Notes

This README summarizes the files currently present in this directory.

## Parsed Files

### `sensor.txt`

- Product text for a `GY-302` ambient light sensor module using the original `BH1750FVI` chip.
- Lists module size `13.9 mm x 18.5 mm`.
- States supply range `3V` to `5V`.
- States data range `0` to `65535`.
- Describes the module as a direct digital light sensor with a built-in `16-bit` ADC.
- Notes it is intended for ambient light measurement and claims `1 lux` high-precision measurement.

### `S821b6948da8b42229636e8b0c292dc26G.webp`

- Schematic image for the module.
- Shows an onboard regulator taking `Vin` to `3.3V`, which matches the listing claim that the module accepts more than the BH1750 chip's native voltage.
- Shows the BH1750 connected over `SCL` and `SDA`.
- Shows `4.7k` pull-ups and an exposed `ADDR` pin.
- Indicates the module default address path is biased low in the schematic, so the practical default is likely `0x23`.

### `Sc75cc69052524d96956d1ebec5a79c43Y.pdf`

- One-page generic user manual rather than a real sensor datasheet.
- Includes manufacturer and contact information, basic safety warnings, and short usage text.
- Does not add meaningful electrical detail beyond what is already available in `sensor.txt` and the schematic image.

## Relevant Hardware Details For This Project

- Sensor chip: `BH1750FVI`
- Bus: `I2C`
- Default address: `0x23` when `ADDR` is low
- Alternate address: `0x5C` when `ADDR` is high
- Supply plan for this build: power the module from the ESP32 `3V3` rail and share the I2C bus with the SHT41

## Integration Notes

- The module already contains the support parts needed for I2C use, so ESPHome only needs the `bh1750` platform on the shared bus.
- This is the correct sensor to expose a raw `lux` reading and a derived low-light automation signal for outdoor lights.
