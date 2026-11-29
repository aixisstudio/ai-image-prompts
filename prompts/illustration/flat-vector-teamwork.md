# Flat Vector Teamwork Scene

## Full prompt

```text
Flat vector illustration of a diverse small team assembling a large geometric puzzle together around a table, bold simplified shapes, clean negative space, limited palette of navy, coral, mustard, and off-white, modern editorial vector style, clear silhouettes, balanced composition, subtle paper texture
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL vector-style checkpoints
- **Model adaptation note:** For Midjourney, the limited palette instruction is important. For SDXL, vector style may need a checkpoint or LoRA designed for flat illustration.

## Style produced
Modern flat vector editorial illustration. It should reproduce well at small sizes and avoid painterly detail.

## Lighting notes
Lighting is represented through color blocks, not realistic shadows. Use minimal soft shadows only to separate overlapping shapes.

## Composition notes
Arrange figures around the table in a triangular composition. The puzzle should be the visual center, with each person holding a distinct piece.

## Keywords that matter
- `flat vector illustration`
- `diverse small team`
- `geometric puzzle`
- `bold simplified shapes`
- `limited palette`
- `clear silhouettes`
- `negative space`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
realistic skin shading, complex facial detail, 3D render, gradients everywhere, tiny text, cluttered office, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Square format is useful for editorial and web use. Keep the color count limited if you plan to trace or edit in vector software.

## Iteration notes
If the output becomes corporate clip art, add unusual geometry or a stronger editorial composition. If it becomes too complex, remove background objects.

## Variations to try
- Change the puzzle into a rocket or bridge as a metaphor.
- Use monochrome plus one accent color.
- Create a spot illustration with only two figures.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/illustration/flat-vector-teamwork/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Flat Vector Teamwork Scene](../../results/illustration/flat-vector-teamwork/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
