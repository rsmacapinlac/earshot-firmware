# earshot firmware

Custom Arduino/ESP32-S3 firmware for the **earshot** handheld recorder prototype. The firmware drives a 1.54" e-paper UI, records and plays mono WAV files through an ES8311 codec, stores recordings on an SD card, and keeps timestamps with a PCF85063 RTC.

## Hardware target

- ESP32-S3-PICO-1 based Waveshare
- 1.54" e-paper display over SPI
- ES8311 audio codec over I2C + I2S
- SD card over SD_MMC in 1-bit mode
- PCF85063 RTC over I2C
- Two active-low buttons: `BOOT` and `PWR`
- Battery voltage sense via ADC

The board pin map is defined in [`earshot/src/hal/pins.h`](earshot/src/hal/pins.h).

## Repository layout

```text
earshot/
  earshot.ino                 Arduino sketch entry point
  sketch.yaml                 arduino-cli profile and library versions
  src/
    app/                      UI model, state machine, buttons, screens, display service
    drivers/                  e-paper BSP and PCF85063 RTC driver
    hal/                      pin map, I2C, power rail/latch helpers
    services/                 audio, battery, clock/config, SD, storage, sleep, transfer seam
tools/
  set-time.sh                 Send a TIME command over USB serial
```

## Build requirements

- `arduino-cli`
- ESP32 Arduino platform `esp32:esp32` version `3.3.10`
- Arduino libraries:
  - Adafruit GFX Library `1.12.6`
  - Adafruit BusIO `1.17.4`
  - OneButton `2.6.2`

These are captured in [`earshot/sketch.yaml`](earshot/sketch.yaml). The default profile is `esp32s3` with OPI PSRAM, Huge APP partition, 8 MB flash, and USB CDC enabled on boot.

## Build, upload, monitor

```bash
arduino-cli compile --profile esp32s3 earshot
arduino-cli upload --profile esp32s3 -p /dev/ttyACM0 earshot
arduino-cli monitor -p /dev/ttyACM0 -c baudrate=115200
```

## SD card layout

The firmware creates and uses this layout on the SD card:

```text
/earshot.cfg                  Optional boot config
/recordings/
  20260618T091500/
    session.wav               16 kHz, 16-bit, mono PCM WAV
    session.meta              duration_sec=<seconds>
  unset-001/                  Used when RTC time is not set
```

Recording directories named `YYYYMMDDTHHMMSS` are UTC timestamps. If time is unavailable, the firmware falls back to `unset-NNN` directories.

## Optional `/earshot.cfg`

Place this file at the SD card root:

```ini
# Offset applied only when displaying local time. UTC is stored on disk.
local_offset_min=-420

# Optional one-shot RTC bootstrap. The firmware comments it out after applying.
rtc_set_utc=2026-06-20T12:00:00Z
```

You can also set time over USB serial:

```bash
tools/set-time.sh /dev/ttyACM0
# or manually in monitor: TIME 1781956800
# ISO also works:       TIME 2026-06-20T12:00:00Z
```

Other serial commands:

- `INFO` or `SD` — print SD card capacity/free space
- `LIST` or `LS` — print indexed recordings and sizes

## Button controls

### Idle

- `BOOT` double-click: open recordings list
- `PWR` double-click: start recording

### Recording

- `BOOT` short-click: cancel/discard recording
- `PWR` short-click: stop and save recording

### Recordings list

- `BOOT` short-click: next recording
- `BOOT` long-press: exit to idle
- `PWR` short-click: play selected recording
- `PWR` long-press: delete confirmation

### Playback / delete

- `PWR` short-click during playback: stop playback
- Delete confirmation: `BOOT` cancels, `PWR` confirms

## Runtime behavior

- The display service renders into a 1-bit Adafruit GFX canvas and refreshes the e-paper panel from a FreeRTOS task on the other core so button polling continues during slow e-paper updates.
- The app state machine owns high-level UX flow and keeps a cached model of battery, SD presence, time status, and indexed recordings.
- Audio records 16 kHz 16-bit mono WAV files. The WAV header is backfilled after recording stops.
- Storage is filesystem-as-state: rescanning `/recordings` is the source of truth; there is no separate index file.
- Idle mode enters ESP32 light sleep after about two minutes and wakes on either button.

## Current audit notes / known gaps

- No automated tests or CI are present. `arduino-cli compile --profile esp32s3 earshot` currently succeeds.
- Some source comments still describe an older “fake recording / UX prototype” state even though real audio and SD services are implemented.
- Timestamp-based recording directory names can collide if two recordings are started within the same second, potentially reusing an existing directory/path.
- Date validation is coarse in config/RTC/storage parsing: invalid calendar dates such as February 31 can pass initial checks and be normalized later by time conversion.
- Cross-core state shared between the app loop and audio/display worker tasks is mostly unsynchronized beyond `volatile` flags; this is probably acceptable for the prototype but should be hardened for production.
- SD card hot-swap detection is best-effort. Some paths rely on cached mount/card state until an operation fails or a writable probe is performed.
- The e-paper BSP uses `assert`/`ESP_ERROR_CHECK` paths that can abort the device on SPI/allocation failures instead of reporting a recoverable display error.
- `services::transfer` is currently only an interface seam; BLE/USB sync/config transfer is not implemented.
