# Artisan Baker Environmental Portrait

## Full prompt

```text
Environmental portrait of an artisan baker in a small flour-dusted bakery at dawn, hands shaping dough on a wooden counter, linen apron, warm window light mixed with cool shadows, genuine concentration, shallow depth of field, natural skin texture, documentary photography, 50mm lens
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL with a realism-focused checkpoint
- **Model adaptation note:** For SDXL, emphasize photographic lens terms and avoid overly artistic style words. For Midjourney, `--style raw` can reduce excessive beautification.

## Style produced
Documentary environmental portraiture. The person should feel embedded in a real workplace rather than posed in a studio.

## Lighting notes
Warm directional window light should model the face and hands. Cool ambient shadow keeps the scene believable. Flour dust can catch light if the model supports subtle atmospheric detail.

## Composition notes
Frame subject at medium distance with hands and dough prominent. Use shallow depth of field but keep enough environment sharp to communicate bakery context.

## Keywords that matter
- `environmental portrait`
- `flour-dusted bakery`
- `wooden counter`
- `warm window light`
- `documentary photography`
- `50mm lens`
- `natural skin texture`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
plastic skin, glamour pose, studio backdrop, extra fingers, malformed hands, exaggerated smile, text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a vertical or square crop. Because hands are difficult for many models, generate several variations and evaluate fingers before judging composition.

## Iteration notes
If hands fail, tighten framing to medium close-up or make dough obscure part of one hand. If skin looks synthetic, remove beauty terms and keep natural texture.

## Variations to try
- Change to a nighttime bakery scene with practical tungsten lamps.
- Make the baker elderly and emphasize weathered hands.
- Shift to a wider shot showing ovens and cooling racks.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/artisan-baker-portrait/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Artisan Baker Environmental Portrait](../../results/photorealistic/artisan-baker-portrait/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
