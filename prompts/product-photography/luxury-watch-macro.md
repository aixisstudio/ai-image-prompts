# Luxury Watch Macro

## Full prompt

```text
Luxury macro product photograph of an unbranded mechanical wristwatch on dark slate, visible dial texture, polished bezel reflections, leather strap detail, dramatic controlled studio lighting, shallow depth of field, crisp focus on crown and dial edge, black and deep blue palette, high-end commercial photography, physically plausible reflections
```

## Best-fit models

- **Strong fit:** Flux, Midjourney, SDXL
- **Also worth testing:** Product-photography-tuned models
- **Model adaptation note:** For Flux or SDXL, specify unbranded and avoid logos. For Midjourney, raw style often preserves product-photography realism.

## Style produced
Premium commercial macro photography. The goal is controlled reflections, tactile materials, and precise focus rather than fantasy glow.

## Lighting notes
Use strip-light style controlled reflections on the bezel and a soft key light across the dial. Reflections must follow the curved geometry.

## Composition notes
Focus on crown and dial edge with shallow depth of field. Slate texture supports the product without competing with it.

## Keywords that matter
- `luxury macro product photograph`
- `unbranded mechanical wristwatch`
- `dark slate`
- `dial texture`
- `polished bezel reflections`
- `controlled studio lighting`
- `shallow depth of field`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, fake readable text, melted watch hands, impossible dial markers, extra crown, plastic reflections, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use square or 4:5 crop. Watches often generate incorrect hands and numerals, so inspect dial geometry closely.

## Iteration notes
If dial details fail, crop tighter or avoid numerals by requesting minimalist dial markers. If reflections are messy, simplify the lighting environment.

## Variations to try
- Use a steel bracelet on light stone.
- Create a dramatic black-background version.
- Show the watch beside a small tool or cufflink for scale.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/product-photography/luxury-watch-macro/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Luxury Watch Macro](../../results/product-photography/luxury-watch-macro/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
