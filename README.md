# Outdoor ESP32-S3 Ambient Sensor Project

## Goal

Build a 18650-powered outdoor ESPHome node with:

- ESP32-S3 SuperMini
- SHT41 temperature and humidity sensor
- BH1750 light sensor
- USB-C lithium charger and boost module

## Latest Changes

- Added generated component notes in `esp32/README.md`, `charger/README.md`, and `sensor/README.md`.
- Added `outdoor-ambient-sensor.yaml` with a shared I2C bus, SHT4x support for the SHT41, and raw BH1750 illuminance reporting for Home Assistant automations.
- Added `secrets.yaml.example` using the same secret naming style as `references/esphome-sonoff`.
- Trimmed diagnostic entities in the outdoor sensor config to match the reference package behavior. Only `Reboot device` remains exposed as an explicit diagnostic entity.
- Added a shared `sensor_update_interval` substitution so the SHT41 and BH1750 polling period can be adjusted from one place.
- Added deep sleep with a 5-minute total wake cycle using a `45s` awake window and `255s` sleep window, plus a forced sensor update shortly after Wi-Fi connects.
- Added battery voltage sensing through an external divider on `GPIO04`, with a forced ADC update on wake and configurable divider scaling in substitutions.
- Clarified that battery charging should not by itself make the node disappear from Home Assistant. If the device goes unavailable while power is attached, the more likely causes are deep sleep, a reboot, brownout, or a charger power-path transition.
- Adjusted battery-voltage publishing so the ADC is also updated immediately after the Home Assistant API client connects, and switched the ADC config to a fixed `12dB` attenuation with `8` samples for a more predictable single-cell divider reading.
- Updated the active wiring assumption to match the current build: the `18650` is connected directly to the ESP32 `BAT+` / `BAT-` pads, and the ADC divider now measures from `BAT+`.
- Added a derived Home Assistant battery-percentage sensor based on the measured single-cell voltage curve. This percentage is an estimate and is least reliable while the battery is actively charging or under heavy Wi-Fi load.
- Clarified charge-status visibility: the local board documentation shows a battery-charge LED, but it does not document that signal as a readable ESP32 GPIO. Current assumption is that true charging state is not available to firmware on this board without extra hardware.
- Clarified the likely Home Assistant behavior for the battery entities under deep sleep: if the device was first added before `deep_sleep` was enabled, Home Assistant may keep marking `Battery voltage` and `Battery` as unavailable during sleep cycles until the ESPHome device is removed and re-added.
- Observed behavior matches the ESPHome deep-sleep notes: the battery entities disappear in Home Assistant as soon as the node enters deep sleep, which points to Home Assistant availability handling rather than the battery ADC sensors failing independently.
- Clarified the battery-life tradeoff: keeping the ESP32 awake continuously will significantly reduce runtime compared with the current deep-sleep duty-cycled setup, because Wi-Fi-active current is orders of magnitude above deep-sleep current.
- Clarified the supported ways to keep battery values visible in Home Assistant while retaining deep sleep: first try removing and re-adding the ESPHome device with `deep_sleep` already present; if persistent values are still required, use MQTT with retained state or mirror the values into Home Assistant helper entities that keep their own state.
- Added the current hard constraint: if MQTT-retained entities and Home Assistant helper mirrors are both unacceptable, then there is no remaining supported path in this project to keep the native ESPHome battery entities continuously visible while the device is in deep sleep.

## Wiring Plan

### Power

- 18650 cell -> ESP32 `BAT+` and `BAT-`
- Charge through the ESP32 `USB-C` port when using this direct-battery layout

The local ESP32 board notes indicate that a single-cell lithium battery can be connected directly to the board `BAT+` and `BAT-` pads and charged through the board USB-C port. That is the active wiring assumption for the current config.

An external charger-and-boost module is still documented in this repository, but it is not part of the active wiring path for the current build. Do not wire the same cell to both the charger module and the ESP32 `BAT` pads at the same time.

The available board notes and pinout image show a battery-charge LED, but they do not document that LED or the charger status as a GPIO readable by the ESP32. That means Home Assistant should not assume the firmware can know "charging" versus "full" from the board alone.

### Battery Sensing

- ESP32 `BAT+` -> `100k` resistor -> ESP32 `GPIO04`
- ESP32 `GPIO04` -> `100k` resistor -> `GND`
- Optional `100nF` capacitor from `GPIO04` to `GND`

This measures the raw cell voltage at the board battery input. It does not measure a regulated `5V` rail.

While the battery is charging, this reading should usually rise toward the single-cell full-charge voltage. Charging can make the value noisier, but it should not by itself make the entity disappear.

Home Assistant now also gets a derived battery-percentage sensor from the measured voltage. That percentage is only an approximation of state of charge.

### I2C Bus

- ESP32 `GPIO01` -> SHT41 `SDA` and BH1750 `SDA`
- ESP32 `GPIO02` -> SHT41 `SCL` and BH1750 `SCL`
- ESP32 `3V3` -> SHT41 `VCC` and BH1750 `VCC`
- ESP32 `GND` -> SHT41 `GND` and BH1750 `GND`
- BH1750 `ADDR` -> low or GND for address `0x23`

## Firmware Notes

- The firmware layout follows the substitutions-heavy style used in [references/esphome-sonoff/switchman_m5_sht4x.yaml](/Users/artjomkuznetsov/Repositories/sensor/references/esphome-sonoff/switchman_m5_sht4x.yaml).
- The config uses `board: esp32-s3-fh4r2`, which matches the `ESP32S3FH4R2` chip named in `esp32/esp32.txt`.
- The reference SHT4x package uses `GPIO03` and `GPIO01` on its SwitchMan hardware, but this standalone board config intentionally moves the I2C bus to `GPIO01` and `GPIO02` because ESPHome warns that `GPIO03` is a strapping pin.
- `sensor_update_interval` is the main substitution for how often both sensors are polled while the node is awake. The config still keeps per-sensor substitutions underneath it so they can be split again later if needed.
- Deep sleep is now enabled. The current defaults target an approximately 5-minute wake-to-wake cycle using `deep_sleep_run_duration: 45s` and `deep_sleep_sleep_duration: 255s`.
- The current firmware keeps the ESP32 awake for about `15%` of each 5-minute cycle. Moving from this duty-cycled mode to always-awake operation would substantially reduce battery life.
- `sensor_boot_publish_delay` gives Wi-Fi a few seconds after association before ESPHome forces a fresh SHT41 and BH1750 reading.
- Battery voltage is now exposed through an external divider on `GPIO04`. The default divider assumption is `100k / 100k`, so `battery_voltage_divider_ratio` is set to `2.0`.
- The ADC reading is taken from the ESP32 pin voltage and scaled in ESPHome with a multiply filter, which is why the divider ratio is configurable in substitutions.
- The battery ADC now uses `12dB` attenuation and `8` samples per update. The current config also triggers a fresh sensor publish after the encrypted Home Assistant API client connects, which is more reliable than only publishing on Wi-Fi association.
- A template battery-percentage entity is derived from the reported battery voltage using a rough Li-ion voltage curve from `3.20V` to `4.20V`.
- True charge-state detection is not implemented. With the current board documentation, the safe assumption is that the ESP32 can report battery voltage and estimated percentage, but not charger state. If needed later, a separate USB-presence sense line or a charger IC with exposed `CHRG` / `STDBY` outputs would be required.
- During deep sleep the device is offline, so Home Assistant will either keep the last reported value or show entities as unavailable depending on how the ESPHome device was added. The current observed behavior is that `Battery voltage` and `Battery` disappear as soon as the node sleeps, which is consistent with the documented ESPHome/Home Assistant integration behavior. If the node was added to Home Assistant before `deep_sleep` was present in the config, the recommended fix is to remove and re-add the ESPHome device after flashing the deep-sleep firmware. Charging does not change that behavior.
- There is no per-entity ESPHome native-API switch in this project that forces battery entities to stay visible during sleep if Home Assistant decides the whole sleeping device is unavailable. If the re-add procedure is not sufficient, the practical alternatives are:
  - MQTT entities with retained state and availability handling adjusted for a sleeping node
  - Home Assistant helper entities updated on each wake cycle, then used as the dashboard and automation targets instead of the raw ESPHome entities
- If both of those alternatives are rejected, the design constraint is explicit: the project cannot simultaneously have deep sleep, battery-powered operation, and continuously available native ESPHome entity state in Home Assistant.

## Files

- [outdoor-ambient-sensor.yaml](/Users/artjomkuznetsov/Repositories/sensor/outdoor-ambient-sensor.yaml): standalone ESPHome config for the outdoor node
- [secrets.yaml.example](/Users/artjomkuznetsov/Repositories/sensor/secrets.yaml.example): placeholder Wi-Fi, OTA, AP, and API secrets
- [esp32/README.md](/Users/artjomkuznetsov/Repositories/sensor/esp32/README.md): parsed ESP32-S3 board notes
- [charger/README.md](/Users/artjomkuznetsov/Repositories/sensor/charger/README.md): parsed charger module notes
- [sensor/README.md](/Users/artjomkuznetsov/Repositories/sensor/sensor/README.md): parsed BH1750 module notes

## Assumptions

- No separate local SHT41 datasheet or photo was provided in this repository.
- The SHT41 is handled through ESPHome's `sht4x` component with the default address `0x44`, matching the existing reference package.
- The BH1750 module is used at its default address `0x23`.
