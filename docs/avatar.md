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

Lumi is a little girl with bunches, arms and legs, shown in a playful pose: waving, one foot kicked up, head slightly tilted. No freckles or cheeks, so the face stays clean.

There are two levels of detail:

| | Version | Shapes | Use |
|---|---|---|---|
| 1 | Simple | Shoes, wave lines, open smile | Large, e.g. greeting screen |
| 2 | Minimal | Only circles and lines: dot eyes, line smile, triangle dress | Everyday screen and small icons; still readable at 25 % |

Both share the same head position, so all accessories fit both.

## Accessories (ideas)

| Trigger | Accessory |
|---|---|
| Cold (< 5 °C) | Beanie, scarf |
| Sunny | Sunglasses |
| Rain | Umbrella, rain boots, rain drops |
| Snow | Snowflakes around Lumi |
| Birthday in the calendar | Party hat |
| Kindergarten/school day | Backpack |
| Swimming | Swim goggles |
| Evening | Night cap, closed eyes |

The calendar can drive accessories via keywords or emoji in the event title, e.g. "🎂" → party hat, "🏊" → swim goggles.

## Next steps

- [x] Pick a hairstyle: bunches
- [ ] Pick the level of detail (simple or minimal)
- [ ] Test on the real display (size, refresh, contrast)
- [ ] Draw expressions (happy, listening, sleepy, surprised) and poses (waving, dancing)
- [ ] Convert SVG to 1-bit bitmaps for the firmware (e.g. a script in `tools/`)
