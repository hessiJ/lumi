# Avatar

Lumi gets a character that greets the child, reacts to input and dresses up for the day.

![Lumi avatar](../assets/avatar/lumi.svg)

## Design rules for e-paper

- **Black and white only.** Instead of grey, use dither patterns (dots, stripes); they stay crisp on a 1-bit display.
- **Thick lines** (about 5–6 px at 200 px size), no fine details, no gradients.
- **Big eyes** carry the expression; mood changes by swapping eyes and mouth (happy, sleepy, surprised).
- **Few, slow changes.** E-paper refreshes slowly and flickers on a full refresh. Expressions change only on events (button press, wake-up), not as animations.
- **Accessories as separate layers** drawn on top of the base character, so they can be combined (e.g. beanie + umbrella).

## Character

Lumi is a little girl drawn with only circles and lines: a **big head on a tiny body**, one bunch, dot eyes – and her signature: an **antenna curl** growing out of her hair. It hints at technology and AI without turning her into a robot.

The antenna is also a status indicator:

| Mood | Antenna | Face and pose | Device state |
|---|---|---|---|
| Happy | Curled up | Eyes `^ ^`, open smile, waving, one foot kicked up | Idle, something nice happened |
| Listening | Straight up, sending waves | Round eyes, small "o" mouth, hand at the head | Microphone is on |
| Asleep | Drooping | Eyes closed, "Zzz" | Device sleeps, evening |

All moods stay readable down to 25 % (icon size).

## Accessories

![Lumi accessories](../assets/avatar/accessories.svg)

Accessories are separate layers on top of the base character; items on the head follow the head tilt. The antenna always stays visible – it even pokes through the beanie.

| Source | Trigger | Accessory |
|---|---|---|
| Weather | Cold (< 5 °C) | Beanie + scarf |
| Weather | Sunny | Sunglasses + sun |
| Weather | Rain | Umbrella + rain drops |
| Weather | Snow | Earmuffs + snowflakes |
| Weather | Windy | Kite |
| Calendar | Birthday | Party hat + confetti |
| Calendar | Kindergarten/school day | Backpack |
| Calendar | Swimming | Goggles + swim ring |
| Calendar | Visit (e.g. grandparents) | Flowers + heart |
| Calendar | Music lesson | Notes |

Calendar events are matched by keywords or emoji in the event title, e.g. "🎂" or "birthday" → party hat, "🏊" or "swimming" → goggles. If several apply, calendar wins over weather for the head; body items (scarf, backpack) can combine.

## Next steps

- [x] Pick a hairstyle: bunches
- [x] Level of detail: minimal, big head, antenna curl
- [x] Accessories for weather and calendar
- [ ] Test on the real display (size, refresh, contrast)
- [ ] Draw expressions (happy, listening, sleepy, surprised) and poses (waving, dancing)
- [ ] Convert SVG to 1-bit bitmaps for the firmware (e.g. a script in `tools/`)
