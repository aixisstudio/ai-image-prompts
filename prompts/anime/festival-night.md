# Festival Night Anime Scene

## Full prompt

```text
Lively anime illustration of a summer festival street at night, paper lanterns glowing overhead, food stalls with steam, cotton candy and goldfish game booth, people in yukata walking through warm light, fireworks faint in the distance, rich background detail, festive but intimate atmosphere, cel-shaded color, cinematic depth
```

## Best-fit models

- **Strong fit:** Midjourney niji mode, SDXL anime checkpoints
- **Also worth testing:** Flux
- **Model adaptation note:** Anime-specific models are preferable. If text appears on signs or lanterns, negative prompt it or treat marks as abstract patterns.

## Style produced
Festive slice-of-life anime scene with warm environmental storytelling and layered depth.

## Lighting notes
Paper lanterns and stall lights are the primary light sources. Fireworks remain distant accents so they do not flatten the scene.

## Composition notes
Use the street as a central perspective line. Lanterns form repeating overhead rhythm. Figures in yukata create scale and movement.

## Keywords that matter
- `anime illustration`
- `summer festival street`
- `paper lanterns`
- `food stalls with steam`
- `people in yukata`
- `fireworks in distance`
- `cel-shaded color`
- `cinematic depth`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
readable fake signage, photorealism, empty street, distorted faces, extra limbs, chaotic crowd, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use wide landscape or vertical depending on whether the lantern canopy or street depth matters more. Crowd scenes increase anatomy errors, so inspect carefully.

## Iteration notes
If faces break, move figures farther into the background. If the scene is visually noisy, reduce stall count and make lantern light dominant.

## Variations to try
- Focus on two friends sharing food.
- Make the scene after rain with reflective pavement.
- Use a quieter ending-of-festival moment.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/anime/festival-night/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Festival Night Anime Scene](../../results/anime/festival-night/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
