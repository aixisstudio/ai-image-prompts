# Foggy Lighthouse Editorial

## Full prompt

```text
A weathered lighthouse on a basalt cliff in dense coastal fog, muted blue-gray palette, small keeper's house at the cliff edge, editorial travel photography, quiet isolation, natural textures, shot on a 70mm lens, soft diffused light, high detail, restrained color grading
```

## Best-fit models

- **Strong fit:** Midjourney, Flux, SDXL
- **Also worth testing:** Most general-purpose image models
- **Model adaptation note:** For Midjourney add aspect and stylization parameters after the text. For SDXL or Flux, put quality terms near the front and use a landscape resolution such as 1344x768 or equivalent.

## Style produced
Moody editorial realism with a subdued coastal color palette. The image should feel like a magazine photograph rather than a fantasy landscape.

## Lighting notes
The lighting is overcast and diffuse. There should be no hard sun or theatrical spotlight. Fog becomes the main lighting modifier, softening edges and compressing contrast.

## Composition notes
Use the lighthouse as a vertical anchor slightly off-center. Let the cliff create diagonal leading lines. Negative space in the fog is important because it creates isolation.

## Keywords that matter
- `weathered lighthouse`
- `basalt cliff`
- `dense coastal fog`
- `muted blue-gray palette`
- `editorial travel photography`
- `70mm lens`
- `negative space`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
oversaturated colors, fantasy castle, dramatic lightning, huge waves, tourists, text, watermark, distorted architecture
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Landscape orientation works best. In Midjourney try `--ar 16:9 --style raw`. In SDXL use a moderate guidance scale so the fog stays soft instead of becoming illustrative.

## Iteration notes
If the scene becomes too dramatic, remove words such as storm or cinematic and emphasize overcast light. If the lighthouse looks too clean, add peeling paint, salt stains, or weathered metal.

## Variations to try
- Change season to winter with thin sea ice and colder highlights.
- Move to sunrise blue hour while keeping fog and restraint.
- Add a tiny lit window in the keeper house for a human scale cue.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/foggy-lighthouse-editorial/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Foggy Lighthouse Editorial](../../results/photorealistic/foggy-lighthouse-editorial/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
