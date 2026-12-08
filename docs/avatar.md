# Avatar

Lumi gets a character that greets the child, reacts to input and dresses up for the day.

![Avatar proposals](../assets/avatar/proposals.svg)

## Design rules for e-paper

- **Black and white only.** Instead of grey, use dither patterns (dots, stripes); they stay crisp on a 1-bit display.
- **Thick lines** (about 5–6 px at 200 px size), no fine details, no gradients.
- **Big eyes** carry the expression; mood changes by swapping eyes and mouth (happy, sleepy, surprised).
- **Few, slow changes.** E-paper refreshes slowly and flickers on a full refresh. Expressions change only on events (button press, wake-up), not as animations.
- **Accessories as separate layers** drawn on top of the base character, so they can be combined (e.g. beanie + umbrella).

## Proposals

| | Character | Idea | Pros | Cons |
|---|---|---|---|---|
| A | Snow spirit | "lumi" = snow; a round, soft little spirit | Simplest shape, reads well at small size, accessories fit easily on the round head | Could be read as a "ghost" |
| B | Owl | wise, knows the weather and the plans | Classic kids' character, very expressive eyes | More detail, accessories compete with ear tufts |
| C | Little bulb | "lumen" = light; Lumi lights up the day | Fits the name, the bulb can "glow" (rays) when active | Hats on a bulb look less natural |

## Accessories (ideas)

| Trigger | Accessory |
|---|---|
| Cold (< 5 °C) | Beanie, scarf |
| Sunny | Sunglasses |
| Rain | Umbrella, rain drops |
| Snow | Snowflakes around Lumi |
| Birthday in the calendar | Party hat |
| Kindergarten/school day | Backpack |
| Swimming | Swim goggles |
| Evening | Night cap, closed eyes |

The calendar can drive accessories via keywords or emoji in the event title, e.g. "🎂" → party hat, "🏊" → swim goggles.

## Next steps

- [ ] Pick a character
- [ ] Test on the real display (size, refresh, contrast)
- [ ] Draw expressions (happy, listening, sleepy, surprised)
- [ ] Convert SVG to 1-bit bitmaps for the firmware (e.g. a script in `tools/`)
