# USB-C 18650 Charger / Boost Module Notes

This README summarizes the files currently present in this directory.

## Parsed Files

### `charger.txt`

- Product text for a USB-C lithium charger and adjustable boost module for a single `3.7V` lithium cell.
- Claims up to `1A` programmable charge current.
- States charge target is `4.2V` for a single-cell lithium battery.
- Lists constant-current and constant-voltage charging, over-temperature protection, reverse battery protection, and low-power standby.
- Lists input voltage range `4.2V` to `6.5V`.
- Lists adjustable output voltage `4.2V` to `28V` with maximum power `5W`.
- Gives charge-current resistor formula `R = 1200 / I` and example values:
  - `30k` -> about `50mA`
  - `5k` -> about `250mA`
  - `2k` -> about `580mA`
  - `1.2k` -> about `1000mA`
- Explains indicator LEDs:
  - `CHRG` red for charging
  - `STDBY` blue for full or standby state
- Describes output and battery pads including `VO+`, `VO-`, `IN+`, `IN-`, `B+`, `B-`, and `T`.

### `S883fed1dff2248bb9ebcc75a5edf4acfQ.gif`

- Static product slide with the same main feature list as `charger.txt`.
- Confirms the important ratings: `1A` charge current, `4.2V` full charge, `4.2V` to `6.5V` input, adjustable `4.2V` to `28V` output, and `5W` max power.

### `S420bc26559524298ae936c44e1cb56939.gif`

- Static slide about self-setting the charge current.
- Repeats the `R = 1200 / I` relation and the example resistor/current pairs.
- Repeats the CHRG red and STDBY blue LED behavior.

### `S6644b57fc26b45e4ac45325b71c591baA.gif`

- Static slide with usage instructions.
- States the module accepts Type-C input or soldered rear input.
- Recommends about `5V` input.
- Notes the two output pads are paralleled.
- Describes different guidance depending on whether the battery pack already has its own protection board.
- States the output voltage is adjusted with the onboard potentiometer.

### `S795309d456494fada6f07c2f472b1ecfm.gif`

- Static product photo and size image.
- Shows the board footprint is about `24 mm x 19 mm`.
- Confirms a USB-C connector, boost inductor, adjustment potentiometer, and clearly labeled battery pads.

## Relevant Hardware Details For This Project

- Battery: single-cell `18650` lithium-ion
- Charger input: USB-C `5V`
- Charger output for this project: adjust to `5.0V` before connecting to the ESP32 `5V` pin
- Battery connection: `B+` and `B-`
- Regulated output connection: `VO+` and `VO-`

## Integration Notes

- This module is the safest power entry point for the build because it handles charging and provides a regulated output.
- The output is adjustable, so it must be checked with a meter before connecting the ESP32.
- The source text discusses variants with and without discharge protection and different handling of the `T` point. That means the exact behavior around `T` depends on the specific version of the board in hand.
