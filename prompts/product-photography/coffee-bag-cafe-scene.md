# Coffee Bag Cafe Scene

## Full prompt

```text
Warm commercial photograph of an unbranded kraft paper coffee bag on a cafe counter, scattered roasted coffee beans, ceramic cup in soft-focus background, morning window light, rustic wood texture, gentle steam, shallow depth of field, artisanal cafe product photography, natural brown cream and copper palette
```

## Best-fit models

- **Strong fit:** Flux, Midjourney, SDXL
- **Also worth testing:** Product-photography-tuned checkpoints
- **Model adaptation note:** Keep the bag blank or minimally textured because generated packaging text is unreliable. For SDXL, photorealism checkpoints help materials and steam.

## Style produced
Artisanal cafe product photography. The scene should feel warm, tactile, and believable rather than overly staged.

## Lighting notes
Morning window light creates soft directional shadows. Steam can catch light, but too much steam becomes smoke or fog.

## Composition notes
Place the coffee bag as the central vertical object, use beans in foreground for depth, and keep the cup soft in the background.

## Keywords that matter
- `unbranded kraft paper coffee bag`
- `cafe counter`
- `roasted coffee beans`
- `ceramic cup`
- `morning window light`
- `gentle steam`
- `shallow depth of field`
- `artisanal product photography`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, readable fake coffee label, excessive smoke, warped bag geometry, scattered beans floating, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use vertical or square ecommerce crop. Blank packaging leaves room for a real label in design software.

## Iteration notes
If steam becomes smoke, reduce steam quantity and emphasize hot but subtle. If the bag warps, use front-facing composition and fewer folds.

## Variations to try
- Create a dark espresso mood version.
- Add a hand pouring beans into a grinder.
- Use a bright minimalist kitchen instead of a cafe.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/product-photography/coffee-bag-cafe-scene/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Coffee Bag Cafe Scene](../../results/product-photography/coffee-bag-cafe-scene/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
