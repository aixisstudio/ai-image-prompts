# Exploded View Headphones

## Full prompt

```text
Technical 3D exploded-view render of premium wireless headphones, ear cushion, driver housing, speaker driver, circuit board, battery, mesh layer, and outer shell separated along a clean vertical axis, precise alignment, matte black and silver materials, soft studio lighting, subtle reflections, engineering visualization, high-detail product render
```

## Best-fit models

- **Strong fit:** Midjourney, Flux, SDXL
- **Also worth testing:** 3D product render checkpoints
- **Model adaptation note:** For SDXL, use product-design or industrial-render checkpoints. If exact engineering accuracy matters, use generated output only as a concept image, not documentation.

## Style produced
High-end industrial design visualization. Components should look intentionally arranged, clean, and mechanically plausible.

## Lighting notes
Soft studio lighting with broad highlights across matte surfaces. Avoid colored neon unless the design language specifically calls for it.

## Composition notes
Align all components along one axis with even spacing. The viewer should understand assembly order. Use a slight three-quarter perspective to reveal thickness.

## Keywords that matter
- `technical 3D exploded view`
- `wireless headphones`
- `components separated`
- `clean vertical axis`
- `matte black and silver`
- `engineering visualization`
- `soft studio lighting`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
floating random parts, impossible geometry, messy wires, brand logos, text labels, watermark, exaggerated neon glow
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use portrait orientation for vertical assembly. Negative prompt or exclude logos if you want unbranded concept work.

## Iteration notes
If components do not align, simplify the part list. If the render looks too glossy, emphasize matte materials and controlled reflections.

## Variations to try
- Apply the same treatment to a camera, watch, or mechanical keyboard.
- Use translucent outer shell for internal visibility.
- Create a blueprint-inspired version without text.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/product-exploded-view-headphones/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Exploded View Headphones](../../results/3d/product-exploded-view-headphones/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
