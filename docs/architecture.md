# Architecture

## Components

### 1. Lumi device (ESP32-S3)

- Shows tiles, weather, calendar and the avatar on the e-paper display.
- Reads the joystick.
- Is a HomeKit accessory (via [HomeSpan](https://github.com/HomeSpan/HomeSpan)): each tile is a button that triggers a Home automation.
- Fetches weather (e.g. [Open-Meteo](https://open-meteo.com/), no API key) and the calendar (ICS link) directly over Wi-Fi.
- Runs on battery and sleeps whenever possible (e-paper needs no power to keep its image).

### 2. Apple Home app + HomePod mini

- The HomePod mini is the home hub and runs the automations.
- Each automation plays a chosen album or playlist from Apple Music, see [homepod.md](homepod.md).

### 3. Bridge (optional)

A small service in the home network (Raspberry Pi, Home Assistant add-on or Mac), only for things that are too heavy for the ESP32:

- **Voice recognition**, ideally local (e.g. Whisper)
- possibly preparing calendar data or content lists

## Flow: "play a story"

1. The child selects a tile with the joystick (or says "Lumi, play …").
2. Lumi reports "button N pressed" to HomeKit.
3. The Home automation on the HomePod starts the album.
4. Lumi shows the tile as "playing".

## Open decisions

See [open-questions.md](open-questions.md).

- [ ] Wake word locally on the ESP32-S3 (e.g. ESP-SR) or push-to-talk button
- [ ] Voice recognition local or in the cloud
- [ ] Is a bridge needed at all, or does everything fit on the ESP32?
