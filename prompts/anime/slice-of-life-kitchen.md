# Slice-of-Life Kitchen Morning

## Full prompt

```text
Cozy slice-of-life anime illustration of a small apartment kitchen in morning sunlight, steam rising from a pot, plants on the windowsill, cat sleeping on a chair, handwritten recipe cards without readable text, warm wood, yellow and cream palette, gentle cel shading, peaceful domestic atmosphere, detailed props
```

## Best-fit models

- **Strong fit:** Midjourney niji mode, SDXL anime checkpoints
- **Also worth testing:** Flux
- **Model adaptation note:** Anime-tuned checkpoints work well. To avoid fake writing, explicitly say recipe cards are abstract or illegible.

## Style produced
Warm slice-of-life anime interior. The appeal comes from ordinary details, steam, sunlight, and small signs of care.

## Lighting notes
Morning sun through the window creates warm patches of light. Steam catches the light subtly. Shadows should remain soft and domestic.

## Composition notes
Use a medium-wide interior view. The window and plants create depth while the pot and cat form secondary focal points.

## Keywords that matter
- `slice-of-life anime`
- `small apartment kitchen`
- `morning sunlight`
- `steam rising`
- `plants on windowsill`
- `cat sleeping`
- `warm wood`
- `peaceful domestic atmosphere`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
readable recipe text, cluttered hoarder kitchen, photorealism, horror lighting, malformed cat anatomy, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a 4:3 or 16:9 frame. If the cat anatomy fails, make the cat smaller or curled into a simple shape.

## Iteration notes
If the kitchen becomes too perfect, add small lived-in objects. If fake text appears, strengthen no readable text and inpaint cards manually.

## Variations to try
- Create an evening tea version.
- Add a person cooking, seen from behind.
- Make it a tiny kitchen in a country house.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/anime/slice-of-life-kitchen/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Slice-of-Life Kitchen Morning](../../results/anime/slice-of-life-kitchen/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
