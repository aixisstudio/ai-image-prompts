# Dynamic Sneaker Splash

## Full prompt

```text
High-energy commercial product photograph of an unbranded running sneaker suspended midair above a controlled splash of water and colored mist, dynamic diagonal composition, crisp shoe detail, studio strobe freezing motion, dark background, vivid but controlled accent colors, premium sports advertising photography, realistic materials
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL product or high-speed photography models
- **Model adaptation note:** For SDXL, controlled splash is difficult; try simpler liquid shapes. For Midjourney, raw style can preserve product realism.

## Style produced
Premium sports advertising image. Motion and energy should support product detail rather than obscure it.

## Lighting notes
Studio strobes freeze the splash and create crisp edges. Accent lighting can add color but the shoe material should remain legible.

## Composition notes
Use a diagonal shoe orientation and place the splash below or behind it. Keep the shoe as the sharpest object.

## Keywords that matter
- `unbranded running sneaker`
- `suspended midair`
- `controlled splash`
- `colored mist`
- `dynamic diagonal composition`
- `studio strobe`
- `crisp shoe detail`
- `sports advertising photography`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, unreadable fake text, deformed sole, impossible laces, excessive paint explosion, water covering the shoe, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use landscape or square. Product geometry is critical, so inspect sole tread, lace paths, and heel construction before selecting a result.

## Iteration notes
If the shoe is obscured, reduce splash density. If colors become chaotic, choose one accent color and keep the rest neutral.

## Variations to try
- Use powder instead of water.
- Create a trail-running version with mud and stone.
- Show pair symmetry with one shoe static and one airborne.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/product-photography/sneaker-dynamic-splash/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Dynamic Sneaker Splash](../../results/product-photography/sneaker-dynamic-splash/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
