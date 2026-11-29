# Ink Comic Noir Alley

## Full prompt

```text
Black-and-white ink comic illustration of a detective pausing at the mouth of a narrow alley, rain streaks, harsh practical lamp, deep blacks, sharp crosshatching, dramatic negative space, graphic novel noir style, expressive but controlled anatomy, high contrast, dynamic panel composition
```

## Best-fit models

- **Strong fit:** Midjourney, SDXL
- **Also worth testing:** Flux
- **Model adaptation note:** SDXL ink or comic LoRAs can improve crosshatching. For Midjourney, avoid overusing cinematic language or the result may become photographic.

## Style produced
Graphic novel noir illustration with strong black masses and controlled line work. It should look hand-inked, not like a grayscale photo.

## Lighting notes
A single practical lamp should create hard-edged contrast. Rain streaks can catch light but should not turn into uniform white noise.

## Composition notes
Use a strong diagonal from the alley and place the detective at a rule-of-thirds point. Large black negative space creates tension.

## Keywords that matter
- `black-and-white ink comic`
- `detective`
- `narrow alley`
- `rain streaks`
- `crosshatching`
- `deep blacks`
- `graphic novel noir`
- `high contrast`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
color, photorealism, smooth digital airbrush, muddy grayscale, extra limbs, malformed hands, text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a vertical comic-panel crop. If crosshatching becomes noisy, reduce detail and emphasize strong silhouette shapes.

## Iteration notes
If the output is merely a dark photo, add brush ink, pen lines, halftone, or graphic novel panel language. If anatomy fails, simplify the pose.

## Variations to try
- Make the detective seen only as a silhouette.
- Add a second shadowy figure at the far end of the alley.
- Use a wide establishing panel instead of a close panel.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/illustration/ink-comic-noir/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Ink Comic Noir Alley](../../results/illustration/ink-comic-noir/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
