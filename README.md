# Lumi

**A calm companion for kids: music, audio stories, weather and calendar – without a smartphone or tablet.**

Lumi is a small handheld device with an e-paper display, built on an ESP32-S3. Kids control it with a joystick or their voice. Audio plays on a HomePod mini via Apple Music. Lumi shows only what is needed right now: no app store, no endless feed, no glowing screen.

It started as a hobby project for my daughter and is meant as a template for other parents who want to build something similar.

> **Status:** Early planning. Nothing here runs yet.

## Why "Lumi"?

- **lumen** (Latin) = light: Lumi sheds a little light on the day – weather, plans and stories.
- **lumi** (Finnish) = snow: white and calm, like the e-paper display.

## Goals

- **Few distractions:** a handful of clear functions instead of endless choice.
- **Age-appropriate and fun:** big icons, a friendly character, simple controls.
- **Spark curiosity:** kids discover playfully how technology and AI work – and can tinker with it later.
- **Parents stay in charge:** parents choose which stories and music are available.
- **Privacy:** as much as possible stays local, no unnecessary cloud services.

## Planned features

| Feature | Description |
|---|---|
| Stories & music | Curated tiles, played on the HomePod mini via Apple Music |
| Playback control | Play/pause, next, volume (with a limit) |
| Weather | Today and tomorrow as simple icons |
| Calendar | What's on today? (kindergarten/school, appointments, birthdays) |
| Voice | "Lumi, play …" – simple voice commands |
| Joystick | Move through tiles, press to select |
| Avatar | Lumi as a little girl who dresses up for the weather and the day |

## How it fits together

```
┌─────────────────┐  HomeKit   ┌──────────────────────┐   Apple Music   ┌──────────────┐
│  Lumi device    │ ─────────► │  Apple Home app      │ ──────────────► │ HomePod mini │
│  ESP32-S3       │            │  (automations,       │                 │ (home hub)   │
│  e-paper 3.97"  │            │   runs on HomePod)   │                 └──────────────┘
│  joystick, mic  │            └──────────────────────┘
│  battery        │ ──► weather, calendar (internet)
└─────────────────┘
```

Lumi shows up in the Apple Home app as a HomeKit accessory with a few buttons. Each button triggers a Home automation that plays a chosen album or playlist on the HomePod. Details: [docs/homepod.md](docs/homepod.md)

## The avatar

Lumi is a little girl with arms and legs, drawn in simple black and white so she looks crisp on e-paper. Her accessories change with the weather or the day: a beanie and scarf when it's cold, sunglasses when it's sunny, an umbrella and boots when it rains, a party hat on birthdays.

Proposals: [docs/avatar.md](docs/avatar.md)

![Avatar proposals](assets/avatar/proposals.svg)

## Repository layout

```
firmware/   Firmware for the ESP32-S3 device (PlatformIO)
bridge/     Optional helper service in the home network (e.g. voice recognition)
docs/       Architecture, hardware, open questions
assets/     Icons, avatar, fonts for the e-paper display
```

## Configuration and secrets

This repository contains **no** real credentials. There are only example files with placeholders, e.g. [`firmware/include/config.example.h`](firmware/include/config.example.h). Copy it to `config.h` and fill in your own values. `config.h` is ignored by Git.

## Open questions

Communication with the device, firmware updates, calendar setup: [docs/open-questions.md](docs/open-questions.md)

## License

- **Code:** [MIT](LICENSE)
- **Documentation, graphics, enclosure files:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Dependencies have their own licenses; some e-paper libraries, for example, are GPL-3.0. See [docs/lizenzen.md](docs/lizenzen.md).

## Contributing

Ideas, experiences and ports to other boards are welcome – as an issue or pull request.
