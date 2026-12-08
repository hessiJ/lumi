# Audio: HomePod mini, Apple Music and the Home app

## Idea

Lumi does not talk to the HomePod directly. Instead, Lumi becomes a **HomeKit accessory** that appears in the Apple Home app. The Home app's automations then do the actual work: "When Lumi button 3 is pressed → play album X on the HomePod".

```
Joystick press on a tile
  → Lumi (HomeKit accessory) reports "button 3 pressed"
  → Home automation runs on the home hub (HomePod mini)
  → HomePod plays the chosen album/playlist from Apple Music
```

## Building blocks

| Part | What it does |
|---|---|
| [HomeSpan](https://github.com/HomeSpan/HomeSpan) | Arduino library (MIT) that turns an ESP32 into a native HomeKit accessory, no bridge needed |
| Stateless programmable switch | HomeKit service for buttons; each one supports single press, double press and long press = 3 triggers |
| Home automation "Play audio" | Plays an item from Apple Music on a HomePod, with optional volume |
| Home automation "Pause audio" | Stops playback |
| Home hub | The HomePod mini itself; automations run even when no iPhone is at home |

## Setup for parents (planned)

1. Flash Lumi and pair it in the Home app with its setup code.
2. Lumi appears with e.g. 8 buttons ("Tile 1" … "Tile 8").
3. For each tile, create an automation in the Home app: *Tile 1, single press → Play audio → album "…" on HomePod (kids' room), volume 30 %*.
4. In Lumi's configuration, give each tile a title and an icon so it matches the automation.

## Pros and cons

**Pros**
- Uses official Apple features only, no reverse-engineered protocols.
- No extra server needed for audio.
- Parents choose content in a familiar app; kids can only play what is set up.
- Volume can be capped per automation.

**Cons / to verify**
- Every tile needs one automation that has to be set up by hand.
- Lumi cannot read back what is playing (title, progress). The display can only show what was last started.
- Number of buttons per accessory: to be tested how many are practical.
- HomeKit pairing on a battery device: Lumi must stay reachable in Wi-Fi; to be tested with deep sleep.

## Alternatives (if HomeKit does not work out)

| Approach | Idea |
|---|---|
| [pyatv](https://pyatv.dev/) on a bridge | Play/pause/volume and "now playing" via AirPlay; starting specific Apple Music content is limited |
| Apple Shortcuts | A bridge triggers a shortcut on a Mac/iPhone that plays a specific album |
| AirPlay streaming | A bridge streams local audio files to the HomePod, independent of Apple Music |
