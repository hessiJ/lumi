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

Lumi is a little girl with arms and legs, drawn as simply as possible: a round head, a bell-shaped dress, stick arms and legs. She is shown in a playful pose: waving, one foot kicked up, head slightly tilted. The three proposals differ only in hairstyle.

| | Hairstyle | Notes |
|---|---|---|
| A | Bunches | Round and cheerful, clear silhouette |
| B | Bob | Calm, simple shape; hats sit nicely |
| C | Big bow | Most playful; the bow can wiggle or change (e.g. a flower in spring) |

Body, face and poses are shared by all three, so expressions and poses only need to be drawn once.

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

- [ ] Pick a hairstyle (A, B or C)
- [ ] Test on the real display (size, refresh, contrast)
- [ ] Draw expressions (happy, listening, sleepy, surprised) and poses (waving, dancing)
- [ ] Convert SVG to 1-bit bitmaps for the firmware (e.g. a script in `tools/`)
