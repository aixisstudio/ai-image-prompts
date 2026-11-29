# Floating Tech Earbuds

## Full prompt

```text
Minimal commercial product render-style photograph of unbranded wireless earbuds and charging case floating in a clean white studio space, soft shadows beneath objects, precise symmetrical arrangement, matte white and graphite materials, subtle reflections, premium consumer electronics advertising, crisp industrial design details, realistic proportions
```

## Best-fit models

- **Strong fit:** Flux, Midjourney, SDXL
- **Also worth testing:** Product-render-focused checkpoints
- **Model adaptation note:** For a clean product render look, all major models can work. Use unbranded and text-free language, then evaluate hinge geometry and earbud symmetry.

## Style produced
Minimal consumer electronics advertising. The style sits between studio photography and polished industrial render.

## Lighting notes
Soft diffuse studio light creates gentle shadows. Reflections should be restrained and should define curved surfaces without glare.

## Composition notes
Use symmetrical or near-symmetrical spacing. Floating objects need consistent shadow placement so the arrangement feels intentional.

## Keywords that matter
- `unbranded wireless earbuds`
- `charging case`
- `floating in clean white studio`
- `soft shadows`
- `matte white and graphite`
- `precise symmetrical arrangement`
- `consumer electronics advertising`
- `realistic proportions`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, fake text, warped charging case, mismatched earbuds, extra ear tips, harsh reflections, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use square crop for ecommerce. If symmetry matters, generate multiple seeds and choose the least distorted pair.

## Iteration notes
If earbuds deform, simplify arrangement and increase distance between objects. If scene looks sterile, add one subtle color accent or fabric surface.

## Variations to try
- Use graphite-on-black premium styling.
- Show earbuds emerging from the open case.
- Add a small water-resistant splash cue if product claims support it.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/product-photography/tech-earbuds-floating/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Floating Tech Earbuds](../../results/product-photography/tech-earbuds-floating/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
