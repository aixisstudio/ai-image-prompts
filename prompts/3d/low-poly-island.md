# Low-Poly Floating Island

## Full prompt

```text
Low-poly 3D floating island with a tiny lighthouse, waterfall, winding path, pine trees, small dock, and layered rock underside, stylized geometric forms, soft pastel sky, gentle ambient lighting, clean silhouettes, polished game-art render, balanced detail, cohesive color palette
```

## Best-fit models

- **Strong fit:** Midjourney, SDXL, Flux
- **Also worth testing:** 3D game-art checkpoints
- **Model adaptation note:** For SDXL, low-poly and game-art LoRAs help. For Midjourney, specify low-poly early and avoid realistic texture terms that fight the style.

## Style produced
Polished low-poly game art. Forms should be simplified but intentional, with crisp silhouettes and cohesive palette.

## Lighting notes
Gentle ambient lighting is enough. Slight directional light can reveal facets, but heavy realism would undermine the style.

## Composition notes
Center the island with the underside tapering downward. Use the waterfall as a vertical counterweight and the path as a visual guide around the island.

## Keywords that matter
- `low-poly 3D`
- `floating island`
- `tiny lighthouse`
- `waterfall`
- `winding path`
- `layered rock underside`
- `stylized geometric forms`
- `game-art render`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photoreal textures, excessive detail, noisy foliage, broken waterfall, text, watermark, inconsistent scale
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use square framing. If the island becomes over-detailed, remove adjectives such as intricate and emphasize clean silhouettes.

## Iteration notes
If facets disappear, reduce realism terms and emphasize polygonal geometry. If composition is unstable, remove one major object rather than shrinking everything.

## Variations to try
- Make a desert island, snow island, or volcanic island variant.
- Create a series of three islands with different biomes.
- Turn it into a game environment concept with a small character.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/low-poly-island/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Low-Poly Floating Island](../../results/3d/low-poly-island/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
