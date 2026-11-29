# Magical Library Interior

## Full prompt

```text
Richly detailed anime background art of a magical library at night, towering shelves, floating candles, dust motes glowing in blue light, a small reader at a spiral staircase landing, arched windows with moonlight, warm gold and deep blue palette, painterly cel-shaded detail, sense of quiet wonder, cinematic composition
```

## Best-fit models

- **Strong fit:** Midjourney niji mode, SDXL anime checkpoints
- **Also worth testing:** Flux
- **Model adaptation note:** Anime-tuned models handle stylized architectural detail best. Flux can produce strong atmosphere but may need explicit anime illustration language.

## Style produced
Painterly anime fantasy interior with detailed background art and a clear sense of scale.

## Lighting notes
Use two light sources: cool moonlight through windows and warm candlelight. This complementary contrast creates depth and magic without clutter.

## Composition notes
Let towering shelves create vertical rhythm. Place the small reader on the staircase to provide scale and a human focal point.

## Keywords that matter
- `anime background art`
- `magical library`
- `towering shelves`
- `floating candles`
- `spiral staircase`
- `arched windows`
- `warm gold and deep blue`
- `quiet wonder`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photorealism, horror lighting, messy impossible stairs, unreadable fake book titles, text, watermark, distorted character anatomy
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use portrait or wide interior framing depending on whether shelves or reader should dominate. Negative prompt against text is important because book spines may generate fake lettering.

## Iteration notes
If architecture becomes impossible, simplify the staircase and reduce floating objects. If the scene is too dark, add candle clusters and moonbeams.

## Variations to try
- Make the library abandoned with plants growing through shelves.
- Add a dragon curled around a reading nook.
- Create a morning version with dust in sunlight.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/anime/magical-library/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Magical Library Interior](../../results/anime/magical-library/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
