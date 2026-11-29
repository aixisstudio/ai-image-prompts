# Isometric Neighborhood Illustration

## Full prompt

```text
Detailed isometric illustration of a walkable neighborhood block, small shops, apartments, trees, bikes, people crossing at a corner, rainwater garden, rooftop plants, clean geometric shapes, soft pastel palette, crisp linework, playful architectural detail, balanced density without clutter
```

## Best-fit models

- **Strong fit:** Midjourney, Flux, SDXL
- **Also worth testing:** Isometric illustration checkpoints
- **Model adaptation note:** For SDXL, isometric style often benefits from a dedicated LoRA. For Midjourney, specify isometric early in the prompt to establish projection.

## Style produced
Clean isometric vector-like illustration. The scene should feel like a thoughtful urban-design diagram with playful detail.

## Lighting notes
Lighting is soft and diagrammatic. Mild shadows help separate buildings but should not overwhelm the flat graphic structure.

## Composition notes
Use a true isometric projection or near-isometric grid. Compose the block corner-to-corner with clear sidewalks and visual rhythm across repeated architectural forms.

## Keywords that matter
- `isometric illustration`
- `walkable neighborhood block`
- `small shops`
- `rainwater garden`
- `rooftop plants`
- `crisp linework`
- `soft pastel palette`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
perspective distortion, photorealistic render, heavy shadows, cluttered microscopic detail, readable fake storefront text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Square format works well. If the model drifts into normal perspective, put isometric projection at the very beginning and remove camera lens terms.

## Iteration notes
If details become noise, reduce the number of activities and prioritize architectural clarity. If the scene is too empty, add bikes, trees, and people sparingly.

## Variations to try
- Create a nighttime version with warm windows.
- Use the same block to illustrate traffic calming interventions.
- Make a seasonal series: spring, summer, autumn, winter.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/illustration/isometric-neighborhood/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Isometric Neighborhood Illustration](../../results/illustration/isometric-neighborhood/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
