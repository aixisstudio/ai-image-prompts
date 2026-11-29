# Morning Workspace Interior

## Full prompt

```text
A calm minimalist workspace near a large window in soft morning light, wooden desk, open notebook, ceramic coffee cup, laptop closed, linen curtain moving slightly, shadows cast through window blinds, realistic interior photography, warm neutral palette, natural textures, quiet atmosphere, 35mm lens
```

## Best-fit models

- **Strong fit:** Flux, Midjourney, SDXL
- **Also worth testing:** Most general image models
- **Model adaptation note:** This is model-flexible. Flux often handles material and scene coherence well; SDXL can be tuned with interior-design or realism checkpoints.

## Style produced
Warm minimalist interior photography. The scene should feel inhabited but uncluttered, closer to an editorial interiors shoot than a sterile render.

## Lighting notes
Soft morning light through blinds is the central visual device. Shadows should be directional, gentle, and physically consistent across the desk and floor.

## Composition notes
Use a slight diagonal view across the desk. Keep negative space in the frame. Objects should be few, purposeful, and scaled correctly.

## Keywords that matter
- `minimalist workspace`
- `large window`
- `soft morning light`
- `shadows through blinds`
- `wooden desk`
- `ceramic coffee cup`
- `realistic interior photography`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
cluttered desk, unrealistic furniture scale, plastic textures, dramatic spotlight, readable screen text, watermark, distorted laptop
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use 4:5 or 3:2 framing. If object warping occurs, simplify the object list or move the camera farther back.

## Iteration notes
If the scene feels sterile, add one lived-in detail such as a pencil margin note or wrinkled linen. If it becomes cluttered, remove extra objects and strengthen negative space.

## Variations to try
- Change to evening lamplight for a warmer mood.
- Make it a creative studio with camera and contact sheets.
- Use a darker walnut and charcoal palette.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/interior-morning-workspace/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Morning Workspace Interior](../../results/photorealistic/interior-morning-workspace/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
