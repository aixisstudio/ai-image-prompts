# Editorial Climate Illustration

## Full prompt

```text
Conceptual editorial illustration about climate adaptation, a city skyline partly protected by layered translucent shields shaped like leaves, people adapting daily life in foreground, limited palette of deep green, warm ochre, and pale blue, flat shapes with subtle grain, sophisticated magazine illustration, strong central metaphor
```

## Best-fit models

- **Strong fit:** Midjourney, Flux, SDXL
- **Also worth testing:** Illustration-friendly checkpoints and LoRAs
- **Model adaptation note:** For Midjourney, higher stylization can help conceptual composition. For SDXL, use a flat illustration or editorial LoRA if available and keep texture prompts restrained.

## Style produced
Editorial conceptual illustration: clear metaphor, controlled palette, and polished negative space rather than literal realism.

## Lighting notes
Lighting is not the primary realism cue. Use broad tonal separation and translucent overlaps to create depth while retaining flat illustration language.

## Composition notes
Place the skyline centrally with foreground figures for scale. Translucent leaf-shield shapes should frame rather than obscure the city.

## Keywords that matter
- `conceptual editorial illustration`
- `layered translucent shields`
- `leaf shapes`
- `limited palette`
- `flat shapes`
- `subtle grain`
- `strong central metaphor`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photorealism, cluttered infographic, tiny unreadable labels, corporate stock style, text, watermark, chaotic composition
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a vertical 4:5 or magazine-friendly 2:3 crop. If generating with text is tempting, avoid it; captions should be added in layout software later.

## Iteration notes
If the metaphor is unclear, simplify to one shield layer and one skyline. If it becomes childish, reduce rounded shapes and increase geometric restraint.

## Variations to try
- Make the metaphor about water scarcity using layered vessels.
- Use a single-color risograph print style.
- Turn the skyline into a coastal city with flood barriers.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/illustration/editorial-climate-illustration/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Editorial Climate Illustration](../../results/illustration/editorial-climate-illustration/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
