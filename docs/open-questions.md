# Open questions

Points for discussion. Each has a proposal; nothing is decided yet.

## 1. Talking to the device

### a) Showing information and changing configuration

| Option | How | Assessment |
|---|---|---|
| **Web page on the device** | Lumi serves a small settings page in the home network (e.g. `http://lumi.local`): Wi-Fi, location, tile titles/icons, calendar link, volume limit | **Proposed.** Works from any phone or laptop, no app needed |
| Config file from the internet | Lumi downloads a JSON file (e.g. from a private repo or a NAS) on wake-up | Good for content lists that change often; needs a place to host the file |
| Bluetooth app | Settings via BLE from a phone | Most effort, only worth it without Wi-Fi |

Battery note: the web page only runs while Lumi is awake, e.g. while charging or after a long press on the joystick ("settings mode").

Initial Wi-Fi setup: on first start, Lumi opens its own Wi-Fi hotspot with a setup page (captive portal), e.g. with WiFiManager.

### b) Firmware updates

| Option | How | When |
|---|---|---|
| **USB** | PlatformIO, cable to the computer | Development, **now** |
| **OTA in the home network** | ArduinoOTA: PlatformIO uploads over Wi-Fi | As soon as the enclosure is closed |
| **OTA from GitHub releases** | Lumi checks for a new release and installs it (HTTPS, two app partitions with rollback) | Once stable, so other parents get updates too |

Proposal: USB now, home-network OTA as soon as there is an enclosure, GitHub releases later.

## 2. Planning appointments for the child

Proposal: **a separate iCloud calendar** in the parents' Apple account, e.g. "Kids".

1. Create the calendar in the Calendar app.
2. Share it privately with the other parent (with edit rights), so both can add events.
3. Enable "Public calendar" to get a read-only link (`webcal://…`). Lumi reads this link.

Notes:

- Anyone who has the link can read the calendar. Keep it out of this repo (private config only) and put only what the child should see into it: "Kindergarten", "Swimming", "Grandma visits", no addresses or phone numbers.
- Keywords or emoji in titles can drive the avatar (see [avatar.md](avatar.md)).
- Alternative without a public link: CalDAV with an app-specific password. More private, but a full account credential would then be stored on the device.

## 3. A separate Apple Account for the child?

**Not needed for Lumi.** HomeKit, Apple Music and the calendar all work through the parents' account.

A child account (created by a parent via Family Sharing) becomes useful once the child gets her own Apple device, e.g. an iPad or Apple Watch: then Screen Time, purchase approval and her own calendar come with it. Until then: less data, fewer accounts.

## 4. More open points

- [ ] Which exact board is it? (display driver, pins, microphone)
- [ ] Voice: wake word on the ESP32-S3 or push-to-talk button?
- [ ] Is a bridge needed at all, or does everything fit on the ESP32?
- [ ] How many HomeKit buttons/tiles are practical?
