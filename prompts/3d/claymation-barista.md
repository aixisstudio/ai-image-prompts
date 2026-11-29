# Claymation Barista Character

## Full prompt

```text
Charming claymation-style 3D scene of a small barista character carefully pouring latte art behind a tiny cafe counter, handmade clay textures, visible fingerprints in surfaces, felt and wood props, warm cafe lighting, soft stop-motion aesthetic, expressive simple face, shallow depth of field, cozy miniature world
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL with clay or stop-motion LoRAs
- **Model adaptation note:** For SDXL, use claymation or stop-motion LoRAs where available. For Midjourney, emphasize handmade texture to avoid polished Pixar-like output.

## Style produced
Stop-motion clay miniature. Surfaces should be tactile, imperfect, and handmade rather than glossy CGI.

## Lighting notes
Warm cafe lighting should feel like small practical lamps. Shadows can be soft and localized. Keep the scene cozy but physically plausible.

## Composition notes
Frame the barista behind the counter with the cup in the foreground. Use shallow depth of field to make the scene feel photographed at miniature scale.

## Keywords that matter
- `claymation-style 3D`
- `barista character`
- `latte art`
- `handmade clay textures`
- `visible fingerprints`
- `felt and wood props`
- `stop-motion aesthetic`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
glossy Pixar render, photoreal human face, horror expression, malformed hands, extra fingers, readable cafe signage, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a square or vertical crop. Hands are risky, so a simple mitt-like clay hand can be a feature rather than a flaw if specified.

## Iteration notes
If the output becomes glossy CGI, strengthen clay, handmade, fingerprints, and stop-motion terms. If the character is creepy, simplify face and reduce eye realism.

## Variations to try
- Change the character to a baker, mechanic, or tea seller.
- Create a rainy window in the background.
- Make a miniature cafe exterior establishing shot.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/claymation-barista/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Claymation Barista Character](../../results/3d/claymation-barista/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
