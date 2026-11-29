# Skincare Ingredient Still Life

## Full prompt

```text
Clean product photograph of an unbranded amber glass skincare bottle surrounded by fresh botanical ingredients, water droplets, pale stone surface, soft daylight from the left, subtle shadow, minimal composition, natural texture, high-end wellness commercial photography, crisp label area left blank, realistic glass refraction
```

## Best-fit models

- **Strong fit:** Flux, Midjourney
- **Also worth testing:** SDXL product-photo checkpoints
- **Model adaptation note:** Flux often handles material coherence well, but all models require label inspection. Keep the label blank and add design in post-production.

## Style produced
Minimal wellness commercial photography. The image should feel clean, ingredient-led, and premium without medical claims.

## Lighting notes
Soft daylight from one side produces gentle shadows and realistic glass refraction. Water droplets should be sparse and physically placed.

## Composition notes
Place bottle slightly off-center with ingredients arranged in a loose diagonal. Negative space leaves room for marketing copy in layout.

## Keywords that matter
- `unbranded amber glass skincare bottle`
- `fresh botanical ingredients`
- `water droplets`
- `pale stone surface`
- `soft daylight`
- `minimal composition`
- `blank label area`
- `glass refraction`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, readable fake label text, exaggerated water splash, plastic bottle, medical symbols, cluttered ingredients, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use vertical 4:5 for ecommerce or social. If fake text appears, reroll or inpaint. Never use generated label copy as final packaging.

## Iteration notes
If botanicals overwhelm the bottle, reduce ingredient count. If droplets look like glued beads, remove droplet emphasis or make them finer.

## Variations to try
- Use a white pump bottle with citrus ingredients.
- Create a dark spa-inspired version.
- Show cap off and serum dropper raised.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/product-photography/skincare-ingredient-still-life/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Skincare Ingredient Still Life](../../results/product-photography/skincare-ingredient-still-life/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
